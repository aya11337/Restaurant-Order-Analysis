# Restaurant Orders Analysis

Analysis of a quarter's worth of fictitious restaurant orders. The notebook explores ordering patterns, ticket value, and cuisine-level demand to inform menu decisions.

## Data
- `menu_items.csv`: Menu metadata (item id, name, category/cuisine, price).
- `order_details.csv`: Order lines with timestamps and item ids.
- `restaurant_db_data_dictionary.csv`: Field descriptions.

## Questions answered
- Least vs. most ordered items (and categories).
- Highest spend orders: composition and totals.
- Order timing patterns by hour and weekday.
- Cuisines to prioritize based on demand per menu item.

## How to run
1. Install dependencies (Python 3.10+):
   ```bash
   pip install pandas seaborn matplotlib
   ```
2. Open the notebook:
   ```bash
   jupyter lab restaurant_analysis.ipynb
   ```
3. Run cells top-to-bottom. Plots use the in-notebook dataframes (no extra config).

## Visuals included
- Bar charts for top/bottom ordered items.
- Bar chart for highest-spend orders.
- Line + bar for hourly and weekday order volume.
- Bar chart for orders-per-item by cuisine to spot growth areas.

## Repo structure
- `restaurant_analysis.ipynb` — main analysis notebook.
- `menu_items.csv`, `order_details.csv`, `restaurant_db_data_dictionary.csv` — data files.
- `README.md` — this guide.


