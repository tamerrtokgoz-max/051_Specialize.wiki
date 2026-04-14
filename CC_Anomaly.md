## Credit Card Fraud Detection:
* An Advanced Anomaly Detection Approach📖 
OverviewThis repository contains a high-performance Machine Learning solution designed to identify fraudulent credit card transactions. ,
Operating on a highly imbalanced dataset, the project utilizes state-of-the-art anomaly detection techniques to distinguish subtle fraudulent patterns from millions of legitimate transactions, ensuring financial security and minimizing false positives.,

## 🚀 Key Technical Features1.

Handling Extreme Class ImbalanceThe dataset is significantly skewed, with fraudulent transactions representing only 0.17% of the total data. 

* To address this:Stratified Splitting: Ensured that training and test sets maintain the same percentage of fraud cases as the original dataset.
* Precision-Recall Optimization: Instead of standard Accuracy (which can be misleading for imbalanced data), the model is optimized for the Area Under the Precision-Recall Curve (AUPRC) to prioritize the detection of rare anomaly events.2. PCA-Based Feature EngineeringThe input features ($V1$ through $V28$) are result of a Principal Component Analysis (PCA) transformation.
* Privacy & Efficiency: These features preserve transaction anonymity while capturing the most significant statistical variances.
* Feature Importance: Through rigorous analysis, specific components (e.g., $V17, V14, V12$) were identified as the primary drivers for anomaly identification.
* Model Architecture
We utilized the Random Forest Classifier as the backbone for this detection engine
Ensemble Learning: Leveraging multiple decision trees to reduce variance and prevent overfitting.
Cost-Sensitive Analysis: The model is tuned to weigh the "False Negative" (missing a fraud) as a high-cost error compared to "False Positive".

## 📊 Visual Analysis & Insights
The project includes comprehensive visualizations to validate model decisions
Confusion Matrix Analysis: Visualizing the trade-off between sensitivity and specificity.
Feature Significance Plot: Ranking the PCA components by their predictive power.
Distribution Analysis: Comparing the "Amount" and "Time" density for Normal vs. Fraudulent classes.


<img width="1375" height="500" alt="image" src="https://github.com/user-attachments/assets/a429002a-46f3-4b15-9ce0-ed40b63cfed8" />

<img width="1024" height="640" alt="image" src="https://github.com/user-attachments/assets/88d81e1d-5ed0-4d1c-b2ba-78699bed9d5c" />


<img width="1028" height="831" alt="image" src="https://github.com/user-attachments/assets/a16b9411-ba65-4645-9223-59ce9c87f3e8" />

