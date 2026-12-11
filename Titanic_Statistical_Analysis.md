<img width="687" height="392" alt="Passenger Age Distribution on the Titanic" src="https://github.com/user-attachments/assets/164b444c-54da-44aa-a7a6-31b2c5cb41dd" />

# Titanic Dataset: Statistical Analysis & Predictive Modeling

## Project Overview
This project applies core statistical concepts and regression models to the famous Titanic dataset (test set). 
The goal is to practice Exploratory Data Analysis (EDA), hypothesis testing (A/B testing logic), and predictive modeling using Python.

**Tools used:** Python, Pandas, NumPy, SciPy, Statsmodels, Matplotlib.

**Key Objectives:**
1. Analyze central tendency and dispersion (Age and Fare).
2. Detect outliers using the IQR method.
3. Perform a T-test to compare ticket fares across different classes.
4. Build a Linear Regression model to predict the ticket fare (Fare).

## 1. Data Loading and Initial Exploration
First, we load the dataset and inspect the first 5 rows. We notice missing values (NaNs) in columns like `Cabin`, which will need to be handled before modeling.

*Note: The `Embarked` column indicates the port of embarkation (S: Southampton, C: Cherbourg, Q: Queenstown).*

## 2. Descriptive Statistics (Central Tendency & Dispersion)
Let's analyze the age distribution. 
**Mean vs. Median:** The mean is slightly higher than the median, indicating a right-skewed distribution (a few older passengers pull the average up).
**Standard Deviation:** Shows a high variation in age, ranging from infants to the elderly.

## 3. Outlier Detection using IQR (Fare)
The `Fare` column is highly skewed. We use the Interquartile Range (IQR) method to identify extreme ticket prices.
**Interpretation:** Passengers paying above the Upper Bound are considered outliers (e.g., wealthy 1st-class passengers). 
This confirms that the median is a more robust measure than the mean for ticket prices.

## 4. Hypothesis Testing: 1st Class vs. 3rd Class Fares
We performed an independent two-sample T-test to check if the average fare paid by 1st class passengers is significantly different from the 3rd class.
**Null Hypothesis (H0):** There is no difference in the average fare between the two classes.
**Result:** The T-statistic is extremely high (14.06) and the p-value is ~0.00. 
**Conclusion:** We reject the null hypothesis. The difference in ticket prices between 1st and 3rd class is statistically significant and not due to random chance.

## 5. Linear Regression: Predicting Ticket Fare (OLS)
We built an Ordinary Least Squares (OLS) model to predict the `Fare` based on `Age`, `Sex`, and `Pclass` (Passenger Class).

**R-squared (0.358):** The model explains about 35.8% of the variance in ticket prices.
**Coefficient of Pclass (-34.19):** Holding age and sex constant, moving up one class level (e.g., from 3rd to 2nd, or 2nd to 1st) decreases the ticket price by an average of £34.19. This makes logical sense.
**Statistical Significance:** All variables (Age, Sex, Pclass) have p-values < 0.05, meaning they are all statistically significant predictors of the fare.

## 6. Conclusion and Next Steps
This analysis demonstrates how fundamental statistical measures and regression models can uncover patterns in historical data. 
