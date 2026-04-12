# Titanic Survival Prediction — Machine Learning

A comprehensive machine learning project that predicts whether a passenger survived the Titanic disaster based on their characteristics. This project demonstrates the full ML workflow from data exploration and preprocessing to feature engineering, model training, and evaluation.

---

## 🎯 Project Overview

The Titanic dataset is one of the most iconic datasets in data science and machine learning. This project implements multiple classification algorithms to predict passenger survival, showcasing best practices in exploratory data analysis (EDA), feature engineering, and model evaluation.

---

## 🚀 Features

- **Exploratory Data Analysis (EDA)**: In-depth analysis of passenger demographics, class distribution, and survival patterns
- **Data Preprocessing**: Handling missing values, outlier detection, and data transformation
- **Feature Engineering**: Creating new meaningful features (Family Size, Title, Cabin Deck, etc.)
- **Multiple ML Models**: Logistic Regression, Support Vector Machine (SVM), Random Forest, and more
- **Model Evaluation**: Accuracy, Precision, Recall, F1-Score, and Confusion Matrix
- **Visualization**: Seaborn and Matplotlib charts for insights
- **Kaggle Submission**: Ready for Kaggle competition submission

---

## 📁 Repository Structure

```
Titanic-Survival-Prediction/
├── README.md                    # This file
├── Titanic Predication.ipynb    # Jupyter notebook with full implementation
├── train.csv                    # Training dataset (891 passengers)
└── test.csv                     # Test dataset (418 passengers)
```

---

## 🛠️ Technologies & Tools

| Category | Technologies |
|----------|-------------|
| **Language** | Python |
| **Data Analysis** | pandas, numpy |
| **Visualization** | matplotlib, seaborn |
| **Machine Learning** | scikit-learn |
| **Environment** | Jupyter Notebook |

---

## 📊 Dataset

- **Source**: [Kaggle Titanic - Machine Learning from Disaster](https://www.kaggle.com/c/titanic)
- **Training Samples**: 891 passengers
- **Test Samples**: 418 passengers
- **Features**: 11 (PassengerId, Survived, Pclass, Name, Sex, Age, SibSp, Parch, Ticket, Fare, Cabin, Embarked)
- **Target Variable**: `Survived` (0 = No, 1 = Yes)

---

## 🔑 Key Features Used

| Feature | Description |
|---------|-------------|
| **Pclass** | Passenger class (1st, 2nd, 3rd) |
| **Sex** | Gender of the passenger |
| **Age** | Age in years |
| **SibSp** | Number of siblings/spouses aboard |
| **Parch** | Number of parents/children aboard |
| **Fare** | Passenger fare |
| **Embarked** | Port of embarkation (C, Q, S) |
| **Title** | Extracted from name (Mr, Mrs, Miss, etc.) |
| **FamilySize** | Derived feature (SibSp + Parch + 1) |

---

## 🏗️ Methodology

### 1. Data Loading & Exploration
- Load train and test datasets
- Check data types, missing values, and basic statistics
- Univariate and bivariate analysis

### 2. Data Preprocessing
- Handle missing values (Age, Cabin, Embarked)
- Encode categorical variables
- Scale numerical features

### 3. Feature Engineering
- Extract title from passenger names
- Create family size feature
- Create cabin deck feature
- Binning continuous variables

### 4. Model Training
- **Logistic Regression**: Baseline model
- **Support Vector Machine (SVM)**: With RBF, Linear, and Polynomial kernels
- **Random Forest**: Ensemble method for robust predictions
- **Decision Tree**: Interpretable tree-based model

### 5. Model Evaluation
- Cross-validation (k-fold)
- Confusion matrix and classification report
- Feature importance analysis

---

## 📈 Results

The model achieves competitive accuracy on the test set. Key insights:
- **Women had significantly higher survival rates** than men
- **First-class passengers** had the highest survival probability
- **Children** were given priority during evacuation
- **Family size** showed a non-linear relationship with survival

---

## 🚀 Getting Started

### Prerequisites

```bash
Python 3.8+
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### Installation

1. Clone the repository:
```bash
git clone https://github.com/Rishikesh7788/Titanic-Survival-Prediction.git
cd Titanic-Survival-Prediction
```

2. Install dependencies:
```bash
pip install -r requirements.txt
```

3. Run the notebook:
```bash
jupyter notebook "Titanic Predication.ipynb"
```

---

## 📄 Files

- `Titanic Predication.ipynb` — Complete Jupyter notebook with implementation
- `train.csv` — Training dataset from Kaggle
- `test.csv` — Test dataset from Kaggle
- `README.md` — Project documentation

---

## 📚 References

- [Kaggle Titanic Competition](https://www.kaggle.com/c/titanic)
- [Titanic Dataset Documentation](https://www.kaggle.com/c/titanic/data)

---

## 👤 Author

**Rishikesh** — AI/ML Engineer
- GitHub: [@Rishikesh7788](https://github.com/Rishikesh7788)
- LinkedIn: [Connect on LinkedIn](https://linkedin.com/in/rishikesh)

---

## 📜 License

This project is open-source and available under the [MIT License](LICENSE).

---

⭐ *If you find this project useful, please consider giving it a star!*
