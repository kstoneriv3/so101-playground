# First Python exercise · Where is the gripper?

Imagine that the policy requests an almost closed gripper. Can the task manager declare an empty grasp? Look at a real recording before choosing a rule.

In [this SO-101 dataset](https://huggingface.co/datasets/happinessss/so101-pick-place), a person moved a leader while a follower picked up a block. Each row pairs a requested position (`action`) with a measured position (`observation.state`). The first five numbers are angles in degrees. The last is gripper opening as a percentage. These conventions belong to this dataset.

## Try it

Save the block as `inspect_grasp.py` and run `uv run inspect_grasp.py` with [uv](https://docs.astral.sh/uv/). It downloads one pinned table of about 834 KiB plus the Python dependency on first use. It reads no camera, video or serial port.

```python
# /// script
# requires-python = ">=3.11"
# dependencies = ["pyarrow==26.0.1"]
# ///
from hashlib import sha256
from io import BytesIO
from statistics import median, quantiles
from urllib.request import urlopen

import pyarrow.parquet as pq

revision = "ac664c3d76f8e84db54a2b5e2f958603f1e1341b"
url = (
    "https://huggingface.co/datasets/happinessss/so101-pick-place/"
    f"resolve/{revision}/data/chunk-000/file-000.parquet"
)
with urlopen(url, timeout=30) as response:
    data = response.read()
if sha256(data).hexdigest() != "fb4c298539d71df34d275f7bf0424ab3f1fda4e7603ba9839ed6da794bbce68e":
    raise ValueError("The dataset file has changed")

rows = pq.read_table(BytesIO(data)).to_pylist()
print(len(rows), "frames in", len({r["episode_index"] for r in rows}), "episodes")
example = next(r for r in rows if r["episode_index"] == 0 and r["frame_index"] == 360)
print(f"At {example['timestamp']:.1f} s, requested {example['action'][5]:.1f}% "
      f"and measured {example['observation.state'][5]:.1f}% open.")

names = ["shoulder pan", "shoulder lift", "elbow flex", "wrist flex", "wrist roll", "gripper"]
for i, name in enumerate(names):
    gaps = [abs(r["action"][i] - r["observation.state"][i]) for r in rows]
    p95 = quantiles(gaps, n=100, method="inclusive")[94]
    print(f"{name:14} median {median(gaps):5.2f}   p95 {p95:5.2f}")
```

## What the data show

At 12 seconds in episode 0, the operator requested **1.2% open**. The follower measured **19.4% open**. Contact with the block could explain the gap. This row alone cannot establish that the grasp succeeded.

Across 18,221 frames in 50 episodes, the absolute difference between the two fields in the same row is as follows. Each frame has equal weight, so long episodes contribute more. The 95th percentile is the value at or below which roughly 95% of these differences fall.

| Measurement | Median | 95th percentile |
| --- | ---: | ---: |
| Shoulder pan | 0.53° | 2.46° |
| Shoulder lift | 0.92° | 9.89° |
| Elbow flex | 2.73° | 7.47° |
| Wrist flex | 1.05° | 7.82° |
| Wrist roll | 0.44° | 1.32° |
| Gripper opening | 0.99 percentage points | 19.38 percentage points |

The recorded target may differ from the command actually sent after limiting. Sampling order, movement, delays and contact all contribute. **Do not use these numbers to set stopping distances, servo accuracy or safety margins.** All 50 episodes have the same instruction, so they cannot establish language following either.

## Extend the exercise

1. Plot both gripper traces for episode 0 from 8 to 18 seconds. Mark where they separate and where they meet again. Use the dataset viewer to check the corresponding wrist image.
2. Load the [SO-101 model](https://github.com/TheRobotStudio/SO-ARM100/blob/main/Simulation/SO101/README.md) in MuJoCo. Check the arm's zero convention before converting degrees to radians. The model documentation flags a separate gripper mapping. Keep the jaw fixed in the first replay if that mapping is unknown.
3. Compute the elbow and gripper locations from measured joints at each frame. Repeat with requested joints and compare the paths. Label any unverified calibration assumptions. Never send these recorded positions to hardware.

[Back to the plan](../README.md) · [Design the first experiment](experiments.md)
