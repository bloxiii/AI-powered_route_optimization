# Route optimization for cleaning staff (vacation rentals)

Plan the daily rounds of several cleaners across a set of vacation rentals so that every apartment gets cleaned, nobody exceeds their shift, and total time on the road is as low as possible.

![Optimized routes](road.png)

## The problem

A property manager has 10 short-term rentals around the Normandy coast and 3 cleaners leaving from the same depot. Each apartment needs a different cleaning time (30 to 45 minutes). The question each morning: **who cleans which apartment, and in what order?**

This is a **Vehicle Routing Problem (VRP)** with extra constraints:

| Constraint | How it is modeled |
|---|---|
| Real driving times, not straight-line distance | Duration matrix from the OSRM routing API |
| Cleaning time specific to each apartment | Service time added to every arrival at a node |
| Maximum shift length per cleaner | `Time` dimension capped at 5 hours |
| Workload balance | `Capacity` dimension: max visits per cleaner |
| Every apartment must be visited | Disjunctions with a very high drop penalty |

## Approach

1. **Data**: depot and apartments as GPS coordinates.
2. **Travel times**: one call to the OSRM `table` service returns the full driving-time matrix (unreachable pairs are replaced by a large value).
3. **Model**: Google OR-Tools routing solver, with a transit callback combining travel time and cleaning time.
4. **Search**: initial solution with *parallel cheapest insertion*, improved with *guided local search* (15-second limit).
5. **Output**: visiting order and estimated total time for each cleaner, plus an interactive Folium map drawing each route along the actual roads (OSRM `route` service).

## Example result

10 apartments, 3 cleaners:

| Cleaner | Apartments visited | Estimated total time |
|---|---|---|
| 1 | 2 | 1 h 29 |
| 2 | 4 | 2 h 39 |
| 3 | 4 | 2 h 42 |

All apartments are covered, no shift exceeds the limit, and each cleaner stays in one geographic area.

## Run it

```bash
pip install ortools polyline folium requests
```

Open `Main.ipynb` and run all cells. The map is saved as `routes_map.html`.

To use your own data, edit `points` (name, latitude, longitude; index 0 is the depot), `service_times` (seconds, same order) and `NUM_VEHICLES`.

## Next steps

- Time windows per apartment (guest check-out and check-in times)
- Better workload balance (penalize the gap between the longest and shortest route)
- Rebuild the plan daily from the booking calendar

## Stack

Python · OR-Tools · OSRM API · Folium
