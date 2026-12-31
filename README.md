# POSE_OneStage_EDPose

**PAI-SG Phase 11 `ED-Pose` - first-pass (S) check passed: it runs and does better than a simple reference on simple data**

Part of the Physical AI Spider Grid (PAI-SG) of the Statera Working Group. **S level**: one fixed setting, no tuning, judged on seed 777, small controlled data. It is not a benchmark and not evidence for a robot, a Jetson or a driving stack.

## Status

| item | function (Taxonomy) | learning paradigm | evidence_level | S verdict (seed 777) | value (seed 777) | seeds passed |
|---|---|---|---|---|---|---|
| ED-Pose | `perception.pose_keypoint` | supervised | from_scratch, S budget | pass | 0.870 | 8 / 8 |

## Method

Boxes are decoded first, then joints as local queries that start inside each box. Reference: the mean pose placed on the TRUE centre and height of every figure (information the model does not get); minimum = reference + 0.10, fixed before the runs.

This is a **light re-implementation of the core idea** written for this check (small network, short schedule), not the authors' code and not a reproduction of the paper's numbers.

Paper: Yang et al., Explicit box detection unifies end-to-end multi-person pose estimation, ICLR 2023

## Results

Data: synthetic articulated figures drawn on textured background (no human images); 512 fixed test images with 1-3 figures (128x192).

Value: joint F1: joints within 10 % of the figure height, figures matched one to one, extra figures count as errors.

| seed | run | value | reference | minimum | loss first 10 % -> last 10 % | S verdict |
|---|---|---|---|---|---|---|
| 777 | `pp_edpose` | 0.870 | 0.672 | 0.772 | 5.198 -> 1.127 | pass |
| 778 | `pp_edpose_s778` | 0.960 | 0.671 | 0.771 | 5.628 -> 0.550 | pass |
| 779 | `pp_edpose_s779` | 0.956 | 0.673 | 0.773 | 5.499 -> 0.550 | pass |
| 780 | `pp_edpose_s780` | 0.912 | 0.671 | 0.771 | 4.678 -> 0.827 | pass |
| 781 | `pp_edpose_s781` | 0.990 | 0.674 | 0.774 | 4.099 -> 0.303 | pass |
| 782 | `pp_edpose_s782` | 0.953 | 0.672 | 0.772 | 4.417 -> 0.548 | pass |
| 783 | `pp_edpose_s783` | 0.968 | 0.673 | 0.773 | 4.347 -> 0.499 | pass |
| 784 | `pp_edpose_s784` | 0.965 | 0.672 | 0.772 | 3.232 -> 0.553 | pass |

All 8 finished seeds: mean 0.947, range 0.870 - 0.990 (failed runs included).

![training loss](curve.png)

<details><summary>Details of the seed-777 run</summary>

| key | value |
|---|---|
| params | 3047085 |
| bs | 16 |
| simple_reference | 0.6718 |
| train_min | 9.9 |
| peak_vram_gb | 1.1 |

</details>

Synthetic data only: this says nothing about accuracy on real images or on COCO, BOP or hand benchmarks.

S rule: completed; mean training loss of the last 10 % of the steps <= 0.8 x the first 10 %; value >= minimum. All limits were fixed before the runs.

## Weights

Release v1.0: `pp_edpose_model.pth` (12.3 MB), SHA-256 `73dc597f5e573a99b49f1e3ee8e203f2d699f6fad89e994ac9e25a2fa8332939`.

## Reproduce

```bash
export P2_ROOT=$PWD/work && mkdir -p $P2_ROOT/datasets   # put the data named above in $P2_ROOT/datasets
cd code
P2_SEED=777 python p11_pose2.py --model edpose --name pp_edpose
python s_table.py
```

Environment: RTX 4070 Laptop 8 GB, Ubuntu, PyTorch 2.5.1 + CUDA 12.4. Code license: MIT.
