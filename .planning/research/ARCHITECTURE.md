# Architecture Research

> **Since this was written (2026-12-27):** PROJECT.md and REQUIREMENTS.md win wherever they differ. The only machine is this one (Linux Mint 22.3, X11, NVIDIA RTX 3060); "test machine" means it. The earlier product's code is deleted and cannot be reused.

**Domain:** Single-user Linux desktop app with self-refilling media feeds (TikTok, Redgifs, Gelbooru, YouTube), built-in viewer, saved library
**Researched:** 2026-12-26
**Confidence:** MEDIUM overall. Site listing facts marked "verified" were read from the installed yt-dlp source (2026.11.23) or probed against the live site (HIGH). The structure itself is design reasoning, not yet built.

This document is independent of toolkit and language. SQL is SQLite. Pseudocode is Python-like.

## Standard Architecture

Systems of this kind (booru and feed downloaders such as Hydrus subscriptions, self-hosted channel archivers) have the same skeleton: a list of saved queries, a per-site lister, a permanent record of every post seen, a download queue, and a media store. What differs here is that downloading is driven by viewing (keep-ahead) and most files are temporary (leave-behind). So the permanent record of posts is the centre of the design, and everything else is derived from it.

### System Overview

```
┌──────────────────────────────────────────────────────────────────────┐
│ UI (UI thread)                                                        │
│   Feed editor        Viewer (live feed, library)        Library view  │
└───────────┬───────────────────────────▲──────────────────────────────┘
            │ commands and queries      │ events (serializable messages)
┌───────────▼───────────────────────────┴──────────────────────────────┐
│ Engine (one thread; the only writer of the database)                  │
│   Live feed policy:  advance, save, replenish, prune                  │
│   Source scheduling: weighted draw, which listing to walk next        │
│        │                    │                      │                  │
│   ┌────▼─────┐        ┌─────▼──────┐        ┌──────▼──────┐           │
│   │ Filters  │        │   Store    │        │ Media files │           │
│   │ (pure)   │        │  (SQLite)  │        │ cache, lib  │           │
│   └──────────┘        └────────────┘        └─────────────┘           │
└───────────┬───────────────────────────▲──────────────────────────────┘
            │ jobs                      │ results, progress
┌───────────▼───────────────────────────┴──────────────────────────────┐
│ Workers (background threads; no database access)                      │
│   list a page        read one post's details        fetch files       │
│        Site adapters: gelbooru | redgifs | youtube | tiktok           │
│        Site session: browser cookies, HTTP, per-site rate gate        │
└──────────────────────────────────────────────────────────────────────┘
```

### Component Responsibilities

| Component | Owns | Talks to | Must not |
|-----------|------|----------|----------|
| UI | Windows, editing, playback, key handling | Engine only, by commands and events | Open the database, touch media paths it was not handed, call a site |
| Engine | Item state transitions, live feed policy, draw, job dispatch | Store, Filters, Media files, Workers | Do network I/O or long file I/O on its own thread |
| Filters | Parsing lines, argument types, evaluation, splitting into listing and local check | Nothing (pure; takes declarations and metadata) | Know any site by name |
| Store | Schema, constraints, queries | SQLite | Contain policy beyond invariants |
| Media files | Cache directory, library moves, startup sweep | Filesystem | Decide what to delete |
| Site adapter | Argument declarations, listing, post details, fetching | Site session, yt-dlp or HTTP | Read the database, evaluate filters, choose names or order |
| Site session | Cookies from the user's browser, HTTP client, rate limit and backoff per site | Browser profile (read only), network | Persist cookies |

## Recommended Project Structure

```
grabit/
├── ui/          # windows, viewer, feed editor, library view
├── engine/      # command loop, events, live feed policy, draw, scheduling
├── store/       # schema, constraints, queries
├── media/       # cache layout, commit to cache, move to library, sweep
├── filters/     # tokenizer, parser, types, evaluator, planner
└── sites/       # contract, session (cookies, rate gate), one module per site
```

- `filters/` and `engine/` run without a window, so the whole feed behaviour is testable headless with a fake site, and then against the real sites.
- `sites/` is the only place a site's name appears.
- Live feed policy sits in its own module inside `engine/`. That is the whole provision for other feed types (see "Keeping other feed types open").

## The Live Feed Engine

### Data model in one sentence

A **post** is what a site has (metadata, shared). An **item** is one feed's relationship to one post (state). There is exactly one item per (feed, post), it is never deleted while the feed exists, and that row is the "never repeat" memory.

### Item states

| State | Meaning | Files | `queue_seq` | `viewed_seq` |
|-------|---------|-------|-------------|--------------|
| `candidate` | Listed, not downloaded | none | none | none |
| `fetching` | Claimed: details being read and/or files downloading | temporary directory only | none | none |
| `ready` | Downloaded, unviewed (the queue) | cache | set | none |
| `viewed` | Has been shown, not saved | cache | set | set |
| `saved` | In the library | library | set | set |
| `gone` | Never to be offered again (`pruned` or `unavailable`) | none | kept | kept |

There is deliberately no `rejected` state. Whether a post passes the filters is computed from its current metadata and the current filter lines every time it matters. A filter edit, or a post that has since gained views, therefore takes effect with nothing to migrate.

### Transitions (complete list)

| # | From | To | Trigger | Done in the same transaction |
|---|------|----|---------|------------------------------|
| 1 | (none) | `candidate` | A listing returns a post this feed has no item for | insert post, item, sighting |
| - | any | same | A listing returns a known post | update post metadata, add sighting; state untouched |
| 2 | `candidate` | `fetching` | Unviewed count below keep-ahead and the draw picks it | none |
| 3 | `fetching` | `ready` | Files complete, checked playable, renamed into the cache | assign `queue_seq`, record files |
| 4 | `fetching` | `candidate` | Temporary failure; or details show the filters do not match; or app restart | set `not_before` and attempt count on failure |
| 5 | `fetching` | `gone` | Site says the post no longer exists or cannot ever be fetched | reason `unavailable` |
| 6 | `ready` | `viewed` | Shown as the current item for the first time | assign `viewed_seq`, set feed's current item, prune (transition 9) |
| 7 | `ready` | `candidate` | Filter edit or source removal means it no longer matches (proposed; see Open decisions) | drop files |
| 8 | `viewed` | `saved` | Save button | insert library record |
| 9 | `viewed` | `gone` | Older than the leave-behind window | reason `pruned` |

`saved` and `gone` are terminal. There is no unsave: PROJECT.md does not ask for one.

### Counting rules

- **Unviewed = `ready` + `fetching`.** Counting downloads in flight is what stops over-downloading.
- **Replenish:** while unviewed < keep-ahead and a source has an eligible candidate, claim one. So a feed holds exactly keep-ahead items ahead of the current one whenever its sources can supply them.
- **Leave-behind:** keep the newest M rows with state `viewed`, ordered by `viewed_seq`. `saved` items are a different state, so they are excluded without a special case. The current item is viewed, so it is one of the M, which is the literal reading of PROJECT.md. M is therefore at least 1.

```sql
-- runs only inside transition 6
UPDATE items SET state='gone', gone_reason='pruned'
WHERE id IN (SELECT id FROM items WHERE feed_id=? AND state='viewed'
             ORDER BY viewed_seq DESC LIMIT -1 OFFSET ?);
```

### Navigation

- **Previous:** the item with state `viewed` or `saved` and the next lower `viewed_seq`. Pruned items are `gone`, so they are stepped over. At the oldest kept item, Previous is disabled.
- **Next, while back in history:** the next higher `viewed_seq` among `viewed` and `saved`.
- **Next, at the newest:** the lowest `queue_seq` among `ready` (transition 6). If there is none, the viewer stays where it is and shows that it is waiting.
- Going back changes only the current pointer. It never reorders history and never prunes. Pruning happens only on a first view, when the current item is by definition the newest, so the item on screen cannot be deleted. A lowered leave-behind setting takes effect at the next first view.
- `queue_seq` is assigned when a download **finishes**, not when it is claimed, so a slow long video never blocks the images behind it. The weighted proportions are fixed at claim time and are unaffected.

### Making forbidden states impossible

| Forbidden | Prevented by |
|-----------|--------------|
| A viewed item offered again | `UNIQUE(feed_id, site, post_id)`, rows never deleted, transition trigger has no path back from `viewed`, `saved`, `gone` |
| A saved item auto-deleted | Prune selects only `state='viewed'`; trigger has no `saved -> gone` |
| Two downloads of one item | Claim is a single state change made by the single engine thread |
| `ready` without a playable file | Commit protocol: download to temp, check it, rename, then set `ready` |
| A new item inheriting an old item's cache directory | `AUTOINCREMENT` item ids |
| State and sequence columns disagreeing | `CHECK` constraints (below) |
| Two app instances filling the same feed | Exclusive lock on the data directory; a second launch raises the running window |

```sql
CREATE TRIGGER item_starts_candidate BEFORE INSERT ON items
WHEN NEW.state <> 'candidate'
BEGIN SELECT RAISE(ABORT, 'items start as candidate'); END;

CREATE TRIGGER item_transitions BEFORE UPDATE OF state ON items
WHEN NOT (
     (OLD.state='candidate' AND NEW.state='fetching')
  OR (OLD.state='fetching'  AND NEW.state IN ('ready','candidate','gone'))
  OR (OLD.state='ready'     AND NEW.state IN ('viewed','candidate'))
  OR (OLD.state='viewed'    AND NEW.state IN ('saved','gone')))
BEGIN SELECT RAISE(ABORT, 'illegal item transition'); END;
```

### Crash and restart

Treat quitting and crashing as the same path: the app may stop at any instant, and startup runs a short reconcile before the UI opens. No other recovery code exists.

| Stopped during | On disk / in DB | Startup action |
|----------------|-----------------|----------------|
| Download | `fetching`, partial temp files | `fetching -> candidate`; delete the temp directory |
| After rename, before `ready` commit | `fetching`, a cache directory | Same; the sweep removes the directory |
| After prune commit, before file delete | `gone`, a cache directory | Sweep: delete every cache directory whose item is not `ready` or `viewed` and has no pending library move |
| Save, before the move finished | `saved`, library record with `moved=0` | Finish the move, set `moved=1` |
| Feed deletion | Rows gone, directories left | Same sweep |

The order is always: the database commit states the intent, then files follow for deletions and saves; files come first, then the commit, for downloads. Either way the only possible residue is something the reconcile finishes or removes. Keep the cache in the app's **data** directory, not `~/.cache`, because cache cleaners would break `ready`.

## Weighted Shuffle over Lazily Paged Sources

### The draw

For each free keep-ahead slot, independently:

1. Take the feed's sources that have at least one **eligible candidate** now (passes that source's filters, or is Unknown and its details have not been read yet; and `not_before` has passed).
2. Pick one with probability `weight / sum of those weights`.
3. Claim that source's newest eligible candidate.

Do not build a shuffled playlist in advance. A per-slot draw needs no state, survives edits to sources and weights instantly, and a dry source simply is not in the draw, which is exactly "goes quiet". Inject the random generator so tests are repeatable.

To keep restrictive sources from being under-represented only because their matches are slower to find, listing runs ahead of demand: each source is topped up to a small buffer of eligible candidates (start with 5).

A post found by two sources of one feed is one item with two sightings. It is shown once.

### Walking a listing

A source's filter lines compile to one or more **listings** (below). Each listing has two walks:

| Walk | Direction | Runs when | Stops when | Persisted |
|------|-----------|-----------|------------|-----------|
| Backfill | From newest towards oldest | The source's buffer is low | The listing ends | `tail_cursor`, `tail_done` |
| New-post check | From newest towards known | On app start, on opening the feed, then on a backoff timer | A run of K entries already seen by an **earlier** walk (start with one page) | `walk_no`, `head_cursor` |

- Each sighting records the walk number that first saw it. "Known" for stopping means seen by an earlier walk, so an interrupted check resumes or restarts without leaving a gap.
- Require a run of K, not the first known entry: pinned posts sit at the top of some profiles.
- Back off a listing that yields nothing new (for example 15 minutes doubling to 24 hours). A new post resets it. A source is never marked dead.
- Cap the pages one top-up may walk (for example 10), then wait before continuing. Otherwise a filter that matches nothing pages a whole site at full speed.
- Listings with no time order (relevance-ranked search) cannot use the K-run stop; a new-post check reads a fixed number of pages.

### Cursors per site

| Site | Listing roots available | Cursor | Metadata in the listing | Evidence |
|------|------------------------|--------|-------------------------|----------|
| Gelbooru | tag search (HTML post list) | `id:<N` in the tag query; stable and resumable | 42 per page; each thumbnail carries all tags, score, rating. Uploader and date need the post page | Probed live 2026-12-26 (HIGH) |
| Redgifs | user, tag search (`api.redgifs.com/v2`, anonymous temporary token as the web player uses) | page number; new posts shift pages, which the unique key absorbs | uploader, date, duration, views, likes, tags, sizes | yt-dlp source (HIGH); `hasAudio` field is third-party reported (LOW) |
| YouTube | channel Videos, Shorts, Streams tabs; search | yt-dlp yields a lazy sequence with **no exposed resumable cursor**: resume by re-walking from the top and skipping known | id, title, duration, approximate view count, live status. Upload date only approximate (`approximate_date`) | yt-dlp source (HIGH) |
| TikTok | user profile; **tag, sound and search listing are not available in yt-dlp** (tag extractor marked broken, no search extractor) | millisecond timestamp, newest first; resumable | per video: date, duration, views, likes, description with hashtags | yt-dlp source (HIGH) for structure; whether user listing works reliably today is unverified (an open failure was reported in January 2026) |

So the adapter contract must allow `resume_token = None`, and TikTok hashtag or word sources are new listing code with real feasibility risk.

## The Filter Language

### Do not use Python's parser

"Python syntax with implied strings" cannot be parsed with `ast`. Verified on this machine: `tags == 1girl`, `re:zero in tags` and `yu-gi-oh! in tags` are syntax errors; `fate/stay_night` parses as division, `saber_(fate)` as a function call, `posted >= 2026-01-05` is a syntax error and `posted >= 2026-12-26` is subtraction. Write a small tokenizer and recursive-descent parser. It is about a hundred lines, and it never evaluates anything.

```
line      := or
or        := and ('or' and)*
and       := not ('and' not)*
not       := 'not' not | '(' or ')' | predicate
predicate := ARG op VALUE  |  VALUE ('in' | 'not' 'in') ARG
op        := '==' | '!=' | '<' | '<=' | '>' | '>='
VALUE     := quoted string | run of non-space characters, with balanced parentheses kept
```

The tokenizer is position-dependent: where a value is expected it takes the whole run, so `saber_(fate)` is one value while `(a == b)` still groups. The `in` / `not in` form and "quotes only for values with spaces" are in PROJECT.md as agent proposals awaiting the user.

### Declarations are data

Each adapter declares its arguments; parsing, type checking, refusal messages and editor suggestions all come from the declaration.

| Type | Operators | Value examples |
|------|-----------|----------------|
| text (exact) | `==` `!=` | `redlettermedia` |
| words (in title / metadata) | `in` `not in` | `cat` |
| tag set | `in` `not in` | `blue_hair` |
| choice | `==` `!=` | `short`, `video`, `stream` |
| count | all six | `1000` |
| duration | all six | `90`, `10m` |
| date | all six | `2026-01-05` |
| flag | `==` `!=` | `yes`, `no` |

A line that names an unknown argument, a disallowed operator or an ill-typed value is rejected when the filter is saved. A source is therefore never stored in an invalid state, and nothing downstream handles bad filters.

### Splitting into listing and local check

Two rules make this simple and correct:

1. **The local check is the authority.** The whole filter is evaluated on the post's metadata before download.
2. **What the site is asked only has to return a superset.** Pushing a predicate to the site is an optimization, never the enforcement.

Planning:

1. AND all lines together and normalize to a list of alternative branches (disjunctive normal form; hand-written filters are tiny).
2. For each branch choose a **root**, the thing the site can be asked to list (uploader, then tag, then search words). Only positive predicates can be roots.
3. Push down whatever else the site supports for that root (Gelbooru: every tag, `-tag`, `score:>=`; YouTube: which tab).
4. The source's listings are the union of the branches' listings. `uploader == a or uploader == b` becomes two listings with no special case.
5. A branch with no root: refuse the source with the reason (listed in PROJECT.md as proposed).

An argument the site can answer but metadata cannot confirm (a relevance search) is declared `site-only`: true locally, and refused under `not`.

### Three-valued evaluation

Listing metadata is partial. Evaluate with True, False, Unknown (Kleene logic):

- **False:** skip, nothing downloaded or probed.
- **True:** eligible; download.
- **Unknown, details not yet read:** eligible; on claim, read the post's details first, then evaluate again. If it is not True now, transition 4 returns it to `candidate` with the richer metadata, and it is not claimed again.

A field the site does not provide at all stays Unknown after the details read, and an Unknown post whose details are complete (`fields_complete`) is not eligible, so it is never downloaded or probed twice. `not` cannot turn missing data into a match. This single mechanism covers YouTube dates, Gelbooru uploader and date, and anything similar, with no per-site branches in the engine.

For approximate listing values (YouTube views and dates), the adapter must report them as Unknown near a boundary, or simply as Unknown, so the exact value decides.

## The Source Interface

Sites differ only in declarations and listing code.

```python
class Site(Protocol):
    name: str
    arguments: Mapping[str, ArgSpec]        # data: type, operators, choices, can_be_root

    def listings(branch: Branch) -> list[Listing] | Refusal
        # pure: what to ask the site; Listing is an opaque, stable string plus ordering

    def pages(listing, resume: str | None, session) -> Iterator[Page]
        # Page(entries=[Entry(post_id, page_url, posted_at, fields)], resume: str | None)
        # newest first where the site allows it; fields may be partial

    def details(post: PostRef, session) -> Fields
        # the complete fields for one post

    def fetch(post: PostRef, into: Dir, session, progress, cancel) -> list[MediaFile]
        # MediaFile(name, kind); more than one file means a gallery

    # errors are one of: Gone (permanent), Retry(after), NeedsLogin
```

Rules that keep it narrow:

- Adapters store **post ids and page URLs, never media URLs**. CDN links are signed and expire while items wait as candidates; `fetch` resolves them at the moment of download.
- Adapters never see feeds, items, weights or the database.
- Field names are the argument names, so the evaluator needs no mapping.
- yt-dlp is an implementation detail inside an adapter (Redgifs, YouTube, TikTok). Gelbooru is plain HTTP: read the post page, check the host, and download without following redirects. The `cachedir`-off, redacting logger and cancel-from-progress-hook handling in `backends/ytdlp.py` also carry over.
- `NeedsLogin` surfaces on the source as "log in to this site in your browser". The session reads cookies from the browser profile when needed (yt-dlp's `extract_cookies_from_browser` covers Firefox and Chromium-family) and never writes them to the database or logs.

## Keeping Other Feed Types Open

Build nothing for them. Two cheap placements are enough:

- Live-only settings and the current pointer live in a `live_feeds` table, not in `feeds`.
- `advance`, `save`, `replenish` and `prune` live in one live-feed module. Listing, filtering, fetching, the post records and the library know nothing about keep-ahead.

A later feed type adds a table and a module. No strategy interface, registry or type column is needed now, and designing one for a type nobody has described would be guesswork.

## Keeping the GUI Responsive

| Runs on | Work | Rule |
|---------|------|------|
| UI thread | Drawing, input, playback control | Never touches network, database or large files |
| Engine thread | Every state transition, one command or result at a time | Each step is a short transaction; a Next press is answered at once because the next item is already on disk |
| Listing workers | One per site at a time | Behind the site's rate gate |
| Fetch workers | 2 or 3 downloads in parallel; cross-filesystem library copies | One slot effectively stays useful for short items while a long video downloads |
| Subprocesses | ffmpeg, ffprobe, yt-dlp's JavaScript runtime | Spawned by the workers |

- Workers are functions from a job to result messages. They do not write the database, so SQLite has one writer and there are no lock races.
- Threads are enough: the work is I/O-bound and playback libraries bring their own threads. If the UI toolkit turns out not to share a language with the engine, or parsing causes visible stutter, move the engine and workers into a child process. Because UI and engine already exchange only serializable messages, nothing else changes.
- Cancellation is cooperative (progress hook). On quit, do not wait for downloads; startup reconcile handles it.
- Failures back off per site so one broken site never stalls the others.

### Data Flow

```
Next pressed -> UI: advance(feed)
  Engine: one transaction: ready->viewed, current pointer, prune
  Engine -> UI: current item (file paths, metadata)
  Engine: delete pruned directories; replenish(feed)

replenish(feed): while ready+fetching < keep_ahead:
    draw source -> claim candidate -> fetch job
  any source with buffer low -> listing job

listing result -> Engine: upsert posts, items, sightings; save cursor -> replenish
fetch result   -> Engine: rename into cache; fetching->ready -> replenish -> UI: queue changed
save pressed   -> Engine: viewed->saved + library record -> move files -> moved=1
```

`replenish` is level-triggered: it compares what should exist with what does, and it is safe to call at any time (after every command, every result, a timer tick, startup). There are no in-memory queues to restore.

## Storage

### Schema outline

```sql
feeds        (id, name)
live_feeds   (feed_id PK -> feeds, keep_ahead CHECK >= 1, leave_behind CHECK >= 1,
              current_item_id -> items)
sources      (id, feed_id -> feeds, site, weight CHECK > 0)
filter_lines (source_id -> sources, position, text)              -- the text is the truth
listings     (id, source_id -> sources, query, tail_cursor, tail_done,
              head_cursor, walk_no, next_check_at, fail_count, last_error)

posts        (site, post_id, page_url, posted_at, uploader, title,
              fields JSON, fields_complete, fetched_at,  PK(site, post_id))

items        (id INTEGER PRIMARY KEY AUTOINCREMENT, feed_id -> feeds, site, post_id,
              state, queue_seq, viewed_seq, gone_reason, attempts, not_before,
              UNIQUE(feed_id, site, post_id),
              UNIQUE(feed_id, queue_seq), UNIQUE(feed_id, viewed_seq),
              CHECK (state IN ('candidate','fetching','ready','viewed','saved','gone')),
              CHECK (state='gone' OR (queue_seq IS NOT NULL) = (state IN ('ready','viewed','saved'))),
              CHECK (state='gone' OR (viewed_seq IS NOT NULL) = (state IN ('viewed','saved'))),
              CHECK ((gone_reason IS NOT NULL) = (state='gone')))
sightings    (item_id -> items, listing_id -> listings, walk_no, PK(item_id, listing_id))
item_files   (item_id -> items, ordinal, name, kind, bytes)

library      (site, post_id, saved_at, directory, moved,  PK(site, post_id))
library_files(site, post_id, ordinal, relative_path, kind, bytes)
settings     (key, value)                  -- library folder, browser choice
```

Notes:

- Index `items(feed_id, state)` and `sightings(listing_id)`.
- The library has no foreign key to feeds or items. Deleting a feed never touches saved things.
- Editing filter lines keeps the listings whose query is unchanged, cursors included, and replaces the rest.
- Removing a source removes its listings and sightings. Items stay: a candidate with no sighting is never eligible, and viewed items keep their memory.
- Store the whole sanitised site metadata, tags included, in `fields` JSON, so "what the site knew" is kept and later library filtering can be built from it. Strip cookies, headers and signed URLs before storing.
- Items are lightweight rows; hundreds of thousands are fine.
- Version the schema from the first release (`PRAGMA user_version`); the user's library records must survive upgrades.
- Use WAL mode and foreign keys on.

### Media cache and library folder

| | Cache | Library |
|---|-------|---------|
| Location | App data directory | Folder the user chooses |
| Layout | `cache/<item_id>/<ordinal>.<ext>`; temp in `cache/tmp/<item_id>/` | `<site>_<post_id>.<ext>`; a gallery is a folder `<site>_<post_id>/` |
| Owner | App only; swept at startup | The user's ordinary files; the app never sweeps or deletes here |
| Lifetime | Until pruned or saved | Permanent |

- Library names are deterministic from site and post id, so repeating an interrupted move writes the same path and leaves no duplicate. A friendlier name (uploader, title) may be added; the id must stay in it.
- The move may cross filesystems: copy to a temporary name in the library, rename without overwriting, then remove the source.
- Saving a post already saved from another feed marks the item `saved` and writes nothing new.
- Store paths relative to the library folder.

## Scaling Considerations

One user. The limits are the sites, the disk and long-running data.

| Concern | Small | Large | Response |
|---------|-------|-------|----------|
| Item rows | hundreds | 500k+ after years | Indexes above. If evaluating many non-matching candidates per draw becomes measurable, cache verdicts per filter revision |
| Cache size | keep-ahead + leave-behind items per feed | Long videos make this many GB | Count limits are what PROJECT.md specifies; show the size in the UI before considering anything else |
| Feeds | 1 to 3 | dozens | Global fetch concurrency is fixed; the open feed gets priority |
| Site requests | a few | many sources per site | The per-site gate and backoff already serialize them |

**First to break:** a site changes and its listing fails. The adapter boundary keeps the fix local, and the UI must show the source as failing, which is different from dry.
**Second:** rate limiting or blocking from deep walks. The page cap and backoff address it.

## Anti-Patterns

| Anti-pattern | Why wrong | Do instead |
|--------------|-----------|------------|
| Tracking history as "files present in a folder" or a downloads log separate from the queue | Deleting files forgets posts, so items repeat | The item row is permanent; files are a consequence of state |
| Boolean columns `downloaded`, `viewed`, `saved`, `deleted` | Sixteen combinations, most illegal, all needing handling | One `state` column with constraints and a transition trigger |
| Storing filter verdicts as item state | Filter edits and changed view counts leave stale verdicts | Compute from current metadata |
| Treating the site query as the filter | Sites ignore, approximate or cap query terms | Query returns a superset; local check decides |
| A pre-shuffled playlist, or a persisted download queue | Stale after any edit; a second source of truth to repair | Per-slot draw; level-triggered replenish |
| Listing a whole creator or tag before the first download | Minutes of waiting and rate limits | Lazy pages with a small buffer |
| Downloading straight to the final cache path | A crash leaves a half file that looks ready | Temp, check, rename, commit |
| Persisting media URLs | They expire | Persist post id and page URL |
| Using Python `eval` or `ast` for filters | Fails on real tags; `eval` also executes input | Own parser |
| A separate daemon or HTTP API between UI and engine | Nothing in PROJECT.md needs it | One app, message boundary inside it |

## Integration Points

### External Services

| Service | Pattern | Gotchas |
|---------|---------|---------|
| Gelbooru | HTML list and post pages over HTTP, `fringeBenefits=yup` cookie, `Referer` on file requests | Deep `pid` offsets are limited, so page with `id:<N`. A tag sort other than id would break that cursor; keep id order |
| Redgifs | Adapter calls the v2 web endpoints (yt-dlp has user and search paging to crib from) | Token expires and must be refreshed; galleries are not handled by yt-dlp's extractor |
| YouTube | yt-dlp flat extraction for listing, full extraction for details, download with ffmpeg merge | Flat entries are partial; details are one slow request per post, so filter on listing fields first |
| TikTok | yt-dlp user listing and video download, with browser cookies | No tag or search listing; yt-dlp returns only audio for photo posts (measured earlier), so galleries need other code |
| User's browser | Read cookies on demand | Profile selection; Chromium cookies need the desktop keyring |

### Internal Boundaries

| Boundary | Communication | Notes |
|----------|---------------|-------|
| UI and Engine | Commands in, events out, plain data | The only path; keeps toolkit choice free |
| Engine and Workers | Job and result messages | Workers hold no state that must survive |
| Engine and Filters | Direct pure calls | Declarations passed in |
| Workers and Sites | The `Site` contract | Contract-test each adapter against the real site early |

## Suggested Build Order

Dependencies: state schema and engine loop come before any feed behaviour; the site contract needs one real site to be shaped by; video playback is independent of listing and can be proven separately.

0. **Two spikes, before committing to phases that depend on them.** (a) Video and GIF playback in the chosen toolkit, installed and removed on this machine. (b) TikTok listing: user profiles with browser cookies, and whether any hashtag or search listing works at all.
1. **First feed you can go through (the thing to try).** One feed, one Gelbooru source, tag filters, viewer for images and GIFs, Next and Previous, keep-ahead, leave-behind, never repeat, survives restart, one-step install. Contains the full item state machine, the parser for tags, the engine thread and lazy paging. Gelbooru is first because it needs no login and no detail reads, its cursor is stable, and download code exists.
2. **Save and library.** Save button, library folder, stored metadata and tags, browsing the library in the same viewer. Small, and it completes the core value.
3. **Video and several sources.** Redgifs, video playback, multiple sources with weights, several feeds, new-post checks and dry-source backoff. Full filter grammar with `or` and multiple listings.
4. **YouTube.** Long videos and seeking, shorts/videos/streams, the Unknown-then-details path (build it here unless Gelbooru uploader filtering pulls it into phase 1), unresumable cursor.
5. **TikTok.** Browser cookies, user listing, photo galleries, hashtag or word listing as far as spike (b) allows.

Start the headless engine tests in phase 1 with a fake site so restart and crash behaviour can be checked by stopping the engine between any two steps, then run the same feed against the real Gelbooru in the same phase.

**Phases needing their own research:** TikTok (highest risk), playback (toolkit), YouTube search ordering and listing fields. Gelbooru and the engine itself are well understood.

## Open Decisions for the User

These change behaviour and PROJECT.md does not settle them. Recommended answer first.

1. **Does leave-behind include the item on screen?** Yes (literal reading): leave-behind 10 is the current item and 9 behind it.
2. **After editing filters, are queued items that no longer match removed?** Yes; otherwise the next keep-ahead items ignore the edit. They return to `candidate`, unviewed.
3. **Order within one source:** newest first.
4. **Which feeds fill while the app is running?** All, the open one first (literal reading of keep-ahead).
5. **Does the library view show only what grabit saved, or every file in the folder?** Only what grabit saved.
6. **Unsave or delete from the library:** not in v1; the files are ordinary and the view lists only those still present.

## Sources

- `.planning/PROJECT.md` (requirements)
- Installed yt-dlp 2026.11.23 source: `extractor/redgifs.py`, `extractor/tiktok.py`, `extractor/youtube/_tab.py`, `cookies.py` (HIGH)
- Live probe of `gelbooru.com/index.php?page=post&s=list`, including `id:<N` paging, 2026-12-26 (HIGH)
- Python `ast` run on sample filter lines, 2026-12-26 (HIGH)
- https://github.com/mikf/gallery-dl/blob/master/gallery_dl/extractor/gelbooru.py (confirms `id:<` keyset paging; it uses the keyed API, which this project does not) (MEDIUM)
- https://hydrusnetwork.github.io/hydrus/getting_started_subscriptions.html (stop on already-seen block, per-run caps) (MEDIUM, from search summary)
- https://github.com/yt-dlp/yt-dlp/issues/15506 (TikTok user listing failure report) (LOW)
- https://github.com/Redgifs/api/wiki (token flows) (MEDIUM, from search summary)

---
*Architecture research for: grabit live media feeds*
*Researched: 2026-12-26*
