# 🌾 Mississippi Soybean Yield Prediction

## Project Overview

This project looks at historical soybean yields across Mississippi counties to see whether the previous year's yield can help predict the following year's results.

Using real agricultural data from the USDA, a Linear Regression model was built and tested to see how well past soybean yields could help estimate future soybean yields.

The goal was to explore how machine learning can be used to better understand agricultural trends and support data-driven decisions.

## 📊 Dataset

**Source:** USDA National Agricultural Statistics Service (NASS), QuickStats

**Location:** Mississippi, United States

**Years:** 2016–2025

**Crop:** Soybeans

**Measurement:** Bushels per harvested acre

The original dataset contained 398 records. After removing combined-county records, 368 individual county-year records remained.

Fourteen counties had complete yield records for all ten years. Those counties were used to build the historical prediction model.

## 🛠️ Skills Demonstrated

- Python programming
- Data cleaning and preparation
- Exploratory data analysis
- Data visualization
- Linear Regression
- Training and testing machine-learning models
- Model evaluation using RMSE and R-squared
- Comparing model performance against a baseline

## 🔍 Project Approach

1. Collected historical soybean yield data from USDA QuickStats.
2. Reviewed the data and removed combined-county records and unnecessary columns.
3. Examined yearly and county-level soybean yield patterns.
4. Identified counties with complete historical records.
5. Used the previous year's yield to predict the following year's yield.
6. Trained a Linear Regression model using data from 2017–2023.
7. Tested the model using data from 2024–2025.
8. Compared the predictions with actual yields and evaluated the results.

## 📈 Model Results

| Evaluation | Result |
|---|---|
| Training Records | 98 |
| Testing Records | 28 |
| Linear Regression RMSE | 6.35 BU/Acre |
| Baseline RMSE | 7.19 BU/Acre |
| R-squared | 0.61 |
| RMSE Improvement | 11.7% |

The Linear Regression model performed better than simply using the previous year's yield as the prediction.

The R-squared score of 0.61 shows that the model explained about 61% of the differences in soybean yields within the test data.

Although the model followed the general pattern of actual yields, some predictions were higher or lower than the reported values.

## Challenges and Limitations

One challenge was that not every Mississippi county had soybean yield data for all ten years. Some records also represented combined counties rather than individual counties.

To keep the historical comparison consistent, the prediction model focused on 14 counties with complete records.

The model also used only one feature: the previous year's soybean yield. Other factors, such as weather, soil conditions, irrigation, and farming practices, were not included.

Because the model was tested on only 28 observations, the results should be viewed as an initial prediction model rather than a complete agricultural forecasting system.

## 💡 Key Takeaways

This project shows how historical agricultural data can be used to build and evaluate a simple machine-learning model.

It also highlights the importance of cleaning data, understanding missing information, and comparing model predictions against a basic reference point.

Future improvements could include adding weather, soil, and irrigation data to better understand the factors that influence soybean yields.

## 🔗 Data Source

USDA National Agricultural Statistics Service (NASS)

[USDA QuickStats](https://quickstats.nass.usda.gov/)
