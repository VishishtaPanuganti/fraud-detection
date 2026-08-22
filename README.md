````markdown
# 💳 Fraud Detection using Machine Learning

A machine learning project for detecting fraudulent financial transactions using **Logistic Regression**. The project focuses on improving a baseline fraud detection model through **class-weight optimization, hyperparameter tuning, and decision-threshold optimization**.

---

## 📌 Overview

Fraud detection is a highly imbalanced classification problem where fraudulent transactions represent only a very small portion of the total transactions.

A basic Logistic Regression model was initially developed as the baseline. Although it achieved high recall, it generated a very large number of false positives.

This project improves the baseline model while keeping the overall approach simple and interpretable.

### Improvement Strategy

- Stratified train/validation/test splitting
- Logistic Regression baseline
- Hyperparameter tuning
- Class-weight optimization
- Decision-threshold optimization
- Precision, Recall and F1 evaluation
- ROC-AUC and PR-AUC evaluation
- Confusion matrix analysis

---

## 🎯 Objectives

- Detect fraudulent transactions accurately
- Handle severe class imbalance
- Reduce unnecessary false-positive predictions
- Improve fraud-class precision and F1 score
- Compare baseline and improved model performance
- Deploy the final model through a Streamlit application

---

## 📊 Dataset

The project uses a financial transaction dataset containing transaction information such as:

- Transaction type
- Transaction amount
- Sender's balance before and after the transaction
- Receiver's balance before and after the transaction
- Fraud label

The target variable represents whether a transaction is fraudulent.

### Class Distribution

| Dataset | Transactions | Fraudulent |
|---|---:|---:|
| Training | 3,563,067 | 4,599 |
| Validation | 890,767 | 1,150 |
| Test | 1,908,786 | 2,464 |

The dataset is highly imbalanced, making accuracy alone an unreliable evaluation metric.

---

## ⚙️ Machine Learning Pipeline

```text
Raw Transaction Data
        │
        ▼
Data Preprocessing
        │
        ├── Numerical Features → StandardScaler
        │
        └── Categorical Features → OneHotEncoder
        │
        ▼
Logistic Regression
        │
        ▼
Hyperparameter Tuning
        │
        ▼
Class-Weight Optimization
        │
        ▼
Probability Prediction
        │
        ▼
Decision Threshold Optimization
        │
        ▼
Fraud / Legitimate Prediction
````

---

## 🤖 Model

The final model uses Logistic Regression with the following configuration:

```text
Algorithm       : Logistic Regression
C               : 100
Class Weight    : {0: 1, 1: 5}
Solver          : liblinear
Decision Threshold: 0.64
```

The preprocessing and model are combined into a single scikit-learn pipeline.

---

## 🔧 Model Improvement

The initial Logistic Regression model was used as a baseline.

The model was then improved through:

### 1. Hyperparameter Tuning

The regularization parameter and class weights were tuned to improve performance on the highly imbalanced dataset.

Best configuration:

```text
C = 100
class_weight = {0: 1, 1: 5}
```

The tuned model achieved a cross-validation PR-AUC of approximately:

```text
0.6293
```

### 2. Decision Threshold Optimization

Instead of using the default classification threshold of `0.50`, predicted fraud probabilities were evaluated across multiple thresholds.

A threshold of:

```text
0.64
```

was selected as the final operating point based on validation performance.

---

## 📈 Baseline vs Improved Model

The improvement was evaluated on the untouched test set.

| Metric          | Baseline |   Improved |
| --------------- | -------: | ---------: |
| Accuracy        |   94.75% | **99.92%** |
| Precision       |    2.26% | **75.90%** |
| Recall          |   93.87% |     52.27% |
| F1 Score        |    4.41% | **61.91%** |
| ROC-AUC         |   98.87% | **99.04%** |
| PR-AUC          |   55.68% | **62.80%** |
| False Positives |  100,012 |    **409** |

### Key Improvement

The number of false positives was reduced from:

```text
100,012 → 409
```

while fraud-class precision increased from:

```text
2.26% → 75.90%
```

and F1 score increased from:

```text
4.41% → 61.91%
```

The improved model therefore produces substantially more reliable fraud alerts, although it operates at a lower recall than the original model.

---

## 📌 Final Confusion Matrix

```text
                 Predicted
              Legit     Fraud
Actual Legit  1,905,913    409
       Fraud      1,176   1,288
```

The final model correctly identifies **1,288 fraudulent transactions** while producing only **409 false-positive fraud alerts** on the test set.

---

## 📊 Evaluation Metrics

Because of the severe class imbalance, multiple evaluation metrics are considered:

### Accuracy

Measures the overall proportion of correctly classified transactions.

### Precision

Measures how many transactions predicted as fraud are actually fraudulent.

### Recall

Measures how many actual fraudulent transactions are detected.

### F1 Score

Provides a balance between precision and recall.

### ROC-AUC

Measures the model's ability to distinguish between fraudulent and legitimate transactions across classification thresholds.

### PR-AUC

Provides a more informative measure for highly imbalanced classification problems by focusing on the precision-recall trade-off.

---

## 🖥️ Streamlit Application

The final trained pipeline is used in a Streamlit application where users can enter transaction details and receive a fraud prediction.

The application:

1. Accepts transaction information
2. Processes the input using the saved preprocessing pipeline
3. Calculates the fraud probability
4. Applies the optimized `0.64` threshold
5. Displays the final prediction
6. Displays the estimated fraud probability

### Run Locally

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
streamlit run app.py
```

---

## 📁 Project Structure

```text
fraud-detection/
│
├── analysis_model.ipynb
├── app.py
├── fraud_detection_final.pkl
├── README.md
├── requirements.txt
└── ...
```

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn
* Streamlit
* Joblib
* Jupyter Notebook

---

## 🧠 Key Learnings

Through this project, I worked with:

* Highly imbalanced classification
* Data preprocessing pipelines
* Categorical and numerical feature preprocessing
* Logistic Regression
* Hyperparameter tuning
* Class weighting
* Decision threshold optimization
* Precision-Recall analysis
* ROC-AUC and PR-AUC
* Confusion matrix interpretation
* Model serialization
* Streamlit model deployment

---

## 🚀 Future Improvements

Possible future improvements include:

* Testing additional classification algorithms
* Advanced feature engineering
* Probability calibration
* Cost-sensitive fraud detection
* Model monitoring after deployment

---

## 👩‍💻 Author

**Vishishta Panuganti**

B.Tech — Data Science & Artificial Intelligence
Indian Institute of Technology Bhilai

GitHub: [VishishtaPanuganti](https://github.com/VishishtaPanuganti)

```