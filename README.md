# Playwright Async JS Scraper

> Scrapes **JavaScript-rendered pages** with automatic pagination using Playwright's async API. Handles sites where `requests` + BeautifulSoup returns an empty page because content is injected by JS.

---

## Why Playwright instead of BeautifulSoup?

```
requests.get(url) → returns skeleton HTML with no quote content
                    (JS hasn't run yet — DOM is empty)

Playwright        → launches real Chromium, waits for JS to execute,
                    reads the fully-rendered DOM
```

Traditional scrapers fail silently on JS-heavy sites. This scraper waits for the DOM to stabilize before extracting, making it reliable against React, Vue, Angular, and plain JS pagination.

---

## What It Does

- Navigates a JS-rendered quote listing page
- Paginates through all pages by clicking the **Next** button (JS-injected on each load)
- For each quote: extracts **text**, **author**, **tags**
- Visits each author's detail page to enrich with **birth date**, **birth location**, **bio**
- Deduplicates author lookups (each author fetched once regardless of quote count)
- Outputs to **CSV** and **JSON**

---

## Pipeline

```
[1] Launch headless Chromium via Playwright async API
[2] Navigate to target URL, wait for networkidle
[3] Extract all visible quote cards from the DOM (via page.evaluate)
[4] Click "Next" → wait for new content → repeat until no Next button
[5] Enrich each unique author via their detail page
[6] Write output/quotes.csv + output/quotes.json
```

---

## Usage

```bash
pip install -r requirements.txt
playwright install chromium

# Scrape all pages (headless)
python scraper.py

# Scrape first 3 pages only
python scraper.py --max-pages 3

# Watch the browser while scraping (useful for debugging)
python scraper.py --headless false

# Custom output filename
python scraper.py --out my_quotes
```

### Output schema

| Field | Description |
|-------|-------------|
| `text` | The quote text |
| `author` | Author name |
| `tags` | Pipe-separated tag list (CSV) / array (JSON) |
| `born_date` | Author birth date (from detail page) |
| `born_place` | Author birth location |
| `bio_snippet` | First 200 chars of author bio |

---

## Key Engineering Decisions

**`wait_until="networkidle"`** — waits for all JS network requests to settle before reading the DOM, preventing race conditions on slow-loading pages.

**`page.evaluate()`** — runs JavaScript directly in the browser context to read the DOM. Faster and more reliable than mapping Playwright locators for bulk extraction.

**Author deduplication** — authors appear in multiple quotes. The scraper caches each author lookup in a dict keyed by name, so a 100-quote dataset with 20 unique authors makes exactly 20 detail-page requests, not 100.

**Headless toggle** — `--headless false` launches a visible browser window. Essential for debugging sites with bot-detection that behaves differently in headless mode.

---

## Requirements

- Python 3.10+
- `playwright` (Chromium downloaded automatically via `playwright install chromium`)

No API keys required. This scraper targets [quotes.toscrape.com](https://quotes.toscrape.com/js/) — a sandbox site built specifically for practicing JS scraping.
