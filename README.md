# World Value Models for Robotic Manipulation (WVM)

**The Suboptimal-Value-Bench dataset is now open source.** [Explore all 800 trajectories on Hugging Face →](https://huggingface.co/datasets/255isWhite/suboptimal-value-bench)

[Paper](https://arxiv.org/abs/2606.24742) · [Project page](https://zh1hao.wang/wvm/)

## Suboptimal-Value-Bench

Suboptimal-Value-Bench evaluates whether robot value models recognize stalled or reversing task progress. It covers 15 tasks across AgileX, ARX and RoboSuite, with 400 hesitation and 400 retry trajectories.

**Human annotators carefully reviewed all 800 trajectories.** They verified the behavior type and the start and end frames of each suboptimal segment. We derived the per-frame value curves from these annotations using [Equations B.1–B.3](https://arxiv.org/pdf/2606.24742#page=13).

For the WVM evaluation on this benchmark, we used **one primary camera view per trajectory**. The release includes all **800 primary-view videos** plus **1,300 wrist-camera videos** of the same trajectories for future multi-view research.

| Embodiment | Primary view used in the paper | Additional views provided |
| --- | --- | --- |
| AgileX | `observation.images.cam_high` | `observation.images.cam_left_wrist`, `observation.images.cam_right_wrist` |
| ARX | `observation.images.cam_front_rgb` | `observation.images.cam_left_wrist_rgb`, `observation.images.cam_right_wrist_rgb` |
| RoboSuite | `observation.images.agentview` | `observation.images.wristview` |

See the [dataset card](https://huggingface.co/datasets/255isWhite/suboptimal-value-bench) for the task breakdown, annotation format and loading examples.

## WVM code

The WVM codebase is coming soon.
