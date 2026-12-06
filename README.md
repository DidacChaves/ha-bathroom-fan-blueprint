# Bathroom extractor fan by dew point (Home Assistant blueprint)

Turns a bathroom extractor fan on when someone showers and off when the air is back to normal. It decides by comparing the **dew point of the bathroom** with **that bathroom's own normal level** (its 24 h median). One bathroom sensor is all you need: no sensors in other rooms.

## Why dew point instead of relative humidity?

Relative humidity depends on temperature. During a shower the bathroom gets warmer *and* more humid, so RH ends up somewhere in the middle and then drops misleadingly fast once the room warms up, even though there is still plenty of steam. The dew point measures the actual amount of water vapour, so it is not affected by temperature and gives a much clearer signal.

## Why compare the bathroom with itself?

Every bathroom is its own microclimate: warmer, differently ventilated, door open or closed. Comparing it with other rooms mixes in differences that have nothing to do with showering and gives a small margin between "someone showered" and "normal drift". The bathroom's **own 24 h median** adapts to the bathroom, the weather and the season by itself, so the same thresholds mean the same thing in every bathroom.

The median is the value the bathroom is below half of the time and above the other half. A shower keeps the dew point high for minutes (up to about an hour without ventilation), so even 2–3 showers a day leave it far below 50 % of the day and the median barely moves. It would only be fooled by a bathroom that stays humid for more than about 12 hours a day.

## How it works

1. You create a **`statistics` helper** (24 h median of the bathroom dew point). A blueprint has no history, so this has to be a separate sensor, one per bathroom. See [Setup](#setup).
2. The fan starts when `bathroom dew point − baseline` reaches the **ON** value for 1 minute (or when humidity reaches an emergency level).
3. It stops when the rise stays below the **OFF** value for a few minutes, after a minimum run time and never later than the maximum run time.
4. It then stays off for a pause. If the bathroom is still above the ON value afterwards, another cycle starts (at most 3 in a row).

## Features

- **Only switches off cycles it started itself**: if you turn the fan on manually, it will not turn it off.
- **Quiet hours** (default 00:00–06:00): the fan will not start. A cycle already running is not interrupted. When quiet hours end the blueprint checks again, so a bathroom that is still humid gets its cycle.
- **Optional window sensor**: while the window is open the fan is not started.
- **Fail-safe**: a lost sensor ends the cycle and switches the fan off; an `unavailable` baseline prevents starting; after a Home Assistant restart the fan is switched off.
- **Optional daily air renewal quota** (new in 1.2): ventilate X minutes a day in N runs, for odours or stale air in a bathroom without a window. Off by default. See [Air renewal quota](#air-renewal-quota).
- No notifications and no polling: it reacts to sensor changes plus a re-check when quiet hours end and after each cycle.

## Requirements

- A **switch** entity controlling the fan (for example a smart relay).
- A bathroom sensor with **dew point** and **humidity** entities. If yours reports only temperature and humidity, use [`examples/bathroom_dew_point_from_temp_humidity.yaml`](examples/bathroom_dew_point_from_temp_humidity.yaml) to create the dew point.
- The **baseline helper** described below.

## Setup

### 1. Create the baseline helper (once per bathroom)

Settings → Devices & services → Helpers → Create helper → **Statistics**:

- Entity: the bathroom dew point sensor
- Statistic: **Arithmetic median** (`median`)
- Maximum age: **24 hours**
- Sampling size: **1000**

Home Assistant reads the recorder history on start-up, so the helper is usually useful immediately. While it has no value the fan will not start (fail-safe). A YAML equivalent is in [`examples/bathroom_dew_point_baseline.yaml`](examples/bathroom_dew_point_baseline.yaml).

### 2. Import the blueprint

[![Open your Home Assistant instance and show the blueprint import dialog.](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https%3A%2F%2Fgithub.com%2FDidacChaves%2Fha-bathroom-fan-blueprint%2Fblob%2Fmain%2Fblueprints%2Fautomation%2Fbathroom_fan_dew_point.yaml)

Or copy `blueprints/automation/bathroom_fan_dew_point.yaml` to `config/blueprints/automation/<any-folder>/` and reload.

### 3. Create one automation per bathroom

Select the fan switch, the bathroom dew point and humidity sensors, and the baseline helper from step 1.

## Air renewal quota

An extractor fan is also useful for odours and for renewing the air, especially in a bathroom **without a window**, even when nobody has showered. The optional quota guarantees a minimum amount of ventilation per day. It is **off by default** (0 minutes); nothing changes unless you turn it on.

You choose **how many minutes a day** and **how many runs a day**. The minutes are split into equal runs spread over the day, **outside your quiet hours**. Everything that already ventilated the bathroom counts, so the quota only fills the gap:

- showers (the humidity/dew point cycles),
- manual runs of the fan,
- time the **window was open** (optional helper below).

Each run only ventilates what is still missing. The target after run *k* of *N* is `k × minutes / N`. Example with 30 minutes in 3 runs and quiet hours 00:00–06:00 (runs at 09:00, 15:00 and 21:00, cumulative targets 10, 20 and 30 minutes):

```
08:00  shower, 12 min   -> ventilated so far: 12
09:00  target 10, have 12 -> no run
15:00  target 20, have 12 -> runs 8 min
21:00  target 30, have 20 -> runs 10 min
```

With the window open all day, the open-window time covers the quota and no run starts. Someone who wants fewer extractions can use 1 run a day; someone more sensitive can use 4 or more.

### Helpers for the quota

The blueprint has no memory, so it reads "how long was the fan on today" from helpers. Create them once per bathroom: Settings → Devices & services → Helpers → Create helper → **History stats**.

1. **Fan time today** (required when the quota is above 0)
   - Entity: the fan switch
   - Type: **Time**
   - State: `on`
   - Start: `{{ now().replace(hour=0, minute=0, second=0, microsecond=0) }}`
   - End: `{{ now() }}`
2. **Open-window time today** (optional): the same on the window sensor, State `on`.

The helpers report hours; the blueprint converts them. A YAML equivalent is in [`examples/bathroom_fan_history_stats.yaml`](examples/bathroom_fan_history_stats.yaml). Then select the helpers in the blueprint, and set the minutes and the runs per day.

### Things to know about the quota

- The helper is refreshed right before each run (a History stats sensor does not update by itself while the fan is on).
- If the fan helper is missing, `unavailable` or `unknown`, the run does nothing.
- A run does not start if the fan is already on, the window is open, or the missing time is less than 1 minute. It never lasts longer than the maximum run time.
- Runs are not retried. A run that falls in the middle of a humidity cycle or its pause is skipped, and the next run makes up for it; only the last run of the day can end up uncovered.
- If a shower starts while a quota run is in progress, its humidity cycle starts as soon as the run ends.
- Quiet hours with the same start and end mean "no quiet hours" (for the humidity cycles too); the quota runs are then spread over the whole 24 hours.
- The quota accounting day is 00:00–24:00.
- **Reloading the automations while the fan is running (a humidity cycle or a quota run) can leave the fan on**, because the run is cut without switching it off. A Home Assistant restart does switch it off.

## Inputs

| Input | Default | Meaning |
|---|---|---|
| Extractor fan | – | `switch` that controls the fan |
| Bathroom dew point / humidity | – | Bathroom sensor entities |
| Baseline (24 h median) | – | The `statistics` helper from step 1 |
| Window sensor | none | Optional; `on` = open, fan will not start |
| Rise to turn ON | 3.5 °C | Bathroom dew point above the baseline |
| Rise to turn OFF | 2 °C | Range −2 to 12 °C. Must hold for the off delay; keep it below the ON value. See the warning below about 0 or negative values |
| Emergency absolute humidity | 80 % | Starts the fan regardless of the baseline |
| Minutes below OFF before off | 3 | |
| Minimum / maximum run time | 10 / 60 min | Maximum is a safety limit |
| Pause between cycles | 15 min | Then a new cycle starts only if still above ON |
| Quiet hours | 00:00–06:00 | No automatic start in this window |
| Air renewal quota | 0 min | Minutes of ventilation per day; 0 = off |
| Air renewal runs per day | 2 | 1 to 6; the quota is split into this many runs |
| Fan time today (helper) | none | History stats on the fan switch; required if the quota is above 0 |
| Open-window time today (helper) | none | Optional; open-window time counts as ventilation |

## Tuning

The defaults come from one bathroom, so treat them as a starting point. In that bathroom the dew point stayed within roughly −1.5 to +1.1 °C of its 24 h median at rest, and showers rose about 4 to 5 °C above it. With ON = 3.5 °C and OFF = 2 °C that gave one cycle per shower and no false starts.

To tune a bathroom, graph its dew point together with the baseline helper for a few days:

- **Starts without a shower** → raise ON.
- **Misses short showers** → lower ON (it must stay above the resting noise of your bathroom).
- **Runs until the maximum time** → raise OFF (it must be above the level the dew point settles at after a shower).
- **Starts and stops repeatedly** → keep OFF clearly below ON, or increase the pause.

**OFF at 0 or below.** An OFF value of 0 stops the fan when the bathroom is back to its normal level; a negative value stops it only when the bathroom is *drier* than normal (possible with ventilation, because the incoming air is usually drier). The lower the value, the harder it is to reach: **a value at or below 0 may never be reached (for example on a very humid day) and the fan will then run until the maximum run time.** Use it only if you have seen that the dew point of your bathroom falls clearly below its median with the fan running.

If the fan is not connected yet, the dew point falls on its own, more slowly than it will with ventilation. A threshold that works without the fan will work at least as well with it.

## Upgrading from 1.0

Version 1.1 is a **breaking change**:

- The "reference dew point sensor" (`ref_dew`) became the required `baseline_dew` input. Create the median helper and select it.
- The "house average" option and the fixed-value option (`ref_manual`) were removed. The example house sensor is gone. Dew point relative to other rooms gave a small margin, and a fixed value drifts with the seasons.
- New `pause between cycles` input, and the start now also re-checks when quiet hours end and after each cycle.
- Review your ON/OFF values: they were relative to the house, now they are relative to the bathroom's own median (defaults 3.5 / 2).

Version 1.0 remains available under [Releases](../../releases/tag/v1.0.0).

## Safety notes

The blueprint switches a mains-powered device through your own relay; make sure that installation is safe and rated for the fan. The maximum run time and restart behaviour are there to avoid a fan left on indefinitely, but this is provided as is, without warranty.
