# Overnight Rebalancing of Bluebikes Stations

OR 6205 (Northeastern, Fall 2026) final project. A mixed-integer model, built in Python with PuLP and the CBC solver, that decides which bikes to move between 12 Bluebikes stations near Northeastern, Fenway and the Longwood Medical Area so that tomorrow's weekday morning rush (7:00 to 9:59 AM) works.

**Team:** Thonyta Chhay, Nuzaira Zareen, Ke Jia

## Result

| Measure | Base case |
| --- | --- |
| Truck trips per night | 5 of 12 allowed |
| Bikes moved | 33 |
| Truck cost | $130.95 |
| Blocked returns left | 48, all at station A32004 (Longwood Ave at Binney St, 15 docks) |
| Total objective (truck cost + $10 per lost ride) | $610.95 |

Station A32004 cannot be fixed by trucks. It needs more docks, not more trucks.

## Repository contents

| Path | What it is |
| --- | --- |
| `Colab Codes/01_Data Cleaning.ipynb` | Data preparation: filters the September 2026 trip file to weekday mornings, picks the 12 stations, builds the station and distance tables |
| `Colab Codes/02_model.ipynb` | The PuLP model, checks, what-if tests, LP-relaxation shadow prices and solver output (saved with outputs) |
| `DATA/stations_final (1).csv` | Station table used by the model (docks, starting bikes, morning needs) |
| `DATA/distances (1).csv` | Distance matrix between the 12 stations (miles) |
| `DATA/Raw data` | Where to download the raw trip file (too large for GitHub) |
| `NOTEBOOKS/Model_Implementation.md` | Written summary of the model and results |
| `DOCS/` | Data handoff notes and data work summary (PDF) |
| `AI Logs/` | AI use logs for Thonyta, Nuzaira and Ke Jia (the audit log is also in Appendix D of the final report) |
| `Presentation` | Link to the final presentation slides |

## How to run

1. Open `Colab Codes/02_model.ipynb` in Google Colab and choose Runtime, then Run all. The first cell installs PuLP and the CBC solver if they are missing and loads the two CSV files from `DATA/`.
2. To rebuild the data tables from scratch, download the September 2026 file (`202609-bluebikes-tripdata.csv`) from https://bluebikes.com/system-data, upload it to Colab, and run `01_Data Cleaning.ipynb`.

## Data and assumptions

- Trips: Bluebikes system data, September 2026 (555,205 trips), 21 weekday mornings (Labor Day excluded).
- Dock counts and station locations: Bluebikes station information feed (GBFS).
- Starting bikes are half of each station's docks (an assumption, not in the public data).
- Distances are straight-line distance times 1.3.
- Costs: $25 per truck trip, $1.50 per mile, $10 per lost ride. See Appendix E of the final report for sources.
