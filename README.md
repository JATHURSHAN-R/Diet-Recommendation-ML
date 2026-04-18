# 🥗 Personalized Medical Diet Recommendation System

> **IT2040 — Machine Learning | Year 2, Semester 1 | SLIIT**  
> **Group: B8G1-09**

A machine learning pipeline that predicts personalized dietary recommendations for patients based on their medical profiles, lifestyle habits, and nutritional needs. The project covers the full data preprocessing workflow before model training.

---

## 👥 Group Members & Contributions

| Student ID | Name | Contribution |
|------------|------|-------------|
| IT24102094 | Jathurshan R | Encoding (Label & One-Hot) + Decision Tree Regressor |
| IT24102049 | — | Dimension Reduction (PCA) |
| IT24102054 | — | Variable Encoding |
| IT24102064 | — | Feature Selection (Random Forest) |
| IT24102104 | — | Min-Max Scaling |
| IT24102105 | — | Outlier Removal (IQR Method) |

---

## 📁 Project Structure

```
├── Data/
│   └── diet.csv                          ← Dataset (5,000 patient records)
├── NoteBooks/
│   ├── 00_Main_Pipeline.ipynb            ← Full group preprocessing pipeline
│   ├── 01_IT24102094_Encoding.ipynb      ← Label & One-Hot Encoding
│   ├── 02_IT24102049_DimensionReduction.ipynb ← PCA (95% variance)
│   ├── 03_IT24102054_Encoding.ipynb      ← Variable Encoding
│   ├── 04_IT24102064_FeatureSelection.ipynb   ← Random Forest feature selection
│   ├── 05_IT24102104_Scaling.ipynb       ← Min-Max Scaling
│   └── 06_IT24102105_OutlierRemoval.ipynb    ← IQR Outlier Removal
│   └── 07_IT24102094_DecisionTree.ipynb      ← Decision Tree Regressor (Model Training & Evaluation)
└── results/
    └── Plots.pdf                          ← EDA and preprocessing visualizations
```

---

## 📊 Dataset

**File:** `Data/diet.csv`  
**Records:** 5,000 patients  
**Features:** 30 columns including:

| Category | Features |
|----------|---------|
| Demographics | Age, Gender, Height, Weight, BMI |
| Medical | Chronic Disease, Blood Pressure, Cholesterol, Blood Sugar |
| Lifestyle | Daily Steps, Exercise Frequency, Sleep Hours, Alcohol, Smoking |
| Dietary | Caloric Intake, Protein, Carbohydrates, Fat, Dietary Habits |
| Target | Recommended Calories, Protein, Carbs, Fats, Meal Plan |

---

## 🔄 Preprocessing Pipeline

### 1. Missing Value Handling
- Categorical columns (`Chronic_Disease`, `Allergies`, `Food_Aversions`) filled with `'Unknown'`

### 2. Outlier Removal — `06_IT24102105_OutlierRemoval.ipynb`
- Applied **IQR method** on key numeric columns: BMI, Caloric Intake, Protein, Fat, Carbohydrate Intake
- Removes values below Q1 − 1.5×IQR and above Q3 + 1.5×IQR

### 3. Encoding — `01_IT24102094_Encoding.ipynb`
- **Label Encoding** applied to target column `Recommended_Meal_Plan`
- **One-Hot Encoding** applied to: `Gender`, `Dietary_Habits`, `Preferred_Cuisine`, `Food_Aversions`

### 4. Scaling — `05_IT24102104_Scaling.ipynb`
- **Min-Max Scaling** applied to all numeric features to normalize values to [0, 1]

### 5. Feature Selection — `04_IT24102064_FeatureSelection.ipynb`
- **Random Forest Regressor** used to rank feature importance
- Histograms and boxplots generated for EDA

### 6. Dimension Reduction — `02_IT24102049_DimensionReduction.ipynb`
- **PCA** applied retaining **95% of variance**
- Scree plot generated to visualize explained variance per component

---

## 🛠️ Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Scikit-learn | ML preprocessing (PCA, encoders, scalers, feature selection) |
| Matplotlib | Data visualization |
| Seaborn | Statistical plots |
| Jupyter Notebook | Development environment |

---

## 🚀 How to Run

### Prerequisites
```bash
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
```

### Steps
1. Clone the repository:
```bash
git clone https://github.com/JATHURSHAN-R/Diet-Recommendation-ML.git
cd Diet-Recommendation-ML
```

2. Launch Jupyter Notebook:
```bash
jupyter notebook
```

3. Run notebooks in order — start with `00_Main_Pipeline.ipynb` for the full pipeline, or open individual notebooks for each preprocessing step.

> All notebooks load data from `../Data/diet.csv` — no path changes needed.

---

## 📈 Results

See `results/Plots.pdf` for all EDA visualizations including:
- Distribution histograms for numeric features
- Correlation heatmap
- Boxplots by chronic disease category
- PCA scree plot (cumulative explained variance)

---

## 📌 Key ML Concepts Applied

- Supervised learning preprocessing for regression and classification
- IQR-based outlier detection and removal
- Label encoding vs One-Hot encoding trade-offs
- Feature importance ranking with ensemble methods
- Dimensionality reduction with PCA
- Data normalization with Min-Max scaling
- Ethical considerations: data privacy, algorithmic bias, patient safety

---

## 👨‍💻 My Contribution — IT24102094

**Notebooks:** `01_IT24102094_Encoding.ipynb` and `07_IT24102094_DecisionTree.ipynb`

### Encoding (`01_IT24102094_Encoding.ipynb`)
Applied two encoding strategies to prepare categorical data for ML models:
- **Label Encoding** — converted `Recommended_Meal_Plan` (target) to numeric integers using `sklearn.preprocessing.LabelEncoder`
- **One-Hot Encoding** — converted `Gender`, `Dietary_Habits`, `Preferred_Cuisine`, `Food_Aversions` using `sklearn.preprocessing.OneHotEncoder` with `drop='first'` to avoid multicollinearity

### Decision Tree Regressor (`07_IT24102094_DecisionTree.ipynb`)
Built and evaluated a Decision Tree model to predict recommended caloric intake:
- Applied full preprocessing pipeline (outlier removal, encoding, scaling, feature selection)
- Trained `DecisionTreeRegressor` from scikit-learn with `random_state=42`
- Evaluated using R² score and Mean Squared Error (MSE)
- Applied `GridSearchCV` for hyperparameter tuning and `cross_val_score` for validation
- Visualized feature importances and model performance

---

*Sri Lanka Institute of Information Technology (SLIIT)*
