[![CoSiT — Construct, Simulate, and Transfer for Real-to-Sim-to-Real Robot Manipulation](assets/teaser.jpg)](https://cyw-3d.github.io/projects/CoSiT/)

<p align="center">
  <a href="https://cyw-3d.github.io/projects/CoSiT/"><strong>Project page</strong></a> &nbsp; · &nbsp;
  <a href="https://arxiv.org/abs/2612.34071">Paper</a> &nbsp; · &nbsp;
  <a href="https://cyw-3d.github.io/projects/CoSiT/media/overview.mp4">Watch video</a> &nbsp; · &nbsp;
  <a href="https://cyw-3d.github.io/projects/CoSiT/#robot">Real-robot trials</a> &nbsp; · &nbsp;
  <a href="https://cyw-3d.github.io/projects/CoSiT/#demos">Video demos</a>
</p>

**Can a robot practice in simulation before it touches anything in the real world?** To wipe up a spill, our robot used 61 action segments without a trial record. With a record of its simulated trials, the same policy finished in **15**.

## How CoSiT works

1. **Construct.** A vision-language agent builds a reusable 3D scene from a real observation.
2. **Simulate.** The policy tries different strategies. A physics engine determines how objects move, and a video model renders the interaction from multiple cameras.
3. **Transfer.** The same policy uses its record of successes and failures alongside live camera views to guide the real robot. Its weights stay fixed.

[Try three grasps in the same scene](https://cyw-3d.github.io/projects/CoSiT/#demos) or [view examples from our dataset](https://cyw-3d.github.io/projects/CoSiT/#dataset) of 3,944 paired real and simulated episodes.

## On the real robot

| Four tasks combined | Without a trial record | With CoSiT | Reduction |
|:---|---:|---:|---:|
| Action segments | 121 | **46** | **62.0%** |
| Active execution time | 1,029.2 s | **621.1 s** | **39.7%** |

[Compare the runs side by side](https://cyw-3d.github.io/projects/CoSiT/#robot) for wiping a spill, placing a plush raccoon, pushing a box, and standing a bottle upright. Each task has one run per condition. Active time excludes exploration and resets. For the bottle task, the CoSiT time covers arm motion only.

## Explore the project

| Resource | What you can inspect |
|:---|:---|
| [Three grasps](examples/README.md) | Red cup, green cup and green packet in the same simulated workspace |
| [Dataset](docs/dataset.md) | How we pair recordings with replays and split scenes between training and testing |
| [Results](results/README.md) | Downloadable tables for real-robot transfer, video prediction and proxy ablations |
| [Evaluation settings](configs/evaluation.yaml) | Frame sampling, camera views and metric parameters |
| [Citation](CITATION.cff) | Citation details for arXiv:2612.34071 |
