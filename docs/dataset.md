# Paired real and simulated episodes

Each episode pairs a DROID recording with a synchronized reconstruction. The two external cameras show the workspace. The wrist camera moves with the gripper and gives a closer view of contact.

| Split | Scene groups | Episodes |
|:---|---:|---:|
| Train | 778 | 3,753 |
| Test | 41 | 191 |
| **Total** | **819** | **3,944** |

All episodes from a scene group stay in one split. The 1,358,436 synchronized time steps cover 25.16 hours at 15 fps, counting each instant once across the three views.

## What makes a pair useful?

The reconstruction follows the observed interaction. For example, if a recorded grasp misses, a useful replay also leaves the object on the table. A replay that lifts it would teach the renderer the wrong outcome.

Reviewers check when contact or release occurs, where the object sits relative to the gripper, and how that relationship changes during a hold. A task can fail and still provide a useful pair.

## Reading the videos

- [Paired examples](https://cyw-3d.github.io/projects/CoSiT/#dataset) show the real recording above a simulated replay.
- [Three grasps](../examples/README.md) show a physical proxy above the corresponding model prediction. The action changes while the starting scene stays fixed.
