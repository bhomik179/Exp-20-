# Exp-20-

```markdown
# exp-EDA-COVID19

# **Experiment: Exploratory Data Analysis of Global COVID-19 Data**

---

## **1. AIM**
To perform exploratory data analysis (EDA) on global COVID-19 datasets using Python in order to identify infection trends, recovery rates, and geographical distribution across countries and Indian states.

---

## **2. Theory for Analysis**

### **A. Data Preprocessing (Data Cleaning and Preparation)**
- **Purpose**: To prepare raw COVID-19 data for analysis by removing irrelevant information and ensuring consistency.  
- **Process**:  
  - Load dataset using Pandas  
  - Drop unnecessary columns such as `SNo` and `Last Update`  
- **Impact**:  
  - Reduces noise in the dataset  
  - Ensures focus on meaningful variables like Confirmed, Recovered, and Deaths  

---

### **B. Feature Engineering (Active Case Calculation)**
- **Purpose**: To derive meaningful insights by creating new variables from existing data.  
- **Formula Used**:  
```

Active = Confirmed - Recovered - Deaths

```
- **Interpretation**:  
- Represents currently infected individuals  
- Provides a more accurate measure of ongoing pandemic impact  

---

### **C. Temporal Analysis (Latest Data Filtering)**
- **Purpose**: To analyze the most recent snapshot of the pandemic for accurate insights.  
- **Method**:  
```

df['ObservationDate'].max()

```
- **Impact**:  
- Filters dataset to the latest available date  
- Ensures analysis reflects current trends rather than historical averages  

---

### **D. Data Aggregation (Country-Level Analysis)**
- **Purpose**: To combine regional data into country-level summaries for global comparison.  
- **Method**:  
```

groupby() and sum()

```
- **Insights**:  
- Identifies highly affected countries  
- Highlights global hotspots such as:
  - United States  
  - India  
  - Brazil  

---

### **E. Geospatial Visualization (Choropleth Mapping)**
- **Purpose**: To visualize the geographical spread of COVID-19 across the world.  
- **Tool Used**:  
```

plotly.express.choropleth

````
- **Visual Encoding**:  
- Color intensity represents magnitude of cases  
- Reds → Confirmed cases  
- Greens → Recovered cases  
- **Impact**:  
- Enables quick identification of high-risk regions globally  

---

### **F. Regional Analysis (India State-Level Study)**
- **Purpose**: To perform detailed analysis within India for localized insights.  
- **Process**:  
- Filter dataset for India  
- Handle missing values:
  ```
  fillna("Unknown")
  ```
- Aggregate state-wise data  
- **Insights**:  
- Identifies high-impact states such as:
  - Maharashtra  
  - Karnataka  

---

## **3. Conclusion**
The experiment demonstrates that exploratory data analysis combined with effective visualization techniques can uncover meaningful insights from large datasets. By applying preprocessing, feature engineering, aggregation, and geospatial visualization, it becomes possible to identify global COVID-19 trends and regional variations. The analysis highlights the importance of both country-level and state-level perspectives, especially in densely populated nations like India.
````
