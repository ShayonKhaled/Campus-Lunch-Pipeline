# n8n Workflows

This folder contains the n8n workflows that run everything. Import these JSON files into your n8n instance and configure the credentials described below.

Workflows
- `workflow-1-menu-scraper.json` — Uzumasa campus. Runs weekly (Saturday) to find this week's menu link in the email, download the PDF from the student portal, send it to Gemini for extraction, and insert parsed menu items into PostgreSQL.
- `workflow-1-menu-scraper-kameoka.json` — Kameoka campus, same shape with a Kameoka-specific prompt (the sheet is picture-only).
- `workflow-1-menu-scraper-halal.json` — Halal sheet for the Uzumasa kitchen. A rolling multi-week sheet, so it writes weeks ahead.
- `workflow-2-discord-poster.json` — Runs Monday–Friday at 9:00 JST to query today's menu from PostgreSQL and post a formatted message to Discord.

All three scrapers also expose a POST webhook for when the email is missing:

```bash
curl -X POST http://<n8n-host>:5678/webhook/ingest-uzumasa \
  -H 'Content-Type: application/json' \
  -d '{"token":"wfl-ingest-7f3a91c2","url":"<menu link>"}'
```

`ingest-kameoka` and `ingest-halal` for the other sheets. The token is checked in the
extract node; it only permits writing that sheet's rows.

Required credentials
- Gmail OAuth2 — used by the scraper workflows to access the weekly menu email.
- Gemini API key — used to extract structured JSON from the PDF (model referenced in the workflows is `gemini-3.5-flash`), sent as an `x-goog-api-key` header credential.
- PostgreSQL — a connection to the `campus_lunch` (or your chosen) database and a user with INSERT/SELECT privileges.
- Discord webhook — used by the poster workflow to send messages. Use n8n credentials or environment variables; do not hardcode webhook URLs in the workflow JSON.

No fetcher service is involved. The menu PDFs are public documents on
`sportal.c1.kuas.ac.jp`, and the `Download PDF` node is a plain HTTP GET.

Import and quick-start

1. In n8n, go to `Workflows` → `Import from file` and import each JSON file.
2. Add credentials in n8n for Gmail, Gemini, PostgreSQL, and Discord.
3. Post this week's portal link to an `ingest-*` webhook to produce a first set of rows.

See `SETUP.md` for detailed deployment and credential configuration steps.
