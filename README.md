# Flight Price Analysis – Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on analyzing flight price data using Python. Exploratory Data Analysis (EDA) and data preprocessing techniques are used to understand flight pricing patterns and identify factors that influence ticket prices.

## Dataset
- Dataset Name: Clean_Dataset.csv
- Format: CSV
- Data Source: Flight Price Prediction Dataset
- The dataset contains information about airlines, source cities, destination cities, departure time, arrival time, flight duration, number of stops, class, days left, and ticket prices.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Initial Inspection
- Imported the required Python libraries.
- Loaded the dataset from a ZIP file.
- Inspected the first and last records.
- Checked dataset dimensions, columns, data types, and statistical summaries.

### 2. Data Quality Assessment
- Checked missing values.
- Calculated missing value percentages.
- Visualized missing values using a heatmap.
- Identified and removed duplicate records.
- Checked unique categorical values.
- Detected price outliers using a boxplot and the IQR method.

### 3. Exploratory Data Analysis (EDA)
Created visualizations to analyze:
- Distribution of flight prices.
- Average flight prices by airline.
- Flight prices by class.
- Flight prices by number of stops.
- Average prices by source and destination cities.
- Correlation between numerical variables.

### 4. Data Cleaning and Feature Engineering
- Checked data types and missing values.
- Created a new feature called `duration_minutes`.
- Verified the cleaned dataset.

### 5. Encoding Categorical Variables
- Identified categorical columns.
- Applied One-Hot Encoding using `pd.get_dummies()`.
- Created an encoded
