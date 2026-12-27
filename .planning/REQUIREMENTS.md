# Requirements: grabit

**Defined:** 2026-12-27
**Core Value:** Going through a live feed just works: there is always another item ready that matches the user's filters, viewed items clean themselves up, and anything saved is kept.

## v1 Requirements

### Feeds

- [ ] **FEED-01**: User can create, rename and delete feeds; deleting a feed never deletes anything saved from it
- [ ] **FEED-02**: User can add several sources to a feed, and edit or remove them
- [ ] **FEED-03**: User can set a keep-ahead number on a live feed; whenever its unviewed items drop below that number, another matching item is downloaded
- [ ] **FEED-04**: User can set a leave-behind number on a live feed; only that many of the most recently viewed, unsaved items are kept, counting the one on screen, and older ones are deleted automatically
- [ ] **FEED-05**: User can give each source a weight, and the feed's items come up in a shuffle that follows the weights
- [ ] **FEED-06**: An item counts as viewed the moment it appears on screen, and a feed never brings a viewed item up again as new
- [ ] **FEED-07**: The same post found by two sources in one feed comes up once
- [ ] **FEED-08**: Every live feed fills to its keep-ahead number while the app is open, with the feed being viewed first
- [ ] **FEED-09**: A feed's queue, history and place in each source survive closing the app, a crash or a restart
- [ ] **FEED-10**: User can see each source's status: caught up, waiting on the site, or broken and why; a broken source never looks like one with nothing new
- [ ] **FEED-11**: User can see how many posts a source has scanned and how many matched
- [ ] **FEED-12**: User can set a feed's maximum video resolution, which starts at 1080p

### Filters

- [ ] **FILT-01**: User writes a source's filters as lines of Python-style predicates with implied strings, such as `uploader == redlettermedia` and `views >= 1000`; the lines define what is fetched from that source
- [ ] **FILT-02**: Every line under a source must hold; `and`, `or`, `not` and parentheses work within a line
- [ ] **FILT-03**: User can write `in` and `not in` for tags and keywords, such as `landscape in tags`
- [ ] **FILT-04**: User can write short values, such as `10k`, `20m` for a length and `7d` for a date, as well as full numbers and dates
- [ ] **FILT-05**: Each source has its own valid parameters and values, and a filter using anything else is refused as it is written, with the reason
- [ ] **FILT-06**: A source whose filter lines give the website nothing to look up is refused, with the reason
- [ ] **FILT-07**: The filter editor suggests the parameters and values the source accepts as the user types
- [ ] **FILT-08**: User can preview the first few matching posts while editing a source, before saving it
- [ ] **FILT-09**: When a source's filters change, queued items that no longer match leave the queue without counting as viewed, and matching ones replace them

### Sources

A source is the website. Everything else is a filter parameter, written as filter lines under it.

- [ ] **SRC-01**: User can add Gelbooru as a source, with filter parameters for tags in and out
- [ ] **SRC-02**: Every Gelbooru source always excludes the site's tags for sexualised child-like characters; this cannot be switched off
- [ ] **SRC-03**: User can add Redgifs as a source, with filter parameters for uploader, tags in and out, wanted and unwanted keywords in metadata, length, likes, views, sound and quality
- [ ] **SRC-04**: User can add YouTube as a source, with filter parameters for uploader, search, playlist, words in the title, wanted and unwanted keywords in metadata, length, kind (shorts, videos or streams), upload date and views
- [ ] **SRC-05**: User can add TikTok as a source, with filter parameters for uploader, hashtags, search, words, wanted and unwanted keywords in metadata, kind (videos or photo posts), likes, views, length and post date
- [ ] **SRC-06**: When a site needs a login, the app uses the one in the user's own Firefox, with no password or key typed in

### Viewer

- [ ] **VIEW-01**: User views a feed one item at a time and can move to the next and previous item
- [ ] **VIEW-02**: User can view images and animated GIFs
- [ ] **VIEW-03**: User can watch short and long videos, with play, pause, seeking, volume and mute; volume and mute carry over between items
- [ ] **VIEW-04**: User can view a post with several images as one item and move between its images
- [ ] **VIEW-05**: Videos loop by default, and the user can switch to moving on when one ends
- [ ] **VIEW-06**: User can see an item's source, uploader and title, and open the original post in their browser
- [ ] **VIEW-07**: Every viewer action has a key as well as an on-screen control

### Library

- [ ] **LIB-01**: User can press Save on an item, which puts it in the library and excludes it from automatic deletion
- [ ] **LIB-02**: The library is an ordinary folder the user chooses, holding ordinary files with readable names
- [ ] **LIB-03**: User can browse everything they saved inside the app, with the same viewer
- [ ] **LIB-04**: The app's database keeps what the site knew about each downloaded item, such as its Gelbooru tags
- [ ] **LIB-05**: User can remove an item from the library, which deletes its file after asking

### Install

- [ ] **INST-01**: User can install and start the app in one step, with nothing else to install first
- [ ] **INST-02**: User can remove the app and everything it left behind in one step, keeping their library folder
- [ ] **INST-03**: The app checks the project's GitHub repository for updates and updates itself to the latest release version entirely on its own, without being reinstalled by the user

## v2 Requirements

### Library

- **LIB-06**: User can filter the library by stored metadata, such as Gelbooru tags

### Viewer

- **VIEW-08**: User can zoom and pan large images
- **VIEW-09**: Going back to a long video resumes where the user left it

## Out of Scope

| Feature | Reason |
|---------|--------|
| Feed types other than live | Not in v1; the design is kept open for them |
| Windows and macOS | Linux first; others stay possible later |
| Firefox extension, MCP server and built-in agent | Dropped; the feed app replaces them |
| API keys, passwords or accounts typed into the app | The app works through the user's own browser login instead |
| Showing library files grabit didn't save | Considered for v1 and not chosen |
| Live and upcoming YouTube streams | A running stream never finishes downloading; finished ones are covered by SRC-04 |

## Traceability

Which phases cover which requirements. Updated during roadmap creation.

| Requirement | Phase | Status |
|-------------|-------|--------|
| FEED-01 | Phase 1 | Pending |
| FEED-02 | Phase 4 | Pending |
| FEED-03 | Phase 1 | Pending |
| FEED-04 | Phase 1 | Pending |
| FEED-05 | Phase 4 | Pending |
| FEED-06 | Phase 1 | Pending |
| FEED-07 | Phase 4 | Pending |
| FEED-08 | Phase 4 | Pending |
| FEED-09 | Phase 1 | Pending |
| FEED-10 | Phase 1 | Pending |
| FEED-11 | Phase 4 | Pending |
| FEED-12 | Phase 6 | Pending |
| FILT-01 | Phase 1 | Pending |
| FILT-02 | Phase 1 | Pending |
| FILT-03 | Phase 1 | Pending |
| FILT-04 | Phase 1 | Pending |
| FILT-05 | Phase 1 | Pending |
| FILT-06 | Phase 1 | Pending |
| FILT-07 | Phase 4 | Pending |
| FILT-08 | Phase 4 | Pending |
| FILT-09 | Phase 4 | Pending |
| SRC-01 | Phase 1 | Pending |
| SRC-02 | Phase 1 | Pending |
| SRC-03 | Phase 5 | Pending |
| SRC-04 | Phase 6 | Pending |
| SRC-05 | Phase 2 | Pending |
| SRC-06 | Phase 1 | Pending |
| VIEW-01 | Phase 1 | Pending |
| VIEW-02 | Phase 1 | Pending |
| VIEW-03 | Phase 1 | Pending |
| VIEW-04 | Phase 2 | Pending |
| VIEW-05 | Phase 2 | Pending |
| VIEW-06 | Phase 3 | Pending |
| VIEW-07 | Phase 3 | Pending |
| LIB-01 | Phase 3 | Pending |
| LIB-02 | Phase 3 | Pending |
| LIB-03 | Phase 3 | Pending |
| LIB-04 | Phase 1 | Pending |
| LIB-05 | Phase 3 | Pending |
| INST-01 | Phase 1 | Pending |
| INST-02 | Phase 1 | Pending |
| INST-03 | Phase 1 | Pending |

**Coverage:**
- v1 requirements: 42 total
- Mapped to phases: 42
- Unmapped: 0

---
*Requirements defined: 2026-12-27*
*Last updated: 2026-12-27 after adding self-update*
