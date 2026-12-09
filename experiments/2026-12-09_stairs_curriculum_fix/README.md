# 2026-12-09 stairs curriculum fix

Follow-up to [2026-12-08_walk_swing_pilot](../2026-12-08_walk_swing_pilot/):
the walk policy cannot climb the 2-4 cm inverted-pyramid stairs. This run
series (v2-v6) diagnosed why and rebuilt the terrain curriculum.

**Result: the staircase is still not climbable above ~1.3 cm.** The best
checkpoint (`final/model_18000.pt`) walks flat ground at 0.16 m/s and clears
one 4.4 mm - 2.7 cm step, but stalls before the second one. Details below.

## Measurements that framed the work

| step height | 5 s forward progress (v1 policy) | verdict |
|---|---|---|
| 0 (flat) | 0.72-0.97 m | normal |
| 5 mm | 0.48-0.79 m | passes |
| 10 mm | 0.73 m (some envs stall) | marginal |
| 20 mm | 0.50-0.57 m, no progress over 20 s | wall |

Kinematic scan (trunk fixed, single leg): the sole can reach 160 mm, and the
head/beak is at 0.217 m -- neither lift height nor head clearance is the
limit. Measured with the training height sensor, the policy already lifts the
swing foot 34 mm on flat and 40-72 mm on 9-27 mm stairs.

## What was wrong

1. `step_height_range=(0.02, 0.04)` put the easiest row exactly at the gait's
   measured limit, so no env ever succeeded and the curriculum never advanced.
2. `terrain_levels_vel` demotes an env when it walks less than
   `0.5 * |command| * episode_length`. With 1 m/s commands and a robot that
   tracks ~0.2 m/s that bar is up to 10 m, so every env was demoted on every
   reset regardless of terrain.
3. Net displacement is a poor progress signal for turning envs: with random
   yaw rates the robots circle in place.
4. The lift terms (-0.08/-0.12 per step) were an order of magnitude below the
   action-rate penalty (-1.08), and the 0.2 m tread is shorter than the stride.

## Changes (v2-v6, one commit each)

| item | before | after |
|---|---|---|
| stairs difficulty | 2-4 cm | 0-4 cm (level 0 = flat, 4.4 mm per row) |
| initial terrain level | random 0-5 | 0 |
| terrain tile | 8 m | 6 m |
| tread width | 0.20 m | 0.30 m (v5) |
| `foot_swing_height` weight | -1.0 | -5.0 |
| `action_rate_l2` | ramps to -1.0 | fixed -0.3 |
| terrain curriculum | `terrain_levels_vel` | `terrain_levels_stairs`: advance at tile/5, demote below tile/15, standing envs exempt; difficulty floor +1 row per 2000 iterations capped at 6 (v6) |
| commands | all random yaw | 40% straight-forward cohort (`rel_forward_envs`) |

## Outcome per run

| run | change | stairs column |
|---|---|---|
| v2 | 0-4 cm, 6 m tile, weights | 0.94 -> 0.17 (demoted by the command-scaled bar) |
| v3 | fixed distance bars (3 m / 1.5 m) | 0.03 (turning envs never travel) |
| v4 | 40% forward cohort, bars 2 m / 0.6 m | 0.18, flat for 3 h |
| v5 | 0.3 m treads, bars 1.2 m / 0.4 m | 0.18 -> 1.9 (9 mm steps), plateau |
| v6 | difficulty floor to 2 cm | 6.03 (2.7 cm) within 200 iters, unchanged for 6 h |

## Evaluation (`eval/matrix.txt`)

vx = 0.3 m/s, tread 0.3 m, 8 s, mean net displacement of 4 envs:

| step | v5 model_18000 | v6 model_21500 |
|---|---|---|
| flat | 1.31 m | 0.84 m |
| 4.4 mm | 1.07 m | 0.74 m |
| 9 mm | 0.77 m | 0.80 m |
| 13 mm | 0.62 m | 0.66 m |
| 20 mm | 0.66 m | 0.42 m |
| 27 mm | 0.66 m | 0.09 m |

0.5 m is the first riser, 0.8 m the second. Every checkpoint clears one step
and stalls before the next. The forced-difficulty run (v6) made flat ground
and the 2 cm row worse, so `model_18000` (v5) is shipped as the final model.

## Files

- `final/model_18000.pt`, `final/2026-12-09_04-19-28_inv_stairs_v5.onnx`
- `params/agent.yaml`, `params/env.yaml`
- `console_summary.txt`, `eval/matrix.txt`, tfevents

Reproduce the evaluation (inside the container):

```bash
.venv/bin/python logs/viser_walk_inv_stairs.py \
  --checkpoint experiments/2026-12-09_stairs_curriculum_fix/final/model_18000.pt \
  --vx 0.3 --num-envs 4 --step-min 0.013 --step-max 0.013 \
  --step-width 0.30 --headless-seconds 8
```
