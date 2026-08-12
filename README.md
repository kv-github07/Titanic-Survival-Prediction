# Titanic Survival Prediction

A machine learning classification project that predicts whether a passenger survived the Titanic disaster using the **Kaggle Titanic dataset**. The project includes data preprocessing, feature engineering, model training, evaluation, and comparison of multiple machine learning algorithms.

## Project overview

The objective of this project is to build and evaluate machine learning models that predict passenger survival based on features such as passenger class, age, gender, fare, and embarkation point.

This project was completed as part of an **AI & ML internship assignment** and follows a complete machine learning workflow from data preparation to model evaluation.

## Dataset

* **Dataset:** Kaggle Titanic - Machine Learning from Disaster
* **Source:** https://www.kaggle.com/c/titanic

The training dataset (`train.csv`) contains passenger information and survival labels.

## Technologies used

* Python
* Pandas
* NumPy
* Matplotlib
* Scikit-learn

## Machine learning workflow

1. **Data loading**
2. **Exploratory data analysis (EDA)**
3. **Missing value handling**
4. **Feature engineering**
5. **Categorical variable encoding**
6. **Train-test split (80/20)**
7. **Model training**
8. **Model evaluation and comparison**
9. **Best model analysis**

## Data preprocessing

The following preprocessing steps were performed:

* Filled missing values in **Age** using the median
* Filled missing values in **Embarked** using the mode
* Dropped the **Cabin** column due to a high number of missing values
* Encoded **Sex** into numerical values
* Applied one-hot encoding to **Embarked**
* Removed irrelevant features such as **Name**, **Ticket**, and **PassengerId**

## Models trained

Three machine learning classification models were trained and compared:

* Logistic Regression
* K-Nearest Neighbors (KNN)
* Random Forest Classifier

## Model performance

| Model               |  Accuracy |
| ------------------- | --------: |
| Logistic Regression | **0.810** |
| KNN                 |     0.698 |
| Random Forest       |     0.799 |

## Best model

**Logistic Regression** achieved the highest accuracy of approximately **81%**, making it the best-performing model for this dataset.

## Evaluation metrics

The project includes:

* Accuracy score
* Precision
* Recall
* F1-score
* Confusion matrix

## Visualizations

The notebook contains visualizations including:

* Model accuracy comparison bar chart
* Confusion matrix heatmap

## Repository structure

```text
Titanic-Survival-Prediction/
├── Titanic_Survival_Prediction.ipynb
└── README.md
```

## How to run

1. Clone the repository
2. Install the required libraries
3. Open `Titanic_Survival_Prediction.ipynb`
4. Run all cells in order

## Conclusion

The Titanic dataset was successfully preprocessed and used to train multiple classification models. Among the evaluated algorithms, **Logistic Regression provided the best overall performance**, achieving approximately **81% accuracy**. The project demonstrates a complete beginner-to-intermediate machine learning workflow, including preprocessing, feature engineering, model comparison, and evaluation.

---

**Author:** kv-github07
