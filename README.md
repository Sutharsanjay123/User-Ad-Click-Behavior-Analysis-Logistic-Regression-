# 📊 Ad Click Prediction using Logistic Regression

This project applies **Logistic Regression** to predict whether a user will click on an online advertisement (1) or not (0), based on their demographics and browsing behavior.  
The dataset is a synthetic "Advertising Data" set commonly used for practicing binary classification.

---

## 📁 Dataset

The dataset contains the following features:

- **Daily Time Spent on Site**: Consumer time on site in minutes  
- **Age**: Customer age in years  
- **Area Income**: Average income of geographical area of consumer  
- **Daily Internet Usage**: Average minutes a day consumer is on the internet  
- **Ad Topic Line**: Headline of the advertisement  
- **City**: City of consumer  
- **Male**: Whether or not consumer was male (binary)  
- **Country**: Country of consumer  
- **Timestamp**: Time at which consumer clicked on Ad or closed window  
- **Clicked on Ad**: (Target) 0 = No, 1 = Yes  

---

## 🛠️ Tech Stack

- **Python**: Data processing and model building  
- **Pandas, NumPy**: Data manipulation  
- **Matplotlib, Seaborn**: Data visualization & EDA  
- **Scikit-learn**: Model building & evaluation (Logistic Regression, train-test split, metrics)  
- **Jupyter Notebook**: Analysis and documentation  

---

## 🔎 Steps Involved

1. **Data Exploration**  
   - Loaded and explored dataset using Pandas.  
   - Checked data distributions, missing values, and summary statistics.  

2. **Exploratory Data Analysis (EDA)**  
   - Visualized Age vs. Clicks, Time Spent vs. Clicks, and Income distributions.  
   - Correlation heatmap to identify strongest predictors.  

3. **Data Preprocessing**  
   - Dropped irrelevant columns (`Ad Topic Line`, `Timestamp`).  
   - Encoded categorical variables (`Male`, `Country`, `City`).  
   - Standardized numerical features for better model performance.  

4. **Model Building**  
   - Split data into training and test sets (80/20).  
   - Trained a **Logistic Regression** model.  
   - Evaluated with accuracy, confusion matrix, precision, recall, and ROC-AUC.  

5. **Results & Insights**  
   - Achieved ~85% accuracy on test data.  
   - **Key insights**:  
     - Older users are more likely to click ads.  
     - Users spending more daily time on sites are less likely to click ads.  
     - Higher income areas correlate with fewer ad clicks.  

---

## 📊 Results

- **Accuracy**: ~85%  
- **ROC-AUC**: ~0.91  
- **Top Features Influencing Clicks**: Age, Daily Time Spent on Site, Daily Internet Usage  

---

## 🚀 Future Improvements

- Try other classifiers (Random Forest, XGBoost) to compare performance.  
- Feature engineering (extract hour/day from Timestamp, group by City/Country).  
- Build a **Streamlit dashboard** for user input → predict ad-click probability interactively.  

---

