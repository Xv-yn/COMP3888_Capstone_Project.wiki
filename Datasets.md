This page describes the datasets used for **AI Models for Livestock Pose Estimation**.  
Datasets provide the annotated images required for training, validating, and testing our pose estimation models.

---

## 1. CattlePoseEstimationDataset
- **Source:** [Hugging Face – CattlePoseEstimationDataset](https://huggingface.co/datasets/gtsaidata/CattlePoseEstimationDataset)  
- **Description:** Contains annotated images of cattle with **12 body keypoints** (e.g., nose, eyes, hooves, tail). Stored in **COCO format**.  
- **Use Case:**  
  - Ideal for training pose estimation models (YOLOv8, DeepLabCut, HRNet).  
  - Provides sufficient keypoint detail for mapping behaviours like lying, standing, and walking.  

---

## 2. CattleEyeView Dataset
- **Source:** [GitHub – CattleEyeView](https://github.com/AnimalEyeQ/CattleEyeView)  
- **Description:** Top-down view cattle dataset collected via surveillance. Supports **multi-task learning** (pose estimation, tracking, counting).  
- **Use Case:**  
  - Useful for overhead monitoring scenarios (barns, yards).  
  - Provides real-world data for behaviour classification in crowded environments.  

---

## 3. Cattle Side Pose Dataset
- **Source:** [Roboflow – Cattle Side Pose](https://universe.roboflow.com/shi-wei-hao/cattle_side_pose/dataset/2)  
- **Description:** Side-view cattle dataset with labelled poses. Focuses on **side-profile body orientation**, useful for behaviour classification.  
- **Use Case:**  
  - Complements top-down datasets by providing **lateral view information**.  
  - Supports pose estimation models where animal orientation is critical.  
  - Can improve robustness when combining multiple viewpoints.  

---

## Data Handling
- **Annotation Tools:** CVAT, LabelMe – for checking/adding keypoints.  
- **Preprocessing:** Resize, normalize, and augment images (flip, rotate, etc.).  
- **Splits:** Training / Validation / Test (to ensure unseen test performance).  
### Action Recognition Labeling Definition and Example:
 | **Behaviour** | **Definition / Pose Characteristics** | **Example (Annotated Frame)** |
|----------------|----------------------------------------|--------------------------------|
| **Standing** | Animal remains stationary with all four legs extended and bearing weight; spine nearly horizontal, head raised above shoulder line. | 
<img width="386" height="454" alt="image" src="https://github.com/user-attachments/assets/dce95b60-6696-4731-a60b-1a3f7a2214c7" />
 |
| **Lying** | Torso and legs resting on the ground; body mostly horizontal with folded or extended limbs. | <img width="715" height="474" alt="image" src="https://github.com/user-attachments/assets/d9f4ceb6-054d-4f93-8130-a5da1428782f" /> |
| **Walking** | Animal in forward motion with at least one hoof lifted; body slightly tilted, indicating stride movement. | <img width="843" height="474" alt="image" src="https://github.com/user-attachments/assets/c67b5617-882b-49bf-8c89-19cf05de4957" /> |
| **Eating** | Head bent downward toward feed trough or ground, neck angle >30° below spine line. |<img width="440" height="245" alt="image" src="https://github.com/user-attachments/assets/70a016e8-6470-4d9a-a6e2-5da39cec98f5" /> |

---

## Planned Analysis
For each dataset, we will document:  
- Number of images and animals  
- Image resolution and quality  
- Keypoint coverage and consistency  
- Train/validation/test split ratios  
- Challenges (e.g., occlusion, multiple animals per image, side vs. top view differences)  

***
