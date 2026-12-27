# Project Research Summary

**Project:** grabit
**Domain:** Linux desktop media-feed app: self-refilling feeds from TikTok, Redgifs, Gelbooru and YouTube, a built-in viewer and a saved library
**Researched:** 2026-12-26
**Confidence:** MEDIUM overall (HIGH for versions and for what was measured on 2026-12-26; LOW for the TikTok hashtag, search and video download routes)

**Since this was written (2026-12-27):** the owner settled the open questions below in PROJECT.md and REQUIREMENTS.md, which win wherever they differ. A source is the website and everything else is a filter parameter. The only machine is this one: Linux Mint 22.3, X11, NVIDIA RTX 3060, so every "test machine" here means it. The earlier product's code is deleted and cannot be reused.

**Scope note:** This summary is built on `.planning/PROJECT.md` (the new product, restarted 2026-12-26). The four research files were written before the restart was fully settled, and where they describe the old product (a download daemon with a Firefox extension, MCP server and API) that material is not used here. Where a report recommends something PROJECT.md does not ask for, it is marked **(suggestion)**.

---

## Executive Summary

grabit is a single desktop program: the user builds feeds, each feed draws items from one or more sources (a creator, a tag, a search, a playlist, whatever a site can list), and a live feed keeps a number of items downloaded ahead of the viewer and removes viewed items it no longer needs. Experts build this kind of system as four parts: a per-site listing adapter that pages lazily and uses a cursor, a permanent record of every post a feed has seen (that record is what makes "never show again" work), a single writer for the database that runs the item state machine, and a media viewer that plays files already on disk. Downloading is driven by viewing rather than by the user choosing downloads, so the item state machine and its crash recovery are the centre of the design.

The recommended approach, drawn from the four reports: Python 3.14 with PySide6 (Qt Widgets) and libmpv as the single viewing surface, yt-dlp for YouTube and TikTok, small hand-written listing clients for Gelbooru, Redgifs and TikTok creators, a hidden QtWebEngine page only for TikTok hashtag and search, a small filter grammar that is parsed without `ast` or `eval`, SQLite in WAL mode, and an AppImage built from a pixi environment so the test machine can install and remove it with one file. gallery-dl is not a dependency (see the disagreement table). Build order should start with spikes that prove the risky seams on real files and real sites, then a headless engine with a fake site, then one real site end to end. Gelbooru is the suggested first site because it needs no login and no detail requests and has a stable cursor.

The main risks are concentrated in three places. First, TikTok: creator listing works, but hashtag and search are not proven, and video download returned only audio in the one run that tried it, with the cause unknown. Second, silent failure: a source that is broken must show as broken, never as "nothing new", and yt-dlp degrades without errors when its optional parts are missing. Third, deletion: Save and cleanup must never race into deleting a saved file, and the library folder must never be swept. Playback on the unknown test machine (codecs, GPU, Wayland or X11, Ubuntu's user-namespace restriction for the WebEngine sandbox) is the other large unknown, and it is the first spike.

---

## Where the Reports Disagree or Are Unproven

Read this before the roadmap. PROJECT.md does not settle these points. Each row states what each report says and how strong the evidence is.

### gallery-dl

| Report | What it says | Evidence strength |
|--------|--------------|-------------------|
| STACK.md | Rejects gallery-dl outright. Gelbooru needs an API key, TikTok user listing is eager, Redgifs search is broken, YouTube is only a yt-dlp pass-through. Use own listing clients instead. | Run today (gallery-dl 1.32.23 walked TikTok pages when asked for 2 items; Gelbooru 401 without key) |
| FEATURES.md | Finding 4: "Galleries need gallery-dl or own parsing of the listing." Finding 5 says gallery-dl cannot read Gelbooru without a key. Reads gallery-dl source as a reference. | Source read (HIGH for what the code says); the "or" leaves gallery-dl open as an option |
| ARCHITECTURE.md | Uses gallery-dl only as a reference (its Gelbooru extractor confirms `id:<` paging, but uses the keyed API). Does not recommend it. | Source read, MEDIUM (web page) |
| PITFALLS.md | Cites gallery-dl's Gelbooru extractor as needing API keys. Does not recommend it. | Measured earlier |

**Position of this summary:** gallery-dl is not a dependency. TikTok photo posts are read from the listing data by grabit's own code (STACK, PITFALLS). FEATURES' "or" is the one place a live alternative is left open. Owner confirmation is not needed for the Gelbooru part (PROJECT.md rules out keys); the TikTok gallery route should be settled in the TikTok spike.

### TikTok hashtag and search

| Report | What it says | Evidence strength |
|--------|--------------|-------------------|
| STACK.md | **Hashtag: works through a browser page.** A hidden QtWebEngine page that lets TikTok's own JavaScript sign requests returned 30 posts per page over 5+ pages, anonymously. **Search: unproven.** Hidden page showed a login wall without cookies; expected to work with browser cookies; not tested. | MEDIUM for hashtag (one run, one day); LOW for search (no cookie run) |
| FEATURES.md | No tool path. yt-dlp marks hashtag broken; gallery-dl has none; unsigned hashtag call returned empty body. Hashtag lookup "needs own signed requests"; keyword search "LOW", likely needs login and signing. | Source plus live unsigned call (did not test the hidden page) |
| ARCHITECTURE.md | Tag, sound and search listing "not available in yt-dlp"; "TikTok hashtag or word sources are new listing code with real feasibility risk". | Source read (HIGH for yt-dlp; does not test the browser route) |
| PITFALLS.md | Hashtag listing fails in yt-dlp ("No working app info"); keyword search has no extractor at all; "only creators can be looked up" on TikTok today. | MEASURED for yt-dlp; does not test the browser route |

**Position of this summary:** the hashtag route through a hidden page is the only evidence of a working hashtag listing, and it is one observation. Search has no working route. The other three reports did not test the hidden-page route, so their "not possible" is about existing tools, not about the browser route. Hashtag and search need the TikTok spike with real cookies before any plan depends on them. PROJECT.md asks for hashtags and words as filters on TikTok sources, which is different: filtering a creator's posts by hashtag works with the listing (FEATURES, HIGH).

### TikTok video download (audio-only)

| Report | What it says | Evidence strength |
|--------|--------------|-------------------|
| PITFALLS.md | Every TikTok extraction tried returned audio only, even with `curl_cffi` installed in a throwaway environment. A post that was a video on 2026-10-21 returned "IP address is blocked". Cause not determined: bot scoring against this host, a yt-dlp breakage, or photo posts. | MEASURED, cause unknown |
| FEATURES.md | yt-dlp downloads only the music of a photo post, and its flat listing drops the `imagePost` marker. | Marker HIGH (source); audio-only MEDIUM (prior project measurement) |
| STACK.md | Plans "video through yt-dlp" and photo posts from listing image URLs. Does not mention the audio-only result. | Not run for download |
| ARCHITECTURE.md | "yt-dlp returns only audio for photo posts (measured earlier)." | PRIOR |

**Position of this summary:** the photo-post explanation accounts for photo posts only. It does not explain audio-only results on posts that were videos, and PITFALLS does not say whether the tried posts were photo posts. The STACK plan for video download is the one most exposed: it assumes yt-dlp works for video and has not been run. This is the first TikTok spike question: download one video post and one photo post with real cookies, and check that the result has a picture.

### Site build order

| Report | Order given | Reason given |
|--------|-------------|--------------|
| FEATURES.md (suggestion) | Redgifs, then Gelbooru, then TikTok, then YouTube | Redgifs has the richest listing (galleries, sound, tags, uploaders); Gelbooru is HTML parsing; TikTok creator and photo posts; YouTube has the most per-item cost and rate-limit risk |
| ARCHITECTURE.md | Gelbooru (phase 1), Redgifs (phase 3), YouTube (phase 4), TikTok (phase 5) | Gelbooru needs no login, no detail reads, has a stable `id:<N` cursor, and the download code already exists |
| STACK.md | No build order. Its site table lists TikTok first. Only hint: if hashtag or search fails, "ship TikTok creator sources first". | n/a |
| PITFALLS.md | No build order. "Redgifs and Gelbooru are the steadiest, YouTube needs setup, and TikTok is the riskiest." | Observed stability today |

**Position of this summary (suggestion):** start with Gelbooru, as ARCHITECTURE argues, because it has the fewest moving parts for the first end-to-end feed. Redgifs is a close second and the first site that needs video. YouTube and TikTok come last. FEATURES' Redgifs-first ordering is a reasonable alternative if the first feed should show video sooner; this is a sequencing choice for the roadmapper and the owner.

### Filter line parsing

| Report | Choice | Evidence strength |
|--------|--------|-------------------|
| STACK.md | **lark** LALR grammar (lark 1.3.1). Returns strings only; per-source tables convert and validate. Chosen because its parser can report which tokens are acceptable at the cursor, which the editor can use. Hand-written recursive descent (about 150 lines) named as the alternative if lark's errors are too vague. | Grammar parsed the sample lines correctly on 2026-12-26 (HIGH) |
| ARCHITECTURE.md | Hand-written tokenizer and recursive-descent parser, about 100 lines, position-dependent tokenizer. Lark not mentioned. | Design reasoning; not run |
| PITFALLS.md | Hand-written tokenizer and parser for exactly this grammar. No `eval`, `exec`, `compile`, or `ast`. | Measured `ast` failures (HIGH) |

**Agreed by all three:** not `ast`, not `eval`. **Disputed:** lark or hand-written. The roadmapper should choose before the filters phase. The deciding question is whether the editor needs token-level suggestions and error messages from the parser itself. This is a technical choice, not an owner question, but the grammar details (`in`, `not in`, chained comparisons, quoting) are owner questions listed below.

### Cookie reading

| Report | What it says | Evidence strength |
|--------|--------------|-------------------|
| STACK.md | Use yt-dlp's `extract_cookies_from_browser()`; covers Firefox including Flatpak and Snap, and Chromium-family browsers with keyring decryption. | HIGH (read in source) |
| PITFALLS.md | Same function copies `cookies.sqlite` but not `cookies.sqlite-wal`, so recent logins can be missing. Wrong profile chosen when several exist. Chromium-family Flatpak and Snap paths not searched. Keyring needed for encrypted cookies. | SOURCE and MEASURED (a 688 KB WAL on the dev profile) |

**Position of this summary:** STACK's HIGH rating covers the function's coverage; it does not address the WAL and profile-selection problems PITFALLS measured. Treat cookie reading as needing its own spike with a fresh login, and put it before the Sources phase.

### Other differences between the reports

| Topic | Difference | Suggested handling |
|-------|------------|--------------------|
| Leave-behind of 0 | PROJECT.md is silent. FEATURES and PITFALLS discuss leave-behind 0 (back is unavailable). ARCHITECTURE's schema requires `leave_behind >= 1`. | Owner question (below) |
| Filter edit and queued items | PITFALLS: changing a source's filters discards its unviewed queue and scan positions. ARCHITECTURE: queued items that no longer match return to candidate, unviewed. | Owner question (below) |
| Library browsing | PROJECT.md: the library is a folder that the app "can also browse with the same viewer". ARCHITECTURE recommends showing only what grabit saved. | Owner question (below) |
| Worker process or thread | STACK: run listing and downloading in a separate worker **process** (yt-dlp competes with the viewer for the interpreter lock). ARCHITECTURE: worker **threads** are enough; move to a child process only if needed. | Decide in the engine phase; a spike with the viewer running can settle it |
| yt-dlp version | STACK pins 2026.12.12 (run). FEATURES and ARCHITECTURE read 2026.11.23. PITFALLS measured 2026.10.26 on the dev machine. | Use STACK's pin; re-check all site behaviour on that version |
| Redgifs tag AND result | `tags=` returned 38 of 40 (STACK) and 39 of 40 (FEATURES) matching. | Same finding on different days; recheck when building |
| Gelbooru uploader and date | FEATURES and ARCHITECTURE: uploader and date need the post page (per item). STACK does not say. | Use per-item for uploader and date |
| Gelbooru original image | PITFALLS: the displayed image is a resized sample; download the "Original image" link. STACK does not mention it. | Add to the Gelbooru spike |

---

## Key Findings

### Recommended Stack

Summary of STACK.md (MEDIUM overall; HIGH for versions and for what was run):

- **Python 3.14, PySide6 6.12.1 (Qt Widgets)**: the window, lists, filter editor, library grid. Widgets rather than QML because the UI is forms, lists and one video surface.
- **libmpv 0.42 (conda-forge) with python-mpv 1.0.8, render API inside a `QOpenGLWidget`**: the one viewer for video, looping, seeking, GIF, WebP, AVIF and still images. `wid` embedding is ruled out because it does not work on native Wayland. Behaviour in the app is not yet run (MEDIUM).
- **FFmpeg 9.1 under mpv**: needed for animated WebP; Ubuntu 24.04's FFmpeg 6.1 cannot play it.
- **yt-dlp 2026.12.12 with `default,curl-cffi,secretstorage` extras, and deno + yt-dlp-ejs** for YouTube challenges: YouTube listing and download, TikTok creator listing and video download, cookie reading.
- **curl-cffi** for all HTTP the app makes itself (Gelbooru, Redgifs, TikTok creators, direct file downloads).
- **Own listing clients**: Gelbooru HTML (42 per page, `id:<N` paging), Redgifs (`/v2/auth/temporary`, then `/v2/gifs/search?tags=` and `/v2/users/{u}/search`), TikTok creator (`creator/item_list` with a timestamp cursor).
- **lark 1.3.1** (or hand-written; see disagreement) for filter lines.
- **SQLite via stdlib `sqlite3`**, WAL mode, `STRICT` tables, `PRAGMA user_version` for migrations. No ORM.
- **pixi** for one lockfile of native libraries and wheels; **AppImage** (static type2 runtime) for the test drive.
- **Hidden QtWebEngine page** only for TikTok hashtag and search (MEDIUM for hashtag, LOW for search).

What NOT to use: `ast`/`eval` for filters; gallery-dl; Gelbooru's `dapi` JSON API (needs a key); Redgifs `search_text` for tags (does not filter by tag); mpv `wid`; mpv's ytdl hook for feed playback (streaming would bypass keep-ahead and filters); QtMultimedia alongside libmpv (two FFmpeg builds); Tauri; SQLAlchemy; `pip`/`uv tool install` as the test-drive route.

### Expected Features

Summary of FEATURES.md (MEDIUM overall; HIGH for what listings return):

**Table stakes (from PROJECT.md):**
- Feeds with several sources, each with several filter lines; weighted shuffle; keep-ahead refill; leave-behind cleanup; never repeat a viewed item; viewer with next and previous; Save; library folder with stored metadata.

**Table stakes the report adds (suggestion):**
- Refuse an invalid argument or value at entry, with the reason. Without it, typos give silent empty feeds.
- Per-source status that separates caught up, waiting and broken, with a reason.
- State survives restart (queue, history, positions).
- Skip live, upcoming and members-only items.
- Same item from two sources in one feed shows once (dedupe on site and post id).
- Persisted volume, mute and loop choice; a fixed key map.

**Should have (differentiators):**
- One viewer blending four sites by weight; a feed that is always ready and cleans up after itself; one filter syntax across sites; Save as the only thing that keeps a file.
- Editor suggests a source's valid arguments (PROJECT.md: proposed).
- Source preview with "scanned N, matched M" (suggestion, v1.x).

**Defer or leave out:**
- Recommendations, likes, follows, bulk download, tag editing, library search, perceptual duplicate detection, conversion, notifications or background service (suggestion: leave out), accounts or API keys typed into the app, phone sync.
- Feed types other than live (design kept open; no code).

**Per-site arguments the report found (from its live checks):**
- TikTok creator: uploader (lookup), caption words, hashtags (filterable in a creator's posts, not a lookup), video or photo post, views, likes, length, post date. Sound: little value (every sampled post had music).
- Redgifs: uploader (lookup), tags in (lookup, via `tags=`), tags out (local), description keywords (no lookup), length, likes, views (order only), post date (order only), kind (lookup), sound (`hasAudio`), quality (width and height), verified (lookup), gallery.
- Gelbooru: tags in and out (lookup), rating, score, video, GIF, width and height (lookup via search syntax), uploader and date (per item, no date search).
- YouTube: uploader (channel lookup), title words (fuzzy site search, recheck locally), shorts, videos or streams (by tab), live or upcoming (streams tab), length (not on Shorts), views (rounded on tabs; not returned for Shorts by yt-dlp today), upload date (approximate; newest-first sort gone), keywords in description and tags (per item).

**Filter cost rule (suggestion):** evaluate listing fields first; request an item only for survivors; show in the editor which arguments cost a request per item.

**Viewer key map (suggestion):** Up and Down or PageUp and PageDown for items; Left and Right for seek in video and previous or next picture in a gallery; Space play or pause; M mute; `-` and `+` volume; S save; L loop; F fullscreen.

### Architecture Approach

Summary of ARCHITECTURE.md (MEDIUM; design reasoning with site facts checked):

Five modules: `ui/` (windows, viewer, editor, library), `engine/` (command loop, live-feed policy, draw, scheduling; the only writer of the database), `store/` (schema and queries), `media/` (cache layout, commit, move to library, startup sweep; decides nothing about deletion), `filters/` (parse, types, evaluate, split into listing and local check; pure), `sites/` (adapter contract, session with cookies and per-site rate gate, one module per site). Only `sites/` may name a site.

**Core model:** a *post* is what a site has (shared metadata). An *item* is one feed's relation to one post. Exactly one item per (feed, post), never deleted while the feed exists; it is the "never repeat" memory. States: `candidate`, `fetching`, `ready`, `viewed`, `saved`, `gone`. There is no `rejected` state: whether a post passes is computed from current metadata and current filter lines.

**Live-feed rules:** unviewed = `ready` + `fetching`. Replenish while unviewed is below keep-ahead. Leave-behind keeps the newest M `viewed` rows by `viewed_seq`; saved items are a different state, so they are excluded without special-casing. Pruning runs only on first view of the current item, so the item on screen cannot be pruned.

**Draw:** for each free slot, take sources that have an eligible candidate, pick one with probability proportional to weight, claim that source's newest eligible candidate. No pre-built playlist.

**Filter evaluation:** three values (True, False, Unknown, Kleene logic). Unknown with details unread: eligible, read details on claim, re-evaluate. Unknown with complete details: not eligible. `not` cannot turn missing data into a match. Local check is the authority; site query only has to return a superset.

**Forbidden states prevented in the schema:** `UNIQUE(feed_id, site, post_id)`; a transition trigger with no path out of `viewed`, `saved` or `gone` except as listed (no `saved` to `gone`); `CHECK` constraints tying state to sequence columns; download to temp, check, rename, then `ready`.

**Crash and restart:** treat quit and crash as the same path; startup reconciles `fetching` to `candidate`, finishes pending library moves, and sweeps cache directories with no live item. Library directories are never swept.

**Storage:** cache in the app data directory (`cache/<item_id>/<ordinal>.<ext>`); library is a folder the user chooses (`<site>_<post_id>.<ext>`, galleries as folders); store the sanitised site metadata JSON, tags included, for later filtering.

**Adapter contract:** `name`, `arguments` (data), `listings(branch)`, `pages(listing, resume, session)`, `details(post, session)`, `fetch(post, into, session, progress, cancel)`. Errors: `Gone`, `Retry(after)`, `NeedsLogin`. Adapters store post ids and page URLs, never media URLs (they expire).

### Critical Pitfalls

Top pitfalls from PITFALLS.md (MEDIUM):

1. **Assuming one downloader lists everything.** yt-dlp does not list TikTok hashtags or search, does not give Gelbooru listings, and returns only video renditions for Redgifs. **Prevent:** run each source kind (creator, tag, search) against the real site before planning it; treat listing and download as separate seams per site.

2. **Silent degradation.** yt-dlp warns rather than fails when impersonation, the JavaScript challenge solver, keyring support or Deno is missing; TikTok returned audio-only without a clear error. **Prevent:** ship yt-dlp with its extras in the app's own environment; check every optional part at startup and fail loudly; never resolve yt-dlp or ffmpeg from `PATH`; judge each result (a "video" with no video stream, zero bytes or HTML is a failure, never an item).

3. **Broken must not look like exhausted.** A challenge page or HTTP 200 with an empty body would make a source go quiet as if nothing were new. **Prevent:** three outcomes per listing call (items, end reached with positive proof, failed); only "end reached" makes a source quiet; a page without recognisable structure is a failure; per-refill scan budgets so a narrow filter does not page a whole site.

4. **Deleting something the user saved.** Typical routes: cleanup races Save; cleanup deletes the item on screen; a library inside the cache; the same post in two feeds; Save overwriting a file. **Prevent:** unsaved files in an app-owned cache; cleanup code has no library path; delete only paths recorded in the database; one state machine with conditional updates in one transaction; Save never overwrites; a concurrent Save-versus-cleanup test before any viewer exists.

5. **Filtering on fields the listing lacks; filter parsing by `ast`.** Missing fields silently pass or reject everything; `ast` reads `some-user` as a subtraction and `1girl` as a syntax error. **Prevent:** three-valued evaluation with tests that remove each field, also under `not`; record for each argument whether a listing or an item request supplies it; a hand-written or lark parser with no `eval`.

Also important: cookies only to their own site and only at use time, never in the database or logs; one request scheduler per site with backoff that survives restarts; the first-machine install test (AppImage, FUSE, Ubuntu user namespaces, `libxcb-cursor0`).

---

## Implications for Roadmap

The phase structure below is a starting point for the roadmapper. It follows the dependency order in ARCHITECTURE and the risk order in PITFALLS. Phase names are suggestions.

### Phase 0: Spikes and walking skeleton
**Rationale:** Four unknowns decide the design. Each must be run on real files, real sites and the real test machine before the phases that depend on it.
**Delivers:** (a) libmpv render API in a PySide6 window inside an AppImage: loop, seek, animated WebP and AVIF, HEVC, AV1, hardware decode, on X11 and Wayland; (b) TikTok with real cookies: creator listing, one video download with a picture, one photo post, hashtag listing through the hidden page, search; (c) cookie reading with a fresh login, including the WAL file and the right profile; (d) an empty AppImage installed and removed on a second machine with no developer tools.
**Addresses:** the test drive requirement (PROJECT.md: installing and removing must be effortless).
**Avoids:** Pitfalls 1, 2, 10, 12, 14 (listing assumptions, silent degradation, playback, cookies, install).
**Note:** Spike B is the TikTok risk. If hashtag or search fails, the roadmap ships TikTok creator sources only, as STACK suggests.

### Phase 1: Engine core and one Gelbooru feed
**Rationale:** Everything else depends on the item state machine, the parser and the single engine writer. Gelbooru has the simplest adapter (no login, no detail reads, stable cursor, existing parser).
**Delivers:** one feed, one Gelbooru source with tags in and out, the filter parser and its validation, the item state machine with transition trigger and CHECKs, keep-ahead refill, leave-behind, never-repeat, viewer for images and GIFs with Next and Previous, restart and crash reconcile. Headless engine tests with a fake site, then the same feed against the real Gelbooru. Test restart by stopping the engine between any two steps.
**Uses:** Gelbooru HTML client (curl-cffi, Referer, `fringeBenefits=yup`), SQLite, the viewer (libmpv from Phase 0).
**Implements:** `engine/`, `store/`, `filters/`, `sites/` (contract and Gelbooru), `media/` (cache layout, sweep).
**Avoids:** Pitfalls 5, 9, 13 (pagination, crash disagreement, parser).

### Phase 2: Save and library
**Rationale:** Completes the core value (anything saved is kept) and is small once Phase 1 exists. Save and cleanup races must be tested here, before more sites add more deletion paths.
**Delivers:** Save button and key; library folder (chosen by the user, refuses folders inside or containing the cache); cross-filesystem move (copy, fsync, rename, commit, remove cache copy); library browsed in the same viewer (per the owner's answer to the library question); stored metadata including Gelbooru tags.
**Avoids:** Pitfall 8 (deletion), with the concurrent Save and cleanup test.

### Phase 3: Redgifs, video, several sources and feeds
**Rationale:** First site that needs video playback and galleries; first multi-source case (weighted draw, new-post checks, dry sources going quiet, backoff).
**Delivers:** Redgifs own client (temporary token, `tags=` plus local tag-out check, user listing, order by `top`, `latest`, etc.); video playback through libmpv; galleries as one item; weighted draw across sources; several feeds; new-post head walk with a run-of-K stop; per-source backoff and status (caught up, waiting, broken).
**Avoids:** Pitfalls 3, 4, 6, 7 (missing fields, endless scans and quiet versus broken, dead links, blocks).
**Research flag:** the Redgifs `hasAudio` field is LOW in ARCHITECTURE; verify the sound filter against real items with and without sound.

### Phase 4: YouTube
**Rationale:** Needs the Unknown-then-details path (per-item requests), most rate-limit risk, and no durable cursor. Built after the engine has proved it can handle a costly filter.
**Delivers:** yt-dlp listing for channel Videos, Shorts and Streams tabs and search; per-item details for survivors only (tags, description, exact date, likes); skipping live, upcoming and members-only items; long videos with a resolution cap (suggestion); re-walk from the top with skip for resume.
**Avoids:** Pitfalls 3, 7, 1 (missing fields, blocks and bans, listing assumptions); live-stream blocking (Pitfall in PITFALLS "Live streams and premieres").
**Research flag:** YouTube PO tokens and 403s were not tested (PITFALLS gap). Needs a spike before this phase is planned in detail.

### Phase 5: TikTok
**Rationale:** Riskiest site. Needs the Phase 0 spike results before planning. Creator listing and photo galleries can ship without hashtag and search.
**Delivers:** creator listing (own client on `creator/item_list`, `secUid` from the profile page, timestamp cursor); video download and photo-post galleries from the listing data; filters on hashtags and words within a creator's posts; hashtag or search sources only if Spike B proves them (hidden QtWebEngine page).
**Avoids:** Pitfalls 1, 2, 12 (listing, silent degradation, cookies).
**Research flag:** needs research during planning (see "Research Flags").

### Phase ordering rationale
- Spikes first, because the playback toolkit, the TikTok route and the install path decide the architecture and would otherwise be discovered late.
- The engine and parser before any site, because the same engine serves every site and must be tested without network.
- Save and library before a second site, so that the deletion rules exist and are tested before more sites produce more files.
- One site at a time after Gelbooru, with the riskiest site last, so each site's listing kind is proven before the next depends on it.

### Research flags
Phases likely needing deeper research during planning:
- **Phase 0 (Spikes B and C):** TikTok hashtag and search with cookies; TikTok video download; cookie reading with WAL and profiles. Highest uncertainty in the project.
- **Phase 0 (Spike A):** libmpv render API in PySide6 and in an AppImage on the test machine. The test machine's distribution, GPU and session type are unknown.
- **Phase 4:** YouTube search ordering, approximate upload dates, Shorts view counts, PO tokens.
- **Phase 5:** TikTok, as above. Also whether creator listing holds over many pages from the user's machine (checked only three pages).

Phases with standard patterns (skip research-phase):
- **Phase 1 (Gelbooru HTML listing and tag syntax):** STACK's live checks cover it.
- **Phase 1 (state machine, engine, lazy paging):** ARCHITECTURE gives the schema, transitions and tests; a headless fake-site test suite is standard.
- **Phase 2 (Save, library folder, cross-filesystem move):** well-defined; the risk is the race test, not research.

---

## Confidence Assessment

| Area | Confidence | Notes |
|------|------------|-------|
| Stack | MEDIUM | Versions and listing behaviour HIGH (run or read in source on 2026-12-26). Playback behaviour, bundle recipe, hashtag through the hidden page and cookie reading are MEDIUM or LOW and not yet run. |
| Features | MEDIUM | What listings return is HIGH (live checks, source). Competitor behaviour and viewer conventions are LOW to MEDIUM (web). The suggested feature list needs the owner's yes. |
| Architecture | MEDIUM | Site facts HIGH where checked live or in source. The engine design is reasoning, not built. The item state machine and schema are internally consistent but untested. |
| Pitfalls | MEDIUM | Measured items HIGH for that day and host. Player and packaging behaviour is WEB (LOW to MEDIUM) and needs the Phase 0 spike. The TikTok audio-only cause is unknown. |

**Overall confidence:** MEDIUM. Good enough to start the spikes and the engine. Not good enough to commit to the TikTok phase or the playback choice without the spikes.

### Gaps to Address

- **TikTok video download with cookies:** not run by any report. Spike B. Until then, the STACK plan for video is untested.
- **TikTok hashtag through the hidden page:** one run, one day, anonymous. Repeat with cookies and check captcha handling.
- **TikTok search:** no working route found. Spike B, with cookies.
- **TikTok creator listing from the user's machine over many pages:** checked for three pages only.
- **YouTube download, PO tokens and 403s:** only listing was checked. Spike before Phase 4.
- **Redgifs rate limits and link binding to IP or user agent:** not checked; media-link binding is unverified (PITFALLS). Keep one session and user agent for listing and download (STACK).
- **Gelbooru behaviour under sustained scanning:** not checked. The 20,000-post limit and the `id:<N` cursor are measured; throttling is not.
- **Gelbooru original image versus sample:** PITFALLS says download the "Original image" link; STACK does not mention it. Add to the Phase 1 test.
- **Player on the test machine:** no player was run on real hardware. Phase 0 Spike A.
- **Test machine:** its distribution, desktop, GPU and browser are unknown. Ubuntu 23.10 and later restrict the user namespaces Chromium's sandbox needs, which affects the hidden QtWebEngine page and any AppImage with Chromium inside it.
- **Cookies with a fresh login:** the WAL problem is measured on one profile. Test a fresh login.
- **Process layout:** worker process versus threads is undecided (see the disagreements table).

---

## Open Questions for the User

Collected from all four reports and PROJECT.md. Not answered here. Each is a question the owner has to decide. The recommended answer, where a report gives one, is marked as the report's suggestion.

**Sources and sites**
1. Must v1 take a TikTok hashtag or search as a source, or are creators (and the user's own liked and saved lists) enough? The same question applies, at lower cost, to Redgifs niches and YouTube playlists and searches. (FEATURES, PITFALLS)
2. Is creator-only TikTok acceptable for a first cut while hashtag and search are worked out? (PITFALLS)
3. Are Redgifs and TikTok listed through the endpoints their own pages call, with no account key, within the owner's rule "scraping, no APIs"? (STACK)
4. Should `uploader` match the display name or the handle? PITFALLS suggests the handle, matched case-insensitively, with the stable channel or user id stored. (PITFALLS, suggestion)
5. Gelbooru child posts: each post is its own item (FEATURES' recommendation). Confirm. (FEATURES)
6. Should a Gelbooru source carry fixed excluded tags? PITFALLS raises a legal exposure: booru sites host sexualised drawings of child-like characters, which are illegal to possess in some countries, and a negation-only or broad tag source downloads files before anyone has looked at them. This is the owner's decision. (PITFALLS)

**Viewing and keep-ahead**
7. When exactly is an item "viewed"? Recommended: the moment it is shown on screen; no timers or percentages. A failed playback does not count. (FEATURES, ARCHITECTURE, PITFALLS)
8. Does leave-behind include the item on screen? Recommended: yes, so leave-behind 10 is the current item plus 9 before it (ARCHITECTURE; the literal reading of PROJECT.md).
9. Is leave-behind 0 allowed? FEATURES and PITFALLS discuss it (back is unavailable after moving on). ARCHITECTURE's schema requires at least 1. (Disagreement.)
10. Which feeds fill while the app runs? Recommended: all, with the open feed first (ARCHITECTURE).
11. Within one source, what order? Recommended: newest first (ARCHITECTURE).
12. Should there be a size or resolution limit for long videos? Recommended: a resolution cap of 1080p by default (FEATURES, suggestion). Whether to add a size limit is the owner's call (PITFALLS).
13. Should the viewer resume long videos where they were left off? (FEATURES, suggestion; can wait.)

**Filters**
14. Filter values: are `10k`, `1h30m` and relative dates such as `last week` wanted? What does `==` mean for titles and tag lists (exact, contains, or whole word)? Case folding and underscores versus spaces on Gelbooru? Which time zone for dates, and does `<= day` include the day? (PITFALLS)
15. Quotes are needed only when a value contains spaces (PROJECT.md, proposed). Keep or drop?
16. `in` and `not in` for tags and keywords (PROJECT.md, proposed). Keep or drop?
17. Chained comparisons such as `10 < views < 100`: STACK leaves them out; PITFALLS says refuse them unless implemented properly. Which?
18. Should the filter editor refuse invalid arguments and values, with the reason (PROJECT.md, proposed; FEATURES recommends yes)?
19. Should a source whose filters give the site nothing to look up be refused, with the reason (PROJECT.md, proposed; FEATURES and ARCHITECTURE recommend yes)?
20. Should the editor suggest a source's valid arguments (PROJECT.md, proposed)?
21. Should `sort:` typed by the user into a Gelbooru source be refused, since it breaks the `id:<N` cursor? (FEATURES)

**Filter edits and never-repeat**
22. After a filter edit, what happens to queued items that no longer match? PITFALLS: discard the unviewed queue and scan positions, keep the viewed list. ARCHITECTURE: return them to candidate, unviewed. (Disagreement.)
23. Does a viewed item stay hidden forever, including after restart, filter changes, and deleting and re-adding a source? PITFALLS asks the owner to confirm this case. PROJECT.md says "never again". (PITFALLS)

**Library**
24. Does the library view show only what grabit saved, or every file in the folder? PROJECT.md says the app "can also browse" the folder with the same viewer; ARCHITECTURE recommends only saved files. (Disagreement.)
25. Can a saved item be removed from the library in v1? ARCHITECTURE recommends no (not in v1). FEATURES suggests a remove action, deciding whether it deletes the file or returns it to leave-behind rules.
26. Deleting a feed: ask for confirmation? (FEATURES, suggestion.) Deleting a feed never removes saved items (PROJECT.md implies it; ARCHITECTURE states it).

**Environment and install**
27. Which Linux distribution, desktop environment and GPU does the test machine have? Ubuntu 23.10 and later need an answer for the WebEngine sandbox. (STACK, PITFALLS)
28. Which browser should logins be borrowed from? (STACK; PROJECT.md says "the browser's logins" without naming one.)
29. Is the test machine running X11 or Wayland? (PITFALLS: the dev machine is X11.)

**Suggestions that need a yes or a no** (from FEATURES, ARCHITECTURE and PITFALLS; not in PROJECT.md)
- Same post from two sources in one feed shows once (dedupe on site and post id).
- Queue, history and positions survive closing the app.
- Per-source status with "caught up, last checked at", "waiting until", "broken" with a reason and retry.
- Source preview and "scanned N, matched M" counts.
- Skip live, upcoming and members-only items.
- Loop at the end by default; still images stay until moved on.
- Persisted volume, mute and loop choice; the viewer key map above.
- Show the feed, source and uploader of each item.
- Open the original post in the browser.
- Zoom and pan for large images.
- Play a TikTok photo post's music with the gallery.
- Global exclude list across a feed or the app, so `-tag` is not repeated in every source.
- Leave out notifications and background running when the window is closed.
- Keyboard and on-screen controls for every action.

**Deferred or not yet asked**
- TikTok hashtag lookup needs its own spike and possibly the owner's trade-off (see question 1).
- Redgifs niches and collections, YouTube playlists and searches: are they needed in v1?

---

## Sources

**Primary (run or read in source on 2026-12-26; HIGH for what they state):**
- yt-dlp 2026.12.12 and 2026.11.23 source: `extractor/tiktok.py`, `extractor/redgifs.py`, `extractor/youtube/_tab.py`, `extractor/youtube/_search.py`, `cookies.py`
- gallery-dl 1.32.23 wheel: `extractor/gelbooru.py`, `tiktok.py`, `redgifs.py`, `config.py` (reference only)
- Live anonymous requests to gelbooru.com, api.redgifs.com, tiktok.com, YouTube channel tabs and search; one offscreen QtWebEngine run on TikTok (STACK)
- PySide6 6.12.1 wheel, python-mpv 1.0.8 source, Python `ast` trials on sample filter lines
- PyPI and conda-forge JSON for versions and dependencies

**Secondary (MEDIUM):**
- FFmpeg Changelog and download page; mpv `render.h`, `render_gl.h`, `options.rst`
- yt-dlp wiki: Extractors, EJS, PO Token Guide
- Qt FFmpeg configuration documentation
- MDN WebExtensions pages (for context only; not used by the current design)


**Web (LOW to MEDIUM; needs validation):**
- Chromium HEVC on Linux with NVIDIA (forum reports)
- Ubuntu AppImage and user-namespace discussion
- Tauri Linux graphics notes, WebKit bug 260654
- SQLite WAL documentation
- Hydrus and Miniflux documentation (subscription behaviour); FreeTube keyboard shortcuts; Gwenview arrow-key report
- yt-dlp TikTok audio-only issues (search results only)

---
*Research completed: 2026-12-26*
*Ready for roadmap: yes, after the Phase 0 spikes are scoped and the open questions in the section above are answered*
