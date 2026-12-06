# Changelog

## 1.2.1

- Fix: quiet hours with the **same start and end** now mean "no quiet hours" for the humidity / dew-point cycles too. Before, Home Assistant's time condition treated `after == before` as "always inside", so the fan could never start (the quota already handled this since 1.2.0).
- The blueprint description and the helper inputs now link to the setup guide and to the example helpers on GitHub, so nobody has to look for them. The fan-time input also says that, if it is empty, the quota does nothing.

## 1.2.0

- New **optional daily air renewal quota**: ventilate X minutes a day in N runs (for odours or stale air, e.g. in a bathroom without a window). **Off by default (0 minutes)**, so upgrading from 1.1.x changes nothing unless you enable it.
- The minutes are split into equal runs spread over the day outside the quiet hours. Showers, manual runs and open-window time count as ventilation, so each run only ventilates what is still missing.
- New inputs: quota minutes per day, runs per day (1–6), fan time today (History stats helper) and, optionally, open-window time today (History stats helper).
- A run is skipped when the fan is already on, the window is open, a helper is missing or invalid, or less than 1 minute is missing.
- Known limits: runs are not retried; reloading the automations during a run can leave the fan on (a Home Assistant restart switches it off).

## 1.1.1

- The "Rise to turn OFF" input now accepts 0 and negative values, down to −2 °C (0 = back to the normal level, negative = drier than normal). The input description and the README warn that a value at or below 0 may never be reached, so the fan may run until the maximum run time.

## 1.1.0

**Breaking.** The reference is now always the bathroom's own 24 h median dew point.

- Removed the "house average" reference and the fixed-value option; removed the example house sensor. No sensors in other rooms are needed.
- `ref_dew` is replaced by the required `baseline_dew` input (a `statistics` helper with the 24 h median). `ref_manual` was removed.
- New default thresholds: ON 3.5 °C, OFF 2 °C above the baseline.
- New `cooldown` input (pause between cycles, default 15 min). After the pause, if the bathroom is still above the ON value, a new cycle starts (at most 3 in a row).
- Fix: the start trigger only fired when the condition turned true, so a shower was missed if the bathroom was already above the ON value (for example during quiet hours). The blueprint now also checks when quiet hours end and after every cycle.
- New examples: dew point from temperature and humidity, and the baseline helper. README rewritten.

## 1.0.0

First release. Reference dew point from a house-average sensor, the bathroom's own 24 h median, or a fixed value.
