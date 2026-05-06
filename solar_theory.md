# Solar Power Generation Forecasting System: A Detailed Explanation

## 1. Project Overview

This project aims to forecast the AC power generation of a solar power plant using historical generation data and weather sensor data. It follows a standard machine learning workflow: data exploration, feature engineering, model training, and inference. The system is divided into a series of Jupyter Notebooks, each handling a specific part of the process.

This document provides a comprehensive guide to setting up, running, and understanding the project.

## 2. Directory Structure

The project is organized into the following directories:

- `/data`: Contains the raw data files for solar generation and weather.
- `/models`: Stores the trained machine learning model and the data scaler.
- `/notebooks`: Contains the Jupyter Notebooks that form the core logic of the project.
- `/src`: (Optional) Can be used for storing helper functions or scripts.

## 3. Installation and Setup

To get the project running, follow these steps:

**Prerequisites:**
- Python 3.8+
- `pip` and `venv` for package and environment management.

**Step 1: Set up the Environment**

First, navigate to the `solar-forecasting-system` directory. It is highly recommended to use a virtual environment to manage project dependencies.

```bash
# Navigate to the project directory
cd solar-forecasting-system

# Create a virtual environment
python -m venv .venv

# Activate the virtual environment
# On Windows:
# .\.venv\Scripts\activate
# On macOS/Linux:
source .venv/bin/activate
```

**Step 2: Install Dependencies**

The required Python libraries are listed in the `requirements.txt` file. Install them using pip:

```bash
pip install -r requirements.txt
```
This will install libraries such as `pandas`, `scikit-learn`, `matplotlib`, and `jupyter`.

**Step 3: Place Data Files**

Ensure that the following data files are located in the `/data` directory:
- `Plant_1_Generation_Data.csv`
- `Plant_1_Weather_Sensor_Data.csv`
- `Plant_2_Generation_Data.csv`
- `Plant_2_Weather_Sensor_Data.csv`

## 4. Project Execution: The Workflow

The project is executed through a series of Jupyter Notebooks. You can launch the Jupyter environment by running the following command in your terminal:

```bash
jupyter notebook
```

This will open a new tab in your web browser where you can navigate to and run the notebooks.

### Notebook 1: `notebooks/01_data_exploration.ipynb`

- **Purpose:** To load, clean, and visualize the data for either Plant 1 or Plant 2.
- **Process:**
    1.  **Set `PLANT_ID`:** The user sets a `PLANT_ID` variable (1 or 2) at the top of the notebook.
    2.  **Loading Data:** It loads the corresponding generation and weather CSV files from the `/data` directory.
    3.  **Data Cleaning:** It handles data type conversions for date-time columns.
    4.  **Merging:** The generation and weather data are merged into a single DataFrame.
    5.  **Visualization:** It generates plots to show the relationships between different variables, such as `IRRADIATION` vs. `AC_POWER` and temperature trends. This step is crucial for understanding the data's characteristics.

### Notebook 2: `notebooks/02_model_training.ipynb`

- **Purpose:** To prepare the data, train a machine learning model, evaluate its performance, and save it for later use.
- **Process:**
    1.  **Set `PLANT_ID`:** Similar to the first notebook, you must set the `PLANT_ID`.
    2.  **Feature Engineering:** It creates new features from the `DATE_TIME` column, such as `hour`, `day_of_week`, `month`, and `year`. These help the model understand temporal patterns.
    3.  **Data Preprocessing:**
        - The data is split into a training set and a testing set.
        - `StandardScaler` is used to scale numerical features, which is essential for many ML models. The fitted scaler is saved for use during prediction.
    4.  **Model Training:** A `RandomForestRegressor` model is trained on the scaled training data to predict the `AC_POWER`.
    5.  **Evaluation:** The model's performance is evaluated on the test set using:
        - **Mean Absolute Error (MAE):** The average absolute difference between the predicted and actual values. For Plant 2, this was ~738W.
        - **Root Mean Squared Error (RMSE):** A measure of the magnitude of errors, giving more weight to larger errors. For Plant 2, this was ~1866W.
    6.  **Hyperparameter Tuning:** `GridSearchCV` is used to find the best combination of hyperparameters for the Random Forest model to improve its performance.
    7.  **Save Model:** The best-performing, tuned model and the data scaler are saved to the `/models` directory as `.joblib` files.

### Notebook 3: `notebooks/03_inference_pipeline.ipynb`

- **Purpose:** To use the saved model to make predictions on new, unseen data. This simulates how the model would be used in a real-world application.
- **Process:**
    1.  **Load Model and Scaler:** It loads the `.joblib` files for the trained model and scaler from the `/models` directory.
    2.  **Define Inference Function (`predict_power`):** This function is the core of the prediction pipeline. It:
        - Takes a dictionary of current weather data (`AMBIENT_TEMPERATURE`, `MODULE_TEMPERATURE`, `IRRADIATION`) as input.
        - Creates the time-based features (`hour`, `day_of_week`, etc.) from the current time.
        - Constructs a DataFrame with the exact feature columns the model was trained on.
        - Uses the **loaded scaler** to transform the input data.
        - Uses the **loaded model** to make a prediction.
        - Returns the predicted AC power value.
    3.  **Test the Function:** The notebook includes a sample `sample_weather_data` dictionary to demonstrate how to use the function and prints the resulting power prediction.

## 5. How to Launch and Predict

To get a power prediction, follow these steps:

1.  **Complete the setup and installation** as described in Section 3.
2.  **Run the training notebook (`02_model_training.ipynb`)** for the desired plant (`PLANT_ID`) to ensure the model (`.joblib` file) exists in the `/models` directory.
3.  **Launch Jupyter Notebook** (`jupyter notebook`) and open `notebooks/03_inference_pipeline.ipynb`.
4.  **Run the cells in order:**
    - The first cells will load the necessary libraries and the saved model/scaler.
    - Modify the `sample_weather_data` dictionary in the "Test Inference Function" section with the weather values for which you want a prediction.
    - Run the final cells. The output will display the predicted AC power.

## 6. Model Limitations

- **Accuracy:** The model is functional but has limitations. For Plant 2, the **Mean Absolute Error is ~738W** and the **Root Mean Squared Error is ~1866W**. On a system where peak power is around 12,000W, this error can be significant (10-15% of peak). The model is less accurate at predicting power generation during peak hours.
- **Scope:** This system provides a proof-of-concept. For a production-ready system, further work on model accuracy, robustness, and deployment (e.g., as a web API) would be necessary.

This concludes the detailed explanation of the solar power forecasting project.
