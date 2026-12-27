# Roadmap: grabit

## Overview

The first phase puts a working app on the owner's machine: one live Gelbooru feed that fills itself, plays, cleans up and never repeats, in an app that updates itself. Every later phase then arrives as an update. It carries everything the rest shares, so four phases can then run side by side: TikTok, saving to a library, feeds that mix several sources, and YouTube. Redgifs follows TikTok, which brings the viewing of posts with several images that Redgifs galleries also need.

These hold in every phase:

- Building, testing and use all happen on this one machine (Linux Mint 22.3, X11, NVIDIA RTX 3060). Development and test runs never touch the installed app's feeds, cache or library.
- A phase ends with a release the owner uses. From Phase 2 on, the installed app updates itself to it.
- A viewer action added by any phase comes with both a key and an on-screen control.
- A site is a source; everything else about it is a filter parameter, written as lines under it.

## Phases

**Phase Numbering:**
- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (2.1, 2.2): Urgent insertions (marked with INSERTED)

- [ ] **Phase 1: First Live Feed** - An installed, self-updating app with a Gelbooru feed that fills itself, plays, cleans up and never repeats
- [ ] **Phase 2: TikTok** - TikTok videos and photo posts by uploader, hashtag or search, with their pictures, sound and galleries
- [ ] **Phase 3: Save and Library** - Saved items kept in the owner's own folder and browsed in the same viewer
- [ ] **Phase 4: Mixed Feeds and Filter Editor** - Several weighted sources in a feed, with suggestions and a preview while editing them
- [ ] **Phase 5: Redgifs** - Redgifs clips and images by uploader, tags and the rest of its filter parameters
- [ ] **Phase 6: YouTube** - YouTube videos, shorts and finished streams, up to the resolution the owner sets

## Phase Details

### Phase 1: First Live Feed
**Goal:** As a grabit user, I want to go through a live Gelbooru feed on my own machine, so that something new is always ready.
**Mode:** mvp
**Depends on**: Nothing
**Requirements**: INST-01, INST-02, INST-03, FEED-01, FEED-03, FEED-04, FEED-06, FEED-09, FEED-10, FILT-01, FILT-02, FILT-03, FILT-04, FILT-05, FILT-06, SRC-01, SRC-02, SRC-06, VIEW-01, VIEW-02, VIEW-03, LIB-04
**Success Criteria** (what must be TRUE):
  1. The owner installs and starts the app in one step with nothing installed first, and removes it and everything it left behind in one step. When a newer release is published on the project's GitHub repository, the installed app finds it and becomes that version on its own, with feeds, queue and history intact; an update that fails partway leaves the working version in place
  2. The owner creates a feed, picks Gelbooru and writes lines such as `landscape in tags`, joined with `and`, `or`, `not` and parentheses where wanted. Only matching posts come up, and posts with the site's tags for sexualised child-like characters never do. A line Gelbooru doesn't accept, or lines that give it nothing to look up, are refused with the reason
  3. The owner moves to the next and previous item through images, animated GIFs and videos, and can play, pause, seek, and set volume and mute, which carry over between items
  4. The feed stays filled to its keep-ahead number, keeps only its leave-behind number of viewed items, and never brings a viewed item up again, including after the app is closed or killed. If Gelbooru can't be reached or changes, the source shows as waiting or broken with the reason, never as caught up. The database keeps what Gelbooru knew about each downloaded item, tags included
  5. Real TikTok posts, fetched with the login from the owner's Firefox and nothing typed in, can be looked at: a video that has its picture, a photo post's images, and the posts that one hashtag and one search bring up
**Scope**: A feed has one source here, written when the feed is made, and the feed being viewed is the one that fills. Several sources, editing them and filling every feed come with Mixed Feeds and Filter Editor. The TikTok check in criterion 5 proves the routes only; TikTok as a source is the next phase.
**Short values**: `10k`, `20m` for a length and `7d` for a date are part of the filter language here (FILT-04). Gelbooru has no parameter that uses them, so they are checked in the language now and seen in use with TikTok and YouTube.
**Seams to prove first**: Playback, updating and the TikTok page decide the toolkit and the package, so they come before the work that relies on them.
  - Playback inside the packaged app: videos, animated GIFs and still images
  - The installed app updating itself from one real GitHub release to the next
  - TikTok against the real site. Its hashtag and search posts have only been reached through an embedded browser page, so the page is also opened from the packaged app
  - A login made in Firefox moments earlier is found by the app without restarting Firefox
**Plans**: TBD
**UI hint**: yes

### Phase 2: TikTok
**Goal:** As a grabit user, I want to put TikTok in my feeds, so that its videos and photo posts come up already filtered.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: SRC-05, VIEW-04, VIEW-05
**Success Criteria** (what must be TRUE):
  1. A TikTok source fills a feed from an uploader line, a hashtag line or a search line alone. Where TikTok needs a login, the app uses the one in the owner's Firefox, and nothing is typed in
  2. Every TikTok video has its picture and sound, and a photo post comes up as one item whose images the owner moves between by key or on-screen control
  3. Lines on words, wanted and unwanted keywords, videos or photo posts, likes, views, length and post date decide what is fetched
  4. Short values such as `10k`, `20m` for a length and `7d` for a date work in TikTok lines the same as full numbers and dates
  5. A video loops until the owner moves on, and a switch makes the feed move on by itself when a video ends
**Plans**: TBD
**UI hint**: yes

### Phase 3: Save and Library
**Goal:** As a grabit user, I want to save items to my own folder, so that what I like outlives the feed.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: LIB-01, LIB-02, LIB-03, LIB-05, VIEW-06, VIEW-07
**Success Criteria** (what must be TRUE):
  1. The owner presses Save, and the item is in the folder they chose as an ordinary file with a readable name, still there after the feed has cleaned up everything around it
  2. Deleting the feed an item came from, or removing the app, leaves the library folder and every saved file in place
  3. The owner browses everything they saved inside the app, in the same viewer, and can remove an item, which deletes its file after asking
  4. The owner sees an item's source, uploader and title, and opens the original post in their browser
  5. Everything the viewer can do works both by key and by an on-screen control
**Plans**: TBD
**UI hint**: yes

### Phase 4: Mixed Feeds and Filter Editor
**Goal:** As a grabit user, I want to blend several sources in one feed, so that it brings up the mix I choose.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: FEED-02, FEED-05, FEED-07, FEED-08, FEED-11, FILT-07, FILT-08, FILT-09
**Success Criteria** (what must be TRUE):
  1. The owner adds several sources to a feed, each with its own filter lines and weight, and edits or removes them later. Items come up shuffled in proportion to the weights, and a post found by two sources comes up once
  2. With several feeds, every one fills to its keep-ahead number while the app is open, the one being viewed first
  3. As the owner types a filter line, the editor suggests the parameters and values that source accepts, and the first few matching posts can be previewed before saving
  4. The owner sees how many posts each source has scanned and how many matched
  5. When a source's lines change, queued items that no longer match leave the queue without counting as viewed, and matching ones take their place
**Plans**: TBD
**UI hint**: yes

### Phase 5: Redgifs
**Goal:** As a grabit user, I want to put Redgifs in my feeds, so that only clips matching my filters come up.
**Mode:** mvp
**Depends on**: Phase 1, Phase 2
**Requirements**: SRC-03
**Success Criteria** (what must be TRUE):
  1. A Redgifs source fills a feed from an uploader line or a tag line alone
  2. Every item that comes up carries the wanted tags and none of the unwanted ones, even where the site's own search is looser
  3. Lines on wanted and unwanted keywords, length, likes, views, sound and quality decide what is fetched, and a line on sound is right for clips with and without it
  4. Clips play with their sound, and a Redgifs gallery comes up as one item
**Seams to prove first**: What Redgifs says about a clip's sound, compared with real clips that have it and clips that don't.
**Plans**: TBD

### Phase 6: YouTube
**Goal:** As a grabit user, I want to put YouTube in my feeds, so that videos of any length come up ready to watch.
**Mode:** mvp
**Depends on**: Phase 1
**Requirements**: SRC-04, FEED-12
**Success Criteria** (what must be TRUE):
  1. A YouTube source fills a feed from an uploader line, a search line or a playlist line alone
  2. Lines on words in the title, wanted and unwanted keywords, length, upload date and views decide what is fetched, judged on exact values and not the rounded ones YouTube shows in its lists
  3. Shorts, videos and finished streams each come up when asked for, and a running or upcoming stream never does
  4. A long video starts at once and can be watched from any point
  5. The owner sets a feed's maximum video resolution, which starts at 1080p, and no video comes up above it
**Seams to prove first**: Downloading from YouTube with the packaged app. Only its lists have been tried so far.
**Plans**: TBD
**UI hint**: yes

## Progress

**Execution Order:**
Phase 1 comes first. Phases 2, 3, 4 and 6 can then run side by side. Phase 5 needs Phase 2, and can run beside whatever is still open.

**Where parallel phases meet:** the phase that lands second checks the two together. The meeting points are saving a post with several images (2 and 3), suggestions, preview and mixing for each new site (4 with 2, 5 and 6), and saving from each new site (3 with 5 and 6).

| Phase | Plans Complete | Status | Completed |
|-------|----------------|--------|-----------|
| 1. First Live Feed | 0/TBD | Not started | - |
| 2. TikTok | 0/TBD | Not started | - |
| 3. Save and Library | 0/TBD | Not started | - |
| 4. Mixed Feeds and Filter Editor | 0/TBD | Not started | - |
| 5. Redgifs | 0/TBD | Not started | - |
| 6. YouTube | 0/TBD | Not started | - |
