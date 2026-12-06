# Provenance: Indiana 2025 Regular Session

This repo is the archive of one finished legislative session: **Indiana 2025 Regular Session**
(OpenStates session id `2025`, 2025-01-09 to 2025-04-29). It holds only that session's folder:

    country:us/state:in/sessions/2025/

| | |
|---|---|
| Bills | 1,489 |
| Bills with roll-call votes | 352 |
| Roll-call votes | 1,009 |
| Bills with extracted text | 299 |
| Checked against | OpenStates' bulk export (generated 2025-12-29): 1,491 bills, of which this repo has 1,489 (see Known gaps); its 1,009 roll-call votes all match |
| Scraped | run [46249214210](https://github.com/govbot-archive/in-2025-scraper/actions/runs/46249214210), 2026-11-29, on a GitHub-hosted runner through Govbot's proxy: OpenStates' `in` scraper, `bills` |
| Raw scrape | [`govbot-archive/in-2025-scraper`](https://github.com/govbot-archive/in-2025-scraper) @ [`a11575ca`](https://github.com/govbot-archive/in-2025-scraper/tree/a11575ca33bae5b38b7fbff6b537856a13f032a0) |
| Formatted | run [46252136686](https://github.com/govbot-archive/in-2025/actions/runs/46252136686), Govbot's formatter (`actions/format`) at [`c254de99`](https://github.com/chihacknight/govbot/tree/c254de996cd164a123d0a7739968c4c5d13cc50a) |
| Moved here | 2026-12-06: this repo from `govbot-data/in-2025`, the scraper repo from `govbot-openstates-scrapers/in-2025-scraper` |

**How it was built**

- Govbot's `jurisdictions.yml` listed this session as a one-off pair ([chihacknight/govbot#337](https://github.com/chihacknight/govbot/pull/337)); `jurisdictions.py apply`
  created `govbot-openstates-scrapers/in-2025-scraper` and `govbot-data/in-2025`.
- One manual scrape ran after the session had ended, and the formatter wrote its bills into the repo.
  `first_seen` says when Govbot saw an item, not when it happened (every action and vote carries its own date):
  2026-11-29 throughout.
- The extract-text workflow then downloaded each bill's text and extracted it into `files/`.
- Before the move, `.github/workflows/` was removed from this repo and the scraper repo, so nothing runs in
  either any more. Both moved to govbot-archive with their full git history.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
