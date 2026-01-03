📦 Flipkart Customer Service Satisfaction (CSAT) Prediction
📌 Project Overview

  In the highly competitive e-commerce space, customer satisfaction (CSAT) plays a crucial role in customer retention and brand loyalty.
  This project focuses on predicting customer dissatisfaction using structured customer service interaction data from Flipkart.
  
  The objective is not just high accuracy, but to identify dissatisfied customers early, enabling proactive intervention and continuous service improvement.

🎯 Business Objective

    Predict whether a customer is Satisfied or Not Satisfied
    
    Identify key operational drivers of dissatisfaction
    
    Support data-driven decisions to:
    
    Improve customer service workflows
    
    Reduce customer churn
    
    Optimize agent and process performance

🗂️ Dataset Description

    The dataset captures customer support interactions across multiple channels.
    
    Key Feature Groups
    Interaction Details
    
    Channel name
    
    Category & Sub-category of issue
    
    Agent shift
    
    Operational Metrics
    
    Resolution time
    
    Tenure bucket
    
    Organizational Ownership
    
    Agent
    
    Supervisor
    
    Manager
    
    Target Variable
    
    CSAT Score (converted to binary)

⚠️ Text-based customer remarks were intentionally excluded and planned as a separate NLP-focused project.

⚙️ Tech Stack & Libraries

    Python
    
    Data Handling: pandas, numpy
    
    Visualization: matplotlib, seaborn
    
    Machine Learning:
    
    scikit-learn
    
    XGBoost
    
    Modeling Techniques:
    
    Pipelines
    
    ColumnTransformer
    
    OneHotEncoding
    
    Cross-validation
    
    Hyperparameter tuning

🧹 Data Preprocessing

    Removed irrelevant and high-missing-value columns
    
    Converted date-time fields
    
    Engineered resolution time (in minutes)
    
    Handled missing values
    
    One-hot encoded categorical variables
    
    Created a binary target variable:
    
    Satisfied
    
    Not Satisfied

⚖️ Class Imbalance Handling

    Dataset was highly imbalanced
    
    Applied:
    
    class_weight='balanced'
    
    scale_pos_weight in XGBoost
    
    Evaluated models using F1-score, not accuracy

🤖 Modeling Approach
    Models Evaluated
    
    Logistic Regression (baseline)
    
    Decision Tree
    
    Random Forest
    
    Linear SVM
    
    XGBoost (final model)
    
    Evaluation Strategy
    
    Train–test split (80/20)
    
    Cross-validation for fair comparison
    
    F1-score as the primary metric

🏆 Final Model: XGBoost

    Selected based on cross-validated F1-score
    
    Performed best among all models
    
    Hyperparameter tuning using RandomizedSearchCV
    
    Final Test Performance
    Metric	Value
    Accuracy	~68%
    Recall (Not Satisfied)	~59%
    F1 (Not Satisfied)	~0.39
    Weighted F1	~0.71

📌 Accuracy dropped compared to baseline models, but recall and F1 for dissatisfied customers improved significantly, aligning better with business goals.

📊 Key Business Insights

    Return-related issues are the strongest drivers of dissatisfaction
    (Return requests, damaged items, reverse pickup issues)
    
    Fraud and missing item complaints heavily impact CSAT
    Customers perceive these as trust-breaking events
    
    Seller-side failures (seller-cancelled orders) significantly reduce satisfaction
    
    Installation & technician visits affect post-purchase experience
    
    Resolution time is critical
    Faster resolution → higher satisfaction
    
    Email channel shows higher dissatisfaction, indicating weaker async support
    
    Team-level performance matters
    Certain supervisors and managers appear as influential features

🧠 Machine Learning Insights
    
    Issue Sub-category is the strongest predictor
    
    Structured operational data has a performance ceiling
    
    Model learns problem severity, not individual agents
    
    No data leakage detected
    
    Feature importance aligns strongly with business intuition
    
    🔍 Feature Importance Highlights
    
    Top contributing features include:
    
    Return requests
    
    Fraudulent user complaints
    
    Missing items
    
    Seller cancelled orders
    
    Installation/demo issues
    
    Resolution time
    
    This confirms the model captures real operational pain points.

🚧 Limitations

    No customer history data
    
    No SLA breach indicators
    
    No text sentiment analysis
    
    Limited behavioral features
    
    These constraints cap overall model performance.

🚀 Future Work

    Add text sentiment analysis from customer remarks (separate project)
    
    Include customer interaction history
    
    Engineer SLA-based features
    
    Threshold optimization for business-specific trade-offs
    
    Extend to multiclass CSAT prediction (1–5)

📌 Key Takeaway

    Structured customer service data alone can meaningfully predict dissatisfaction, but significant performance gains require textual sentiment and richer           behavioral features.
