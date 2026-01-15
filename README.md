# Car Price Prediction

A simple machine learning project that predicts car prices based on key features such as brand, model year, mileage, and other specifications.

## Overview
This repository contains a Jupyter Notebook that:
- Loads and explores car pricing data
- Performs basic data preprocessing
- Trains a regression model to predict car prices
- Evaluates model performance

## Files
- `Car_Price_Prediction.ipynb` — main notebook with data analysis, training, and evaluation
- `car_data.csv` — dataset

## Dataset Description

The dataset used in this project contains information about used cars and their selling prices. It is commonly used for regression-based machine learning tasks.

| Feature | Description |
|-------|------------|
| `Car_Name` | Name/model of the car |
| `Year` | Year the car was purchased |
| `Selling_Price` | Price at which the car is being sold (in lakhs) |
| `Present_Price` | Current ex-showroom price of the car (in lakhs) |
| `Kms_Driven` | Total kilometers driven |
| `Fuel_Type` | Fuel type (Petrol, Diesel, CNG) |
| `Seller_Type` | Seller type (Dealer or Individual) |
| `Transmission` | Transmission type (Manual or Automatic) |
| `Owner` | Number of previous owners |

## Tech Stack
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib / Seaborn