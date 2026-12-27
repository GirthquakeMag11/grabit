# grabit

## What This Is

grabit is a Linux desktop app for making "feeds" out of media websites. The user creates a feed, adds sources to it, and writes filters under each source that define what is fetched from it. A live feed downloads media as the user goes through it, shows it in a built-in viewer one item at a time, and cleans up after itself, except for what the user saves to their library.

## Core Value

Going through a live feed just works: there is always another item ready that matches the user's filters, viewed items clean themselves up, and anything saved is kept.

## Requirements

### Validated

(None yet — ship to validate)

### Active

**Feeds**
- [ ] User can create a feed, add several sources to it, and give each source several filters
- [ ] Live feed: downloads media from its sources as the user goes through it
- [ ] Keep-ahead number per live feed: another item is downloaded whenever the number of unviewed items drops below it
- [ ] Leave-behind number per live feed: only that many of the most recently viewed, unsaved items are kept; older ones are deleted automatically
- [ ] Items from a feed's sources come up in a weighted shuffle, with a weight the user can set per source
- [ ] A feed never shows an item again once it has been viewed; a source with nothing new goes quiet until something new is posted

**Sources and filters**
- [ ] Sources for TikTok, Redgifs, Gelbooru and YouTube
- [ ] A source is the website; everything other than that is a filter parameter, including uploader, tags, hashtags, search and playlist
- [ ] Filter parameters cover anything the site can list, not only creators
- [ ] Filters are written as lines of predicates in Python syntax with implied strings: `uploader == redlettermedia`, `views >= 1000`
- [ ] One condition per line; all lines under a source must hold; `and`, `or`, `not` and parentheses work within a line
- [ ] The filter lines define what is fetched from the source they are under
- [ ] Valid parameters and their values are built and managed per source, all used through the same simple style
- [ ] Gelbooru: tags in and out
- [ ] YouTube: uploader; search; playlist; positive and negative keywords in metadata; length; shorts, videos or streams; upload date and views; words in the title
- [ ] TikTok: uploader; search; positive and negative keywords in metadata; videos or photo posts; words and hashtags; likes and views; length and post date
- [ ] Redgifs: uploader; positive and negative keywords in metadata; tags in and out; length; likes and views; sound and quality
- [ ] Sources can use the logins from the user's own browser when a site needs them

**Viewer and library**
- [ ] Viewer shows one queued item at a time, with moves to the next and previous item
- [ ] Viewer handles short videos, images and GIFs, galleries (several images kept together as one item), and long videos
- [ ] Save button puts the item in the user's library and excludes it from automatic deletion
- [ ] Library is an ordinary folder the user chooses, which the app can also browse with the same viewer
- [ ] Data and metadata about downloaded items is stored in the application's database, including what the site knew about them, such as Gelbooru tags

**Install and update**
- [ ] The app is installed and removed in one step each
- [ ] The app checks the project's GitHub repository for updates and updates itself to the latest release version entirely on its own, without being reinstalled by the user

### Out of Scope

- Feed types other than live — not in v1, but the design is kept open for them
- Filtering the library by stored metadata, such as Gelbooru tags — not in v1; v1 stores the data that makes it possible
- Windows and macOS — Linux first; others stay possible later
- The old grabit's Firefox extension, MCP server and built-in agent — dropped; the feed app replaces them
- Site APIs that need keys or credentials typed into the app — the app borrows the browser's cookies instead

## Context

- Started fresh on 2026-12-26. An earlier product of the same name (a download daemon with a Firefox extension) was abandoned, and its code and history deleted at the user's word. Nothing from it is available to reuse; what its measurements showed about the sites is in the research.
- Everything is built, tested and used on this one machine: Linux Mint 22.3, X11 with Cinnamon, NVIDIA RTX 3060. No other machine is involved (the user, 2026-12-27).

## Constraints

- **Platform**: Linux desktop app with its own window — chosen by the user
- **Access**: scraping with browser cookies and headers, no API keys or credentials — the user's standing preference; a site's limits are worked through, not a reason to drop it
- **Filter style**: one simple style for every source; sources differ only in their arguments and values — the user's design
- **Extensibility**: feed types are kept open in the design, with only live feeds built — the user's scope

## Key Decisions

| Decision | Rationale | Outcome |
|----------|-----------|---------|
| Restart as a media feed app | The user's new direction, "a much more fun idea" | — Pending |
| Feed > sources > filter lines | A feed can have several sources, a source several filters | — Pending |
| A source is the website; everything else is a filter parameter | The user's design. What the app asks the site for and what it checks itself is internal, never a separate step for the user | — Pending |
| Filters are Python-style predicates with implied strings, one per line | Simple, and the same for every source | — Pending |
| Parameters and values are defined per source | Which filters matter depends on the source | — Pending |
| Weighted shuffle across sources | Blends sources, with control over how often each appears | — Pending |
| Viewed items never repeat in a feed | User's choice | — Pending |
| Library is a folder plus an in-app view, with metadata in a database | Files stay ordinary; metadata enables later filtering | — Pending |
| The app updates itself from the repository's GitHub releases | The user never reinstalls it | — Pending |
| The repository's history is cleared and the repository made public | The user: the old history "is not worth anything"; a public repository lets the app read releases without a login | — Pending |
| Built, tested and used on this machine only | The user's decision | — Pending |
| Desktop app, Linux only for v1 | Quickest route to something usable | — Pending |
| Drop the extension, MCP server and agent | The feed app replaces them | — Pending |

## Proposed by the agent, not yet decided by the user

- Quotes are needed in a filter only when a value contains spaces
- A source whose filter lines give the site nothing to look up is refused, with the reason (FILT-06)
- Text comparisons with `==` are exact, and an uploader is matched by its handle, ignoring case

## Evolution

This document evolves at phase transitions and milestone boundaries.

**After each phase transition** (via `/gsd-transition`):
1. Requirements invalidated? → Move to Out of Scope with reason
2. Requirements validated? → Move to Validated with phase reference
3. New requirements emerged? → Add to Active
4. Decisions to log? → Add to Key Decisions
5. "What This Is" still accurate? → Update if drifted

**After each milestone** (via `/gsd-complete-milestone`):
1. Full review of all sections
2. Core Value check — still the right priority?
3. Audit Out of Scope — reasons still valid?
4. Update Context with current state

---
*Last updated: 2026-12-27 after adding self-update*
