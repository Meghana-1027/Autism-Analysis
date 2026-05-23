# Autism Detection using MRI Scans

An advanced multimodal deep learning framework for Autism Spectrum Disorder (ASD) diagnosis using structural MRI (sMRI) and functional MRI (fMRI) data from the ABIDE-I dataset.

---

## Overview

This project proposes a dual-stream multimodal architecture that combines structural and functional MRI data for accurate and interpretable ASD diagnosis. The framework integrates:

* Deep learning
* Ensemble learning
* Unsupervised clustering
* Explainable AI (XAI)

The system extracts latent representations from MRI data using a self-supervised autoencoder and performs classification using an ensemble of machine learning and deep learning models.

---

## Features

* Dual-stream autoencoder architecture for multimodal MRI analysis
* ASD diagnosis using sMRI and fMRI data
* PCA-based dimensionality reduction
* Ensemble classification using:

  * Deep Neural Network (DNN)
  * Random Forest (RF)
  * XGBoost
  * Logistic Regression meta-classifier
* Unsupervised clustering using:

  * K-Means
  * Agglomerative Clustering
* Explainable AI using SHAP
* t-SNE latent space visualization
* ROC analysis and confusion matrix evaluation

---

## Dataset

### ABIDE-I Dataset

The project uses the Autism Brain Imaging Data Exchange I (ABIDE-I) dataset.

* Total MRI samples: 1112
* Includes:

  * Structural MRI (sMRI)
  * Functional MRI (fMRI)

Dataset Link:
[ABIDE-I Dataset](https://fcon_1000.projects.nitrc.org/indi/abide/?utm_source=chatgpt.com)

---

## Methodology

### 1. Data Preprocessing

#### sMRI preprocessing

* N4 bias field correction
* Skull stripping
* MNI152 spatial normalization
* Resizing
* Z-score normalization

#### fMRI preprocessing

* Temporal averaging
* Functional connectivity extraction
* ROI signal extraction
* Normalization

---

### 2. Feature Extraction

Extracted features include:

* Mean
* Standard deviation
* Minimum
* Maximum
* Variance
* Median
* Interquartile Range (IQR)
* Percentage of active voxels

PCA is applied for dimensionality reduction.

---

### 3. Dual-Stream Autoencoder

The proposed architecture contains:

* Parallel sMRI and fMRI streams
* Dense layers
* Batch normalization
* Dropout regularization
* 32-dimensional latent vector bottleneck

The model learns compact latent representations from multimodal MRI data.

---

### 4. Unsupervised Learning

Performed clustering using:

* K-Means Clustering
* Agglomerative Clustering

Visualizations:

* t-SNE maps
* Cluster difference maps

---

### 5. Supervised Ensemble Learning

The latent vectors are used for classification with:

* Deep Neural Network (DNN)
* Random Forest
* XGBoost

Final predictions are generated using:

* Logistic Regression meta-classifier

---

## Results

| Metric   | OOF (5-Fold CV) | Hold-Out Set |
| -------- | --------------- | ------------ |
| Accuracy | 94.24%          | 92.83%       |
| F1 Score | 89.74%          | 87.69%       |
| AUC      | 0.9789          | 0.9781       |

### Individual Model Performance

| Model         | Accuracy |
| ------------- | -------- |
| DNN           | 92.72%   |
| Random Forest | 92.09%   |
| XGBoost       | 92.17%   |

---

## Explainable AI (XAI)

SHAP (SHapley Additive exPlanations) was implemented to:

* Interpret ensemble predictions
* Analyze latent feature importance
* Understand model contributions

---

## Tech Stack

* Python
* TensorFlow
* Scikit-learn
* OpenCV
* XGBoost
* NumPy
* Pandas
* Matplotlib
* SHAP

---

## Project Architecture

The workflow includes:

1. MRI preprocessing
2. Feature extraction
3. PCA and feature scaling
4. Dual-stream autoencoder
5. Latent vector extraction
6. Clustering and classification
7. Visualization and interpretability

---

## Future Improvements

* Increase labeled MRI datasets
* Subject-level MRI segmentation
* Improve generalization across sites
* Extend framework for:

  * ADHD detection
  * Depression analysis
  * Other neurological disorders

---

## Research Contribution

This project demonstrates that combining:

* multimodal MRI,
* ensemble learning,
* self-supervised feature extraction,
* and explainable AI

can provide an accurate, reliable, and interpretable framework for automated ASD diagnosis.

---

## Authors

* Meghana Tanikella
* U. Deekshitha
* Dr. B. U. Anu Barathi

Department of Computer Science and Engineering
Sathyabama Institute of Science and Technology

---

## License

This project is intended for academic and research purposes.
