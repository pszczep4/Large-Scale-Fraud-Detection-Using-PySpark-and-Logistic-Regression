# Large-Scale-Fraud-Detection-Using-PySpark-and-Logistic-Regression
Fraud detection project using PySpark and AWS EMR. Built a scalable pipeline to process millions of transactions and trained a model to detect fraudulent activity in imbalanced financial datasets.

# Large-Scale Fraud Detection Using PySpark on AWS EMR

This project focuses on detecting fraudulent financial transactions using large-scale data processing and machine learning on AWS.

The dataset contains over 6 million transactions and was processed using Apache Spark on AWS EMR. A full pipeline was built including data cleaning, feature engineering, and model training.

A Logistic Regression model was used, achieving an AUC of 0.8467. The project highlights challenges with extreme class imbalance and demonstrates how distributed systems can be used for real-world fraud detection.

## Tech Stack
- Python (PySpark)
- Apache Spark
- AWS EMR
- Amazon S3

## Key Results
- Processed 6M+ transactions
- Built distributed pipeline (S3 → EMR → Spark)
- Achieved AUC: 0.8467
- Identified fraud concentration in TRANSFER and CASH_OUT transactions

## Future Improvements
- Handle class imbalance (resampling, class weights)
- Try advanced models (Random Forest, Gradient Boosting)
- Tune classification thresholds
