This page describes how to **run HRNet-W32 inference** for pose estimation on animal datasets (specifically AP-10K).  
HRNet is used as the **keypoint estimation module** after object detection (YOLOv8) and before action recognition (ST-GCN).

**Repository Folder:** [COMP3888_Capstone_Project/cow-detectection/cow_detectection/modeling/hrnet](https://github.com/Xv-yn/COMP3888_Capstone_Project/tree/main/cow-detectection/cow_detectection/modeling/hrnet)

## Overview

This repository provides a single-stage inference script for pose estimation using a pretrained HRNet-W32 model on the **AP-10K** dataset.

- `hrnet_inference.py` — runs keypoint extraction on pre-cropped animal images (from YOLOv8 or any detector).

This produces per-image skeleton predictions and saves all results to a serialized `.pkl` file for downstream use (e.g. ST-GCN).

## Usage

### Inference

`hrnet_inference.py` will:

- Load all cropped images from `data/input/`.
- Run HRNet pose estimation using pretrained weights (`weights/hrnet_w32_ap10k.pth`).

```bash
# Default usage
python hrnet_inference.py
```

### Output

The script will generate:

- **Keypoints per image** — stored as a list of dictionaries.
- **Visualization images** under `results/vis/`  
  - Green lines = skeleton connections  
  - Red dots = detected keypoints  
- **Consolidated keypoints file:**  
  - Saved as `results/keypoints.pkl` for downstream processing by ST-GCN.


## Model Details

### HRNet-W32 Model Architecture

![HRNet Architecture](https://github.com/Xv-yn/COMP3888_Capstone_Project/blob/main/cow-detectection/cow_detectection/modeling/hrnet/hrnet.png)

| Module | Description |
|--------|--------------|
| **Input** | The original image or feature map enters the network. |
| **Feature Maps (Top Row)** | The first branch keeps the **highest-resolution** features - preserving fine spatial details (edges, textures, small shapes). |
| **Feature Maps (Lower Rows)** | Each new row represents a **lower-resolution branch** that captures **broader, semantic context** (object shapes, regions). |
| **Horizontal Connections** | Show the **sequential flow** within each resolution - features are refined progressively. |
| **Diagonal / Vertical Connections** | Represent **multi-scale fusion**: each stage exchanges information across resolutions (high ↔ low). |
| **Output** | Combines all resolutions to produce a final high-resolution output rich in both detail and context. |

## Key Features

- High-Resolution Representation maintained throughout the network.  
- Multi-scale fusion ensures both detail and context awareness.  
- Pretrained on **AP-10K** — an animal pose dataset containing 10,000 annotated animal keypoint images.

## Typical Pipeline Integration

```
Original Image
   ↓
YOLOv8 Detection → Cropped Animal Image
   ↓
HRNet Inference → Keypoints + Skeleton
   ↓
ST-GCN → Behavior Classification
```

> HRNet acts as the *bridge* between object detection and behavioral understanding.

## Tips & Troubleshooting

- **Low Keypoint Accuracy:** ensure your cropped images include the full animal body.  
- **Runtime Errors:** verify HRNet weights are correctly located under `weights/hrnet_w32_ap10k.pth`.  
- **Integration with ST-GCN:** confirm that keypoint `.pkl` format matches expected input schema.
