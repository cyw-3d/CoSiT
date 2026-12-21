# CoSiT results

## Real-robot transfer

[real_robot.csv](real_robot.csv) contains one run per task and context source. Each completed arm move or gripper action counts as one segment. Active time excludes exploration and scene resets.

To reproduce the headline comparison, sum each column across the four tasks for each context, then calculate the reduction relative to **No context**.

| Measure | Calculation | Reduction |
|:---|:---|---:|
| Segments | (121 − 46) / 121 | 62.0% |
| Active seconds | (1,029.2 − 621.1) / 1,029.2 | 39.7% |

Three details matter when comparing the other rows.

- The physics-engine box run ended before completion. Its 390 segments and 988.7 seconds cover the attempt up to termination.
- For the CoSiT bottle run, 90.1 seconds covers arm motion only. The segment count includes gripper actions.
- Real-robot experience serves as an upper-bound reference. Its collection requires additional real trials and manual resets.

## Video prediction

[video_prediction.csv](video_prediction.csv) compares five methods across 191 test episodes. Wan2.2 and Cosmos use action adapters. [proxy_ablation.csv](proxy_ablation.csv) reports a separate comparison of five proxy representations. Compare proxy scores within the ablation.

| Setting | History supplied to the renderer | Scoring |
|:---|:---|:---|
| Single window | Recorded observations | 33-frame windows with a 16-frame stride and a final end-aligned window |
| Autoregressive | Generated observations after the initial frame | Frame metrics at source frames 6, 12, 18 and onward |

PSNR, SSIM, JEPA similarity and trajectory accuracy are higher-is-better metrics. Lower MSE and LPIPS indicate closer matches. All three views receive equal weight. The [evaluation settings](../configs/evaluation.yaml) specify frame alignment, cropping and metric parameters.

For example, replacing the robot-only proxy with full-scene RGB lowers single-window LPIPS from 0.1022 to 0.0916, a **10.4%** reduction. [See how the same grasp looks under five proxies](https://cyw-3d.github.io/projects/CoSiT/#object-motion).
