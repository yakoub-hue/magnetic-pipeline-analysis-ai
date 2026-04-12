# magnetic-pipeline-analysis-ai
Project Overview

This project was developed in collaboration with an industrial partner, focusing on the automation of underground pipeline detection using magnetic field data.
The objective is to design machine learning and physics-based approaches capable of extracting key information from multi-channel magnetic maps.
According to the project specification , the goal is to assist non-expert operators in analyzing complex magnetic signals and making reliable decisions in real-world conditions.

 Tasks :

The project is structured into four main tasks:

 Task 1 — Pipeline Detection

Binary classification:

Detect whether a pipeline is present or not
Output: 0 (no pipe) / 1 (pipe)

 Task 2 — Magnetic Width Estimation

Regression problem:

Estimate the effective width of the magnetic field influence
Target range: 5m – 80m
Goal: MAE < 1m

 Task 3 — Current Intensity Classification

Binary classification:

Determine if the injected current is sufficient
Focus on minimizing false negatives

 Task 4 — Parallel Pipeline Detection

Advanced classification:

Detect presence of multiple parallel pipelines
More complex spatial reasoning

 Data Description:
 
Multi-channel magnetic images (4 channels: Bx, By, Bz, Norm)
Variable resolution: from 150×150 to 4000×3750
1 pixel = 0.2 meters
Data includes synthetic + real measurements
 
 Methodology:

The project combines:

Deep Learning models (CNN, EfficientNet)
Classical ML (XGBoost)
Signal processing techniques
Physics-inspired geometric modeling
 
 Key Contribution:

A geometric pipeline was developed for Task 2 (width estimation):

Global axis detection (PCA)
Rotation alignment
Raster scan analysis
Robust width estimation via median

This approach significantly outperforms learning-based baselines.

 Results:
 
MAE (straight pipelines): 0.334 m
R²: 0.981
Best performance among all tested methods

 Limitations:

Lower performance on curved pipelines
Partial data coverage

 Tech Stack:
 
Python
PyTorch
NumPy / OpenCV
Scikit-learn
XGBoost
