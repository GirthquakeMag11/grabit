# Pitfalls Research

> **Since this was written (2026-12-27):** PROJECT.md and REQUIREMENTS.md win wherever they differ. The only machine is this one (Linux Mint 22.3, X11, NVIDIA RTX 3060); "test machine" means it. The earlier product's code is deleted and cannot be reused.

**Domain:** Linux desktop app with self-refilling media feeds (TikTok, Redgifs, Gelbooru, YouTube), a built-in viewer and a saved library
**Researched:** 2026-12-26
**Confidence:** MEDIUM. High for what was measured or read in source today; medium to low for player and packaging behaviour, which comes from web reports and needs a spike.

## How to read this

**Evidence tags**

- `[MEASURED]`: run today (2026-12-26) on the development machine (Linux Mint 22.3, X11, NVIDIA RTX 3060, yt-dlp 2026.10.26), anonymously, no cookies, no media downloaded. High confidence for that day and host.
- `[SOURCE]`: read in the installed yt-dlp source. High confidence for that version.
- `[PRIOR]`: measured earlier by this project; the notes themselves no longer exist.
- `[WEB]`: web reports and project wikis. Low confidence unless stated otherwise.
- `[DESIGN]`: reasoning about this design, not an external fact.

**Phase topics.** There is no roadmap yet, so pitfalls map to these topics:

- **Spikes**: prove the four listings, the player, cookie reading and a second-machine install before the design depends on them
- **Filters**: the predicate language
- **Engine**: item states, queue, downloads, cleanup, Save, database
- **Sources**: the four site adapters
- **Viewer**: the player and navigation
- **Library**: Save and browsing
- **Ship**: install, remove, update

## Critical Pitfalls

### Pitfall 1: Assuming one downloader library can list what the filters and sources need

**What goes wrong:**
The design says "yt-dlp for sites, filters on top", and then whole source kinds or whole media kinds turn out not to exist.

| Need | What exists today | Evidence |
|------|-------------------|----------|
| TikTok hashtag listing | Fails: `No working app info is available`. yt-dlp marks its tag, sound and effect extractors `_WORKING = False` | `[MEASURED]` `[SOURCE]` |
| TikTok keyword search | No extractor at all | `[SOURCE]` |
| TikTok creator listing | Works, with duration, likes, views and timestamp | `[MEASURED]` |
| TikTok photo posts | yt-dlp returns only the music track and parses no image fields. The listing gives them `/video/` URLs, so they look like videos | `[SOURCE]` `[PRIOR]` `[WEB]` |
| Gelbooru | No yt-dlp lister. gallery-dl's Gelbooru extractor needs account API keys, which are ruled out | `[PRIOR]` |
| Redgifs images and galleries | yt-dlp models only the video renditions | `[SOURCE]` |

**Why it happens:**
"yt-dlp supports the site" is read as "supports every page of the site". It supports single posts far better than listings.

**How to avoid:**

- Treat listing and downloading as two separate seams per site. A site adapter may list with its own code and download with yt-dlp, or do both itself.
- Before planning a site's source kinds, run each one against the real site: creator, tag, search. Record which work.
- TikTok galleries need the web item data (`imagePost.images[]`), read by grabit's own code.
- A source whose filters give the site nothing to look up cannot work. On TikTok today that includes hashtag-only and word-only sources; only creators can be looked up. Raise this with the owner early.

**Warning signs:**
A plan says "TikTok source" without naming which lookups it supports. A feed item is an audio file with no picture.

**Phase to address:** Spikes, then Sources.

---

### Pitfall 2: The downloader degrades silently

**What goes wrong:**
yt-dlp runs, returns something, and the something is worse or empty. The yt-dlp installed on the development machine today has none of its optional parts: no `curl_cffi` (browser impersonation), no `yt-dlp-ejs` (YouTube challenge solver), no `secretstorage` (Chromium cookie decryption), and no Deno. Node is installed but yt-dlp does not enable it by default. `[MEASURED]` `[SOURCE]` `[WEB]` ([EJS wiki](https://github.com/yt-dlp/yt-dlp/wiki/EJS)). TikTok extraction warned that no impersonation target was available and returned an audio-only format.

**Why it happens:**
Missing parts are warnings, not errors. Sites change and the same code starts returning less. A pinned version that worked at release stops working weeks later.

**How to avoid:**

- Never call a system yt-dlp found on `PATH`. Ship it in the app's own environment with `yt-dlp[default,curl-cffi]`, `secretstorage`, and a JavaScript runtime that the app passes explicitly.
- Check all of these at startup and fail loudly if one is missing.
- Make the downloader updatable without a new grabit release, with a way back to the previous version.
- Judge every result against what was expected. A video item with `vcodec == none`, a zero-byte file, or an HTML body saved as media is a failure, never an item.
- Keep yt-dlp behind one adapter so its dictionaries do not spread through the app.

**Warning signs:**
`WARNING:` lines about impersonation, `n challenge` or missing formats. Formats cap at low resolution. It works on the dev machine and not on the test machine.

**Phase to address:** Sources (checks), Ship (bundling and updates).

**Observed and unexplained:** even with `curl_cffi` added in a throwaway environment, today every TikTok extraction tried here returned audio only, and a post that was a video on 2026-10-21 answered `Your IP address is blocked from accessing this post`. `[MEASURED]` The 2026-10-21 notes traced that message to bot scoring rather than a real IP block `[PRIOR]`. Whether this is bot scoring against this host, a yt-dlp breakage, or photo posts was not determined. **TikTok video download must be spiked first, with browser cookies.**

---

### Pitfall 3: Filtering on fields the listing does not carry

**What goes wrong:**
A filter silently passes everything or rejects everything because the value was missing.

| Site | Cheap listing gives | Missing from it | Evidence |
|------|---------------------|-----------------|----------|
| YouTube | title, duration, rounded view count (549000, 2400000) | upload date, description, live status | `[MEASURED]` |
| YouTube with `approximate_date` | a date derived from text like "3 days ago" | a real date; the newest video showed today's date | `[MEASURED]` |
| Redgifs via yt-dlp | tags, duration, likes, views, timestamp, uploader | `hasAudio`, `description`, `verified`, `niches`, `type` and `gallery`, which the site itself does send | `[MEASURED]` `[SOURCE]` |
| Gelbooru listing page | post id, tags, score, rating (in the thumbnail text) | uploader, posted date, size, file URL | `[MEASURED]` `[PRIOR]` |

So "sound and quality" on Redgifs cannot be built on yt-dlp's output, and "upload date" or "keywords in metadata" on YouTube costs one extra request per candidate.

**Why it happens:**
Filters are designed from the list of things a site shows, not from what each request returns.

**How to avoid:**

- For each argument, record which request supplies it: listing, per-item page, or nowhere.
- Evaluate in two stages. Apply every line the listing can decide; fetch item details only for survivors; then apply the rest.
- Use three values: true, false, unknown. Unknown never passes, including under `not`. `not (views >= 1000)` must not accept an item with no view count.
- Do not offer an argument that no request can supply.
- A field that is suddenly missing from every item means the adapter broke. Treat that as a failure, not as items that do not match.

**Warning signs:**
`item.get("views", 0)`. A filter test with only complete fake items. A source's match rate jumping to 0% or 100%.

**Phase to address:** Filters (three-valued evaluation), Sources (field table per site).

---

### Pitfall 4: Narrow filters that scan forever, and "quiet" that hides "broken"

**What goes wrong:**
`views >= 10000000` on a small creator makes the engine page back through years of posts to find ten items, hammering the site until it blocks. Or the site starts answering with a challenge page, the parser finds no posts, and the source "goes quiet" as if nothing were new. The second breaks "a feature does what it says".

**Why it happens:**
"Fill until keep-ahead is met" has no exit. "No results" and "could not ask" produce the same empty list.

**How to avoid:**

- Give each source a scan budget per refill (pages and detail requests). When spent, save the position, back off, and continue later.
- Keep three distinct outcomes from every listing call: **items**, **end reached** (the site said there is no more), **failed** (blocked, challenge, rate limited, parse mismatch, login needed). Only the second makes a source quiet.
- Require positive proof of the end. A page with no recognisable listing structure is a failure. So is HTTP 200 with an empty body, which TikTok returns from some of its interfaces when it blocks `[PRIOR]`.
- Some errors are ordinary emptiness: yt-dlp raises `This channel does not have a shorts tab` `[MEASURED]`. Map it deliberately.
- Push filters to the site where possible (Gelbooru tags) so scanning is small.
- Weighted shuffle must draw only from sources that have a ready item, so a starved or failing source never stalls the feed.
- Refill runs in the background. The viewer never waits on a scan while other items are ready.

**Warning signs:**
Request count rising while the queue stays short. A source that has been quiet since an update. No difference in the database between "exhausted" and "errored".

**Phase to address:** Engine (outcomes, budget, backoff), Sources (classification).

---

### Pitfall 5: Treating pagination as a stable list

**What goes wrong:**
New posts push everything down between two page requests, so items repeat or are skipped. Pinned posts sit at the top, so "stop at the first post already seen" stops at once and new posts are never found. Deep scans hit a wall.

- Gelbooru refuses offsets past about 20,000: `pid=19992` returned 42 posts, `pid=20034` returned `Unable to go this deep in pagination`. A cursor query `id:<N` works. `[MEASURED]`
- Redgifs pages by page number `[SOURCE]`, so new uploads shift every page.
- TikTok pages by a timestamp cursor, and yt-dlp always starts from now `[SOURCE]`, so resuming a deep scan means walking everything again.

**How to avoid:**

- Identity is `(site, post id)`, never a URL or a title.
- Keep two positions per filter query: a **head** pass for new posts and a **backfill** position for older ones.
- Do not stop the head pass at the first known post. Stop after a run of known posts longer than the number of pinned ones.
- Use id or timestamp cursors, not offsets, wherever the site allows. On Gelbooru, `sort:id` with `id:<N`.
- Record **viewed** separately from **examined and rejected**. A rejected item must be re-judged when the filters change; a viewed item never returns.
- Changing a source's filters discards its unviewed queue and scan positions, and keeps its viewed list.

**Warning signs:**
Duplicate ids in one refill. New posts appearing on the site but never in the feed. Loosening a filter brings nothing back.

**Phase to address:** Engine.

---

### Pitfall 6: Listing now, downloading later, with links that have died

**What goes wrong:**
Media URLs are signed, expire, or are tied to the session that asked for them. A URL stored in the queue returns 403 or an error page an hour or a restart later.

- Gelbooru file requests without a gelbooru.com `Referer` get a 302 to a hotlink page. `[PRIOR]`
- TikTok media URLs depend on the headers and session cookies from the extraction that produced them; a new process without them gets 403. `[PRIOR]` `[WEB]`
- Redgifs uses a temporary bearer token that yt-dlp fetches and refreshes on 401 `[SOURCE]`; its links have been reported tied to IP and User-Agent `[WEB]`, unverified (today's URLs carried no query string).

**How to avoid:**

- Store the post id and page URL. Resolve the media URL immediately before downloading, in the same session, with the same headers and cookies.
- Never persist a media URL as the way to get an item.
- On 403, resolve again once before counting a failure.
- After download, verify: status, content type, magic bytes, size against `Content-Length`, and a probe that finds the expected streams.
- Count only verified files toward keep-ahead. An item that keeps failing is parked with its reason, not retried forever and not marked viewed.

**Warning signs:**
Failures that cluster after restarts or long idle periods. Small "video" files that are HTML.

**Phase to address:** Engine, Sources.

---

### Pitfall 7: Getting blocked, or getting the user's account banned

**What goes wrong:**
A first fill of several feeds fires hundreds of requests at once. The site rate limits or blocks the address. With cookies attached, the user's real account is what gets punished.

- YouTube: about 300 videos per hour as a guest and about 2000 with an account; yt-dlp warns that using an account can get it banned and advises sleeping 5-10 seconds between downloads. [yt-dlp wiki](https://github.com/yt-dlp/yt-dlp/wiki/Extractors) `[WEB]`
- YouTube also needs PO tokens for several clients; without them format URLs can return 403. [PO Token guide](https://github.com/yt-dlp/yt-dlp/wiki/PO-Token-Guide) `[WEB]`
- TikTok's embed pages have returned 429 when hit repeatedly. `[PRIOR]`

**How to avoid:**

- One request scheduler per site, shared by every feed and source, with concurrency 1-2, a delay with jitter, and exponential backoff that honours `Retry-After`.
- Send cookies only for the sites and requests that need them. "Can use the browser login" is not "always sends it".
- Backoff state survives restarts, so reopening the app does not retry a block at full speed.
- Do not try to solve captchas. Classify the challenge, stop that site, and tell the user; opening the site in their browser is the usual cure.
- Decide whether a PO token provider is needed only after the YouTube spike shows 403s.

**Warning signs:**
429, 403, "Sign in to confirm", sudden empty responses, TikTok `statusCode` 10204.

**Phase to address:** Engine (scheduler), Sources.

---

### Pitfall 8: Automatic deletion removes something the user wanted

**What goes wrong:**
The worst bug this app can have. Typical routes:

1. Cleanup picks victims, the user presses Save, cleanup then deletes them.
2. Cleanup removes the item on screen or the one "previous" goes back to.
3. Cleanup sweeps a directory and removes files it did not create, because the user pointed the library at a folder with their own files, or put the library inside the cache.
4. The same post is in two feeds; one feed's cleanup deletes the file the other still shows.
5. Save writes over an existing file of the same name.
6. Recovery code after a lost or reset database treats every unknown file as garbage.

**Why it happens:**
"Saved" is a flag checked at one moment, and saved and unsaved files live in the same place.

**How to avoid:**

- **Make it structural.** Unsaved files live in an app-owned cache directory. Save moves the file into the library. Cleanup code has no library path and refuses any path outside the cache root.
- Refuse a library folder that equals, contains, or is inside the cache.
- Delete only paths recorded in the database as created by grabit. No directory sweeps of the library, ever.
- One item state machine (`downloading`, `ready`, `viewed`, `saving`, `saved`, `deleting`, `gone`) with one writer. Both Save and cleanup claim the item with a conditional update inside a transaction; whoever loses does nothing.
- The item on screen is never a candidate, including when leave-behind is 0. "Previous" stops at the oldest item still on disk and never shows a missing file.
- Files belong to the post, not the feed. Delete only when no feed still holds it and it is not saved.
- Save never overwrites. Names include site and post id.
- Cleanup never deletes anything it cannot account for in the library. In the cache it may, because the cache is marked as grabit's own (marker file).

**Warning signs:**
`shutil.rmtree` or a glob near the word library. `if not item.saved: os.remove(...)` across two statements or two threads. Tests that only exercise Save when cleanup is idle.

**Phase to address:** Engine, before any viewer exists. Test Save against cleanup concurrently, not one after the other.

---

### Pitfall 9: A crash leaves disk and database disagreeing

**What goes wrong:**
Power loss or a kill mid-download leaves a half file counted as ready. Mid-delete leaves a row pointing at nothing, or a file nothing remembers. Mid-Save loses the file between two places, above all when the library is on another filesystem, where rename fails (`EXDEV`) and a move is really copy then delete. A library on an unmounted drive means writes land on the root disk under the mount point.

**How to avoid:**

- Download to `name.part` on the same filesystem, verify, `fsync`, rename, then mark `ready`.
- Delete in this order: mark `deleting`, unlink, mark `gone`.
- Save across filesystems: copy to a temp name in the library, `fsync`, rename, commit `saved`, only then remove the cache copy.
- At startup, reconcile every `downloading`, `saving` and `deleting` row. Each has one defined resolution.
- Store library paths relative to the library root. Before writing, check the root is the same folder as before (marker file). A missing root stops Save with a message; it is never recreated silently.
- SQLite in WAL mode, on the local disk, with a single instance of the app (lock file). Two instances run two cleanups.

**Warning signs:**
`.part` files piling up. Items that show as ready and do not open. No test that kills the process mid-operation.

**Phase to address:** Engine.

---

### Pitfall 10: The player cannot play what was downloaded

**What goes wrong:**
Audio with a black picture, a blank window, or a crash, on some machines only.

- TikTok's best formats are often HEVC (`bytevc1`) `[PRIOR]`, and some have been reported without sound ([yt-dlp issues](https://github.com/yt-dlp/yt-dlp/issues?q=is%3Aissue+tiktok+audio+only+sort%3Acreated-desc)) `[WEB]`.
- Chromium-based shells (Electron) depend on VA-API for HEVC, which the NVIDIA proprietary driver lacks without an extra bridge. `[WEB]`
- WebKitGTK shells (Tauri) have known blank-window and no-video faults with NVIDIA, on X11 and Wayland ([Tauri graphics notes](https://v2.tauri.app/develop/debug/linux-graphics/), [WebKit bug 260654](https://bugs.webkit.org/show_bug.cgi?id=260654)), and play through whatever GStreamer plugins the machine happens to have. `[WEB]`
- libmpv's window-handle embedding does not work on native Wayland; it needs the render API. `[WEB]`, unverified today.
- Some distributions ship FFmpeg without H.264/HEVC decoders because of patents. `[WEB]`, unverified today. A player that relies on system codecs differs by machine.
- Qt Multimedia has had freezes when sources are switched quickly ([QTBUG-126617](https://bugreports.qt.io/browse/QTBUG-126617), fixed). `[WEB]`

The development machine is NVIDIA on X11 and its FFmpeg lists only VDPAU acceleration `[MEASURED]`; the test machine may differ in GPU, session type and libraries.

**How to avoid:**

- Choose the player by a spike, not by the toolkit's brochure. Play real files: HEVC and H.264 MP4, VP9 and AV1 WebM, Opus and AAC, GIF, WebP, a very large JPEG. Run it on both machines, on X11 and Wayland.
- The player must carry its own decoders, or the installer must guarantee them.
- Prefer a player that falls back to software decoding by itself.
- Choose download formats the player is proven to handle (for example prefer H.264 on TikTok) rather than "best".
- A file that fails to play is a reported failure, not a black rectangle.
- Booru images can be huge; decode to the display size.

**Warning signs:**
Tested only with YouTube files. A workaround environment variable in the launch script. Sound with no picture.

**Phase to address:** Spikes. This decides the toolkit, so it precedes everything visual.

---

### Pitfall 11: Stalls and memory growth when stepping through hundreds of items

**What goes wrong:**
Each "next" creates a new player, decoder or widget that is never fully released. After a few hundred items memory is in gigabytes or GPU decoder sessions run out. Or every "next" shows a black gap while the file is opened and probed.

**How to avoid:**

- Reuse a small fixed set of players (current and next). Never build one per item.
- Stop and clear the source before loading the next one.
- Preload the next item; decode its first frame or the image ahead of time.
- Probe duration, dimensions and streams at download time and store them.
- Database, filesystem and network work never runs on the UI thread.
- Soak test: step through 500 mixed items automatically and record memory.

**Warning signs:**
Memory that does not level off over 100 items. Delay between items growing with time.

**Phase to address:** Viewer.

---

### Pitfall 12: Reading browser cookies works on the dev machine only

**What goes wrong:**
"Not logged in" though the user is, the wrong profile, or nothing decrypted.

- **Recent cookies are missed.** yt-dlp copies only `cookies.sqlite`, not `cookies.sqlite-wal` `[SOURCE]`. The development profile has a 688 KB WAL beside a 512 KB database right now `[MEASURED]`, and SQLite says [committed data can be lost](https://www.sqlite.org/wal.html) when the WAL is left behind. A fresh login can be invisible.
- **Wrong profile.** With several profiles (the dev machine has two), yt-dlp takes whichever cookie file changed last `[SOURCE]`.
- **Sandboxed Chromium.** yt-dlp searches Flatpak and Snap locations for Firefox, but only `~/.config/...` for Chromium-family browsers `[SOURCE]`.
- **Encrypted Chromium cookies** need the desktop keyring and `secretstorage`; without them v11 cookies are dropped with a warning `[SOURCE]`.
- **Containers** keep separate cookie jars; reading "all" mixes them.
- **Session cookies** that Firefox keeps only in memory are not in the file at all. `[WEB]`, unverified today.
- **YouTube rotates account cookies** in open tabs, so a saved export goes stale ([wiki](https://github.com/yt-dlp/yt-dlp/wiki/Extractors)) `[WEB]`.

**How to avoid:**

- Read with a copy that includes the WAL, or through SQLite's backup interface from a copy of both files.
- Let the user pick browser and profile once; show what was found.
- Re-read at use time. Never save cookies in grabit's database, never write back to the browser, never log them.
- Give only the cookies for the site being requested.
- Send a User-Agent matching the browser they came from.
- Decide which browsers are supported and test each as installed (deb, Snap, Flatpak). Firefox first is the easy case on this machine.

**Warning signs:**
"Works after I restart the browser." `cannot decrypt v11 cookies`. A login wall on a site the user is logged into.

**Phase to address:** Spikes, then Sources.

---

### Pitfall 13: Parsing filter lines with Python's own parser

**What goes wrong:**
"Python syntax with implied strings" looks like a job for `ast.parse`. It is not. Results from today `[MEASURED]`:

| Line | What Python makes of it |
|------|-------------------------|
| `uploader == some-user` | `some` minus `user` |
| `date >= 2024-12-25` | `2024 - 12 - 25`, a number |
| `date >= 2024-01-05` | syntax error (leading zeros) |
| `length < 10:00` | syntax error |
| `views >= 10k`, `length < 1h30m` | syntax error |
| `views >= 1,000` | a tuple: `(views >= 1, 0)` |
| `tags == 1girl` | syntax error |
| `tags == hatsune_miku_(vocaloid)` | a function call |
| `tags == c#` | `c`; the rest is a comment |
| `tags == rating:general`, `tags == >_<`, `words == #fyp`, `uploader == @name` | syntax error |
| `tags == jojo's_bizarre_adventure` | unterminated string |
| `title == cat or dog` | `(title == cat) or dog` |

The silent wrong meanings are worse than the errors.

**How to avoid:**

- Write a small tokenizer and parser for exactly this grammar. Python is the style, not the parser. No `eval`, `exec` or `compile`, ever, and no `eval` behind a restricted namespace.
- After a comparison operator, read a **raw value**: everything up to whitespace, or a quoted string. Only `and`, `or`, `not`, parentheses and operators are special outside it.
- Decide parentheses in values: a `(` directly attached to a value belongs to it (`miku_(vocaloid)`); a grouping `(` must be separate or come first. Balance them, and write the tests.
- **The argument decides the value's type**, never the value's look. `1m` is a million for views and a minute for length. Reject what does not fit the type, naming the line.
- Define once, per type: numbers (`10000`, `10_000`, whether `10k`/`1.5m` exist), durations (`90`, `1:30`, `1h30m`), dates (`2024-12-25`, whether relative forms exist, which time zone, whether `<= day` includes the day).
- Python precedence: `not`, then `and`, then `or`. Test `not a == b and c > 1`.
- `title == cat or dog` must be an error, not a truthy bare word.
- Refuse chains such as `1 < views < 10` unless they are implemented properly.
- Define text matching: what `==` means for a title or a tag list (exact, contains, whole word), case folding, Unicode, underscores against spaces on Gelbooru. "cat" must not quietly match "category".
- Lines combine with `and`; `or` inside a line means **two site lookups**. Compile the source to a list of queries plus a local filter. A branch with nothing to look up (`not`, `!=`, numbers only) makes the source unfetchable and is refused with the reason.
- Cap line length and nesting depth.

**Warning signs:**
`import ast` in the filter module. A regex that splits lines on `and`. No test with `-`, `(`, `:`, `#`, `'` in a value.

**Phase to address:** Filters, early. It is pure logic, fully testable, and every source depends on it. The grammar choices above need the owner's answers.

---

### Pitfall 14: It installs on the dev machine and not on the other one

**What goes wrong:**
The test drive fails before the app opens. Causes:

- The build uses system libraries or codecs the other machine lacks. Qt 6 on X11 commonly needs `libxcb-cursor0`. `[WEB]`, unverified today.
- AppImage needs FUSE 2 (`libfuse2t64` on 24.04), and Ubuntu 24.04's user-namespace restriction stops Electron's sandbox ([Ubuntu discussion](https://discourse.ubuntu.com/t/problem-runing-appimage-files-without-no-sandbox/78361)) `[WEB]`. The development machine has FUSE 2 and has that restriction off `[MEASURED]`, so neither problem would show here.
- Built on a newer glibc than the target has.
- The app finds `ffmpeg`, `yt-dlp` or a JavaScript runtime in the developer's `~/.local/bin`, as this machine provides them `[MEASURED]`.
- A desktop launcher gets a shorter `PATH` than a terminal.
- Removing leaves caches, databases and launcher entries behind; or "remove" takes the library with it.

**How to avoid:**

- One command or one file to install, one to remove.
- Bundle or pin everything the app executes. Resolve no tool from `PATH`.
- Keep config, database and cache in XDG directories. Uninstall removes those and the launcher, and never the library.
- Test each build on a clean user or container that has no developer tools, and do a real second-machine install early, with an empty window if that is all there is.
- Never ask the user to disable the sandbox or change system settings.

**Warning signs:**
Install notes with an `apt install` list. First second-machine test scheduled for the end.

**Phase to address:** Spikes (walking skeleton), then Ship.

## Moderate Pitfalls

### Disk use with long videos
Keep-ahead counts items, not bytes. Ten hour-long videos per feed can be many gigabytes (estimate, roughly 1-2 GB per hour at 1080p). A full disk also breaks the database. **Prevent:** a sensible default resolution cap; check free space before each download; stop downloading and say so when space is low. Whether to add a size limit is the owner's call. **Phase:** Engine, Sources.

### Live streams and premieres
A YouTube "streams" source includes running and scheduled streams; downloading a running one never ends and blocks the queue. **Prevent:** download only finished streams (`live_status` not `is_live` or `is_upcoming`), which needs the per-item request (Pitfall 3); give every download a stall timeout. **Phase:** Sources.

### Uploader means different things
On YouTube, yt-dlp's `uploader` is the display name (`RedLetterMedia`) and the handle is `uploader_id` (`@RedLetterMedia`). TikTok handles can be renamed while the internal id stays. **Prevent:** define per site what `uploader` matches (the handle is what people type), match case-insensitively, and store the stable channel id. A creator lookup that stops resolving is a failure, not "quiet". **Phase:** Sources.

### Promoted posts mixed into listings
Redgifs responses carry `promoted_gifs` and `boosted_gifs` beside `gifs` `[MEASURED]`. **Prevent:** read only the real results and apply filters to everything that enters the queue. **Phase:** Sources.

### Gelbooru's default filter
Without the anonymous `fringeBenefits=yup` cookie, listings hide posts the user can see in their browser `[PRIOR]`. **Prevent:** send it on listing and search pages; send `Referer` on file requests. **Phase:** Sources.

### Auto-downloading material the user must not receive
Booru sites host sexualised drawings of child-like characters, which are illegal to possess in a number of countries. A broad or negation-only tag source saves files to disk before anyone has looked at them (a negation-only query does return results `[MEASURED]`). **Prevent:** this is the owner's decision; ask whether Gelbooru sources carry fixed excluded tags. **Phase:** Sources.

### "Viewed" is undefined
Cleanup and never-again both depend on it. Skipping quickly, an item on screen at exit, or a file that failed to play give different answers. **Prevent:** define one moment (for example, shown on screen) and one owner of that event; a failed playback does not count. Ask the owner. **Phase:** Engine, Viewer.

### Reposts
The same file under a new post id passes "never again". This matches the stated rule (items, by identity). Do not add content matching unless asked. **Phase:** none for v1.

## Technical Debt Patterns

| Shortcut | Immediate Benefit | Long-term Cost | When Acceptable |
|----------|-------------------|----------------|-----------------|
| One generic `yt-dlp -I 1:N` call for all listing | All sites "work" quickly | No cursors, missing fields, TikTok tags and Gelbooru absent | Throwaway spike only |
| Calling the `yt-dlp` found on `PATH` | No bundling work | Silent degradation, differs per machine | Never |
| Filters applied only after download | Simple | Wasted bandwidth and rate limit on rejects | Never for fields known earlier |
| Saved and unsaved files in one folder with a flag | One code path | One bug deletes saved files | Never |
| Missing field treated as 0 or empty | No unknown case | Filters silently wrong | Never |
| `ast.parse` plus patches for implied strings | Parser for free | Wrong meanings, endless special cases | Never |
| Seen list in memory or per session | No schema work | Items repeat after restart | Never |
| Downloads on the UI thread's event loop | Easy wiring | Frozen window, stalls | Never |
| Mocked site responses as the only adapter tests | Fast, green | Tests agree with the code, not with the site | Fine for parsing units, with real-site checks beside them |

## Integration Gotchas

| Integration | Common Mistake | Correct Approach |
|-------------|----------------|------------------|
| yt-dlp | Relying on warnings being harmless | Own environment with extras, startup check, verify output |
| yt-dlp YouTube | Assuming an installed Node is used | Pass the JavaScript runtime explicitly; only Deno is on by default |
| YouTube listing | Reading date and description from the flat list | Per-item request for survivors |
| YouTube tabs | One channel URL for videos, Shorts and streams | Each is a separate tab; a missing tab is empty, not an error |
| TikTok | Treating every listed post as a video | Detect `imagePost`; fetch images itself; reject audio-only results |
| TikTok | Offering hashtag or search sources on yt-dlp | Not available today |
| Redgifs | Using yt-dlp's info dict for filtering | Read the listing response for `hasAudio`, `description`, `type`, `gallery` |
| Gelbooru | Paging by `pid` | `id:<N` cursor |
| Gelbooru | Downloading the displayed image | That is a resized sample; use the "Original image" link `[PRIOR]` |
| Browser cookies | Copying the database alone | Include the WAL; re-read at use |
| ffmpeg | Assuming the system one | Ship it or guarantee it; long YouTube videos need it to merge streams |

## Performance Traps

| Trap | Symptoms | Prevention | When It Breaks |
|------|----------|------------|----------------|
| Detail request for every listed item | Refill takes minutes, 429s | Decide from the listing first | Any narrow filter |
| Re-walking a whole profile to find old posts | Each refill slower than the last | Stored backfill cursor | Creators with hundreds of posts |
| All sources of all feeds refilling at once on launch | Block on first start | Per-site scheduler; active feed first | 3 or more sources on one site |
| Keep-ahead filled with long videos | Disk full, first item very late | One download at a time per feed, resolution cap, play as soon as one is ready | Keep-ahead 10 on long-video sources |
| Full-size decode of booru originals | Stutter, memory spikes | Scale on decode | Images of 8000 px and up |
| Viewed list loaded into memory and checked linearly | Refill slows | Indexed `(feed, site, post id)` | Tens of thousands of views |

## Security Mistakes

| Mistake | Risk | Prevention |
|---------|------|------------|
| Evaluating filter text | Code execution from a pasted filter | Own parser only |
| Site titles or uploader names used in paths | Writing outside the cache or library | One path function: sanitise, cap bytes, confirm inside root, extension from an allowlist |
| Site text rendered as HTML in a web-based shell | Script injection with access to the app's bridge | Render as plain text; strict content policy; no remote pages in the app window |
| Fetching whatever URL a page hands back | Requests to local or unexpected hosts, cookies leaking | Allowlist hosts per site; cookies only to their own domain; check redirects |
| Cookies or signed URLs in logs or the database | Account takeover from a log file | Redact; never persist |
| yt-dlp options built from site or user text | `--exec`-style code execution | Fixed option set inside the adapter |
| Handing untrusted media to an old bundled decoder | Decoder vulnerabilities | Keep the bundled FFmpeg updatable |

## UX Pitfalls

| Pitfall | User Impact | Better Approach |
|---------|-------------|-----------------|
| Empty viewer with no reason | "It's broken" | Say which source is filling, exhausted, or failing and why |
| Waiting for keep-ahead to fill before showing anything | Long first start | Show the first ready item immediately |
| Filter errors found only at fetch time | Feed silently empty | Check the line as it is written; name the line and the problem |
| Impossible filter accepted | Endless scanning | Show how many were examined and how many matched |
| "Previous" landing on a deleted item | Black screen | Disable at the retention edge |
| Save with no confirmation of where | Distrust | Show saved state on the item; make repeat Save do nothing |
| Cleanup the user cannot predict | Fear of losing things | Leave-behind counts exactly the viewed, unsaved items, and nothing else is ever removed |

## "Looks Done But Isn't" Checklist

- [ ] **Each source kind:** run against the real site, not a recorded page
- [ ] **TikTok:** a creator with both videos and photo posts yields playable videos and complete galleries, no audio-only items
- [ ] **YouTube:** videos, Shorts and finished streams each work; a running stream is skipped; a channel without Shorts is not an error
- [ ] **Gelbooru:** a scan passes 20,000 posts; an image, GIF and WebM each download and play
- [ ] **Redgifs:** the sound filter is checked against real items with and without sound
- [ ] **Filters:** every argument has a case where the field is missing, also under `not`
- [ ] **Narrow filter:** matching nothing stops within its budget and says so
- [ ] **Blocked site:** pull the network or feed a challenge page; the source shows failed, not quiet
- [ ] **Never again:** restart, change filters, delete and re-add a source; viewed items do not return (confirm the last case with the owner)
- [ ] **Save race:** press Save while cleanup runs, hundreds of times
- [ ] **Kill test:** `kill -9` during download, delete and Save, then restart
- [ ] **Library on another disk:** Save works; unmounted disk gives a message
- [ ] **Own files in the library folder:** untouched after heavy cleanup
- [ ] **Leave-behind 0 and keep-ahead 1:** nothing on screen disappears
- [ ] **Cookies:** log in, use at once without restarting the browser
- [ ] **Soak:** 500 items stepped, memory level
- [ ] **Second machine:** clean install, play all media kinds, remove, nothing left but the library

## Recovery Strategies

| Pitfall | Recovery Cost | Recovery Steps |
|---------|---------------|----------------|
| Saved files deleted | HIGH, often impossible | Sources may no longer have them. Prevention is the only real answer |
| Site listing breaks | LOW with an update path, HIGH without | Update the downloader or adapter; queue and positions survive |
| Filter meaning changed by a parser fix | MEDIUM | Version the stored filters; re-check all lines on upgrade and show any that no longer parse |
| Wrong item identity stored (URL instead of id) | HIGH | Migration that extracts ids; some items repeat once |
| Player cannot play on the test machine | HIGH if chosen late | Swap the player behind the viewer seam; spike first to avoid this |
| IP or account blocked | MEDIUM | Back off for hours; open the site in the browser; lower rates |
| Database corrupted | MEDIUM | Restore from a periodic backup; never delete library files during recovery; viewed history is otherwise lost |

## Pitfall-to-Phase Mapping

| Pitfall | Prevention Phase | Verification |
|---------|------------------|--------------|
| 1. Listing assumptions | Spikes, Sources | A table of source kind per site, each proven live |
| 2. Silent degradation | Sources, Ship | Startup check fails when a part is removed |
| 3. Missing fields | Filters, Sources | Three-valued tests; field table per site |
| 4. Endless scan, quiet or broken | Engine, Sources | Budget test; challenge-page test |
| 5. Pagination | Engine | Listing with inserted and pinned posts yields no misses or repeats |
| 6. Dead links | Engine, Sources | Download a queued item after a restart |
| 7. Blocks and bans | Engine | Request log stays under the per-site rate |
| 8. Deletion | Engine | Concurrent Save and cleanup test; library untouched |
| 9. Crashes | Engine | Kill tests reconcile cleanly |
| 10. Playback | Spikes, Viewer | Media matrix on both machines |
| 11. Memory and stalls | Viewer | Soak test |
| 12. Cookies | Spikes, Sources | Fresh login visible without browser restart |
| 13. Parser | Filters | The table above as test cases |
| 14. Install | Spikes, Ship | Clean second-machine install and removal |

**Suggested order from the risks:** spikes first (TikTok download, listings, player, packaging), then Filters and Engine, which are testable without sites, then sources one at a time. On today's evidence Redgifs and Gelbooru are the steadiest, YouTube needs setup, and TikTok is the riskiest.

## Questions for the owner that these findings raise

1. TikTok hashtag and search lookups do not work in yt-dlp today. Are creator-only TikTok sources acceptable for a first cut while grabit's own listing is worked out?
2. When exactly is an item "viewed"?
3. Filter values: are `10k`, `1h30m` and relative dates wanted, and what does `==` mean for titles and tags?
4. Should there be a size or resolution limit for long videos?
5. Should Gelbooru sources carry fixed excluded tags?

## Gaps

- TikTok video and photo download with browser cookies (not tried today; no cookies were read).
- YouTube download itself, PO token need, and cookie behaviour (only listing was checked).
- Redgifs tag search limits, rate limits, and media link binding.
- Whether Gelbooru challenges or throttles sustained scanning.
- Player behaviour of every candidate on real hardware; no player was run.
- Package and codec behaviour on the test machine, whose configuration is unknown.

## Sources

- Live checks on 2026-12-26: anonymous yt-dlp listing and extraction calls on YouTube, Redgifs and TikTok; a few Gelbooru listing pages (general rating); one Redgifs listing response; local `ast.parse` trials; file names and sizes in the Firefox profile (contents not read)
- Installed yt-dlp 2026.10.26 source: `extractor/tiktok.py`, `extractor/redgifs.py`, `extractor/youtube/_tab.py`, `cookies.py`, `YoutubeDL.py`
- [yt-dlp Extractors wiki](https://github.com/yt-dlp/yt-dlp/wiki/Extractors), [PO Token guide](https://github.com/yt-dlp/yt-dlp/wiki/PO-Token-Guide), [EJS wiki](https://github.com/yt-dlp/yt-dlp/wiki/EJS)
- [yt-dlp TikTok issues](https://github.com/yt-dlp/yt-dlp/issues?q=is%3Aissue+tiktok+audio+only+sort%3Acreated-desc), [TikTok photo workaround guide](https://ytdlp.org/guides/yt-dlp-for-tiktok)
- [Tauri Linux graphics](https://v2.tauri.app/develop/debug/linux-graphics/), [WebKit bug 260654](https://bugs.webkit.org/show_bug.cgi?id=260654), [Qt FFmpeg configuration](https://doc.qt.io/qt-6/advanced-ffmpeg-configuration.html)
- [SQLite WAL](https://www.sqlite.org/wal.html)
- [Ubuntu AppImage sandbox discussion](https://discourse.ubuntu.com/t/problem-runing-appimage-files-without-no-sandbox/78361)

---
*Pitfalls research for: self-refilling media feed desktop app*
*Researched: 2026-12-26*
