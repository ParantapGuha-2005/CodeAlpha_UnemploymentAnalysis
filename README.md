# 📉 Unemployment Analysis with Python

## 📖 Overview
This project analyses unemployment trends in India using Python. It focuses on combining two different datasets to uncover insights across a continuous timeline from May 2019 to October 2020, covering pre-COVID, the COVID peak, and the recovery period. 

## 📊 Datasets
The project utilises two companion files from Kaggle's "Unemployment in India":
* 🔗 **Dataset Link:** https://www.kaggle.com/datasets/gokulrajkmv/unemployment-in-india
* **`Unemployment in India.csv`**: Contains data for 28 states from May 2019 to June 2020, featuring a rural versus urban split.
* **`Unemployment_Rate_upto_11_2020.csv`**: Contains data for 27 states from January 2020 to October 2020, adding geographic Zones (North/South/East/West/Northeast) and longitude/latitude coordinates.

## 🛠️ Technologies Used
* **Python 3**
* **pandas** (Data manipulation, cleaning, and merging)
* **NumPy** (Numerical operations)
* **matplotlib & seaborn** (Data visualization)
* **scikit-learn** (Imported for potential modelling and preprocessing)

## 🚀 Project Workflow
1. **Data Loading & Cleaning:** Importing the datasets, stripping leading whitespaces from headers and text columns, resolving duplicate column names (e.g., renaming `Region.1` to `Zone`), and dropping completely blank duplicate rows from the first dataset.
2. **Combining Datasets:** Creating two distinct analytical views:
   * `df_extended`: An uninterrupted national timeline spanning 18 months without double-counting overlaps.
   * `df_merged`: An inner join covering the six overlapping months (January–June 2020) to analyse Rural/Urban areas and geographic Zones together.
3. **Exploratory Data Analysis (EDA):** Visualising the national average unemployment rate, Rural vs Urban rates over time, top 10 states by unemployment, and breakdowns by specific periods and zones.

## 🏆 Key Insights
* **The National Trend:** The national unemployment rate held a stable ~9-10% pre-COVID baseline, spiked drastically in April-May 2020, and recovered to slightly below the baseline by October 2020.
* **Urban vs. Rural:** Urban unemployment consistently ran higher than Rural unemployment before COVID and across every zone. However, during the COVID peak, Rural unemployment jumped by a larger relative amount (roughly doubling), showing higher volatility during the initial shock.
* **Regional Disparities:** The West zone maintained the lowest unemployment rates in both Rural and Urban categories, whereas the East and North zones experienced the highest rates.

## 💡 How to Use
1. Clone this repository or download the notebook file.
2. Ensure you have a Python environment set up with Jupyter Notebook or Google Colab.
3. Install the required Python libraries if running locally (`pip install pandas numpy scikit-learn matplotlib seaborn`).
4. Run the notebook cells sequentially. 
5. When prompted in the first code cell, upload both `Unemployment in India.csv` and `Unemployment_Rate_upto_11_2020.csv` to proceed with the analysis.
