# CoastalVision – Beach Zone Classification System 🌊

## Overview
CoastalVision is a machine learning–based project designed to classify different beach zones using image data. The project focuses on identifying coastal regions such as dune, berm, and intertidal zones through image preprocessing and classification techniques. It aims to support coastal monitoring and environmental analysis by providing an automated and scalable solution.

## Problem Statement
Manual identification and monitoring of beach zones is time-consuming and prone to human error. There is a need for an automated system that can accurately classify coastal zones using image data to assist in coastal management and research.

## Solution
CoastalVision uses image preprocessing and machine learning techniques to classify beach zones. Images are processed to extract meaningful features, which are then used to train a Random Forest classifier for accurate zone prediction.

## Features
- Image preprocessing and feature extraction  
- Classification of beach zones (dune, berm, intertidal)  
- Machine learning–based prediction using Random Forest  
- Model evaluation using accuracy metrics and confusion matrix  
- Scalable design suitable for future hardware integration  

## Technologies Used
- Python  
- Scikit-learn  
- OpenCV  
- NumPy  
- Matplotlib  

## Dataset
The dataset consists of beach images collected from the Sandsnap source, representing different coastal zones. Images were preprocessed and labeled before training the model.

## Machine Learning Model
- Algorithm: Random Forest Classifier  
- Input: Preprocessed beach images with extracted features  
- Output: Predicted beach zone category  

## Workflow
1. Data collection and labeling  
2. Image preprocessing and feature extraction  
3. Model training using Random Forest  
4. Model evaluation and validation  
5. Preparation for real-world deployment  

## Results
The model achieved high classification accuracy and performed well across different beach zones. Performance was evaluated using accuracy scores and confusion matrices.

## Future Scope
- Integration with ESP32-CAM and GPS modules for real-time monitoring  
- Deployment as a web or mobile application  
- Expansion to additional coastal zone categories  
- Improvement using deep learning models  

## Author
Ruchi Kumari  
MCA Student, Amity University, Noida


