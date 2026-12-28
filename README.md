# Deep Learning Experiments

A personal collection of hands-on deep learning experiments using Python and Artificial Neural Networks (ANN). This repository documents what I am learning and practicing.

## Experiments

| # | Experiment | Tools | Status |
|---|-----------|-------|--------|
| 1 | Credit Card Fraud Detection using ANN | TensorFlow/Keras, Scikit-learn | Completed |

---

## Experiment 1: Credit Card Fraud Detection Using ANN

### Objective
Build an Artificial Neural Network to classify credit card transactions as fraudulent or legitimate.

### Tech Stack
- Python
- NumPy, Pandas
- Matplotlib, Seaborn
- Scikit-learn
- TensorFlow / Keras
- Google Colab

### Workflow
1. Data loading
2. Data preprocessing
3. Feature extraction
4. Categorical encoding
5. Train/test split
6. Feature scaling
7. ANN model building
8. Model training
9. Model evaluation
10. Fraud prediction

### Results

| Metric | Value |
|--------|-------|
| Accuracy | 75.33% |
| Precision (Fraud) | 0.82 |
| Recall (Fraud) | 0.67 |
| F1-score (Fraud) | 0.73 |

### Observations
- The model is more precise than sensitive: it misses about a third of the fraud cases (recall 0.67).
- Fraud datasets are usually imbalanced, which can limit performance.

### Next Steps
- Handle class imbalance (SMOTE or class weights)
- Tune the decision threshold to improve recall
- Try different architectures and hyperparameters
- Add a confusion matrix and ROC curve

### Files
- `Credit_Card_Fraud_Detection.pdf`: full implementation, code and results
- `credit_card_transactions.csv`: dataset used

### How to Run
1. Open the notebook in Google Colab.
2. Upload `credit_card_transactions.csv`.
3. Run all cells in order.

---

## About
Created by **Thrilokya Vinjamuri** as part of my deep learning learning journey. More experiments will be added.
