# **Product Demand Forecasting & Web App**

This is a end-to-end machine learning project where I explored retail sales data, trained a tuned XGBoost Regressor to predict product demand, and built a simple Streamlit web app to test out predictions in real time.

### Overview:
For any retail store, knowing how much stock to keep on hand is super important—too little and you run out of popular items, too much and you waste money on excess inventory. In this project, I analyzed historical retail data (from 2022 onward) to figure out what actually drives customer demand and used those patterns to build a working forecasting tool.

###Findings During EDA:
While exploring and visualizing the dataset, a few clear trends stood out:
• Best-Selling Categories: Groceries had the highest overall demand by far, followed by Clothing, Furniture, Toys, and Electronics.
• Promotions & Pricing: Running a promotion gives demand a noticeable boost, and as expected, lower discounted prices lead to higher sales volume.
• Seasonality & Weather: Demand peaks in the summer (especially in June and August) and on sunny days, while slowing down during rainy or snowy weather and epidemic periods.
• Most Important Features: When checking feature importance on the trained model, Promotion and Product Category turned out to be the biggest factors in predicting demand.


## Dataset & Features:
The dataset (demand_forecasting.csv) contains historical retail store records across multiple regions and product categories.

### Model Predictor Features (X):
• Price: Base product price
• Discount: Discount percentage applied (0–100%)
• Inventory Level: Current stock units available
• Promotion: Promotional status (0 = No Promotion, 1 = Active Promotion)
• Competitor Pricing: Competing product price in the market
• Category: Product category (encoded via LabelEncoder)

### Target Variable (y):
• Demand: Predicted product demand in units


### Model Training & Hyperparameter Tuning:
• Train/Test Split: 80% training data, 20% testing data.
• Hyperparameter Optimization: Tuned using RandomizedSearchCV (25 iterations, 3-fold cross-validation) optimizing for Negative Mean Absolute Error (MAE).
• Best Hyperparameters Found:
	• n_estimators: 300
	• max_depth: 8
	• learning_rate: 0.05
	• subsample: 0.8
	• colsample_bytree: 1.0
	• min_child_weight: 5
• Evaluation: Evaluated on the test set using Root Mean Squared Error (RMSE ~ 35).
