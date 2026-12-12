# Reproducing the weather analysis

The repository includes both CSV files and the saved figures. To repeat the analysis, start Jupyter from the `notebooks` directory so that the relative data and output paths resolve correctly.

The notebook requires pandas, Matplotlib, seaborn, SciPy and statsmodels. The pinned seaborn 0.11.2 in requirements.txt predates the `errorbar` argument used by the notebook. Use a separate environment with seaborn 0.13 or later for the current plotting calls. This is a suggested environment, not a tested lockfile.

## Known issues in the notebook

- Seasonal decomposition uses `model='adaptive'`. For additive decomposition, change this to `model='additive'` in a local copy and use a period of 12 for monthly observations.
- The seasonal grouping puts every month outside summer and winter into spring. Treat the saved seasonal plot accordingly; a four-season comparison requires correcting the grouping.
- The precipitation plot compares humidity with categorical precipitation type, not measured rainfall volume.
- The independent t-test does not account for temporal dependence between weather observations.

The Streamlit prototype requires Streamlit in addition to the notebook dependencies. Its CSV path is an absolute Windows path. Adjust it in a local copy to point to data/weatherHistory_cleaned.csv before starting the dashboard. The dashboard also assumes a numeric variable for the line plot; Summary is categorical.

The committed source and figures are preserved. A fresh end-to-end execution has not been verified.
