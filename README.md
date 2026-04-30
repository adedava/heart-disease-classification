# Heart Disease Classification
This project aims to predict the presence of heart disease using machine learning techniques. The models used in this project include Gaussian Naive Bayes and Random Forest, with a focus on model comparison and performance optimization.

## Dataset
The dataset contains medical attributes such as age, cholesterol level, blood pressure, and other clinical measurements used to predict heart disease.

Key features include:
* Age
* Cholesterol (chol)
* Resting blood pressure (trestbps)
* Maximum heart rate (thalach)
* Chest pain type (cp)
* ST slope (slope)

## Data Preprocessing
Several preprocessing steps were applied:

* Handling missing values
* Dropping features with excessive missing values (ca, thal)
* Encoding categorical variables using one-hot encoding
* Handling class imbalance
* Applying scaling for Gaussian Naive Bayes

## Models
Two models were implemented:

* Gaussian Naive Bayes
* Random Forest (with hyperparameter tuning)

## Results
| Model                 | Accuracy | Recall (Disease) |
| --------------------- | -------- | ---------------- |
| Gaussian NB           | 0.76     | 0.38             |
| Random Forest         | 0.81     | 0.67             |
| Random Forest (Tuned) | 0.83     | 0.71             |

Random Forest with tuning achieved the best performance.

## Key Insights
* Accuracy alone is not sufficient to evaluate model performance.
* Recall for the disease class is critical in medical applications.
* Gaussian Naive Bayes struggled due to its strong assumptions.
* Random Forest performed better due to its ability to capture complex patterns.
* Hyperparameter tuning improved model balance and performance.

## Conclusion
Random Forest with hyperparameter tuning provides the best balance between accuracy and recall, making it more suitable for detecting heart disease in this dataset.
