The dataset used in this project is the widely recognized Credit Card Fraud Detection dataset originally published by European cardholders in September 2013. It contains real-world credit card transactions made over a two-day period, providing a highly imbalanced classification challenge ideal for fraud detection research.

The dataset consists of 284,807 transactions, of which only 492 are fraudulent, representing just 0.172% of all records. Due to privacy concerns, most of the original transaction information has been transformed using Principal Component Analysis (PCA). As a result, the majority of the input features (V1 to V28) are anonymized PCA components, ensuring confidentiality while preserving meaningful patterns for machine learning.

🔹 Key Features

Time: Seconds elapsed between the transaction and the first recorded transaction.

V1–V28: PCA-transformed numerical features that capture underlying transaction behavior.

Amount: The monetary value of the transaction.

Class: The target attribute (0 = legitimate transaction, 1 = fraudulent transaction).

🔹 Class Imbalance

The dataset is extremely imbalanced, with legitimate transactions vastly outnumbering fraudulent ones. This imbalance makes traditional accuracy metrics misleading and highlights the need for:

SMOTE (Synthetic Minority Oversampling Technique)

Undersampling or oversampling

Precision–Recall evaluation

Adjusted decision thresholds

🔹 Why This Dataset Is Important

This dataset is widely used in academia and industry because it closely reflects real-world financial fraud scenarios. It challenges machine learning models to detect rare fraudulent patterns within a large volume of normal transactions, making it ideal for testing anomaly detection, resampling methods, and advanced classification algorithms.
