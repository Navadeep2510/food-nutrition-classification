# Food Category Classification Using Nutritional Information

### A Group-Aware Machine Learning Approach

![Python](https://img.shields.io/badge/Python-3.x-blue)
![Machine Learning](https://img.shields.io/badge/Machine-Learning-orange)
![Accuracy](https://img.shields.io/badge/Accuracy-79.13%25-green)
![Dataset](https://img.shields.io/badge/Records-20%2C000-blue)

## 1. Project Overview

This project develops a machine learning system to classify food products into different categories based on their nutritional information. The dataset was collected directly from the USDA FoodData Central API.

The project investigates data leakage caused by identical nutritional profiles and implements a group-aware splitting approach to improve the reliability of model evaluation.

## 2. Project Demonstration

The following video demonstrates the problem statement, dataset, methodology, implementation, results, key findings, and working machine learning model.

https://github.com/user-attachments/assets/223c48d9-5e24-4bc5-a725-c05d9f1985e2

[Watch Full Demonstration Video](https://github.com/user-attachments/assets/223c48d9-5e24-4bc5-a725-c05d9f1985e2)

## 3. Project Documentation

- [Project Report](reports/Project_Report.pdf)
- [Research Paper](reports/Research_Paper.pdf)
- [Complete Implementation](notebooks/food_classification.ipynb)
- [Dataset](dataset/)
- [Experimental Results](results/)
- [Download Trained Model (ZIP)](https://github.com/Navadeep2510/food-nutrition-classification/releases/download/v1.0.0/final_food_classifier.zip)

## 4. Project Objectives

- Collect real-world nutritional data using an API.
- Perform data cleaning, preprocessing and exploratory data analysis.
- Classify food products based on nutritional features.
- Compare multiple machine learning algorithms.
- Investigate and prevent nutrient-profile data leakage.
- Evaluate model performance using group-independent data.

## 5. Dataset

**Source:** [USDA FoodData Central](https://fdc.nal.usda.gov/)

The dataset was collected programmatically through the USDA FoodData Central API in JSON format and subsequently converted into structured CSV files.

| Description | Count |
|---|---:|
| Raw food records | 20,000 |
| Validated records | 19,170 |
| Final ML dataset | 15,433 |
| Selected food categories | 52 |
| Nutritional features | 8 |
| Final training samples | 12,280 |
| Final testing samples | 3,153 |

### Input Features

- Calories
- Protein
- Fat
- Carbohydrates
- Sugar
- Fiber
- Saturated fat
- Sodium

The target variable is the food category.

## 6. Methodology

```text
USDA FoodData Central API
          |
          v
Raw JSON Data Collection
          |
          v
Data Cleaning and Validation
          |
          v
Exploratory Data Analysis
          |
          v
Category Label Integration
          |
          v
Baseline Model Comparison
          |
          v
Feature Ablation Study
          |
          v
Data Leakage Investigation
          |
          v
Group-Aware Data Splitting
          |
          v
Missing Value Imputation
          |
          v
Final Random Forest Model
          |
          v
Performance Evaluation
```

## 7. Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Requests
- Joblib
- Jupyter Notebook
- USDA FoodData Central API

## 8. Machine Learning Model Comparison

### Baseline Model Performance

| Model | Accuracy | Macro F1-score |
|---|---:|---:|
| Logistic Regression | 57.94% | 36.93% |
| Random Forest | 81.82% | 74.22% |
| Extra Trees | 77.09% | 66.97% |

### Group-Aware Model Performance

| Model | Accuracy | Macro F1-score |
|---|---:|---:|
| Logistic Regression | 56.67% | 38.41% |
| Random Forest | 74.61% | 67.84% |
| Extra Trees | 66.99% | 59.97% |

Random Forest was selected as the final model based on its group-aware validation performance.

## 9. Feature Ablation Study

| Number of features | Accuracy | Macro F1-score |
|---|---:|---:|
| 4 | 70.49% | 60.48% |
| 6 | 77.25% | 67.69% |
| 8 | 81.82% | 74.22% |

The baseline ablation experiment demonstrated that including additional nutritional features improved classification performance.

## 10. Data Leakage Investigation

The initial random splitting approach allowed identical nutritional profiles to appear in both training and validation datasets.

Key observations:

- 7,327 records shared nutritional profiles with other records.
- 1,027 validation records had nutritional profiles also present in the training data.
- Approximately 41.58% of the initial validation records had overlapping nutritional profiles.

A group-aware splitting approach was implemented to ensure that identical nutritional profiles did not appear across the final training and testing datasets.

The final group-independent split contained zero overlapping nutritional profiles.

## 11. Final Model Configuration

**Algorithm:** Random Forest Classifier

| Parameter | Value |
|---|---|
| Number of estimators | 200 |
| Maximum depth | 20 |
| Minimum samples per leaf | 2 |
| Random state | 42 |
| Missing value imputation | Median |
| Missing value indicators | Enabled |

## 12. Final Results

The final model was evaluated using the group-independent test dataset.

| Evaluation metric | Score |
|---|---:|
| Accuracy | 79.13% |
| Macro Precision | 70.33% |
| Macro Recall | 66.34% |
| Macro F1-score | 66.94% |

### Confusion Matrix

![Confusion Matrix](results/confusion_matrix.png)

### Feature Importance

![Feature Importance](results/feature_importance.png)

## 13. Repository Structure

```text
food-nutrition-classification/
├── README.md
├── requirements.txt
├── .gitignore
├── notebooks/
│   └── food_classification.ipynb
├── dataset/
├── models/
├── results/
└── reports/
    ├── Project_Report.pdf
    └── Research_Paper.pdf
```

## 14. Installation and Execution

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the notebook:

```text
notebooks/food_classification.ipynb
```

Set the following configuration to use the existing dataset:

```python
COLLECT_DATA = False
```

Run all notebook cells sequentially.

To collect fresh data, set `COLLECT_DATA = True` and provide a valid USDA FoodData Central API key when prompted.

The trained model is generated during notebook execution.

## 15. Key Findings

- Nutritional information can be used to classify food products into multiple categories.
- Random Forest performed better than the other evaluated models.
- Additional nutritional features improved baseline classification performance.
- Identical nutritional profiles can introduce data leakage during random splitting.
- Group-aware splitting provides a more reliable evaluation of model generalization to unseen nutritional profiles.

## 16. Future Scope

- Expand the dataset to include additional food categories.
- Investigate advanced machine learning and deep learning models.
- Incorporate food ingredients and textual descriptions.
- Develop a real-time food classification application.
- Deploy the trained model as an API.

## 17. References

1. [USDA FoodData Central](https://fdc.nal.usda.gov/)
2. [USDA FoodData Central API Guide](https://fdc.nal.usda.gov/api-guide/)
3. [Scikit-learn Documentation](https://scikit-learn.org/)
4. [Kapoor and Narayanan — Leakage and the Reproducibility Crisis in Machine-Learning-Based Science](https://doi.org/10.1016/j.patter.2023.100804)

