# Keras Model Architecture Comparison (Deep Learning Mid-Exam)

This project is a submission for the Deep Learning Mid-Exam (UTS). It focuses on building, training, and evaluating four different neural network architectures for a regression task, comparing the performance of Keras's Sequential and Functional APIs.

## 🧠 Overview
The core objective is to predict a continuous value (implied by the R² metric) using the `dataset_1B.parquet` file. Four models are built and compared:
1.  **Sequential (Baseline)**
2.  **Sequential (Modified)**
3.  **Functional (Baseline)**
4.  **Functional (Modified)**

The project evaluates their performance based on R-squared (R²) scores on training, validation, and testing datasets.

## 🧮 Tools & Libraries
- Python
- Jupyter Notebook
- **TensorFlow** & **Keras**
    - `Sequential` & `Model` (Functional API)
    - `Dense`, `Dropout`, `Input`, `BatchNormalization`
- **Pandas** (for loading .parquet)
- **Scikit-learn**
    - `train_test_split`
    - `StandardScaler`
    - `r2_score`

## 📊 Features
- Data loading from a `.parquet` file.
- Data preprocessing (e.g., train-validation-test split, feature scaling).
- Building four distinct Deep Learning models.
- Training models using `EarlyStopping` callbacks.
- Evaluating and comparing all models based on their R² performance.

## 📁 Files
- `dataset_1B.parquet` → The dataset used for training and analysis.
- `Code 1B.ipynb` → Main Jupyter Notebook containing all model implementations, training, and final comparison.
