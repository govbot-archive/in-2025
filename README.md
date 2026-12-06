# Indiana legislature: 2025 Regular Session (2025)

**A finished legislative session, archived.** 2025-01-09 to 2025-04-29 (OpenStates' dates).
Part of [Govbot](https://github.com/chihacknight/govbot), open, version-controlled
U.S. legislation data built from OpenStates scrapes (Chi Hack Night).

## What this repo is
One session's bills, scraped once after the session ended (2026-11-29), when Govbot moved to one
repo per session (Nov 2026). It was `govbot-data/in-2025` until it moved here; its git history is that
scrape and the text extraction after it. Nothing here is scraped again. Corrections are made as visible
commits until the repo is locked read-only.

| | |
|---|---|
| This session's data, with its full git history | this repo |
| The raw scrape it was built from | [govbot-archive/in-2025-scraper](https://github.com/govbot-archive/in-2025-scraper) |
| Current sessions | [govbot-data](https://github.com/govbot-data) |
| Where this data came from | [PROVENANCE.md](PROVENANCE.md) |

## Known gaps
- Bill text for only 299 of the 1,489 bills: the other 1,190 bills' documents are PDFs without a text layer (scanned pages), so no text could be extracted. Reading them needs OCR, which is later work, as a correction.
- 2 bills in OpenStates' bulk export are not here: HC 1 and SC 1, the Organization Day concurrent resolutions of November 2024. OpenStates' Indiana scraper didn't return them.

## Layout
`country:us/state:in/sessions/2025/bills/{bill id}/`
- `metadata.json`: the bill (title, sponsors, actions, versions, sources)
- `action_logs.jsonl`: one line per action. `first_seen` is when Govbot first scraped it (2026-11-29 for every action here: the session was scraped once, after it ended).
- `vote_event_logs.jsonl`: one line per roll call. A vote can appear more than once; the last line per `id` is the current one.
- `files/`: bill text (PDFs and web pages) and its extracted text, for the bills that have them

## Licence
Data: CC BY 4.0. Credit "Govbot (Chi Hack Night)".
