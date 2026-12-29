# `nmcourts` — New Mexico Courts Case Lookup CLI & TUI

A Termux-compatible, pure-Python CLI wrapper and interactive TUI for the **New Mexico Courts Case Lookup** portal (`https://caselookup.nmcourts.gov/caselookup/app`).

Built to run natively in Android Termux and standard Linux terminals without a headless browser, `nmcourts` handles Apache Tapestry 4 session cookies (`JSESSIONID`), automatic disclaimer acceptance, dynamic `csrfToken` scraping, structured JSON search output, full docket extraction (`json`, `markdown`, `html`, `raw-html`, `print`, `pdf`), and interactive case browsing.

---

## Features

* **Zero-Browser Execution:** Uses `requests` and `BeautifulSoup` (`html.parser`)—no Chromium, Playwright, or compiled C extensions required.
* **Live Tapestry Form Handling:** Automatically accepts the portal disclaimer, persists `JSESSIONID` cookies across runs, and scrapes fresh `csrfToken` / hidden `formids` fields before every `POST`.
* **County-Aware Filtering:** Supports client-side filtering for **Bernalillo**, **Valencia**, **Sandoval**, and **San Miguel** counties (auto-bumping page size to 50 and distinguishing Bernalillo County courts from the town of Bernalillo in Sandoval County).
* **Session-Resilient Docket Retrieval:** Accepts either a `docket_url` from search results or a bare NM case number (e.g., `D-202-CR-202500655`) and automatically recovers if the Tapestry session expires.
* **Multi-Format Docket Export:** Outputs full docket content as structured `json`, GitHub-Flavored `markdown`, cleaned `html`, verbatim `raw-html`, `print`-ready HTML, or `pdf`.
* **Interactive TUI (`nmcourts tui`):** Fuzzy case search via `fzf`, syntax-highlighted reading via `bat`/`batcat` (or `less`), section jumping, and one-key export.

---

## Installation (Termux & Linux)

### 1. Required Dependencies

```bash
# Termux
pkg install python
pip install requests beautifulsoup4

# Install executable on PATH
mkdir -p ~/bin
cp nmcourts ~/bin/nmcourts
chmod +x ~/bin/nmcourts
termux-fix-shebang ~/bin/nmcourts
```

### 2. Optional Enhancements (Recommended)

```bash
# Interactive fuzzy picker, Markdown pager, and JSON processor
pkg install fzf bat jq

# Local HTML-to-PDF conversion (pick any one; otherwise falls back to print-ready HTML)
pip install weasyprint
# OR: pkg install pandoc typst
```

---

## CLI Usage

**Stream Contract:** Non-interactive commands write **only** the requested payload (`json`, `markdown`, `html`, etc.) to `stdout`. All progress messages, warnings, and diagnostics go to `stderr`, making `nmcourts` safe to pipe into `jq`, `rg`, or `bat`.

### Global Options

| Flag | Default | Description |
| :--- | :--- | :--- |
| `--delay <sec>` | `1.0` | Polite delay in seconds between HTTP requests. |
| `--reset-session` | `false` | Ignore cached `JSESSIONID` cookies and start a fresh session. |
| `--debug-html` | `false` | Save the raw HTML response to `~/.cache/nmcourts/last_response.html`. |

---

### 1. Search Cases (`search`)

```bash
# Search by party name and filter to Bernalillo County
nmcourts search --last "Jaramillo" --first "Amadeo" --county bernalillo | jq '.results'

# Filter by court type (D=District, M=Magistrate, T=Metro, U=Municipal) and category
nmcourts search --last "Doe" --first "John" --court-type D --category CR --pages 2

# Search directly by exact case number
nmcourts search --case D-202-CR-202500655

# Batch-export every matched docket to Markdown files
nmcourts search --last "Jaramillo" --first "Amadeo" --county bernalillo \
  --fetch-dockets --docket-format markdown --out-dir ./dockets
```

| Flag | Description |
| :--- | :--- |
| `--party <str>` | Raw party name (`LAST FIRST MIDDLE`, max 35 chars). |
| `--last`, `--first`, `--middle` | Structured party name components (combined and uppercased automatically). |
| `--dob <MM/DD/YYYY>` / `--year-dob <YYYY>` | Exact date of birth or 4-digit birth year. |
| `--dl <num>` / `--dl-state <XX>` | Driver's license number and 2-letter state code (e.g., `NM`). |
| `--case <case_num>` | Exact NM case number (switches to the Case Number Search tab). |
| `--court-type {D,M,T,U}` | District, Magistrate, Metropolitan, or Municipal court. |
| `--category <XX>` | 2-character case category (`CR`, `CV`, `DM`, `DV`, `FR`, `PB`, `TR`, etc.). |
| `--county {bernalillo,valencia,sandoval,san-miguel}` | Client-side filter by county courts (defaults `--limit` to `50`). |
| `--limit {10,20,30,40,50}` | Results per page (default `20`, or `50` when `--county` is set). |
| `--pages <N>` | Maximum pagination pages to fetch (default `1`). |
| `--fetch-dockets` | Fetch and save full docket content for every matched result. |
| `--docket-format <fmt>` | Format for `--fetch-dockets` (`json`, `markdown`/`md`, `html`, `raw-html`, `print`, `pdf`). |
| `--out-dir <dir>` | Destination directory for batch exports (default `~/.cache/nmcourts/exports`). |

---

### 2. Retrieve Full Docket Content (`docket`)

Accepts either a `docket_url` returned by `search` or a bare case number:

```bash
# View full docket as Markdown in bat
nmcourts docket "D-202-CR-202500655" --format markdown | bat -l md

# Pipe a docket_url directly from search output into structured JSON
URL=$(nmcourts search --last "Jaramillo" --first "Amadeo" --county bernalillo | jq -r '.results[-1].docket_url')
nmcourts docket "$URL" --format json | jq '.sections[].heading'

# Save verbatim raw HTML
nmcourts docket "D-202-CR-202500655" --format raw-html -o case.raw.html

# Export PDF (or print-ready HTML fallback) and open via Android viewer
nmcourts docket "D-202-CR-202500655" --format pdf -o case.pdf --open
```

#### PDF Export Backend Order
When `--format pdf` is requested:
1. Checks the docket page for a server-side Print/PDF endpoint.
2. Otherwise strips Tapestry navigation chrome, injects print CSS, and tries local engines in order: `weasyprint` (Python) → `weasyprint` (CLI) → `wkhtmltopdf` → headless `chromium` → `pandoc` + (`weasyprint` | `typst` | `wkhtmltopdf`).
3. If no PDF engine is installed, saves a print-ready `.print.html` file (usable with `--open` and Android's native Print-to-PDF dialog).

---

### 3. Interactive Search & Case Viewer (`tui` / `interactive` / `i`)

```bash
# Start guided interactive search
nmcourts tui

# Launch pre-seeded with a search query
nmcourts tui --last "Jaramillo" --first "Amadeo" --county bernalillo

# Use numbered terminal picker instead of fzf
nmcourts tui --no-fzf
```

Inside the active case viewer:

| Key | Action |
| :--- | :--- |
| `v` | Re-open full docket Markdown in pager (`bat` / `less`) |
| `s` | Jump to a specific section (Case Summary, Parties, Charges, Hearings, Register of Actions) |
| `m` / `h` / `j` | Save Markdown, Raw HTML, or JSON to `~/.cache/nmcourts/exports/` |
| `p` | Export Print/PDF (with optional `termux-open` prompt) |
| `b` / `n` / `q` | Back to results / New search / Quit |

---

### 4. Headless DOM Inspection (`probe`)

Inspect live Tapestry form fields, hidden tokens, and `<select>` option values without a browser:

```bash
nmcourts probe --tab name   # Options: name | case | dwi
jq '.forms[] | {id, action, fields: [.fields[] | {tag, type, name}]}' ~/.cache/nmcourts/probe.json
```

---

## Local Cache & Artifacts

All runtime state is stored under `~/.cache/nmcourts/`:

* `cookies.txt` — Persisted `MozillaCookieJar` (`JSESSIONID`).
* `probe.json` — Latest DOM inspection dump from `nmcourts probe`.
* `last_response.html` — Raw HTML snapshot written when `--debug-html` is passed.
* `exports/` — Default directory for saved `.md`, `.json`, `.html`, and `.pdf` docket exports.

---

## Legal & Rate-Limiting Notice

Data on `caselookup.nmcourts.gov` is subject to **NMSA 1978, § 14-3-15.1** and the New Mexico Judiciary's terms of use. Keep `--delay` at `>= 1.0` second and avoid automated bulk scraping that degrades public court infrastructure.

