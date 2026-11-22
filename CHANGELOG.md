
# Change Log
All notable changes to this project will be documented in this file.
 
The format is based on [Keep a Changelog](http://keepachangelog.com/)
and this project adheres to [Semantic Versioning](http://semver.org/).
 
## [Unreleased]
### Added
- **Feed a menu link straight into the scraper when the email is missing.** The
  week of 2026-11-09 never arrived — nothing in the inbox, `in:anywhere`, or spam
  for eight days — so the Saturday run re-scraped 2026-11-02..06 and the new week
  had no data at all (the bot posted nothing on the Monday, and Tuesday's only
  row was the monthly Halal dish). Both weekly workflows now carry a second
  trigger that takes a SharePoint link and runs the normal pipeline — fetch,
  Gemini extraction, parser, replace-by-date insert:

  ```bash
  curl -X POST http://192.168.40.53:5678/webhook/ingest-kameoka \
       -H 'Content-Type: application/json' \
       -d '{"token":"wfl-ingest-7f3a91c2","url":"<sharepoint link>"}'
  ```

  `ingest-uzumasa` for the other campus. The link may be a `/shared?…&id=…`
  viewer URL or a `:b:/r/…` viewer URL; both are converted to the download
  endpoint. The token is checked in the `Extract PDF URL` node and is committed
  with the workflow — it only permits writing that campus's menu rows.

### Changed
- **The menus moved to the student portal, so the SharePoint dance is gone.** The
  2026-11-20 email linked `https://sportal.c1.kuas.ac.jp/documents/d/students/…`
  instead of `…sharepoint.com/…`, and every run that morning died on it
  (`no PDF attachment and no SharePoint link`, `No SharePoint links found`). Those
  document URLs answer anonymously — measured 2026-11-21: `200 application/pdf`,
  186 KB / 359 KB / 1.24 MB, `%PDF-1.7`, no cookies, no `User-Agent`, no warm-up
  navigation — while only the portal *root* still redirects to
  `login.microsoftonline.com`. All three scrapers now read the portal anchors
  instead of the SharePoint ones: `Download PDF` is a plain
  `GET {{ $json.pdfUrl }}` returning a binary file, and `Decode PDF` turns that
  binary into the `base64Pdf` the extractor already expects. `Decode PDF` also
  refuses anything that does not start with `%PDF`, so a portal that starts
  answering with a login page fails loudly instead of feeding Gemini HTML.
  Campus classification follows the anchor text (`Uzumasa Campus Menu`,
  `Uzumasa Halal Friendly Menu`, `Kameoka Campus Menu`) before the slug, because
  the Halal sheet keeps its upload date in the URL while listing several weeks.
  The ingest webhooks take any link as-is, and a mail that still carries
  SharePoint links fails with a message that says so.
- **The Halal workflow gained a `Webhook (ingest)` trigger** (`/webhook/ingest-halal`)
  so all three sheets can be fed a link the same way; it was the only one without.
- **The committed workflow JSON is now the deployed one.** The Uzumasa and Kameoka
  files in this repo were missing the attachment fallback that the live instance
  has had since 2026-11-13 (`Gmail: Get Full Message`, `Has Attachment?`,
  `Download Attachment`, `Decode PDF`), so importing them would have quietly
  dropped a working code path. The attachment path is kept: the 2026-11-13 mail
  carried the sheets as attachments rather than links.

### Removed
- `playwright-api/` (Express + Playwright fetcher, `save-session.js`,
  `test-session.js`), `docs/sharepoint-session-renewal.md`, and the `menu-fetcher`
  systemd service. Nothing authenticates against SharePoint any more, so there is
  no browser session left to renew. The service is still in git history
  (`git log -- playwright-api`) should the university ever move back.

### Fixed
- **A fenced Gemini reply aborted a run after the scrape had succeeded.** The
  Uzumasa parser's ```json-fence fallback was written with double-escaped regexes
  (`\\s`, `[\\s\\S]`), so it could never match and the run died on
  `Unexpected token '`', "```json …"` — after the PDF had been fetched and the
  model paid for. All three parsers now strip a ```json fence before parsing, and
  the bogus fallback is gone.
- **Halal dates across the new year were stored a year early.** The sheet lists
  1/5 and 1/7 after 12/24; the model dated those rows `2026-01-05` / `2026-01-07`
  and the backfill wrote them as two rows for last January. The Halal parser now
  rolls a `menu_date` that is more than 30 days in the past forward by a year (a
  menu is never a month old), and the two bad rows were deleted.

### Known issue
- On a week whose Kameoka sheet has **no Live Kitchen section**, the prompt's
  fixed list of sections leads the model to report the ¥450 A La Carte bowl as a
  Live Kitchen item, and it returned one Set A price as null. A webhook
  re-scrape of such a week should be checked against the sheet; 2026-11-09 was
  transcribed from the PDFs by hand for that reason.

### Fixed
- **Kameoka prices were never extracted.** The prompt listed the fields the model
  must return and `price` was not among them, even though a rule further down
  asked for one. The schema is what the model follows, so `dish.price` was always
  undefined and every Kameoka row was stored with `price = NULL` — and Kameoka has
  no fallback price table, so its menus posted without any figures. `price` is now
  in the schema. Uzumasa is left alone: it has no scraped price by design and the
  bot derives its prices from the campaign tiers.
- **Rows could be stored under campus `Unknown`.** The Kameoka and Halal output
  parsers fell back to the literal `'Unknown'` when the campus reference was not
  available, which produces rows the bot cannot match to any subscriber. Each
  workflow now uses its own campus as a constant.
- **A subject-line change made the scrapers re-scrape the previous week.** On
  2026-10-30 the weekly email's subject became "レストランのランチメニュー &
  「さらに70円引き」キャンペーンの実施について", so the searches' exact phrase
  `レストランのランチメニューについて` stopped matching it. The search fell back to
  the previous week's email — still inside `newer_than:14d` — and the 10-31 runs
  re-wrote 2026-10-26..30 instead of the coming week: Kameoka inserted the same
  menu again under campus `'Unknown'` (the unique key includes campus, so nothing
  collided) and Uzumasa wrote nothing at all, while the week of 2026-11-02 was
  never stored and the bot had no menu to post on Monday. All three scrapers now
  search `subject:ランチメニュー`, which both subject lines share, and the word is
  short enough to survive the campaign clause changing again.
- **A stale scrape now fails loudly instead of writing.** The Uzumasa and Kameoka
  parsers throw when the newest extracted `menu_date` is outside
  `today-1 .. today+14`, which is what a wrong-email match looks like. The Halal
  workflow is exempt: it deliberately scrapes weeks ahead.
- **A cold download request reported a healthy session as expired.** The saved
  `storageState` carries the Microsoft sign-in (`ESTSAUTHPERSISTENT`), not
  SharePoint's own cookie: `FedAuth` is issued by the SSO redirect chain when the
  browser visits the site. Fetching the file as the very first request never ran
  that chain, so the in-page fetch either failed outright or landed on the login
  page — reported as "Session expired" while the session was perfectly good
  (measured 2026-11-03: cold = failure, after visiting the site = 1.29 MB
  `application/pdf`). The fetcher now warms the context up on the SharePoint
  origin first and only then checks for `FedAuth`/`rtFa`.
- **The fetcher saved the OneDrive page and called it a PDF.** The 2026-11-02 email
  switched from guest links (`:b:/g/personal/…?e=…`, where `?download=1` works
  anonymously) to viewer links (`:b:/r/personal/…/onedrive.aspx?id=…`), which serve
  the OneDrive viewer page for `?download=1`. The fetcher returned that HTML as
  `success: true, base64Pdf`, Gemini rejected it with a bare 400 "invalid
  argument", and nothing was stored. It now converts a viewer link to
  `download.aspx?SourceUrl=<server-relative path>`, verifies the payload really
  starts with `%PDF`, and answers 502 with a plain explanation otherwise. The
  same deploy also needs an interactive `save-session.js` on the fetcher VM: the
  saved Microsoft session was expired, which is why only guest links still
  worked.

- **The Halal scraper had stopped storing anything.** Its poster covers a whole
  month, so every run re-sent dates that were already stored. The insert node was
  configured to match on `id`, Postgres raised the other constraint
  (`unique_dish`), and the entire multi-row INSERT aborted — with the error
  returned as item data, so the execution still reported success. All three
  workflows now write through one `INSERT … ON CONFLICT` statement, packed into a
  single base64 parameter (`Pack rows`), and each run first deletes the days in
  its own payload — scoped to the campus (and, for Halal, to category `Halal`) —
  so a re-parse cannot accumulate variants like "Chicken Curry" and "Chicken
  Curry (with Salad)". That also cleaned 22 stale duplicate rows out of
  `menu_items` (1950 → 1928).
- Note on re-scrapes: a fresh parse can come back with `price = NULL` for a dish
  it priced last time. The row keeps what was scraped; the bot still renders a
  price from the last known one for that menu slot.

## [1.1.0] - 2026-06-14
### Added
- Halal menu scraper workflow (`workflow-1-menu-scraper-halal`) for Uzumasa campus
  - Extracts the Halal-friendly PDF link from the weekly email using two-pass English-preferred keyword search (`"Halal"` → `"ハラル"`)
  - Claude-powered extraction: Tuesday and Thursday only, one dish per day
  - Hardcoded values: `category: "Halal"`, `subcategory: "Halal"`, `price: 400`
  - Inserts into existing `menu_items` table with unique constraint dedup

## [1.0.0] - 2026-05-15
- Initial release — project created.
- Included:
  - n8n workflows for scraping and Discord posting
  - Playwright API (Express) to fetch SharePoint PDFs
  - Claude extraction + PostgreSQL storage
  - Docs: SETUP.md, ARCHITECTURE.md, sharepoint-session-renewal.md
  - Systemd service and helper scripts for session management
- Notes: No functional changes since initial commit.

