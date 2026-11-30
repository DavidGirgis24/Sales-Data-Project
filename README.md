# Global Superstore Sales Analysis

An exploratory data analysis project using Python and Jupyter Notebook to examine retail sales and profitability. The analysis uses 1,000 records from the Global Superstore dataset and compares sales across products, categories, regions and months.

## What the notebook covers

- **Data preparation.** Inspects the dataset structure and summary statistics, checks for missing values and removes the postal code column, which was missing in 806 of the 1,000 records.
- **Sales performance.** Calculates total sales and profit, ranks products by units sold and compares category sales across regions.
- **Trends and relationships.** Aggregates sales by month and examines the relationship between sales and profit. The notebook uses a bar chart, a line chart, a scatter plot and a regional heatmap to present the results.

## Key findings

| Metric | Result |
| --- | ---: |
| Total sales in the analysed records | 1,710,971.47 |
| Total profit in the analysed records | 288,920.44 |
| Pearson correlation between sales and profit | 0.53 |

Technology led the product categories by total sales. The Apple and Motorola full-size smartphones tied for the highest quantity sold, at 84 units each. The positive correlation shows that higher sales generally went with higher profit in the analysed records, with variation between individual records. The regional heatmap shows that sales leaders differ by product category.

## Run the notebook

1. Place `Global_Superstore.csv` in the same folder as [`Project1.ipynb`](Project1.ipynb). Use the same CSV as the original analysis to reproduce the figures above.
2. Install the dependencies.

   ```bash
   python -m pip install notebook pandas numpy matplotlib seaborn
   ```

3. Start Jupyter with `jupyter notebook` and open `Project1.ipynb`.
4. Replace the machine-specific path in the CSV-loading cell with the relative path below, then run the cells in order.

   ```python
   df = pd.read_csv("Global_Superstore.csv")
   ```
