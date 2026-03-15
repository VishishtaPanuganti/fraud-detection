# Fraud Detection Web Application

A machine learning web application that detects fraudulent financial transactions.
The model analyzes transaction details and predicts whether the transaction is **fraudulent or legitimate** using a trained machine learning pipeline.

---

## 🚀 Features

* Detects fraudulent financial transactions
* Machine Learning pipeline with preprocessing
* Handles categorical and numerical data
* Interactive web interface using Streamlit
* Real-time prediction based on user input

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Streamlit
* Matplotlib & Seaborn

---

## 📁 Project Structure

fraud-detection-app
│
├── AIML_Dataset.csv                # Dataset used for training
├── analysis_model.ipynb            # Data analysis and model training
├── fraud_detection_pipeline.pkl    # Saved ML pipeline
├── fraud_detection.py              # Streamlit application
├── requirements.txt                # Required Python libraries
└── README.md                       # Project documentation

---

## ⚙️ Installation

Clone the repository:

git clone https://github.com/VishishtaPanuganti/fraud-detection-streamlit.git

Navigate to the project folder:

cd fraud-detection-streamlit

Install dependencies:

pip install -r requirements.txt

---

## ▶️ Run the Application

Run the Streamlit app using:

streamlit run fraud_detection.py

The application will open in your browser.

---

## 🧠 Machine Learning Model

The model uses:

* **StandardScaler** for numerical feature scaling
* **OneHotEncoder** for categorical features
* **Logistic Regression** classifier with class balancing

This pipeline ensures proper preprocessing and improves fraud detection performance.

---

## 📊 Dataset

The dataset used in this project contains transaction information such as:

* Transaction type
* Transaction amount
* Sender balance before and after transaction
* Receiver balance before and after transaction
* Fraud label indicating whether the transaction is fraudulent

⚠️ The dataset is **not included in this repository** because it exceeds GitHub's file size limit.

You can download a similar dataset from:

https://www.kaggle.com/datasets/ealaxi/paysim1

After downloading, place the dataset file in the project folder before running the notebook or the Streamlit application.


---

## 📌 Future Improvements

* Deploy the application online
* Improve model accuracy with advanced algorithms
* Add fraud visualization dashboards
* Implement real-time transaction monitoring

---

## 👤 Author

Vishishta Panuganti

GitHub: https://github.com/VishishtaPanuganti
