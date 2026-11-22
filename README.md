# Campus Lunch Pipeline

![Status](https://img.shields.io/badge/status-stable-green)
![License](https://img.shields.io/badge/license-MIT-blue)
![n8n](https://img.shields.io/badge/built%20with-n8n-orange)

A self-hosted automation pipeline that scrapes a university's weekly lunch menu from email, extracts structured data using Gemini, stores it in PostgreSQL, and posts daily menu updates to a Discord channel.

Built for my university's specific email and student-portal setup. If you want to adapt it for another institution, the architecture is reusable but the credentials, email parsing logic, and PDF structure will likely need changes. Please treat this as a reference implementation rather than a drop-in solution.

![alt text](/assets/discord-screenshot.png)

---
## How It Works
The cafeteria sends a weekly email every Friday containing links to the week's PDF menus on the student portal (`sportal.c1.kuas.ac.jp`). Those document links are public — no sign-in, no Microsoft session — so fetching one is a plain HTTP GET. This pipeline picks the email up and handles the rest automatically.


```
[University Email]
      |
      v
[n8n: Gmail Search] --> [n8n HTTP Request: Fetch portal PDF]
      |
      v
[Gemini API: Extract menu as JSON]
      |
      v
[PostgreSQL: Store menu items]
      |
      v
[n8n: Daily Discord Poster @ 11am JST]
```

Two n8n workflows handle the work. The first runs on Saturdays to scrape and store the week's menu. The second runs Monday through Friday at 9 AM JST to query that day's menu and post it to Discord.

[![Workflow 1 — Node flow](assets/workflow-1.png)](assets/workflow-1.png)

*Figure: Node layout for Workflow 1 (click to view full-size).*


[![Workflow 2 — Node flow](assets/workflow-2.png)](assets/workflow-2.png)

*Figure: Node layout for Workflow 2 (click to view full-size).*

---

## Tech Stack

| Component | Technology |
|---|---|
| Workflow automation | n8n |
| PDF fetching | n8n HTTP Request (public portal PDFs) |
| AI extraction | Gemini (Google AI Studio) |
| Database | PostgreSQL |
| Notifications | Discord webhook |
| Infrastructure | Proxmox |

---

## Project Structure


```
campus-lunch-pipeline/
├── assets/
│   ├── discord-screenshot.png
│   ├── workflow-1.png
│   └── workflow-2.png
├── n8n-workflows/
│   ├── workflow-1-menu-scraper.json            # Uzumasa
│   ├── workflow-1-menu-scraper-kameoka.json    # Kameoka
│   ├── workflow-1-menu-scraper-halal.json      # Halal
│   ├── workflow-2-discord-poster.json
│   └── README.md
├── database/
│   ├── schema.sql              # Table definition and indexes
│   └── README.md
├── SETUP.md
├── CHANGELOG.md
├── CONTRIBUTING.md
├── LICENSE
├── README.md
└── image.png
```

---

## Prerequisites

Before setting up, you will need:

- An n8n instance (v2.8 or later)
- PostgreSQL (any recent version)
- A Gemini API key (Google AI Studio)
- A Discord webhook URL
- A Gmail account that receives the weekly menu email

---

## Setup

Full setup instructions are in [SETUP.md](./SETUP.md). At a high level:

1. **Database** -- run `database/schema.sql` against a PostgreSQL instance to create the `menu_items` table.
2. **n8n workflows** -- import the workflow JSON files into n8n and configure the required credentials (Gmail OAuth2, Gemini API, PostgreSQL, Discord webhook).

> Note: there is no fetcher service to run and no browser session to renew. The portal serves the menu PDFs anonymously, so n8n downloads them itself.

---

## Known Limitations

- **Kameoka campus now supported.** Both Uzumasa and Kameoka campuses are scraped via separate n8n workflows (`workflow-1-menu-scraper.json` and `workflow-1-menu-scraper-kameoka.json`).
- **The menu links still have to arrive by email.** If student affairs stops mailing the week's links there is nothing to scrape; the `ingest-*` webhooks exist for that case (see CHANGELOG).
- **Curry Set is stored once per weekday** even though it is the same item all week.

---

## Roadmap
- [x] Add halal-friendly menu items
- [ ] Improve error handling & observability for n8n workflows 
- [x] Add support for Kameoka campus
- [ ] Deduplicate recurring weekly items like the Curry Set



---

## Contributing

This is a personal project built for a specific university setup, but adaptations for other institutions are welcome. If you run into a bug or want to suggest an improvement, open an issue and it will be reviewed within a few days.

See [CONTRIBUTING.md](./CONTRIBUTING.md) for basic guidelines.

---

## License

MIT. See [LICENSE](./LICENSE) for details.