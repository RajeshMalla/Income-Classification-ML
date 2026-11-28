# Income Classification Using Machine Learning

https://github.com/RajeshMalla/Income-Classification-ML

## 1. Problem Statement

The objective of this project is to predict whether an individual's annual income exceeds $50,000 based on demographic and employment-related information.

## 2. Dataset Description

- **Dataset:** UCI Adult Census Income Dataset
- **Source:** https://archive.ics.uci.edu/dataset/2/adult
- **Records:** 32,537 (after removing duplicates)
- **Input Features:** 14
- **Target:** Income (`<=50K` or `>50K`)
- **Problem Type:** Binary Classification

## 3. Data Preprocessing

- Removed duplicate records.
- Handled missing numerical values using median imputation.
- Handled missing categorical values using most-frequent imputation.
- Applied One-Hot Encoding to categorical features.
- Applied Standard Scaling to numerical features.
- Split data into 80% training and 20% testing.
- Used stratified splitting to maintain class proportions.
- Fitted preprocessing steps only on training data.

## 4. Machine Learning Models

The following five classification algorithms were implemented:

1. Logistic Regression
2. Decision Tree
3. K-Nearest Neighbors (KNN)
4. Gaussian Naive Bayes
5. Random Forest

## 5. Model Performance Comparison

| Model | Accuracy | AUC | Precision | Recall | F1 | MCC |
|---|---:|---:|---:|---:|---:|---:|
| Logistic Regression | 0.8569 | 0.9099 | 0.7437 | 0.6199 | 0.6762 | 0.5893 |
| Decision Tree | 0.8207 | 0.7539 | 0.6286 | 0.6250 | 0.6268 | 0.5088 |
| KNN | 0.8380 | 0.8653 | 0.6782 | 0.6237 | 0.6498 | 0.5455 |
| Naive Bayes | 0.5361 | 0.7492 | 0.3369 | 0.9560 | 0.4983 | 0.3300 |
| Random Forest | **0.8605** | 0.9083 | **0.7444** | 0.6409 | **0.6888** | **0.6023** |

## 6. Observations

- **Logistic Regression:** Achieved the highest AUC of 0.9099, showing good ability to distinguish between the two income classes.
- **Decision Tree:** Provided reasonable classification results but performed below the other leading models.
- **KNN:** Achieved moderate performance using distance-based classification.
- **Naive Bayes:** Achieved the highest recall (0.9560), but its precision was low (0.3369), indicating many false positive predictions.
- **Random Forest:** Achieved the highest accuracy, precision, F1-score, and MCC among the five models.

### Overall Best Model

Random Forest was selected as the overall best-performing model because it achieved the best results in four out of six evaluation metrics. However, Logistic Regression achieved the highest AUC, and Naive Bayes achieved the highest recall.

## 7. Performance Graph

The notebook includes a bar chart comparing all five models across the six evaluation metrics.

## 8. Project Execution

1. Install dependencies:

   `pip install -r requirements.txt`

2. Keep the dataset files inside the `dataset` folder.
3. Open `income_classification.ipynb` using Jupyter Notebook.
4. Run the notebook cells sequentially.

## 9. Repository

GitHub Repository: *Add your GitHub repository URL here.*
