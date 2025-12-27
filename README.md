# 🧠 UCI Adult Income — Predicting >$50K (ML Pipeline)

**Short description**

This repository contains an end-to-end machine learning pipeline that explores and models the UCI "Adult" dataset to predict whether an individual earns **more than $50K per year**. The work is organized as a reusable notebook plus helper scripts for reproducible experiments.

---

## 📦 Project Structure

- `adult.csv` — cleaned UCI Adult dataset (CSV).
- `adult.names`, `old.adult.names` — dataset metadata and attribute descriptions.
- `project.ipynb` — main Jupyter notebook with the full pipeline (data cleaning, feature engineering, modeling, hyperparameter tuning, evaluation, and plots).
- `test.py` — small script for quick checks (if present).
- `README.md` — this file.

---

## 📚 Dataset

- Source: UCI Machine Learning Repository — Adult Data Set
  (https://archive.ics.uci.edu/ml/datasets/adult)
- Task: Binary classification (predict income > $50K/year)
- Notes: Missing values in the dataset are represented as `?` and handled in preprocessing.

---

## ✅ What this project does

- Loads and explores the dataset
- Cleans and preprocesses data (imputation, encoding, scaling)
- Adds simple feature engineering (`capital_diff`, `is_married`)
- Trains and tunes multiple models (Logistic Regression, Decision Tree, Random Forest, KNN, Linear SVM) via `GridSearchCV`
- Evaluates models using accuracy, precision, recall, F1, and ROC-AUC
- Produces visual comparisons and ROC curves

---

## ⚙️ Requirements

Recommended Python version: **3.8+**

Install core libraries:

```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

If you prefer a single command (if you add a `requirements.txt`), run:

```bash
pip install -r requirements.txt
```

---

## ▶️ How to run

1. Open the notebook: `project.ipynb` with JupyterLab or Jupyter Notebook.
2. Run cells sequentially. The notebook sets:
   - `CSV_PATH = 'adult.csv'`
   - `RANDOM_STATE = 43`
   - `TEST_SIZE = 0.3`
3. To run a quick script (if available):

```bash
python test.py
```

---

## 📌 Reproducibility & Tips

- The notebook uses a fixed random seed (`RANDOM_STATE`) for reproducible splits/tuning.
- Hyperparameter tuning uses `GridSearchCV` with `n_jobs=-1`; this can be slow on large grids—reduce the grid or CV folds to speed up.
- If you want faster experiments, sample a subset of `adult.csv` or reduce `n_estimators` / parameter grid sizes.

---

## 📈 Evaluation & Visuals

- The notebook calculates and compares multiple metrics and generates ROC curves for models.
- Model comparison plots are included in `project.ipynb` for easy inspection of model trade-offs.

---

## 💡 Next steps (suggested)

- Add `requirements.txt` for reproducible installs.
- Convert key preprocessing/model steps into Python modules for easier testing.
- Add unit tests and CI (e.g., GitHub Actions) for automated checks.

---

## 📝 License & Contact

- This project is provided for educational/demonstration purposes. Use or adapt freely.
- For improvements, issues, or questions, open an issue in the repository or add a PR with suggested changes.

---

Thank you for using this notebook — feel free to ask for help adding tests, a `requirements.txt`, or converting parts of the notebook into scripts! 🚀
