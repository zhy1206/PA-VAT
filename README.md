# PA-VAT

### Predictive Articulation-Aware Visual Active Tracking

PA-VAT is a human-following framework that combines RGB-D perception, human-motion forecasting, and task-aware viewpoint planning for a quadruped robot. It evaluates future body observations by how much they reduce uncertainty in the following state, alongside motion and obstacle costs.

This repository currently hosts the project overview and reported experimental results. Code and model release details will be announced here.

## Method

The central question is which future observations will help the robot keep following, especially as a person turns or passes an occluder. Visible-joint count alone does not describe the constraints that an observation provides on the following state.

1. **Estimate motion from RGB-D.** Timestamped body estimates and depth observations form a causal history of pelvis motion and body pose.
2. **Forecast global motion and articulation.** A learned GRU pelvis predictor estimates future global displacement. SkeletonDiffusion forecasts pelvis-relative joint motion. The aligned forecasts supply both the following reference and future joint geometry.
3. **Evaluate candidate viewpoints.** An actuator-response model rolls out robot and camera motion. Joint projections, local depth evidence, and measurement geometry determine expected observation updates.
4. **Plan using sequential task risk.** Covariance propagation accounts for pose-prediction errors, cross-joint correlations, and observation timing. MPPI combines the remaining following-position uncertainty with tracking, control, and obstacle costs to select commands.

## Simulation evaluation

| Benchmark | Episodes | Success rate (%) ↑ | Collision rate (%) ↓ | Tracking rate (%) ↑ |
| --- | ---: | ---: | ---: | ---: |
| Antifollow-Bench | 270 | 89.26 | 3.33 | 77.13 |
| EVT-Bench STT | 1,405 | 85.41 | 3.56 | 81.29 |

Antifollow-Bench covers nine scenes across three difficulty levels. PA-VAT achieves a following quality score of **63.23/100**, a joint-region visibility rate of **82.02%**, and distance MAE of **0.168 m**. Transfer to EVT-Bench STT uses the same PA-VAT parameters and offline error models, without retraining or retuning.

Success and collision rates are episode-level outcomes. Tracking rate is the fraction of planned task time with a fresh valid target state and the required following distance. Time after early termination contributes no valid tracking time.

## Physical robot evaluation

The physical system uses a Genisom L1 quadruped, an Orbbec Gemini 336L RGB-D camera, and a Jetson Orin NX onboard computer. High-level perception, forecasting, and planning run on a remote server; commands return to the onboard locomotion controller.

The comparison includes **18 paired trials per method**: three volunteers, three routes, and two repetitions per volunteer-route combination, for **54 method executions**. Routes include a blind corner, occlusion with stop-and-go motion, and turns with body articulation.

| Method | Trials | Success rate (%) ↑ | Collision / E-Stop (%) ↓ | Tracking rate (%) ↑ | Distance MAE (m) ↓ |
| --- | ---: | ---: | ---: | ---: | ---: |
| Base MPPI | 18 | 50.00 | 27.78 | 46.83 | 0.481 |
| Joint visibility | 18 | 61.11 | 22.22 | 44.27 | 0.553 |
| **PA-VAT** | **18** | **72.22** | **11.11** | **63.16** | **0.308** |

The physical collision / E-Stop rate combines physical contact with collision-prevention emergency stops. Physical distance MAE uses a shared offline RGB-D distance estimate. These definitions distinguish the physical measurements from simulator ground-truth evaluation.

## Research and engineering

- Causal human-motion prediction with learned global pelvis motion and articulated joint forecasts.
- Candidate-view observation models connected to uncertainty in the human-following state.
- Controlled ablations and shared-candidate ranking experiments.
- Simulation benchmarking and distributed quadruped-robot execution.

## 中文简介

PA-VAT 面向遮挡和转弯条件下的四足机器人人体跟随。方法结合 RGB-D 人体状态估计、学习式骨盆轨迹预测、相对骨架运动预测与 MPPI 规划，根据未来观测对跟随状态的约束能力选择机器人视角，并通过仿真 benchmark 和实机实验评估跟随效果。
