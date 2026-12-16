# Difficulty and measured escape rates

[[MazeRunner v5.4.6|Home]]

Compare escape counts within one board size, monster count and time budget. Each calibration percentage pools two maps with five monsters. The ten-monster presets and the fresh-seed holdout are separate cohorts. Below are all 4,740 games grouped by experimental condition.

[Full repository guide](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/02-AI-Design-Deepdive.md) · [Difficulty profiles](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/src/core/Difficulty.hpp) · [Benchmark runner](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/scripts/run_calibration.py)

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

The release benchmark covers 4,740 deterministic auto-solver games. Five-monster calibration uses seeds 1–400 on 21×21 and 31×31 with a 60-second limit. The pooled calibration counts were Low 748/800 (93.50%), Medium 532/800 (66.50%), High 262/800 (32.75%). The design targets are 92%, 65% and 35%. On the independent square-map holdout (seeds 1201–1400) the counts were Low 376/400 (94.00%), Medium 259/400 (64.75%), High 135/400 (33.75%). Rectangular setup and ten-monster presets are reported separately.

| Cohort | Rows × columns | Monsters | Difficulty | Escaped | Caught | At limit | Escape rate [95% Wilson interval] |
|---|---|---:|---|---:|---:|---:|---|
| calibration | 21 × 21 | 5 | Low | 362/400 | 30 | 8 | 90.5% [87.2%, 93.0%] |
| calibration | 21 × 21 | 5 | Medium | 242/400 | 144 | 14 | 60.5% [55.6%, 65.2%] |
| calibration | 21 × 21 | 5 | High | 93/400 | 305 | 2 | 23.2% [19.4%, 27.6%] |
| calibration | 31 × 31 | 5 | Low | 386/400 | 12 | 2 | 96.5% [94.2%, 97.9%] |
| calibration | 31 × 31 | 5 | Medium | 290/400 | 99 | 11 | 72.5% [67.9%, 76.6%] |
| calibration | 31 × 31 | 5 | High | 169/400 | 226 | 5 | 42.2% [37.5%, 47.1%] |
| presets | 33 × 33 | 10 | Low | 52/60 | 8 | 0 | 86.7% [75.8%, 93.1%] |
| presets | 33 × 33 | 10 | Medium | 26/60 | 33 | 1 | 43.3% [31.6%, 55.9%] |
| presets | 33 × 33 | 10 | High | 8/60 | 52 | 0 | 13.3% [6.9%, 24.2%] |
| presets | 63 × 63 | 10 | Low | 57/60 | 3 | 0 | 95.0% [86.3%, 98.3%] |
| presets | 63 × 63 | 10 | Medium | 38/60 | 22 | 0 | 63.3% [50.7%, 74.4%] |
| presets | 63 × 63 | 10 | High | 15/60 | 45 | 0 | 25.0% [15.8%, 37.2%] |
| presets | 101 × 101 | 10 | Low | 59/60 | 1 | 0 | 98.3% [91.1%, 99.7%] |
| presets | 101 × 101 | 10 | Medium | 46/60 | 14 | 0 | 76.7% [64.6%, 85.6%] |
| presets | 101 × 101 | 10 | High | 14/60 | 44 | 2 | 23.3% [14.4%, 35.4%] |
| setup | 21 × 31 | 5 | Medium | 264/400 | 124 | 12 | 66.0% [61.2%, 70.5%] |
| holdout | 21 × 21 | 5 | Low | 185/200 | 11 | 4 | 92.5% [88.0%, 95.4%] |
| holdout | 21 × 21 | 5 | Medium | 114/200 | 82 | 4 | 57.0% [50.1%, 63.7%] |
| holdout | 21 × 21 | 5 | High | 51/200 | 148 | 1 | 25.5% [20.0%, 32.0%] |
| holdout | 31 × 31 | 5 | Low | 191/200 | 8 | 1 | 95.5% [91.7%, 97.6%] |
| holdout | 31 × 31 | 5 | Medium | 145/200 | 53 | 2 | 72.5% [65.9%, 78.2%] |
| holdout | 31 × 31 | 5 | High | 84/200 | 112 | 4 | 42.0% [35.4%, 48.9%] |
| setup-holdout | 21 × 31 | 5 | Medium | 144/200 | 53 | 3 | 72.0% [65.4%, 77.8%] |

The [paired replay study](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/replay-comparison.json) compares v5.4.6 with v5.4.4 separately from balance calibration. It checks terrain, actor samples, route overlays, Director metrics, verbose events and end states. Matching escape rates alone would miss a changed pursuit that ended in the same capture.

Every game has an outcome, seed, simulated duration and step count. [Per-game CSV](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/calibration-runs.csv) · [Summary and intervals](https://github.com/LeEz1219/MazeRunner/blob/c26d69e9c053ceff5fc3d155f334ee46727acddc/artifacts/results/calibration.json)
