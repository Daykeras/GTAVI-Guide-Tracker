# GTA VI Guide Tracker

A single web page that shows what Grand Theft Auto VI keeps track of, where each thing is on the map, and what you
still have left to do. It works from your save file, or by ticking things off by hand.

- **Use it online:** <https://daykeras.github.io/GTAVI-Guide-Tracker/>
- **Use it offline:** download the repository (Code > Download ZIP), unpack it and open `index.html`. Keep the
  `finder_map` and `finder_pics` folders next to it. No install and no internet connection are needed.

## Two ways to track

**With a save.** Choose a decrypted save file (it starts with `JSAV`, for example a Save Garage download). The page
reads it in your own browser and ticks off what is done. The save is not uploaded anywhere and nothing is written to
it. After a page refresh the chosen file is read again.

**Without a save.** Tick things by hand: a box in front of each row, or a click on a map dot on the Collectibles tab.
Ticks are kept in your browser (local storage) and are still there when you come back. Each tab has a **Reset this
tab** button and there is a **Reset all tabs** button. Clearing your browser data removes the ticks.

## What it tracks

| Tab | What is on it |
|---|---|
| Collectibles and stunts | 17 kinds on the map: basketball hoops, street art, scan targets, stunt jumps, base jumps, under-the-bridge flights, knife flights, flamingos, luxury watches, magazines, treasures, collectible cards, library books, doubloons, meteorites, flyers and posters |
| Animals and fish | The Compendium animal lists, with the places and zones where each one appears |
| Events | 393 world events and scenes, where they happen, who can start them, what they depend on, and whether the game still offers them in your save |
| Vehicles | Registerable vehicles as cards (manufacturer, as-found ratings) with where they are parked or appear; click for the best builds, their parts and the mod shops that carry them |
| Standouts | Standout (special version) vehicles, the same cards and builds, and why a standout has no ratings where it has none |
| Optimizer | Every rated vehicle in one sortable table, linked to its card |
| Weapons, Weapon variants | Weapons and 130 variants: shop, pick-up, container or story place |
| Clothing and unlocks | 210 award rows (clothing, accessories, tattoo magazines) and what gives each one |
| All cosmetics | 858 named cosmetic unlocks read from the save's own unlock table: clothing, tattoos, hair and make-up, weapon and vehicle cosmetics |
| Limits and sources | What the page cannot show, and where each kind of information comes from |

Other features: a map built from the game's own pause-map shapes, Compendium pictures, search and filters on every
tab, "hide what is done", click a row to see only its places, spoiler-hidden details for story items.

## Where the information comes from

Everything is read from the game files of the Xbox build 1.0.2.1 and from save files. Where the game data is silent
and a player report is used, the page says so. Places are given in plain words. Nothing was tested on PS5.

Known gaps are listed on the page's "Limits and sources" tab and in [docs/STATUS.md](docs/STATUS.md).

## Documentation

- [CHANGELOG.md](CHANGELOG.md): what changed in each update.
- [docs/STATUS.md](docs/STATUS.md): what has been done so far and what is still open.
- [docs/MAINTAINING.md](docs/MAINTAINING.md): how the page is built and published (for maintainers and AI assistants).

## Legal

Fan-made and not affiliated with Rockstar Games or Take-Two Interactive. Grand Theft Auto is a trademark of Take-Two
Interactive. Map shapes and pictures come from the game and belong to their owners.
