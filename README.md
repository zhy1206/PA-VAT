# PA-VAT

### Predictive Articulation-Aware Visual Active Tracking

PA-VAT is a human-following framework that combines RGB-D perception, human-motion forecasting, and task-aware viewpoint planning for a quadruped robot. It evaluates future body observations by how much they reduce uncertainty in the following state, alongside motion and obstacle costs.

[Method overview](#method-overview) · [Representative videos](#representative-videos) · [Simulation results](#simulation-evaluation) · [Physical evaluation](#physical-robot-evaluation) · [中文简介](#中文简介)

**270 simulation episodes across nine scenes · 1,405 transfer episodes · 18 paired physical trials per method**

<p align="center">
  <a href="#representative-videos"><img src="assets/images/following_preview.gif" width="480" alt="PA-VAT onboard simulation preview: residence, office, parking garage, and courtyard"></a>
</p>

*Preview: four 3-second excerpts, in the order residence → office → parking garage → courtyard, at 1× simulation-time pacing. Full recordings are linked below.*

This repository hosts the project overview, method diagram, selected demonstration recordings, and reported experimental results. Code and model release details will be announced here.

## Method overview

[![PA-VAT method: human forecasting, candidate observations, sequential task risk, and MPPI control](assets/images/method_overview.png)](assets/images/method_overview.png)

*Method diagram from the paper. Select the image to view it at full resolution.*


The central question is which future observations will help the robot keep following, especially as a person turns or passes an occluder. Visible-joint count alone does not describe the constraints that an observation provides on the following state.

1. **Estimate motion from RGB-D.** Timestamped body estimates and depth observations form a causal history of pelvis motion and body pose.
2. **Forecast global motion and articulation.** A learned GRU pelvis predictor estimates future global displacement. SkeletonDiffusion forecasts pelvis-relative joint motion. The aligned forecasts supply both the following reference and future joint geometry.
3. **Evaluate candidate viewpoints.** An actuator-response model rolls out robot and camera motion. Joint projections, local depth evidence, and measurement geometry determine expected observation updates.
4. **Plan using sequential task risk.** Covariance propagation accounts for pose-prediction errors, cross-joint correlations, and observation timing. MPPI combines the remaining following-position uncertainty with tracking, control, and obstacle costs to select commands.

## Representative videos

Selected onboard-camera recordings from the frozen PA-VAT release illustrate following through connected indoor spaces, turns around parking rows, and an outdoor courtyard. All four runs completed their routes with no collision event recorded. These are selected qualitative examples; benchmark-wide results are summarized separately below.

<table>
  <tr>
    <td width="50%" align="center">
      <strong>Multi-room residence</strong><br>
      <a href="https://github.com/user-attachments/assets/1d5b191a-9681-4691-9450-784a5d551841"><img src="assets/images/residence.jpg" width="400" alt="Onboard view while following a person through connected rooms"></a><br>
      <a href="https://github.com/user-attachments/assets/1d5b191a-9681-4691-9450-784a5d551841">▶ Open full recording</a><br>
      <code>H2_named_v3_29</code> · 16.1 s
    </td>
    <td width="50%" align="center">
      <strong>Office interior</strong><br>
      <a href="https://github.com/user-attachments/assets/fcf073f2-0cf1-4416-ada1-45b138cbaec9"><img src="assets/images/office.jpg" width="400" alt="Onboard following through an office interior and connecting corridor"></a><br>
      <a href="https://github.com/user-attachments/assets/fcf073f2-0cf1-4416-ada1-45b138cbaec9">▶ Open full recording</a><br>
      <code>M1_30</code> · 48.6 s
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <strong>Parking garage</strong><br>
      <a href="https://github.com/user-attachments/assets/fa852a52-9a3a-46ae-a9e5-9f7ef137dcf4"><img src="assets/images/parking.jpg" width="400" alt="Onboard following between parked vehicles and structural columns"></a><br>
      <a href="https://github.com/user-attachments/assets/fa852a52-9a3a-46ae-a9e5-9f7ef137dcf4">▶ Open full recording</a><br>
      <code>H3_R1_17</code> · 42.5 s
    </td>
    <td width="50%" align="center">
      <strong>Park courtyard</strong><br>
      <a href="https://github.com/user-attachments/assets/8e353010-83de-4b38-a19d-20eb7b41c885"><img src="assets/images/courtyard.jpg" width="400" alt="Onboard following along connected courtyard paths"></a><br>
      <a href="https://github.com/user-attachments/assets/8e353010-83de-4b38-a19d-20eb7b41c885">▶ Open full recording</a><br>
      <code>E2_S2_23</code> · 54.2 s
    </td>
  </tr>
</table>

### Play the recordings

**Multi-room residence · H2_named_v3_29 · 16.1 s**

https://github.com/user-attachments/assets/1d5b191a-9681-4691-9450-784a5d551841

<details>
<summary>Office interior · M1_30 · 48.6 s — expand to play</summary>

https://github.com/user-attachments/assets/fcf073f2-0cf1-4416-ada1-45b138cbaec9

</details>

<details>
<summary>Parking garage · H3_R1_17 · 42.5 s — expand to play</summary>

https://github.com/user-attachments/assets/fa852a52-9a3a-46ae-a9e5-9f7ef137dcf4

</details>

<details>
<summary>Park courtyard · E2_S2_23 · 54.2 s — expand to play</summary>

https://github.com/user-attachments/assets/8e353010-83de-4b38-a19d-20eb7b41c885

</details>

**Recording details.** All videos show simulation RGB from the onboard camera, including initialization. Full recordings preserve the source's simulation-time pacing (1×); they are compressed for web delivery without changing the control sequence. The loop above is an excerpt preview. [Media metadata](assets/media_manifest.json) records route identifiers, release, seed, durations, and file hashes. These recordings are distinct from the physical robot trials reported below.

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
