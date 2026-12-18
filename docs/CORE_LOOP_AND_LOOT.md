# BIG_O core loop and loot design

BIG_O: a SHANKPIT story. Steam release, on the SHANKPIT engine.

Source: the founder's design doc (claude.ai artifact 6ZCVYgKhvcEZTzw68Fj5jh), pasted 2026-12-18. Copied here so the
quest files and code can point at something in git. The DevQuest table at the end now carries the **final** REFLUX ids
and quest file names.

## Why

We need to ship something on Steam soon. The current product description is far from what exists. The pseudo-GTA
sandbox has plenty of code but no core loop. This doc simplifies the game around one loop.

## Core loop

1. Leave the lab and go into the forest.
2. Fight zombies, harvest DNA, and pick up loot (gear and crystals).
3. Get back to the lab.
4. Clone and enchant to make stronger zombies.
5. Stronger zombies let you clear deeper forest, and deeper forest drops better loot.

The forest is a new area. It's where you farm zombies and find treasure.

## Treasure

Treasure is new to BIG_O. It exists in GFD but not in BIG_O yet.

- Roguelike, Diablo 2-style loot.
- The hook comes from Hammer World (the codename and front end for GFD): enemies sometimes drop a crystal on the ground.
- Evolve GFD's full item system instead of building a new one.

### Item types

- **Programmed items**: hand-made, named items, like Diablo 2 uniques and set items.
- **Auto curriculum items**: generated from archetype × tier × suffix, like WoW's "of the Bear" and "of the Owl" items.
  - Example: Cadet Bow of the Bear. The Cadet Bow archetype and tier set the base itemization, and "of the Bear" adds
    strength and vitality.
  - A small table grows fast. Five archetypes, four tiers and six suffixes already make 120 items.

## Crystals and enchanting

- Crystals work like WoW enchanting.
- One system, two targets: a crystal can enchant gear or a pet (a cloned zombie).
- Suffixes and stats are shared between gear and clones, so players learn one language.
  - Bear: a tanky clone, or strength and vitality on gear.
  - Owl: a smarter clone.
- The choice is the tension: make your bow better, or make your zombie better?
- Crystals are used up when you enchant. They're the economy's main sink.

## Economy and trading

BIG_O is also an economy game.

- Local trading: Diablo 2-style trading between players inside a server instance.
- Global market: one shared cross-server auction house through the GFD Nexus, like "Diablo 2 synced up to World of
  Warcraft Forever."
- Crystal prices should move on their own. A rare suffix gets popular and its price jumps. This ties into the economy
  addon and price-volatility work.

## Trust model (later)

Servers are self-hosted, so a modded server could spawn items. Planned answer:

- Certificate-style franchises. Corporate is the root of trust.
- Corporate servers only trust corporate-issued items.
- A franchise's market trusts that franchise's servers.
- Corporate helps franchises set up their own servers.
- GFD's existing item provenance system tracks where each item came from.

## Steam release scope

- **In:** forest, zombie farming, crystal drops, generated items, enchanting gear and clones, cloning in the lab, local
  in-instance trading.
- **Later:** the GFD Nexus auction house, the franchise trust model, city and GTA-style hangout features, the GFD tablet.

## DevQuest chain: BIG_O Steam slice

The slice ships as one DevQuest chain in the quest log (J in game). Each quest completes only when its REFLUX event
fires or its check command passes. Nobody ticks one off by hand.

REFLUX ids are numbers, not dotted topics, so each proposed name became an id in a new family, **3300-3399 BIG_O**
(`SHANKPIT/packages/reflux/reflux_runtime.h`). 3300-3319 is the forest level's own family: the only ids the forest WASM
module may dispatch (`reflux_action_is_forest`), the same trust split BRAWLPIT has with 1100-1199. The rest are
host-only. Quest files: `SHANKPIT/quests/bigo.<order>.<slug>.quest`. `requires:` now takes a comma-separated list (all
must be done), for quests 7, 9 and 10.

| # | Quest (file) | Proposed event | REFLUX id | C name | Needs | Status |
|---|---|---|---|---|---|---|
| 1 | Into the Woods (`bigo.200.into-the-woods`) | bigo.forest.entered | 3300 | `REFLUX_ACTION_FOREST_ENTERED` (a = depth tier, b = entries) | none | **built**, `check: make test-forest-level` |
| 2 | Something Stirs (`bigo.210.something-stirs`) | bigo.forest.zombie_engaged | 3301 | `REFLUX_ACTION_FOREST_ZOMBIE_ENGAGED` | 1 | open |
| 3 | Harvest (`bigo.220.harvest`) | bigo.zombie.dna_harvested | 3320 | `REFLUX_ACTION_ZOMBIE_DNA_HARVESTED` | 2 | open |
| 4 | It Glints (`bigo.230.it-glints`) | bigo.loot.crystal_dropped | 3321 | `REFLUX_ACTION_LOOT_CRYSTAL_DROPPED` | 2 | open |
| 5 | Cadet Bow of the Bear (`bigo.240.cadet-bow-of-the-bear`) | bigo.loot.item_generated | 3322 | `REFLUX_ACTION_LOOT_ITEM_GENERATED` | 2 | open |
| 6 | A Name Worth Knowing (`bigo.250.a-name-worth-knowing`) | bigo.loot.programmed_dropped | 3323 | `REFLUX_ACTION_LOOT_PROGRAMMED_DROPPED` | 5 | open |
| 7 | Homeward (`bigo.260.homeward`) | bigo.lab.returned_with_loot | 3340 | `REFLUX_ACTION_LAB_RETURNED_WITH_LOOT` | 3, 4 | open |
| 8 | It Lives (`bigo.270.it-lives`) | bigo.lab.clone_created | 3341 | `REFLUX_ACTION_LAB_CLONE_CREATED` | 7 | open |
| 9 | Enchanter (`bigo.280.enchanter`) | bigo.enchant.item | 3342 | `REFLUX_ACTION_ENCHANT_ITEM` | 4, 5 | open |
| 10 | Bred for It (`bigo.290.bred-for-it`) | bigo.enchant.pet | 3343 | `REFLUX_ACTION_ENCHANT_PET` | 8, 9 | open |
| 11 | Deeper (`bigo.300.deeper`) | bigo.forest.depth_reached | 3302 | `REFLUX_ACTION_FOREST_DEPTH_REACHED` | 10 | open |
| 12 | Fair Trade (`bigo.310.fair-trade`) | bigo.trade.local_completed | 3360 | `REFLUX_ACTION_TRADE_LOCAL_COMPLETED` | 5 | open |

The chain is the core loop. Quest 11 closes it: deeper forest drops better loot, which feeds the next clone.

### Quest 1, as built (2026-12-18)

- **The level:** `PARENA/stdlib/big_o/forest/forest_level.prn` + `level.manifest`, built by PARENA's
  `scripts/build_level_wasm.sh` into the committed `SHANKPIT/assets/levels/forest/forest_level.wasm` (13 KB, the same
  16-export level surface as BRAWLPIT, 3 REFLUX imports, no allocator). A dusk forest drawn in code (three parallax
  rows of pines), a walker (A/D or arrows), and the depth banner. No zombies, no loot: those are quests 2-6.
- **The door:** a new lab station, **FOREST GATE** (`LABST_FOREST`, kind `"forest"` in `var/lab/lab.json`, by the lab's
  exit). Press **E** at it: the level shell closes whatever level it holds and loads the forest in front of the lab;
  Shift+M goes back to the lab, Shift+X leaves the forest.
- **The event:** the first step after entry dispatches 3300 (depth 1, entry count). The quest completes on that event
  in game, or by `bin/devquest check bigo.200.into-the-woods` (`make test-forest-level`, 20 checks).

### Blocking quest 2

The forest is a **2-D WASM level**: a framebuffer drawn over the world, like BRAWLPIT. BIG_O's zombies (brains, hunger,
witness AI, pheromones) live in the **3-D world sim** (`SHANKPIT/packages/simulation/witness_ai.c`). They cannot appear
inside the level as it stands. Quest 2 needs a decision first:

1. **Zombies inside the forest level** (PARENA, in the module). Fits "mods first", keeps the forest self-contained, but
   duplicates or ports the zombie brain to PARENA-on-WASM, and the loot quests then live in the module too.
2. **The forest as a 3-D scene** (a NOCK/level-JSON area like the lab), with the WASM module reduced to its rules
   (spawns, depth, drop tables) via REFLUX. Reuses the existing zombies, guns and pickups; the "level" stops being a
   framebuffer game.

Recommendation: option 2. Every later quest (DNA pickup, crystals on the ground, carrying loot home, trading) is a
3-D world interaction that already has engine support (`world_items.c`, `PARENA/stdlib/big_o/harvest_rules.prn`,
`item_drop_mod.prn`, `inventory_mod.prn`). The 3301 id is in the forest family either way.

## Later chain (not in the Steam slice)

- GFD Nexus auction house across servers
- Certificate-style franchise trust, with GFD provenance on every item
- City and GTA-style hangout features, and the GFD tablet

## Localisation for Steam

BIG_O launches on Steam in 22 languages, through PARENA's translation module.

| Group | Languages |
|---|---|
| Europe (12) | English, French, German, Dutch, Italian, Spanish, Portuguese, Danish, Norwegian, Swedish, Finnish, Icelandic |
| Asia (8) | Simplified Chinese, Traditional Chinese, Japanese, Korean, Thai, Vietnamese, Indonesian, Hindi |
| Other (2) | Russian, Brazilian Portuguese |

- Hindi is not a Steam store language. It ships in game, and the store page can't list it.
- The renderer needs fonts for CJK, Cyrillic, Thai and Devanagari, plus text shaping for Thai and Devanagari.
- UI must leave room for longer strings, such as German and Russian.
- Every quest, item name, suffix and crystal goes through the translation module, with no hard-coded text.

**Status (checked 2026-12-18): PARENA has no translation module yet** (nothing under `PARENA/stdlib` for i18n/l10n).
Per the monorepo's PARENA-first rule it is a core dependency to build before the item and crystal quests. The forest
level keeps every on-screen string behind one lookup (`fo-text`), so it changes in one place when the module exists.
The level renderers are also ASCII-only bitmap fonts today; CJK/Cyrillic/Thai/Devanagari need new font and shaping work.
