This page explains how to **train and run inference** with the Spatial-Temporal Graph Convolutional Network (ST-GCN) for cow behavior classification.

**Repository Folder:**: [COMP3888_Capstone_Project/cow-detectection/cow_detectection/modeling/stgcn](https://github.com/Xv-yn/COMP3888_Capstone_Project/tree/main/cow-detectection/cow_detectection/modeling/stgcn)

## Overview

This module provides a minimal CLI for training and inference with an ST-GCN model.  
It classifies animal behaviors such as **Stand**, **Walk**, **Run**, **Lay**, and **Eat** from pose/keypoint sequences.

- `train.py` — trains an ST-GCN on pose/keypoint data.  
- `predict.py` — loads a trained Two-Stream Spatial Temporal Graph checkpoint and performs behavior classification.

It includes utilities to normalize keypoints to image size and scale before feeding them into the network.


## Usage

### Inference

`predict.py` will:

- Load a Two-Stream ST-GCN checkpoint (PyTorch `.pth`).  
- Accept a single pose input (from an image’s keypoints) as a NumPy array.

```bash
# Basic: predict from a saved NumPy file (e.g., pts.npy with shape (parts, dims) or (1, parts, dims))
python predict.py --model-path models/tsstg_checkpoint.pth \
                  --pose-file /path/to/pts.npy \
                  --image-width 1920 --image-height 1080 \
                  --device cpu
```

It returns the predicted label to stdout.

---

### Training

A sample command to train the model:

```bash
python train.py \
  --epochs 30 \
  --batch-size 32 \
  --device cuda
```

| Argument | Type | Default | Description | Simplified Meaning |
|-----------|------|----------|-------------|--------------------|
| `--epochs` | int | `10` | Number of training epochs. | How many passes over the dataset. |
| `--batch-size` | int | `32` | Batch size. | How many samples per training step. |
| `--device` | str | `cpu` | Compute device: `cpu` or `cuda`. | Where to run training. |
| `--model-type` | str | `onestream` | `onestream` or `twostream`. | Choose model variant. |

---

## Importing `infer` from another module

If your package layout includes `__init__.py` files, `infer` can be imported directly:

```python
import numpy as np
from predict import TSSTGInference

model_path = "models/tsstg_checkpoint.pth"
infer = TSSTGInference(model_path, device="cpu")

# pts: (parts, dims) or (1, parts, dims) or (frames, parts, dims); XY must be in pixel coords
pts = np.load("/path/to/pts.npy")
label = infer.infer(pts, image_size=(1920, 1080))
print(label)
```

---

## ST-GCN Model Architecture


![ST-GCN Architecture](https://github.com/Xv-yn/COMP3888_Capstone_Project/blob/main/cow-detectection/cow_detectection/modeling/stgcn/STGCN.png)

| Module | Description |
|--------|--------------|
| **Input** | Takes in sequences of spatial data over time (e.g., motion of joints). |
| **ST-Conv Block** | The “core engine” combining time and space. It uses Temporal and Spatial Convolutions to learn both motion and structure. |
| **Temporal Gated Convolution** | Learns how things change over time using 1D convolutions. The gating mechanism focuses on important changes. |
| **Spatial Graph Convolution** | Models relationships between connected nodes (e.g., body joints) using graph adjacency. |
| **GLU (Gated Linear Unit)** | Acts as a gate that filters relevant signals and blocks noise. |
| **1D Convolution** | Detects short-term temporal patterns. |
| **Output Layer** | Converts the learned spatio-temporal features into final predictions (e.g., Stand, Walk, Run, Lay, Eat). |

---

## Tips & Troubleshooting

- **Low accuracy:** ensure keypoint normalization matches image width and height.  
- **Shape mismatch:** check that input keypoints are in `(frames, parts, dims)` format.  
- **Training too slow:** reduce batch size or model type (`onestream` runs faster).  
- **Integration issue:** verify `.pkl` from HRNet matches ST-GCN input schema.

---