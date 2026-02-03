# Model Quality Estimation 📊

## 📌 Project Overview
This project covers **validation techniques, hyperparameter optimization, and feature selection**.  
You will learn how to correctly measure model quality, avoid data leaks, and improve model performance using systematic methods.

---

## 📂 Contents
1. **One-Fold Validation**  
2. **Cross-Validation (N-Fold Validation)**  
3. **Hyperparameter Optimization**  
4. **Feature Selection**  

---

## 🎯 Goals
- Understand validation schemes and avoid information leakage  
- Learn one-fold, k-fold, group k-fold, stratified k-fold, and time-series splits  
- Optimize hyperparameters using Grid Search, Randomized Search, and Bayesian optimization  
- Apply feature selection methods (filters, wrappers, embedded, permutation importance, SHAP)  

---

## ⚙️ Instructions
- Use Python 3  
- Google Colab recommended for large computations  
- Organize files clearly; store datasets in a `data/` subfolder  
- Evaluation is human-based  

---

## 📈 Validation Techniques

### One-Fold Validation
- Split dataset into **train** and **test**  
- Methods:  
  - **Random split** by sample index or user ID  
  - **Out-of-time split** for temporal data  
- Often need a **validation set**:  
  - Train → train model  
  - Validation → tune model/hyperparameters  
  - Test → final evaluation  

### Cross-Validation (N-Fold)
- Split data into `N` folds  
- Train on `N-1` folds, test on remaining fold; repeat `N` times  
- Metrics averaged over folds  
- Variants:  
  - **K-Fold**  
  - **Group K-Fold** → keeps grouped observations together  
  - **Stratified K-Fold** → preserves target distribution  
  - **TimeSeriesSplit** → handles time-dependent data  
- Special case: **Leave-One-Out Validation** (LOO)  

---

## 🛠 Hyperparameter Optimization
- **Hyperparameters** → external parameters not updated during training  
- Optimization methods:  
  - **Grid Search** → exhaustive search of all combinations  
  - **Randomized Grid Search** → random sampling of combinations  
  - **Bayesian Optimization** → uses probability model to guide search  
- Libraries: `hyperopt`, `optuna`  

---

## 🧩 Feature Selection
- Reduce dimensionality, remove noise, improve model performance  
- Methods:  
  - **Unsupervised** → e.g., remove high NaN or correlated features  
  - **Wrapper** → search subsets by model performance  
  - **Filter** → statistics-based: `Pearson`, `Chi2`  
  - **Embedded** → regularization methods: `Lasso`, `Ridge`  
  - **Permutation Importance**  
  - **SHAP values**  

---

## 📂 Tasks

### Data Preprocessing
- Read data  
- Preprocess `"Interest Level"`  
- Create features:  
