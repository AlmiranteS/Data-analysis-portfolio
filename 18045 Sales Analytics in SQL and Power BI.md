<img width="889" height="501" alt="18000 Sales Analytics SQL_PBI" src="https://github.com/user-attachments/assets/09fb0b55-0ec9-439e-8f9d-a912ff034aa2" />

**18045 SALES TRANSACTIONS ANALYTICS**

**Project Description**: in this project a worked on the same 18045 sales transactions archieve that I previously worked on in Python (you can find it in my portfolio).
I worked in SQL writing the queries and creating the views. And I passed it to the Power BI, where I finally built the visuals in a Dashboard.

**What did I exactely do?**

**In MySQL**: 

I created the table with its headers, defining its collumn datatype and dimension, I loaded the dataset and after checking the dataset integrity,
I started cleaning and processing the data. **In this step**, I treated the null values, the inconsistent names, and trailled spaces, using **CASE WHEN**, **CONCAT**, **UPPER**,
**lower**, **Trim**, **is null**. **In the next step**, I performed the descriptive analylis, writing queries to check the revenue, profit, ticket average, profit margin, and so,
according to the pillars of the Key Performance Indicators, using aggregate functions as **Sum, AVG, Count**, rounding (**round**) grouping (**Group by**) and ordering (**Order by**). 
After that, I created the Views, usig **Create or Replace Views**, to encapsulate business logic.

**In Power BI**:

**In the last step**, I connected it to the Power BI, where I performed the visualization process, which results are showed here above. 

**Business Insights**

There are so many busines insights we can get from this dataset, I´m going to show some of them, according to the visual that I loaded above:
1 - I identified that dicounts above 20% can arode the profit margins;
2 - The electronics category drives revenue, but its margin is low compared to furniture;
3 - The age band that gives more revenue is composed by individuals from 25 to 54 years old, and its customer genders are balanced;
4- The Sales Channels that give more revenue is online. 
5 - In the last 4 years the revenue and profit grew up annually, except a little fall down recorded in 2024.
