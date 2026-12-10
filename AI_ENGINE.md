# Ned Kelly: Future Killer — AI Engine (v1.7.0)

**GTA-style AI in code — original only, no GTA / Call of Duty assets, names, maps, characters, cars or music.**

The AI engine is a set of simple, readable rules in `fps-game.html` — no machine-learning model, no external service, no real people. It runs locally, offline, in the same single file as the game. Turn it off any time with the **"AI engine on"** checkbox on the Menu page; with it off, robot outlaws go back to the old behaviour (drift toward the player).

## 1. Robot outlaw AI — a state machine

Every robot outlaw has an `aiState`: **patrol**, **chase**, **flee** or **cover**. It is decided every tick in `aiDecide()` and acted on in `aiMoveEnemy()`:

| State | When | What it does |
|---|---|---|
| **Patrol** | Player is far away (more than 6.5 cells) | Drifts slowly toward a random patrol point, then picks a new one |
| **Chase** | Player is 1.6–6.5 cells away | Moves toward the player at full speed, and can shoot light bolts back |
| **Flee** | Player is closer than 1.6 cells | Runs away from the player for 1.5 seconds, faster than normal |
| **Cover** | The player just fired nearby (within 5 cells) | Moves sideways to a cover point for 2 seconds and **does not shoot** while in cover |

Cover points are picked by `nearestCover()`: an open spot 2 cells sideways from the line of fire, so the robot steps out of the player's aim. The HUD shows the dominant AI state ("AI: Patrol / Chase / Flee / Cover").

## 2. AI traffic — cars that drive around the city

`spawnTraffic()` creates **3 AI traffic buggies** (cyan, with headlights) that drive a loop around the city on the main streets:

`(2.5, 3.5) → (17.5, 3.5) → (17.5, 15.5) → (2.5, 15.5) → back to the start`

`moveTraffic()` steers each buggy toward its next waypoint. They are original made-up city buggies — no real car brand, no copied GTA car. They cannot be tagged and do not shoot; they are city life, not targets. They appear on the mini-map as cyan dots.

## 3. AI civilians — robot townsfolk who react to you

`spawnCivilian()` creates **4 AI civilian robots** (friendly teal robots, no weapon, waving). They wander the city slowly, changing direction now and then.

They react to danger in `moveCivilians()`:
- If your **wanted level is 2 or more**, or you fired a shot in the last 2 seconds, or you get within 3 cells of them, they **flee away from you** for 2 seconds.
- Tagging a civilian is a mistake, not a score: **−10 points and your wanted level goes up**. The game tells you "That is a civilian robot — do not tag them!"

Civilians appear on the mini-map as teal dots. They are robots, not real people.

## 4. AI director — the game watches your wanted level

`aiDirectorTick()` runs every 5 seconds:
- **Intensity** = wanted level + current wave (Wave Arena) — the higher it is, the harder the game pushes back.
- If your wanted level is **2 or more** and there are fewer than `4 + wanted` robot outlaws on the map, it **spawns another robot outlaw** and warns you.
- It also makes sure the city stays alive: if AI traffic or civilians are missing (for example after a restart), it spawns them again — 3 traffic buggies and 4 civilians.

The director never spawns more than the game can handle, and it never changes the story missions — it only adds pressure.

## How the pieces fit together (GTA-style, original only)

- **Open world + missions + driving + wanted level** (already in v1.4.0–v1.6.0) now have AI living in them: patrols on the streets, traffic on the roads, civilians on the footpaths, and a director that answers your wanted level.
- **Wanted level** is the link: robots that spot you raise it; a high wanted level makes civilians flee, makes the director send more robots, and (at wanted 3+) brings extra robots anyway.
- **Shooting has consequences**: firing near robots makes them take cover, firing near civilians makes them flee, and tagging a civilian raises your wanted level.

## What a buyer can change

- `TRAFFIC_ROUTE` — the 4 waypoints the AI traffic drives around.
- Patrol / chase / flee distances in `aiDecide()` (1.6 and 6.5 cells).
- Cover time (2000 ms) and flee time (1500 ms) in `fire()` / `aiDecide()`.
- Traffic count (3) and civilian count (4) in `ensureAI()`.
- Director spawn rule in `aiDirectorTick()` — the 5-second check, the `4 + wanted` target, and the wanted ≥ 2 trigger.
- Civilian penalty (−10 points, +20 alert) in `fire()`.

## Honest limits

- **Simple AI in code, not a real AAA AI.** Robots follow a 4-state rule set, traffic follows fixed waypoints, and civilians follow a wander/flee rule. There is no learning, no pathfinding around buildings (robots slide off walls), and no real AI model.
- **Not GTA 5.** This is GTA-style gameplay only — open world, missions, driving, wanted level — with original maps, characters and vehicles. It is one 20×20 starter city, not a GTA-sized world with traffic jams, pedestrians, hundreds of missions or a real city simulation.
- **No real people.** Every NPC is a made-up robot. No real person is shown, tracked or simulated.
- **Single-player, local only.** No multiplayer, no online play, no accounts, no leaderboards. The AI runs on the player's own device and nothing is sent anywhere.
