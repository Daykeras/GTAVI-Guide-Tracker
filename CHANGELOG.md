# Change log

Newest first. The full trace notes stay in the research folder
(`Claude-Work/docs/traces/`).

## 2026-12-10: standout parts flagged, no-kit dragway builds, proven dragway rows

- Standout builds now say which of the standout's unique parts a build removes: parts the base vehicle does not come with and no mod shop sells for it, unique paint included. Parts you can buy back for that vehicle, wheel kits included, are not counted. 233 standouts have builds flagged this way; builds with a full build kit say the kit replaces everything the standout came with.
- Where a build kit gives a standout its fastest dragway build, the standout also gets a dragway build without a full build kit, so you can keep its look: 25 standouts get these rows (37 rows, quarter mile and end of the strip). Example: Moses' Sultan keeps its own parts and reaches 174.2 mph by the end of the strip, against 175.2 with a kit.
- 15 dragway builds on 8 standouts are now marked proven: a search over every build found nothing faster. They are three Furias (Big Cat, Dragon Gate and the special version), the Black Widow and Seaspray Emerus, Raul's and the Mojito Tempesta, and Moses' Sultan's build without a kit. The full search stopped after these; the other dragway figures are still from the fast search and keep that label.
- Not changed: ratings, best builds, dragway speeds, events, collectibles and the save checks.

## 2026-12-10: standouts get kit builds on the dragway

- A full build kit replaces every part a standout comes with, so a standout with a kit is the base vehicle. The dragway figures for standouts now count the base vehicle's kit builds where they are faster, as the ratings already did. Example: Moses' Sultan now reaches 175.2 mph by the end of the strip with a Lowrider Build kit, like the base Sultan, and shows the distance to its top speed.
- 9 vehicles now pass 175 mph by the end of the strip: the four Furias, the Black Widow and Seaspray Emerus, Raul's Tempesta, the Sultan and Moses' Sultan. The two Sultans pass it by only 0.2 mph in the rating model, in the last metres of the strip; not tested in the game.
- 26 standouts get slightly higher dragway figures and 35 get a new or changed top-speed distance. The two standouts with handling of their own are left as they were.
- Not changed: ratings, best builds, events, collectibles and the save checks.

## 2026-12-10: Events tab and event areas

- Events is now its own tab at the top: Checklist, Events, Vehicles, Wildlife, Gear, About. Checklist keeps Collectibles and stunts, Nearest missing and Containers.
- Events with no fixed start place but tied by the game to certain areas now show those areas: select the event and the areas are outlined and named on the map. Example: the Dumpster lawyer can start near you anywhere in Vice City, Ocean Beach or Washington Beach (game data: the event's place tags and the map shapes that carry them). 28 events get areas this way.
- About 16 random events still have no place on the map: they are not tied to an area, or their area tags have no shape found in the map files. Where only some versions of an event are tied to an area, its Where line says so.
- Vehicle builds and dragway figures are rebuilt from the new proven builds, which leave out parts the shops do not sell (such as the Full Intake Upgrade). The best rating of each vehicle and standout equals its proven maximum. Dragway figures now cover 517 vehicles and standouts (218 before); on the 218 that had them, most quarter-mile speeds are the same or a little lower, because builds that used unsold parts are gone, and a few are higher from a better search. 102 can reach 175 mph for the Top Speed challenge. Dragway figures come from a search started at the proven builds, not a full proof.
- Not changed: collectibles, the event list and the save checks.

## 2026-12-10: finger control on the map

- On touch screens the map now handles fingers itself: one finger drags the map, and a pinch zooms on the point between your fingers and moves with them. A tap still selects a mark.
- On narrow screens the zoomed map scrolls inside its box instead of making the box wider than the screen.
- Checked with simulated touches on a phone-sized screen, not on a real phone. When zoomed fully out the whole map has to fit the box, so the point under your fingers can shift there.
- Not changed: the data, builds, ratings, speeds and save checks. The mouse wheel and mouse drag work as before.

## 2026-12-10: cars on transporters, trailers and flatbeds

- Each vehicle's map now marks every parked carrier that can be holding it, as yellow diamonds: car transporters parked on their own, transporters hitched behind parked pickups and SUVs, Benson and Tipper flatbeds wearing a matching livery, motorbike trailers and boat trailers. Hover a mark for the chance it is carrying that vehicle and how many it picks from (game data).
- How a carrier picks (game data and game code): one vehicle, picked evenly from its list (120 cars for a transporter, 124 for a Benson or Tipper bed), narrowed at some spots to a few models. A parked carrier has no chance roll, so it always carries something unless the game cannot load the model at that moment. The Thrax is about 1 in 120 at most of its 71 marks.
- Not on the map: towed transporters in road traffic (no traffic schedule spawns one) and cars on a Tow Truck hook (no spawn data gives a tow truck the livery that opens its slot). Not traced: where flatbed liveries come from when the spawn data does not set them.
- Not changed: ratings, builds, speeds, the event and collectible data, and the save checks.

## 2026-12-10: hide seen, a quieter map, and car transporters

- "hide done" is now "hide seen" on every tab. It hides seen or done things from the lists only, is off by default, and the page remembers your choice in this browser.
- The map now shows by default only one-time things you have not seen or done yet (collectibles, standouts, weapon variants, clothing, events that do not repeat). Things that respawn (vehicles, animals, base weapons, shop cosmetics, the 2 repeatable events) show only when you select their card or row. A seen one-time thing also shows when you select it. The Containers tab is unchanged.
- Vehicle and standout cards: the small box is now a "seen" tick. A loaded save ticks what it shows as found in the Compendium; anything else can be ticked by hand. Clicking the picture now opens the card like the rest of it.
- Vehicles with 40 or fewer parking spots show each exact spot as a ringed dot, with the 250 m squares faded behind. The Thrax note says both its spots are inside buildings.
- Car transporters (game data): a transporter carries one car from a list of 120 models, some spots narrowed to a few. Every car the transporters can carry shows their spots as yellow diamonds with its chance, about 1 load in 120 for the Thrax at 11 spots (one of the three at Boone Speedway). Not traced: whether a parked transporter always has a car on it.
- Not changed: ratings, builds, speeds, the event and collectible data, and the save checks.

## 2026-12-10: how you get each event's unique things

- Events tab: 24 events now say "How you get them": what you do to receive the clothing, watch, weapon or vehicle the event gives, and how it can be missed. Each line says whether it comes from game data (the event's script or layout), a player report or player guides, and what is not traced (for example how the "Did you win?" robbery's safe opens).
- Corrections (game data): the B&G Ark Royal Quantum is Blanc Giroux watch 9 itself, not a second item, so the robbery no longer lists it twice. The Speedy Boomazoom is parked in a garage in Little Cuba and is not given by the grandma scooter race. The Midlife Crisis VF5 lies at the Kelly County airstrip of the "Shady plane deal" event, not the Wild Hog Point one.
- Event watches now also appear in the event's unique things. The Lifeguard tower shades note that Manny hands them over after the event (player report).
- Nothing else changed: filters, save checks, ratings, builds and speeds are the same as in the previous version.

## 2026-12-09: event clothing in unique things

- On the Events tab, an event's "Unique things in it" now names the clothing it gives (game data: the award table, or the unlock table where the event gives no award). 13 events gained an entry, among them the Dodos Rising Cap for the polar bear freeway protest and the Sahara Mirage Cap for Sahara delivery (porch pirate). Circles of Hell House already named its top, so it is not listed twice.
- Nothing else changed: filters, save checks, ratings, builds and speeds are the same as in the previous version.

## 2026-12-09: missed on this save lists only missed events

- With a save loaded, the Events filter "missed on this save" now lists only events the save has finished or closed while something only that event gives is still missing (the same rule as the "finished without it: needs a reset" tag). Before, it also listed events not done yet; those belong under "spawns something tracked".
- The Sahara Mirage Cap comes after a phone message some time after Sahara delivery (porch pirate) ends, so that event can show as missed until the message arrives.
- Nothing else changed: ratings, builds and speeds are the same as in the previous version. Tested in one browser with copies of one player's saves.

## 2026-12-09: clothing rows restored

- The 25 clothing rows removed in the previous version are back (210 on Clothing and unlocks). That change was wrong: player report shows the Gator Howling Moon T-Shirt and the Akedo Bucket Hat are normal permanent wardrobe items, and game data lists them as ordinary garments. Whether an award writes unlock ids does not decide whether its clothing is permanent.
- On the Events tab, clothing an event gives now counts as yours once either character has received its award (save data). The Sahara Mirage Cap is back with its source, the random event Sahara delivery (porch pirate).
- The Sahara Mirage Cap and the Dodos Rising Cap each come in a Jason and a Lucia version (game data). The game's menu data puts both under Wardrobe > Accessories > Headwear > Baseball Caps > Merch (player confirmed for the Sahara cap).
- Not traced: what marks the clothing that has to be saved to the limited wardrobe; no such item is known to be in this tracker.
- Nothing else changed: ratings, builds and speeds are the same as in the previous version.

## 2026-12-09: permanent clothing only

- The tracker now lists only clothing that becomes a permanent unlock. Game data: an award either writes unlock ids into the save's unlock table for its clothing (permanent), or only hands over the items, which have to be saved to the limited wardrobe and can be lost. In copies of one player's saves, no received award of the second kind turned an unlock on.
- 25 award rows were removed from Clothing and unlocks (185 left), among them the Sahara Mirage Cap, the Hollow Earth T-Shirt, the yard-sale items, the Ajax T-shirts, and the clothing given after Watch It and Thrillbillies.
- The clothing pick-ups on Collectibles and stunts and everything on All cosmetics are permanent and stay.
- The Events filter is renamed "spawns something tracked".
- Nothing else changed: ratings, builds and speeds are the same as in the previous version.

## 2026-12-09: event filters for things to get, missed on this save

- Events tab, new filter "spawns something this page tracks": 71 events that spawn or give an animal, a standout, a weapon, a collectible or a permanent clothing or tattoo unlock. Each row shows tags for what it gives; hovering a tag says what kind it is and how the link was made (game data, or my reading where an animal is tied to an event by position).
- Clothing counts only when it is a permanent unlock: game data shows all of its items go into the save's unlock table. Clothing that is only given as an award has to be saved to the wardrobe and can be lost, so it is left out (for example the Sahara Mirage Cap and the Hollow Earth T-Shirt).
- With a save loaded, new filter "missed on this save": events that give something the save does not have, finished events included. Tags show a tick or "missing:". "Finished without it: needs a reset" shows only when the event is done in the save, the thing does not also spawn in the wild, and every other event that gives it is done too.
- The Sahara Mirage Cap now names its source: it follows the random event Sahara delivery (porch pirate). Game data: the story flow gives it after a flag that only that event's script sets.
- The two event watches (Blanc Giroux watch 8 and 9) are now checked against a loaded save on the Events tab; before, the check never matched them.
- Optimizer with Advanced on: Top speed shows the speed reached and how long a straight it needs, for example 181 (after 1.2 km / 0.8 mi). So far only 2 vehicles have this; the rest come with the dragway rerun that is going.
- Nothing else changed: ratings, builds and speeds are the same as in the previous version. Tested in one browser with copies of one player's saves.

## 2026-12-09: dragway speeds on the build rows

- The two dragway builds of a vehicle now show both their speeds under the build name: at 402 m (quarter mile) and at 929 m (end of the strip). One build can be fastest at the quarter mile and the other at the end of the strip; the Top speed column is the highest speed on a long straight, however long that takes, so it can be higher on a build that is slower at the end of the strip.
- Hovering over the Top speed heading in the build table says the same.
- Nothing else changed: ratings, builds and speeds are the same as in the previous version.

## 2026-12-09: wider optimizer table with Advanced

- With Advanced on, the Optimizer hides the map so the table has the full width; turning Advanced off brings the map back. Other tabs keep the map.
- Advanced adds two columns: Combined, no kit (the best combined without a build kit) and Kit gain (how much a build kit adds to best combined). Both can be sorted.
- Column headers wrap with Advanced on, so the table fits a 1024-pixel-wide window, Strength and Snorkel included. Tested in one browser only.
- Nothing else changed: ratings, builds and speeds are the same as in the previous version.

## 2026-12-09: unsold intake removed, dragway speeds, optimizer map

- Builds no longer buy the Full Intake Upgrade or Upgraded Air Filter. Game data: both are flagged only for a shop style that no shop uses, and the shop menu leaves such parts out. Player report: no Intakes menu for them at Stockyard, One-Eyed Willie's or Euroform, even on cars that come with one (Dragon Gate Furia, Andrew Node's Thrax, 1010 Cheetah). Special versions that come with one keep it as a factory part. One Elegy body kit (Custom Street Racing Build) has the same flag and is also left out.
- The optimizer results were searched again without these parts. Best combined went down on 314 of 515 vehicles (median 8 points, most 26 on the Montagne); none went up. Builds that never used them are still the proven ones. The changed builds come from the search and are not yet proven by full enumeration; that run is going.
- Bike exhausts were checked the same way: their shop style is sold (player report: Two Wheel Fury offers the SFB 1000 exactly the three exhausts the game data lists), so they stay.
- New Quarter mile column, the default sort: the speed after a quarter mile at the Gellhorn Dragway, with its build. With Advanced on, Dragway 929 m (the whole painted strip, start lights to the last marker, from the map data), Top speed and Snorkel columns show too. A 175+ tag marks vehicles that reach 175 mph on the strip (the Top Speed challenge). These speeds come from a fast search, not a full proof, and nitrous is not in the model. Vehicles whose dragway build used the unsold intake show no dragway speed until that search is run again.
- Under Best combined the table shows that build's own road + off-road split.
- Parts named after a shop style now list that style's shop first (for example Classic Muscle Setup lists Capri Classic first).
- Clicking a vehicle in the Optimizer shows only that vehicle on the map and zooms to it. The Vehicles and Standouts tabs keep their own map selections.
- Nothing else changed. Not tested in game: the new builds and the dragway speeds.

## 2026-12-09: update check, and two standouts proven

- A Check for update button sits next to the version. It reads the published page, and when that is newer it loads the new version fresh instead of from the browser's cache. On an offline copy it says to download the repository again.
- Data files now load with the page version in their address, so a new version does not mix with data the browser kept from an older one.
- Holdout Sungrazer (148,480 builds) and Brimstone Golfer (36 builds) are now proven by full enumeration: every build rated, and the builds shown equal the proven maxima. Their most-strength builds are not proven, as on the other vehicles.
- Nothing else changed. The update check was tested locally against a simulated newer version, not yet on the live site.

## 2026-12-09: vehicles redesign and vehicle optimizer in the guide

- Tabs are grouped: Checklist, Vehicles, Wildlife, Gear and About, each with its own row of sub-tabs. The map stays beside every tab, and a Bigger map button widens it.
- Vehicles and Standouts are now cards with the manufacturer before the name (game data: the make each vehicle definition names) and the as-found road, off-road and combined ratings.
- Click a card to see its builds: best combined, best road and best off-road, each with and without a build kit, plus top speed and strength. Click a build to see its parts and the mod shops that carry them. Parts that do the same job sit in an expanding list. No prices are shown.
- New Optimizer sub-tab: every rated vehicle in one sortable table (ratings, top speed, strength, storage, type). Rows link to the vehicle's card and cards link back.
- Two Compendium standouts not rated before are now rated: Holdout Sungrazer and Brimstone Golfer. Their best builds come from a search but are not yet proven by full enumeration.
- Seven optimizer rows shown as unnamed special versions are Compendium standouts and now carry their names: Class Act Comet, Applesauce Bobcat, Born Free Deviant, Bret's Rebel, Busted Cheater Rebel, Obsidian Sovereign and Revival Kit Car (game data: the Compendium entry names the preset).
- Standouts without ratings say why: Alpha Bison, Enforcer Coquette and Valiant Tempesta fail the game's registration check, so they can be found but not registered; aircraft, boats, bicycles and the two Journey motorhomes are outside the optimizer.
- Special versions with no Compendium entry are tagged "not in Compendium" and say where the game places them (my reading of layout and model-set data). Two, Mesa and PMP 700, have no place found; mission scripts were not searched.
- Not changed: save reading, ticks, the other tabs' contents and the ratings of vehicles already rated. Not tested with a save loaded.

## 2026-12-09: version number under the title

- The page now shows its version under the title, top left, and the version links to this changelog.
- Versions are the date plus the update number for that day: 2026.12.09.5 is the fifth update on 9 Dec 2026. Earlier updates keep their dated entries below without a number.
- Nothing else on the page changed.

## 2026-12-09: Dog thief watch is not Lucia-only in the game data

- Blanc Giroux watch 8 and the Dog thief event now say that Jason can do it too. Game data: the event has no character condition, and its script has the same dialogue lines for Jason as for Lucia (19 and 11 lines each, with the two other speakers). Player guides say to play as Lucia; that is kept on the page as a player report.
- Not changed: the watch's 8 spots, the 06:00-19:00 start window and the on-your-own rule.

## 2026-12-09: map colours and the Dog thief watch

- Map ground colours now follow the game's pause map (from player photos): ordinary land is light green (it was pale grey, so parks and lawns looked grey), beaches are sand (they were green), and forest green, deep green and olive patches are told apart. City ground and water are unchanged.
- Buildings: plain buildings are light blue-grey and buildings marked by the game as ones you can enter or use are a darker blue, as on the pause map.
- Blanc Giroux watch 8 (B&G Ark Royal Ashore Chrono, Platinum & White) comes with the random event Dog thief: the dog leads you to it. The event's script names the watch, and each of the event's start spots has its own watch spot nearby, so the watch now shows 8 possible spots instead of one. Game data: the event starts 06:00-19:00, playing Jason or Lucia on your own. Player guides say to play as Lucia; no Lucia-only condition was found in the game data.
- Map files now carry a version stamp so browsers load the new colours instead of an old cached copy.
- Not changed: other collectibles, events and tabs.

## 2026-12-09: weapons given by missions have no map dot

- Roxy's W-10 and Bae-Luxe's W-10 go straight into your weapons when Photo/Shoot is completed (game data: the story flow gives their award at the mission's completed step). The page no longer puts a dot at the mission's start place for them.
- The same for four more weapons whose mission script gives them directly: Killtelligence SM-69 (Veteran Hunted), Mister Mangrove Laird 350 (Advanced Skunk Apeonomics), Francisco's LMG 6 (VCIA Takedown) and Bae-Luxe's Bat (Cooties). For these the exact step in the mission was not traced.
- Not changed: Gil's Kalinga .50 keeps its dot (it is in the practice safe you open), and Raul's CQB 556 keeps its mission dots (its scripts name it, but no give was found). Weapons with a real pick-up place are unchanged.

## 2026-12-09: page renamed GTA VI Guide Tracker

- The page title, the browser tab and the README heading now say "GTA VI Guide Tracker" instead of "GTA VI Event Guide Tracker".
- Nothing else on the page changed.

## 2026-12-08: Little Friend W-10 conditions, motel scene names, time filter

- Little Friend W-10: the page now says how to get it. First do "Sidewalk Shooting (Ocean Beach)" at the Jet Rocket motel, which can only begin between 12:00 and 14:00 game time. The game then offers "Motel Crime Scene (Ocean Beach)", and that scene puts the gun out (game data: story flow and the scene's layout). No door lock was found in the data, and this was not checked in the game.
- The two motel scenes were listed as "Sidewalk Shooting Crime Scene (Ocean Beach), 1 of 2" and "2 of 2", in the wrong order. They are now "Sidewalk Shooting (Ocean Beach)" and "Motel Crime Scene (Ocean Beach)", and each description says which comes first.
- "Time-limited only" on the Events tab left out scenes whose hour window comes from the game's scene table (21 scenes, the shooting among them). Those scenes now show their hours in the list and the detail, and the filter keeps them.
- Nothing else on the page changed.

## 2026-12-08: DWNPLY's K17 is missable after "Headliners"

- DWNPLY's K17 now shows as missable: pick it up during the chapter 4 mission "Headliners". The game data puts it out only in that mission's own layout, and the mission's script gives it only after an event on that pick-up. Not checked in the game.
- A weapon with a written missable note and no award entry no longer gets an extra line ending in "undefined" (this affected the San4San Gorse 425).
- Nothing else on the page changed.

## 2026-12-07: San4San Gorse 425 is missable after "Bricked Up"

- **Weapon variants:** the "Missable" line for the San4San Gorse 425 now says to get it before the chapter 3 mission
  "Bricked Up". The building is the San4San gang operation "Parlor Apartments". The game data has a second, boarded-up
  model of the building, and the map setups that show it leave the doors locked. In the save, only after "Bricked Up"
  is there a record for this operation, and its cooldown is set to never end. No later story step was found that opens
  it again. The earlier "fourth object group not found" is gone: it is two beer packs in the lobby.
- **Not changed:** everything else. Not tested in the game.

## 2026-12-07: San4San Gorse 425, correction

- **Weapon variants:** the previous entry was wrong about the closed map state of the San4San building. Its object
  groups are not the planks: three of them are the robbery loot in the gun room (ammo, an explosive, a Molotov, cash,
  drugs), and the fourth was not found. The "Missable" line now says this, and that the wooden planks over the doors
  (player report) were not found in the map data. The rest of the line is unchanged.
- **Not changed:** everything else. Not tested in the game.

## 2026-12-07: San4San Gorse 425, the boarded-up state in the map data

- **Weapon variants:** the "Missable" line now names the map data behind the boarding. The game's gang-location
  table links this building to two map states: an open one with the door settings and the robbery layer, and a
  closed one that turns on two groups of objects at the building. In the game these are the wooden planks over the
  doors (player report). The table names that boarded setting as the last stage of this place; most gang locations
  share it. The game code that reads the save bit was not found, so "for good" is still my reading.
- **Not changed:** everything else. Not tested in the game.

## 2026-12-07: San4San Gorse 425, the save flag explained further

- **Weapon variants:** the "Missable" line for the San4San Gorse 425 now says more. In the game data, a story step
  that follows "Bricked Up" names this place and sets it to a state. In the 49 saves read, the place only has a row
  after "Bricked Up" has run, and that row holds a single bit, without the bit that every other gang location row
  has (even ones never visited); its robbery counters are 0. My reading is that the mission closes the place for
  good. The game code that checks this at the door is not traced.
- **Not changed:** everything else. Not tested in the game.

## 2026-12-07: San4San Gorse 425 marked missable

- **Weapon variants:** the San4San Gorse 425 now has a "Missable" line. A player reports that its building in Rockridge
  is bricked up after the chapter 3 mission "Bricked Up". The game data fits this report but does not prove it: the
  mission works at the same building, the place has a state with nothing shown in the map data, and in the saves read
  it carries a state flag no other location has. What that flag means is not traced. No other place for the shotgun
  was found.
- **Not changed:** everything else. Not tested in the game.

## 2026-12-07: events settled from the save, a post-game weapon, container timer check

- **Events, with a save loaded:** no more tick boxes. Scenes the save could not settle before are now read from the
  story flow where it can: a scene whose story step is not reached yet shows as "not offered yet", and a scene whose
  story step has finished while it is off the game's list counts as no longer offered. Scenes the save still cannot
  settle are left out of the list, the map and the counts, and the page says how many (18 in the test save).
  Without a save, events are still ticked by hand.
- **Weapon variants:** Brian's 1922 now says it needs the story finished. The story flow offers the scene that puts it
  out only after the last story mission, The End of the Road (game data). No other script the page uses is tied to
  the end of the story. Three standouts placed by layouts (Cellerica Caddy, Truth & Justice Caracara, Axanthic
  Transgressor) could not be linked to a story step, so whether they are post-game is not known.
- **Limits and sources, Opened containers:** counting every model a container layout can hold, nested layouts
  included, 49 of 51 container rows in the saves match the game timer table (crates inside shipping containers
  explain most of the rows that did not match before).
- **Not changed:** other tabs and the map marks. Tested in the browser with one save; not tested in the game.

## 2026-12-07: Nearest missing counts fixed spots only

- **Nearest missing:** animals and vehicles now count only at fixed spots (a placed animal, a parking spot). A new
  tick, "include area spawns", adds the map squares where an animal or vehicle can turn up anywhere; it is off at the
  start and the browser remembers the choice. Things with only area spawns drop out of the list while it is off.
- **Not changed:** the other kinds (collectibles, events, standouts, weapons, clothing) and the Animals and Vehicles
  tabs. Tested in the browser by picking a spot, with the tick off and on.

## 2026-12-07: container timers from the game's timer table

- **Limits and sources, Opened containers:** the timer rule now comes from the game data instead of the save pattern.
  The game loads a table that gives days per model, and a container row takes the days of what was taken from it (or
  of the container itself): cash, jewellery, watches, wallets and crates 5 days; ATMs, first-aid items, pills,
  ammunition boxes, armour and cigarettes 1 day; trading cards, drug packs and most container models no timer. The
  table's group names were recovered from their hashes. Checked against 49 saves: 41 of 48 container rows match; the 7
  others (shipping containers and one phone box) are not explained.
- **Not changed:** the keep flag's tag name is still not recovered; the map marks and lists are the same. Not tested in
  the game.

## 2026-12-07: container timers: what the saves show

- **Limits and sources, Opened containers:** adds what the 49 saves show. Every container row with a 5-day timer and
  no keep flag had something taken (25 of 25: cash counters, hidden stashes, reinforced safes, small yellow wall
  boxes). Rows with no timer were mostly containers with nothing taken (8 of 12). The keep flag was only seen on
  shipping containers and crates. The game's container data can put tags on an object; only the first-aid box tags
  line up with a timer (1 day).
- **Not changed:** the page still cannot say in advance which container restocks; the names of the game's tag rules
  are not recovered. Nothing else on the page. Not tested in the game.

## 2026-12-07: Containers tab: one missing container, area rules checked

- **Fixed:** a shipping container at Wild Hog Point that holds a standout vehicle and a Wyman shell car was missing
  from the Containers tab. Two marked spots lie near it, and the empty one was picked. Now each container takes its
  closest spot. The tab shows 1,278 containers (was 1,277).
- **Checked (game data), now in Limits and sources:** a box's contents can depend on the area it stands in. Only two
  kinds of area change anything the page tracks: the areas where the small yellow box draws a card half the time, and
  the 14 marked spots for shipping containers. Both were already applied. No box stands in two areas that would give
  it different card chances. Missions and events put out only 2 small yellow boxes (Port Vice City, in the layout of
  the mission Meet the Heders); they are not on the map.
- **Fixed wording:** the watch note on the Collectibles tab still said the Ark Royal dots were the event's start
  points. They are the safe's spots.
- **Not changed:** container timers (still not traced), meteorites. Not tested in the game.

## 2026-12-07: more places for weapon variants, clothing and the Ark Royal watch

- **B&G Ark Royal Quantum (Titanium & Gray):** the map now shows six safe spots, one in the house at each start place
  of the event "Did you win?" robbery. Game data: each of the event's six versions places the safe there, and the
  event's script fills it with the watch. Before, the dots were the event's start points and the page said which
  house had the safe was not known.
- **Weapon variants:** 8 variants now show the start place of the mission or activity whose script names them (Raul's
  CQB 556, Francisco's LMG 6, Bae-Luxe's Bat and W-10, Roxy's W-10, Killtelligence SM-69, Mister Mangrove Laird 350,
  and Gil's Kalinga .50 at Practice with the Safe). The Limits tab counts them on their own. 3 variants still have
  no place.
- **Clothing and unlocks:** 9 rows with no place of their own list the same item ids as another award that has one
  (car trunks, the carcass buyer, the yard sales, a lockbox, a watch pick-up). They now show that place, marked as my
  reading. The tick on such a row may stay empty if the save records the other award.
- **Hawaiian Shirt (Teal Cow Print):** its source now names the Key Lento and Port Gellhorn yard sales, whose script
  holds its award id. Its map dots were already there.
- **Not changed:** the 11 cap, glasses and mask pick-ups still have no place (searched again, nothing new); the
  meteorites and other untracked map props are not added. Not tested in the game.

## 2026-12-07: race trials named

- **Four vehicle wraps tied to race trials** (Dirt Track, Coal Roll, Fractured, Red LEDs) now name the trials. The
  game text next to each trial's result flags gives its name and venue. Dirt Track and Coal Roll come from the six
  Thrillbilly Mud Club trials (Drag, Hill Climb, Dirt Track, Air Time Stunt Run, Oval, Swamp Run). Fractured and Red
  LEDs come from the seven trials elsewhere: Raceway Trial at Ambrosia, Dragway and Raceway Trial at Gellhorn
  Raceway, Speedway Trial and BMX Stunt Run in Hamlet, Cycling Trial on Mount Kalaga, Motocross Stunt Run at Waning
  Sands. The hardest target is now called gold and the easiest bronze, as the result flags are named.
- **Correction:** these rows said before that the seven trials were at Gellhorn Raceway. That was a weak reading and
  was wrong; only two of them are there. The map now shows the start places of the seven trials instead of the
  Keep It PG Races start.
- **Not changed:** everything else on the page. Not tested in the game.

## 2026-12-07: more edition flags, from the game's entitlement table

- **13 more rows flagged "Pre-order pack only (Vintage Vice City Pack)":** 8 clothing items, 4 hair and make-up
  styles and 1 weapon cosmetic. Before, they only said they were given by the script that delivers the '55 Vapid
  Stanier. The Clothing and unlocks row for the same set is flagged too. Their source now says what the game text
  says: pack items are collected at the Ocean View Hotel.
- **Where flags come from:** the game has a table that gives two awards for each entitlement (Ultimate Edition,
  Vintage Vice City Pack, GTA+, linked Rockstar account). It is now read directly. It also shows that a second award
  that unlocks the same Ultimate Edition items belongs to that edition; the saves show it arrives later in the story,
  but the exact step is not traced.
- **Ultimate Edition rows:** the source now repeats the game text that the outfits are at the wardrobe in your
  safehouse and the hairstyles and tattoos at salons.
- **One row is not "only":** a Muted Green skirt is Ultimate Edition content but is also given by a story step at
  Ocean Beach. It is marked "Ultimate Edition, or another source", and the hide switch keeps it.
- **Not changed:** places, events, animals, vehicles, weapons, containers and the save reading. The flags are not
  checked against a save's entitlements and were not tested in the game.

## 2026-12-07: edition flags

- **New flag on rows that need an edition, pack, membership or account link:** "Ultimate Edition only", "Pre-order
  pack only (Vintage Vice City Pack)", "GTA+ only", "Needs a linked Rockstar account". If you do not have it, do not
  look for that entry. Flagged: 5 vehicles, 10 standouts, 4 weapons and weapon variants, 315 cosmetics and 2 rows of
  Clothing and unlocks. The names are the game's own on-screen names; in the data the Ultimate Edition entitlement is
  called SpecialEdition and the pre-order one PreorderPack.
- **Where the flags come from:** the game's Compendium definition names a required entitlement for 20 entries, and
  the story steps that give 17 awards test an entitlement before giving them. Most cosmetics that were listed as
  "given at the very start" turn out to be Ultimate Edition content.
- **New switch "hide edition content"** (next to "hide done"): leaves the flagged rows out of the lists, the map and
  the counts. A flagged row the save already has stays. The choice is remembered in the browser.
- **Weapon variants:** the wording about how a variant is kept is gone. A variant counts once it is picked up.
- **Not changed:** places, events, animals, containers and the save reading. The flags are not checked against a
  save and were not tested in the game. A row without a flag is not proven to need none.

## 2026-12-07: places for script-set items, sources for story-flow cosmetics

- **Clothing and unlocks:** 14 rows that had no place now have one. The B&G Ark Royal Quantum (Titanium & Gray) is in
  the safe that the event "Did you win?" robbery sets up (also drawn on the Collectibles tab at the event's start
  points). Bancroft's Bracelet, Donnie's Cap and Raul's Sunglasses are in scenes the story opens after Island Dreams
  Boat Charters, Swamped and VCIA Takedown. The Hollow Earth Cap is given in the Hollow Earther encounter. Sports
  Wrap Shades (Green Flecked & Orange) are in 8 island lockboxes. Four watches the Collectibles tab already placed
  now show their place here too. These come from linking scripts to the container layouts they put in place and from
  the story flow; none was checked in the game.
- **Cap, glasses and mask pick-ups without a place (11):** the text now says why. No map file places their models.
- **Weapon variants:** Raul's CQB 556, Francisco's LMG 6, Bae-Luxe's Bat and Gil's Kalinga .50 name the mission or
  activity whose script holds them. They still have no map place.
- **All cosmetics:** the conditions in front of story-flow steps can now be read. Of the 379 cosmetics that showed
  no source, 337 now show one. Most are marked as given at the very start (the award is held in all 58 saves read).
  The wraps Dirt Track, Coal Roll, Fractured and Red LEDs are tied to race trials: any target, or the hardest
  target, in each trial of a set of six or seven. 44 rows show the nearest mission 5 to 7 steps before the step,
  marked as a weaker link, and a few name the phone message the step follows. 42 still have no source.
- Not changed: events, animals, vehicles, standouts, containers, the map.

## 2026-12-07: Nearest missing tab, data loaded per tab

- **Nearest missing** is now its own tab and covers what the other tabs track with a place on the map:
  collectibles, events, animals and fish, vehicles, standouts, weapons and variants, clothing. A slider sets how many
  are listed (1 to 20, 10 to start with) and each kind can be switched off. For an animal or a vehicle the place is
  the nearest map square where it can turn up, so several animals often show the same distance. Cosmetics that are
  not clothing awards and containers are not in the list.
- **Loading:** the page is now 1.9 MB. The animal squares, the vehicle squares and the base map are separate files
  in `data/`, fetched when first needed. If you keep a copy of the page, keep the `data` folder beside it.
- The source label "partly my reading" is now "weak inference".

## 2026-12-07: card boxes from your save, nearest missing, set progress, lighter page

- **Boxes that hold a card right now.** A switch on the Collectibles and Containers tabs (off to start with) marks
  the boxes whose entry in the loaded save names a layout with a card and whose card slot is not marked as taken.
  The save does not say which card, so it can be one you already have. That the "taken" marks follow the slot order
  of the layout is a reading of the save data across 49 saves, not traced in code.
- **Nearest missing.** The Collectibles tab lists the 12 nearest places still missing, measured in a straight line
  from where the save was made, or from a spot you pick on the map. The save position is one field that changes
  between saves and is repeated in a second section; that it is the player's position is a reading.
- **Cards by set:** found, missing, and how many of the missing can also come from boxes. Click a set to list it.
- **Search** on the Collectibles tab filters the lists and the map.
- **Containers tab:** mailboxes are switched off to start with, marks that overlap are drawn as one mark with a
  count until you zoom in, and the long table is replaced by a short one for random containers and one for fixed.
- **Source labels:** a small grey label after a place, and at the end of a map tooltip, says where the information
  comes from (game data, computed from game data, this save, player report, partly my reading). The label is chosen
  from the wording of the entry, so an entry that mixes sources shows the weakest one it mentions.
- **Page weight:** the page went from 8.0 MB to 4.7 MB (about 2.3 MB to 1.7 MB as sent compressed) by storing the
  animal and vehicle map squares as runs. Nothing is loaded later; it is still one file.
- Manly Gaze's dot is set a few metres beside the card it lies near, so both can be seen.

## 2026-12-07: mailboxes, the higher-chance area, containers inside buildings

- **Containers inside buildings were drawn in the wrong place.** Their positions in the files are measured from the
  building, not from the map, so they all piled up near the middle of the map. They are now drawn where the building
  stands (one mark for each place a building interior is used). This moves many small yellow boxes.
- **Mailboxes can give a card.** A mailbox is empty nine times in ten; when it has something, one layout in four holds
  a Standard card from the same pool of 93. That is about 2.5% per restock (about 1.4% for two mailbox models). The
  files do not say which mailbox model is the dolphin one, so all eight models that have contents are shown.
- **The higher-chance area.** The map has 104 small marked areas of one type that give the sitting small yellow box
  different contents, with a card half of the time. 13 boxes without a fixed layout stand inside one; their marks now
  say 50%. Which area wins where two overlap is not traced.
- The Containers tab now has 1,277 marks. Chances are worked out from the files, not measured in the game.

## 2026-12-07: pick one collectible, see its places and its boxes

- **Collectibles tab:** click a name in a list (cards, watches, magazines and the like) and the map shows only that
  entry's fixed places. For one of the 93 Standard cards that the small yellow boxes can give, the map adds those
  boxes as yellow dots, each with the chance for that card per restock (about 0.3% to 0.4%; worked out from the
  game files, not measured in the game). "Show everything again" clears the choice.
- The two box models are now both called "small yellow box" (one sits on things, one is fixed to a wall).
- The chance does not use the one area that gives the sitting box different contents, because which area applies
  to a box is not worked out.

## 2026-12-07: random cards in lockboxes, Manly Gaze placed

- **Cards from containers.** The game files hold a pool of 93 Standard cards that some container layouts draw one
  card from. The Containers tab now also shows the containers that can do this: the small yellow boxes: the model that sits on things (about 30% of its
  restocks by the layout shares) and the model fixed to walls (about 40%). That both are the small yellow box is a
  player report. The 93 cards are
  marked on the Collectibles tab. An earlier reading that containers never give a card at random was wrong: it had
  missed this kind of slot. The percentages are computed from the files, not measured in the game; lockboxes that
  carry their own fixed layout are shown only if that layout has the card slot.
- **Manly Gaze** (the magazine that had no place) is now at the apple orchard in Manifest Canyon. This is a player
  report confirmed in the game, not a place from the files; the dot is the spawn point of a card that lies beside it.
- Still without a place: 1 watch, 2 meteorites. Events, animals, vehicles and clothing did not change.

## 2026-12-07: books and comics, one more watch, smaller Containers tab

- **Books and comics:** the game's "Magazines, Books & Comics" list has 27 entries; the page had only the 11
  magazines. The 12 books and 4 comics are now on the Collectibles map (449 book places, 12 comic places), and 34
  more magazine places on store shelves. A loaded save ticks them off like the magazines.
- **How sure:** the places are map objects from the game files. The four comics land in the same stores a player
  guide names. Whether every copy of a book can be read was not checked. Book titles are matched from object names
  (my matching); five books keep a plain word instead of a title.
- **Still no place:** one magazine. By elimination it is probably Manly Gaze; the note gives a player guide's
  description of where that one is.
- **Crowex watch 1 (Crowex Submerge, Yellow Gold & Green):** now has a place in Balsero. A player guide says a
  Crowex Submerge is inside the Domestobot robot; the game files put the one robot of that model in a store room
  there. That the guide means this watch is matched by name.
- **Still no place:** the B&G Ark Royal Quantum in Titanium & Gray. The note says what its layout holds.
- **Containers tab:** cut down to the 34 containers that hold a collectible, a standout vehicle or a weapon variant.
- **Weapon variants (player reports, labelled):** Turnt Nipper .38 (in a powered paraglider stuck in a tree),
  Dumpster K17 MCD (a gift in the Dumpster lawyer event). Marabunta Grande Hobo showed two points for one weapon;
  it now shows the event point only.
- **Bret's Rebel:** marked as a gift with nothing to find on the map.
- **Did not change:** events, animals, vehicles, clothing and cosmetics tabs.
- **Not checked in the game:** any of the new places.

## 2026-12-07: Containers tab

- **New tab:** map objects of the container models the game data gives contents to: 7,636 marks (safes, lockboxes,
  deposit boxes, shipping containers, crates, hidden stashes, first-aid boxes, cash points and others), in seven
  groups, with a filter by what a container holds.
- **Fixed contents:** 1,832 marks carry their own layout; the page lists what that layout holds (cash, gems,
  weapons, ammunition, health items and so on, counted from the layout's slots).
- **Pool contents:** the other marks draw their contents again each time they restock. For those the page says what
  the pool can give, not what is inside now. Where a model gets its contents from the area it stands in, the page
  says so and does not work out which area applies.
- **Cards:** the 11 cards that sit inside a container are on this tab too (filter "a collectible"), next to one
  watch. The other cards are loose pick-ups and stay on the Collectibles tab.
- **With a save:** a mark that matches a container the save lists as opened is dimmed and says what the save
  records for it.
- **Left out:** 528 objects of container models for which no contents are known (mostly golf bags, ATMs and plain
  shipping containers), and containers put out by missions and events.
- **Not checked:** whether each container can be reached and opened in play. Nothing on this tab was tested in the
  game.
- **CPD Moreland 850:** the note that one wiki calls it missable is replaced by a player report: it belongs to an
  event and is not there before that event starts. A wrong map point for it is removed.
- **Did not change:** the other tabs, apart from the CPD Moreland 850 row.

## 2026-12-07: opened containers, how long the save keeps them

- **Traced in the game code:** each opened-container entry has a timer type of 0, 1 or 5. Type 0 has no timer and
  stays. Types 1 and 5 end that many in-game days after the entry was made.
- **Checked against 49 saves:** no type 1 entry was older than 1 day and no type 5 entry older than 5 days
  (1,060 entries); type 0 entries were up to 100 days old.
- **On the map:** each grey square now says which type it is and, for a timed one, how many in-game days are left
  at most. In the test save the 21 squares are 12 without a timer, 5 that get deleted and 4 that get kept.
- **Correction:** the entry below first said all 21 squares were the kind that gets deleted. That was a mistake in
  my test, not in the page; the sentence is removed.
- **Not known:** which containers get which type (it comes from tags on the object whose names could not be
  recovered), whether a deleted entry means the loot is back, and what else can remove a type 0 entry.

## 2026-12-07: opened containers, what the game does when the timer ends

- **Traced in the game code:** when the timer of an opened-container entry ends, the game checks one flag on it. With
  the flag, every loot slot is marked taken and the entry is kept for good. Without it, the entry is deleted.
- **On the map:** the grey squares (containers a loaded save lists as opened) now say which of the two each one is.
- **Checked against saves:** in 49 saves, the 4 containers seen to turn lasting all carried the flag first.
- **Not known:** which containers get the flag (it comes from a tag on the container object that could not be named),
  how long the timer runs, and whether a deleted entry means the loot is back.

## 2026-12-07: opened containers from a loaded save

- **Collectibles map:** with a save loaded, containers the save lists as opened are drawn as grey squares at their
  place (21 in the save used for testing). The tooltip gives the number of loot slots the save marks.
- **What the save keeps:** most container entries have a timer and leave the save again. Entries of one kind were seen
  to turn into lasting entries in later saves of the same playthrough; those no longer hold a place, so they are not
  drawn (13 in the test save).
- **Limits:** read from save data and from field names recovered from the executable; the game code that writes the
  list is not traced. It is not known whether an entry that left the save means the loot is back. Tested with one save.

## 2026-12-07: missable notes reworded

- The missable notes now state that the game has no mission replay (player report) and that a place can stay closed
  after its mission even where the weapon is still there. No other change.

## 2026-12-07: items that player guides call missable are marked

- **Weapon variants:** 7 variants now carry a note saying player guides call them missable and how: Donnie's H&L .38,
  Monty's 1922, Gil's Kalinga .50, Francisco's LMG 6, Gutterball Moreland 850, Pete's KZ-59 and (one source only)
  CPD Moreland 850. These notes are player reports, not game data. For 6 of them the mission the guides name exists
  in the game's own mission list, so with a save loaded the row says whether you have the weapon, or whether that
  mission is not reached, under way, or finished without it.
- **Standouts:** Vanessa's Growler and KD's SFB 1000 carry a player-guide note (the second from one source only).
- **Corrected:** Francisco's LMG 6 no longer says there is nothing to pick up. Guides say it lies on the ground in
  VCIA Takedown; the game code gives its award from that mission's script.
- **Limits:** tested with one save, which has 5 of the 7 weapons; the "finished without it" message is untested.
  The lists in the guides are not complete and disagree in places.
- Sources: fandomwire.com (missables checklist), u7buy.com (missable content), gtabase.com, gta6.house, leonidahub.org.

## 2026-12-07: weapon variants given by an award show whether a save missed them

- **Weapon variants:** 15 variants have an award of their own that a mission, event or story step gives. Their rows
  now say who gives it: 4 by the story flow (Roxy's W-10 and Bae-Luxe's W-10 when "Photo/Shoot" is completed, Caminos
  Signature K17 when "Girls' Trip" is completed, Duval Signature ES9 at an untitled step) and 11 by a mission or event
  script (for example Francisco's LMG 6 in "VCIA Takedown").
- **With a save loaded:** each of those rows says whether the award was received, and if not, whether its mission is
  not reached, under way, or finished without the award (which looks missed). For 3 of the 15 the page has no story
  step to check.
- **Limits:** tested with one save, in which 8 of the 15 awards were received and none was in the "finished without
  the award" state, so that case is untested. For script-given awards the step of the mission that gives the award is
  not traced, and whether a finished mission can be played again is not known.

## 2026-12-07: map fits the window, rings no longer cover dots

- **Map:** at the lowest zoom the map now fits inside its box in both directions, so the southern part is visible
  without scrolling. It adapts when the window changes size. Tested at two window sizes on a desktop browser only.
- **Area rings:** a ring no longer takes the mouse, so the dots under it can be pointed at and clicked.
- **Mission weapons:** Roxy's W-10, Bae-Luxe's W-10 and Francisco's LMG 6 no longer draw an area ring. Their rows say
  they have no fixed spot. Not done: the page cannot tell from a save whether their mission is already behind you.
- **Weapon places:** places less than 20 m apart are shown as one dot. A weapon that an event puts out in several
  places (for example the Furry DW-9, four places) now says on each dot that it is one of those places.
- **Limits text:** corrected. A few container entries in the save do stay; which ones and why is not traced yet.

## 2026-12-07: eight more standouts show an exact spot

- **Standouts:** eight standouts that showed an area ring now show an exact spot. Five are map parking spots
  (Itali RSX, Torlan, Squalo, Seashark, Tao) and three are created at a fixed spot by a game script (Carbon RS,
  Cheetah, Blista). The Standouts tab draws no area rings in this version. One standout still has no place on the map
  ('84 Karin Rebel, a gift).
- **Not changed:** three weapon variants used in story missions still show an area ring (Roxy's W-10, Bae-Luxe's W-10,
  Francisco's LMG 6).
- If the page still shows the old rings, reload it without the browser cache (Ctrl+F5).

## 2026-12-07: more exact standout spots, sea treasures, Wyman shell cars

- **Standouts:** six more exact spots (two more container cars, two map parking spots, one interior parking spot, one
  story-layout car). Area rings on the Standouts tab are down to 6.
- **New on the Collectibles tab:** 15 named sea treasures (Astrolabe, Lover's Grail, Golden Fish and others) and the
  15 shell cars for Wyman. Both are read from a loaded save like the other collectibles.
- **Opened containers:** checked. The save only keeps a short-lived list of recently changed world objects, not a
  lasting record of every container opened, so the page does not show it. See "Limits and sources".

## 2026-12-07: exact spots instead of area rings

- **Weapon variants in containers:** Copperheads W-14, Mercenary LMG 6 and Cargo H&L .38 now show the exact container.
- **Weapon variants bought in a shop:** seven more show the shop itself (27 in all), among them Dazzler DW-9,
  Neon Sunset Type 9, Woodhatch Longshot, Basher Gorse 425, Nitepower AZ1200, Nightmare KZ-59 and Mossy Mediator.
- **Standouts:** 19 more have an exact spot: 14 inside containers, 2 helicopters on their roof spawn, and 3 placed by
  a story layout. Area rings on the Standouts tab went from 25 to 11.
- **Events:** 11 scenes are removed. Their row in the game's content table is switched off and no save ever listed
  them, so the game never offers them.
- How it was found: a container with fixed content is either a keyed box in a story layout or a map object that
  carries the layout; the layout names the weapon or a one-car vehicle set.

## 2026-12-07: first public version

- Renamed to **GTA VI Event Guide Tracker** and published to GitHub Pages.
- Manual tracking with no save loaded: tick boxes on every tab, map-dot ticks on Collectibles, kept in the browser,
  with "Reset this tab" and "Reset all tabs".
- New tab **All cosmetics**: 858 named unlocks taken from the save's unlock table, with their state in a loaded save
  and what switches each one on.
- Tattoo designs are now named from the game's item catalogue.
- Weapon variants sold in a shop show one exact dot at that shop instead of an area ring: 20 variants.
- After a page refresh the chosen save file is read again.
- Tab **Clothing and unlocks**: 210 award rows with places, events and tattoo magazines on the map (passes 122 to 124).
- Events show whether the story flow has switched them on, and missions and activities carry their game titles
  (passes 121, 122).

Earlier work (passes 1 to 120) built the collectible, animal, vehicle, standout, weapon and event data and the map.
