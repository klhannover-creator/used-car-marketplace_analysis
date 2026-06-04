# German Used Car Market Analysis

> Business-oriented data analysis of German used-car listings to identify relevant price drivers, market patterns and pricing limitations.

## Project Overview

This project analyzes used-car listings from the German market to identify relevant price drivers and market patterns.

The main business question is:

**What are the main factors influencing used-car prices in the German market?**

The analysis focuses on market structure, price differences and selected price drivers such as brand, brand segment, fuel type, transmission type, mileage, vehicle age and engine power.

The goal is not to build a professional vehicle valuation tool, but to understand meaningful pricing patterns and limitations based on the available dataset.

---

## Business Questions

The project is structured around three guiding questions:

1. **Market Structure**  
   Which brands, fuel types and transmission types dominate the dataset?

2. **Price Differences**  
   How do average and median prices differ by brand, brand segment, fuel type and transmission type?

3. **Price Drivers**  
   How are used-car prices related to vehicle age, mileage and engine power?

In addition, the project tests whether simple regression and classification models can explain part of the price variation.

---

## Dataset

The analysis is based on a cleaned dataset of German used-car listings.

After data cleaning, the dataset contains:

- **249,821 used-car listings**
- **0.50% of records removed during cleaning**
- **Average used-car price:** around €25,096
- **Median used-car price:** around €19,888
- **Average vehicle age:** around 6.7 years
- **Median vehicle age:** 5 years

The cleaning process removed implausible records, for example unrealistic vehicle years, extreme mileage values, unrealistic prices or implausible engine power.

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

## How to Run the Project

Clone the repository:

```bash
git clone [YOUR-REPOSITORY-LINK]
cd [YOUR-REPOSITORY-NAME]

