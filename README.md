# CSM - Stamina

A realistic stamina overhaul for **Arma Reforger**. CSM - Stamina replaces how the vanilla stamina bar is calculated with a body model based on exercise science. Load, speed, slope, stance and fitness all matter, fatigue builds over a long operation, soldiers need to drink, and their heart rate shows up on the medic's monitor through ACE.

> Better Stamina gives you a bigger, faster-refilling stamina bar. CSM - Stamina makes your soldier behave like a real body: heavy kit, hills and pace matter, you get tired over a long op, you need to drink, and your heart rate shows up on the medic's monitor.

---

## Features

### Realistic energy cost
- **Walking** uses the Pandolf load-carriage equation: body weight, carried load, speed, slope and terrain.
- **Running** uses Minetti's measured slope costs, so uphill running is expensive and moderate downhills are cheaper.
- **Load matters:** gear weight is read from the inventory. Heavy loads cost more when running, because the kit bounces with every stride.
- **Stance matters:** crouch-walking costs twice as much to move, and crawling is expensive.
- **Sprinting** costs 1.5 × as much as a jog at the same speed, but only while you are really running.
- Calibrated against vanilla's real movement speeds, including the way vanilla slows heavily loaded soldiers.

### Two kinds of tiredness
- **Short-term reserve (the stamina bar):** your breath. It uses a critical-power model: below your sustainable effort the bar refills, above it the bar drains. Recovery is realistic, taking tens of seconds to minutes rather than a few seconds, and is faster when crouched or prone.
- **Long-term fatigue:** builds up over a long, hard operation. It lowers sustainable effort and slows recovery, but never caps the bar, so a rested soldier still gets a full bar.
- **Descent fatigue:** long steep descents are easy on the breath but tire the legs.

### Exhaustion
- When the bar runs empty, the soldier is slowed to a walk until the bar is back at 25 %.
- On steep climbs an exhausted soldier slows to a trudge, so the breath comes back while still moving uphill.
- Loaded soldiers who keep pushing fall into a natural run-walk rhythm.

### Uphill pacing
- Walking up a slope automatically slows to a sustainable pace instead of draining the bar, like a real soldier shortening his steps on a climb.
- Jogging and sprinting uphill are never paced: pushing the pace is the player's choice, at full cost.
- The uphill cost can be softened per server.

### Fitness presets
Four fitness levels, chosen by the server:

| Preset | Sustainable effort | Reserve | Notes |
|---|---|---|---|
| **Ranger** | 1650 W | 90 kJ | Elite fitness; tolerates dehydration better |
| **Grunt** (default) | 1450 W | 75 kJ | Trained infantry |
| **Reservist** | 1300 W | 60 kJ | Less fit |
| **Civilian** | 1000 W | 45 kJ | Untrained |

Example times to an empty bar for a fresh Grunt jogging on flat ground: ~11.5 min with 8 kg, ~3 min 50 s with 20 kg, ~47 s sprinting with 20 kg.

### Heart rate
- A modelled heart rate (80–190 bpm) that rises with effort, drifts up with fatigue and dehydration, and falls fast then slowly at rest.
- A raised heart rate slows recovery: you can't recover fully until your breathing settles.
- Fitter presets have a lower heart rate at the same pace.

### ACE Medical integration
- The exertion heart rate is added to ACE's own heart rate, so the **Patient Monitor and ACE's pulse check show a soldier's exertion**.
- Blood pressure is corrected for exercise, so exertion alone never pushes a healthy soldier into an unstable or critical state.
- ACE's drugs, pain and blood loss work exactly as before; drugs don't change stamina.

### Hydration
- Its own water balance; vanilla hydration doesn't need to be enabled.
- Water is lost through breathing and sweat, and sweat follows effort, so marching and climbing in kit make you thirsty and standing sentry barely does.
- Dehydration gradually lowers sustainable effort, slows recovery and raises the heart rate. It never damages health.
- Drinks are absorbed over time, not instantly, so you can't fix dehydration mid-fight.
- Hints for "Thirsty", "Dehydrated" and "Severely dehydrated".
- Real sweat rates by default; a drain scale setting allows hotter climates or faster, Tarkov-like timing for short missions.

### Canteen
- Drinking from the vanilla canteen speeds up stamina recovery, by 50 % fading over 2 minutes, and puts water into the stomach.
- No instant stamina from drinking.

### Feedback the player can feel
All local to the player, with no network traffic:
- Breathing that starts below half the bar and grows heavier as it empties, paced by the heart rate.
- A gasp the moment the bar runs empty.
- A heartbeat sound from 150 bpm, louder near the maximum.
- A screen-edge vignette that deepens as the bar empties and pulses with the heartbeat.
- An "Exhausted" hint.
- An optional thin stamina bar, off by default.

Each cue can be switched off in the server settings.

### Game Master "Vitals Snapshot"
Right-click a player in Game Master → **Vitals Snapshot** to see that player's state for a few seconds, which is handy for debrief screenshots:
- Fitness preset, stamina bar and exhaustion.
- Heart rate: the body model's and ACE's / the monitor's, with the drug share.
- **Blood:** volume and current blood loss.
- **Injuries:** per body region, worst first: bleeding severity (including arterial and missing tourniquets), wounds, possible fractures, splints and tourniquets.
- **Drugs:** each active drug, with dose count and time since the last dose.
- Fatigue, water, effort, speed, slope, load and mission time.

It works without debug mode and costs nothing until a GM asks.

### Server settings
All settings are in one JSON file, `$profile:CSMY/CSMY_Stamina.json`, which the server reads and sends to every client:
- Fitness preset.
- Uphill pacing and uphill cost.
- Canteen boost and water per drink.
- Hydration on or off, drain scale and hints.
- AI stamina, off by default.
- Game Master snapshot on or off, and how long the panel stays up.
- Each feedback cue.
- Debug mode, with an on-screen bar, a Workbench panel and log output.

If the file is missing it is created with the defaults, missing sections are added, and bad values fall back to the defaults.

### Performance
- The model runs on each player's own machine.
- The server receives at most one tiny message per second per player, for the heart rate sent to ACE.
- Feedback sounds and visuals are local only.
- AI stamina is off by default. When switched on, it runs at a reduced rate on the server.

---

## Requirements

- Arma Reforger
- ACE **Dev** builds:
  - ACE Core Dev (`65AD7D0D9941A380`)
  - ACE Medical Core Dev (`6586079789278413`)
  - ACE Medical Circulation Dev (`65AD7D4F994EA327`)

CSM - Medical is **not** required.

## Compatibility

- **Hands On:** compatible. Hands On reads the stamina bar for weapon sway; CSM - Stamina handles whole-body movement only.
- **Other stamina mods** (e.g. Better Stamina): not compatible. CSM - Stamina writes the stamina bar every frame, so other mods' stamina values have no effect.
- **Vanilla hydration:** not needed. If a scenario enables it, it runs alongside, but only CSM - Stamina's hydration affects stamina.

## Default configuration

```json
{ "Model": { "Preset": "Grunt" },
  "Slopes": { "UphillPacing": true, "PacingEffort": 0.95, "UphillCost": 1.0 },
  "Canteen": { "Enabled": true, "RegenBoost": 0.5, "RegenSeconds": 120, "WaterLitres": 0.25 },
  "Hydration": { "Enabled": true, "DrainScale": 1.0, "Hints": true },
  "AI": { "Enabled": false },
  "GameMaster": { "SnapshotEnabled": true, "PanelSeconds": 8 },
  "Feedback": { "Heartbeat": true, "HeartbeatFromBPM": 150, "Breathing": true, "BreathingBelowBar": 0.5,
                "Vignette": true, "Gasp": true, "ExhaustionHint": true, "StaminaBar": false },
  "Debug": { "Enabled": false } }
```

Restart the server after changing the file.

## Planned

- Terrain cost by surface (road, grass, mud, sand).
- Climate: temperature and rain.
- Costs for climbing, ladders, vaulting and swimming.
- Blood loss lowering stamina.
