# Credit Card Fraud Detection using Machine Learning

## 📌 Problem Statement
Credit card fraud is a significant problem in the financial sector. The goal of this project is to build a classification model that accurately predicts whether a transaction is fraudulent (`1`) or legitimate (`0`) based on historical transaction data, handled safely despite severe class imbalances.

## 📊 Dataset
- **Source:** Credit Card Fraud Detection Dataset containing transactions made by European cardholders.
**DataSet Link**  https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
- **Details:** Features $V1$ to $V28$ are numerical input variables resulting from a PCA transformation. Due to confidentiality, the original features and background information are not provided. The features `Time` and `Amount` are un-transformed raw values.
- **Target Variable:** `Class` (0 for Legit, 1 for Fraud).

## ⚙️ Methodology
1. **Exploratory Data Analysis (EDA):** Visualized the distribution of transactions and amount profiles, confirming extreme class imbalance (~0.17% fraud).
2. **Data Preprocessing & Scaling:** Scaled the raw `Time` and `Amount` features to align with the normalized PCA features.
3. **Train-Test Split:** Separated data into a 80/20 train-test split using stratification to ensure identical class proportions.
4. **Handling Imbalance (Under-sampling):** Performed random under-sampling *strictly on the training set* to prevent data leakage, creating a balanced 50/50 dataset for training.
5. **Model Training:** Fit a Logistic Regression classification model on the balanced training data.

## 📈 Results
The model was evaluated against the untouched, raw imbalanced testing set to reflect real-world performance:
- **Accuracy:** `[0.9695]`
- **Precision:** `[0.9489]`
- **Recall:** `[0.9893]`
- **F1-Score:** `[0.96875]`



## 🏁 Conclusion
The model proves highly efficient at detecting fraudulent patterns despite the scarcity of sample cases. Incorporating robust preprocessing pipelines ensures steady predictions, making this model safe to deploy for automated testing infrastructure.