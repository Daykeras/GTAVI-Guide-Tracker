# Status: what is done and what is open

Last updated 2026-12-07.

## Done

- **Collectibles and stunts:** 19 kinds placed on the map, among them 15 named sea treasures and 15 Wyman shell cars. All 480 collectible cards (18 sets) have a place.
- **Animals and fish:** the Compendium lists, placed from spawn points, population zones and event layouts: 254 of the
  255 rows have a place or an event (counted 2026-12-07; the old figure of 222 of 245 was out of date). The Dodo is
  given in its mission.
- **Events:** 393 events and scenes from the game's content table, with places, characters, dependencies and whether a
  loaded save still offers them. 163 rows have no state the page can read from a save; they are still game content,
  not player reports.
- **Vehicles and standouts:** parking spots and appearance chances from the level files.
- **Weapons and variants:** 130 variants; 20 shop variants with an exact shop dot.
- **Clothing, tattoos and other cosmetics:** 858 named unlocks from the save's unlock table, 210 award rows.
- **Containers:** 1,277 containers that hold, or can draw at random, a collectible, a standout vehicle or a weapon
  variant (most are small yellow boxes and mailboxes that can draw one of 93 Standard cards).
- **Magazines, books and comics:** 27 of the 27 entries placed (Manly Gaze from a player report confirmed in the game).
- **Tracking:** from a save (read in the browser only) or by hand (browser local storage, with reset buttons).
  With a save loaded, events the save cannot settle are left out rather than ticked by hand.

## Open

- Containers: the timer now comes from the game's timer table (days per model of what was taken: cash, jewellery and
  crates 5 days; ammunition, health items and ATMs 1 day; cards and most container models no timer). 41 of 48 container
  rows in the saves match it; 7 (shipping containers, one phone box) are not explained. The keep flag's tag name is not
  recovered. None of the tab was checked in the game. Settled on 2026-12-07 (game data): for things the page tracks, area rules matter only for
  the small yellow box card areas and the 14 marked shipping-container spots, both applied, and no box sits in two
  areas with different card chances. The rest of the game's 69 area kinds give ordinary loot only; where most of them
  apply is still not traced. Story layouts put out only 2 small yellow boxes (Port Vice City, mission Meet the Heders),
  not shown on the map.
- No place found for: 2 meteorites (their keys are in the game's lists, with no pick-up point). The Dodo is a mission
  animal. Base weapons without a map place are left as they are (shop stock).
- The B&G Ark Royal Quantum (Titanium & Gray): each of the six versions of the event "Did you win?" robbery puts the
  safe in the house at its start place, and the event's script fills it with the watch (game data). The page shows
  the six safe spots. Not checked in the game.
- 8 weapon variants are shown at the start place of the mission or activity whose script names them (Raul's CQB 556,
  Francisco's LMG 6, Bae-Luxe's Bat and W-10, Roxy's W-10, Killtelligence SM-69, Mister Mangrove Laird 350, Gil's
  Kalinga .50). The pick-up moment inside each mission is not placed. 3 variants still have no place.
- Book places are map objects; whether every copy can be read is not checked.
- Gil's Kalinga .50: the script of "Practice with the Safe" fills its practice safe with one of two layouts; one holds
  the gun, the other cash. Which one you get is not traced.
- Clothing rows that are a second award for the same item: 9 rows with no place of their own list the same item ids
  as an award that has a place (car trunks, the carcass buyer, the yard sales, a lockbox, a watch pick-up). They now
  show that place, marked as my reading. If you get the item there, the save may record the other award, so the tick
  on these rows can stay empty.
- Weapon variants given by an award (15): the page shows from a save whether the award was received. The
  "mission finished without the award" case is untested, and the mission step that gives a script award is not traced.
- 1 standout has no place on the map ('84 Karin Rebel, a gift). No standout shows an area ring.
- Edition flags: rows marked "Ultimate Edition only", "Pre-order pack only (Vintage Vice City Pack)", "GTA+ only" or
  "Needs a linked Rockstar account" come from game data: the game's entitlement table (two awards for each of the four
  entitlements), the Compendium definition's required entitlement, and the entitlement test on the story step that
  gives an award. Flagged now: 5 vehicles, 10 standouts, 4 weapons and weapon variants, 328 cosmetics, 3 clothing
  rows. 1 cosmetic is also given by a story step that needs no edition; it is marked "or another source" and the
  hide switch keeps it. The flags are not checked against a save's entitlements, and rows without a flag are not
  proven to be free of one.
- Story-flow conditions: the kinds of test are now named (entitlement, character, collectible, item, award, content
  status, progress count, story tag). Story tags are stored as hashes of their names; about 100 names are recovered,
  the rest are not. The 13 race trials are named from the game text next to their result flags (6 at the Thrillbilly
  Mud Club, 7 elsewhere); their tags end in bronze, silver and gold, but the rest of each tag name is not recovered. Area
  names in conditions and one group of 22 values are still unnamed. 2 cosmetics have a story-flow source with no
  titled mission near it. No wrap tied to finding standouts was seen in the conditions read so far.
- "Given at the very start": 77 cosmetic rows (72 vehicle cosmetics, 5 clothing) that need no edition rest on 58 saves,
  the earliest of which already holds 65 awards. The other 312 rows that were listed this way are edition content.
- 11 cap, glasses and mask pick-ups have no place: no map file places their models, so a script or a character
  wearing them brings them into the world; which one is not traced. Searched again on 2026-12-07 (pick-up keys, award
  ids and item ids in every unpacked game file and in the script code): nothing new. The Hollow Earth Cap is one that
  was traced (given in the Hollow Earther encounter).
- Scenes opened after a mission (Bancroft's Bracelet, Donnie's Cap, Raul's Sunglasses): the page shows the scene's
  start place; whether the scene closes again is not traced.
- 212 tracked cosmetic ids have no name in the game's catalogue and are left out.
- Tracked collectible definitions not on the page: 35 unnamed map props (category 0cd96798), 11 named meteorites and
  one doubloon with their own award, and 6 more of two small categories.
- The game code that writes the save's list of changed world objects (opened containers) is not traced.
- Some events without a story-flow step.
- Nothing has been tested on PS5.
