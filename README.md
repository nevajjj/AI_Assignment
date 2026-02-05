# Network Intrusion Detection using Machine Learning (UNSW-NB15)

## 📋 Project Overview
This project focuses on developing an automated **Network Intrusion Detection System (NIDS)** using the **UNSW-NB15 dataset**. By leveraging machine learning, the system distinguishes between normal network traffic and malicious activities, further classifying attacks into specific categories such as DoS, Reconnaissance, and Backdoors.

Developed for the **AI Tools & Techniques for Cybersecurity** module (2025/26) at Ngee Ann Polytechnic.

---

## 🎯 Problem Statement
Traditional signature-based detection systems struggle to identify "zero-day" or modern, sophisticated attack patterns. This project aims to:
* **Binary Classification:** Distinguish Normal vs. Malicious traffic with high precision.
* **Multi-Class Classification:** Categorize malicious traffic into 9 specific attack types (e.g., Fuzzers, Analysis, Backdoor, etc.).

---

## 📊 Dataset
The project utilizes the **UNSW-NB15 dataset**, a comprehensive dataset for NIDS research.
* **Size:** ~2.54 million network flows.
* **Features:** 49 features including flow-based metrics and packet headers.
* **Attack Categories:** Analysis, Backdoor, DoS, Exploits, Fuzzers, Generic, Reconnaissance, Shellcode, and Worms.

---

## 🛠️ Methodology & Technical Stack
The project follows a structured data science pipeline:

### 1. Data Preprocessing
* **Cleaning:** Handled missing values, stripped whitespaces, and removed redundant features.
* **Optimization:** Removed rows with zero duration and addressed duplicate attack labels.
* **Scaling:** Applied `RobustScaler` to handle outliers effectively.

### 2. Feature Engineering
* **Correlation Analysis:** Identified and handled multicollinearity.
* **Log Transformation:** Applied to highly skewed features to normalize distributions.
* **Class Imbalance:** Used **SMOTE** (Synthetic Minority Over-sampling Technique) to balance the minority attack classes.

### 3. Machine Learning
* **Algorithm:** Random Forest Classifier (selected for its robustness and ability to handle high-dimensional data).
* **Evaluation:** Measured via Confusion Matrices, Precision, Recall, and F1-Score.

---

## 🚀 Key Results
* Successfully achieved high accuracy in **Binary Classification** for threat detection.
* Improved **Multi-Class** performance through strategic oversampling (SMOTE) of rare attack types.

---

## 💻 Installation & Usage
### Prerequisites
Ensure you have the following Python libraries installed:
```bash
pip install pandas numpy matplotlib seaborn scikit-learn imbalanced-learn
