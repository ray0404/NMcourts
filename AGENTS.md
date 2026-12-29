# AGENTS.md — `nmcourts` Operational & Maintenance Guide

This manifest defines the architecture, protocol invariants, debugging workflow, and coding rules for AI coding agents working on `nmcourts` (`nmcourts` v3.0).

---

## 1. Project Identity & Runtime Target

* **Entrypoint:** Single-file Python 3 script (`nmcourts`, installed to `~/bin/nmcourts`).
* **Primary Environment:** Native **Termux on Android** (`/data/data/com.termux/files/usr/bin`), with full compatibility for standard Linux shells.
* **Dependency Budget:** Keep core runtime strictly to pure-Python packages (`requests`, `beautifulsoup4` with stdlib `html.parser`). **Do not** introduce Playwright, Selenium, `lxml`, or other heavy/compiled dependencies as required imports. Optional external CLI tools (`fzf`, `bat`/`batcat`, `termux-open`, `weasyprint`, `wkhtmltopdf`, `chromium`, `pandoc`, `typst`) MUST be discovered dynamically via `shutil.which()` with graceful fallbacks.

---

## 2. Non-Negotiable Architectural Invariants

1. **Strict `stdout` / `stderr` Separation:**
   * All logs, warnings, session notices, and interactive prompts MUST go to `stderr` via `log()`.
   * Non-interactive subcommands (`probe`, `search`, `docket`) MUST emit only the requested payload (`json`, `markdown`, `html`, `raw-html`) to `stdout` so downstream `jq` / shell pipelines never break.
2. **Apache Tapestry 4 Statefulness (`caselookup.nmcourts.gov`):**
   * The portal uses server-side session state (`JSESSIONID`) and fresh per-render hidden fields (`csrfToken`, `formids`, `component`, `page`, `service`, `session`, `If_*`).
   * **Never hardcode** `csrfToken`, `formids`, or `If_*` values. Always scrape them fresh via `extract_forms()` + `build_base_payload()` immediately before submitting a `POST`.
3. **Non-Sequential `results` Dropdown Values:**
   * In `nameSearchForm`, `<select name="results">` maps values non-monotonically: `10 -> "1"`, `20 -> "0"`, `30 -> "2"`, `40 -> "3"`, `50 -> "4"`. Preserve `RESULTS_LIMIT_MAP` unless a fresh `probe.json` proves the portal changed it.
4. **Cascading `dol` Location Dropdown:**
   * `<select name="dol">` (Court Location) renders with `options: []` in static HTML because it is populated via client-side JavaScript on `courtTypeSelection` change.
   * Do not attempt to POST arbitrary unvalidated `dol` values. County filtering MUST remain client-side via `COUNTY_MATCHERS` (with `effective_limit = 50` when `--county` is set).
5. **New Mexico County Disambiguation Gotcha:**
   * The **town of Bernalillo** is the county seat of **Sandoval County**, not Bernalillo County.
   * Never add bare `"bernalillo"` to `COUNTY_MATCHERS["bernalillo"]`. Match Bernalillo County via `d-202`, `t-4`, `albuquerque`, `metropolitan`, `2nd judicial`, and keep `"bernalillo magistrate"` under `"sandoval"`.
6. **Nested Header Subtables in `#cl`:**
   * Tapestry's `contrib:Table` (`<table id="cl">`) embeds a `<table class="tableHeaderTable">` inside every `<th>` cell.
   * **Never** filter out result tables with `if table.find("table"): continue`. Always parse SearchResults by targeting `table#cl`, rows matching `tr.even` / `tr.odd`, and explicit Tapestry `td` classes (`fullCaseNumberColumnValue`, `courtDescriptionColumnValue`, etc.).
7. **Session-Resilient Docket Fetching:**
   * Direct `docket_url` links embed Tapestry session bindings (`session=T&sp=S<CASE_NUM>`). If a cached session expires, `fetch_docket_page()` MUST detect disclaimer/stale-session pages, re-accept the disclaimer, retry the URL, and fall back to `execute_search(case=case_num)`.

---

## 3. Headless Debugging Protocol (No Browser DevTools)

When running in Termux, browser DevTools are unavailable. **Do not** ask the user to inspect elements in a browser or paste console logs. Instead, use the built-in headless inspection primitives:

```bash
# 1. Dump live form fields, hidden inputs, selects, and nav links for any tab
nmcourts probe --tab name   # or: case | dwi
cat ~/.cache/nmcourts/probe.json

# 2. Capture exact server HTML for a failing search or docket parse
nmcourts --debug-html search --last "Smith" --first "John" >/dev/null
nmcourts --debug-html docket "D-202-CR-202500655" --format json >/dev/null
# Inspect ~/.cache/nmcourts/last_response.html with rg / python / BeautifulSoup
```

---

## 4. Code Map (`nmcourts`)

| Region | Key Functions | Responsibility |
| :--- | :--- | :--- |
| **Session & HTTP** | `build_session`, `fetch`, `accept_disclaimer_if_needed`, `navigate_tab` | Cookie persistence, polite throttling, Tapestry disclaimer gate, tab navigation |
| **DOM & Search** | `extract_forms`, `build_base_payload`, `parse_search_results_table`, `execute_search` | Live form scraping, `nameSearchForm` / Case Number submission, pagination, `#cl` parsing |
| **Docket Pipeline** | `fetch_docket_page`, `parse_docket_structured`, `render_docket_markdown`, `render_docket_clean_html` | Stale-session recovery, chrome stripping, structured section extraction, GFM & print HTML rendering |
| **Export & PDF** | `find_server_print_endpoint`, `convert_html_to_pdf`, `export_docket` | Multi-format dispatch, server print detection, local PDF backend chain with `.print.html` fallback |
| **Interactive TUI** | `page_text`, `pick_case_interactive`, `view_docket_interactive`, `cmd_interactive` | `fzf`/numbered picker, `bat`/`less` paging, section viewer, interactive export loop |

---

## 5. Verification Checklist Before Completing Any Edit

After modifying `nmcourts`, run these checks (preserving polite `--delay`):

1. **Syntax & CLI help check:**
   ```bash
   python3 -m py_compile ~/bin/nmcourts && nmcourts --help && nmcourts search --help && nmcourts docket --help
   ```
2. **Live probe check:**
   ```bash
   nmcourts probe --tab name | jq -e '.form_ids | index("nameSearchForm") != null'
   ```
3. **Live search + `stdout` cleanliness check:**
   ```bash
   nmcourts search --last "Jaramillo" --first "Amadeo" --county bernalillo | jq -e '.status == "ok" and .result_count > 0'
   ```
4. **Live docket retrieval & Markdown render check:**
   ```bash
   nmcourts docket "D-202-CR-202500655" --format json | jq -e '.status == "ok" and (.sections | length) > 0'
   ```
5. **Termux shebang integrity:** Ensure `termux-fix-shebang ~/bin/nmcourts` is re-run if the file is overwritten rather than edited in place.

---

## 6. Planned / Safe Extension Points

* **Docket Parser Tuning:** Once a live `last_response.html` dump of a `CaseDetail` page is inspected, lock `parse_docket_structured()` onto exact Tapestry section IDs/classes (Parties, Charges, Hearings, Register of Actions, Bonds) while keeping the generic fallback.
* **SQLite Local Cache:** Add `~/.cache/nmcourts/cases.db` to store historical search snapshots and diff newly added Register of Actions entries without increasing portal request volume.
* **Companion County Jail Scrapers:** Keep county jail rosters (Sandoval PDF, Bernalillo MDC Custody List) in a separate module or subcommand (`nmjails`) sharing the same JSON output conventions rather than coupling them to Tapestry's `JSESSIONID` session lifecycle.

