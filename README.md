Spatio-Temporal Explainable AI for Urban Air Quality Forecasting
This repository contains an MSc Data Science project that develops a spatio-temporal explainable AI framework for urban air quality forecasting using synthetic environmental signal fusion [file:87]. The study compares XGBoost, LSTM, and Transformer models for Air Quality Index prediction and evaluates both predictive accuracy and interpretability using SHAP, LIME, and attention-based analysis [file:87].
Project Overview
Urban air pollution is a major environmental and public health challenge, and accurate AQI forecasting can support better planning, monitoring, and policy decisions [file:87]. This project builds a synthetic multi-source environmental dataset and uses it to test machine learning and deep learning models across short-, medium-, and long-term forecasting horizons [file:87].
Objectives
•	Develop a synthetic spatio-temporal urban environmental dataset by integrating meteorological and anthropogenic signals for AQI forecasting [file:87].
•	Compare the predictive performance of XGBoost, LSTM, and Transformer models using standard evaluation metrics [file:87].
•	Evaluate model interpretability using SHAP, LIME, and Transformer attention mechanisms for policy-relevant insights [file:87].
Methodology
The project follows a comparative experimental design with synthetic dataset construction, feature engineering, model development, evaluation, and explainability analysis [file:87]. Time-aware validation is used through ordered train-test splitting, rolling window validation, and synthetic stress testing under scenarios such as sudden pollution spikes, traffic surges, and adverse weather conditions [file:87].
Models Used
•	XGBoost
•	LSTM
•	Transformer
Evaluation Metrics
The models are assessed using RMSE, MAE, R-squared, and MAPE across 1-hour, 6-hour, and 24-hour forecasting horizons [file:87]. This helps measure short-term accuracy, medium-term sequence learning, and long-term forecasting capability [file:87].
Key Findings
The Transformer model delivered the strongest overall predictive performance, especially for long-term forecasting, due to its ability to capture long-range dependencies through attention mechanisms [file:87]. LSTM performed well for medium-term temporal learning, while XGBoost was particularly effective for short-term prediction and offered the highest interpretability among the three models [file:87].
Explainability
The project uses SHAP for global and local feature importance, LIME for individual prediction explanations, and Transformer attention analysis to inspect time-step relevance [file:87]. Results show that meteorological factors such as wind speed, temperature, and humidity were among the most influential variables, alongside anthropogenic features like traffic and industrial activity [file:87].
Tools and Technologies
•	Python
•	Pandas
•	NumPy
•	Scikit-learn
•	XGBoost
•	TensorFlow / Keras
•	Matplotlib
•	SHAP
•	LIME
Potential Repository Structure
├── data/
│   └── synthetic_urban_aqi_dataset.csv
├── notebooks/
│   └── air_quality_forecasting.ipynb
├── src/
│   ├── data_generation.py
│   ├── feature_engineering.py
│   ├── train_models.py
│   ├── evaluate_models.py
│   └── explainability.py
├── results/
│   ├── model_metrics.csv
│   ├── shap_outputs/
│   ├── lime_outputs/
│   └── stress_test_results/
└── README.md

Applications
This work is relevant to smart city systems, environmental monitoring, public health planning, and policy-support applications where both predictive performance and model transparency are important [file:87]. It also shows how synthetic data can be used to support controlled experimentation when real-world environmental datasets are incomplete, noisy, or difficult to access [file:87].
Author
Dharani Nagarajan
MSc Data Science, Coventry University [file:87]
Project Title
Developing a Spatio-Temporal Explainable AI Framework for Urban Air Quality Forecasting Using Synthetic Environmental Signal Fusion: A Comparative Study of XGBoost, LSTM and Transformer Models [file:87]
