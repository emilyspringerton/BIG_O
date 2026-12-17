# Developing BIG_O

BIG_O is played in SHANKPIT's zombie sandbox: the world, the zombies, the lab and the phone all run on the
SHANKPIT engine. So BIG_O development happens in the **SHANKPIT** checkout next to this one, and the commands
below drive it from here.

This page gets you from a fresh machine to changing zombie behavior and seeing it in the game. It takes about
15 minutes, mostly downloads.

## 1. Set up

You need Ubuntu or Debian (24.04 is tested), git, and SSH access to the GitHub repos.

```bash
mkdir -p ~/MONOREPO && cd ~/MONOREPO
git clone git@github.com:emilyspringerton/BIG_O.git
BIG_O/scripts/dev setup        # installs what's missing and clones SHANKPIT + PARENA beside BIG_O
BIG_O/scripts/dev doctor       # every line should say ok (optional ones are fine)
```

`setup` uses `apt-get install` if you have sudo. Without sudo, it unpacks the same packages into
`~/.local/opt/sysdev` and adds one line to your `~/.bashrc`. Nothing else on the machine changes, and running
it again is safe.

Want to edit mods and watch them reload inside the running game? Add `--mods` (installs LLVM 18, about 150 MB):
`BIG_O/scripts/dev setup --mods`.

## 2. Build and play

```bash
BIG_O/scripts/dev build        # first build takes ~2 minutes; after that only what you changed rebuilds
BIG_O/scripts/dev run
```

`run` starts the game with `--dev`. The first thing the game does is **spin up a development server**: the
zombie sandbox on UDP port 6971, logging to `SHANKPIT/var/dev/server.log`. A banner at the bottom of the screen
says so while it starts and once it's ready. Other people and agents can join it with
`SHANKPIT/bin/shank_lobby --host <your-ip> --port 6971`. When you quit the game, the server stops too. If one is
already running, it's reused. (On Windows, `--dev` can't start the server yet; run `shank_server --zombies` yourself.)

The game boots with BRAWLPIT (an arcade game) in front of the world. **Shift+M** puts it away. **J** opens
the quest log.

## 3. Learn the engine by playing the quests

The quest log (**J**) is the documentation. Each quest teaches one real thing, and it completes only when the
engine sees you do it:

| quest | you learn |
|---|---|
| Put the arcade away | the world is layers; other games open in front of the sandbox |
| Open your quest log | quests, and REFLUX, the event bus everything talks through |
| Wake a zombie | where zombie brains live, and how mood works |
| Command a zombie with a pheromone pod | the input → sim → brain → event → HUD pattern |
| Run code inside the game | the Orb: write a script in-game, watch the world change |
| Publish a quest | quests are files; save one and it appears in the running game |
| Change a mod while it's running | mods rebuild and hot-swap while you play |
| **Tutorial 1: zombies hear gunshots** | your first real feature, start to finish ([walkthrough](docs/tutorials/01_ZOMBIES_HEAR_GUNSHOTS.md)) |
| Bug: zombies lose their appetite | fix a real bug that has a failing test waiting for you |

The same list from the terminal: `BIG_O/scripts/dev quests list`, then `quests next` for the one to do now.

## 4. The feedback loop

```bash
BIG_O/scripts/dev watch
```

Leave this running in a terminal. Every time you save a `.c`, `.h`, `.prn` or `.quest` file, it rebuilds what
changed (a one-file change takes about a second to compile) and runs the fast tests (the quest engine, the
zombie brain and the zombie ecology: a few seconds). The full zombie AI simulation takes about 40 seconds, so
run it with `scripts/dev test` before you commit. Then restart the game, or for mods, don't: they hot-swap.

The other commands:

| command | what it does |
|---|---|
| `scripts/dev test` | every suite once, including the ~40 s zombie AI sim (`--fast` skips it) |
| `scripts/dev shot [out.png] [steps]` | boots the game headless, runs scripted key presses, saves a screenshot |
| `scripts/dev server` | only the dev server, in the foreground |
| `scripts/dev quests check` | runs every open quest's test; passing ones are recorded to the leaderboard |
| `scripts/dev quests board` | the leaderboard |

## 5. Where things are

| you want to change | look in |
|---|---|
| how zombies think | `SHANKPIT/packages/simulation/witness_ai.c` (who they chase), `zombie_values.c` (hunger, aggression), `zombie_brain.c` (the movement net) |
| a tuning number | `PARENA/stdlib/shankpit/*.prn`, regenerated into `SHANKPIT/packages/simulation/*_rules.c`. Never edit the generated files |
| what happens when | `SHANKPIT/packages/reflux/reflux_runtime.h`, every event id and its payload |
| the HUD, keys, the window | `SHANKPIT/apps/lobby/src/main.c` |
| the dedicated server | `SHANKPIT/apps/server/src/main.c` |
| quests | `SHANKPIT/quests/*.quest` (format: `SHANKPIT/quests/README.md`) |
| BIG_O's own rules and lab | `BIG_O/core/` (witness rules, world clock, lab stations), with tests in `BIG_O/scripts/build.sh` |

## 6. Working with agents

Everything above works without a person at the keyboard, so an AI agent can take quests the same way you do:

```bash
export DEVQUEST_PLAYER=my-agent DEVQUEST_MODEL=deepseek-v3
BIG_O/scripts/dev quests next --json     # the task, with its doc text
BIG_O/scripts/dev quests check --json    # proof; exit 0 = recorded with the model's name
BIG_O/scripts/dev shot /tmp/look.png     # what the game looks like now
```

`SHANKPIT_AUTOPILOT` scripts key presses and screenshots inside the client (format in
`SHANKPIT/README.md`). The quest and leaderboard contract is `SHANKPIT/docs/DEVQUEST_API.md`.

## 7. When something goes wrong

- **`doctor` says missing:** run the `fix:` line it prints.
- **The build fails:** `make -C ../SHANKPIT server lobby` prints the full compiler output.
- **The game won't start on a headless box:** use `scripts/dev shot`, which wraps `xvfb-run`.
- **"NOTES is unavailable in this build":** that's expected without the optional `EDITOR.GAME` checkout. The
  game runs fine.
- **The dev server is stuck:** `kill $(cat ../SHANKPIT/var/dev/server.pid)`.
