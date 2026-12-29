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
# Start guided interactive hub (Name, Case #, Recent Searches, Bookmarks, Saved Exports)
nmcourts tui

# Launch pre-seeded with a search query (accepts the same filters as `search`)
nmcourts tui --last "Jaramillo" --first "Amadeo" --county bernalillo --court-type D --category CR

# Open a single docket directly in the interactive viewer
nmcourts docket "D-202-CR-202500655" -i

# Use paged numbered terminal picker instead of fzf
nmcourts tui --no-fzf
```

Interactive highlights (zero extra dependencies; Termux portrait-friendly):
* **Adaptive Layout:** Scales columns and paging to terminal width/height; respects `NO_COLOR` and writes all UI/prompts to `stderr`.
* **Results Browser:** Client-side filtering, sorting (date, case #, court, title), on-demand portal pagination (`[m]` / `Ctrl-L`), and batch export of visible results.
* **Persistent History & Bookmarks:** Re-run recent searches and star cases locally (`~/.cache/nmcourts/history.json`, `bookmarks.json`).
* **Session Docket Cache:** Re-opening a viewed case in the same session is instant (press `r` to refresh from the portal).
* **Optional Tool Integration:** Automatically uses `fzf` (with keybindings), `bat`/`batcat` (or `less`), `termux-clipboard-set` / `pbcopy` / `wl-copy` / `xclip`, and `termux-open` / `termux-open-url` / `xdg-open` when installed.

Inside the results browser (`fzf` / paged menu):

| `fzf` Key | Menu Key | Action |
| :--- | :--- | :--- |
| `Enter` | `#` | Open selected docket |
| `Ctrl-F` | `/` | Filter loaded results by keyword |
| `Ctrl-S` | `s` | Sort results (date, case #, court, title) |
| `Ctrl-L` | `m` | Load next page from portal (when available) |
| `Ctrl-E` | `e` | Batch-export visible results |
| `Ctrl-B` | *(from hub)* | Browse bookmarked cases |
| `Ctrl-R` | `r` | Reset filter & sort |
| `Ctrl-O` | `f` | Toggle `fzf` / paged numbered menu |
| `Ctrl-N` | `b` / `n` | New search / back to hub |
| `Esc` | `q` | Back / Quit |

Inside the active case viewer:

| Key | Action |
| :--- | :--- |
| `v` | Re-open full docket Markdown in active pager |
| `w` | Switch active pager (`bat`, `glow`, `frogmouth`, `mdcat`, `less`, `more`, custom) & ANSI mode |
| `s` | Jump to a specific section (`fzf` or numbered list) |
| `/` | Keyword search across all docket sections, tables, and notes |
| `m` / `h` / `j` / `c` | Save Markdown, Raw HTML, JSON, or Clean HTML to `~/.cache/nmcourts/exports/` |
| `p` / `e` | Export Print/PDF (with viewer prompt) / Export any format to a custom path |
| `k` | Toggle bookmark (with optional note) |
| `y` / `o` | Copy case # or URL to clipboard / Open source URL in browser |
| `r` | Refresh docket from portal (bypass session cache) |
| `b` / `n` / `q` | Back to results / New search / Quit |

#### Pagers, ANSI Color & Environment Variables

`nmcourts` supports `bat`/`batcat`, `glow`, `frogmouth`, `mdcat`, `less`, `most`, `more`, `plain`, or any custom command (including a `{file}` placeholder for file-based viewers).

```bash
# View with glow or frogmouth (uses a temp .md file automatically)
nmcourts tui --pager glow
NMCOURTS_PAGER=frogmouth nmcourts docket "D-202-CR-202500655" -i

# Keep bat syntax coloring while piping to less -R
nmcourts tui --pager less --keep-ansi

# Strip ANSI color sequences for plain pagers (e.g. more, busybox less)
NMCOURTS_PAGER=more NMCOURTS_STRIP_ANSI=1 nmcourts tui
nmcourts docket "D-202-CR-202500655" -i --pager less --strip-ansi

# Use bat's native BAT_PAGER integration
BAT_PAGER="less -SRFX" nmcourts tui --pager bat
```

**Pager precedence:** `--pager` (or in-session `[w]` / hub `[6]`) → `NMCOURTS_PAGER` → `PAGER` → auto-detect (`bat` → `batcat` → `glow` → `less` → `more`).

**ANSI mode precedence:** `--strip-ansi` / `--keep-ansi` → `NMCOURTS_STRIP_ANSI` (`1`/`true`/`yes`/`on` or `0`/`false`/`no`/`off`) → `NO_COLOR` → `auto`. In `auto` mode, `bat` and native Markdown pagers (`glow`, `frogmouth`, `mdcat`) render normally and `less` gets `-R`. In `keep` mode, non-Markdown pagers (`less`, `most`, custom) receive `bat --color=always` output when `bat` is installed.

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
* `history.json` — Recent interactive searches (last 20 unique queries).
* `bookmarks.json` — Starred/bookmarked cases with optional notes.
* `probe.json` — Latest DOM inspection dump from `nmcourts probe`.
* `last_response.html` — Raw HTML snapshot written when `--debug-html` is passed.
* `exports/` — Default directory for saved `.md`, `.json`, `.html`, and `.pdf` docket exports.

---

## Legal & Rate-Limiting Notice

Data on `caselookup.nmcourts.gov` is subject to **NMSA 1978, § 14-3-15.1** and the New Mexico Judiciary's terms of use. Keep `--delay` at `>= 1.0` second and avoid automated bulk scraping that degrades public court infrastructure.

