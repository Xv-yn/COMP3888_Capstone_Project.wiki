
This page documents how to **train and run inference** with Ultralytics YOLOv8 for cattle detection — the first stage of our livestock pose estimation pipeline.

**Repository Folder:** [COMP3888_Capstone_Project/cow-detectection/cow_detectection/modeling/yolov8](https://github.com/Xv-yn/COMP3888_Capstone_Project/tree/main/cow-detectection/cow_detectection/modeling/yolov8)

---

## Overview

YOLOv8 is used as the **object detection module** to locate cattle in images before pose estimation (HRNet) and action recognition (ST-GCN).  
This repository provides two convenience scripts:

- `train.py` — trains a detector on a dataset in standard YOLO format  
- `predict.py` — runs inference on one image or all images in a folder  

> **Goal:** Provide a minimal, reproducible workflow with clear outputs and sensible defaults.

## Inference

`predict.py` allows quick inference on a single image or a folder.

### Example usage

```bash
# Single image
python predict.py /path/to/image.jpg

# All images in a folder
python predict.py /path/to/folder
```

**Default behaviour:**
- Loads weights from `weights/yolov8m.pt`
- Supports `.jpg`, `.jpeg`, `.png`, `.bmp`, `.tiff`, `.gif`
- Writes predictions (boxed images) under:
  ```
  yolov8/results/run/
  ```

## Training

A sample command for training:

```bash
python train.py /path/to/dataset   --weights weights/yolov8m.pt   --epochs 200   --batch 16   --imgsz 640   --name exp1
```

### Arguments

| Arguments     | Type | Default              | Description                                                                            | Simple                                                                       |
| ------------- | ---- | -------------------- | -------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `dataset_dir` | str  | — (required)         | Path to dataset directory (YOLO format).                                               | Folder where your images/labels live.                                        |
| `--weights`   | str  | `weights/yolov8m.pt` | Initial checkpoint to start from.                                                      | Which model to start from.                                                   |
| `--imgsz`     | int  | `640`                | Training image size (square). Common choices: 416, 640, 768.                           | How big to resize images.                                                    |
| `--epochs`    | int  | `100`                | Number of training epochs.                                                             | How many times all data is used to train.                                    |
| `--batch`     | int  | `16`                 | Batch size per step. Tune to fit your GPU memory.                                      | How many images to concurrenly train at once.                                |
| `--device`    | str  | `None`               | Compute device: `'0'` (GPU id), `'0,1'` (multi-GPU), `'cpu'`, `'mps'` (Apple Silicon). | Specifies waht hardware to use to train.                                     |
| `--project`   | str  | `results/training`   | Root folder for run outputs (weights, logs, plots).                                    | Top-level output folder.                                                     |
| `--name`      | str  | `run`                | Subfolder name for this run.                                                           | Folder name for this experiment.                                             |
| `--workers`   | int  | `8`                  | Dataloader worker threads. Reduce on Windows if you see hangs.                         | How many helpers to increase training speed (adjust based hardware).         |
| `--patience`  | int  | `50`                 | Early-stopping patience (epochs without val improvement).                              | Limit to stop early if training not improving.                               |
| `--seed`      | int  | `0`                  | Random seed for reproducibility.                                                       | Removes "randomness", keeps results repeatable. Like a minecraft world seed. |


### Memory Tips (GPU OOM)

If CUDA runs out of memory:
- Lower batch size (`--batch 8` or `--batch 4`)
- Use a smaller model (`--weights yolov8n.pt` or `yolov8s.pt`)
- Reduce image size (`--imgsz 512`)


### View Training Results

```bash
# Option A: point to run directory (contains results.csv)
python plots.py /path/to/results/training/exp1 --smooth 5

# Option B: point directly to results.csv
python plots.py /path/to/results/training/exp1/results.csv --smooth 5
```

This will write plots to  
`./results/training/exp1/plots/`

## Dataset Layout

YOLOv8 expects datasets in the following structure:

```
<dataset_root>/
  ├─ train/
  │   ├─ images/*.jpg|png|bmp|tif|tiff
  │   └─ labels/*.txt        # one file per image, "class cx cy w h"
  ├─ val/
  │   ├─ images/*.jpg|png|bmp|tif|tiff
  │   └─ labels/*.txt
  └─ data.yaml  (optional)
```

Each `.txt` label contains one object per line with:
```
<class_id> <x_center> <y_center> <width> <height>
```
(all normalized between 0 and 1)

## Importing `run_inference` from another module

If your project layout includes `__init__.py`, you can import and reuse the function directly:

```python
from ultralytics import YOLO
from cow_detectection.modeling.yolov8.predict import run_inference

model = YOLO("weights/yolov8m.pt")
output = run_inference(model, "/path/to/image.jpg")
```

> If `output_dir` is empty (`""` or `None`), it won’t save images; otherwise, it saves under the specified directory.

## YOLOv8 Model Architecture

![YOLOv8 Architecture](https://github.com/Xv-yn/COMP3888_Capstone_Project/blob/main/cow-detectection/cow_detectection/modeling/yolov8/YOLOv8.png)

| Module | Description |
|--------|--------------|
| **Input Image** | The original image (e.g., 640×640 pixels) used for detection. |
| **Backbone** | Acts as a *feature extractor*. Converts images into rich features. The SPPF layer captures both local and global context efficiently. |
| **Neck** | Performs *feature fusion* — merges multi-scale features using concatenation and convolution for better detection of small and large objects. |
| **Head** | Predicts bounding boxes, object classes, and confidence scores. YOLOv8 uses a decoupled head (separate branches for bbox and classification). |
| **Output** | Produces final detections after Non-Maximum Suppression (NMS). |

## Tips & Troubleshooting

- **Out of memory (OOM):** reduce batch size or image size.  
- **Low accuracy:** verify annotation format (center-x, center-y, width, height).  
- **Slow training:** lower `--workers` (especially on Windows).  
- **No GPU detected:** use `--device cpu` or check CUDA installation.  
