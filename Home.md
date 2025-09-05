# AI Models for Livestock Pose Estimation

Welcome to the project wiki for **AI Models for Livestock Pose Estimation**.  
This project applies deep learning and computer vision to automatically detect livestock (cattle) poses and classify behaviours such as standing, lying, walking, and feeding.  
The outcome will be a working system that supports **livestock health monitoring** and **precision farming**.

---

## Background
Traditional livestock monitoring relies on human observation, which is subjective, time-consuming, and error-prone.  
With advances in **deep learning** and **pose estimation**, it is now possible to detect keypoints on animal bodies and map them to behaviours automatically.  
This project leverages those methods to deliver a usable, efficient, and accurate system for cattle monitoring.

---

## Project Aim
To design and implement an **automated pose estimation system** that:
- Detects cattle from images
- Evaluates their poses and classifies behaviours
- Supports livestock health and welfare monitoring
- Enables precision livestock farming

---

## Objectives (SMART)
- **Specific** – Build a pose estimation system linking cattle poses to behaviours (standing, lying, walking, feeding).  
- **Measurable** – Achieve **≥90% accuracy** on unseen test data.  
- **Achievable** – Use public datasets and open-source frameworks (YOLOv8, DeepLabCut, PyTorch).  
- **Relevant** – Directly supports farmers in monitoring cattle well-being.  
- **Time-bound** – Deliver prototype by **Week 7** and final system by **Week 12**.  

---

## Success Criteria
- Functional real-time demo with behaviour classification  
- Accuracy ≥90% on test data  
- Clear documentation: User Guide, Technical Report, Dataset Report, Literature Review  
- Deployment script for one-line installation  
- Positive feedback from supervisors/clients on usability  

---

## Deliverables
- **Survey & Literature Review** (≥5 related works)  
- **Experiment Setup Document** (species, computing resources, timeline)  
- **Dataset Report** (statistics, train/test splits, rationale)  
- **Methodology Report** (approach, models, mapping behaviours)  
- **User Guide** (installation, usage, FAQ)  
- **Technical Report** (challenges, limitations, future work)  
- **System Demo** (real-time detection interface + source code)  

---

## Scope
**In Scope:**
- Pose estimation for cows (MVP; possible extension to sheep/pigs)  
- Input: PNG/JPEG/JPG images  
- Keypoint-based classification (lying, standing, walking, feeding)  
- Model training, evaluation, and demo interface using public datasets  

**Out of Scope:**
- Multi-species detection in one run  
- Animals other than cows, sheep, pigs  
- Video input files (image-only supported)  
- Production-scale streaming or deployment  
- Hardware-specific solutions (IoT, cameras)  
- End-user applications (e.g., mobile apps)  
- Predictive analytics beyond behaviour mapping  

---

## Milestones
- **Week 3 (24/08):** Literature review and scope finalised  
- **Week 4 (27/08):** Scope presentation to supervisor  
- **Week 5 (07/09):** Dataset analysis and annotation complete  
- **Week 6 (10/09):** Prototype (pose detection + behaviour mapping) demo  
- **Week 9 (12/10):** Model refinement and real-time testing  
- **Week 11 (21/10):** Draft reports and user guide  
- **Week 12 (28/10):** Final demo + submission  

---

## Roles (XP Methodology)
In our project, **XP roles rotate week by week** so that every team member has the chance to experience different responsibilities.  
This approach spreads leadership and quality assurance tasks across the group and avoids relying on just one person.  

| Week | Tracker   | Manager   | Customer Liaison | Programmer(s)         | Tester   | Doomsayer |
|------|-----------|-----------|------------------|-----------------------|----------|-----------|
| 2    | Theo      | Benjamin  | Elwood           | Ulli & Tommy          | Raymond  | Alice     |
| 3    | Tommy     | Elwood    | Ulli             | Benjamin & Raymond    | Alice    | Theo      |
| 4    | Ulli      | Raymond   | Tommy            | Elwood & Alice        | Theo     | Benjamin  |
| 5    | Raymond   | Alice     | Benjamin         | Theo & Elwood         | Ulli     | Tommy     |


### Why Rotate Roles?

- **Shared experience**: every member gains practice in leadership, testing, customer communication, and programming.  
- **Resilience**: no single point of failure if someone is absent.  
- **Balanced workload**: responsibilities are distributed fairly across the team.  
- **XP alignment**: supports XP values of communication, feedback, and collective ownership.  


---

## Resources
- **Datasets**  
  - [CattlePoseEstimationDataset](https://huggingface.co/datasets/gtsaidata/CattlePoseEstimationDataset)  
  - [CattleEyeView Dataset](https://github.com/AnimalEyeQ/CattleEyeView)  

- **Open Source Code**  
  - [DeepLabCut](https://github.com/DeepLabCut/DeepLabCut)  
  - [YOLOv8 Keypoint Detection](https://github.com/ultralytics/ultralytics)  

- **Tools & Frameworks**  
  - Python, PyTorch/TensorFlow, OpenCV  
  - Annotation tools: CVAT, LabelMe  

---

## Wiki Navigation
- [Project Scope](Project-Scope.md)  
- [XP Roles & Responsibilities](XP-Roles.md)  
- [Datasets](Datasets.md)  
- [Meeting Logs](Meeting-Logs.md)  
- [Development Notes](Development-Notes.md)  

---