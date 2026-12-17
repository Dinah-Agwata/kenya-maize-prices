# Decisions and checks

Each choice made in this project, and why. Also what I checked and ruled out.

## Decisions

| Decision | Why |
| --- | --- |
| Focus on white maize | Maize is the staple food in Kenya, and white maize has a long, consistent price series from 2006 to 2020. Mixing commodities would make averages meaningless, because they are sold in different units. |
| Convert 90 kg bag prices to price per kg instead of dropping those years | Some years record the price per 90 kg bag and others per kg. Dropping the bag years would have removed a large part of the history. Dividing by 90 keeps every year on one scale. |
| Do the conversion in Power Query (M) | It is a data-cleaning step that should happen before the data loads, so every chart uses the corrected values. |
| Exclude records with no region name | A group with no region cannot be compared with named regions. In 2020 it showed an average of 56.99 and would blur the regional comparison. |
| Use 2020 for the regional comparison | It is the latest year in the white maize data. One recent year keeps the comparison simple and easy to check. |
| Filter by Year only (not Quarter, Month or Day) | Extra date levels split the data into small pieces and gave misleading numbers on the cards. |
| Use a bar chart for regions, not a map | There are only five regions, and a sorted bar chart makes the ranking easier to read than a map. |
| Show the numbers as KES per kg | One consistent unit across all charts and cards. |

## Checks and what I ruled out

- **Currency:** only KES appears in the data, so currency did not cause the odd values.
- **The apparent price collapse around 2020:** my first explanation was COVID. A fall of about 96% in a staple food price is not believable, so I looked at the raw rows. The cause was mixed units (per kg versus per 90 kg bag), not an event. After converting, the line was continuous and plausible.
- **Numbers read from an early chart were wrong.** I first read about 80 for North Eastern, about 55.5 for Rift Valley and a gap of about 44%. That chart was split by month, so I was reading single bars, not annual averages. The headline cards disagreed, I traced the cause to the date breakdown, and corrected the figures. The correct 2020 averages are North Eastern 75.95, Rift Valley 51.19, Coast 41.30, Eastern 38.81 and Nairobi 35.35. The cheapest region is Nairobi, not Rift Valley. The gap is about 115%.
- **Cards that showed 0%:** the gap card had region and year fields in its Categories box, which split it into one card per region. Removing them fixed it.

## Open questions

- How many markets sit behind each region's average, especially Nairobi? A region with very few markets may describe only those towns.
- Does the regional pattern hold in other years? I have not re-checked this on the corrected chart.
- The dataset page covers 2006 to 2024, but my white maize series stops in 2020. I need to check whether later records use a different commodity name.
- Why North Eastern is more expensive is not tested. Possible explanations such as distance, transport costs and local supply are hypotheses only.