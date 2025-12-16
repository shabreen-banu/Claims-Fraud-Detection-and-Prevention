# Healthcare Claims Fraud Detection and Prevention System

## 📌 Overview
The **Healthcare Claims Fraud Detection and Prevention System** is a **web-based machine learning application** that detects fraudulent healthcare insurance claims at both **provider level** and **claim level**.

The system allows users to perform **single-record analysis** or **batch analysis**, generate **AI-based summaries**, and visualize results through an **interactive dashboard**.

---

## 🎯 Key Functionalities

### 🔹 Claim-Level Fraud Detection
- Predicts whether an **individual insurance claim** is fraudulent
- Input features include:
  - Total claims per beneficiary
  - Time in hospital (days)
  - Provider claim frequency
  - Stroke indicator
  - OPD flag
  - Deductible amount paid
  - Diagnosis count
  - Chronic disease count
  - Age
- Supports:
  - **Single Analysis Mode**
  - **Batch Mode**
- Generates:
  - Fraud prediction
  - AI summary explaining the result

---

### 🔹 Provider-Level Fraud Detection
- Detects fraud patterns at the **healthcare provider level**
- Uses medical and financial indicators such as:
  - Inpatient status
  - Group code
  - Disease indicators (Stroke, Alzheimer’s, Ischemic Heart, Rheumatoid Arthritis)
  - Beneficiary count
  - Deductible and reimbursed amounts
  - Days admitted
- Supports:
  - **Single Analysis Mode**
  - **Batch Mode**

---

### 🔹 AI Summary
- Provides an **AI-generated explanation** of fraud predictions
- Improves transparency and interpretability of ML results

---

### 🔹 Interactive Dashboard
- Displays:
  - Fraud prediction results
  - Feature importance visualization
  - Confusion matrix
- Helps analyze model behavior and decision factors

---

## 🛠️ Technology Stack

| Component | Technology |
|--------|-----------|
| Backend | Python, Flask |
| Machine Learning | Scikit-learn, XGBoost |
| Frontend | HTML, CSS, JavaScript |
| Visualization | Matplotlib, Seaborn |
| Model Storage | Joblib |

---

## 📂 Project Structure

CLAIMS FRAUD DETECTION AND PREVENTION/
│
├── ap.py # Main Flask application
├── claim.py # Claim-level fraud prediction logic
├── provider.py # Provider-level fraud prediction logic
│
├── templates/
│ ├── i.html # Main UI page
│ └── dashboard.html # Dashboard visualization page
│
├── static/
│ ├── style.css # UI styling
│ ├── app.js # Frontend logic
│ └── images/ # UI assets
│
├── uploads/ # Uploaded batch files
├── reports/ # Generated analysis reports
│
├── claimlevel_xgb_model.joblib # Claim-level trained ML model
├── xgb_fraud_detection_model.joblib # Provider-level trained ML model
├── confusion_matrix.png # Model evaluation visualization
├── xgb_feature_importance.png # Feature importance plot
│
├── .gitignore
└── README.md


---

## ⚙️ Installation & Setup

### 1️⃣ Clone Repository
```bash
git clone https://github.com/USERNAME/claims-fraud-detection-system.git
cd claims-fraud-detection-system

2️⃣ Activate Virtual Environment
env\Scripts\activate

3️⃣ Install Dependencies
pip install flask joblib scikit-learn pandas numpy matplotlib seaborn

▶️ Run the Application
python ap.py


Open browser:

http://127.0.0.1:5000/

🤖 Machine Learning Workflow

User inputs claim or provider data via web form

Backend preprocesses the input

Pre-trained XGBoost models are loaded using Joblib

Fraud prediction is generated

AI summary and dashboard visualizations are displayed

📊 Model Evaluation

Confusion matrix visualization

Feature importance analysis

Separate models for claim-level and provider-level fraud detection

🧠 Learning Outcomes

End-to-end ML application development

Flask-based backend implementation

Integration of trained ML models into web applications

Fraud detection in healthcare domain

Model interpretability and visualization

🔮 Future Enhancements

Role-based user authentication

Database integration (MySQL / PostgreSQL)

Real-time fraud alerts

Model retraining with new claim data

REST API for external integration