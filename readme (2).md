

# 🔐 Network Attack Detection using Machine Learning

This project focuses on building an **Intrusion Detection System (IDS)** using **machine learning techniques** and intelligent **feature selection methods** to effectively detect various types of cyberattacks. The system is trained and evaluated using benchmark datasets like **NSL-KDD** and **CICIDS2017**.

---

## 📚 Project Overview

* **Objective**: Develop an efficient, scalable, and accurate machine learning-based system for detecting cyber threats such as DoS, DDoS, brute force, infiltration, and botnet attacks.
* **Approach**: Apply and compare various ML classifiers, integrate feature selection methods, and explore anomaly-based detection techniques.

---

## 🗂️ Datasets Used

### 📌 NSL-KDD

* Improved version of KDD'99.
* Contains refined, balanced records of normal and attack traffic.

### 📌 CICIDS2017

* Captures realistic traffic with modern attacks.
* Includes 80+ features extracted via CICFlowMeter.
* Labeled and validated by cybersecurity experts.

---

## 🧠 Machine Learning Models Used

* **Logistic Regression**
* **Decision Tree Classifier**
* **Support Vector Machine (SVM)**
* **K-Nearest Neighbors (KNN)**

### 🧪 Ensemble Methods

* **Random Forest**
* **XGBoost**
* **AdaBoost**

---

## 🧪 Feature Selection Techniques

| Method     | Description                                                            |
| ---------- | ---------------------------------------------------------------------- |
| **RFE**    | Recursively removes least important features.                          |
| **SFS**    | Sequentially selects features using greedy strategy.                   |
| **RFECV**  | Combines RFE with cross-validation to find optimal feature subset.     |
| **Boruta** | Selects all relevant features using Random Forest and shadow features. |

---

## 🔍 Outlier Detection Techniques

* **Isolation Forest**
* **Local Outlier Factor (LOF)**
* **Subspace Outlier Detection (SOD)**

These methods help in identifying **zero-day or novel attacks** not seen during training.

---

## 📊 Key Results

| Dataset    | Model                     | Accuracy (Post-Feature Selection) |
| ---------- | ------------------------- | --------------------------------- |
| NSL-KDD    | RFE + Logistic Regression | 99.98%                            |
| CICIDS2017 | RFECV + Random Forest     | 96.8%                             |
| CICIDS2017 | RFECV + SVM               | 91.5%                             |

* **LOF** performed best for botnet detection in unsupervised mode.
* **RFECV** drastically improved model accuracy and reduced overfitting.

---

## 🚀 Future Scope

1. **Real-Time Detection** using streaming algorithms (e.g., Online Isolation Forest).
2. **Auto-Mitigation Systems** to respond automatically to threats.
3. **Deep Learning Integration** (e.g., LSTM, CNN) for improved feature learning.
4. **Explainable AI (XAI)** to interpret ML model decisions.
5. **Federated Learning** for collaborative, privacy-preserving threat intelligence.

---

## 📌 Contributions

* Built a complete pipeline for network attack detection.
* Evaluated classical ML models and ensemble approaches.
* Applied advanced feature selection and anomaly detection techniques.
* Proposed an integrated method combining **RFECV + Outlier Detection**.

---

## 📖 References

Citations from key literature and datasets are included at the end of the presentation, covering IDS methodologies, ML techniques, and benchmark datasets like NSL-KDD and CICIDS2017.

---

## 📎 Resources

* 📊 [Presentation PDF](./Copy%20of%20Network%20Attack%20Detection.pdf)
* 🔗 [CICIDS2017 Dataset](https://www.unb.ca/cic/datasets/ids-2017.html)

