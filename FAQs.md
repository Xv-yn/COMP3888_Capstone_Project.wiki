# 🐄 Frequently Asked Questions (FAQs)

---

### 1. How do I set up the environment?

Run the following commands in your terminal:

```bash
conda create -n cow-detection python=3.10 -y
conda activate cow-detection
make requirements
```

This installs all dependencies from requirements.txt.
If make is not available, run manually:
```bash
pip install -r requirements.txt
```
### 2. How do I run the demo?

To execute the full detection → pose → behaviour recognition pipeline on an image:

```bash
python predict_pipeline.py --option 3 --path examples/cow1.jpg --device cpu
```

Options:
```
--option 1: YOLO only (object detection)
```
```
--option 2: YOLO + HRNet (pose estimation)
```
```
--option 3: YOLO + HRNet + ST-GCN (behaviour classification)
```

Output images with bounding boxes and skeletons will be saved in the ```/outputs/``` folder.

### 3. How can I disable the skeleton overlay?

Add the ```--no-skeleton``` flag when running the command:
```
python predict_pipeline.py --option 3 --path examples/cow1.jpg --no-skeleton
```

This will show only the raw detection results without pose overlays.

### 4. What image formats are supported?
```
- .jpg 
- .jpeg
- .webp
- .bmp
- .png
```
### 5. What hardware do I need?

The project runs on both CPU and GPU.

**Recommended specs:**
- CPU: Intel i7 or higher  
- GPU: NVIDIA RTX 3060 or higher  
- RAM: 8 GB minimum  

**Average performance:**
- ~0.84 seconds per frame (CPU)  
- ~35 FPS (GPU, RTX 4070)

---

### 6. Common errors and how to fix them

| **Issue** | **Cause** | **Fix** |
|------------|------------|----------|
| `ModuleNotFoundError` | Missing dependency | Run `make requirements` again |
| Low FPS | Running on CPU | Use `--device 0` to switch to GPU |
| Black output frame | Invalid image path | Check that `--path` points to an existing image |
| `Permission denied` | No write access to output folder | Run as administrator or change directory permissions |

---

### 7. Where can I find documentation and benchmarks?
- Documentation:
- [YOLOv8: Training & Inference](https://github.com/Xv-yn/COMP3888_Capstone_Project/wiki/YOLOv8:-Training-&-Inference)
- [HRNet: Keypoint Estimation (AP-10K)](https://github.com/Xv-yn/COMP3888_Capstone_Project/wiki/HRNet-%E2%80%90-Keypoint-Estimation-(AP%E2%80%9010K))  
- [ST-GCN: Action Recognition](https://github.com/Xv-yn/COMP3888_Capstone_Project/wiki/ST%E2%80%90GCN:-Action-Recognition)
- [User Guide](https://github.com/Xv-yn/COMP3888_Capstone_Project/wiki)  


---

###  8. Who do I contact for support?

- **Technical issues:** Open a GitHub Issue with your error log and steps to reproduce.  

---

**Last updated:** Week 11, Semester 2 2025  
**Maintainers:** Elwood • Benjamin • Raymond • Tommy • Alice • Theo