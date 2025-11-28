# King County Housing EDA & Data Cleaning

This repository contains a full exploratory data analysis (EDA) on the **King County Housing Dataset**.  
The project focuses on **data cleaning**, **feature engineering**, **visualization**, and **correlation analysis** to understand housing price trends in the Seattle–King County region.

The notebook also exports a **cleaned dataset** (`kc_house_data_cleaned.csv`) ready for modeling or future machine learning work.

---

## 📁 Dataset
The dataset used is the **King County House Sales dataset**, which includes:
- House prices  
- Number of bedrooms/bathrooms  
- Square footage  
- Floors, waterfront status, condition  
- Geographical data (zipcode, latitude & longitude)  
- Sale dates  
- And many other attributes  

---

## 🔧 Steps Performed in This Project

### ✅ **1. Data Loading**
- Loaded raw CSV dataset using pandas.

### ✅ **2. Data Cleaning**
- Checked for missing values and duplicates  
- Confirmed the dataset had no missing or duplicate rows  
- Converted the `date` column to a proper datetime format  
- Created a new feature `total_area = sqft_living + sqft_lot`

### ✅ **3. Exploratory Data Analysis**
- Displayed dataset structure (`info`, `describe`, column overview)
- Distribution plots for:
  - Price
  - Bedrooms
  - Bathrooms
  - Square footage
- Outlier visualization with boxplots
- Distribution of houses per zipcode

### ✅ **4. Correlation Analysis**
- Generated a full correlation matrix using:
  - `df.corr(numeric_only=True)`
- Used a **seaborn heatmap** to visualize the relationship between numerical features

### ✅ **5. Exporting the Cleaned Dataset**
- Saved processed data to:
  ```
  kc_house_data_cleaned.csv
  ```

---

## 📊 Visualizations Used
- Histograms  
- Boxplots  
- Pairplots (where applicable)  
- Correlation heatmap  
- Bar charts (top zipcodes)

---

## 📦 Project Structure

```
/KingCountyHousingEDA
│── housedata.ipynb
│── kc_house_data.csv
│── kc_house_data_cleaned.csv
│── README.md
```

---

## ▶️ How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/Shahria-Faysal/HousePrice_EDA_Notebook.git
   ```

2. Install required Python packages:
   ```bash
   pip install pandas numpy matplotlib seaborn
   ```

3. Open the notebook:
   ```bash
   jupyter notebook housedata.ipynb
   ```

---

## 🧰 Requirements
- Python 3.8+
- pandas  
- numpy  
- matplotlib  
- seaborn  
- Jupyter Notebook

---

## 🚀 Future Enhancements
- Build a full machine learning price prediction model  
- Add geospatial visualizations  
- Add advanced feature engineering  
- Deploy as a dashboard (Streamlit or Flask)

---

## 📝 License
This project is open-source and free to use.

