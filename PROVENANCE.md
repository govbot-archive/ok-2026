# Provenance: Oklahoma 2026 Regular Session

This repo is the archive of one finished legislative session: **Oklahoma 2026 Regular Session**
(OpenStates session id `2026`, 2026-02-02 to 2026-05-29). It holds only that session's folder:

    country:us/state:ok/sessions/2026/

| | |
|---|---|
| Bills | 6,011: 6,006 from the source commit below + 5 from the July 2026 archive |
| Files | 49,459 |
| Bills with roll-call votes | 2,334 |
| OpenStates' count when copied | 6,006 (API 2026-11-28) |
| Added from the July 2026 archive | 5 bills OpenStates stopped returning mid-session, from [`govbot-history/ok-legislation`](https://github.com/govbot-history/ok-legislation/tree/50520d8860b1bef121b72186ea0142d3370e2dcf) @ `50520d88` (2026-07-15): HB9001, HB9002, HB9003, HB9004, HB9005 |
| Copied from | [`govbot-history/ok-legislation-data`](https://github.com/govbot-history/ok-legislation-data) (until 2026-11-27: `govbot-data/ok-legislation`) |
| Source commit | [`49d47870150d2a977e0245873fca647626111cd6`](https://github.com/govbot-history/ok-legislation-data/tree/49d47870150d2a977e0245873fca647626111cd6) (2026-11-27T20:27:02+00:00) |
| Copied on | 2026-11-29 |

**Full git history** (when each bill, action and vote was first seen) is in the source repo above, not here.
The raw OpenStates scrapes it was built from are in [`govbot-history/ok-legislation-scraper`](https://github.com/govbot-history/ok-legislation-scraper).

To check this copy against its source:

    git clone https://github.com/govbot-history/ok-legislation-data.git src
    git -C src checkout 49d47870150d2a977e0245873fca647626111cd6
    diff -r src/country:us/state:ok/sessions/2026 country:us/state:ok/sessions/2026   # no output: identical; "Only in" lines for the 5 July-archive bills

**The 5 July-archive bills** were in the old one-file-per-entry layout. They were converted
the way every live repo was on 2026-11-25: `backfill_logs.py` replayed the raw scrapes in
`govbot-history/ok-legislation-scraper`, so **`first_seen` = the date of the first scrape that had the item**,
then `convert_logs.py` folded the old log files into `action_logs.jsonl` / `vote_event_logs.jsonl`.

Data license: CC BY 4.0 (credit Govbot, Chi Hack Night). Made by
[chihacknight/govbot](https://github.com/chihacknight/govbot).
