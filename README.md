# EV Demand Forecasting and Charging Infrastructure Estimation

M.Sc. Data Science project, Amrita Vishwa Vidyapeetham, Kochi Campus (2026).

## Objective
Forecast electric vehicle (EV) demand in India and estimate where charging infrastructure is most needed.

## Repository contents
| Path | Description |
|---|---|
| `notebooks/01_ev_demand_forecasting_xgboost.ipynb` | Forecasts Pan-India EV demand using XGBoost |
| `notebooks/02_dbscan_charging_stations.ipynb` | Groups states into Low / Medium / High demand and estimates charging stations required |
| `data/EV_Data.xlsx` | State-wise EV sales data |
| `images/` | Output plots |

## Methods

**1. Demand forecasting (XGBoost)**
- Features: time index, lag features (1 to 3 months) and a 3-month rolling mean
- Model: XGBoost regressor with L1 and L2 regularisation
- Validation: chronological 80/20 train-test split (no shuffling)

**2. Regional demand classification (DBSCAN)**
- Total EV demand per state, log-transformed and standardised
- DBSCAN (eps = 0.3, min_samples = 2); noise points are assigned to the nearest cluster
- If DBSCAN returns fewer than 3 clusters, states are split into demand terciles instead

**3. Charging station estimate**
- Assumes 8 charging sessions per vehicle per year
- Assumes one station handles 1,200 sessions per year
- These are assumptions, not measured values, so the estimates are indicative

## Results

| Metric (test set) | Value |
|---|---|
| R² | 0.786 |
| MAE | 366 |
| MSE | 462,603 |

Highest-demand states in the data: Kerala, Tamil Nadu, Rajasthan, Delhi and Andhra Pradesh.
The lowest demand is in the north-eastern states and island territories.

### Forecast output
![Forecast](images/forecast_plot.png.png)

### DBSCAN demand classification
![DBSCAN demand classification](images/dbscan_demand_classification.png.png)

### State-wise results
![DBSCAN results](images/dbscan_results_table.png.png)

## Limitations
- The series is short and the test set is the final 20% of it, so results may not generalise.
- Charging station estimates depend on the assumed charging frequency and station capacity.
- Clustering uses total demand only. Population, vehicle registrations and existing charger counts are not included.

## How to run
The notebooks were run in Google Colab. To reproduce:
1. Upload `data/EV_Data.xlsx` to the Colab `/content/` folder.
2. Open a notebook and run all cells.

To run locally: `pip install -r requirements.txt`, then open the notebooks in Jupyter.

## Author
Ayisha Ibrahim | [LinkedIn](https://linkedin.com/in/Ayisha-Ibrahim)
