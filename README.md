# Drug Classification - CI/CD with GitHub Actions

Learn how to automate data preprocessing, model training, evaluation, versioning, and deployment for a **Drug Classification** task using **GitHub Actions**. This project is a complete **MLOps workflow** for production-ready machine learning.

---

## 📌 Project Description

This project trains a **Random Forest Classifier** to predict the type of drug prescribed to a patient based on demographic and health attributes. It uses a **scikit-learn pipeline** for preprocessing categorical and numerical features, imputing missing values, scaling, training, and evaluation.

The workflow is fully automated with **CI/CD**:

* Push your code to GitHub
* GitHub Actions runs model training & evaluation
* Metrics and results are updated automatically
* Model is deployed to your hosting platform (e.g., Hugging Face Spaces)

---

## 🔄 Pipeline

![CICD](./asset/CICD-pipeline.png)

---

## 📊 Results

| Model                  | Accuracy | F1 Score |
| ---------------------- | -------- | -------- |
| RandomForestClassifier | 97.0%    | 94.0%    |

![CM](./Results/model_results.png)

---

## ⚙️ Tech Stack

* **Python**
* **pandas** & **scikit-learn** (data processing & modeling)
* **skops** (model serialization)
* **matplotlib** (visualization)
* **GitHub Actions** (CI/CD automation)

---

## 📂 Project Structure

```
.
├── Data/
│   └── drug.csv
├── Model/
│   └── drug_pipeline.skops
├── Results/
│   ├── metrics.txt
│   └── model_results.png
├── asset/
│   └── CICD-pipeline.png
├── main.py
├── ci.yml
├── cd.yml
└── README.md
```
