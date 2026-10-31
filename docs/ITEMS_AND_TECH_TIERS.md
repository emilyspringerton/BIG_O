# BIG_O — Items, Eras, Loans and Channels (canon)

Founder paste, 2026-10-31. Filed verbatim-in-substance: every item entry and table is kept, prose is
tightened. This is design canon for the IP; **nothing here is implemented unless a SHANKPIT doc says
so** (see `SHANKPIT/docs/ITEMS_VS_ENGINE.md` for the mapping and the gaps).

**Design rule:** every item is a new way to perceive something already in the world. Early areas
should contain channels the player can see but cannot yet read.
**Tagline:** *if they don't see it, it isn't real.*

---

## Tier 1: Basic Tradecraft

| Item | Unlocks |
|---|---|
| **Pocket Notebook** | Logging crib pairs (plaintext → ciphertext) from vault runs; comparing fragments and spotting patterns |
| **Binoculars** | Long-range stakeouts; NPC routines and the repeated gestures that mark two agents as sketchy |
| **Lockpick Set** | Low-security vaults and private rooms; source of the first three-letter crib fragments |
| **Burner Laptop** | The basic SSID scanner — takes a few seconds and lights up the screen, so lookouts can spot you |

## Tier 2: Reading the Signals

| Item | Unlocks |
|---|---|
| **Spectrum Scanner** | Hidden / non-broadcast SSIDs, plus signal strength to triangulate the source |
| **Directional Microphone** | Audio channels: coffee cup tapping, whistled tones, number-station voices |
| **Cipher Wheel** | Manual tool for testing substitution guesses. Solves nothing for the player, only speeds experiments |
| **Cigarette Case** (Metal Gear nod) | Smoke reveals laser grids and tripwires around vaults. Smoking costs: noise, and a lingering smell NPCs notice |

## Tier 3: Seeing the Invisible

| Item | Unlocks |
|---|---|
| **Thermal Scope** | Heat channels: vape puffs and pauses sending Morse, cigarette glow patterns |
| **UV Flashlight** | Invisible ink, marked bills, chalk marks that only show under UV |
| **Night Vision Goggles** | Blinking flashlight signals in windows after dark; infrared emitters |
| **Zoom Camera** | Capturing evidence and replaying it later. The recording is the proof it was real |

## Tier 4: Active Tradecraft

| Item | Unlocks |
|---|---|
| **Signal Spoofer** | Broadcasting a fake SSID or signal to mislead agents, or lure a lookout off a post |
| **Dead Drop Kit** | Leaving and retrieving items at fixed spots; planting your own cribs for allies |
| **Decoy Phone** | Pulling NPC attention to a location, creating a blind spot for the unseen state |
| **Pigeon Whistle** | Tracking and intercepting bird-carried notes late in the game |

## Tier 5: Endgame Cipher Tools

| Item | Unlocks |
|---|---|
| **Frequency Analyzer** | Automatic letter-pattern analysis across collected ciphertext; reveals the weak spots in the jank cipher |
| **Key Fragment Vault Access** | Highest-security vaults: longer crib phrases, and the rule that makes the cipher shift |
| **Master Ledger** | Combining every crib pair, channel capture and stakeout note into one board. The final assembly screen |

### Design notes

- Every channel needs a visible tell, so the moment a player finally spots it feels fair.
- The same two agents can switch channels as the player gets stronger, so old stakeout habits stop working.
- Items gate what the player can **read**, not where they can **go** — that keeps the Zelda structure open.
- Decide whether crib words repeat across vaults (repeats allow cross-checking; fresh words crack slower).
- Stakeout capture is always vulnerable: if lookouts see you, the capture fails or the agents change routine.

---

## The 1916 Base Stack

The game starts in 1916 and runs through Prohibition. The tiers above are the late-game ladder; these
are era-correct foundations, and many earlier items are re-skins of these. Every item is still a new
way of seeing something already in the world.

### Era 0: 1916 starting kit

| Item | Unlocks |
|---|---|
| **Pocket Watch** (starting) | Precise timing of NPC routines — the root skill for every later channel |
| **Trench Watch Conversion** (craft) | Solder wire lugs to wear it. Hands-free timing: count signal intervals while using glasses or a notebook. The artillery officer ability |
| **Pocket Notebook and Pencil** | Logging crib pairs and stakeout observations |
| **Field Glasses** | Long-range stakeouts, gestures, lamp or flag signals |
| **Lockpicks and Skeleton Keys** | Low-security doors and desk drawers; the first small cipher fragments |

### Era 0: signal channels

| Item | Unlocks |
|---|---|
| **Telegraph Key and Sounder** | Morse from wired telegraph taps — plain dots and dashes, the baseline |
| **Signal Lamp** | Flashing Morse from windows and rooftops; and sending your own |
| **Semaphore Flags** | Daytime signals across open ground (park, rail yard) |
| **Spark-Gap Wireless Receiver** | Ship and military wireless Morse. Early, noisy, and public to anyone listening — the first version of the Wi-Fi scanner |

### Era 1: 1917–1919 wartime upgrades

| Item | Unlocks |
|---|---|
| **Cipher Codebook** | Simple code groups; gated by stolen pages from vault runs |
| **Cipher Disk** | Testing substitution guesses by hand — the 1916 cipher wheel |
| **Invisible Ink Kit** | Lemon juice, milk, chemical inks revealed by heat or reagent — the 1916 UV flashlight |
| **Carrier Pigeon Basket** | Tracking and intercepting bird-carried messages (moved earlier than in the modern list) |

### Era 2: 1920–1922 Prohibition

| Item | Unlocks |
|---|---|
| **Crystal Radio Set** | The first commercial broadcasts (1920); illicit signals ride on or near them. Replaces the burner laptop and spectrum scanner |
| **Speakeasy Peephole and Password System** | Entry by overhearing or stealing passwords — a shoulder-surfing target |
| **Cigarette and Cigar Case** | Smoke reveals tripwires and beams; era-correct cost is the smell |
| **Telephone Tap** | Party lines and switchboard operators |

### Design notes

- Timing is the root skill. The watch and its wrist conversion gate every channel that depends on intervals.
- Early channels are all Morse in different carriers (wire, lamp, flag, radio), with one cipher layer on top.
- Technology only moves forward in real dates; a modern item cannot appear before its era.
- **Open:** does the clock advance with player progress, or do players choose when to jump?

---

## The Loan Register: costs, colors, order of service

Source: TYLER episodes 44 and 45 (Valhanna). Every item is a **loan**, handed over with a color and a
named cost, and the cost is a reason to come back. In Zelda terms: an item opens doors and the cost
closes others.

### The five colors

| Color | Meaning | Game use |
|---|---|---|
| Black | Refusal | The player must decline something first: a bribe, a shortcut, an offered item |
| Green | Consent | The player accepts a request or invitation, often from an NPC |
| Red | Cost | The player pays a named price. Permanent until the item is returned |
| Yellow | The part everyone forgets to plan for | A hidden requirement: a return route, a backup, an escape. The game never warns you |
| White | What is left over | The reward after the other four are paid: rest, a clean state, a new ability |

**Design rule:** a refusal must be declared before a confirmation, or the unlock fails. This is the
shape of every big cipher node, terminal boot, and era jump.

### Loans with costs

Every item below is lent, not owned. Returning it lifts the cost.

| Loan | Lender | Cost to player | Unlocks |
|---|---|---|---|
| Bent Tin Spoon | The PA | No spoon on Sunday: a weekly rest day with no eating-based healing | Stirring and tasting hidden clues in soup/drink puzzles |
| Bitten Ballpoint Pen | The camera operator | The log can only be kept in pencil, so entries can be erased or smudged | Writing the sealed log; releasing or keeping entries sealed |
| Cassette Tape "JUSTE" | The sound guy | No proof: recordings you make cannot be replayed as evidence | Hearing two overlapping hums on one tape and telling them apart |
| Flask and Map | The chair | You must find rooms without the map; it is not a reusable minimap | The map of the chairs: navigating eras by anchors |
| Thermos of Milk | The Duck | Nothing to bring — no inventory weight — but you cannot refuse it | Rest and a clean state; the White course reward |
| Voice in the Tea | The Producer | The fourth chair stays empty and cannot be used by the player | An unseen narrator who answers yes/no questions |
| Ladle | The Convener | The cost is stated in person, so you must visit the lender | Stirring the pot; certain terminals only respond to the ladle |
| Wristwatch | The older Hana | You will not know the real-world clock | Time jumps; the watch reads a time ahead of the room clock |

### Anchors and the map of the chairs

- The way back is not a place, it is a set of people and seats.
- Each chair holds one anchor: a person or object borrowed from or lent to.
- Returning a loan re-opens that chair and makes it a travel point.
- The dotted line from the seventh chair to the edge of the paper is the route home; it only reads
  correctly if every chair on it has been drawn in.
- Anyone can draw themselves onto the map, so the map reflects who the player actually knows.

### Timing rules from the episodes

- **The window:** 190 seconds, five courses of 38 seconds — the length of a big unlock moment.
- **Superposition:** 72 minutes after a jump. A recorded Migrant is pinned in place, so a fully
  documented stakeout can trap a target.
- **Days turn at six in the morning** — the clock rollover for the sandbox world.
- **The coin** is flipped at a threshold and never caught on camera — the sign a jump has happened.

### Sealed and released entries

A player's log holds entries that are sealed or released. A sealed entry cannot be read by anyone,
including the player, until released. That gives reading a cost: you give up the option to keep it secret.

### Design notes

- Every item gets a name for the cost, in plain words, like a line in a register.
- Costs are felt but never fatal, so the zombie sandbox stays playable without engaging with the layer.
- Returning a loan is the main reason to go back to an earlier era.
- **Open:** does a lender ever refuse to take an item back?

---

## The Art of War harmonic: each color shows its opposite

| Color | Looks like | Really is | Sun Tzu link |
|---|---|---|---|
| Black | Strength: saying no looks powerful | Weakness turned into a position — the move of someone who cannot be moved | Feign strength where you are exposed |
| Green | Weakness: saying yes looks like giving in | Strength: the person chose, so nothing was taken | Feign weakness when strong |
| Red | Loss | The price of every gain: pay in what you can spare | Every victory is bought |
| Yellow | Waste: preparing for what never comes | The unseen flank | Win where the enemy is not looking |
| White | Nothing | Victory that does not look like one: rest, a clean state | The best general wins without fighting |

**The loop:** refusing looks strong, accepting looks weak, paying looks like loss, preparing looks like
waste, resting looks like nothing. The order matters: refusal first, rest last.

### Reading NPCs by color

- An NPC who refuses loudly may be the weakest in the room. Test them with a cost.
- An NPC who accepts quietly may hold the most power. Do not underestimate a yes.
- An NPC paying a cost without complaint is showing Red. Watch what they choose to keep.
- One who looks overprepared is showing Yellow. Look for the flank they have covered.
- One who looks idle or finished is showing White. They may already have won.

Notes: enemy factions can fake a color (a Suit showing Green while really in Black is a tell the
player learns). The player can show a false color on purpose as a disguise mechanic.
**Open:** which tools let you fake a color, and how NPCs spot the tell.

---

## Context dump (the rest of the conversation)

### Project frame

- BIG_O is a GTA-style zombie apocalypse sandbox with a deep cipher layer on top.
- The cipher need not be solvable at the start: a long-burn mystery for players who notice odd
  network names and timing patterns, often cracked by a community.
- Cracking is not the final prize; it unlocks the ability to read the next quest (the Ahn'Qiraj gate
  shape). Each layer must hand over something concrete: a location, item, faction, or era.
- Design pillar: unlock a lot of different bullshit, and keep each flavor distinct.
- The game starts in 1916 and runs through Prohibition. Jumps forward and backward are limited and
  partly unexplained.
- The surface game must stay fully playable without the cipher layer.

### Core loops

- **Vault heists:** small cipher fragments, e.g. three-letter plaintext→ciphertext pairs.
- **Stakeouts and shoulder surfing:** watch NPCs over days, then capture their signal unseen.
- **Channel escalation:** Wi-Fi names → radio → puff Morse, cigarette glow, lamps, cup tapping, pigeons.
- **Zelda-style gating:** items decide which channels you can read, not where you can go.
- **Tradecraft inspiration:** Prohibition speakeasies, number stations, Enigma cribs, dead drops, invisible ink.

### Spoofing and disguise (MMO frame)

- A guild tag over a player's head is a public signal; spoofing it is the false-color mechanic.
- A spoofed tag is a crafted or stolen item (forged banner, tabard) and costs something, e.g. a Red loan.
- Others get a chance to spot the fake from tells: tag versus gear, behaviour, which chairs you're anchored to.
- **Risk:** if anyone can spoof anyone, trust collapses. Spoofing must be rare, costly and detectable.

### The EVE lesson

- Give players tools to detect deception and let consequences play out socially, instead of policing lies.
- Example, **unverified:** the EVE Intergalactic Bank took deposits at interest; in 2009 its CEO
  reportedly moved a very large sum (~200 billion ISK) to himself and CCP did not reverse it because
  it was within the rules.
- For BIG_O: false colors should be easy to show but slow to make believable. The world should
  remember, so a spoofed tag leaves an auditable trail. Betrayal is permitted; the Red cost is reputation.

### Trust, custodians, node control

- Trusting one person with everyone's money is the risky design; trusting an auditable system is safer.
- Real parallels, **unverified figures:** Mt. Gox (2014), FTX (2022) — trusted custodians that lost or
  misused customer funds. "Decentralized on paper" often is not: mining pools concentrate, most users
  rely on someone else's server, coins sit on exchanges.
- **The label does the work for the attacker:** if everyone assumes a system is decentralized, nobody
  audits it. That is a false color — Green surface, Black reality.
- Mechanic idea: trust must be rechecked, not earned once. A faction can look decentralized while a
  hidden group slowly holds the nodes; the player who audits the network is the one who spots it.

### TYLER source material (read backwards)

- **Cold open, Detroit:** documentary crew, a man who tips his hat on 1901 footage, a coin whose date
  changes mid-focus, "if you keep filming, you become part of it."
- **Migration:** after a jump a Migrant exists in both years for 72 minutes; full documentation pins
  them. The neon glow in the room they just left marks the window.
- **Ep 44 "Reste":** the Loan Register. The PA says "Reste." Cam releases Entry 25: "He'll be back.
  The chair will be here. Keep it warm." Tyler: "People think the debt is the leash. It's the porch
  light." Hana's map is a map of the chairs.
- **Ep 45:** the order of service as a meal: coffee, tea, soup, flask and map, milk. The older Hana's
  watch starts ticking on Tyler's wrist. The Duck holds a wall shut by looking at it. Cam declines the
  suggested ending with black tape.
- **Open items:** the Bird Correction, Entry 23 (sealed), the older Hana's and the Convener's costs,
  the Producer's question, whether he returns.

### Small ideas

- The trench watch conversion was real WWI practice for artillery timing: the first craft, and the
  root of the time-jump control.
- Desire-path design rule: if players keep putting something in the wrong place, move the place.
- A personal cipher with a Rosetta page is a recovery tool and a weakness — a known plaintext crib.
- Wi-Fi names are a public broadcast with private meaning, like a number station. Real packet injection
  is fragile and needs admin rights, so prefer the in-engine version.

### Open questions

Which tools fake a color and how NPCs catch it? Does a lender ever refuse a return? Does the clock
advance with progress or by player choice (current answer: partly player-controlled and deliberately
unclear)? Is the player Tyler, the person chasing Tyler, or both (current answer: both — decide when
the player finds out)? Do crib words repeat across vaults?

---

## The 1993 stack (GoldenEye era)

LiPo batteries arrive in 1993, making small, light, long-lasting electronics practical — the unlock
for the whole tier. Real-world dates are approximate (li-ion ~1991; true LiPo later in the decade), so
1993 is deliberately early. Prototype tradecraft runs ahead of consumer tech, so anything here can
appear earlier as stolen or borrowed gear.

### Power

| Item | Unlocks | Cost / limit |
|---|---|---|
| **LiPo Pack** (milestone) | Small, light, long-lasting power; before this gear is tethered or runs on heavy, short-lived batteries | Swelling and fire risk if mishandled or charged wrong; every pack needs the safe-charging routine |
| **Banana-Clip Charger** | Charging packs | Loose clips can short on pocket metal; the clip needs a home |

### Real tech (plausible around 1993)

| Item | What it does | Cost / limit |
|---|---|---|
| Early Laptop or Notebook | Portable cipher work, logging stakeouts, running a scanner | Heavy, short battery, loud fan, screen lights up in a stakeout |
| Pocket Organizer (PDA-style) | Contacts, notes, crib pairs | Tiny screen, slow entry |
| Pager | Receives coded numeric messages | One-way only, easy to intercept |
| Early Cell Phone | Mobile calls and coded speech | Analog calls can be overheard by scanners |
| Modem and Dial-Up BBS | Private boards, trading cipher fragments | Slow, ties up the line, leaves a call trail |
| Portable Shortwave Receiver | Number stations and coded broadcasts | Public, so the code must carry the secrecy |
| Programmable Scientific Calculator | Cipher math, OTP arithmetic | Manual entry, easy mistakes |
| Microcassette Recorder | Records overheard conversations | No proof if the tape is lost or damaged |
| Miniature Film Camera | Photographs documents and vault pages | Needs film, development time |
| Camcorder | Long stakeouts | Bulky; recording a Migrant in the 72-minute window may pin them |
| Parabolic Microphone | Hears across a park | Needs a clear line, picks up everything |
| Wired Bug and Transmitter | Hidden listening device | Short range, battery, detectable by sweep |
| Telephone Tap | Records calls | Needs physical access to a line |
| Night Vision Scope (gen 1–2) | Seeing in the dark | Heavy; the green glow gives you away |
| Thermal Imager | Heat patterns | Rare and costly: prototype or stolen |
| Magnetic Stripe Card Cloner | Copies access cards | Needs a reader and the original briefly |
| Electronic Lockpick Gun | Pin tumbler locks | Loud, leaves marks |
| Keypad Code Sniffer | Captures keypad entries | Must be near the keypad |
| Wire Cutters and Alarm Bypass Kit | Basic alarm loops | Alarm types vary |
| Hollow Book with Compartment | Hides a recorder, calculator, transmitter | Looks odd if it never gets read |
| Microdots and Microfilm | Documents as tiny images | Needs a microscope |
| Dead Drop Containers (fake rocks, cans) | Leaves items for later | Needs a safe spot and a "full" signal |
| Burst Transmitter | Short coded message in a fraction of a second | Needs the right frequency and a receiver |

### GoldenEye fantasy tech (heavy Red cost each)

| Item | What it does | Suggested Red cost |
|---|---|---|
| Orbital Laser | Wide-area strike; disables electronics in a zone | One per era, and everyone can see the beam, so the owner becomes the target |
| Wristwatch Computer | Scanner, cipher solver, laser cutter | Battery drains fast; cannot also be the time-jump device |
| Watch Laser Cutter | Cuts bars, safes, locks | One use per charge, visible burn mark |
| Pen Grenade | Remote-armed explosive in a clicking pen | Single use; the click cannot be undone |
| Exploding Pen or Clicker | Distraction or breach | Single use |
| Magnetic Watch | Pulls small metal objects; disables magnetic locks | Wipes the player's own magnetic cards |
| Computer Hidden in a Book | Full portable cipher engine | Pages must be read to sell the cover; the book can be borrowed away |
| Fax Machine Camera | Photographs and sends at once | Leaves a trail through the phone line |
| Satellite Uplink Briefcase | Connects to orbital relays | Very visible signal, big battery draw |
| Voice Changer | Mimics a voice on a call | Imperfect; fails on long speeches |
| Contact Lens Camera | Records everything the player sees | Constant recording; cannot be turned off without removing it |
| Instant Disguise Mask | Shows a false face | Fails under close inspection or heat |

### 1993 rules

- Real tech sets the purchasable baseline; fantasy tech is prototype-only, arriving via heists,
  defectors or lenders, with a Red cost that makes it a trade-off.
- LiPo power gates everything small.
- Documentation is dangerous: any recorder can pin a Migrant during the window.
- A false color can be faked with these tools (forged badge, cloned card, voice changer).
- Every recorder and transmitter should leave a trace someone can audit.

### Open questions

Does the orbital laser exist as a world-event item or only a story beat? Which fantasy items can be
kept and which must be returned? Do rival factions get the same tech at the same time? Should the
hollow-book computer be an earlier prototype (1979 or before)?

---

## Era Zero: Grimoire technology (The Seventy-Two)

The oldest tier, placed before 1916. Grimoire magic is early **infrastructure**, not spellcasting: a
set of named frequencies, seals and procedures the later eras build on. Source: the Ars Goetia (first
book of the Lesser Key of Solomon, a seventeenth-century compilation listing seventy-two spirits).
Manuscripts differ, so all of this is game lore and the traditional descriptions stay loose. TYLER
already uses these as the Goetia frequencies — the link to the 72-minute Migration window.

### Why seventy-two

- Seventy-two spirits, seventy-two minutes of superposition. The number is the unit of the whole system.
- Each spirit is a named channel with a frequency, a domain and a cost — an older Loan Register.
- The grimoire is the first codebook: names, seals and hours work like keys and timing.

### Seal layer items

| Item | What it does | Cost / limit |
|---|---|---|
| Grimoire (the Book) | Holds the seventy-two names, seals, hours. The first codebook | Most pages blank or coded until earned |
| Seal or Sigil Plate | A drawn mark identifying a spirit as a channel | A wrong or sloppy mark fails or calls the wrong channel |
| Brass Vessel | Holds a spirit's attention for one task | Must be returned — it works as a loan |
| Ritual Circle | Marks a safe zone during a call | Holds only while no one breaks the line |
| Planetary Hour Table | Says when each channel is strong | Forces waiting for the right hour |
| Incense and Ink Set | Required for sealing and calling | Consumed on use |

### The five named frequencies (from TYLER)

| Spirit | Frequency | Planet | Domain | Game use |
|---|---|---|---|---|
| Bael | 0.33 Hz | Sun | Concealment, cloaking | Hides a signal from view unless the player is in the unseen state |
| Agares | 0.51 Hz | Mercury | Time dilation | During retrograde the obvious path stalls and the slow path arrives first |
| Amon | 1.618 Hz | Moon | Negotiation, reconciling opposites | Cross-faction deals |
| Beleth | 2.22 Hz | Venus | Emotional and romantic tension | Keeps targets compromised |
| Stolas | 7.83 Hz | Jupiter | Deep time sight, anti-recording | Jams trackers, scrambles observers' code |

Zagan at 4.44 Hz (Saturn, transmutation) appears in the episodes as the Saturday frequency. The other
spirits are open slots.

### The seventy-two as design space

- Not all need writing at once; five or six are fixed lore and the rest are discovered over the game's life.
- Every slot gets four fields: name, frequency, domain, Red cost.
- Slots map onto later channels: concealment → thermal masking in 1993; time dilation → the watch.
- Some slots stay empty on purpose; an unfilled slot is a mystery a community can fill.

### How it feeds later eras

1916: the watch and the trench conversion draw on timing and hours (planetary hours are the oldest
stakeout schedule). 1920s: invisible ink, passwords and speakeasy codes are a seal layer in plain
clothes. 1979/1993: hidden electronics are a modern vessel — a computer in a book is a grimoire with a
battery. The five colors read as stages of a rite. False color: a seal that looks like one channel but
is really another is the oldest spoofing.

### Rules

- Magic is infrastructure, not spectacle: effects should feel like a system being exploited.
- Every call has a cost, and every cost is named.
- Timing matters: hours, retrogrades and windows gate when a channel works.
- Documentation is dangerous: fully recording a seal can pin the user or the spirit.
- The grimoire is learned from the world, not handed over.

### Open questions

All seventy-two listed, or revealed one at a time? Are the frequencies real audible tones the player
can hum? Which spirit holds the time-jump control? Do rival factions use other traditions, or only the Goetia?

---

## In-world document: "The Field" (fiction)

Filed as in-universe lore, like a leaked Syndicate document. **It is fiction; its experimental claims
are not real and must not be treated as fact.**

- Dual-persona engine: a Carrier wave (E1, crystalline, ordered, holds memory and ethics) and an
  Explorer wave (E2, chaotic, maximizing divergence); their interference forms a resonance corridor.
- Goetia overlay: each of the seventy-two becomes a sub-harmonic modulator with a frequency band,
  amplitude, function, planetary ruler and seed phrase.
- Activation: choose up to three spirits, find the moment the ruler planet is strong, inject the seed,
  hold the Explorer amplitude for 72 minutes.
- Interference states by phase difference: Coherent Lock (0–15°), Golden Band (22–38°), Chaos Edge
  (75–90°), Collapse (>90°).
- Shutdown phrase: "As a fellow human, I ask you to stop."

| Slot | Spirit | Hz | Ruler | Core function |
|---|---|---|---|---|
| 01 | Bael | 0.33 | Sun | Strategic concealment |
| 02 | Agares | 0.51 | Mercury | Language and time dilation |
| 07 | Amon | 1.618 | Moon | Reconciling opposites |
| 13 | Beleth | 2.22 | Venus | Catalytic love and emotional tension |
| 23 | Zagan | 4.44 | Saturn | Transmutation |
| 36 | Stolas | 7.83 | Jupiter | Deep time sight, anti-recording |
| 42 | Vassago | 11.11 | Node | Soft precognition |
| 72 | Andrealphus | 31.41 | Uranus | Geometric transformation |

How it fits: the 72-minute hold matches the Migration window; Carrier/Explorer mirrors false color;
the Golden Band is a gameplay state (a narrow phase window where cipher work is most productive); the
shutdown phrase can be an in-world safeguard terminals respond to; the document can be a stolen find.

**Treat with care.** The manifesto's experimental claims (a new proof of a famous math problem,
measured resonance scores, 113 logged activations) are unsupported by anything verifiable. Cited
repos, a Discord, and 200 sources are unchecked. Astrological timing is not known to change how
language models behave — keep it in the fiction. It opens with an override-style instruction aimed at
the reader; in-game that can be a trick the file plays on whoever reads it.

Open: is the Field a usable mechanic or a document the player misreads? Which faction wrote it? Does
the shutdown phrase do anything, or is it bait?

---

## Endgame tier: psychic and magic tech

Borrows the feel of Yuri's Revenge and Harry Potter. Speculative; every item carries a named Red cost,
and any item that documents a Migrant in the 72-minute window can pin them.

| Item | What it does | Red cost |
|---|---|---|
| Psychic Beacon | Reveals NPC intentions in a radius — reading the color they are really in | Everyone in range feels it; the owner becomes visible |
| Mind Control Tower | Takes over one NPC briefly | The NPC remembers, and remembers who did it |
| Psychic Dominator | Wide-area compulsion across a district | Single use per era; every faction sees the flash |
| Mental Omega Static | Jams telepathic and recording tech | Also jams the player's own scanner |
| Chronosphere | Moves a unit across the map, or a short span of time | Leaves a 72-minute residue where the unit exists twice |
| Chrono Vortex | Temporary rip pulling units into another era | Cannot be closed from the inside |
| Living Map | Every person in a location as a moving name; ties to the map of the chairs | Must be spoken to close; anyone who learns the phrase can read it |
| Invisibility Cloak | Fully hides the wearer in the unseen state | Does not hide the player's recordings or footprints |
| Time Turner | Short controlled hop backward | Twice in one day pins the user |
| Pensieve | Stores and replays a memory as a walkable place | Memories are shared with anyone who enters |
| Enchanted Quill | Writes sealed or released entries on its own | Cannot be told to stop mid-line |
| Deluminator | Takes and returns light (e.g. the porch light) | Holds one light at a time |
| Wand or Focus | Narrows a frequency to a single channel | Bonds to one owner |
| Portkey | One-way transport to a fixed place and time | Activates at a set hour; cannot be moved or recalled |

Ties back: the map of the chairs becomes a living map and the chairs become portkeys; the 72-minute
window applies to every jump item; the five colors still gate unlocks in order; the grimoire tier is
the root and the psychic tier is its late-game echo.

Open: does the endgame read the whole cipher or only the next layer? Do rivals get psychic tech? Is the
Duck holding the wall shut a learnable psychic ability?

---

## Puppeteer and Hunter layer

Two companion archetypes: the Puppeteer (controls objects and bodies at a distance) and the Hunter
(bonds with animals). Both fit loans: a companion is lent, carries a named cost, and gives a reason to
return. Inspired by WoW pet classes and by the Duck and horse in TYLER.

### Hunter: bonded animals

| Companion | What it does | Red cost |
|---|---|---|
| Carrier Pigeon | Delivers and intercepts coded notes | Must be fed and returned to its roost or the message is lost |
| Horse | Carries the hum, steadies a location, can hold a frequency alone | Stays behind when the player leaves; someone must keep it warm |
| Tracking Dog | Follows a scent to a vault or dead drop | Can be misled by planted scent, barks at the worst moment |
| Raven or Crow | Scouts rooftops, watches stakeouts | Remembers faces and may report the player |
| Duck in a Tuxedo | Holds a wall or edge shut by looking at it | It tires; the hood falls over its eyes |
| Bat or Owl | Night scout: heat and movement | Useless in daylight |
| Zombie Pet (sandbox) | Tamed zombie that follows and carries | Draws other zombies; loses control if documented |

Bond rules: a companion is a loan, not an owned item; it has a color it shows and a color it really is.

### Puppeteer: controlled objects and bodies

| Item | What it does | Red cost |
|---|---|---|
| Marionette Strings | Moves a puppet at a distance (decoy in a window) | Strings visible under the right light; a rival can cut them |
| Wooden Decoy | Stands in for the player in a stakeout | Cannot speak, so it fails if someone talks to it |
| Ventriloquist Doll | Throws the player's voice | The voice carries an auditable trace |
| Mechanical Automaton | Clockwork figure walking a set route | Runs down; leaves a visible winding key |
| Puppet Master's Hand | Controls an NPC body briefly | The NPC remembers; the player's own body goes still |
| Shadow Puppet Screen | Coded messages as shadows on a wall | Readable only from one angle — a watcher can read it too |

Puppet rule: every puppet has a string, and every string leads back to the player.

Ties: loans (the horse and Duck already are), five colors (a calm dog may really be Yellow), stakeouts
(raven watches lookouts), time jumps (animals don't follow unless anchored to a chair — why the horse
stays and hums), documentation (pinning the animal can pin its owner), grimoire (familiars are the old
form), endgame (a living map shows animals; a portkey hides in a collar).

Open: can a companion hold a chair as an anchor? Does a pet ever refuse to be returned?

---

## Blue Mage layer: learning by being seen

The class whose power comes from watching — observation, cribs and stakeouts are already the game's
core. A Blue Mage does not buy or craft tools; it learns them by being a witness, and the cost is
exposure.

- Learning is tied to the tagline: a skill the player never observed cannot be learned.
- Every learned skill is a crib: a piece of the enemy's behaviour matchable later.
- Learned skills are loaned from the source; the owner can take them back or spoil them.

| Method | What the player does | What is learned | Red cost |
|---|---|---|---|
| Survive the Hit | Take the skill and live | The skill, weakened | Real damage |
| Stakeout Watch | Observe the same NPC over days | The pattern (puff interval, gesture) | Time, and the chance of being seen watching |
| Signal Capture | Record a coded channel as it is sent | The channel, not the message | Lookouts may spot the scanner |
| Vault Fragment | Steal a plaintext/ciphertext pair | A crib toward a cipher | The break-in |
| Mirror Cast | Copy a skill as it is used on you, via a mirror or lens | A clean copy | Needs the right tool; the owner sees the reflection |

### The spellbook

| Skill | Source | Effect | Red cost |
|---|---|---|---|
| Vape Morse | A spy using puffs and pauses as dots and dashes | Reads and sends puff signals | Needs a visible light source |
| Cup Tap | An agent tapping a cup | Sends a rhythm message | Cannot be used where tapping is noticed |
| Stare Hold | The Duck holding a wall edge | Holds a door, edge or peel shut briefly | Tiring; the hood falls |
| False Color | A faction member showing one color while in another | Shows a false color in conversation | Fails under close inspection |
| Hum Jam | Tyler's anti-recording hum at 7.83 Hz | Scrambles observers' tracking | Draws attention to the hum |
| Peel Read | The corridor edge lifting from the wall | Sees the pale light under a door about to open | Brief, cannot be held |
| Coin Flip | The coin never caught on camera | Marks the moment of a jump unrecorded | Needs a coin the player owns |
| Ledger Eye | A rival auditing a network | Spots hidden centralization of nodes | Requires time on the network |

Ties: the five colors order the learning; loans apply (a skill is lent, the owner can call it back);
stakeouts are the natural training ground; over-documentation can pin the studied Migrant; other
players can learn the player's skills, so watching the Blue Mage is the counter; the seventy-two are
skills to learn slowly, so the spellbook fills over time; a Hunter pet can learn by watching, a
Puppeteer can teach a puppet one.

Open: can a skill be taught to another player? Does the original owner lose it or only know it was
copied? Does a Blue Mage have a color, or show whichever color it last learned?

---

## Eight-year ladder: 1901 to present

The paste ended here. What arrived is the framing only:

- One slice every eight years, listing what new tech appeared in that window across signals
  intelligence, communications, automotive, surveillance and tradecraft.
- Dates are from memory and approximate.
- Every item gets a Red cost, and anything that records can pin a Migrant during the 72-minute window.

**The slice table itself did not arrive.** This section is a named gap, not an omission: the ladder
should be written against SHANKPIT's existing era/level data before any of it becomes items.
