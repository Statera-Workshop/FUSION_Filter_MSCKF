# FUSION_Filter_MSCKF

**PAI-SG Phase 11 `MSCKF` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| MSCKF | `state_spatial.state_estimation` | non_learning | not_applicable | pass | 0.998 | 1 / 1 |

## Method

Error-state filter with a sliding window of camera poses; feature positions are removed by projection on the left null space. Written from the paper in numpy. Reference: integration of the IMU alone; minimum 0.30.

Paper: Mourikis & Roumeliotis, A multi-state constraint Kalman filter for vision-aided inertial navigation, ICRA 2007

## Results

Data: simulated: 60 s on a 12 m circle, 100 Hz IMU with bias and noise, 10 Hz camera with 900 landmarks and known data association.

Value: skill = 1 - mean position error / error of IMU integration.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `cpu_fu_msckf` | 0.998 | - | 0.300 | - | pass |

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| rmse_filter | 1.4232 |
| rmse_imu | 783.5486 |
| updates | 412 |
| seconds | 60.0 |
| peak_vram_gb | 0.0 |

</details>

Simulation with perfect data association and known extrinsics.

S rule: completed, finite output, the repeated run gives the same result, value >= minimum (fixed before the run). Nothing is trained.

## Weights

No weights are released: the algorithm has none.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_mix.py --model msckf --name cpu_fu_msckf
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
