# E-Commerce Sales Data Analysis

End-to-end analysis of e-commerce sales data with Python — data cleaning,
exploratory analysis, visualisations, and an interactive Streamlit dashboard
with filters for region, category, and customer segment.

## What this project does

- Cleans raw sales data into an analysis-ready dataset
- Computes headline KPIs: total sales, total profit, quantity sold, average discount
- Breaks sales and profit down by **category, sub-category, region, state, and segment**
- Examines how discount, quantity, sales, and profit correlate with each other
- Serves everything through an interactive dashboard where filters update
  charts instantly, and filtered data can be downloaded as CSV

## Dashboard

The Streamlit app (`app.py`) shows KPI cards at the top, sidebar filters
(region / category / segment), and Plotly charts for sales by category,
sales by region, profit by category, and top 10 states by sales — plus a
correlation matrix and a filtered-data download button.

## Visualisations

| Sales by category | Profit by category |
|---|---|
| ![Sales by category](images/sales_by_category.png) | ![Profit by category](images/profit_by_category.png) |

| Sales by region | Segment share |
|---|---|
| ![Sales by region](images/sales_by_region.png) | ![Segment sales](images/segment_sales_pie.png) |

| Sales vs profit | Correlation heatmap |
|---|---|
| ![Sales vs profit](images/sales_vs_profit.png) | ![Correlation heatmap](images/correlation_heatmap.png) |

More charts (discount/profit distributions, profit by region, top states)
are in the [`images/`](images/) folder.

## Tech stack

- **Python** — Pandas, NumPy
- **Visualisation** — Matplotlib, Seaborn, Plotly
- **Dashboard** — Streamlit

## Project structure

```
├── app.py                  # Streamlit dashboard
├── data/
│   ├── raw/                # original dataset
│   └── processed/          # cleaned dataset used by analysis + dashboard
├── images/                 # generated charts
├── src/
│   ├── load_data.py        # data loading
│   ├── clean_data.py       # data cleaning
│   ├── analysis.py         # KPI + group-by analysis
│   └── visualization.py    # chart generation
└── requirements.txt
```

## How to run

```bash
git clone https://github.com/onirjar-commits/E-Commerce-Sales-Data-Analysis.git
cd E-Commerce-Sales-Data-Analysis
pip install -r requirements.txt

# Run the analysis in the terminal
python src/analysis.py

# Or launch the interactive dashboard
streamlit run app.py
```

## Author

**Nirjar Oza** — CS student interested in software development and data.
[GitHub](https://github.com/onirjar-commits) · onirjar@gmail.com
