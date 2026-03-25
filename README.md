# Intelligent Air Quality Prediction Model

## Abstract
This project focuses on the development and deployment of an intelligent air quality prediction system. By leveraging machine learning (ML) and Internet of Things (IoT) data streams, the model provides real-time predictions of the Air Quality Index (AQI). Utilizing historical data, the system employs ensemble-based regression methods—specifically **Random Forest** and **Light Gradient Boosting Machine (LightGBM)**—to forecast air quality for the upcoming day and week.

The workflow includes rigorous data cleansing, time-series decomposition, and advanced feature engineering using rolling and lag features. Evaluation results demonstrate high predictive accuracy, achieving a **Mean Absolute Error (MAE) of 6.8** and a **Root Mean Square Error (RMSE) of approximately 9.4** for next-day forecasts. The project also provides comprehensive geographic and categorical analysis, offering actionable insights into global air pollution levels.

---

## Key Features
*   **Real-Time AQI Prediction:** Forecasts for both the next 24 hours (1-day) and the upcoming week (7-day).
*   **Advanced Feature Engineering:** Incorporates lag features and rolling window statistics (mean, standard deviation) to capture temporal trends.
*   **Ensemble ML Models:** Uses Random Forest and LightGBM for robust and accurate regression performance.
*   **Data Visualization:** 
    *   Temporal AQI trends and distribution analysis.
    *   Actual vs. Predicted performance plots.
    *   Geographic AQI mapping (Choropleth maps).
    *   Country-wise air quality categorization (Good, Moderate, Harmful).
*   **IoT Integration:** Designed to process and analyze data streams from environmental sensors.

---

## Project Structure
*   `Air_Quality_Prediction_Model.ipynb`: The main Jupyter Notebook containing the full pipeline:
    1.  Data Loading & Preprocessing
    2.  Exploratory Data Analysis (EDA)
    3.  Feature Engineering (Lag & Rolling features)
    4.  Model Training (Random Forest, LightGBM)
    5.  Evaluation & Results Visualization
    6.  Model Serialization (using `joblib`)

---

## Technical Stack
*   **Language:** Python 3.12+
*   **Data Handling:** `pandas`, `numpy`
*   **Machine Learning:** `scikit-learn`, `lightgbm`
*   **Visualization:** `matplotlib`, `seaborn`, `plotly`
*   **Model Persistence:** `joblib`

---

## Results & Performance
The model demonstrates significant accuracy in predicting AQI values:
*   **Next-Day Prediction:** MAE ≈ 6.8, RMSE ≈ 9.4
*   **Analysis:** The system successfully categorizes air quality levels globally, identifying hotspots and trends that are crucial for environmental monitoring and long-term policy decisions.

---

## How to Use
1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/Air-Quality-Analytics.git
    ```
2.  **Install Dependencies:**
    ```bash
    pip install pandas numpy scikit-learn lightgbm matplotlib seaborn plotly joblib
    ```
3.  **Run the Notebook:**
    Open `Air_Quality_Prediction_Model.ipynb` in Jupyter Lab, Jupyter Notebook, or Google Colab to execute the analysis and training pipeline.

---

<!-- ## License
[Specify License, e.g., MIT] -->

## Author
**Manan Toshniwal**
