# Car Price Prediction using Ridge Regression (Snowflake Data)

This project builds a **Ridge Regression** model to predict car prices
using structured data retrieved from a **Snowflake data warehouse**.
The workflow demonstrates an end-to-end machine learning pipeline
including data extraction, preprocessing, model training, and evaluation.

---

## Data Source
- Platform: Snowflake
- Database: User-defined Snowflake database
- Schema: PUBLIC
- Table: User-defined table (e.g., car pricing data)
- Target column: `PRICE`

⚠️ **Important Security Note**  
Snowflake credentials must **never** be hardcoded in public repositories.
Use environment variables or a secure secrets manager in real deployments.

---

## Workflow

### 1. Data Extraction
- Connected to Snowflake using `snowflake-connector-python`
- Queried the specified table and loaded data into a pandas DataFrame
- Closed the database connection after data retrieval

---

### 2. Data Preparation
- Dropped non-informative identifier column (`CAR_ID`)
- Split data into:
  - Features (`X`)
  - Target (`y` = `PRICE`)
- Identified:
  - Numerical features (`int`, `float`)
  - Categorical features (`object`, `string`)

---

### 3. Train–Test Split
- Split data into training and testing sets
- 80% training, 20% testing
- Fixed random state for reproducibility

---

### 4. Data Preprocessing
Preprocessing is handled using a **ColumnTransformer**:
- Numerical features:
  - Standardized using `StandardScaler`
- Categorical features:
  - One-hot encoded using `OneHotEncoder`
  - Handles unseen categories safely

---

### 5. Model Training
- Algorithm: **Ridge Regression**
- Regularization strength (`alpha`) set to `10.0`
- Model and preprocessing combined using a **scikit-learn Pipeline**
- Pipeline ensures consistent preprocessing during training and inference

---

### 6. Model Evaluation
The model is evaluated on the test dataset using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

These metrics provide insight into prediction accuracy and model fit.

---

## Libraries Used
- pandas
- numpy
- scikit-learn
- snowflake-connector-python

---

## How to Run

### 1. Install dependencies
```bash
pip install pandas numpy scikit-learn snowflake-connector-python
