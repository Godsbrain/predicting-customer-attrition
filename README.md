Executive Summary
Customer attrition is a primary challenge for subscription-based businesses. High churn rates impact revenue and long-term growth. This project develops a predictive model to identify customers at risk of leaving, allowing the business to shift from reactive churn management to proactive, data-driven retention campaigns.

Key Findings
Predictive Performance: Our best-performing model (XGBoost) successfully identified churn patterns with an F1-Score of 0.587.
Business Insights: Feature importance analysis revealed that customer Age, Credit Score, and Active Membership status are the primary drivers of churn.
Strategic Recommendation: We recommend that the marketing team prioritize re-engagement campaigns for the "Inactive Member" segment, who show a statistically higher likelihood of churn.
Methodology
Data Preprocessing: Used ColumnTransformer and Pipeline to standardize numerical features and encode categorical variables, ensuring a robust, leak-free workflow.
Class Balancing: Addressed the inherent class imbalance (where churners are the minority) using SMOTE (Synthetic Minority Over-sampling Technique).
Optimization: Employed GridSearchCV to systematically tune model hyperparameters.
Interpretability: Integrated feature importance analysis to bridge the gap between complex machine learning predictions and clear, actionable business recommendations.
Model ComparisonHyperparameter tuning provided valuable insights into model stability. While default parameters yielded a strong baseline, further search space expansion is recommended for future iterations to improve upon the current performance.ModelF1 ScoreOriginal (Default Params)0.5869Tuned (GridSearch)0.4896
echnical Stack
Language: Python 3.x

Core Libraries: pandas, numpy, scikit-learn, xgboost, imblearn

Visualization: matplotlib, seaborn

Development Environment: Jupyter Notebooks

![Customer Churn Feature Importance](feature_importance.png)
