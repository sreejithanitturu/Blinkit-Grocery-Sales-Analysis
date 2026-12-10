# BlinkIT Grocery Sales Analysis

I built this project for SapphireIQ using Python and Jupyter Notebook. I analyzed 8,523 grocery sales records to see which products, categories, and outlets contributed the most to sales.

## What I worked on

- Checked the data for missing values, duplicates, outliers, and inconsistent labels.
- Compared sales across products, categories, outlet types, and location tiers.
- Explored how item visibility, weight, and ratings relate to sales.
- Used the results to suggest where management could review product availability and assortment.

## What I found

- Total recorded sales were 1,201,681.49. Average sales per record were 140.99, and the average rating was 3.97.
- Fruits and Vegetables led category sales at 178,124.08.
- OUT035 had the highest sales among individual outlets, and Tier 3 accounted for 39.29% of total sales.
- FDU12 recorded higher sales than FDV60 at all eight outlets where both products appeared.
- Household and Hard Drinks had the largest sales gaps between OUT010 and OUT019. These are the first two categories I’d review at OUT019.

## How to run the notebook

1. Download or clone this repository.
2. Put `BlinkIT Grocery Data.xlsx` in the same folder as `Blinkit_Sales_Analysis.ipynb`.
3. Open a terminal in that folder and run:

   ```bash
   python3 -m pip install -r requirements.txt
   python3 -m jupyterlab
   ```

4. Open `Blinkit_Sales_Analysis.ipynb` in JupyterLab and run all cells.

## Data limitations

The workbook has no units-sold field or transaction dates, so I couldn’t compare unit demand or sales trends over time. Item weights were missing for two outlets, and three outlets had conflicting size labels.
