# task-day-1
# 🧹 Data Preprocessing Pipeline

This repository contains the preprocessing steps applied on **[yasserh/titanic-dataset"
]** using Python (Pandas, NumPy, Scikit-learn, Seaborn, Matplotlib).  
It follows a standard data-cleaning pipeline useful for Machine Learning tasks.

---

## 📌 Task Overview
1. Import the dataset and explore basic info (nulls, data types, summary).
2. Handle missing values using mean/median/mode imputation.
3. Convert categorical features into numerical (Label Encoding / One-Hot Encoding).
4. Normalize / standardize the numerical features.
5. Visualize outliers using boxplots and remove them using the IQR method.

---

## 🛠️ Tools & Libraries
- Python 3.x  
- Pandas  
- NumPy  
- Scikit-learn  
- Matplotlib  
- Seaborn  

---

## 🚀 Steps Performed

### 1. Import & Explore
- Loaded dataset using Pandas  
- Checked `.info()`, `.describe()`, and missing values  

### 2. Handle Missing Values
- Numerical columns → replaced with **mean/median**  
- Categorical columns → replaced with **mode**  

### 3. Encode Categorical Features
- Applied **Label Encoding** for categorical variables  

### 4. Normalize / Standardize
- Standardized all numerical features using **StandardScaler**  

### 5. Outlier Detection & Removal
- Visualized distributions using **Boxplots**  
- Removed outliers with **IQR method**  

---

## 📊 Results
print("Original shape:", original_shape)
print("Final shape:", df.shape)
print("Nulls left:\n", df.isnull().sum().sum())


---

## 📂 Files in Repo
- `preprocessing.ipynb` → Jupyter/Colab notebook with full code  
- yasserh/titanic-dataset"` → Original dataset  
- `processed_dataset.csv` → Cleaned dataset (after preprocessing)  
- `README.md` → This documentation  

---

## ▶️ How to Run
1. Clone the repository  
   ```bash
   git clone https://github.com/your-username/task-day-01.git
   cd task-day-01
