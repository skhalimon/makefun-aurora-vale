# Aurora Vale — a tiny open world

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/skhalimon/makefun-aurora-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/skhalimon/makefun-aurora-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

The playable game is `game/index.html` — a single offline file (inline CSS/JS,
no external assets or network calls). Serve `game/` with any static server,
or run `node serve.ts` and open http://localhost:8080/. `main.ts` hands the
game, screenshots and dossier in; screenshot poses are `?shot=town|coast|map|drive`.

## The world

A 3400×2500 hand-placed valley rendered on canvas with a smooth follow camera:

- **Town & Market Square** — labeled shops (bakery, inn, café, books, smithy…),
  striped market stalls, a fountain, plaza rings
- **River with three wooden bridges** separating the west vale from the coast
- **East coast** — beach, animated sea, striped **lighthouse** with a rotating
  night beam, **harbor** with pier, sailboats, crates and barrels
- **West & north** — seeded forest (round, pine and blossom trees), crop fields,
  fences, snow-capped hills, a rotating **windmill**, a domed **observatory**
  with telescope, and a torii **shrine** with a lantern
- **Lake Lumen** in the south-west; roads connect every district, lined with
  lamps, flowers and grass detail (seeded, deterministic placement)

## Systems

- **Movement** — walk (WASD/arrows), sprint with stamina (Shift), collision
  with buildings, landmarks, stalls and water (bridges and pier are passable),
  world bounds
- **Driving** — enter/exit your car (E) with acceleration, braking/reverse,
  speed-sensitive steering, collision response, speedometer and camera
  look-ahead
- **Day–night cycle** (4 minutes) — dawn/dusk tint, night darkness, twinkling
  stars, aurora ribbons, glowing lamps and lit windows, lighthouse beam,
  car headlights
- **Weather** — toggle rain (R) with particle streaks and a grey wash
- **NPCs** — 8 named characters (market keeper, lighthouse keeper, miller,
  astronomer, harbor kid, shrine keeper, bard, fisher) who wander near their
  posts; press F for rotating dialogue lines
- **HUD** — quest tracker with distance, coins/level, health and stamina bars,
  clock and weather, controls panel, speedometer, objective marker with an
  off-screen edge arrow, completion toasts
- **Maps** — live minimap (landmarks, player, car, objective) and a full-map
  overlay (M / Tab) with named landmarks
- **Sound** — optional WebAudio ambient notes and quest chimes, off by
  default, toggled with V (starts only after a user gesture)
- **Performance** — viewport culling for trees/flowers/grass/buildings,
  `requestAnimationFrame`, devicePixelRatio-aware resizing

## Quest chain (4 linked quests)

1. **The Morning Parcel** — pick up Mara's parcel at the market, deliver it
   east over the bridge to Old Tam at the lighthouse (+60 coins)
2. **Five Fallen Stars** — collect 5 glowing star shards at the windmill,
   observatory, Lake Lumen, the west forest and the harbor (+80 coins)
3. **The Vale Circuit** — drive through 4 checkpoint rings around the valley
   road loop (+120 coins)
4. **Light the Shrine** — carry the shards to the north-west shrine and light
   its lantern with F (+150 coins, fireworks, free-roam ending)

## Controls

| Key | Action |
|---|---|
| W A S D / arrows | walk · drive & steer in car |
| Shift | sprint |
| E | enter / exit car |
| F | talk / use (shrine lantern) |
| M or Tab | full map |
| R | toggle rain |
| V | toggle sound |
