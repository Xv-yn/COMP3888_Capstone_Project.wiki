This page describes the main **frameworks and tools** used in the AI Models for Livestock Pose Estimation project.  
These technologies support training, evaluation, and deployment of pose estimation models.

## Deep Learning Frameworks

### [PyTorch](https://pytorch.org/)
- Core deep learning framework used for model training and inference.  
- Flexible and widely adopted in research.  
- Supports GPU acceleration and rapid prototyping.  

### [TensorFlow](https://www.tensorflow.org/)
- Alternative framework explored for benchmarking and comparison.  
- Strong ecosystem for deployment and model optimization.  

---

## Object Detection & Pose Estimation

### [YOLOv8](https://github.com/ultralytics/ultralytics)
- State-of-the-art object detection framework from Ultralytics.  
- Supports **keypoint estimation** in addition to detection.  
- Lightweight and efficient, suitable for real-time applications.  

### [DeepLabCut](https://github.com/DeepLabCut/DeepLabCut)
- Specialized toolkit for animal pose estimation.  
- Widely used in scientific research for keypoint labeling and training.  
- Allows transfer learning from pre-trained human/animal models.  

---

## Supporting Tools

- **OpenCV** – Image preprocessing, visualization, and video handling.  
- **CVAT / LabelMe** – Annotation tools for checking and refining datasets.  
- **YOLOX** – Additional backbone tested for pose/keypoint detection.  
- **MMCV / MMPose** – OpenMMLab ecosystem modules for model experimentation.  

---

## Why These Technologies?

- **PyTorch & TensorFlow** → flexibility + deployment readiness.  
- **YOLOv8** → strong real-time detection and pose estimation performance.  
- **DeepLabCut** → optimized for animals, supports fine-grained behaviour mapping.  
- **Supporting tools** → streamline preprocessing, annotation, and testing.  
