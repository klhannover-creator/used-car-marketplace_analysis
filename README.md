# German Used Car Market Analysis

Business-oriented data analysis of German used-car listings to identify relevant price drivers, market patterns and pricing limitations.

---

## Project Overview

This project analyzes used-car listings from the German market to identify relevant price drivers, market patterns and business-relevant insights.

The main business question is:

What are the main factors influencing used-car prices in the German market?

The analysis focuses on:

- Market structure
- Price differences
- Brand and segment effects
- Fuel type and transmission type
- Mileage, vehicle age and engine power
- Simple regression and classification models

The goal is not to build a professional vehicle valuation tool. Instead, the project aims to understand meaningful pricing patterns and limitations based on the available dataset.

---

## Business Questions

The project is structured around three guiding questions:

### 1. Market Structure

Which brands, fuel types and transmission types dominate the dataset?

### 2. Price Differences

How do average and median prices differ by brand, brand segment, fuel type and transmission type?

### 3. Price Drivers

How are used-car prices related to vehicle age, mileage and engine power?

In addition, the project tests whether simple regression and classification models can explain or classify part of the price variation.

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

The cleaning process removed implausible records, for example:

- Unrealistic vehicle years
- Extreme mileage values
- Unrealistic prices
- Implausible engine power values

---

## Tools and Technologies

The analysis was created with:

- Python
- pandas
- NumPy
- Matplotlib
- Seaborn
- scikit-learn
- Jupyter Notebook
- Visual Studio Code

---

## Project Structure

```text
data/          Data files used for the analysis
docs/          Project documentation and final presentation
notebooks/     Jupyter notebooks with exploration, market analysis and modeling
src/           Python helper functions
README.md      Project overview and instructions
```

---

## Documentation and Presentation

Additional project documentation and the final presentation are available in the docs folder.

- [Project documentation](docs/project.md)
- [Final presentation PDF](docs/German_Used_Car_Market_Analysis_Pro_DE.pdf)

---

## How to Run the Project

Clone the repository:

```bash
git clone https://github.com/klhannover-creator/used-car-marketplace_analysis.git
cd used-car-marketplace_analysis
```

Open the project in Visual Studio Code and run the notebooks in the notebooks folder.

Recommended order:

1. 01_exploration.ipynb
2. 02_market_analysis.ipynb

---

## Key Findings

- Vehicle age, mileage and engine power are relevant price drivers.
- Newer vehicles, lower mileage and higher engine power are generally associated with higher prices.
- Brand and brand segment have a strong influence on price levels.
- Median prices are often more reliable than average prices because used-car prices can contain strong outliers.
- Simple regression models can explain part of the price variation, but are not sufficient for precise vehicle valuation.
- Price segment classification provides a useful way to group vehicles into broader pricing categories.
- Data quality and missing vehicle-level details limit the accuracy of advanced pricing conclusions.

---

## Modeling Summary

### Simple Regression Model

A simple linear regression model was used to test how well basic numerical variables can explain used-car prices.

Input features:

- Vehicle age
- Mileage
- Engine power

Target variable:

- Price in euros

The model helps to understand the direction and strength of basic price drivers, but it is not accurate enough for professional vehicle valuation.

### Enhanced Regression Model

An enhanced model was tested by adding categorical features such as:

- Brand
- Fuel type
- Transmission type

The result shows that adding more variables does not automatically improve model quality. More detailed and cleaner vehicle-level data would be required for a stronger pricing model.

### Price Segment Classification

Instead of predicting the exact price, the project also tests whether vehicles can be classified into broader price segments.

This approach is more robust than exact price prediction and can be useful for business applications such as:

- Market segmentation
- Dealer steering
- Lead prioritization
- Pricing transparency

---

## Limitations

The analysis has several limitations:

- The dataset may contain incorrect or inconsistent listing information.
- Some fuel-type classifications appear questionable and should be interpreted with caution.
- Important vehicle details such as equipment level, condition, exact model version, accident history or number of previous owners are not included.
- The machine learning models are simplified and intended for analytical learning and business insight generation.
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
- Developing first ideas for pricing or lead-prioritization logic

---

## Conclusion

The analysis shows that used-car prices are influenced by a combination of vehicle age, mileage, engine power, brand and segment.

Simple machine learning models can support the interpretation of price patterns, but they require better and more detailed vehicle-level data for reliable price prediction.

The most useful outcome of the project is not a perfect price prediction model, but a structured understanding of:

- Market patterns
- Price drivers
- Data limitations
- Possible business applications

---

## Author

Karsten Lindenau  
GitHub: [klhannover-creator](https://github.com/klhannover-creator)
