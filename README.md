# Flight Price Analysis – Exploratory Data Analysis (EDA)

## Project Overview
This project focuses on analyzing flight prices using Python. It involves data inspection, data cleaning, exploratory data analysis, feature engineering, and categorical encoding to understand flight pricing patterns.

## Dataset
- **Dataset Name:** Flight Price Prediction
- **Source:** Kaggle
- **Dataset Link:** https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction
- **File Used:** Clean_Dataset.csv

The dataset contains information about airlines, source cities, destination cities, departure time, arrival time, duration, number of stops, class, days left, and flight prices.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

## Project Workflow

### 1. Data Loading and Initial Inspection
Loaded the dataset and examined its structure, columns, data types, and statistical summaries.

### 2. Data Quality Assessment
- Checked missing values.
- Identified and removed duplicate records.
- Examined categorical values.
- Detected price outliers using the IQR method.

### 3. Exploratory Data Analysis (EDA)
- Flight price distribution.
- Average price by airline.
- Price comparison by class.
- Price analysis by number of stops.
- Source and destination city analysis.
- Correlation heatmap.

### 4. Data Cleaning and Feature Engineering
Checked data types and created a new feature called `duration_minutes`.

### 5. Encoding Categorical Variables
Applied One-Hot Encoding using `pd.get_dummies()`.

### 6. Advanced Data Analysis and Insights
Analyzed:
- Average airline prices.
- Class-wise prices.
- Prices based on stops.
- Departure time and flight prices.
- Flight duration versus price.
- Days left versus average price.
- Number of flights by airline.

### 7. Final Dataset Summary
Summarized the final dataset and exported cleaned and encoded datasets into CSV files.

## Output Files
- `cleaned_flight_dataset.csv`
- `encoded_flight_dataset.csv`

## Conclusion
This project helped in understanding flight price patterns through exploratory data analysis and data preprocessing. It demonstrates the use of Python libraries for data analysis, visualization, and feature engineering.

## Author
**Meghana M P**

Artificial Intelligence and Machine Learning  
Sahyadri College of Engineering and Management
