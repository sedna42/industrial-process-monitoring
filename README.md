# Industrial Process Monitoring and Predictive Analytics

A Python-based data analysis project investigating industrial baking processes using approximately 17,500 production cycles across 14 ovens.

The project implements a modular pipeline for statistical analysis, anomaly detection, trend monitoring and cycle-time prediction. Techniques include robust statistical estimators, Mann–Kendall trend testing, gradient boosting, feature engineering and walk-forward validation, with particular attention to preventing data leakage.

The analysis identifies the production phases responsible for most cycle-time variability and achieves a median forecasting error of approximately 9 seconds for cycle duration. The pipeline also includes unit tests to assess the reliability of its individual components.

**Technologies:** Python, NumPy, Pandas, SciPy, Scikit-learn, Matplotlib.
