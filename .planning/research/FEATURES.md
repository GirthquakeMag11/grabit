# Feature Research

> **Since this was written (2026-12-27):** PROJECT.md and REQUIREMENTS.md win wherever they differ. The only machine is this one (Linux Mint 22.3, X11, NVIDIA RTX 3060); "test machine" means it. The earlier product's code is deleted and cannot be reused.

**Domain:** Linux desktop app for self-refilling media feeds (TikTok, Redgifs, Gelbooru, YouTube) with a built-in viewer and a saved library
**Researched:** 2026-12-26
**Confidence:** MEDIUM overall. HIGH for what listings return (read from extractor source and checked live). LOW to MEDIUM for competitor behaviour and viewer conventions.

Confidence tags used here:

- HIGH: read in extractor or site source and seen live on 2026-12-26
- MEDIUM: one of the two only, or a single live observation
- LOW: web search or fetched page not cross-checked, or my inference

Anything marked **(suggestion)** goes beyond what PROJECT.md says. It needs the user's yes before it becomes a requirement.

## Five findings that change requirements

1. **Filter cost splits in two.** A field in the site's listing rejects items for free. A field that needs a request per item costs one request for every candidate, including the rejected ones. TikTok creator listings and Redgifs listings carry almost everything. YouTube listings carry little. Gelbooru listings carry tags, score and rating.
2. **Redgifs tag lookup in yt-dlp and gallery-dl returns unfiltered posts.** Both send `search_text`, which had no effect today (1 of 40 results carried the tag, the same as with no query). `tags=` worked (40 of 40). `-tag` cannot be tested through `search_text`, so treat tag exclusion as a local filter. MEDIUM.
3. **TikTok can be listed by creator only with existing tools.** yt-dlp marks hashtag listing broken, gallery-dl has none, and an unsigned call to the site's hashtag endpoint returned an empty body. Hashtag or keyword *lookup* needs its own work. Hashtag and keyword *filtering* of a creator's posts is free. MEDIUM.
4. **yt-dlp downloads only the music of a TikTok photo post**, and its flat listing drops the marker that says a post is a photo post. Galleries need gallery-dl or own parsing of the listing. HIGH (marker), MEDIUM (audio only: prior project measurement).
5. **gallery-dl cannot read Gelbooru without an API key.** Its extractor uses the JSON API. PROJECT.md rules keys out, so Gelbooru is read from the HTML pages, which worked without login today. HIGH.

## Feature Landscape

### Table Stakes (Users Expect These)

#### Feeds and sources

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Create, edit, rename, delete feeds; several sources per feed; several filter lines per source | The product itself | LOW | In PROJECT.md. Deleting a feed removes its unsaved files, never saved ones (suggestion: ask to confirm) |
| Weight per source, weighted shuffle | In PROJECT.md | LOW | Draw when the queue is filled, among sources that have a candidate ready. A quiet or slow source drops out of the draw, so it never stalls the feed (suggestion) |
| Keep-ahead refill | Core value | MEDIUM | Count fully downloaded, not yet shown items. Count downloads in flight toward the target so it does not overshoot |
| Leave-behind cleanup | Core value | MEDIUM | Never delete the item on screen or a saved item |
| Never show a viewed item again | In PROJECT.md | LOW | Keep site + item id after the file is deleted. Hydrus likewise does not re-fetch known or deleted files (LOW) |
| Same item from two sources in one feed appears once (suggestion) | A repeat looks like a bug | LOW | Dedupe on site + item id. Look-alike detection is an anti-feature |
| Refuse an invalid argument or value at entry, with the reason | A filter that silently matches nothing breaks trust | MEDIUM | PROJECT.md lists this as proposed, not decided. Recommend deciding yes |
| Queue, history and positions survive closing the app (suggestion) | Reopening to an empty, re-downloading feed feels broken | MEDIUM | Needs the database from the start |
| Per-source status: what it is doing, when it last found something, why it failed | Every subscription tool shows this | MEDIUM | See "Exhausted, slow or broken" |

#### Viewer

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Next and previous item | In PROJECT.md | LOW | Back walks the kept history, forward walks it again, then reaches new items |
| Keyboard for every action, plus on-screen controls | Image viewers and video players all have it | LOW | Key map below |
| Video: play/pause, seek bar, key seek, time and length | Long videos are unusable without it | MEDIUM | Short and long videos in one player |
| Volume and mute that persist across items and restarts | Resetting per item is the most obvious annoyance | LOW | |
| Loop at end by default, with an auto-advance toggle (suggestion) | TikTok-style viewing loops | LOW | One setting for all videos. Still images stay until moved on |
| GIFs animate and loop | Expected of any viewer | LOW to MEDIUM | Gelbooru, Redgifs |
| Galleries: move inside, position shown ("3 of 8"), one move skips the whole gallery | In PROJECT.md (kept together as one item) | MEDIUM | TikTok photo posts, Redgifs image galleries. Play a TikTok photo post's music with it (suggestion) |
| Fit to window, fullscreen | Baseline | LOW | Zoom and pan of large images (suggestion), common for booru art |
| Save button and key, with saved state visible on the item | In PROJECT.md | LOW | Saving twice does nothing harmful |
| Show which source and uploader the item came from | Needed to tune weights and filters in a shuffled feed | LOW | Suggestion |
| Open the original post in the browser (suggestion) | Universal in booru and video clients | LOW | |

#### Library

| Feature | Why Expected | Complexity | Notes |
|---------|--------------|------------|-------|
| Saved items land in the chosen folder as ordinary, readably named files | In PROJECT.md | LOW | Gallery: one subfolder or a shared name prefix |
| Browse the library in the same viewer | In PROJECT.md | MEDIUM | Needs some order. Newest saved first (suggestion). No filtering in v1 |
| Store what the site knew about each item | In PROJECT.md | LOW | Free for downloaded items: the per-item page or listing entry is already in hand |
| Remove an item from the library (suggestion) | Saving by mistake happens | LOW | Decide whether it deletes the file or returns to leave-behind rules |
| Files moved or deleted outside the app do not leave broken entries (suggestion) | The folder is ordinary, so users will touch it | LOW to MEDIUM | |

### Differentiators (Competitive Advantage)

| Feature | Value Proposition | Complexity | Notes |
|---------|-------------------|------------|-------|
| One viewer blending four sites by weight | Booru clients and FreeTube each cover one kind of site | MEDIUM | In PROJECT.md |
| A feed that is always ready and cleans up after itself | Hydrus and Grabber accumulate files and leave sorting to the user. Hydrus's archive/delete filter is a manual version of leave-behind | MEDIUM | The core value |
| Same filter language everywhere | No other tool here offers one syntax with numeric comparisons across sites | MEDIUM | In PROJECT.md |
| Save is the only thing that keeps a file | One decision per item instead of keep/delete on each | LOW | In PROJECT.md |
| Editor suggests a source's arguments | Makes per-source arguments discoverable | MEDIUM | PROJECT.md: proposed, not decided |
| Source preview: show the first few matches and how many were scanned (suggestion) | Answers "why is my feed empty" before it happens | MEDIUM | Reuses listing plus filter, without downloading |
| "Scanned N, matched M" in source status (suggestion) | Tells a too-strict filter apart from a broken site | LOW | |

### Anti-Features (Commonly Requested, Often Problematic)

| Feature | Why Requested | Why Problematic | Alternative |
|---------|---------------|-----------------|-------------|
| Recommendations or "more like this" | Social apps have it | Blurs "the feed shows what my filters say" | Weights and filters |
| Likes, comments, follows, posting | Imitating the sites | Needs account actions, raises ban risk | Open the original post |
| Show items before they finish downloading | Less waiting | Stalls mid-playback, breaks "always ready" | Keep-ahead buffer |
| Bulk "download everything" mode | Grabber and Hydrus have it | A different product; strains rate limits | Save in the viewer |
| Tag manager, tag editing, library search | Hydrus users expect it | Out of scope in PROJECT.md for v1 | Store the metadata now |
| Perceptual duplicate detection | Reposts repeat | Hard, and wrong matches hide items the user never saw | Dedupe on site + item id |
| Conversion, clipping, quality editing | Downloaders have it | Not what this product is for | Keep files as fetched |
| Notifications and a background service when closed (suggestion: leave out) | "Have it ready when I open" | Install and removal friction, which PROJECT.md wants at zero | The queue persists between runs |
| Accounts or API keys typed into the app | Some tools require them | Ruled out in PROJECT.md | Borrow browser cookies |
| Phone sync, sharing | Common ask | Not named | Ordinary folder |

## Per-Site Filter Arguments

Legend:

- **Listing**: present in the listing response, free to filter
- **Item**: needs one request per candidate
- **None**: the site does not provide it
- **Lookup**: the site can also select on it server-side, so it decides what is fetched

The lookup decides what is fetched; everything else is filtered locally on what it returns. So a source needs at least one lookup argument (PROJECT.md lists refusing one without as proposed, not decided).

### TikTok

Creator listing, 15 posts per page, newest first. Worked without cookies today.

| Argument | Availability | Lookup? | Confidence |
|----------|--------------|---------|------------|
| uploader | Listing | Yes, the only public lookup found | HIGH |
| caption (keywords, words) | Listing. There is no separate title; yt-dlp's `title` is the cut-off caption | No | HIGH |
| hashtags | Listing (also parseable from the caption) | Not with yt-dlp or gallery-dl; own signed requests needed | HIGH listing, MEDIUM lookup |
| keyword search across the site | n/a | No tool support; likely needs login and request signing | LOW |
| video or photo post | Listing (`imagePost`), dropped by yt-dlp's flat output | No | HIGH |
| views, likes (also comments, shares, saves) | Listing | No | HIGH |
| length | Listing for videos. Photo posts have video length 0; yt-dlp reports the music's length instead | No | HIGH |
| post date | Listing, exact | No (listing is date ordered, so a date floor can stop early) | HIGH |
| width, height | Listing | No | HIGH |
| sound | Listing: every sampled post carried a music track, so a has-sound filter has little value | No | MEDIUM |

Liked, saved and reposted lists of an account are listable in gallery-dl with the user's cookies (MEDIUM, source only). That is a second lookup kind for "anything listable".

### Redgifs

JSON listing at `api.redgifs.com` with an anonymous temporary token that the app fetches itself, as the site's own page does. No user key. Up to 80 or so per page; a search reports at most 10,000 results.

| Argument | Availability | Lookup? | Confidence |
|----------|--------------|---------|------------|
| uploader | Listing (`userName`) | Yes, user listing | HIGH |
| tags in | Listing | Yes with `tags=`; two tags behaved as AND (39 of 40). Not with `search_text` | MEDIUM |
| tags out | Listing | Filter locally | HIGH listing |
| keywords (description) | Listing, but optional (61 of 80 had one). No title field | **No.** Free-text search had no effect | HIGH listing, MEDIUM lookup |
| length | Listing; absent for images | No | HIGH |
| likes, views | Listing | Order by `top`, `top7`, `top28`, `trending` only | HIGH |
| post date | Listing, exact | Order by `latest` | HIGH |
| kind (video or image) | Listing (`type`) | Yes (`type=g` or `i`) | HIGH |
| sound | Listing (`hasAudio`) | No | HIGH |
| quality | Listing (`width`, `height`; `hd` and `sd` URLs) | No | HIGH |
| verified | Listing | Yes (`verified=y`) | HIGH |
| gallery | Listing carries a gallery id. Members need one request per gallery | n/a | HIGH |

Niches (topic groups) and user collections are also listable (MEDIUM, gallery-dl source). Several listing entries can belong to one gallery, so dedupe on the gallery id.

### Gelbooru

HTML listing, 42 posts per page. PROJECT.md asks only for tags in and out. The other rows show what else is possible later.

| Argument | Availability | Lookup? | Confidence |
|----------|--------------|---------|------------|
| tags in | Listing (all tags, without their types) | Yes; also wildcards and `{a ~ b}` | HIGH |
| tags out | Listing | Yes, `-tag` | HIGH |
| rating | Listing | Yes, `rating:` | HIGH |
| score | Listing; the site updates it daily | Yes, `score:>=N` | HIGH |
| video | Listing (thumbnail marked `webm`) | Yes, tag `video` | HIGH |
| GIF | Tag `animated` without `video`; no thumbnail marker | Via tags | MEDIUM |
| width, height | Item | Yes, `width:>=N` | HIGH |
| uploader | Item | Yes, `user:name` | HIGH |
| post date | Item | No date search on the site's cheatsheet | MEDIUM |
| source URL, tag types (artist, character) | Item | No | HIGH |
| views, likes, length, title, caption | None | No | MEDIUM |

Deep paging by page number is refused ("Unable to go this deep in pagination"). Paging with `id:<lastid` works (HIGH). Without the `fringeBenefits=yup` cookie the listing silently hides some content (prior project measurement, MEDIUM). A `sort:` tag typed by the user would break newest-first paging, so decide whether to refuse it.

### YouTube

Listings come from a channel's Videos, Shorts and Streams tabs, channel search, site search, playlists, and a public RSS file holding only the newest 15 uploads.

| Argument | Tab and search listings | RSS (newest 15) | Lookup? | Confidence |
|----------|-------------------------|-----------------|---------|------------|
| uploader | Listing | Listing | Yes, channel | HIGH |
| title words | Listing | Listing | Channel search and site search, both fuzzy; recheck locally | HIGH |
| description keywords | Item (search gives a cut-off snippet) | Listing, full | Search matches it loosely | HIGH |
| tags keywords | Item; often empty | Item | No | MEDIUM |
| shorts, videos, streams | Known from the tab | Shorts identifiable by URL | Yes, by tab; site search has a Shorts/Videos type | HIGH |
| live or upcoming | Listing on Streams | None | n/a | HIGH |
| length | Listing on Videos, past Streams and search. **Not on Shorts** | None | Site search has coarse buckets only | HIGH |
| views | Listing, rounded on tabs. **Not returned for Shorts** by yt-dlp today | Listing | No | HIGH tabs, MEDIUM Shorts |
| upload date | **Approximate** (needs `youtubetab:approximate_date`; coarser for older uploads). None on Shorts | Exact | Site search: today, week, month, year. No newest-first sort any more | HIGH listing, LOW search filters |
| likes | Item | Listing | No | HIGH |
| resolution | Item | Item | No | HIGH |

Consequences:

- Filtering Shorts by length, date or views costs a request per Short, apart from the newest 15 in RSS.
- An upload-date or view filter must not trust rounded or approximate listing values near the boundary. Use them to discard clear misses, then confirm with the item request.
- Site-wide keyword sources cannot be listed newest-first (`ytsearchdate` is gone from yt-dlp), so "anything new?" means rescanning filtered relevance results. Channel sources are far more dependable.
- yt-dlp's wiki puts guest limits near 300 videos per hour and warns that using account cookies risks a ban (LOW). Use YouTube cookies only when a source needs them (suggestion).

### Cost rules for the filter engine (suggestion)

1. Evaluate listing fields first; request the item only if they all pass.
2. Show in the editor when an argument costs a request per item.
3. A rejected item is not "viewed". Views and likes grow and filters get edited, so it must be able to pass later.
4. "Keywords in metadata" must be defined per site. On YouTube, covering the description and tags makes every candidate cost a request.

## Viewer: What Makes It Feel Good

Key map (suggestion). The known trap is arrows that move between files on images but seek on videos. Give item movement and in-item movement separate keys that always mean the same thing.

| Action | Keys | Notes |
|--------|------|-------|
| Next / previous item | Down / Up, PageDown / PageUp, mouse wheel | Vertical movement matches short-video habit |
| Seek 5 s in a video; previous / next picture in a gallery | Left / Right | Never leaves the item |
| Play / pause | Space, click | |
| Mute | M | Persists |
| Volume | `-` / `+` | Persists |
| Save | S | Visible confirmation |
| Loop or auto-advance | L | Persists |
| Fullscreen | F; Esc leaves | |
| Jump in a long video | 0 to 9 | As in FreeTube (LOW) |

Behaviour that requirements should pin down. Each is a suggestion with a recommended answer:

| Question | Recommended answer |
|----------|--------------------|
| When does an item count as viewed? | The moment it is shown. No timers or percentages |
| Is history order changed by going back? | No. It is one timeline, trimmed from the old end |
| Do saved items stay in back-history? | Yes while they are within the window; they do not use up a leave-behind slot |
| Next pressed with nothing ready | Stay on the current item, show that it is downloading, move when pressed again. Never jump on its own |
| Leave-behind 0 | Back is unavailable after moving on |
| Long videos | Resume where left off when returning (suggestion, can wait) |
| Huge long videos | A maximum resolution setting, default 1080p (suggestion). Keep-ahead 10 of 4K long videos is tens of gigabytes |
| Live and upcoming YouTube streams, members-only posts | Skip them; a running stream never finishes downloading |

## Exhausted, Slow or Broken Sources

Users of subscription tools expect a source that stops producing to say why. Hydrus marks queries DEAD after about 180 days without files and shows bandwidth waits (MEDIUM). Miniflux stops polling a feed after repeated errors until refreshed by hand (MEDIUM).

| Situation | What the user expects (suggestion) | Complexity |
|-----------|------------------------------------|------------|
| Source has nothing new | It drops out of the shuffle, shows "caught up, last checked at", and is rechecked on an interval. Not an error | LOW |
| All sources caught up, queue empty | A plain "caught up" screen, not a spinner. History and library still work | LOW |
| Filter matches very little | Scan a bounded amount per check, continue later, show "scanned 300, matched 0" | MEDIUM |
| Site slow | The buffer hides it. Other sources keep filling | MEDIUM |
| Site asks to slow down (429, block page) | Back off, show "waiting until", retry by itself | MEDIUM |
| Listing fails or the site changed | "Broken" with a reason and a retry button; the rest of the feed carries on | MEDIUM |
| Login needed | "Log in to this site in your browser", then retry | MEDIUM |
| One item fails to download | Retry a few times, skip it, never show a half file, do not count it viewed | LOW |
| Offline | Show what is queued; one message, not one per source | LOW |
| Disk full or library folder missing | Stop downloading or saving and say so. A save must never appear to succeed and lose the file | LOW |
| Uploader or tag does not exist | Say so when the source is added | LOW |

**The one that matters most: broken must not look like exhausted.** Both observed failure modes are silent: TikTok returned an empty success response, and Redgifs returned plausible but unfiltered results. An empty result on a source's first check, an unparseable page, or results that fail the lookup's own condition should be reported as broken. Each site also needs a live test against the real site.

## Feature Dependencies

```
Database (items seen, queue, history)
    └──required by──> never-repeat, leave-behind, keep-ahead, resume after restart, library metadata

Per-site listing adapter (fields + lookup + cursor)
    └──required by──> per-source argument definitions
                          └──required by──> filter parser and validation
                                                 └──required by──> source editor
                                                                       └──enhanced by──> suggestions, preview

Listing adapter + filters + seen-set
    └──required by──> downloader (per item)
                          └──required by──> keep-ahead refill
                                                 └──required by──> weighted shuffle

Viewer (image, video, gallery)
    └──required by──> leave-behind, Save
                           └──required by──> library view (reuses the viewer)

Source status ──enhances──> every fetch feature (design it with the adapter, not after)
Galleries ──require──> one item = many files, decided in the data model at the start
Cookie borrowing ──enhances──> listing and download adapters
```

### Dependency Notes

- **Item, not file, is the unit.** Galleries make an item several files. Keep-ahead, leave-behind, Save and dedupe all count items.
- **The adapter defines the arguments.** Each site declares its arguments, their types, whether each is listing or per-item, and which can drive a lookup. The editor and the engine read that declaration.
- **Each source needs two positions:** new posts at the top, and older backlog. PROJECT.md's "goes quiet until something new is posted" implies the backlog is walked too. Recommend new posts first (suggestion). YouTube has no durable page cursor, so deep channel backlogs mean relisting from the top (LOW).
- **Never-repeat conflicts with remembering rejects.** Record only viewed (and queued) items.
- **Weighted shuffle and keep-ahead share one decision:** which source supplies the next queued item. A weight change affects items not yet queued.

## MVP Definition

### Launch With (v1)

Everything under Active in PROJECT.md, plus:

- [ ] Per-source status that separates caught up, waiting and broken. Without it an empty feed is unexplained
- [ ] Argument and value validation at entry. Without it typos give silent empty feeds
- [ ] Persisted volume, mute and loop choice; fixed key map
- [ ] State survives restart
- [ ] Skip live, upcoming and members-only items

Suggested order (suggestion): one site end to end first. Redgifs is the best first site (rich listing, galleries, sound, tags, uploaders). Then Gelbooru (HTML parsing), TikTok (creator listing and photo posts), YouTube (most per-item costs and most rate-limit risk).

### Add After Validation (v1.x)

- [ ] Source preview with scanned and matched counts, when users cannot tell why a source is empty
- [ ] Editor suggestions, if not already in v1
- [ ] Maximum resolution and resume position, if long videos prove heavy

### Future Consideration (v2+)

- [ ] Other feed types: kept open by design
- [ ] Library filtering by stored metadata: named out of scope for v1
- [ ] Windows and macOS: out of scope

## Feature Prioritization Matrix

| Feature | User Value | Implementation Cost | Priority |
|---------|------------|---------------------|----------|
| Keep-ahead refill | HIGH | MEDIUM | P1 |
| Leave-behind and Save | HIGH | MEDIUM | P1 |
| Viewer: video, image, GIF | HIGH | MEDIUM | P1 |
| Galleries | HIGH | MEDIUM | P1 |
| Four site adapters | HIGH | HIGH | P1 |
| Filter language and validation | HIGH | MEDIUM | P1 |
| Source status | HIGH | MEDIUM | P1 |
| Weighted shuffle | MEDIUM | LOW | P1 |
| Library view | MEDIUM | MEDIUM | P1 |
| Editor suggestions | MEDIUM | MEDIUM | P2 |
| Source preview | MEDIUM | MEDIUM | P2 |
| Resolution cap | MEDIUM | LOW | P2 |
| Zoom and pan | LOW | LOW | P2 |
| TikTok hashtag lookup | MEDIUM | HIGH | Needs the user's answer |
| Resume position | LOW | LOW | P3 |

## Competitor Feature Analysis

| Feature | Hydrus | Grabber | FreeTube | TikTok-style apps | Our Approach |
|---------|--------|---------|----------|-------------------|--------------|
| Following a source | Subscriptions with per-sync file limits and DEAD status | Booru search and bulk download | Channel subscriptions, RSS fallback | Algorithmic | Sources in feeds |
| Filtering | Tags, blacklist | Tags, blacklist | Hide watched | None explicit | Predicate lines |
| Cleanup | Manual archive/delete filter | None found | n/a (streams) | n/a | Leave-behind, automatic |
| Keeping | Everything imported | Everything downloaded | Playlists | Favourites on the site | Save to a folder |
| Viewing | Media viewer, rich shortcuts | Basic viewer | Player with full shortcuts | Vertical, one at a time | One at a time |

Booru apps commonly offer a global tag blacklist (LOW). A feed-wide or app-wide exclude list would save repeating `-tag` lines in every source (suggestion).

## Open Questions

- **For the user:** must v1 take a TikTok hashtag or search as a source, or are creators (and the user's own liked and saved lists) enough? Hashtag lookup is possible only with extra work that needs its own spike. The same question applies, at much lower cost, to Redgifs niches and YouTube playlists and searches.
- Does TikTok's creator listing keep working from the user's machine, unsigned and over many pages? Checked for three pages only.
- TikTok hashtag lookup with browser cookies: not tried.
- Redgifs `tags=` behaviour was seen on one day with an anonymous token; recheck when building.
- YouTube Shorts listing may hold view counts that yt-dlp 2026.11.23 did not return.
- Gelbooru: how Gelbooru's own child posts should be treated. Recommend each post is its own item.

## Sources

Source read (HIGH for what it states):

- yt-dlp 2026.11.23 extractors: `tiktok.py`, `redgifs.py`, `youtube/_tab.py`, `youtube/_search.py`
- gallery-dl 1.32.23 (PyPI wheel, 2026-12-22): `tiktok.py`, `gelbooru.py`, `gelbooru_v02.py`, `booru.py`, `redgifs.py`
- Earlier measurements of Gelbooru and TikTok by this project, whose notes no longer exist

Live checks on 2026-12-26, metadata and HTML only, no media downloaded, no cookies from a browser:

- YouTube: flat listings of one public channel's tabs and search, its RSS file, one item request
- TikTok: three pages of one public creator listing; one hashtag page and endpoint attempt
- Redgifs: temporary token and search and user listings
- [Gelbooru search cheatsheet](https://gelbooru.com/index.php?page=wiki&s=view&id=26263) and general-rated listing and post pages

Web (LOW to MEDIUM):

- [Hydrus subscriptions](https://hydrusnetwork.github.io/hydrus/getting_started_subscriptions.html), [Hydrus downloading](https://hydrusnetwork.github.io/hydrus/getting_started_downloading.html)
- [Miniflux configuration](https://github.com/miniflux/v2/blob/main/docs/configuration.md)
- [FreeTube keyboard shortcuts](https://docs.freetubeapp.io/usage/keyboard-shortcuts/)
- [Grabber](https://github.com/Bionus/imgbrd-grabber/releases), [Boorusama](https://github.com/khoadng/Boorusama)
- [Gwenview thread: arrows stop navigating on videos](https://discuss.kde.org/t/gwenview-arrow-keys-stop-navigating-between-files-when-reaching-a-video/41022)
- [YouTube search filter changes, January 2026](https://9to5google.com/2026/01/08/youtube-search-filters/)
- [yt-dlp wiki: Extractors](https://github.com/yt-dlp/yt-dlp/wiki/Extractors)

---
*Feature research for: media-feed desktop app*
*Researched: 2026-12-26*
