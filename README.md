# Weather data analysis

Exploratory and seasonal analysis of weather observations using pandas, seaborn, Matplotlib, SciPy and statsmodels.

## Exploratory analysis

The [notebook](notebooks/1_eda.ipynb) examines temperature distributions, changes over time and the relationship between humidity and rainfall.

![Temperature distribution](outputs/Temperature%20Distribution%20%28Histogram%20%2B%20KDE%29.png)

![Temperature over time](outputs/Temperature%20Trends%20Over%20Time.png)

![Humidity and rainfall](outputs/Humidity%20vs.%20Rainfall.png)

## Seasonal analysis

The analysis also includes correlation plots, seasonal decomposition and comparisons of temperatures by season.

![Correlation heatmap](outputs/correlation_heatmap.png)

![Seasonal decomposition](outputs/seasonal_decomposition.png)

![Seasonal box plot](outputs/seasonal_boxplot.png)

## Files

- [data](data/): original and cleaned weather data.
- [notebooks/1_eda.ipynb](notebooks/1_eda.ipynb): exploratory analysis.
- [scripts/app.py](scripts/app.py): Streamlit dashboard prototype.

The notebook dependencies are listed in [requirements.txt](requirements.txt). The dashboard additionally requires Streamlit and uses a machine-specific CSV path that must be adapted locally. The dashboard's previous deployment has not been rechecked.
