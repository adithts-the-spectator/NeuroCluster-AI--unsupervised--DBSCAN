# NeuroCluster-AI--unsupervised--DBSCAN
NeuroCluster AI is an unsupervised machine learning project that uses DBSCAN clustering to analyse stroke patient data, identify patterns in patient profiles, and explore similarities in health characteristics and historical stroke cases.
# 🧠 NeuroCluster AI
### Stroke Patient Clustering Using DBSCAN

**NeuroCluster AI** is an unsupervised machine learning project that applies **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)** to stroke patient data.

The project aims to discover hidden patterns and similarities among patient profiles based on demographic information and health-related characteristics. It also examines how historical stroke cases are distributed across the discovered clusters.

## 🎯 Project Objectives

- Analyse stroke patient data using unsupervised learning.
- Identify groups of patients with similar health profiles.
- Discover dense patient groups using DBSCAN.
- Identify unusual or unclassified patient profiles.
- Compare health characteristics across clusters.
- Explore historical stroke distribution within the clusters.

## 📊 Dataset

The project uses the Stroke Prediction Dataset.

**Dataset source:** [Hugging Face – Stroke Prediction Dataset](https://huggingface.co/datasets/Nnaodeh/Stroke_Prediction_Dataset)

The dataset contains patient information such as:

- Age
- Gender
- Hypertension
- Heart Disease
- Average Glucose Level
- BMI
- Smoking Status
- Work Type
- Residence Type
- Historical Stroke Status

## ⚙️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🧪 Methodology

### 1. Data Collection
Load the stroke dataset using Pandas.

### 2. Data Preprocessing
- Handle missing numerical values using median imputation.
- Handle missing categorical values.
- Encode categorical variables using One-Hot Encoding.
- Remove unnecessary ID and stroke columns from clustering features.
- Standardize the features using StandardScaler.

### 3. K-Distance Analysis
Generate a K-distance graph to help select a suitable EPS radius for DBSCAN.

### 4. DBSCAN Clustering
Apply DBSCAN with the selected parameters:

- **EPS:** 0.5
- **Min Samples:** 5

### 5. Cluster Analysis
Identify:
- Core Patients
- Border Patients
- Noise Patients

### 6. Visualization
Use PCA to visualize the high-dimensional patient clusters in a two-dimensional graph.

### 7. Health Profile Analysis
Compare clusters based on:
- Average Age
- Average Glucose Level
- Average BMI
- Hypertension Rate
- Heart Disease Rate

### 8. Historical Stroke Comparison
Examine the percentage of historical stroke cases within each cluster.

## 📈 Project Outputs

1. Dataset overview and missing-value analysis.
2. K-distance graph for EPS selection.
3. DBSCAN clustering results.
4. Core, Border and Noise patient distribution.
5. Two-dimensional patient clustering visualization.
6. Patient distribution across clusters.
7. Cluster-wise health profile comparison.
8. Historical stroke percentage comparison.

## 🚀 How to Run

1. Clone this repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn jupyter
   ```

3. Open the notebook:

   ```bash
   jupyter notebook
   ```

4. Run `newproject.ipynb` cell by cell.

## 🔍 Key Learning Outcomes

- Understanding unsupervised machine learning.
- Implementing density-based clustering.
- Working with real-world healthcare datasets.
- Applying data preprocessing and feature scaling.
- Interpreting core, border and noise points.
- Analysing and visualizing patient clusters.

## ⚠️ Disclaimer

NeuroCluster AI is an educational machine learning project. It identifies patterns and similarities in historical patient data. It does not diagnose stroke, predict individual stroke risk, or replace professional medical evaluation.

## 👨‍💻 Project

**Project Name:** NeuroCluster AI  
**Algorithm:** DBSCAN  
**Learning Type:** Unsupervised Machine Learning  
**Domain:** Healthcare Analytics
