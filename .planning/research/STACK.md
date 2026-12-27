# Stack Research

> **Since this was written (2026-12-27):** PROJECT.md and REQUIREMENTS.md win wherever they differ. The only machine is this one (Linux Mint 22.3, X11, NVIDIA RTX 3060); "test machine" means it. The earlier product's code is deleted and cannot be reused.

**Domain:** Linux desktop media-feed app (self-refilling feeds of video and images from TikTok, Redgifs, Gelbooru and YouTube; built-in viewer; saved library)
**Researched:** 2026-12-26
**Confidence:** MEDIUM overall. HIGH for versions, Gelbooru, Redgifs, YouTube and TikTok-creator listing. MEDIUM-LOW for TikTok hashtag/search, the libmpv-in-Qt embed (not run) and the bundle recipe (not built).

**How to read confidence here**
- **HIGH**: checked today against a package registry or primary source, or run today.
- **MEDIUM**: one live observation, or official docs without a run.
- **LOW**: web search only, or inference. Not to be relied on without a spike.

Live checks were anonymous (no browser cookies), from the development machine, listing metadata only. No media was downloaded.

## The short version

Python, Qt Widgets (PySide6) with **libmpv** as the one viewing surface, **yt-dlp** for YouTube and TikTok, small **hand-written listing clients** for Gelbooru, Redgifs and TikTok creators, a **hidden QtWebEngine page** for TikTok hashtag and search, a **lark** grammar for filter lines, stdlib **sqlite3**, and a single **AppImage** built from a **pixi** environment. **gallery-dl is not a dependency.**

## Recommended Stack

### Core Technologies

| Technology | Version | Purpose | Why Recommended | Confidence |
|------------|---------|---------|-----------------|------------|
| Python | 3.14 | Language | Both media engines that matter (yt-dlp, libmpv bindings) are first-class here, and the old TikTok/Redgifs/Gelbooru knowledge is Python. 3.15 is out (conda-forge 3.15.3) but buys nothing yet. | HIGH |
| PySide6 (Qt 6, **Widgets**) | 6.12.1 | Window, lists, filter editor, library grid, X11 and Wayland | Official Qt binding, LGPL, wheels include QtWebEngine (needed for TikTok hashtag/search). Widgets rather than QML: the UI is forms, lists and one video surface, and `QOpenGLWidget` is the simplest host for libmpv. | HIGH (version), MEDIUM (choice) |
| libmpv (mpv) | 0.42.0 (conda-forge, ships `lib/libmpv.so.2`) | The viewer: video, loops, seeking, GIF/WebP/AVIF, stills, galleries | One surface handles every media kind v1 needs. Plays H.264, HEVC, VP9 and AV1 in software regardless of GPU, and uses NVDEC or VA-API with `hwdec=auto`, so it does not depend on `nvidia-vaapi-driver`. | HIGH (version and file), MEDIUM (behaviour in our app, not run) |
| python-mpv (PyPI `mpv`) | 1.0.8 | ctypes binding, incl. `MpvRenderContext` | Exposes the render API with `x11_display` and `wl_display` parameters (read in source). Released 2025-04, older than mpv 0.42; the C API it uses is stable. | MEDIUM |
| FFmpeg | 9.1.0 (conda-forge) | Decoding under mpv, stream merging under yt-dlp | FFmpeg 9.0 added animated WebP decode and demux (FFmpeg Changelog). Older builds, including Ubuntu 24.04's 6.1, cannot play animated WebP at all. | HIGH |
| yt-dlp | 2026.12.12, extras `default,curl-cffi,secretstorage` | YouTube listing and download; TikTok creator and video download; browser cookie reading | Lazy generator listings, verified today for YouTube and TikTok creators. Pin exactly and ship new builds often: site breakage is the normal failure. | HIGH |
| yt-dlp-ejs + deno | 0.9.0 + 2.9.x | YouTube JavaScript challenges | yt-dlp enables deno by default for this (minimum 2.3.0 per its wiki). Must be in the bundle; it is not otherwise installed. About 95 MB. | HIGH |
| curl-cffi | 0.17.1 (`<0.18` required by yt-dlp) | All HTTP the app does itself | Browser TLS/header impersonation, already a yt-dlp dependency. Used for listing Gelbooru, Redgifs, TikTok creators and for direct file downloads. | HIGH |
| lark | 1.3.1 | Filter line grammar | Handles bare values that Python cannot tokenize (see below); LALR parser can report which tokens are acceptable at the cursor, which the editor can use. | HIGH (grammar run today) |
| SQLite, stdlib `sqlite3` | bundled with Python | Feeds, sources, filters, seen items, candidates, files, metadata, tags | One local user, one process writing. WAL mode, `STRICT` tables, `PRAGMA user_version` for migrations. No ORM. | HIGH |

### Supporting Libraries

| Library | Version | Purpose | When to Use | Confidence |
|---------|---------|---------|-------------|------------|
| `PySide6.QtWebEngine*` | 6.12.1 (in PySide6) | Hidden page that lets TikTok's own JavaScript sign hashtag and search requests | Only for TikTok hashtag/search (and collections if yt-dlp stays broken) | MEDIUM (hashtag), LOW (search) |
| secretstorage | 3.5.0 | Decrypt Chromium-family cookies through the desktop keyring | Via the yt-dlp extra; Cinnamon and GNOME use Secret Service | HIGH |
| platformdirs | 4.16.0 | Default data, config and cache paths | Always, with a `--data-dir` override for test drives | HIGH |
| stdlib `html.parser` | n/a | Gelbooru listing and post pages | Enough for these pages | HIGH |
| stdlib `dataclasses` | n/a | Internal models | Nothing crosses a network API any more, so pydantic is not needed | MEDIUM |

### Development Tools

| Tool | Version | Purpose | Notes |
|------|---------|---------|-------|
| pixi | 0.87.0 | One lockfile for native libraries (conda-forge) and PyPI wheels | Develop against the same libmpv and FFmpeg that ship. System libmpv here is 0.37 on FFmpeg 6.1, so developing against it would hide differences. |
| ruff | 0.17.8 | Lint and format | |
| mypy | 2.5.0 | Types | |
| pytest, pytest-qt | 9.2.0, 4.5.0 | Tests | Listing clients need live tests against the real sites, run on demand; fixtures alone test our code against our code. |
| appimagetool | current | Build the AppImage | Use the static type2 runtime (latest tagged 20251108), which does not need `libfuse2`. |

## Installation

```bash
# Development machine
pixi init
pixi add python=3.14 mpv=0.42 ffmpeg=9.1 deno=2.9
pixi add --pypi "PySide6==6.12.1" "mpv==1.0.8" \
  "yt-dlp[default,curl-cffi,secretstorage]==2026.12.12" "lark==1.3.1" "platformdirs>=4.16"
pixi add --pypi ruff mypy pytest pytest-qt
```

```bash
# Install
chmod +x grabit-x86_64.AppImage && ./grabit-x86_64.AppImage --data-dir ./grabit-data
# Remove: delete the AppImage and grabit-data
```

## Desktop toolkit and viewer

| Option | Instant next, loop, seek | Animated GIF / WebP / AVIF | HEVC / AV1 and hardware decode | X11 / Wayland | Packaging | Verdict |
|--------|--------------------------|----------------------------|--------------------------------|----------------|-----------|---------|
| **PySide6 + libmpv** | All native (`loadfile`, `loop-file=inf`, exact seek) | All via FFmpeg 9 | Software always; NVDEC and VA-API | Both, through the render API | Bundle libmpv and FFmpeg | **Use** |
| PySide6 + QtMultimedia | Gapless switching needs two players | GIF/WebP via `QMovie`; PySide6 ships **no AVIF plugin** (checked) | Qt docs: VA-API texture conversion off by default; VDPAU among untested backends; no NVDEC documentation found | Both | Easiest | Weaker viewer |
| GTK4 + libmpv | Same as mpv | Same | Same | Both (Wayland best) | PyGObject and GTK are harder to bundle | No embedded Chromium for TikTok |
| GTK4 + GStreamer | Manual pipeline work | Weak | Depends on installed plugins | Both | Plugin set is fragile | No |
| Tauri | Web `<video>` | Web | WebKitGTK: documented blank-window problems on NVIDIA | Both | Depends on system WebKitGTK and GStreamer | No |
| Electron | Web `<video>` | Good | Chromium HEVC hardware decode on Linux/NVIDIA is reported unreliable (forum reports only, LOW) | Both | Easy to bundle | Second language plus a Python sidecar for yt-dlp |

**How to embed (MEDIUM, spike first):**
- Use the **render API** in a `QOpenGLWidget` with `vo=libmpv`. Do not use `wid`: it is an X11 window ID and does not work on native Wayland.
- Pass the native display to the render context (`app.nativeInterface().display()`, present in PySide6 6.12.1 stubs, as `x11_display` or `wl_display`). mpv's `render_gl.h` requires this for Intel/AMD hardware decoding.
- Set `LC_NUMERIC` to `C` after creating `QApplication`; libmpv requires it and Qt changes the locale.
- mpv's update callback arrives on an mpv thread. Only emit a queued Qt signal from it; never call mpv from inside it.
- Set `hwdec=auto`, `keep-open=yes`, `loop-file=inf` for short clips, `image-display-duration=inf` for stills.

**Instant start of the next item.** Keep-ahead means the next items are already files on disk, so start is a local `loadfile`. Use one mpv instance and measure before adding a second paused one. `prefetch-playlist` only opens the next entry as the current one finishes reading, and does nothing for going backwards.

**Galleries** are one item with several files in the database; the viewer steps through them with its own gallery index. TikTok photo posts have a music track, which mpv can attach as an external audio file.

**Thumbnails** for the library grid: `QImageReader` for stills, a libmpv or ffmpeg frame grab for video, cached as files.

## Media fetching

### Site x listing kind

| Site | Creator | Tag / hashtag | Search | Playlist |
|------|---------|---------------|--------|----------|
| **TikTok** | **Works.** yt-dlp `tiktok:user` (run today) or own client on `creator/item_list`. Newest first, resumable by timestamp cursor. HIGH | **Works only through a browser page.** yt-dlp marks it broken (run: "No working app info"); gallery-dl has none; unsigned request returns an empty body; hidden QtWebEngine page returned 30 posts per page over 5+ pages, anonymously. MEDIUM | **Unproven.** No tool; unsigned request empty; hidden page shows a login wall without cookies. Expected to work with browser cookies, not tested. LOW | **Unreliable.** Collections: yt-dlp `tiktok:collection` returned 0 entries for its own test URL today. LOW |
| **Redgifs** | **Works.** Own client `/v2/users/{u}/search` (run). yt-dlp and gallery-dl also work (run). HIGH | **Works with own client** `/v2/gifs/search?tags=A,B` (AND; 38 of 40 matched). yt-dlp and gallery-dl send `search_text`, which does not filter by tag. HIGH | **Works, fuzzy.** `/v2/gifs/search?search_text=` (run), stops at 10,000 results. gallery-dl's `search?query=` form returns "Not found" (run). HIGH that it lists, MEDIUM that results are useful | **Niches** `/v2/niches/{n}/gifs` (run, HIGH). **User collections**: in gallery-dl; endpoint answers, no items seen (MEDIUM) |
| **Gelbooru** | **Works.** Artist is a tag; uploader is `user:NAME`. Own HTML client (run). HIGH | **Works.** HTML listing, 42 per page (run). HIGH. gallery-dl uses the JSON API, which returns 401 without a key | **Works.** Same as tags: `-tag`, `{a ~ b}`, `rating:`, `score:>=`, `sort:` (run). HIGH | **Pools** `page=pool&s=show` (run, 39 items). MEDIUM |
| **YouTube** | **Works.** yt-dlp `/videos`, `/shorts`, `/streams`, `/search?query=` (run). HIGH | **Hashtag pages work** (run). Uploader keyword tags cannot be listed. HIGH | **Works, relevance order only.** The upload-date sort parameter returned unsorted dates (run). HIGH that it lists, MEDIUM on ordering | **Works.** yt-dlp (run). HIGH |

### Per site

**Gelbooru: own client, scraping only.** No JSON post API (standing ruling, and it needs a key).
- Send cookie `fringeBenefits=yup` and a post-page `Referer` for files.
- Filter on the server: the site's own query language covers tags in and out.
- Thumbnails in the listing carry tags, score and rating, so little needs a post page before filtering.
- Anonymous paging stops past `pid=20000` ("Unable to go this deep", run). Page with `id:<LASTID` instead (run). New items: `id:>MAXID`. Cursors by id do not work with `sort:score`.
- Tag suggestions and counts: `index.php?page=autocomplete2&term=` (the search box's own request, run). Use it to validate tag values.

**Redgifs: own client.** The site is a script application with no listing in its HTML, so the client does what the page does: fetch `/v2/auth/temporary` (no account, no typed key), then call the listing endpoints.
- The token response records the caller's address and user agent; keep one session and user agent for listing and download.
- Valid orders on tag search: `top`, `top7`, `top28`, `latest`, `score`, `trending` (from the server's own error). `count` up to at least 100.
- Items carry `tags, description, duration, hasAudio, width, height, likes, views, createDate, userName, type (1 video, 2 image), gallery`, which covers every Redgifs filter in PROJECT.md.
- Apply tag exclusion in our filter code.

**TikTok: three routes.**
1. Creator: list with our own small client modelled on yt-dlp's (`secUid` from the profile page, then `creator/item_list` with a `createTime` cursor). Own client because yt-dlp's flat entries drop raw fields (photo-post images, hashtag list) and hide the cursor. gallery-dl is unsuitable: asked for 2 items it walked page after page (run), so it is not lazy.
2. Hashtag and search: off-the-record `QWebEngineProfile`, cookies copied in from the user's browser, a script injected at document creation that records the page's `fetch`/XHR responses, scrolling for more. Ranked, not chronological, and the cursor lives in the page: after a restart walk from the top and skip seen ids.
3. Download: video through yt-dlp; photo posts from the image URLs in the listing data, in the same cookie session.

Risk: captcha or bot detection can stop route 2 at any time. It needs its own early spike with real cookies.

**YouTube: yt-dlp.**
- Flat listing is a lazy generator (95 entries walked in 0.9 s, run). It gives id, title, duration, view count, approximate date; search and playlists also give uploader and a description snippet.
- `tags`, full `description`, exact `upload_date` and likes need one extraction per video (2.7 s, run). Guest rate limit is about 300 videos per hour (yt-dlp wiki). So evaluate the cheap fields first, extract only survivors, and cache.
- Stay anonymous by default. The yt-dlp wiki warns that using an account's cookies risks a ban; send them only for content that needs them.
- Resumption: yt-dlp does not expose continuation tokens. Re-walk from the top and skip seen ids; store unchosen candidates in the database.
- Format: prefer a cap such as `-S res:1080,vcodec:h264` so an unknown test GPU decodes it cheaply (design choice, MEDIUM). AV1 and VP9 were offered and mpv plays both.

### Why not the existing multi-site tools

gallery-dl 1.32.23 fails the needs at every site: Gelbooru wants an API key, TikTok user listing is eager, Redgifs search is broken, YouTube is only a yt-dlp pass-through. Keep it as reading material.

## Filter lines: `lark`, not `ast`

`ast.parse(mode="eval")` was run against realistic values:

| Line | `ast` result |
|------|--------------|
| `uploader == some-user` | silently a subtraction |
| `uploader == john.doe` | attribute access |
| `tags == kurumi_(blue_archive)` | a function call |
| `uploader == 3blue1brown`, `uploaded >= 2024-01-01`, `length < 1:30`, `hashtag == #x`, `tag == ^_^` | `SyntaxError` |

Rewriting the text before `ast` sees it means writing a tokenizer anyway. A short lark LALR grammar parsed all of these correctly today:

```lark
?start: or_
?or_: and_ ("or" and_)*
?and_: not_ ("and" not_)*
?not_: "not" not_ -> negate
     | "(" or_ ")"
     | compare
compare: WORD OP value
value: STRING | WORD | OPWORD
OP: "==" | "!=" | ">=" | "<=" | ">" | "<" | /not\s+in(?=\s)/ | /in(?=\s)/
WORD: /(?!(?:and|or|not|in)(?![^\s()]))[^\s()=<>!'"](?:[^\s()=<>!'"]|\([^\s()]*\))*/
OPWORD.-1: /[^\s()'"]+/
STRING: /"(?:\\.|[^"\\])*"|'(?:\\.|[^'\\])*'/
%import common.WS_INLINE
%ignore WS_INLINE
```

- Parentheses attached to a word belong to the word; parentheses on their own group.
- The grammar returns **strings only**. Each source declares its arguments with a type (count, duration, date, text, tag set) and allowed operators, and that table converts and validates. This is PROJECT.md's "arguments and values are built per source".
- Each source then splits the validated tree in two: what the site can be asked (Gelbooru tags, a creator, a search) and what is checked locally.
- `in` / `not in` are in the grammar as PROJECT.md's "proposed, not yet decided"; drop them if declined. Chained comparisons (`10 < views < 100`) are not included.

## Browser cookies

Use `yt_dlp.cookies.extract_cookies_from_browser()` (read in source): Firefox including its Flatpak and Snap paths, plus Brave, Chrome, Chromium, Edge, Opera, Vivaldi, Whale with keyring decryption. One cookie jar then feeds yt-dlp, curl-cffi and, through `QWebEngineCookieStore`, the hidden page. Read at use time, hold in memory, never write to the database or logs. It is not a promised public API of yt-dlp, so wrap it in one module. HIGH.

## Process layout (stack implication)

Run listing and downloading in a **separate worker process** that sends plain records back. yt-dlp is heavy pure Python and would compete with the viewer for the interpreter lock, and a hung extractor can be killed. The QtWebEngine listing must stay in the GUI process (it is Qt). MEDIUM.

## Packaging

**AppImage.** One file, nothing installed, delete to remove, reads the host browser's profile without permission setup.

Build: resolve the pixi environment, make it relocatable, prune it, wrap with appimagetool. The recipe has **not** been built yet; do it in the first phase, because the test drive depends on it.

Things the recipe must get right:

| Point | Detail |
|-------|--------|
| Native libs | libmpv and FFmpeg from conda-forge target glibc 2.17, so the test machine's distro version matters little. conda-forge FFmpeg pulls in OpenVINO, so expect several hundred MB in total (estimate, LOW). |
| Finding libmpv | python-mpv uses `ctypes.util.find_library`; `AppRun` must set the library path to the bundle. |
| One FFmpeg | PyPI PySide6 carries its own FFmpeg with the same sonames as conda's. Never import QtMultimedia, and delete it from the bundle. |
| PySide6 source | PyPI, not conda-forge: conda-forge `pyside6` does not depend on a WebEngine package. |
| `libxcb-cursor.so.0` | Not inside the PySide6 wheel (checked); bundle it or Qt's xcb plugin fails to load. |
| GPU drivers | OpenGL, VA drivers and NVIDIA's decode library come from the host. A conda libva may need `LIBVA_DRIVERS_PATH` pointed at the host's drivers. |
| WebEngine sandbox | This Mint allows unprivileged user namespaces. Ubuntu 23.10+ restricts them and AppImages with Chromium often fail there. If the test machine is Ubuntu, this needs an answer (an AppArmor profile, or running the sandbox off, which weakens protection while loading remote pages). |
| State | Never redirect `HOME` (AppImage "portable home" would hide the browser profiles). Point the app's data, yt-dlp cache, `DENO_DIR` and thumbnails at `--data-dir`. |
| Licence | conda-forge mpv and FFmpeg builds are GPL; the repository is MIT. Matters only if builds are distributed to others. |


## Alternatives Considered

| Recommended | Alternative | When to Use Alternative |
|-------------|-------------|-------------------------|
| Qt Widgets | Qt Quick/QML | If the look calls for animated transitions. libmpv then needs `QQuickFramebufferObject` and Qt Quick forced to OpenGL. |
| libmpv | QtMultimedia | If bundling libmpv proves impossible. Expect to lose animated AVIF and reliable NVIDIA decode. |
| Hidden QtWebEngine | Playwright-driven browser | If TikTok blocks QtWebEngine. Adds a second browser to bundle. |
| lark | Hand-written recursive descent (about 150 lines) | If error messages from lark prove too vague for the editor. |
| AppImage | Flatpak | If the app is published, or the sandbox problem bites. Costs: runtime download, explicit access to browser profiles and keyring. |
| pixi | uv with system libmpv | Never for a shipped build; the player would differ per machine. |

## What NOT to Use

| Avoid | Why | Use Instead |
|-------|-----|-------------|
| `ast` or `eval` for filter lines | `ast` misreads or rejects ordinary values; `eval` runs code | lark grammar |
| gallery-dl | API key on Gelbooru, eager TikTok listing, broken Redgifs search | Own listing clients |
| Gelbooru's `dapi` JSON API | Needs an account key (401 run); ruled out by the user | HTML listing |
| Redgifs `search_text` for tags | Does not filter by tag (run) | `tags=` plus local check |
| mpv `wid` embedding | X11 only | Render API |
| mpv's built-in `ytdl` hook for feed playback | Feeds play downloaded files; streaming would bypass keep-ahead and filters | Download first |
| QtMultimedia alongside libmpv | Two FFmpeg builds with the same sonames in one process | libmpv only |
| Tauri | WebKitGTK video and NVIDIA rendering depend on the host | PySide6 |
| browser-cookie3, rookiepy | Last releases 2025-01 and 2024-11 | yt-dlp's cookie module |
| httpx/httpx2 for site requests | No browser TLS impersonation | curl-cffi |
| SQLAlchemy, Alembic | A dozen tables, one writer | `sqlite3` with `user_version` |
| `pip`/`uv tool install` as the test-drive route | Needs tools and libraries set up first and leaves residue | AppImage |

## Stack Patterns by Variant

**If the test machine is Ubuntu 24.04 or later:**
- Test the WebEngine sandbox in the packaging spike
- Because Ubuntu restricts the user namespaces Chromium needs

**If TikTok hashtag/search fails in the spike:**
- Ship TikTok creator sources first and keep working the browser route
- Because creator listing does not depend on it (the user's rule: a limit is worked through, not dropped)

**If the test machine has no NVIDIA/AMD/Intel decode for AV1:**
- Prefer H.264 in the YouTube format sort
- Because long 1080p AV1 in software costs CPU

## Version Compatibility

| Package A | Compatible With | Notes |
|-----------|-----------------|-------|
| yt-dlp 2026.12.12 | Python >=3.11; curl-cffi >=0.5.10,<0.18 excluding 0.6 to 0.9; yt-dlp-ejs ==0.9.0 | Its `deno` extra asks deno >=2.9.8; the conda deno 2.9.8 satisfies it |
| PySide6 6.12.1 | Python >=3.10,<3.16 | Its wheels bundle FFmpeg 9.0.2 |
| mpv 0.42.0 (conda-forge) | FFmpeg >=9.0.2,<10; glibc >=2.17 | GPL build |
| python-mpv 1.0.8 | libmpv.so.2 | Predates mpv 0.42; confirm in the spike |

## Open items for the roadmap

1. **Spike A (first):** libmpv render API in a PySide6 window, inside an AppImage, on the test machine. Loop, seek, animated WebP/AVIF, HEVC, AV1, hardware decode.
2. **Spike B:** TikTok hashtag and search in the hidden page with real browser cookies, including what happens on captcha and whether collections can be captured.
3. **For the user:** which distribution, desktop and GPU the test machine has; which browser to borrow logins from.
4. **For the user:** Redgifs and TikTok can only be listed through the endpoints their own pages call, with no account key. Confirm this is within "scraping, no APIs".
5. Not checked: Gelbooru or Redgifs behaviour under sustained use (rate limits), and anything with logged-in cookies.

## Sources

**Run or read today (HIGH unless noted):**
- yt-dlp 2026.12.12 wheel: `extractor/tiktok.py`, `extractor/redgifs.py`, `cookies.py`, `METADATA`; flat listings run against YouTube, TikTok, Redgifs
- gallery-dl 1.32.23 wheel: `extractor/gelbooru.py`, `tiktok.py`, `redgifs.py`; simulate runs against Redgifs and TikTok
- Anonymous requests to gelbooru.com, api.redgifs.com, tiktok.com; one offscreen QtWebEngine run on TikTok
- PySide6 6.12.1 wheel: `QtGui.pyi`, image format plugins, bundled libraries; python-mpv 1.0.8 `mpv.py`
- https://pypi.org/ and https://api.anaconda.org/package/conda-forge/ JSON: versions and dependencies

**Official documents (MEDIUM):**
- https://github.com/FFmpeg/FFmpeg/blob/master/Changelog and https://ffmpeg.org/download.html
- https://github.com/mpv-player/mpv: `include/mpv/render.h`, `render_gl.h`, `DOCS/man/options.rst`
- https://github.com/yt-dlp/yt-dlp/wiki: Extractors, EJS, PO-Token-Guide
- https://doc.qt.io/qt-6/advanced-ffmpeg-configuration.html
- https://v2.tauri.app/develop/debug/linux-graphics/

**Web search (LOW):**
- Chromium HEVC on Linux/NVIDIA: forum reports, e.g. https://forum.endeavouros.com/t/hevc-hardware-acceleration-in-chrome-brave-chromium/79113
- AppImage and Ubuntu user-namespace restriction: https://discourse.ubuntu.com/t/problem-runing-appimage-files-without-no-sandbox/78361

---
*Stack research for: Linux desktop media-feed app*
*Researched: 2026-12-26*
