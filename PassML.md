## Password Strength Checker using Machine Learning
> This project focuses on enhancing cybersecurity by using Natural Language Processing (NLP) and Classification algorithms to evaluate the strength of user passwords. Instead of using traditional rule-based methods (e.g., checking for a minimum length), this tool learns from vast datasets of leaked and secure passwords to predict if a password is "Weak," "Medium," or "Strong."

## Technical Stack
> Algorithm: Random Forest Classifier was selected for its high accuracy and ability to handle complex features without overfitting.
> Feature Engineering (TF-IDF): Since passwords are text data, TF-IDF (Term Frequency-Inverse Document Frequency) vectorization is used to convert passwords into numerical vectors based on character patterns and token frequency.

> Dataset: Trained on a large-scale labeled dataset of common password combinations, special symbols, and alphanumeric patterns.
> Persistence: The trained model is exported using joblib as PWS_Model.pkl for real-time deployment.

## Core Workflow

> Tokenization: Passwords are broken down into character n-grams to identify common sub-strings used in weak passwords.
> Training: The Random Forest model analyzes the relationship between character distribution and password security levels.
> Prediction: When a user enters a new password, the system provides an immediate security score.
> Performance: The model achieves an impressive 99.9% accuracy on the test set, making it highly reliable for production environments.

## Why This Matters
> As credential stuffing and brute-force attacks become more sophisticated, static password rules are no longer enough. This project demonstrates how AI can be integrated into authentication systems to encourage users to create more resilient passwords.

<img width="929" height="456" alt="image" src="https://github.com/user-attachments/assets/9c305623-74b6-4033-9f25-5ee5ffddbdc2" />
