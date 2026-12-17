# Tutorial 1: zombies hear gunshots

Quest `bigo.100.zombies-hear-gunshots` · feature · 100 points · about 30 lines of C · 20 to 40 minutes

You'll add one behavior to BIG_O's zombie brain and wire it all the way through: the simulation, the event bus,
a test, and the running game. By the end you'll know the shape every zombie behavior in this engine follows.

**The behavior:** right now a zombie only reacts to what it sees, so you can fire a rifle behind one and it
keeps shambling. After this tutorial, any player who shoots is heard by every zombie within 150 units, seen or
not. Hearing agitates the zombie, and the brain announces it on REFLUX so quests, mods and the HUD can react.

> This walkthrough was checked on 2026-12-17: the exact code below was applied, `make test-quest-zombies-hear`
> and the existing `make test-witness-ai-zombies` both passed, and the change was then removed again so the
> quest stays open for you.

## 0. Before you start

```bash
BIG_O/scripts/dev doctor          # everything "ok"? if not: BIG_O/scripts/dev setup
BIG_O/scripts/dev build
cd SHANKPIT
make test-quest-zombies-hear      # fails today. That's the point.
```

You should see:

```
FAIL: a calm zombie 60 units away hears the hero shooting (REFLUX 3220 a=1 b=0)
ok:   a zombie 400 units away hears nothing
ok:   nobody hears a player who is not shooting
```

That test is `packages/simulation/zombies_hear_quest_test.c`. Read it first: it's the spec. Read the quest too:
`bin/devquest show bigo.100.zombies-hear-gunshots`.

## 1. Learn the pattern from the pheromone pod

The pheromone pod (quest `bigo.35`) is a finished behavior with the same shape as yours. Open
`packages/simulation/witness_ai.c` and find `witness_ai_pheromone_step`. It:

1. loops over `g_zombies[]` (every live zombie brain),
2. measures the distance from something (where the canister landed) to the zombie's body in `s->players[]`,
3. calls `zombie_get_agitated(&z->zstate, now_ms)` when the zombie is close enough, and
4. is called once per tick from `witness_ai_tick`.

The pieces you'll touch:

| piece | where | what it is |
|---|---|---|
| zombie brains | `g_zombies[]` in `witness_ai.c` | one `WitnessAiZombie` per zombie: its mood state, its body's `player_id` |
| bodies | `s->players[]` (`PlayerState`, `packages/common/protocol.h`) | position, `state`, and `is_shooting` (> 0 while a gun is firing) |
| the stimulus | `zombie_get_agitated()` in `zombie_values.c` | wakes a calm zombie and pushes a hunting one into a frenzy |
| the event bus | `reflux_dispatch()` / `packages/reflux/reflux_runtime.h` | the id is already reserved: `REFLUX_ACTION_ZOMBIE_HEARD_NOISE` (3220) |

## 2. Two tuning constants

In `packages/simulation/witness_ai.h`, below `WITNESS_AI_ZOMBIE_MELEE_RANGE`:

```c
/* Tutorial 1: how far a gunshot carries, and how long a zombie that heard one ignores the next. */
#define WITNESS_AI_ZOMBIE_HEARING_RADIUS 150.0f
#define WITNESS_AI_ZOMBIE_HEARING_COOLDOWN_MS 3000u
```

You need the cooldown because `is_shooting` stays above zero for several ticks per shot. Without it a single
burst would agitate the same zombie and flood REFLUX dozens of times a second.

## 3. Somewhere to remember the cooldown

In `witness_ai.c`, directly under `static WitnessAiZombie g_zombies[WITNESS_AI_MAX_ZOMBIES];` (near line 140):

```c
static unsigned int g_heard_until_ms[WITNESS_AI_MAX_ZOMBIES]; /* Tutorial 1: hearing cooldown per zombie */
```

It has to live up there. `witness_ai_reset` comes earlier in the file than the function you're about to write,
and it needs to see this array. If you put it next to your function, the compiler will tell you
`'g_heard_until_ms' undeclared`, which is exactly what happened the first time this tutorial was tested.

Clear it when the world resets. First line of `witness_ai_reset`:

```c
    memset(g_heard_until_ms, 0, sizeof g_heard_until_ms);
```

## 4. The behavior

Above `void witness_ai_tick(ServerState *s, unsigned int now_ms) {`:

```c
/* Tutorial 1 (quest bigo.100): zombies hear gunshots. Any player who is shooting is heard by every zombie inside
   WITNESS_AI_ZOMBIE_HEARING_RADIUS, seen or not. Hearing agitates it (the same stimulus a pheromone landing is),
   and the brain says so on REFLUX so quests, mods and the HUD can react. */
static void witness_ai_hear_gunfire(ServerState *s, unsigned int now_ms) {
    for (int pid = 0; pid < MAX_CLIENTS; pid++) {
        const PlayerState *p = &s->players[pid];
        if (!p->active || p->state == STATE_DEAD || p->is_shooting <= 0) continue;
        if (witness_ai_role_for_player(pid) == WITNESS_AI_ROLE_ZOMBIE) continue; /* zombies do not shoot */
        for (int zi = 0; zi < WITNESS_AI_MAX_ZOMBIES; zi++) {
            WitnessAiZombie *z = &g_zombies[zi];
            if (!z->active || now_ms < g_heard_until_ms[zi]) continue;
            const PlayerState *zp = &s->players[z->player_id];
            if (zp->state == STATE_DEAD) continue;
            float dx = p->x - zp->x, dz = p->z - zp->z, d2 = dx * dx + dz * dz;
            if (d2 > WITNESS_AI_ZOMBIE_HEARING_RADIUS * WITNESS_AI_ZOMBIE_HEARING_RADIUS) continue;
            zombie_get_agitated(&z->zstate, now_ms);
            g_heard_until_ms[zi] = now_ms + WITNESS_AI_ZOMBIE_HEARING_COOLDOWN_MS;
            reflux_dispatch(REFLUX_ACTION_ZOMBIE_HEARD_NOISE, z->player_id, pid, (int)sqrtf(d2));
        }
    }
}
```

Things worth noticing:

- It loops over **every** player, not slot 0. Multiplayer-first: on a server, anyone's gunshot counts. (Some
  older code in this file still assumes slot 0 is "the hero". Don't copy that.)
- Distance is compared squared (`d2`) so the hot loop has no square root. `sqrtf` runs only for the event payload.
- The REFLUX payload follows the convention written next to the id in `reflux_runtime.h`: a = zombie,
  b = shooter, c = distance.

## 5. Call it every tick

In `witness_ai_tick`, right after the pheromone step:

```c
    witness_ai_pheromone_step(s, now_ms);
    witness_ai_hear_gunfire(s, now_ms);
```

## 6. Prove it

```bash
make test-quest-zombies-hear      # your spec: all three ok
make test-witness-ai-zombies      # the existing zombie suite: still ALL PASS
bin/devquest check bigo.100.zombies-hear-gunshots
```

`devquest check` runs the quest's `check:` command. When it passes, the completion is recorded with your name,
your git commit and the points, and it shows on `bin/devquest board`.

## 7. See it in the game

```bash
BIG_O/scripts/dev build && BIG_O/scripts/dev run
```

Shift+M to put BRAWLPIT away, find a zombie, turn your back to it and fire. It wakes, and since the engine
dispatches 3220, the quest completes itself in-game too: watch for the green toast.

Headless, the way an agent checks it, is step 6: the quest's `check:` is the proof. The autopilot
(`SHANKPIT_AUTOPILOT`) can press keys but can't hold a mouse button yet, so firing from a script is still an
open platform quest.

## 8. Where to go next

- **Make heard zombies walk to the sound.** Agitation wakes them, but they still navigate by sight. Copy how
  `witness_ai_pheromone_step` stores a marker and steers zombies toward it, and drop a short-lived marker at
  the shooter's position. Publish it as your own quest first: `bin/devquest new bigo.101.follow-the-sound`.
- **Silenced weapons.** Scale the radius by weapon (`p->current_weapon`), and move the numbers into PARENA
  (`PARENA/stdlib/shankpit/`) so mods can retune them. That's how the pheromone radius is done
  (`zombies_pheromone_rules.c` is generated from PARENA; never edit generated files by hand).
- **The bug quest** `bigo.110`: zombies lose their appetite when they see you. Same file family,
  `zombie_values.c`.
