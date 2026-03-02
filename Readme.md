📌 Project Overview
    This project was developed as part of the IEEE SB GEHU Machine Learning Challenge.

    The objective is to build a binary classification model that predicts whether a device is:

    0 → Operating Normally

    1 → Faulty

    The dataset contains 47 numerical features (F01–F47) collected from an embedded detection system.

📊 Dataset Description
    🔹 Input Features
        47 numerical features (F01 to F47)

        Represent internal operational and environmental measurements

        Automatically generated from embedded device cycles

    🔹 Target Variable

        Class
        0 → Normal
        1 → Faulty

    🔹 Dataset Size

        Total Samples: 43,776

        Class 0: 26,465

        Class 1: 17,311

        Dataset is reasonably balanced (~60% / 40%)

🎯 Problem Statement

        Build a machine learning model that:

        Learns from TRAIN.csv

        Predicts fault status for TEST.csv

        Generates submission file in required format:

        ID, CLASS
        1 , 0
        2 , 1
        3 , 0

🏗️ Project Workflow
        1️⃣ Data Cleaning

        Removed duplicate rows

        Verified no missing values

        Confirmed class balance

        2️⃣ Exploratory Data Analysis

        Checked class distribution

        Analyzed feature correlations

        Verified no strong linear leakage

        3️⃣ Model Selection

        Since the dataset is structured tabular data with numerical features, LightGBM was selected.

        Why LightGBM?

        Excellent performance on tabular datasets

        Handles non-linear feature interactions

        Fast training

        Strong generalization capability

🌳 Model Used: LightGBM (Gradient Boosting)
Model Configuration
LGBMClassifier(
    n_estimators=1200,
    learning_rate=0.02,
    num_leaves=60,
    max_depth=7,
    subsample=0.8,
    colsample_bytree=0.8,
    min_child_samples=25,
    random_state=42
)
🔁 Cross Validation Strategy

    Used Stratified 5-Fold Cross Validation

    Evaluation Metric: ROC-AUC

📈 Results

    Fold ROC-AUC Scores ≈ 0.9985 – 0.9988

    Average CV ROC-AUC ≈ 0.9987

    Training ROC-AUC ≈ 0.99999

    Model shows:

        High stability

        Strong generalization

        No significant overfitting

📏 Evaluation Metric
    ROC-AUC (Receiver Operating Characteristic - Area Under Curve)

    0.5 → Random guessing

    1.0 → Perfect classification

    Achieved ≈ 0.9987, indicating near-perfect class separation

🚀 Final Training

    After cross-validation:

    Model was trained on full training dataset

    Predictions generated for TEST dataset

    Submission file created in required format

📁 Project Structure
├── TRAIN.csv
├── TEST.csv
├── FINAL.csv
├── notebook.ipynb
└── README.md


🏆 Key Learnings

    Importance of Stratified Cross Validation

    Boosting vs Bagging methods

    Overfitting detection techniques

    Proper competition pipeline building

    Threshold tuning for classification

🔥 Future Improvements

    Ensemble with XGBoost

    Hyperparameter optimization using RandomizedSearchCV

    Multi-seed averaging

    Feature importance-based feature selection

🧑‍💻 Author

Saksham Chauhan
B.Tech CSE (AI/ML Specialization)
IEEE SB GEHU ML Challenge Participant

📝 License

This dataset is used for educational purposes only.
No ownership is claimed.