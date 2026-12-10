# NBA-Lineup-Effectiveness
# Beyond Traditional Positions: Forecasting NBA Lineup Effectiveness Using Player Archetypes and Machine Learning

**Author:** Hunter Windham  
**University of Michigan — M.S. Applied Statistics**  
**Course:** DATASCI 507 – Data Science Analytics Using Python  
**December 2026**

## Project Overview

This project explores how NBA player archetypes and individual playing styles contribute to five-player lineup effectiveness. It examines whether player classifications improve the ability to forecast lineup net ratings beyond traditional performance statistics.

## Methodology

- NBA data collection and cleaning
- Feature engineering and per-36-minute statistics
- Principal Component Analysis (PCA)
- K-Means clustering
- Classification into three primary archetypes and 42 overlapping player roles
- SQLite database management and SQL queries
- Historical lineup effectiveness analysis
- Machine learning and predictive modeling
- 2026–27 NBA lineup forecasts

## Models Evaluated

- Linear Regression
- Ridge Regression
- Random Forest
- Gradient Boosting
- XGBoost

## Key Findings

Historical test-set mean absolute error (MAE):

| Model / Feature Set | MAE |
|---|---:|
| Historical Mean Baseline | 20.759 |
| Performance Only | 20.856 |
| With Archetypes | 21.053 |
| With Detailed Player Roles | 21.136 |
| Early-Season Baseline | 36.042 |

Although player archetypes provided meaningful descriptive insights, they did not improve predictive accuracy on the historical test set.

The 2026–27 forecasts represent prospective predictions rather than verified outcomes.

## Repository Contents

- `NBA_Project-2.ipynb` — Complete project notebook
- CSV files — Source datasets and analytical outputs
- PNG files — Project visualizations
- PDF files — Final report and supplementary documentation
- `requirements.txt` — Python dependencies

## Running the Project

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Launch Jupyter from the repository directory:

```bash
jupyter notebook
```

Open `NBA_Project-2.ipynb`.

The notebook uses local datasets and SQLite. Data acquisition sections may require internet access.

## Data Sources

- [NBA Statistics](https://www.nba.com/stats)
- [NBA API](https://github.com/swar/nba_api)

## Generative AI Disclosure

ChatGPT was used throughout the project to assist with code development, debugging, methodological exploration, documentation, and explanations. The project reflects my research objectives, analytical decisions, interpretation of results, and application of course concepts.

## Project Purpose

This project was developed for academic purposes and reflects my interest in pursuing a professional career in basketball analytics.
