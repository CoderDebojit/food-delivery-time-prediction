<div align="center">

# 🍔 Food Delivery Time Prediction

### Machine Learning Project for Predicting Food Delivery Time Using Regression Models

<img src="https://img.shields.io/badge/Python-3.10-blue?style=for-the-badge&logo=python" />
<img src="https://img.shields.io/badge/Scikit--Learn-ML-orange?style=for-the-badge&logo=scikitlearn" />
<img src="https://img.shields.io/badge/Pandas-Data%20Analysis-black?style=for-the-badge&logo=pandas" />
<img src="https://img.shields.io/badge/Status-Completed-success?style=for-the-badge" />
<img src="https://img.shields.io/badge/License-MIT-green?style=for-the-badge" />

</div>

---

# 📌 Project Overview

This project focuses on predicting food delivery time using Machine Learning techniques.  
The model analyzes multiple delivery-related factors such as:

- Distance
- Weather conditions
- Traffic density
- Vehicle condition
- Delivery person ratings
- Order details

The objective is to improve delivery time estimation accuracy using regression-based ML algorithms.

---

# 🎯 Problem Statement

Food delivery companies need accurate delivery time predictions to improve:

- Customer satisfaction
- Delivery efficiency
- Logistics planning
- Resource optimization

This project builds a machine learning model capable of estimating delivery time based on operational and environmental factors.

---

# 📂 Dataset Information

Dataset Source:

🔗 https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset

Suggested Notebook:

🔗 https://www.kaggle.com/code/gauravmalik26/food-delivery

The dataset contains various delivery-related features useful for predictive analysis and feature engineering.

---

# 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming Language |
| Pandas | Data Manipulation |
| NumPy | Numerical Operations |
| Matplotlib | Data Visualization |
| Seaborn | Statistical Visualization |
| Scikit-learn | Machine Learning |
| Jupyter Notebook | Development Environment |

---

# 📁 Project Structure

```bash
food-delivery-time-prediction/
│
├── screenshots/
│   ├── data-overview.png
│   ├── eda-analysis.png
│   ├── distance-analysis.png
│   ├── model-evaluation.png
│   ├── feature-importance.png
│   └── live-inference.png
│
├── food-delivery-time-prediction.ipynb
├── requirements.txt
├── README.md
├── .gitignore
└── LICENSE
```
---

# 🔍 Exploratory Data Analysis (EDA)

The project includes detailed exploratory analysis such as:

- Missing value analysis
- Correlation heatmaps
- Feature distribution
- Outlier detection
- Relationship between delivery factors

---

# ⚙️ Feature Engineering

Several preprocessing and feature engineering techniques were applied:

- Label Encoding
- Feature Selection
- Data Cleaning
- Handling Missing Values
- Data Transformation

---

# 🤖 Machine Learning Models

The following models were explored:

- Linear Regression
- Decision Tree Regressor
- Random Forest Regressor
- XGBoost Regressor *(if implemented)*

---

# 📊 Model Evaluation

Evaluation Metrics Used:

- R² Score
- MAE (Mean Absolute Error)
- RMSE (Root Mean Squared Error)

Example:

```text
R² Score: 0.82
RMSE: 4.1
```

<!-- > Update the above metrics with your actual project results. -->

---
# 📸 Project Screenshots

## 🧾 Dataset Overview & Missing Value Analysis

The initial stage of the project includes dataset preview, data type inspection, and missing value analysis to understand the quality and structure of the dataset.

![Dataset Overview](screenshots/data-overview.png)

---

## 📊 Exploratory Data Analysis (EDA)

Exploratory Data Analysis was performed to identify patterns and relationships between delivery-related features such as weather conditions, traffic density, and delivery time.

### Key Insights:
- Orders are distributed differently across weather conditions.
- Traffic congestion significantly impacts delivery time.
- High traffic and jam conditions lead to increased delivery duration.

![EDA Analysis](screenshots/eda-analysis.png)

---

## 📍 Distance vs Delivery Time Analysis

Geographical distance between restaurant and delivery location was calculated using the Haversine Formula.

The scatter plot below shows the relationship between travel distance and delivery time.

### Observation:
- Delivery time generally increases with distance.
- Traffic and weather conditions also contribute significantly to delivery delays.

![Distance Analysis](screenshots/distance-analysis.png)

---

## 🤖 Model Training & Evaluation

Multiple regression models were trained and evaluated using unseen test data.

### Models Used:
- Random Forest Regressor
- XGBoost Regressor

### Evaluation Metrics:
- R² Score
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

### Best Performance:
- XGBoost achieved the highest R² score with lower prediction error.

![Model Evaluation](screenshots/model-evaluation.png)

---

## 📈 Feature Importance Analysis

Feature importance analysis was performed to identify the most influential factors affecting food delivery time prediction.

### Key Insight:
- Weather conditions emerged as one of the top driving factors for ETA prediction.

![Feature Importance](screenshots/feature-importance.png)

---

## 🍔 Live Inference & Prediction Results

The trained XGBoost model was tested on random unseen delivery samples to simulate real-world predictions.

### Prediction Summary:
- Average prediction error remained close to only a few minutes.
- Model demonstrated strong generalization capability on unseen data.

![Live Inference](screenshots/live-inference.png)

---

# 🚀 How to Run the Project

## 1️⃣ Clone Repository

```bash
git clone https://github.com/CoderDebojit/food-delivery-time-prediction.git
```

---

## 2️⃣ Navigate to Project Folder

```bash
cd food-delivery-time-prediction
```

---

## 3️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

## 4️⃣ Run Jupyter Notebook

```bash
jupyter notebook
```

---

# 📦 Requirements

Example dependencies:

```txt
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
xgboost
```

Generate automatically using:

```bash
pip freeze > requirements.txt
```

---

# 🔮 Future Improvements

- Streamlit Web Application
- FastAPI Integration
- Model Deployment
- Docker Support
- Real-Time Prediction API
- Hyperparameter Tuning

---

# 📈 Learning Outcomes

Through this project, I gained practical experience in:

- Machine Learning workflows
- Feature Engineering
- Regression techniques
- Data preprocessing
- Model evaluation
- Exploratory Data Analysis

---

# 📜 License

This project is licensed under the MIT License.

---

# 🙌 Acknowledgements

Special thanks to the Kaggle dataset creator for providing the public dataset for learning and research purposes.

Dataset Credit:

🔗 https://www.kaggle.com/datasets/gauravmalik26/food-delivery-dataset

---

# 👨‍💻 Author

## Debojit Dhali

- GitHub: https://github.com/CoderDebojit
- LinkedIn: https://www.linkedin.com/in/debojit-dhali-bb7726171/

---

<div align="center">

### ⭐ If you found this project useful, consider giving it a star!

</div>