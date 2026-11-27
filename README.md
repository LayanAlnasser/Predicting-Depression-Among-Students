# Predicting-Depression-Among-Students
# Machine Learning Approaches for Predicting Depression Among Students

This project compares five machine learning models for predicting the depression label in the Student Depression Dataset. It explores how academic pressure, financial stress, and lifestyle factors are associated with the label.

## Dataset and Method

- **Dataset:** 27,805 student records after cleaning.
- **Target:** `0` = No Depression, `1` = Depression.
- **Data split:** 80% training and 20% testing, with the class proportions preserved.
- **Preprocessing:** Filled missing values, scaled numerical features, encoded categorical features, and grouped degrees into broader categories. Preprocessing was fitted on training data to reduce data leakage.

## Test Results

| Model | Accuracy | Precision | Recall | F1-score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 85.20% | **86.40%** | 88.66% | 87.52% | **0.9275** |
| Decision Tree | 83.15% | 84.51% | 87.19% | 85.83% | 0.9055 |
| Multilayer Perceptron (MLP) | 84.89% | 85.97% | 88.66% | 87.29% | 0.9260 |
| Support Vector Machine (SVM) | **85.40%** | 86.32% | **89.18%** | **87.73%** | 0.9273 |
| 1D Convolutional Neural Network (CNN) | 85.25% | 86.11% | **89.18%** | 87.62% | 0.9246 |

## Key Findings

- **SVM** achieved the highest accuracy and F1-score.
- **Logistic Regression** achieved the highest precision and ROC-AUC.
- SVM permutation importance ranked reported history of suicidal thoughts, academic pressure, and financial stress as the three most influential features for its predictions.

## How to Run

1. Download the `.ipynb` file from this repository and open it in Google Colab.
2. Upload the Student Depression Dataset CSV to Colab or make it available through Google Drive.
3. Update the CSV path in the data-loading cell.
4. Run the notebook cells from top to bottom.
