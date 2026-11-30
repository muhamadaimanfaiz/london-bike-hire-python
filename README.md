# London Bike-Hire Demand Analysis (Python)

I analysed two weeks of Santander Cycles journey data from Transport for London to answer one question: **where and when does London's bike-hire scheme run short of bikes?**

I first did this project in SQL ([london-bike-hire-sql](https://github.com/muhamadaimanfaiz/london-bike-hire-sql)). This repository repeats the same analysis in Python with pandas, so each notebook matches one SQL file and gives the same results.

- **Data:** TfL Santander Cycles journey extract, 17–31 May 2026 (436,202 journeys)
- **Tools:** Python, pandas, matplotlib, Jupyter Notebook

![Dashboard](charts/dashboard.png)

## Questions
1. At what hours and on which days is demand highest?
2. Which stations and routes are busiest?
3. Do weekend journeys last longer than weekday ones?
4. Which stations run out of bikes in the morning rush, and where do the bikes end up?

## Notebooks
| Notebook | What it does | SQL equivalent |
| --- | --- | --- |
| `00_load_data` | Loads the CSV, keeps six columns, converts duration to seconds | `sql/00` |
| `01_check_and_clean` | Missing values, duplicates, dates and durations, then the clean table | `sql/01` |
| `02_demand_by_hour_and_weekday` | Demand by hour and weekday, working days vs weekends (chart 1) | `sql/02` |
| `03_top_stations_and_routes` | Busiest stations, routes and round trips (chart 2) | `sql/03` |
| `04_ride_duration` | Average, median and percentile ride length (chart 3) | `sql/04` |
| `05_morning_station_imbalance` | Net bikes lost or gained per station in the morning rush (chart 4) | `sql/05` |
| `06_dashboard` | All four charts on one page | Tableau dashboard |

## Data cleaning
| Rule | Rows removed |
| --- | --- |
| Duplicate rental IDs | 0 |
| Missing start or end station | 0 |
| Journeys under 60 seconds (false starts or re-docked bikes) | 3,503 |
| Journeys over 24 hours (lost or faulty bikes) | 316 |
| Start time outside 17–31 May | 3 |

436,202 rows before, 432,380 after (0.9% removed).

## Findings
**1. Two commuter peaks on working days.** On an average working day 3,334 journeys start between 08:00 and 08:59, and about 3,260 an hour between 17:00 and 18:59. Weekends have no morning peak and build to about 2,000 journeys an hour in the afternoon.

**2. Thursday is the busiest day, not Sunday.** Raw totals make Sunday look busiest (73,444 journeys), but the period contains three Sundays and only two of every other day. Averaged per day, Thursday is busiest (32,812.5) and Sunday is the quietest (24,481.3).

**3. The busiest stations are in the parks.** Hyde Park Corner had the most departures (3,313), followed by Waterloo Station 3 (2,270). The eight most common routes are all round trips inside parks.

**4. Weekend rides are longer.** Average 23.1 minutes at weekends vs 18.4 on weekdays, and the median shows the same gap (15.6 vs 13.6 minutes).

**5. Waterloo empties every morning and the City fills up.** Between 07:00 and 09:59 on working days, Waterloo Station 3 loses about 185 bikes net per morning. The three Waterloo stations are 3 of the 492 stations that lose bikes, but 8.7% of all the bikes lost. The bikes end up at Bank (+99 a morning), St James's Square (+75) and Moorfields (+64), and the flow reverses in the evening.

## Recommendation
Restock the Waterloo stations and Argyle Street, Kings Cross, before 07:00 on working days, and clear docks at Bank, St James's Square and Moorfields during the morning so those bikes are ready for the evening rush.

## SQL vs pandas: what I noticed
- A SQL `VIEW` became a filtered DataFrame saved to a file; the `WHERE` rules became one boolean mask.
- `GROUP BY` maps to `groupby()`, `COUNT(*)` to `size()`, and `RANK()` to `rank(method="min")`.
- The two `LEFT JOIN`s in the SQL morning analysis became one `merge(how="outer")` followed by `fillna(0)`.
- Percentiles are one line in pandas (`quantile`); in SQLite they needed `ROW_NUMBER()` and a CTE.
- pandas rounds .5 to the nearest even number (32,812.5 becomes 32,812), while SQL rounds it up (32,813), so I show one decimal place where this matters.

## Limitations
- Two weeks in late May only, so no seasonal pattern.
- Morning arrivals are filtered on start time, so a bike leaving at 09:55 still counts as a morning arrival.
- Net outflow shows demand, not actual empty stations. TfL already moves bikes by van.
- Stations are matched by name, so a renamed station would be split in two.

## How to reproduce
1. Download `444JourneyDataExtract17May2026-31May2026.csv` from [cycling.data.tfl.gov.uk](https://cycling.data.tfl.gov.uk) (folder `usage-stats`) and put it in `data/`.
2. Install the packages: `pip install -r requirements.txt` (or use Anaconda, which already includes them).
3. Open the `notebooks/` folder in Jupyter and run the notebooks in order, 00 to 06.

## Repository structure
| Folder | Contents |
| --- | --- |
| `notebooks/` | The analysis, in the order I ran it |
| `results/` | Small result tables saved by the notebooks |
| `charts/` | The four charts and the dashboard |
| `data/` | Put the TfL CSV here (not included in the repository) |

Data: Transport for London open data, used under the TfL open data terms. Powered by TfL Open Data.
