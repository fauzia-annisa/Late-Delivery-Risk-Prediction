# Late Delivery Risk Prediction

Can we predict late delivery risk when an order is placed?
Based on *Introduction to Machine Learning with Python* by Müller and Guido.

## Data
[DataCo Smart Supply Chain](https://www.kaggle.com/datasets/shashwatwork/dataco-smart-supply-chain-for-big-data-analysis)
(license CC0). After removing cancelled shipments: 172,765 order items.

## Method
- Features known at order time (payment type, shipping mode, region, product, date)
- One-hot encoding and scaling in a pipeline
- Train/test split and cross-validation grouped by order
- Logistic regression, decision tree and random forest, with grid search

## Results
| Model | Cross-validated AUC |
|---|---|
| Baseline | 0.500 |
| Logistic regression | 0.745 |
| Decision tree | 0.773 |
| Random forest | 0.772 |

Tuned random forest on the test set: AUC 0.766, accuracy 72%.
For late risk: precision 89%, recall 58%.

## Experiment
A linear SVM with an added squared feature (Chapter 2) barely improved:
AUC 0.712 to 0.717.

## Limitations
The model misses 42% of at-risk items in the test set.
The split is random by order, not by time.

## How to run
Open the notebook in Google Colab and choose Runtime > Run all.
The data downloads automatically.
