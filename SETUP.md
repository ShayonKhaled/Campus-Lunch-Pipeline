# Setup

This guide walks through setting up the Campus Lunch Pipeline on a self-hosted environment. The instructions assume Proxmox as the infrastructure host and that services (n8n, PostgreSQL) run inside Debian/Ubuntu VMs or LXC containers provisioned on Proxmox.

Summary (high level)
- PostgreSQL: create database and run `database/schema.sql`.
- n8n: import workflows and configure credentials (Gmail OAuth2, Gemini API key, PostgreSQL, Discord webhook).
- There is no fetcher service. The menu PDFs are public documents on the student portal, so n8n downloads them itself with an HTTP Request node.

Prerequisites
- An n8n instance (v2.8+ recommended).
- PostgreSQL database accessible by n8n.
- A Discord webhook, a Gemini (Google AI Studio) API key, and a Gmail account for the scraper.

1) Database

1.1 Create database (example)

```bash
# on the DB host as postgres user
createdb campus_lunch
```

1.2 Apply schema

```bash
psql -d campus_lunch -f database/schema.sql
```

Notes:
- If `schema.sql` contains `OWNER TO postgres`, run as a superuser or remove/adjust ownership lines.
- For testing you can load example seed data (see `database/seed.sql` if present).

2) n8n workflows

2.1 Import

In n8n: `Workflows` → `Import from file` → import `n8n-workflows/workflow-1-menu-scraper.json`,
`n8n-workflows/workflow-1-menu-scraper-kameoka.json`,
`n8n-workflows/workflow-1-menu-scraper-halal.json` and
`n8n-workflows/workflow-2-discord-poster.json`.

2.2 Configure credentials

- Gmail OAuth2: create credentials in n8n and test Gmail search node.
- Gemini API key: add as a header credential (`x-goog-api-key`) for the `Extract Menu` / `Extract Menu (Gemini)` nodes and verify one returns JSON.
- PostgreSQL: create credential to connect to the `campus_lunch` database.
- Discord webhook: add as credential or store webhook URL in n8n credentials (do not hardcode in the JSON files).

2.3 Test runs

- Open this week's menu email, copy the portal link for a campus, and post it to that
  campus's ingest webhook — this exercises fetch, extraction, parse and insert in one go:

```bash
curl -X POST http://<n8n-host>:5678/webhook/ingest-uzumasa \
  -H 'Content-Type: application/json' \
  -d '{"token":"wfl-ingest-7f3a91c2","url":"https://sportal.c1.kuas.ac.jp/documents/d/students/<doc>"}'
```

- Run `workflow-2-discord-poster` manually (or feed it sample data) and confirm Discord receives the formatted message.

3) Notes on the menu source

- The weekly email links each campus menu as a document on
  `https://sportal.c1.kuas.ac.jp/documents/d/students/…`. Those document URLs answer
  anonymously with `application/pdf` (verified 2026-11-21); only the portal root
  redirects to `login.microsoftonline.com`.
- Before 2026-11-20 the same email linked SharePoint (`kyotogakuen1-my.sharepoint.com`)
  files that needed an authenticated browser session. That fetcher
  (`playwright-api/`) has been removed; see `CHANGELOG.md` if you ever need it back.
