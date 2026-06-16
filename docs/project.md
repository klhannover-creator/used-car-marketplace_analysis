# German Used Car Market Analysis

## Project Objective

This project analyzes German used-car listing data to identify relevant price drivers, market patterns and pricing limitations.

The goal is to understand which vehicle characteristics influence used-car prices and how these insights can be interpreted from a business perspective.

The project is not intended to build a professional vehicle valuation tool. Instead, it focuses on exploratory data analysis, business-oriented interpretation and simple machine learning models.

---

## Business Questions

The analysis is structured around the following business questions:

1. Which brands, fuel types and transmission types dominate the dataset?
2. How do prices differ by brand, brand segment, fuel type and transmission type?
3. How are used-car prices related to vehicle age, mileage and engine power?
4. Can simple regression and classification models explain or classify vehicle prices?
5. What are the main limitations of the dataset and model results?

---

## Dataset

The analysis is based on a cleaned dataset of German used-car listings.

After data cleaning, the dataset contains:

- 249,821 used-car listings
- 0.50% of records removed during cleaning
- Average used-car price: around €25,096
- Median used-car price: around €19,888
- Average vehicle age: around 6.7 years
- Median vehicle age: 5 years

The cleaning process removed implausible records, including unrealistic vehicle years, extreme mileage values, unrealistic prices and implausible engine power values.

---

## Methodology

The project follows a structured data analysis workflow:

1. Data loading and inspection
2. Data cleaning and plausibility checks
3. Exploratory data analysis
4. Market structure analysis
5. Price comparison by key vehicle attributes
6. Price driver analysis
7. Simple regression modeling
8. Enhanced regression modeling
9. Price segment classification
10. Business interpretation and limitations

---

## Key Analyses

### Market Structure

The project analyzes which brands, fuel types and transmission types are most common in the dataset.

This helps to understand the composition of the used-car market sample before interpreting price differences.

### Price Differences

The analysis compares average and median prices across:

- Brand
- Brand segment
- Fuel type
- Transmission type
- Vehicle age groups
- Mileage groups
- Engine power groups

Median prices are especially important because vehicle prices can contain strong outliers.

### Price Drivers

The project investigates how vehicle price is related to:

- Vehicle age
- Mileage
- Engine power

The analysis confirms that newer vehicles, lower mileage and higher engine power are generally associated with higher prices.

---

## Modeling

### Simple Regression Model

A simple linear regression model was used to test how well basic numerical variables can explain used-car prices.

Input features:

- Vehicle age
- Mileage
- Engine power

Target variable:

- Price in euros

The model is useful for understanding the direction and strength of basic price drivers, but it is not precise enough for professional vehicle valuation.

### Enhanced Regression Model

An enhanced regression model was tested by adding categorical features such as:

- Brand
- Fuel type
- Transmission type

These text-based categories were transformed into numerical features before modeling.

The result shows that adding more variables does not automatically improve model performance. More detailed and cleaner vehicle-level data would be needed for a stronger pricing model.

### Price Segment Classification

Instead of predicting the exact price, the project also tests whether vehicles can be classified into broader price segments.

This approach is more robust than exact price prediction and can be useful for business applications such as market segmentation, prioritization or dealer steering.

---

## Key Findings

- Vehicle age, mileage and engine power are relevant price drivers.
- Brand and brand segment have a strong influence on price levels.
- Median prices are often more reliable than average prices because used-car prices include outliers.
- A simple regression model can explain part of the price variation, but is not accurate enough for precise vehicle valuation.
- Price segment classification is easier and more robust than exact price prediction.
- Additional categorical variables do not automatically improve model performance.
- Data quality and missing vehicle-level details limit the accuracy of advanced pricing conclusions.

---

## Limitations

The project has several limitations:

- The dataset may contain incorrect or inconsistent listing information.
- Some fuel-type classifications appear questionable and should be interpreted with caution.
- Important vehicle details such as exact model version, equipment level, condition, accident history or number of previous owners are missing.
- The models are simplified and are intended for analytical learning and business insight generation.
- The models should not be used as production-level pricing tools.

---

## Business Relevance

The project shows how used-car listing data can be used to generate business insights for automotive marketplaces, dealers or mobility companies.

Possible business applications include:

- Understanding market composition
- Identifying relevant price drivers
- Comparing price levels across segments
- Supporting dealer consulting
- Improving market transparency
- Building first ideas for pricing or lead-prioritization logic

---

## Conclusion

The analysis shows that used-car prices are influenced by a combination of vehicle age, mileage, engine power, brand and segment.

Simple machine learning models can support the interpretation of price patterns, but they require better and more detailed vehicle-level data for reliable price prediction.

The most useful outcome of the project is not a perfect price prediction model, but a structured understanding of market patterns, price drivers, data limitations and possible business applications.
