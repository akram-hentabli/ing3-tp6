# 🚗 Used Cars Data Analysis with Pandas

A Python data analysis project developed as part of the
Advanced Programming practical coursework (TP).

The project uses Pandas to analyze a dataset of used cars,
compare prices, evaluate mileage, and extract useful statistics.

## 🛠️ Technologies

- Python 3
- Pandas
- Google Colab

## 📊 Dataset

The dataset contains 10 used cars across 4 different models:
Clio, Picanto, Symbol, and Tucson.

| Column | Description |
|---|---|
| model | Car model |
| year | Manufacturing year |
| km | Mileage in kilometers |
| fuel | Fuel type (diesel or petrol) |
| price | Car price in Algerian Dinars (DA) |

## 🎯 Objectives

| Question | Description |
|---|---|
| Q1 | Calculate the average price of each model, cheapest first. |
| Q2 | Find the model with the highest average mileage. |
| Q3 | Calculate the average age of diesel cars using 2026 as the reference year. |
| Q4 | Find the cheapest car manufactured in 2020 or later. |
| Q5 | Count cars with less than 70,000 km. |
| Q6 | Calculate the average price by fuel type. |
| Q7 | Calculate the price gap for each model and identify the biggest gap. |
| Q8 | Identify the car with the lowest price per kilometer. |

## 📈 Results

| Question | Result |
|---|---|
| Q1 | Symbol: 1,700,000 DA; Picanto: 1,725,000 DA; Clio: 1,983,333 DA; Tucson: 3,350,000 DA |
| Q2 | Tucson |
| Q3 | 8.2 years |
| Q4 | Symbol 2020 — 1,700,000 DA |
| Q5 | 5 cars |
| Q6 | Diesel: 2,350,000 DA; Petrol: 1,890,000 DA |
| Q7 | Clio: 700,000 DA; Picanto: 350,000 DA; Symbol: 800,000 DA; Tucson: 900,000 DA; Biggest gap: Tucson |
| Q8 | Symbol 2016 |

## 🚀 Getting Started

### Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Upload the project notebooks.
3. Run all cells.

### Local Execution

Install the required dependency:

```bash
pip install pandas
```


## 🧠 Concepts Covered

- DataFrame creation
- Data filtering and sorting
- Grouping and aggregation
- Boolean indexing
- Statistical calculations
- Feature engineering
- Vectorized operations
- Minimum and maximum value identification

## ⚡ Implementation

The solution uses built-in Pandas methods and vectorized
operations instead of explicit loops, keeping the code
concise and efficient.

## 📚 Academic Context

- Module: Advanced Programming
- Language: Python
- Topic: Data Analysis with Pandas
- Type: Practical Work (TP)