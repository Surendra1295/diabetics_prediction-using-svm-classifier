# 🩺 Diabetes Prediction Using SVM

A machine learning project to predict diabetes using a Support Vector Machine (SVM) classifier trained on a diabetes dataset.

## 🗂 Dataset

The dataset is available at: `https://www.dropbox.com/scl/fi/0uiujtei423te1q4kvrny/diabetes.csv?dl=1`

It contains clinical parameters per patient with the following structure:

**Columns**:
- Pregnancies
- Glucose
- BloodPressure
- SkinThickness
- Insulin
- BMI
- DiabetesPedigreeFunction
- Age
- Outcome (0 = Non-diabetic, 1 = Diabetic)

---

## ⚙️ Technologies & Libraries

- **Python** (3.8+ recommended)
- `pandas`, `numpy`
- `scikit-learn`
- `matplotlib`, `seaborn` (for analysis/visualization)
- Optionally `Streamlit` (for quick UI demo) or `Flask`

---

## 📈 Model: Support Vector Machine (SVM)

We use scikit‑learn’s `SVC` (Support Vector Classifier) with grid‑search tuning:

- **Kernels**: `linear`, `rbf`, `poly`
- **Hyperparameters**: `C`, `gamma`, `degree` (for polynomial)
- **Evaluation metrics**:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - ROC-AUC

---

## 🚀 Getting Started

### 1. Clone & Set Up

```bash
git clone https://github.com/your-username/diabetes-svm-prediction.git
cd diabetes-svm-prediction
