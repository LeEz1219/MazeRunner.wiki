# Difficulty and measured escape rates

[[MazeRunner V5.4.3c wiki|Home]]

## Exact difficulty parameters

All values below are read from `difficulty_settings`. Lower periods mean more frequent monster actions. Larger hint side lengths mean less precise information. Loop density is a budget multiplier, not an escape probability.

| Parameter | Low | Medium | High |
|---|---:|---:|---:|
| Minimum certified terrain solutions | 4 | 2 | 2 |
| Loop budget percentage | 225 | 135 | 100 |
| Sound-hunt movement period, ms | 210 | 148 | 126 |
| Patrol period, ms | 273 | 192 | 163 |
| Search period, ms | 241 | 170 | 144 |
| Confirmed charge period, ms | — | — | 107 |
| Normal local sector side, cells | 9 | 5 | 8 |
| Local clue cooldown during continuous movement, ms | 200 | 0 | 0 |
| Nominal normal radio sector side, cells | 19 | 17 | 11 |
| Normal radio cooldown at 0% / 50% best progress, ms | 3,000 / 3,000 | 5,000 / 1,800 | 7,000 / 1,000 |
| Relief radio cooldown | 2× current | 2× current | 2× current |
| Scent lifetime after last heard step, ms | 420 | 560 | 840 |
| Corridor hearing budget (base + steps per 100 cells of longer axis) | 18 + 10 | 18 + 14 | 28 + 18 |
| Hearing budget on 33 / 63 / 101-cell maps | 21 / 24 / 28 | 22 / 26 / 32 | 33 / 39 / 46 |
| Search sweep after losing the scent, ms | 1,500 | 2,500 | 3,500 |
| Maximum interceptors | 0 | 1 | 2 |
| Acquisition / charge tracking, cells | off | off | 3–6 / 1–6 |
| Director confinement window, ms | 2,500 | 4,000 | 6,000 |
| Minimum relief hold, ms | 8,000 | 6,000 | 4,000 |
| Added padding per relief escalation, cells per side | 4 | 4 | 2 |
| Maximum padding, cells per side | 16 | 16 | 8 |
| Maximum nominal expanded local sector side, cells | 41 | 37 | 24 |
| Maximum nominal expanded radio sector side before map limits, cells | 51 | 49 | 27 |
| Auto-player action interval, ms | 40 | 40 | 40 |
| Tactical horizon / beam width | 12–18 / 64 | 12–18 / 64 | 12–18 / 64 |

### Measured escape rates

The release benchmark covers 4,740 deterministic auto-solver games. Five-monster calibration uses seeds 1–400 on 21×21 and 31×31 with a 60-second limit. The pooled counts were Low 740/800 (92.50%), Medium 529/800 (66.12%), High 271/800 (33.88%). The design targets are 92%, 65% and 35%. The independent seed cohort on the same maps (1201–1400) produced Low 376/400 (94.00%), Medium 261/400 (65.25%), High 143/400 (35.75%). The rectangular setup and ten-monster presets are reported separately.

| Cohort | Rows × columns | Monsters | Difficulty | Escaped | Caught | At limit | Escape rate [95% Wilson interval] |
|---|---|---:|---|---:|---:|---:|---|
| calibration | 21 × 21 | 5 | Low | 358/400 | 36 | 6 | 89.5% [86.1%, 92.1%] |
| calibration | 21 × 21 | 5 | Medium | 244/400 | 146 | 10 | 61.0% [56.1%, 65.6%] |
| calibration | 21 × 21 | 5 | High | 98/400 | 298 | 4 | 24.5% [20.5%, 28.9%] |
| calibration | 31 × 31 | 5 | Low | 382/400 | 14 | 4 | 95.5% [93.0%, 97.1%] |
| calibration | 31 × 31 | 5 | Medium | 285/400 | 106 | 9 | 71.2% [66.6%, 75.5%] |
| calibration | 31 × 31 | 5 | High | 173/400 | 221 | 6 | 43.2% [38.5%, 48.1%] |
| presets | 33 × 33 | 10 | Low | 49/60 | 11 | 0 | 81.7% [70.1%, 89.4%] |
| presets | 33 × 33 | 10 | Medium | 23/60 | 36 | 1 | 38.3% [27.1%, 51.0%] |
| presets | 33 × 33 | 10 | High | 3/60 | 57 | 0 | 5.0% [1.7%, 13.7%] |
| presets | 63 × 63 | 10 | Low | 59/60 | 1 | 0 | 98.3% [91.1%, 99.7%] |
| presets | 63 × 63 | 10 | Medium | 39/60 | 21 | 0 | 65.0% [52.4%, 75.8%] |
| presets | 63 × 63 | 10 | High | 14/60 | 46 | 0 | 23.3% [14.4%, 35.4%] |
| presets | 101 × 101 | 10 | Low | 59/60 | 1 | 0 | 98.3% [91.1%, 99.7%] |
| presets | 101 × 101 | 10 | Medium | 47/60 | 12 | 1 | 78.3% [66.4%, 86.9%] |
| presets | 101 × 101 | 10 | High | 17/60 | 43 | 0 | 28.3% [18.5%, 40.8%] |
| setup | 21 × 31 | 5 | Medium | 264/400 | 124 | 12 | 66.0% [61.2%, 70.5%] |
| holdout | 21 × 21 | 5 | Low | 185/200 | 9 | 6 | 92.5% [88.0%, 95.4%] |
| holdout | 21 × 21 | 5 | Medium | 116/200 | 78 | 6 | 58.0% [51.1%, 64.6%] |
| holdout | 21 × 21 | 5 | High | 58/200 | 142 | 0 | 29.0% [23.2%, 35.6%] |
| holdout | 31 × 31 | 5 | Low | 191/200 | 7 | 2 | 95.5% [91.7%, 97.6%] |
| holdout | 31 × 31 | 5 | Medium | 145/200 | 53 | 2 | 72.5% [65.9%, 78.2%] |
| holdout | 31 × 31 | 5 | High | 85/200 | 112 | 3 | 42.5% [35.9%, 49.4%] |
| setup-holdout | 21 × 31 | 5 | Medium | 140/200 | 57 | 3 | 70.0% [63.3%, 75.9%] |

Every game has an outcome, seed, simulated duration and step count. [Per-game CSV](https://github.com/LeEz1219/MazeRunner/blob/cd9ca537a0c08c793293b7ac67ea43e4c788a636/artifacts/results/calibration-runs.csv) · [Summary and intervals](https://github.com/LeEz1219/MazeRunner/blob/cd9ca537a0c08c793293b7ac67ea43e4c788a636/artifacts/results/calibration.json)
