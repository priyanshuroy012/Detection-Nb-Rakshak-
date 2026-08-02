# Car Crash Detection Model
 # Dataset
-Training dataset: CAR-CRASH dataset sourced from Roboflow Universe. Validation set: 551 images, 551 instances across two classes: accident and non-accident. Data was split into train (70%), validation (20%), and test (10%) subsets with stratified sampling to maintain class balance.

# Architecture
Model: YOLO11s (small variant of YOLO11 series). Backbone: CSPDarknet with C3k2 and SPPF modules. The small variant was selected to balance accuracy and inference speed for real-time deployment. Pre-trained weights on COCO dataset provided the feature extraction foundation, with fine-tuning performed exclusively on crash-domain imagery.

# Training Configuration
Parameter	Value
Base Model	YOLO11s (ultralytics 8.4.18)
Training Environment	Google Colab, Tesla T4 GPU (14GB)
Epochs	50
Image Size	640 x 640
Batch Size	16
Optimizer	AdamW (default)
Learning Rate	0.01 (auto-scheduled)
Framework	PyTorch 2.1.0 + CUDA 12.8

# Validation Results
Class	Images	Instances	Precision	Recall	mAP50	mAP50-95
All	551	551	0.844	0.841	0.911	0.908
Accident	304	304	0.863	0.865	0.924	0.924
Non-Accident	247	247	0.824	0.818	0.898	0.892

Inference speed: 1.7ms preprocess + 10.4ms inference + 1.1ms postprocess = 13.2ms total per frame on Tesla T4 GPU (~75 FPS effective throughput).

# Assessment: 

-mAP50 of 91.1% and mAP50-95 of 90.8% place this model in the production-ready category by standard computer vision benchmarks. The accident class achieves higher precision (0.863) and recall (0.865) than the non-accident class, indicating the model is well-calibrated for the safety-critical detection task.



# Fire & Smoke Detection Model
# Dataset
-Training dataset combines three sources: D-Fire dataset (GitHub: gaiasd/DFireDataset) — outdoor fire and smoke in surveillance-style imagery, already in YOLO annotation format; Roboflow Universe fire-smoke detection collections; and supplementary Kaggle fire detection datasets. Combined dataset classes: fire (class 0), other (class 1, fire-like non-fire objects including streetlights and headlights), smoke (class 2). The ‘other’ class was retained to reduce false positive rates from visually similar road-environment objects.

# Architecture
Model: YOLOv8s. Same training pipeline as crash model. Separate model file maintained at models/fire/best.pt. Target benchmarks based on published D-Fire YOLOv8 results: mAP50 > 0.85 for fire class, mAP50 > 0.78 for smoke class.

# Class Design Rationale
# Class	What It Covers	Alert Behavior
--fire	Active flames 
— vehicle fires, roadside fires	SOS alert triggered
  smoke	Smoke clouds
— post-crash, engine fire	SOS alert triggered
  other	Fire-like but not fire 
— lights, glare, sunsets	Detected internally, no alert sent


#  Model Comparison & Combined System
Metric	Crash Model	Fire Model (Target)
Architecture	YOLO11s	YOLOv8s
mAP50	0.911	> 0.850
mAP50-95	0.908	> 0.800
Precision	0.844	> 0.830
Recall	0.841	> 0.850
GPU Inference	10.4ms	~12ms (estimated)
CPU Inference (ONNX)	~300-500ms	~300-500ms
Classes	accident, non-accident	fire, smoke, other
Dataset Size	551 validation images	~5,000+ combined images
