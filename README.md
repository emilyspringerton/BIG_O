# BIG_O: A SHANKPIT Story

> *If they don't see it, it isn't real.*

**BIG_O** is a hard sci-fi, social-stealth management sandbox built on the [SHANKPIT](https://github.com/emilyspringerton/SHANKPIT) engine.

By day, navigate a sun-drenched wasteland overrun by feral biological vectors to harvest pristine, uncorrupted genetic
sequencing data. By night, put on a suit, wash off the blood, and blend into a hyper-paranoid corporate night-society
where acknowledging the apocalypse gets you canceled by the thought police. Build an off-the-books cloning facility in
your basement lab, weaponize the local fauna, and use tactical pheromone arrays to command a subterranean army of
custom-spliced vectors to wage an algorithmic shadow war.

> **Developing:** BIG_O is played in SHANKPIT's zombie sandbox. Start at [`DEVELOPING.md`](DEVELOPING.md):
> `scripts/dev setup` (no sudo needed), `scripts/dev run` (the game spins up its own local dev server on UDP 6971),
> `scripts/dev watch` (rebuild + fast tests on every save). Inside the game, **J** opens the quest log, which
> teaches the engine; [Tutorial 1](docs/tutorials/01_ZOMBIES_HEAR_GUNSHOTS.md) walks through adding a zombie behavior.
>
> **Steam slice (2026-12-18):** the core loop (lab -> forest -> loot -> clone/enchant -> deeper forest) is
> [`docs/CORE_LOOP_AND_LOOT.md`](docs/CORE_LOOP_AND_LOOT.md), built quest by quest as a 12-quest DevQuest chain. Quest 1
> works: the lab's FOREST GATE opens the forest (a PARENA WASM level). Zombies, DNA, crystals and items are not built yet.
> DevQuests 13-26 (fighters, localisation, saves, cosmetics, life quests, the grove, the lab as menu, shared forest)
> follow in the same doc; quest 13 works: LAMPWING, BRAWLPIT's first fighter with its own moves and animation set.

> **Status: early code, not yet a playable game.** Working and tested: the witness/decorum rules core (PARENA -> C),
> a headless co-op crew sim with scenario tests, the Act I Mission 1 rulebook (`core/mission.c`, scenarios 20-24), and the world sim (day/night clock, weather, day zombies + harvest; PARENA rules, REFLUX hooks for mods, scenarios 30-35, [`docs/B2_WORLD.md`](docs/B2_WORLD.md)).
> A `day/` fork of PAPERCRAFT's SDL2 client + server builds (Linux/Windows, CI-bundled) with an in-game phone holding every
> menu. The client can now load a NOCK-authored SHANKPIT level (`--level-id`, `day/packages/common/level_loader.h`) as an
> alternative to the PAPERCRAFT city — verified live against IDUNA's `nextown` (80 walls, 1 spawner, 1 exit) — but it
> defaults to the PAPERCRAFT city still, since no BIG_O-specific level is authored yet, walls render flat-shaded (materials
> aren't parsed yet), and the server side of this fetch isn't wired at all (client-only, so far). Movement now has a real
> walk/sprint split (hold Left Shift to run) — a first step in unifying PAPERCRAFT's own dt-scaled walking pace (4
> units/sec) with SHANKPIT's own real, measured run speed (~59.4 units/sec, converted from its per-tick `MAX_SPEED`),
> since a SHANKPIT-scale level like `nextown` is far too large to cross on foot at PAPERCRAFT's walking pace alone.
> The GOLDENBAND mannequin + animation library are now vendored and wired in (`day/packages/goldenband/`,
> `gband_skel_npc.c`), and the server now spawns a real, live NPC population (3 Citizens, 1 The Men, 4 zombies) and
> broadcasts them in every snapshot — the client renders whichever kit each role calls for (Citizens/The Men share
> the mannequin, tinted apart; zombies get the zombie-clip kit on the same shared mesh). Their brains
> (`core/humanness.c` — MISHRI-derived mood/timing-jitter primitives, vendored from SHANKPIT; `core/npc_archetype.c`
> for Citizens/The Men; `core/zombie_values.c` for zombies' own hunger/aggression/decay vocabulary) tick live on the
> real server now too. Still a proof of concept, not a populated world: NPCs are stationary (no movement/targeting
> yet), spawn on a fixed circle since the server can't load a NOCK level's own spawners yet (client-only,
> `level_loader.h`), and nothing yet feeds a brain's output into an actual witness/attention decision. See
> `NORTHSTAR.md` §8 for the full scope and what's deferred. Nothing here has been played end to end against a live
> server.
> The cloning-facility lab now has a real, tested equipment simulation (`core/lab_sim.c`, 17 statistical tests):
> a centrifuge (spin-time/RPM purity trade-off with real over-spin damage), a PCR thermocycler (amplification with
> compounding cycle damage/contamination creep), a sequencer readout (a genuinely noisy instrument estimate, not
> ground truth), a CRISPR splice bench (guide-RNA off-target mutation, nonsense-mediated decay, and cryptic-splice
> failure as real, distinct outcomes — not just a pass/fail roll), a repressor/kill-switch install with its own
> reliability score, breeding with one-way genetic drift across generations, and embryo incubation viability.
> The centrifuge station is now live on the real day server: a crew-shared sample inventory (`g_lab`, 3 real
> starter samples seeded at boot — a real day-harvest bridge doesn't exist yet) mutates over a real UDP packet
> (`PC_PACKET_LAB_CENTRIFUGE`) and syncs back to every connected player (`PC_PACKET_LAB_UPDATE`). PCR/sequencer/
> CRISPR-splice/repressor/breed/incubate are now live too (S504-LAB): one generic `PC_PACKET_LAB_STATION`
> call (fixed presets; breeding pairs the highlighted sample with the next row and appends a child), results
> recorded per sample and synced in `PC_PACKET_LAB_UPDATE`; the phone's **LEFT/RIGHT** picks the station.
> Verified headlessly (`bigo_lab_test`, `bigo_phone_test`, a real UDP wire round-trip of the server's
> update packet); not yet exercised through a full client↔server session (no worldapi reachable from the
> build sandbox) or a GL screenshot. The phone's `BP_APP_LAB` screen is now the real thing, not a mockup: it lists the crew's actual
> shared samples (contamination/purity/integrity, generation) fed live from `PC_PACKET_LAB_UPDATE`, and **SELECT**
> on a sample sends the real `PC_PACKET_LAB_CENTRIFUGE` request — the earlier client-only "base/trait/clone" model
> is gone. See `NORTHSTAR.md` §30/§34 for what's deferred (no day-harvest bridge,
> no persistence, no live GL screenshot in this sandbox).
> Zombies can now be commanded: press **G** to throw a pheromone marker (`PC_PACKET_PHEROMONE_THROW`), and any
> zombie within range locks on (`has_target` is no longer hardcoded 0) and steers toward it, escalating mood toward
> HUNTING/FRENZIED as it closes in — verified live against a running server. No autonomous player-detection yet (a
> zombie with no thrown marker stays exactly as before), no real projectile arc, and Citizens/The Men still don't
> react to a commanded zombie's presence — that gap is now half-closed (see next): a HUNTING/FRENZIED zombie is a
> real, live witnessed event, verified live producing real `witness_state` escalation in the server log, and The
> Men now have a real dispatch/response loop (nearest idle unit travels to a hunt and resolves it to DENIAL on
> arrival, a real memory-wipe). Honest, live-found limit: the v0 spawn (4 humans total) can't reach the 5-witness
> SILENCING threshold in practice (verified via tests + a larger scratch harness instead). A hunt no longer gets
> stuck forever if The Men never arrive: the moment no witnessable zombie remains in range (it calms down, wanders
> off, or despawns), every human who was hunting it resolves back to UNAWARE on its own — the real LOS-loss/
> elimination resolution path `core/sim.c`'s own offline scenario harness always modeled but this live server
> never wired until now. See `NORTHSTAR.md` §11/§21 for the full account and what's deferred.
> The QUIET-observation half of the witness system — costume/zone-based noticing, driving the player's own
> Decorum meter — is now live too, not just the loud zombie-event path above. Costume (Wardrobe's phone screen)
> is server-authoritative for the first time; standing in the wrong costume for a zone where a real nearby
> Citizen/The Men NPC notices you drops Decorum, using the exact same tested `core/witness_rules.c` math the
> loud path already uses. Reaching the
> CANCELLED band now has a real consequence: a Regulator is dispatched, chases the player's live position, and
> on arrival kills them — respawning them at the real lab zone (the lore's own "the basement prints a new body")
> with Decorum reset to a clean slate. This is the first real player damage/death mechanic in this repo. Real,
> honest, still not built: the Bio-Slurry cost that lore names for the respawn (no earning mechanism exists
> anywhere yet, so it's currently free and says so in its own server log every time), any client-side visual for
> a Regulator (server-only so far, same "logic first, visual later" precedent every mechanic here has used), and
> a respawn cooldown. See `NORTHSTAR.md` §18 for the full account, the founder's own real design decision on
> what CANCELLED means, and what's deferred.
> Getting noticed now has a real, on-screen feel, not just a silent Decorum drop: the moment a real NPC spots you
> (the same quiet-observation check above), a HUD readout in the bottom-left corner names which direction it's
> coming from (an 8-point compass) and how bad it is (a real 0..100 intensity), for a few real seconds. Player-only
> for now — no NPC has a HUD of its own to "feel" being watched back yet. See `NORTHSTAR.md` §35.
> Giant bugs and Regulators are visible on screen for the first time -- both were real, live, server-only
> mechanics with no client render path until now. Giant bugs reuse the same zombie kit regular zombies use,
> tinted dark red and scaled 2.5x in place ("evil versions... BIG," no new art). Regulators reuse the mannequin
> kit tinted stark clinical white -- except the first one (a real, honest, client-only visual convention, not a
> server-side rank system), who gets a hot-pink tint and the mannequin kit's own already-vendored dance clip: a
> founder real-time aside ("the top regulator is a pop singer dancing werewolf ninja John Wick") landed as a
> small, honest flavor nod using zero new art, with the full werewolf/ninja/John-Wick character named as real,
> asset-blocked future work rather than guessed at. See `NORTHSTAR.md` §19.
> There are now real giant-alien-bug eggs underground near the lab: get close enough to one and it hatches (two
> more real, live giant zombie bugs, on a real cooldown so it can't be farmed every tick). No visual on the egg
> itself yet, and a hatched bug is exactly as stationary/non-aggressive as the one that already existed — no
> "charges the player" behavior, since giant bugs have no movement AI of any kind yet. See `NORTHSTAR.md` §36.
> The Cargo phone app finally does something: selecting an item now consumes it, and smashing the cake
> triggers the real cake-smash distraction (halves nearby Citizen/The Men vigilance for 8 seconds) --
> re-investigated its old "blocked on zone landmarks" note and found the real blocker (no live
> QUIET-observation witness path) already resolved by §18. Every other food item is eaten with no effect yet
> -- eat-to-heal is still real, deliberately unbuilt (no player HP/damage pool exists). See `NORTHSTAR.md` §20.
> A real, live multiplayer party system: invite/kick/leave, leadership transfer, up to 6 players per party
> (leader + 5 members) -- reverse-ported from GoblinFoxDragon's own real FFXI-parity `server/party/party.go`,
> its pure eligibility/XP-split decisions now a real PARENA module (`PARENA/stdlib/big_o/party_rules.prn`).
> Destroying a world object now splits its XP reward evenly among party members within real range of it,
> instead of only the destroyer getting credit. No client UI or party-roster HUD yet, and no invite-accept
> confirmation step (direct invite-add, matching GFD's own pure logic) -- server-only, same "server logic
> first, client visual later" precedent every phase in this thread has used. See `NORTHSTAR.md` §24.
> The in-game phone has an eleventh app, GFD -- a real free-text terminal (the only phone app that isn't
> pure D-pad menu navigation) with one real command wired end to end: say, a radius-broadcast chat
> reverse-ported from GoblinFoxDragon's own real `server/chat/chat.go` Router. Type, ENTER to send, ESCAPE
> to exit; nearby players (and you) see it appear in their own terminal's scrollback. tell/yell/guild
> channels, a player-name registry, and REFLUX event publishing are real, separate, not-yet-built follow-
> ups. See `NORTHSTAR.md` §25.
> The GFD app is now a real, live bridge, not just a local simulation: say something and it goes out over
> IDUNA's own real cross-server chat bus, joining GoblinFoxDragon's own existing GFD<->EINHORN_SURVIVAL
> (live Minecraft) bridge as a third participant -- messages from GFD, EINHORN_SURVIVAL, and the older
> mud<->battlegrounds bridge all show up in your terminal too, tagged `[GFD]`/`[MC]`/`[MUD]`/`[BG]`. Live-
> verified against the real, running IDUNA. See `NORTHSTAR.md` §27.
> The Men now talk on their own real walkie channel: when one gets dispatched to a hunt (or resolves one),
> a real, PARENA-decided "robot speak" callsign line goes out and every other Man really hears it. Server-
> log-visible only for now, no synthesized audio yet (checked directly: BIG_O has no audio subsystem at
> all today) -- see `NORTHSTAR.md` §28 for the real, honest reasoning on why an actual TTS generator can't
> live inside PARENA, and the real path if audio is ever added.
> Air ships: wedge-shaped hover skateboards you can ride. Press V to mount/cycle (SPEEDSTER, TANK, GLIDER,
> dismount) — each has its own real, PARENA-tuned physics (`PARENA/stdlib/big_o/hoverboard_rules.prn`:
> acceleration, friction/deceleration feel, top speed, and how much gravity affects you while riding).
> Real momentum, not a teleport — accelerate, coast, and drift to a stop when you let go. See `NORTHSTAR.md`
> §26 for the physics model and a real, named gap (slide-jump doesn't yet account for being mounted).
> The phone has a twelfth app, IDUNA — links your real IDUNA account via the same real device-code flow
> IDUNA.GAME already uses (start → shows a code and a URL → SELECT to check status → auto-exchanges once
> authorized). First time this client has ever made an HTTP call from inside the live game loop (reuses
> the client's own existing background-thread `NetJob` mechanism so it never stalls the render loop).
> Building this found and fixed a real, live IDUNA bug along the way (device-auth polling had never
> actually worked against SQLite — see `IDUNA/CHANGELOG.md`) — fixed and tested, but not yet deployed to
> the live server, so a full live "linked" round trip is still unverified end to end. See `NORTHSTAR.md`
> §31.
> The phone has a thirteenth app, ARPANET — a read-only archive of 5 static text nodes, styled after the
> real historical ARPANET's own IMP host numbering. Browse the list, SELECT a node to read it in full
> (reuses `BP_APP_MESSAGES`'s own list↔detail pattern) — deliberately not live networking like the GFD app,
> this is archival. See `NORTHSTAR.md` §33.
> The phone has a fourteenth app, TECHTREE (kanban #577, EMPIRE `NORTHSTAR` §3.2 "BURNER UI") — the tech-tree
> screen's shell only: a read-only list fed by `bigo_phone_set_tech()`. **Honest status: no tech content exists yet**
> (the tree itself is not designed), so the app shows "no tech data feed yet" until a host feeds nodes. Input,
> rendering and the list logic are covered headlessly (`bigo_phone_test`); the client render path is not built here
> (no SDL/GL in this sandbox).
> Two more of the rules module's five zones are live: ZONE_EXEC and ZONE_GENERATOR (the same hardcoded-circle
> landmark pattern ZONE_LAB already used) join public + the lab. Carrying gear is a real, live conspicuousness
> signal too now, not just wrong costume: any weapon slot beyond the universal baseline Knife reads as
> "carrying field gear" and can get you noticed even in the *correct* costume/zone — the same real
> `DA_CARRY_GEAR` vs. `DA_WRONG_COSTUME` distinction `core/sim.c`'s own offline scenario sim already modeled,
> ported to the live server for the first time. See `NORTHSTAR.md` §37.
> The last of the five zones, ZONE_VAULT, is live too, unlocked by a new mechanic: hold **C** (or the
> controller's X button) near any Citizen/The Men NPC for 3 continuous seconds — release early or lose
> proximity and the hold resets to 0 — to shoulder-surf a real, stolen vault token (`DESIGN_DIGEST.md` §4).
> Built as a generic world mechanic rather than tied to a specific mission, since no dedicated Supervisor NPC
> or terminal object exists yet — Act I Mission 1's own more specific version of this same idea
> (`docs/A1M1_PLAN.md` gap #4) is still real, separate, deferred work. See `NORTHSTAR.md` §38.
> Shoulder-surfing is now a real risk, not a free action: the moment you lean in, every *other* Citizen/The Men
> NPC within 10 units rolls to notice (a new rules action, `DA_CAUGHT_SNOOPING`, −30 Decorum, conspicuous even in
> the right costume). Caught means the hold is void and you must let go before trying again; from HYSTERIC you
> can't lean in at all. The cake-smash distraction halves bystander vigilance, so the intended play is: pick a
> quiet moment, or make one. A HUD bar now shows the hold filling, then "VAULT CODE LIFTED" or "MADE!". The
> offline A1M1 rulebook (`bigo_sim`) uses the same rule. Verified by the rules oracle/parity suite, the scenario
> suite and a scratch server harness; the bar itself compiles but hasn't been seen on screen (no GL display in
> the build sandbox). See `NORTHSTAR.md` §39.
> Plan: [`NORTHSTAR.md`](NORTHSTAR.md), [`docs/A1M1_PLAN.md`](docs/A1M1_PLAN.md); design sources in [`docs/`](docs/).

## The game in one page

You are a compromised lead geneticist. A routine job goes wrong, the dead get up, and the city reorganizes itself
around pretending it didn't happen. You keep a secret lab in the basement.

| Phase | What you do | Feels like |
|---|---|---|
| **Day** | The sun drives society behind steel shutters; the streets belong to feral zombies. Scavenge raw genetic samples. | survival / scavenging |
| **Twilight & night** | Suit up. The shutters open on a neon mirage of polite society that has agreed the monsters are not real. Clock in, blend in, steal what your lab needs. | Hitman-style social stealth: costumes, shoulder-surfing, tailgating |
| **Basement** | Process samples, splice, clone, tune, and command your own vectors. Your boss cannot replace you. | lab simulation / management |

### The signature mechanic: witnessing

Reality in polite society is whatever has been *socially acknowledged*. The horror is not that you released a zombie, it
is that people *saw it* and can no longer deny it, and admitting they saw it gets them canceled.

- **One witness** goes into catatonic denial: looks away, stares at a phone, talks louder about quarterly numbers.
- **Five or more witnesses** can no longer pretend, so the group turns to *aggressive silencing*: they try to kill you
  to clean the witness list. (Snooty citizens routinely overestimate themselves against a zombie and get annihilated.)
- A **witness you compromise** is an asset: once someone has seen it, they will help cover it up to protect themselves.

### Your vectors

- **Spawning:** clone embryos need soil. Early on you deploy in the park across the street.
- **Command:** pheromone balls (in the spirit of Half-Life 2's antlion pheromone pods) paint a target; your vectors
  path to it. Terrain matters: dirt is fast and hidden ("land sharks" swimming through the earth), concrete is a wall to
  chew through, reinforced vaults are a hard stop until you out-tech them.
- **Upgrades:** splice traits at the bench, at the risk of the science pushing back (off-target edits, unstable lines,
  failed embryos).

## Design pillars

1. **Systemic first.** Depth from simple, interacting rules (witnesses, terrain flags, costumes), not scripted set pieces.
2. **Slow, deliberate, Hitman pacing** in the night phase; the day phase is where things get loud.
3. **The engine is the character.** BIG_O exists to show off what SHANKPIT's primitives can do: dynamic NPC behaviour,
   scriptable levels, level-chained stories.
4. **Multiplayer-first, bots from day one** (house rule for every from-scratch project here). See the plan.

## What's in this repo

| Path | What |
|---|---|
| [`NORTHSTAR.md`](NORTHSTAR.md) | Scoping pass: capability audit against SHANKPIT, the V0 cut, phased plan, open decisions |
| [`docs/DESIGN_DIGEST.md`](docs/DESIGN_DIGEST.md) | Structured digest of the founding design conversation (world, systems, factions) |
| [`docs/transcript/`](docs/transcript/) | The design conversations, reformatted into readable Markdown (4 parts: research, concept/systems, lore/title, espionage/cleanup crew/TYLER crossover) |
| [`docs/a1m1.md`](docs/a1m1.md) | Act I, Mission 1 technical brief |
| [`docs/B1_WITNESS_RULES.md`](docs/B1_WITNESS_RULES.md) | Spec for the implemented witness/decorum/terrain rules |
| [`docs/reviews/`](docs/reviews/) | Reviews of external feedback (e.g. GitHub issue #1) |
| [`docs/source/`](docs/source/) | The untouched raw paste, for the record |
| [`CLAUDE.md`](CLAUDE.md) | Working agreement for AI-assisted development in this repo |

> **Spoilers:** the campaign's factions, the twist, and the endgame choice live in `docs/`. This README stays spoiler-free.

## Built on

- **SHANKPIT** for the engine: level chaining, doors, buttons (REFLUX pub/sub), NOCK-authored levels and characters.
- **PARENA** for rules modules (deterministic decision logic, testable headless), the same pattern as DEADWEIGHT.
- **IDUNA** for accounts, registries and match/session tracking; **NOCK** for level and texture authoring.

## Build

```bash
scripts/gen_rules.sh          # regenerate core/witness_rules.c + parity vectors, and day/packages/simulation/{walkie_rules,item_drop_mod,inventory_mod}.c, from PARENA/stdlib/big_o/*.prn
scripts/build.sh              # ASan+UBSan rules tests (oracle + property + parity vectors), crew sim + scenarios
scripts/build.sh --windows    # + mingw cross-build
```

CI (`.github/workflows/ci.yml`) builds and tests every push; every green push to `main` publishes a GitHub Release.
The rules module is scalar-only PARENA (no FFI), emitted to C (and Java-clean). See [`docs/B1_WITNESS_RULES.md`](docs/B1_WITNESS_RULES.md).

## Naming

"BIG_O" is Big-O notation (an infection that scales out of control), the *Origin of replication* in genomics, and the
hollow zero of monolithic corporate branding. Marketing form: **BIG_O: A SHANKPIT Story**.

## Contributing / process

This repo follows the Emily Way: log founder direction (`emily observe`) before acting, backlog it in `EMILY/BACKLOG.md`,
clean builds first, CI releases from the first commit once code exists, and every commit carries the session trailer.
