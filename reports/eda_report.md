# Exploratory Data Analysis Report

## 1. Project Overview

This report presents an exploratory data analysis of the **superstore** dataset.
The objective of this analysis is to explore sales performance, customer behavior, product categories, and regional trends through data cleaning, visualization, and statistical analysis.

The analysis aims to identify maeningful business patterns and generate actionable insights that support data-driven decision-making.


---


## 2. Dataset Description

The superstore dataset contains transactional sales data from a retail business. It includes information about customer orders, products, sales, shipping modes, categories, regions, states,....

### Dataset Information
- Dataset : SuperStore
- Records : 9800
- Features : 18
- Format : CSV

### Main Variables
- Order Date
- Ship Date
- Ship Mode
- Customer Name
- Category
- Sub-Category
- Product Name
- Customer Segment
- Region
- State
- City
- Sales


---


## 3. Data Cleaning

This dataset was cleaned before starting the analysis.
The following preprocessing steps were performed:

- Checked missing values
- Removed duplicate records
- Verified data types
- Prepared the dataset for exploratory analysis


---


## 4. Exploratory Data Analysis

Exploratory data analysis (EDA) was performed to better understand thr characteristics of the dataset and identify meaningful patterns.
The analysis was divided into numerical and categorical analysis.


---


## 4.1 Nummerical Analysis

The numerical analysis focuses on understanding the distribution and statistical properties of the quantitative variables, including sales and postal code.

### Summary Statistics

Descriptive statistics were calculated to understand the central tendency and variability of numerical variables.Metrics such as mean, median, standard deviation, minimum, maximum, and quartiles were examined to gain an overall understanding of the dataset.

### Sales Distribution

A histogram was used to visualize the distribution of sales values.
The distribution of sales is highly right-skewed.Most transactions involve relatively small sales amounts, while a limited number of transactions generate exceptionally high sales values.

### Outlier Analysis

A boxplot was used to identify potential outliers in the sales data.
Several high-value transactions were identified as outliers.These observations represent legitimate business transactions rather than data errors and were therefore retained for further analysis.


---


## 4.2 Categorical Analysis

Categorical variables were analyzed to better understand purchasing behavior across product categories, customer segment, shipping mode and geographical regions.

### Product Categories

Although Office Supplies records the highest number of transactions, Technology generates the largest share of total sales and also has the highest average sales per order.
This indicates that technology products are generally more expensive and contribute more significantly to overall revenue.

### Customer Segments

The customer segment represent the largest customer group and contributes the highest overall sales.
Corporate and Home Office customers account for smaller portions of total sales but still represent valuable market segments with growth potential.

### Shipping Modes

Standard Class is the most frequently selected shipping option, suggesting that customers generally prefer economical delivery services over faster shipping alternatives.

### Regional Analysis

Among all regions, the West generates the highest total sales, followed by the East region.
These results indicate that western markets represent the strongest revenue source for the company and may deserve additional marketing investment.

### State and City Analysis

California and NewYork are the leading states in terms of sales performance, while cities such as newyork city and los angeles contribute substantially to total revenue.
These locations represent key markets that drive business growth and should remain strategic priorities.


---


## 5. Business Insights

Based on exploratory analysis, several important business insights were bidentified:

1. Technology products generate the highest revenue despite having fewer orders than Office Supplies, indicating a higher average order value.
2. Office Supplies accounts for the largest number of transactions, making it the company's most frequently purchased product category.
3. The West region consistently outperforms other regions in total sales, suggesting a strong customer base and market presence.
4. California and New York contributes a significant portion of total revenue, making them key strategic markets.
5. Consumer Customers represent the largest customer segment and should remain the primary target for marketing campaigns.
6. Standard Class is the preferred shipping option, indicating that customers generally prioritize lower shipping costs over faster delivery.
7. High discount levels tend to reduce profitability, highlighting the importance of optimizing discount strategies.


---


## 6. Business Recommendations

Based on the findings of this analysis, the following recommendations are suggested:

1. **Expand the technology category**
- Technology products generate the highest revenue per order.Increasing inventory, promotions, and marketing efforts for this category could further boost total sales.

2. **Optimize discount strategies**
- Since higher  discounts are associated with lower profitability, discounts should be applied selectively to maintain healthy profit margins.

3. **Strengthen high-performing regions**
- The West region demonstrates the strongest sale performance.Maintaining customer engagement and expanding operations in this region could maximize revenue growth.

4. **Focus on key markets**
- California and NewYork are the company's most valuable markets.Localized marketing campaigns and customer retention strategies should be prioritized in these states.

5. **Improve sales in underperforming regions**
- Regions with relatively lower sales should be analyzed further to identify opportunities for targeted promotions and market expansion.

6. **Retain consumer customers**
- Since the consumer segment contributes the largest share of sales, loyalty programs, and personalized offers could help improve customer retention and lifetime value.

7. **Leverage Standard Class shipping**
- As most customers prefer standard class shipping, maintaining reliable and cost-efficient delivery services should remain a business priority.


---


## 7. Conclusion

This exploratory data analysis provided a comprehensive overview of the superstore dataset and revealed valuable patterns in sales performance, customer behavior, and regional trends.

The analysis showed that technology products are the primary revenue drivers, while Office Supplies account for the highest transaction volume.Additionally, the West region and the states of California and New York represent the company's strongest markets.The result also indicates that excessive discounting can negatively impact profitability.

Overall this project demonstrates how exploratory data analysis can transform raw business data into actionable insights that support strategic decision-making and improve overall businessperformance.


