# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Campus Lunch Pipeline is a self-hosted n8n automation pipeline that reads a university's weekly lunch menu out of an email (Gmail), extracts structured data from the linked PDFs with the Gemini API, stores it in PostgreSQL, and posts daily menu updates to a Discord channel. It is built for a specific Japanese university setup and runs on Proxmox infrastructure with Debian/Ubuntu VMs.

## Architecture

```
[Gmail (weekly email with public portal PDF links)]
         |
         v
[n8n Workflow 1: menu-scraper] -- (triggers Saturdays)
  1. Gmail Search node → finds the weekly menu email
  2. Code node → picks this campus's link out of the email body (or an attachment)
  3. HTTP Request node → GETs the PDF from sportal.c1.kuas.ac.jp
  4. Gemini node → extracts structured JSON from the PDF
  5. PostgreSQL node → upserts parsed menu items into menu_items
         |
         v
[PostgreSQL: menu_items table]
         |
         v
[n8n Workflow 2: discord-poster] -- (triggers Mon-Fri, 9:00 JST)
  1. PostgreSQL node → queries today's menu by menu_date
  2. Code/Function node → formats the Discord message embed
  3. Discord node → posts to channel via webhook
```

Since 2026-11-20 the menu PDFs live on the student portal
(`https://sportal.c1.kuas.ac.jp/documents/d/students/…`) and those document URLs answer
anonymously, so there is **no fetcher service and no authenticated session** anywhere in
this pipeline: the `Download PDF` node is a plain HTTP GET. (Before that date the email
linked SharePoint files and a Playwright service with a saved Microsoft `storageState`
fetched them; that service has been removed — see `CHANGELOG.md`.)

## Key Files

- `n8n-workflows/workflow-1-menu-scraper.json` — Uzumasa campus, weekly (Saturday trigger)
- `n8n-workflows/workflow-1-menu-scraper-kameoka.json` — Kameoka campus, weekly (Saturday trigger)
- `n8n-workflows/workflow-1-menu-scraper-halal.json` — Halal sheet (Uzumasa kitchen), weekly
- `n8n-workflows/workflow-2-discord-poster.json` — posts daily menu to Discord (Mon-Fri trigger)
- `database/schema.sql` — PostgreSQL schema (`menu_items` table, indexes, unique constraint)

Each scraper workflow also exposes a POST webhook (`/webhook/ingest-uzumasa`,
`/webhook/ingest-kameoka`, `/webhook/ingest-halal`) that takes
`{"token": "wfl-ingest-7f3a91c2", "url": "<menu link>"}` and runs the same fetch →
extract → parse → insert path. Use it when the weekly email is missing or arrives late.

## Commands

```bash
# Trigger a scrape by hand (no email needed)
curl -X POST http://192.168.40.53:5678/webhook/ingest-uzumasa \
  -H 'Content-Type: application/json' \
  -d '{"token":"wfl-ingest-7f3a91c2","url":"https://sportal.c1.kuas.ac.jp/documents/d/students/<doc>"}'

# Database — initialize
createdb campus_lunch
psql -d campus_lunch -f database/schema.sql

# Database — verify schema applied
psql -d campus_lunch -c "\d menu_items"

# Check that a portal link is still public (200 + application/pdf expected)
curl -sSI https://sportal.c1.kuas.ac.jp/documents/d/students/<doc> | head -3
```

n8n exposes a REST API; workflows can be listed, updated and run against it with an
`X-N8N-API-KEY` header (`/api/v1/workflows`, `/api/v1/executions?includeData=true`).
That is the fastest way to see why a run failed without opening the UI.

## Important Constraints

- **Never push to GitHub without asking first.** Always get explicit permission before running `git push` or any command that pushes to the remote repository.
- **Workflows are edited in the n8n UI/API.** The JSON files here are the deployed definition: after changing one, update the live workflow too, or the two drift apart (they did — the committed Uzumasa/Kameoka files were missing the attachment-fallback nodes until 2026-11-21).
- **Both campuses supported**: Uzumasa and Kameoka campuses are each processed by their own scraper workflow. The Kameoka menu uses a different layout (SET A/B, LIVE KITCHEN, CURRY A/B/C, RAMEN, SIDE DISH A/B/C/SALAD) and its scraper prompt reflects that. The Kameoka sheet is a picture-only PDF with no text layer — extraction has to stay vision-based.
- **The Halal sheet is a rolling multi-week sheet** (it lists every Halal day for months), and its URL keeps the upload date rather than the menu week (`11-17-1-7-halal-lunch-menu`). Do not derive the week from the slug.
- **No seed data**: the database schema has no seed data — the `menu_items` table starts empty and is populated by the first scraper run.
- **Deduplication**: the unique constraint `unique_dish` is on `(campus, menu_date, dish_name, subcategory)` — insertions that match all four columns will conflict. The workflows delete the dates they are about to write and then upsert, so a re-run replaces its own days.
- **menu_date format**: the `menu_date` column is `varchar(10)`, not a proper `date` type. The poster workflow queries with `CURRENT_DATE::text` — both must agree on the string format (likely `YYYY-MM-DD`).
