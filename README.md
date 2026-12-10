# Ned Kelly: Future Killer — a Real Game

**US$29 one-off (web / source files) · v1.7.0 · Single-file HTML/JS game — now with a GTA-style AI engine**
**Proposed Google Play price: US$2.99 one-off (playable app only)**

A real single-player game in code. Robot outlaws roam Neo-Outback City in 2077 and
shoot light bolts back at you. You are Ned, a futuristic outlaw hero in neon
iron armour. Tag them with your Neon Blaster,
watch your health and ammo, and play the 3-mission story, explore
the city in Free Roam, or clear all 5 waves in Wave Arena. No gore, no
real weapons, no copied Call of Duty or GTA assets, names, maps or
characters. This is **not** Call of Duty, **not** GTA, and it is not
a full AAA open-world game. The AI is GTA-style gameplay only.

## How to use

1. Open `fps-game.html` in a browser (double-click it, or host it
   online).
2. Choose a game mode (Story, Free Roam, or Wave Arena) and a difficulty on the Menu page, then press **Start game**.
3. Move with **W A S D** (or arrow keys, or the on-screen arrows on
   a phone). Look with the mouse, or drag on a touch screen.
   Click, press Space, or tap **FIRE** to tag a robot outlaw.
4. You have 12 shots before you must reload (R, or Reload).
   Reloading takes about 1 second.
5. Robot outlaws are worth 20 points, energy cores 10 points, and
   clearing a wave earns a 50-point bonus. Clear Wave 5 to win.
   In Story mode: Mission 1 — reach the green hideout (+100);
   Mission 2 — tag 10 robot outlaws (+100); Mission 3 — get in the
   gold vehicle (press E) and drive to the blue escape zone (+200).
   Your wanted level (0–5) rises when robot outlaws spot you.

## Screens

- **Menu** — difficulty, player name, sound on/off, best score
- **Play** — canvas game, HUD (score / wave / lives / outlaws left /
  time / wanted level / vehicle), health and ammo bars, FIRE / Reload /
  Pause / Restart / Enter vehicle / Back buttons, on-screen move arrows
  on phones, and a mini-map (green = hideout, gold = vehicle, blue = escape zone)
- **How to play** — full controls and rules
- **Score** — last score, best score, accuracy, game history

## What it does — a real game

- v1.7.0 AI engine (GTA-style, see `AI_ENGINE.md`): robot outlaws patrol, chase, flee and take cover; 3 AI traffic buggies drive a loop around the city; 4 AI civilian robots wander and flee when your wanted level rises; an AI director spawns more robots as wanted level rises. Tagging a civilian costs 10 points and raises your wanted level. Simple AI in code — not a real AAA AI, no real people.
- v1.6.0 outback theme (default), 1080p canvas, gun in hand: Outback ambience — red dust, gum trees, sunset sky, distant red mesas, outback buildings — plus a first-person Neon Blaster held in two realistic hands that kicks when firing and drops while reloading, and realistic Web Audio sound effects (gun fire, reload clicks, footsteps, vehicle engine, robot bolts). More realistic v1.5.0 raycast rendering on a larger 20×20 open-world city map (Neon Outback City), with a mini-map: textured, shaded walls (per-wall neon colours, texture stripes, distance shading), distance fog, a shaded floor and a neon sky with stars and a distant city skyline, night / sunset / dawn ambience (choose on the Menu page), detailed robot outlaws (armoured torso, helmet dome, glowing visor, arms, legs, antenna) and a detailed driveable vehicle (buggy body, cabin, wheels, headlights), a low-health red vignette, and a muzzle flash on the Neon Blaster
- 3 story missions (reach the hideout, tag 10 robot outlaws, escape in the vehicle), Free Roam mode (no timer, no fail), and the original 5-wave Wave Arena
- A driveable vehicle: press E near the gold vehicle to get in, W to drive, A / D to steer, E to get out; you cannot fire while driving
- Wanted / alert level (0–5): rises when robot outlaws spot you, decays when you break away; at wanted 3+ more robot outlaws arrive
- WASD + arrow-key movement with wall collision; on-screen D-pad
  on phones (hold to move, release to stop)
- Mouse look (drag) and touch drag look
- Robot outlaws that move toward you and shoot light bolts back;
  health, lives (Easy 5 / Normal 3 / Hard 2), damage per hit,
  losing a life restarts the wave
- Ammo (12 shots), reload, score, hits/shots, accuracy, timer
  (60s per wave), 5 waves, pause, game over / win, game history
  (in-page only — nothing is saved or sent anywhere)
- Richer Web Audio sound, all generated in code: fire (two-tone), hit (two-tone), robot bolt (low zap), reload (three clicks), wave-clear arpeggio, engine hum, win arpeggio, with sound on/off

## About Ned Kelly — a fictional futuristic reimagining

This is a fictional futuristic reimagining of Ned Kelly in 2077, not history. The real Ned Kelly (1855-1880) was an Australian bushranger in the 1870s, famous for his iron helmet and armour. This game imagines him in 2077 — neon iron armour, a Neon Blaster, and a neon outback city full of robot outlaws. No real person is shown, it does not glorify crime, and nothing here is a true account of Ned Kelly's life.


## Mobile / Google Play app

See `GOOGLE_PLAY.md`, `APP_STORE_LISTING.md`, `PRIVACY.md` and
`manifest.json` in this folder.

- Phone-sized layout, touch controls (D-pad, drag look, FIRE),
  0 external requests, works offline.
- To put it on Google Play it must be wrapped with Capacitor,
  tested on a real Android phone, and submitted from Joel's own
  US$25 developer account. **Not submitted, not on Google Play yet.**
- Proposed Google Play price US$2.99 one-off, no subscription,
  no ads, no in-app purchases. The US$29 price is for the full
  editable source files on the web.

## What it does NOT do

- No multiplayer, no online play, no accounts, no leaderboards
- No real weapons, no gore, no blood, no military training
- No copied Call of Duty assets, names, maps, characters or sound
- No external requests — it works offline as a single file

## For a buyer / developer

Edit the `MAP` grid, robot speed/damage, wave counts, timer and
level settings in `fps-game.html` to make your own game. See
`GAME_DESIGN.md` for the design, and `config.example.json` for the
editable settings.

## Speed

Single file, 0 external requests, no artificial delays. Rendering
and replies are instant on a normal computer or phone.

## Honest limits

A real, playable, single-player game in code — not a finished
commercial AAA game, and not a full AAA open world: the city is a
single 20×20 starter map with 3 missions, one vehicle and one
mini-map, not a GTA-sized world with traffic, pedestrians or
hundreds of missions. A full AAA game would need real art, sound,
levels, testing on real devices, and — for any store release —
the store's own accounts, fees and review.
