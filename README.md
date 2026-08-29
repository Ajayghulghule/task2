# 📊 Unemployment in India – Data Analysis

## 📌 Project Overview

This project performs **Exploratory Data Analysis (EDA)** on unemployment data in India using Python. The analysis focuses on understanding unemployment trends across different regions, time periods, and areas such as **Rural** and **Urban**.

The project uses the **Unemployment in India** dataset and applies data cleaning, statistical analysis, and data visualization techniques.

## 🎯 Objectives

* Analyze unemployment rates in India.
* Study monthly unemployment trends.
* Compare unemployment across different regions.
* Understand the difference between Rural and Urban areas.
* Analyze employment and labour participation rates.
* Perform statistical analysis using Pandas.
* Visualize unemployment trends using Matplotlib.
* Generate meaningful insights from the dataset.

## 🛠️ Technologies Used

* 🐍 Python
* 🐼 Pandas
* 📊 Matplotlib
* ☁️ Google Colab / Jupyter Notebook

## 📂 Dataset

The project uses the following dataset:

**Unemployment in India.csv**

The dataset contains the following columns:

| Column                                  | Description                         |
| --------------------------------------- | ----------------------------------- |
| Region                                  | Indian state/region                 |
| Date                                    | Date of observation                 |
| Frequency                               | Frequency of the data               |
| Estimated Unemployment Rate (%)         | Estimated unemployment percentage   |
| Estimated Employed                      | Estimated number of employed people |
| Estimated Labour Participation Rate (%) | Labour participation percentage     |
| Area                                    | Rural or Urban                      |

The dataset contains **28 regions** and observations for both **Rural and Urban** areas.

## 🔍 Project Steps

### 1. Import Required Libraries

```python
import pandas as pd
import matplotlib.pyplot as plt
```

### 2. Load the Dataset

```python
df = pd.read_csv("Unemployment in India.csv")
df.columns = df.columns.str.strip()
```

### 3. Data Inspection

The dataset is inspected using:

```python
print(df.info())
print(df.isnull().sum())
```

### 4. Data Cleaning

The `Date` column is converted into datetime format and missing values are removed.

```python
df["Date"] = pd.to_datetime(df["Date"], dayfirst=True)
df = df.dropna()
```

The original dataset contains 768 rows, with 740 complete observations remaining after removing missing values.

### 5. Descriptive Statistics

Statistical information is obtained using:

```python
print(df.describe())
```

The analysis shows an average unemployment rate of approximately **11.79%**, with unemployment values ranging from **0% to 76.74%** in the cleaned dataset.

### 6. Regional Analysis

The project examines the different regions included in the dataset.

```python
print(df["Region"].unique())
```

There are **28 unique regions** in the dataset.

### 7. Rural vs Urban Analysis

The distribution of observations between Rural and Urban areas is analyzed using:

```python
print(df["Area"].value_counts())
```

The dataset contains:

* **Urban:** 381 observations
* **Rural:** 359 observations

## 📈 Monthly Unemployment Trend

The average unemployment rate is calculated for each date:

```python
monthly = df.groupby("Date")["Estimated Unemployment Rate (%)"].mean()
```

A line chart is then created to visualize the monthly unemployment trend:

```python
plt.figure(figsize=(12,6))

plt.plot(
    monthly.index,
    monthly.values,
    marker='o'
)

plt.title("Monthly Unemployment Trend")
plt.xlabel("Date")
plt.ylabel("Unemployment Rate (%)")
plt.grid(True)

plt.show()
```

This visualization helps understand how unemployment changed over the analyzed time period.

## 📊 Key Findings

* The dataset contains unemployment information for **28 regions**.
* The analyzed period ranges from **May 2019 to June 2020**.
* Both **Rural and Urban** areas are included.
* The average unemployment rate is approximately **11.79%**.
* The highest recorded unemployment rate in the dataset is **76.74%**.
* The dataset provides information about estimated employment and labour participation rates.
* Monthly visualization helps identify changes in unemployment over time.

## 🔄 Project Workflow

```text
              Unemployment Dataset
                       ↓
                 Load CSV File
                       ↓
                 Data Inspection
                       ↓
              Check Missing Values
                       ↓
                  Data Cleaning
                       ↓
                Date Conversion
                       ↓
             Descriptive Statistics
                       ↓
              Regional Analysis
                       ↓
             Rural / Urban Analysis
                       ↓
             Monthly Trend Analysis
                       ↓
                Data Visualization
                       ↓
                 Key Insights
```

## 🚀 How to Run

### Google Colab

1. Open the `.ipynb` notebook in Google Colab.
2. Upload `Unemployment in India.csv`.
3. Run the cells from top to bottom.

### Jupyter Notebook

Install the required libraries:

```bash
pip install pandas matplotlib
```

Start Jupyter Notebook:

```bash
jupyter notebook
```

Open the project notebook and run the cells sequentially.

## 📁 Project Structure

```text
codealpha_Unemployment-in-India-Data-Analysis/
│
├── task_2.ipynb
├── Unemployment in India.csv
└── README.md
```

## 👨‍💻 Author

**Ajay A. Ghulghule**

## 🎓 Project Type

**Data Analysis / Exploratory Data Analysis (EDA)**

## 📜 License

This project is created for **educational and learning purposes**.
