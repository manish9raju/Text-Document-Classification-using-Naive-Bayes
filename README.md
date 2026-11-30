# Text Document Classification using Naive Bayes

## Project Overview

This project focuses on classifying short text sentences into different categories using Machine Learning.

A Multinomial Naive Bayes algorithm is used to classify sentences into four categories:

- Technology
- Sports
- Politics
- Entertainment

CountVectorizer is used to convert text into numerical features before training the model.

## Problem Statement

The objective of this project is to build a Machine Learning model that can automatically classify short text sentences into their appropriate categories.

The model learns word patterns from labeled training data and predicts whether a new sentence belongs to Technology, Sports, Politics, or Entertainment.

## Dataset Information

The dataset contains 85 short text sentences belonging to four categories.

- Total Records: 85
- Total Columns: 2
- Input Feature: `text`
- Target Label: `label`

### Category Distribution

| Category | Number of Sentences |
|---|---:|
| Technology | 30 |
| Sports | 15 |
| Politics | 21 |
| Entertainment | 19 |
| **Total** | **85** |

## Technologies Used

- Python
- Pandas – Data handling and exploration
- Scikit-learn – Model training and evaluation
- Matplotlib – Data visualization
- Seaborn – Statistical visualization
- Google Colab – Development environment

  ## Project Workflow

1. Loaded the dataset using Pandas.
2. Explored the dataset and checked category distribution.
3. Separated input features (`X`) and target labels (`y`).
4. Split the dataset into training and testing sets using `train_test_split`.
5. Used stratified sampling to maintain category proportions.
6. Converted text into numerical features using CountVectorizer.
7. Created a Multinomial Naive Bayes classifier.
8. Trained the model using training data.
9. Predicted categories using testing data.
10. Evaluated the model using accuracy, confusion matrix, precision, recall, and F1-score.
11. Tested the model with new sentences.
12. Visualized model performance using Matplotlib and Seaborn.

## Model Details

- Algorithm: Multinomial Naive Bayes
- Feature Extraction: CountVectorizer
- Training Samples: 68
- Testing Samples: 17
- Train-Test Ratio: 80:20

## Model Evaluation

The model achieved an accuracy of **88.24%** on the test dataset.

- Total test samples: 17
- Correct predictions: 15
- Incorrect predictions: 2

### Classification Report

| Category | Precision | Recall | F1-score |
|---|---:|---:|---:|
| Entertainment | 1.00 | 0.75 | 0.86 |
| Politics | 1.00 | 1.00 | 1.00 |
| Sports | 1.00 | 0.67 | 0.80 |
| Technology | 0.75 | 1.00 | 0.86 |
| Macro Average | 0.94 | 0.85 | 0.88 |
| Weighted Average | 0.91 | 0.88 | 0.88 |

### Confusion Matrix

| Actual / Predicted | Entertainment | Politics | Sports | Technology |
|---|---:|---:|---:|---:|
| Entertainment | 3 | 0 | 0 | 1 |
| Politics | 0 | 4 | 0 | 0 |
| Sports | 0 | 0 | 2 | 1 |
| Technology | 0 | 0 | 0 | 6 |

## New Sentence Predictions

The trained model was tested with four new sentences.

| Input Sentence | Predicted Category |
|---|---|
| Artificial intelligence is changing the world. | Technology |
| The team won the cricket championship. | Politics |
| The government announced a new policy. | Technology |
| The actor released a new movie. | Entertainment |

These are exploratory predictions and are not included in the test accuracy calculation.

## Visualization

The project includes the following visualizations:

- Dataset Category Distribution
- Confusion Matrix Heatmap
- Classification Metrics (Precision, Recall, F1-score)
- Correct vs Incorrect Predictions
- Combined Model Performance Dashboard

## Key Findings

- The model achieved 88.24% test accuracy.
- Politics achieved 100% precision and recall on the test set.
- Technology achieved 100% recall.
- Two test sentences were incorrectly classified as Technology.
- The model was able to generate predictions for new sentences.

## Limitations

- The dataset contains only 85 sentences.
- The dataset has an uneven distribution of categories.
- The small test set contains only 17 sentences.
- Some new sentences were assigned unexpected categories.
- More representative training data may help improve model generalization.

## Conclusion

This project demonstrates how Machine Learning and Natural Language Processing techniques can be used for text classification.

By using CountVectorizer and Multinomial Naive Bayes, the model classifies short text sentences into four predefined categories.

This project provided practical experience in data preparation, text vectorization, model training, evaluation metrics, error analysis, and data visualization.
