# YSU Multivariate Statistics — Final Project

Energy transition across countries (2022 cross-section): linear regression, principal
component analysis, and k-means clustering on the Our World in Data (OWID) energy dataset.


## Structure

```
.
├── experiments.ipynb   # full analysis (data -> regression -> PCA -> clustering)
├── data/
│   └── owid-energy-data.csv      # OWID energy dataset
├── assets/                       # generated plots
│   ├── scatter_matrix.png
│   ├── gaussianity_check.png
│   ├── regression_diagnostics.png
│   ├── scree_plot.png
│   ├── correlation_circle.png
│   ├── country_projection.png
│   └── kmeans_clusters.png
├── requirements.txt
└── README.md
```

## Reproduce

```bash
pip install -r requirements.txt
jupyter notebook experiments.ipynb    
```

The notebook reads `data/owid-energy-data.csv` and writes all figures to `assets/`.


## Data source

OWID complete energy dataset — https://github.com/owid/energy-data
(compiled from the Energy Institute, U.S. EIA, Ember, and the Maddison Project Database; licence CC BY 4.0).