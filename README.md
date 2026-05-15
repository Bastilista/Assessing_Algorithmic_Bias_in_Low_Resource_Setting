# Assessing_Algorithmic_Bias_in_Low_Resource_Setting
Assessing Algorithmic Bias in Low Resource Settings: A SHAP Based Study on Adult Income and Taiwan Credit Default Dataset

This repository contains the implementation and experimental analysis for assessing algorithmic bias in machine learning models using SHAP (SHapley Additive exPlanations). The study focuses on low-resource environments where fairness risks are often amplified due to limited data quality, representation, and oversight.

## 📌 Overview

Machine learning models can unintentionally encode and amplify societal biases. This project investigates such biases using:

- Logistic Regression models
- SHAP-based explainability
- Benchmark datasets:
  - Adult Income
  - Taiwan Credit Default

The goal is to identify how sensitive attributes (e.g., sex) and proxy variables (e.g., marital status, relationship) influence predictions.

## 🎯 Objectives

- Quantify algorithmic bias in classification models
- Identify direct and indirect influence of sensitive attributes
- Analyze proxy variables contributing to hidden bias
- Provide interpretable explanations using SHAP
- Evaluate fairness using statistical metrics (e.g., SPD)

## 🧠 Key Insights

- Sensitive attributes such as `sex` directly influence predictions
- Proxy variables (e.g., `marital_status`, `relationship`) amplify bias
- SHAP reveals feature-level contributions to unfair outcomes
- Even when sensitive features are removed, bias persists through correlated variables

## 📊 Methods

- Data preprocessing and encoding
- Model training (Logistic Regression)
- SHAP analysis:
  - Beeswarm plots
  - Feature importance ranking
- Fairness evaluation:
  - Statistical Parity Difference (SPD)

## 📁 Repository Structure
├── data/ # Dataset storage (or download scripts)
├── notebooks/ # Jupyter notebooks (analysis + visualization)
├── src/ # Core scripts (preprocessing, training, evaluation)
├── results/ # Figures and outputs (SHAP plots, metrics)
├── README.md
└── requirements.txt

📈 Example Outputs
SHAP beeswarm plots showing feature impact
Bias metrics across demographic groups
Feature-level explanation of model decisions

⚖️ Fairness Metrics
Statistical Parity Difference (SPD)
Feature attribution comparisons across groups

🚧 Limitations
Limited to benchmark datasets
Logistic Regression only (extendable)
Proxy bias not fully removable

🔮 Future Work
Extend to deep learning models
Incorporate bias mitigation techniques
Apply to real-world low-resource datasets
Explore causal fairness approaches

📚 References
Lundberg & Lee (2017) — SHAP
Adult Income Dataset (UCI)
Taiwan Credit Default Dataset

👤 Author
NWOKE VICTOR KELECHUKWU
UNIVERSITY OF UYO, UYO, AKWA IBOM STATE, NIGERIA.
