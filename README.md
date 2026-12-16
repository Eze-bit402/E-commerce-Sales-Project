# E-commerce Customer Sales Analysis 
This project will analyse the utilization of the e-commerce (online) website in  driving sales. Data collected at Blackwell's e-commerce customer's transaction data over a year will be analyzed to identify purchasing patterns between online and in-store modes of purchase.  
## Table of Contents
# Project Overview
# Data source 
# Tools & Libraries
# Methodology
# Trend Analysis & Visualizations 
# Key Findings
# Recommendations
# Author

## Project Overview
The goal of this project is to identify purchasing patterns, while doing that, this project aims to answer the following questions.
 - Total Revenue across each region?
 - Total transactions across each region?
 - Do customers in different  regions spend more per transaction? ( North, South, East, and West) And which region spends the most? 
 - If older customers buy more online than in-store, according to our VP of sales, how much did they spend in total and per transaction? 
 - What amount of electronics do older customers purchase per transaction? Do they buy more electronics online compared to younger customers who buy in-store? 
 - Does the age of a customer influence how much customers spend per transaction and in total?

## Data Source 
The primary dataset used for this analysis is the Demographic_Data(5).csv file, containing detailed information about each sale made by Blackwell Company.
* Size: 80,000 transactions
* Fields: purchase_channels, age, items, amount, region.
  
## 🛠️ Tools & Libraries

| Category | Tools |
|---|---|
| Language | R |
| Data Manipulation | tidyverse, dplyr |
| Machine Learning | caret, randomForest, c50, SVM|
| Data Visualization | ggplot2 |
| Correlation Analysis | corrplot |
| Reporting | R Markdown |

## 🔍 Methodology

1 **Data Cleaning**— handled missing values and removed duplicate transactions.
🧹Removal of duplicates using the code below
```{r}
commerce <- distinct(Demo)
```
2 **Exploratory Data Analysis** — distribution checks, outlier detection, category-level summaries.
(outlier detection using boxplot)
```{r}
boxplot(commerce$amount)
```
category-level summaries 
```{r}
commerce$purchase.mode <- factor(commerce$purchase.mode,
                        levels = c(0, 1),
                        labels = c("online", "in-store"))
```
factor() convert numeric region codes into meaningful categorical labels likewise purchase mode.
```{r}
commerce$region <- factor(commerce$region,
                        levels = c(1,2,3,4),
                        labels = c("North", "South","East","West"))
```
## Trend Analysis and Visualizations -
Q1: Total Revenue By Region
```{r}
ggplot(commerce, aes(x = region, y = amount)) +
  stat_summary(
    fun = sum,
    geom = "bar",
    fill = "purple",
    width = 0.7) +
  stat_summary(
    fun = sum,
    geom = "text",
    aes(label = paste0("₦", comma(..y..))),
    vjust = -0.25,# vertical justification, controls the vertical position of the text.
    size = 5,
    fontface = "bold") +
  scale_y_continuous(
    labels = function(x) paste0("₦", comma(x))) +
  labs(
    title = "Total Revenue by Region",
    x = "Region",
    y = "Amount") +
  theme_minimal()
```
<img width="3600" height="2400" alt="Total_Revenue_by_Region" src="https://github.com/user-attachments/assets/1dbc95a6-0eac-43c1-b7e5-6f03e58af73a" />

Q2: Total Transactions across each Region
```{r warning=FALSE}
ggplot(commerce, aes(x = region)) +
  geom_bar(fill = "darkred") + geom_text(
    stat = "count",
    aes(label = ..count..),
    position = position_dodge(width = 0.8),
    vjust = -0.3,
    size = 4,
    fontface = "bold" ) +
   scale_y_continuous(
    labels = function(x) paste0("₦", comma(x))) +
  labs(title = "Transactions Count by Region",
    x = "Region",
    y = "Count") +
  theme_minimal()
```
<img width="3600" height="2400" alt="Transactions_count_by_Region" src="https://github.com/user-attachments/assets/cf5b1b9e-d4b3-40c4-83d0-f62cd90ade9e" />

Q3: If older customers buy more online than in-store, according to our vp of sales

```{r}
ggplot(commerce, aes(x = age_range, fill = purchase.mode)) +
  geom_bar(position = position_dodge(width = 0.9)) +
  geom_text(
    stat = "count",
    aes(label = comma(..count..)),
    position = position_dodge(width = 0.9),
    vjust = -0.5,
    size = 3 ) +
  scale_y_continuous(labels = comma, expand = expansion(mult = c(0, 0.1))) +
  labs(
    title = "Customer Age-Range by Purchase Mode",
    x = "Age Range",
    y = "Number of Transactions",
    fill = "Purchase Mode") +
  theme_minimal() +
  theme(axis.text.x = element_text(angle = 45, hjust = 1))
```
<img width="3600" height="2400" alt="Customer_age-range_by_Purchase mode" src="https://github.com/user-attachments/assets/c710157c-798a-4306-a707-25505ffa430a" />

Q4: Are there differences in the age of a customer between regions
```{r warning=FALSE}
ggplot(commerce, aes(x=age_range,fill = region))+
  geom_bar(position = "dodge")+
  labs(title = "Age distribution of customers by region", x="Age Range", y="Number of customers")+
   scale_fill_brewer(palette = "Set3")                 
```
<img width="3600" height="2400" alt="Customer_age-range_by_Region" src="https://github.com/user-attachments/assets/02c65c2a-1a00-4c41-9569-427af7b534e6" />

 ## key Findings
 The analysis revealed significant regional differences in spending, with customers in the West region exhibiting the highest average transaction amounts. Adult customers formed the largest customer group, and purchasing behavior differed across age groups, with adults and middle-aged customers preferring in-store transactions, while elderly customers showed relatively higher online purchasing behavior.

Correlation and regression analysis showed that demographic variables such as region and purchase mode had limited predictive power for customer age, indicating that age is influenced by factors beyond the variables available in this dataset. However, classification models demonstrated that age and region can moderately predict purchase mode, and demographic and behavioral variables can also predict customer region with reasonable accuracy.

## Recommendations
1.	Blackwell should increase targeted online marketing campaigns for elderly customers, who show a higher propensity for online purchases.
   
	2.	The company should improve website usability and accessibility to encourage more online transactions among all age groups.
    
	4.	Regional spending insights should be used to design region-specific promotions and pricing strategies to maximize revenue.
    
	6.	Additional customer attributes such as income level, education, and loyalty membership should be collected to improve predictive modeling accuracy.

## 👩🏽‍💻 Author
Ezeigbokwe Blessing
Data Analytics | Machine Learning | R



