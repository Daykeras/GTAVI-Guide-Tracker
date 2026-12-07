# Maintaining the tracker

For the maintainer and for any AI assistant pointed at the research folder.

## Where things are

This repository is the published copy. It is a git checkout that lives inside the research folder:

    GTA VI Research/Claude-Work/publish/GTAVI-Guide-Tracker/     <- this repository (origin: github.com/Daykeras/GTAVI-Guide-Tracker)
    GTA VI Research/Claude-Work/guide/GTA6_Save_Finder.html      <- the built page (becomes index.html here)
    GTA VI Research/Claude-Work/guide/finder_map, finder_pics    <- map tiles and pictures (copied here)
    GTA VI Research/Claude-Work/guide/data                       <- data files the page fetches per tab (copied here as data/)
    GTA VI Research/Claude-Work/winharness/build_finder_page.py  <- builds the page
    GTA VI Research/Claude-Work/winharness/finder_page_template2.html  <- page template (all page code)
    GTA VI Research/Claude-Work/docs/traces/                     <- research notes, one section per pass
    GTA VI Research/Claude-Work/README.md                        <- map of the whole research folder

The page is one self-contained HTML file: data and code are inside it; only the map tiles and pictures are separate.

## Updating

1. Change the data scripts or the template in `winharness/`, never `index.html` by hand.
2. Rebuild: `python -X utf8 winharness/build_finder_page.py` (writes `guide/GTA6_Save_Finder.html`).
3. Test the page with and without a save.
4. Copy `guide/GTA6_Save_Finder.html` to `index.html` here; copy any new files of `finder_map` and `finder_pics`. Copy the whole `guide/data` folder to `data` each time: the page and its data files are built together and must match.
5. Add an entry at the top of `CHANGELOG.md`; update `docs/STATUS.md` and the README if features or counts changed.
6. Commit and push to `main`. GitHub Pages serves the `main` branch root; the site updates a minute or two later.

## Rules

- Nothing personal goes in: no save files, no user names, no local paths, no e-mail addresses. Check `index.html` for
  such strings before each push.
- Only what the game tracks belongs on the page. Game data wins over player reports; player reports are labelled.
- A fixed spot gets an exact dot on the map; rings are for area appearances only.
- Places are described in plain words, without coordinates.
- Browser storage keys: `gta6_tracker_manual` (hand ticks per tab), `gta6_event_guide_done` (event ticks). Do not
  rename them: visitors would lose their ticks.
- Every change is documented in `CHANGELOG.md` in the same commit.
- Commit messages and change-log entries are general, honest and informative: say what changed and what did not.
  No research pass numbers. No "every" or "all" unless that was checked item by item; give the count instead.
- Commits carry only the repository owner as author: no co-author or assistant attribution lines.
