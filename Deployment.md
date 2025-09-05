This page explains how to set up and run the **AI Models for Livestock Pose Estimation** project.  

---

## Hardware Requirements
- GPU recommended (≥8GB VRAM for training)  
- CPU (4 cores or more for preprocessing)  
- RAM ≥16GB  
- Disk space ≥10GB (datasets and models)  

---

## Software Requirements
- Python **3.10**  
- Virtual environment (recommended: `venv`)  
- Required Python packages (see `requirements.txt`)  

---

## Setting up a Virtual Environment

### 1. Clone the Repository
```bash
git clone https://github.com/Xv-yn/COMP3888_Capstone_Project
cd COMP3888_Capstone_Project
```

### 2. Create the Virtual Environment
```bash
python -m venv venv
```

### 3. Activate the Virtual Environment
- **Linux / macOS**
  ```bash
  source venv/bin/activate
  ```
- **Windows (PowerShell)**
  ```bash
  .\venv\Scripts\Activate
  ```

### 4. Install Dependencies
```bash
pip install -r requirements.txt
```

### 5. Done!
Your environment is now set up.

---

## Running the Application

Run the main script with an input image:

```bash
cd animal_action
python tools/top_down_video_det.py ./path/to/img [--no-skeleton]
```

### Examples
- **With skeleton overlay**  
  ```bash
  python tools/top_down_video_det.py examples/img3.png
  ```
- **Without skeleton overlay**  
  ```bash
  python tools/top_down_video_det.py examples/img3.png --no-skeleton
  ```

---

## Notes
- `--no-skeleton` hides the skeleton overlay if you only want the original detection.  
- Future updates will improve ease of use (e.g. one-line run command)
- See [Datasets](Datasets.md) for sample data to test.  


