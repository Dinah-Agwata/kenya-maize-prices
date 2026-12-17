# Calculations

How the numbers in the dashboard were made. The first item is written in Power Query (M); the rest are DAX measures.

## 1. Price per kg (Power Query custom column, M)

```
if [unit] = "90 KG" then [price] / 90 else [price]
```

The source data records some prices per 90 kg bag and others per kg. This column converts bag prices to price per kg (divides by 90) and keeps the other prices as they are, so every year is on the same scale. The column is named `priceperkg`.

## 2. Avg Price per kg (DAX measure)

```
Avg Price per kg = AVERAGE(wfp_food_prices_ken[priceperkg])
```

Calculates the average price per kg for whatever is in the current filter, such as a region or a year.

## 3. Highest Region Avg (DAX measure)

```
Highest Region Avg = MAXX(VALUES(wfp_food_prices_ken[admin1]), [Avg Price per kg])
```

Works out the average price per kg for each region and returns the highest one.

## 4. Regional Gap % (DAX measure)

```
Regional Gap % = DIVIDE(
    [Highest Region Avg] - MINX(VALUES(wfp_food_prices_ken[admin1]), [Avg Price per kg]),
    MINX(VALUES(wfp_food_prices_ken[admin1]), [Avg Price per kg])
)
```

Shows how much more the most expensive region costs than the cheapest one: (highest minus lowest) divided by lowest, shown as a percentage.

## Filters used on the 2020 headline cards and regional chart

- Year = 2020
- Commodity = Maize (white)
- Records with no region name (admin1 blank) excluded