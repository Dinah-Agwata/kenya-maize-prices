# Kenya Maize Prices, 2006 to 2020

A Power BI dashboard that asks: where is maize most expensive in Kenya, and how has its price changed?

![Dashboard](images/04-dashboard.png)

## Summary
- White maize prices more than doubled, from about KES 20 per kg in 2006 to about KES 53 in 2020.
- In 2020, North Eastern paid about KES 76 per kg, against about KES 35 in Nairobi, which is more than double (about 115% more).

## Data
- **Source:** WFP food prices for Kenya, from the Humanitarian Data Exchange ([Kenya - Food Prices](https://data.humdata.org/dataset/wfp-food-prices-for-kenya)), downloaded on [date].
- **Scope:** white maize, 2006 to 2020.
- See [data-source.md](data/data-source.md) for details and the licence.

## Tools
Power BI Desktop, Power Query (M), DAX.

## Method
1. Loaded the CSV and cleaned it in Power Query: set data types, removed unused columns, filtered to white maize.

   ![Power Query steps](images/Applied steps-power query.png)

2. Found that prices were recorded in two units (per kg and per 90 kg bag), which made the average appear to collapse near 2020. Converted bag prices to price per kg, keeping every year of data.


3. Excluded records with no region name.
4. Wrote DAX measures for the average price, the highest region average and the regional gap.
5. Built a line chart (trend), three headline cards and a regional bar chart.

## Findings

Average white maize price in 2020, KES per kg:

| Region | Average |
| --- | --- |
| North Eastern | 75.95 |
| Rift Valley | 51.19 |
| Coast | 41.30 |
| Eastern | 38.81 |
| Nairobi | 35.35 |

The average across all regions was about 52 per kg. North Eastern was the most expensive region and Nairobi the cheapest, a gap of about 115%.

## Limitations
- The white maize series in the file I used ends in 2020. The dataset page lists records up to 2024, so later records may use a different commodity name. I have not yet checked this.
- I have not yet checked how many markets sit behind each regional average, so a region such as Nairobi may reflect only a few towns.
- I have not yet re-checked whether the regional pattern holds in other years.
- The reason for the regional gap is not tested here.
- Findings cover white maize only.

## How to open the dashboard
Open `powerbi/kenya-maize-prices.pbix` in Power BI Desktop (Windows, free from the Microsoft Store).

## Files
- `powerbi/` the Power BI file
- `images/` screenshots of the dashboard, the unit problem and the Power Query steps
- `data/data-source.md` where the data came from and its licence
- `docs/calculations.md` the M and DAX code
- `docs/decisions.md` the decisions made and why