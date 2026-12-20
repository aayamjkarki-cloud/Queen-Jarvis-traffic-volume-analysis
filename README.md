# Intersection Traffic Volume Analysis: Queen St E / Jarvis St, Toronto

A Python notebook that takes one day of 15-minute turning movement counts at Queen St E and Jarvis St and calculates hourly volume, peak-hour factor (PHF), directional distribution, and vehicle composition, with charts and turning movement diagrams.

**Author:** Aayam Jung Karki
**Tools:** Python, pandas, NumPy, matplotlib (Jupyter notebook)

## Problem

How busy is this intersection, when is it busiest, and how is the traffic split by approach, vehicle type, and movement? These are the basic inputs for signal timing and capacity analysis.

## Data

- **Source:** City of Toronto Open Data, [Traffic Volumes at Intersections for All Modes](https://open.toronto.ca/dataset/traffic-volumes-at-intersections-for-all-modes/) (turning movement counts, raw data 2010-2019, 15-minute intervals).
- **Intersection:** Queen St E / Jarvis St (576 rows across 18 count dates).
- **Day analyzed:** Wednesday, 2016-09-14 (32 rows, one count ID, no duplicate times).
- **Coverage:** four 2-hour windows (07:30-09:30, 10:00-12:00, 13:00-15:00, 16:00-18:00), so 8 counted hours.
- **In this repo:** `data/Queen_St_E_-_Jarvis_St_2016-09-14.csv`, the 32 rows for the analyzed day. The full raw file is not included. Download it from the link above and save it as `Project.csv` next to the notebook to run every cell.

## Method

1. Filtered the raw file to the intersection and checked each count date for row counts, count IDs, and repeated times.
2. Summed 36 columns (4 approaches x 3 movements x cars, trucks, buses) into `total_vehicles`. Pedestrians and bikes are excluded and not analyzed.
3. Identified the four counting windows from the gaps between 15-minute intervals.
4. Calculated rolling 60-minute volumes inside each window only (5 per window, 20 in total), so no hour crosses a gap.
5. PHF = hourly volume / (4 x highest 15-minute volume in that hour).
6. Calculated approach shares, vehicle composition, and a 12-movement table for each peak hour, with assertions that totals match.
7. Drew turning movement diagrams for both peaks from the movement tables.

## Results

| Peak hour | Volume (veh) | Highest 15 min | PHF |
|---|---|---|---|
| Morning, 08:15-09:15 | 2,803 | 711 at 08:15 | 0.986 |
| Evening, 17:00-18:00 | 2,517 | 708 at 17:00 | 0.889 |

- **Direction:** In the morning, the largest shares enter from the north (35.4%, southbound) and east (27.4%, westbound). In the evening, they enter from the south (42.7%, northbound) and west (23.9%, eastbound).
- **Composition:** Cars are 96.3% (morning) and 97.3% (evening) of peak-hour volume. Heavy vehicles (trucks and buses) are 3.7% and 2.7%.
- **Movements:** Through movements are about 90% of volume in both peaks. Left turns are extremely rare (7 vehicles in the morning peak, 8 in the evening). The cause was not determined from the count data.
- **Uniformity:** The morning PHF is very high because volume stays between 688 and 711 vehicles per 15 minutes from 08:00 to 09:30. The evening arrives in sharper bursts.

![Turning movements, morning peak](figures/tmc_morning_peak.png)
![Turning movements, evening peak](figures/tmc_evening_peak.png)
![Rolling hourly volume](figures/rolling_hourly_volume.png)

## Limitations

- One count date, which may not represent typical conditions. Weather, construction, and events on that day are unknown.
- Only four 2-hour windows were counted, so each peak is the peak within the counted periods. The morning interval at 09:15 is still near peak level and the evening peak sits at the end of its window, so the true peaks may be later or higher.
- The data is from 2016 and may not describe current traffic.
- The analysis is descriptive. It does not model capacity, delay, or level of service.
- It is not confirmed whether streetcars are counted in the bus columns.

## How to run

1. Install the requirements: `pip install pandas numpy matplotlib jupyter`
2. Download the raw data from the link above, save it as `Project.csv` in the same folder as the notebook.
3. Open `Intersection_Traffic_Volume_Analysis.ipynb` and run all cells.

To run without the raw file, load the day file instead and start from the vehicle-columns cell:

```python
df_filtered_day = pd.read_csv("data/Queen_St_E_-_Jarvis_St_2016-09-14.csv")
```

## Tools

AI assistance was used to generate pandas and matplotlib code. The analysis design, decisions about what to calculate and exclude, result checks, and interpretation are my own.

## Data credit

Contains information licensed under the terms on the City of Toronto Open Data portal. Check the dataset page for the current license.
