# 2026-12-08 walk swing height + step terrain pilot — artifacts

Pilot for "duck lifts its feet only 15–20 mm, cannot climb steps".

- Task: `Mjlab-Velocity-Rough-XgoDuck`, 2048 envs, 8000 iters, seed 42
- Code: branch `walk-swing-height` @ `2a448ca` (this commit's parent)
  - `afa9604` XgoDuck: `foot_clearance` / `foot_swing_height` target 0.02 → 0.04 m
  - `2a448ca` XgoDuck rough: `pyramid_stairs` 1.5 cm → 2–4 cm, width 0.20; `random_grid` 0–2 cm
- Run: `logs/rsl_rl/xgoduck_velocity/2026-12-07_15-57-51_swing004_steps_pilot_v1/`
- 8000 iters in 14 h 46 min, exit 0

## Result (negative)

Swing foot clearance barely changed; the 40 mm target was not reached.

| command | deployed 0.3.9 (med / p90) | this pilot (med / p90) |
|---|---|---|
| 0.2 m/s | 14.9 / 16.2 mm | 17.4 / 18.8 mm |
| 0.3 m/s | 17.3 / 19.1 mm | 17.9 / 20.2 mm |
| 0.4 m/s | 19.5 / 20.5 mm | 18.6 / 21.7 mm |

Why: the terrain curriculum never advanced (`terrain_levels/mean` ≈ 0.002, max 1), so 4 cm stairs
were essentially never sampled; and the stock `pyramid_stairs` spawns on the **top** platform, so
the robot mostly walks *down* steps. The lift rewards are shaping terms (final `foot_clearance`
−0.076, `foot_swing_height` −0.029) that cannot outvote velocity tracking / air-time rewards.

## Contents

```
final/model_7999.pt                 last checkpoint (49 iters short of 8000)
final/swing004_steps_pilot_v1.onnx  exported policy (61D obs -> 14 actions)
params/{env,agent}.yaml             full resolved config
tensorboard/                        event file (training curves)
console_summary.txt                 final iteration metrics
eval/sole_*.csv                     rollout: foot z, sole clearance, root, vx
eval/clearance_compare.png          deployed vs pilot clearance
eval/walk_pilot_swing004.png        training curves
```

Intermediate checkpoints (model_0 … model_7750, ~150 MB) and the raw 12 MB console log are not
committed; they stay in the H run directory (`logs/rsl_rl/xgoduck_velocity/2026-12-07_15-57-51_swing004_steps_pilot_v1/`).

## Reproduce the evaluation

```bash
docker exec -e XGODUCK_DISABLE_MATHDX_GEMM=1 -e XGODUCK_SIM_SOLVER=cg \
  -e XGODUCK_SIM_ITERATIONS=15 -e XGODUCK_SIM_LS_ITERATIONS=25 \
  -w /workspace xgoduck .venv/bin/python logs/eval_walk_footclearance.py \
  --onnx <this>/final/swing004_steps_pilot_v1.onnx --vx 0.3
```

See the private docs repo: `xgoduck_rl/experiments/2026-12-08_walk_swing_height_steps/` for the full
write-up and next steps (inverted-pyramid stairs spawned at the bottom, stronger lift signal).
