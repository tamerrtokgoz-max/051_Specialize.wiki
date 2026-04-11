## Water Quality Classification for Potability
> This project focuses on Environmental Data Science, specifically classifying whether water is safe for human consumption (potable) based on its chemical and physical properties. It addresses a critical public health challenge by automating the evaluation of water safety using machine learning.

## Technical Stack
* Algorithm: Built using a Random Forest Classifier, known for its ability to handle non-linear relationships and provide feature importance rankings.
* AutoML Integration: The project utilizes PyCaret, an open-source, low-code machine learning library, to streamline model selection, tuning, and comparison.
* Deployment Ready: The final model is exported as water_model.joblib for easy integration into web or mobile applications.
* Libraries: pandas for data profiling, PyCaret for the ML pipeline, and Seaborn/Matplotlib for exploratory data analysis (EDA).

## Feature Set & Chemical Analysis
* The model analyzes several key parameters to determine potability:
* pH Level: Assessing the acid-base balance of the water.
* Hardness: Measuring the concentration of calcium and magnesium salts.
* Solids (TDS): Total dissolved solids, indicating the mineralization level.
* Chloramines & Sulfates: Chemical residuals often used in water treatment.
* Conductivity & Turbidity: Physical indicators of water purity and clarity.

## Functional Workflow
* Exploratory Data Analysis (EDA): Checking for missing values (common in environmental sensors) and analyzing the distribution of "Potable" vs. "Not Potable" samples.
* Preprocessing: Handling outliers and normalizing chemical concentrations to improve model convergence.
* Model Training: Comparing multiple models through the PyCaret compare_models() function to ensure the Random Forest provides the highest F1-score.
* Validation: Testing the model on unseen data to ensure it can accurately detect unsafe water samples.

## Why This Matters
Water quality monitoring is a cornerstone of sustainable development. By using AI to predict potability, this project demonstrates how technology can assist in environmental monitoring and provide early warnings for water contamination.



<img width="1029" height="283" alt="image" src="https://github.com/user-attachments/assets/ce63e9f7-1cbf-488c-a5a0-edb05bcbbcda" />

<img width="980" height="316" alt="image" src="https://github.com/user-attachments/assets/4ee3e097-2922-497b-af3c-37fe2a59ddd7" />

<img width="910" height="820" alt="image" src="https://github.com/user-attachments/assets/7f4a3eaf-3a29-443e-9d7b-ebe0cd0ce972" />
