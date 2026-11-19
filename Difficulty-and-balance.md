# Difficulty and measured escape rates

[[MazeRunner V5.4.3b wiki|Home]]

## Exact difficulty parameters

All values below are read from `difficulty_settings`. Lower periods mean more frequent monster actions. Larger hint side lengths mean less precise information. Loop density is a budget multiplier, not an escape probability.

| Parameter | Low | Medium | High |
|---|---:|---:|---:|
| Minimum certified terrain solutions | 4 | 2 | 2 |
| Loop budget percentage | 225 | 135 | 100 |
| Monster movement interval, ms | 210 | 148 | 126 |
| Approximate moves per simulated second | 4.76 | 6.76 | 7.94 |
| Normal local sector side, cells | 9 | 5 | 6 |
| Local clue cooldown during continuous movement, ms | 200 | 0 | 0 |
| Nominal normal radio sector side, cells | 19 | 17 | 11 |
| Normal / relief radio cooldown, ms | 3,000 / 6,000 | 1,800 / 3,600 | 1,000 / 2,000 |
| Scent lifetime after last heard step, ms | 420 | 560 | 840 |
| Corridor hearing budget (base + steps per 100 cells of longer axis) | 18 + 10 | 18 + 14 | 28 + 18 |
| Hearing budget on 33 / 63 / 101-cell maps | 21 / 24 / 28 | 22 / 26 / 32 | 33 / 39 / 46 |
| Search sweep after losing the scent, ms | 1,500 | 2,500 | 3,500 |
| Maximum interceptors | 0 | 1 | 2 |
| Corridor sight, cells | off | off | 3–6 |
| Director confinement window, ms | 2,500 | 4,000 | 6,000 |
| Minimum relief hold, ms | 8,000 | 6,000 | 4,000 |
| Added padding per relief escalation, cells per side | 4 | 4 | 2 |
| Maximum padding, cells per side | 16 | 16 | 8 |
| Maximum nominal expanded local sector side, cells | 41 | 37 | 22 |
| Maximum nominal expanded radio sector side before map limits, cells | 51 | 49 | 27 |
| Auto-player action interval, ms | 40 | 40 | 40 |
| Tactical horizon / beam width | 12–18 / 64 | 12–18 / 64 | 12–18 / 64 |

### Measured escape rates

The shipped code ran 4,740 deterministic auto-solver games. Five-monster calibration used seeds 1–400 on both 21×21 and 31×31 with a 60-second limit. The pooled escape counts were Low 739/800 (92.38%), Medium 526/800 (65.75%), High 290/800 (36.25%). The design targets are 92%, 65% and 35%. The fresh square-map holdouts (seeds 1201–1400) yielded Low 373/400 (93.25%), Medium 251/400 (62.75%), High 158/400 (39.50%). The rectangular setup default and ten-monster presets are separate cohorts.

| Cohort | Rows × columns | Monsters | Difficulty | Escaped | Caught | At limit | Escape rate [95% Wilson interval] |
|---|---|---:|---|---:|---:|---:|---|
| calibration | 21 × 21 | 5 | Low | 347/400 | 47 | 6 | 86.8% [83.1%, 89.7%] |
| calibration | 21 × 21 | 5 | Medium | 226/400 | 169 | 5 | 56.5% [51.6%, 61.3%] |
| calibration | 21 × 21 | 5 | High | 120/400 | 277 | 3 | 30.0% [25.7%, 34.7%] |
| calibration | 31 × 31 | 5 | Low | 392/400 | 8 | 0 | 98.0% [96.1%, 99.0%] |
| calibration | 31 × 31 | 5 | Medium | 300/400 | 93 | 7 | 75.0% [70.5%, 79.0%] |
| calibration | 31 × 31 | 5 | High | 170/400 | 219 | 11 | 42.5% [37.8%, 47.4%] |
| presets | 33 × 33 | 10 | Low | 53/60 | 7 | 0 | 88.3% [77.8%, 94.2%] |
| presets | 33 × 33 | 10 | Medium | 21/60 | 38 | 1 | 35.0% [24.2%, 47.6%] |
| presets | 33 × 33 | 10 | High | 5/60 | 55 | 0 | 8.3% [3.6%, 18.1%] |
| presets | 63 × 63 | 10 | Low | 58/60 | 2 | 0 | 96.7% [88.6%, 99.1%] |
| presets | 63 × 63 | 10 | Medium | 32/60 | 28 | 0 | 53.3% [40.9%, 65.4%] |
| presets | 63 × 63 | 10 | High | 14/60 | 45 | 1 | 23.3% [14.4%, 35.4%] |
| presets | 101 × 101 | 10 | Low | 60/60 | 0 | 0 | 100.0% [94.0%, 100.0%] |
| presets | 101 × 101 | 10 | Medium | 44/60 | 16 | 0 | 73.3% [61.0%, 82.9%] |
| presets | 101 × 101 | 10 | High | 17/60 | 41 | 2 | 28.3% [18.5%, 40.8%] |
| setup | 21 × 31 | 5 | Medium | 239/400 | 154 | 7 | 59.8% [54.9%, 64.4%] |
| holdout | 21 × 21 | 5 | Low | 184/200 | 12 | 4 | 92.0% [87.4%, 95.0%] |
| holdout | 21 × 21 | 5 | Medium | 121/200 | 72 | 7 | 60.5% [53.6%, 67.0%] |
| holdout | 21 × 21 | 5 | High | 66/200 | 131 | 3 | 33.0% [26.9%, 39.8%] |
| holdout | 31 × 31 | 5 | Low | 189/200 | 10 | 1 | 94.5% [90.4%, 96.9%] |
| holdout | 31 × 31 | 5 | Medium | 130/200 | 63 | 7 | 65.0% [58.2%, 71.3%] |
| holdout | 31 × 31 | 5 | High | 92/200 | 101 | 7 | 46.0% [39.2%, 52.9%] |
| setup-holdout | 21 × 31 | 5 | Medium | 139/200 | 58 | 3 | 69.5% [62.8%, 75.5%] |

Every game has an outcome, seed, simulated duration and step count. [Per-game CSV](https://github.com/LeEz1219/MazeRunner/blob/41f39467470cc5e8c2154cd0357d46c27a919c0e/artifacts/results/calibration-runs.csv) · [Summary and intervals](https://github.com/LeEz1219/MazeRunner/blob/41f39467470cc5e8c2154cd0357d46c27a919c0e/artifacts/results/calibration.json)
