# OurCrib

Free, open-source, self-hosted apps for home and family — encrypted at rest, no ads, no third-party tracking, and built to run side by side on your own hardware or on our free Canadian-hosted instances.

## Apps

| App | What it does | Docs | Hosted (free, in Canada) | Containers |
| --- | --- | --- | --- | --- |
| [**CribTracker**](https://github.com/ourcrib/cribtracker) | Care log & home tracker — feeds, diapers, sleep, growth, milestones, appointments, pets, household inventory, and home maintenance, with an embedded MCP server. | [www.cribtracker.ca](https://www.cribtracker.ca) | [my.cribtracker.ca](https://my.cribtracker.ca) | `ghcr.io/ourcrib/cribtracker/{api,web}` |
| [**CribList**](https://github.com/ourcrib/criblist) | Daily lists & visual Kanban project boards — private when you want them, shared with the household when you need them, with offline sync, templates, wishlists, and calendar sync. | [www.criblist.ca](https://www.criblist.ca) | [my.criblist.ca](https://my.criblist.ca) | `ghcr.io/ourcrib/criblist/{api,web}` |

## Principles

- **Your data stays yours.** Every family gets its own encrypted SQLite/SQLCipher database, full JSON export/restore, and zero telemetry.
- **Same code everywhere.** The hosted instances run the exact same Apache-2.0 code you self-host — no paywalled features.
- **Built to sit together.** Apps share a design language, encryption model, and non-overlapping default ports so one small server can run the whole suite.

## Community & Support

- **Chat:** [Join the Discord](https://discord.gg/3jHqNgrxWF)
- **Sponsor:** [GitHub Sponsors](https://github.com/sponsors/stewartshea) or a one-time tip on [Ko-fi](https://ko-fi.com/sheastewart0494)
- **License:** [Apache-2.0](https://www.apache.org/licenses/LICENSE-2.0)
