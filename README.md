# E-commerce Sales Forecasting

## Project Overview

This project was developed as part of the **NEXLEVR Data Analyst Internship — Hard Path, Quest 2: Forecast for a Business**.

The objective is to forecast weekly e-commerce net revenue using historical transaction data and communicate the results through a business-oriented report.

The project compares two forecasting methods and selects the best-performing model based on historical evaluation.

## Business Objectives

- Analyse historical weekly sales trends.
- Compare simple time series forecasting models.
- Forecast net revenue for the next four weeks.
- Support inventory, staffing and cash flow planning.
- Communicate findings in plain business language.

## Dataset

The project uses the Online Retail dataset from the UCI Machine Learning Repository.

The dataset contains 541,909 transactions from a UK-based online retailer between December 2010 and December 2011.

[Download the dataset](https://archive.ics.uci.edu/dataset/352/online+retail)

The original dataset is not included in this repository.

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Jupyter Notebook
- Git and GitHub

## Methodology

1. Load and explore historical transaction data.
2. Remove duplicates and invalid records.
3. Calculate net revenue, including returns.
4. Aggregate transactions into weekly sales.
5. Exclude incomplete boundary weeks.
6. Perform a chronological train-test split.
7. Train and compare forecasting models.
8. Select the best-performing model.
9. Generate a four-week sales forecast.
10. Export results and prepare a business report.

## Forecasting Models

Two forecasting approaches were evaluated:

- Naive Baseline
- Holt's Linear Trend

### Model Evaluation

| Model | MAE (GBP) | RMSE (GBP) | MAPE |
|---|---:|---:|---:|
| Naive Baseline | 50,523.14 | 57,592.45 | 14.41% |
| Holt Linear Trend | 59,381.34 | 67,547.96 | 16.95% |

The Naive Baseline was selected because it achieved lower errors across all three evaluation metrics.

![Model Evaluation](reports/model_evaluation.png)

## Sales Forecast

| Week Ending | Forecasted Net Revenue |
|---|---:|
| December 11, 2011 | £318,902.86 |
| December 18, 2011 | £318,902.86 |
| December 25, 2011 | £318,902.86 |
| January 1, 2012 | £318,902.86 |
| **Total** | **£1,275,611.44** |

### Key Results

- Historical average weekly revenue: £178,210.46
- Forecasted average weekly revenue: £318,902.86
- Total forecasted revenue: £1,275,611.44
- Selected model MAPE: 14.41%

![Sales Forecast](reports/sales_forecast.png)

## Business Recommendations

- Use the forecast as an initial reference for inventory planning.
- Adjust staffing according to expected sales activity.
- Maintain sufficient cash reserves to account for forecasting uncertainty.
- Monitor actual sales against predicted values.
- Update the forecast regularly as new data becomes available.
- Consider holiday-related changes in customer demand.

## Business Report

The final report presents the forecasting results, visualisations, business recommendations and limitations in plain language.

[View the Business Forecast Report](reports/sales_forecast_report.pdf)

## Project Structure

    Ecommerce-Sales-Forecasting/
    ├── data/
    ├── notebooks/
    │   └── sales_forecasting.ipynb
    ├── reports/
    │   ├── model_evaluation.csv
    │   ├── model_evaluation.png
    │   ├── sales_forecast.csv
    │   ├── sales_forecast.png
    │   └── sales_forecast_report.pdf
    ├── .gitignore
    ├── requirements.txt
    └── README.md

## How to Run

1. Clone the repository.
2. Install the required dependencies:

       pip install -r requirements.txt

3. Download the Online Retail dataset.
4. Save it as `data/online_retail.xlsx`.
5. Open `notebooks/sales_forecasting.ipynb`.
6. Run all notebook cells.

## Limitations

- The evaluation period contains only four weeks.
- Holiday seasonality is not explicitly modelled.
- The selected model assumes stable weekly revenue.
- The first forecast week overlaps with partial observations excluded from the modelling dataset.
- The forecast represents a historical forecasting exercise rather than a prediction of current market conditions.

## Conclusion

The project demonstrates that a simple forecasting model can outperform a more complex approach.

The selected model provides an interpretable short-term revenue estimate that can support business planning while acknowledging forecasting uncertainty.

## Acknowledgements

This project was completed as part of the **NEXLEVR Data Analyst Internship**, Advanced track — Quest 2: Forecast for a Business.

Special thanks to NEXLEVR for providing the opportunity to develop practical skills in data analysis, time series forecasting and business communication.

## Author

Denisa Radu
