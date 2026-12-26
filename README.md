# Page View Time Series Visualizer

Exploratory time-series analysis of freeCodeCamp forum traffic.

**Tools:** pandas, Seaborn, Matplotlib  
**Project:** freeCodeCamp — Data Analysis with Python

## Approach

- Parses daily dates and removes observations outside the 2.5th and 97.5th percentiles.
- Plots daily traffic, monthly average traffic by year, and year/month distributions.
- Uses grouping and aggregation to examine long-term trends and recurring seasonal patterns.

## Dataset and interpretation

The course-supplied `fcc-forum-pageviews.csv` covers the period from May 2016 to December 2019.

## Repository contents

- [`time_series_visualizer.py`](time_series_visualizer.py) — analytical implementation
- [`main.py`](main.py) — demonstration and test entry point
- [`test_module.py`](test_module.py) — course-provided unit tests
- [`requirements.txt`](requirements.txt) — original dependencies from the project environment

## Saved visualisations

### Daily page views

![Daily page views](line_plot.png)

### Monthly averages

![Monthly averages](bar_plot.png)

### Trend and seasonality

![Trend and seasonality](box_plot.png)

## Run locally

From the repository directory, use a Python environment compatible with the original dependency versions:

```bash
python -m pip install -r requirements.txt
python main.py
```

The entry point runs the supplied unit tests. Some dependencies are pinned to older versions, so a compatible Python version or an isolated environment may be needed. The source code and original tests have been preserved.

## Attribution

Implemented as part of the [freeCodeCamp project challenge](https://www.freecodecamp.org/learn/data-analysis-with-python/data-analysis-with-python-projects/page-view-time-series-visualizer), using its provided starter structure, datasets (where applicable) and tests.

[Back to Python portfolio](https://github.com/alfiyafidhu/Python)
