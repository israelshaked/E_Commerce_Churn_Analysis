# E-Commerce Customer Churn Analysis

This project analyzes customer churn on an e-commerce platform to understand the drivers of churn and build a data-driven, economically sound retention strategy (ROI).

## Project Goals

- **Behavioral analysis:** Identify the variables that affect churn probability (such as tenure, satisfaction, and complaints).
- **Economic analysis:** Calculate the break-even point for investing in customer retention (coupons/benefits) and maximize return on investment (ROI).
- **Models:** Use machine learning to predict at-risk customers and segment the customer base.

## Project Structure

- `code_models_2.ipynb`: The notebook containing the full workflow — from data cleaning and ETL to predictive modeling and economic analysis.
- `erd.png`: Entity-relationship diagram of the data warehouse.

## Key Findings

- The models identified approximately 87% of churning customers.
- The strongest churn drivers: low tenure, low cashback, complaints, and geographic distance from the warehouse.
- **Retention strategy:** A "Welcome Safeguard" campaign for new customers was found to be the most economical option, with positive net profit feasible even at modest success rates (above 8.5% of customers saved).

## Tools & Technologies

- **Programming language:** Python
- **Data analysis and processing:** Pandas, NumPy
- **Machine learning:** Scikit-learn (Perceptron model)
- **Visualization:** Matplotlib, Seaborn, Tableau
- **Environment:** Jupyter Notebook

![ERD Diagram](erd.png)

*This project was completed as part of the B.Sc. in Data Science degree.*
