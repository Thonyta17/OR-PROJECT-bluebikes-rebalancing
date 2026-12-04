# Part 2: Optimization Model, Code, and Results

## 2.1 Model Implementation

The Part 1 formulation was implemented in Python using PuLP. The model uses 12 Bluebikes stations and determines how many bikes should be moved between stations overnight.

The decision variables are:

- \(x_{ij}\): number of bikes moved from station \(i\) to station \(j\)
- \(y_{ij}\): number of truck trips from station \(i\) to station \(j\)
- \(I_i\): final number of bikes at station \(i\) after rebalancing
- \(s^B_i\): morning pickups at station \(i\) that find no bike (shortfall slack)
- \(s^D_i\): morning returns at station \(i\) that find no open dock (shortfall slack)

The objective is to minimize the total overnight rebalancing cost plus a penalty on any shortfall:

\[
\min \sum_{i,j}(c_f+c_m d_{ij})y_{ij} + p\sum_i (s^B_i + s^D_i)
\]

where:

- \(c_f\) is the fixed cost per truck trip
- \(c_m\) is the cost per mile
- \(d_{ij}\) is the distance between stations
- \(p\) is the penalty per lost trip (one unmet pickup or one blocked return)

The model includes the following constraints:

1. Inventory balance at every station.
2. Dock capacity: \(I_i \le C_i\).
3. Minimum bikes required for morning departures: \(I_i + s^B_i \ge L_i\).
4. Sufficient empty docks for morning arrivals: \(I_i - s^D_i \le C_i - U_i\), using the raw requirement \(U_i\).
5. Bike availability at origin stations.
6. Truck capacity.
7. Maximum number of truck trips.

The base-case assumptions are:

- Truck capacity: 10 bikes per trip
- Cost per mile: \$1.50
- Fixed cost per trip: \$25
- Maximum trips per night: 12
- Penalty per lost trip: \$10 (an assumption, tested from \$1 to \$20)

No depot is included because the Part 1 formulation defines movements directly between the selected stations. Bikes that are not moved remain at stations with available dock capacity.

### Why the service constraints are soft

The first version of the code required every station to meet its requirements as hard constraints, after capping each empty-dock requirement at the station's dock count. That cap hid a real problem at station A32004 (Longwood Ave at Binney St), which needs 63 empty docks but has only 15. With the raw data, the hard model is infeasible: A32004 would have to hold at most 15 - 63 = -48 bikes. The cap turned this into an "optimal" answer in which every constraint appeared to be satisfied. The soft model replaces the hard service constraints with penalized shortfalls, so it always returns a plan and reports what could not be served.

## 2.2 Base-Case Results

The model returned an optimal solution.

| Measure | Result |
|---|---:|
| Number of stations | 12 |
| Starting bikes | 130 |
| Minimum total bikes required | 46 |
| Total bike movements | 33 |
| Total truck trips | 5 |
| Truck cost | \$130.95 |
| Unmet pickups | 0 |
| Blocked returns | 48 (all at A32004) |
| Objective value (truck cost + \$10 x 48) | \$610.95 |
| Solver status | Optimal |

The truck cost is calculated as:

\[
5(25)+1.50(0.515+1.052+1.084+0.725+0.593)
= \$130.95
\]

Route plan:

| From | To | Bikes | Miles | Cost |
|---|---|---:|---:|---:|
| C32008 Boylston St at Fairfield St | B32005 Christian Science Plaza | 3 | 0.515 | \$25.77 |
| B32003 HMS/HSPH | B32067 Commonwealth Ave at Blandford Mall | 4 | 1.052 | \$26.58 |
| B32067 Commonwealth Ave at Blandford Mall | B32005 Christian Science Plaza | 10 | 1.084 | \$26.63 |
| D32032 Silber Way | B32016 Beacon St at Massachusetts Ave | 9 | 0.725 | \$26.09 |
| A32004 Longwood Ave at Binney St | B32063 St. Alphonsus St at Tremont St | 7 | 0.593 | \$25.89 |

### Structural overflow at A32004

Every station except A32004 has its morning requirements fully met. A32004 ends the night with 0 bikes, and 48 of its expected morning returns still find no open dock. This 48 is the amount by which the requirement (63 empty docks) exceeds the station's 15 docks, so no overnight rebalancing plan can remove it. The 48 blocked returns appear in every scenario below, and the \$480 penalty on them is a constant in the objective. Solving it requires something outside this model, such as more docks at A32004, redirecting riders to nearby stations, or removing the station from the cluster.

### Verification

The notebook checks the solution using values recomputed from the plan (not from solver internals). All 10 checks passed:

- Total inventory is conserved.
- Final inventory recomputed from the moves matches the model's inventory at every station.
- Every station stays between 0 and its dock capacity.
- No station sends more bikes than it initially has.
- No truck carries more than 10 bikes.
- No bikes move without a paid truck trip.
- The total number of trips does not exceed 12.
- Unmet pickups and blocked returns equal the shortfalls recomputed by hand.
- Truck cost recomputed by hand matches the model.

The model has 300 variables and 193 constraints, matching the counts expected from the formulation. A two-station test case (A has 10 bikes and needs 2, B has 2 and needs 8) returns the expected answer of 6 bikes in 1 trip.

## 2.3 What-If Analysis

Each table changes one assumption and keeps the others at base values. Unmet pickups were 0 in every scenario. "Avoidable shortfall" is the blocked-return shortfall beyond the structural overflow.

**Truck capacity**

| Capacity | Truck cost | Trips | Bike movements | Blocked returns | Avoidable shortfall |
|---|---:|---:|---:|---:|---:|
| 5 | \$129.42 | 5 | 22 | 51 | 3 |
| 10 (base) | \$130.95 | 5 | 33 | 48 | 0 |
| 15 | \$130.78 | 5 | 32 | 48 | 0 |
| 20 | \$130.78 | 5 | 32 | 48 | 0 |

**Maximum trips per night**

| Max trips | Truck cost | Trips | Bike movements | Blocked returns | Avoidable shortfall |
|---|---:|---:|---:|---:|---:|
| 2 | \$51.98 | 2 | 13 | 60 | 12 |
| 3 | \$78.60 | 3 | 18 | 55 | 7 |
| 4 | \$105.18 | 4 | 26 | 51 | 3 |
| 5 | \$130.95 | 5 | 33 | 48 | 0 |
| 12 (base) | \$130.95 | 5 | 33 | 48 | 0 |

**Morning demand (busier month)**

| Demand | Truck cost | Trips | Bike movements | Blocked returns | Structural overflow | Avoidable shortfall |
|---|---:|---:|---:|---:|---:|---:|
| x 1.00 (base) | \$130.95 | 5 | 33 | 48 | 48 | 0 |
| x 1.25 | \$132.05 | 5 | 43 | 64 | 63 | 1 |
| x 1.50 | \$158.82 | 6 | 53 | 88 | 86 | 2 |

**Penalty per lost trip**

| Penalty | Truck cost | Trips | Blocked returns | Avoidable shortfall |
|---|---:|---:|---:|---:|
| \$1 to \$3 | \$0.00 | 0 | 73 | 25 |
| \$5 | \$51.98 | 2 | 60 | 12 |
| \$7 | \$105.18 | 4 | 51 | 3 |
| \$10 (base) | \$130.95 | 5 | 48 | 0 |
| \$20 | \$130.95 | 5 | 48 | 0 |

### Observations

- **Trips are the main lever.** Each added trip from 2 to 5 avoids 5, 4, and then 3 units of shortfall, so the benefit shrinks. The fifth trip costs about \$26 and avoids 3 lost trips, which is worth it only if a lost trip is valued above about \$8.60. This matches the penalty table, where a \$7 penalty stops at 4 trips and \$10 uses 5.
- **Truck size barely matters.** Going from 10 to 15 or 20 bikes saves less than \$0.20 because the plan uses 5 trips either way. A truck of 5 bikes leaves 3 avoidable shortfalls.
- **Busier months push costs up through A32004.** At 1.5 times demand, structural overflow grows from 48 to 86, and a sixth trip is needed.
- **The penalty matters most.** At \$3 or less per lost trip, the model prefers to run no trucks at all. The operator's value of a lost ride decides whether rebalancing pays for itself, and the penalty is an assumption that needs a real estimate.

The earlier "10% budget cut" scenario was removed. The model has no budget constraint, and its truck cost is already minimized, so the scenario was infeasible by construction and said nothing useful. The trip limit and penalty tables above replace it.

## 2.4 Binding Constraints

Binding constraints are constraints that are exactly active at the optimal solution. Several different plans have the same cost, so the exact list can change with the plan the solver returns.

The base-case solution contains the following binding constraints:

- A32009 reaches its minimum inventory requirement (7 bikes).
- D32032 reaches its minimum inventory (0 bikes) and sends all 9 of its bikes.
- A32004 reaches both its minimum and maximum inventory limits and sends all 7 of its bikes.
- C32008, B32003, and B32067 reach their maximum allowed inventory (6, 8, and 4 bikes).
- B32067 sends all 10 of its bikes.
- The route from B32067 to B32005 uses the full truck capacity of 10 bikes.

The maximum-trip constraint is not binding because only 5 of the allowed 12 trips are used.

## 2.5 Shadow Price Analysis

Shadow prices were calculated using the linear programming relaxation of the soft model, in which the integer restrictions on the bike and trip variables are removed. This approach was used because standard shadow prices are not defined for a mixed-integer model.

The LP relaxation objective is \$544.73, compared with \$610.95 for the integer solution, a gap of \$66.22. The LP lets trips be fractional, so it prices trucks per bike (about \$2.60) instead of per whole \$25 trip. The shadow prices therefore show direction and relative size, not exact savings in the integer model.

The model has 70 non-zero shadow prices. By type:

| Type | Count | Largest absolute value |
|---|---:|---:|
| Maximum inventory | 6 | \$10.00 |
| Truck capacity | 56 | \$2.72 |
| Balance (value of one more starting bike) | 7 | \$2.72 |
| Dock capacity | 1 | \$0.13 |

The largest values are:

| Constraint | Shadow price |
|---|---:|
| `maximum_inventory_A32004` | -10.00 |
| `truck_capacity_A32004_*` (routes out of A32004) | -2.72 |
| `balance_A32004` | +2.72 |
| `balance_B32003`, `maximum_inventory_B32003`, `truck_capacity_B32003_*` | about -2.69 (balance +2.69) |

How to read them:

- The A32004 maximum-inventory shadow price of -\$10.00 equals the penalty per lost trip. Allowing one more bike of room at A32004 would avoid exactly one blocked return. This is the structural overflow showing up in the duals. It is not an operating lever for the overnight plan.
- The values near \$2.6 to \$2.7 are close to the cost of moving one bike by truck (a \$25 trip carries 10 bikes). They appear on many routes at once because they describe the same bottleneck: getting bikes out of the fill-up stations, mainly A32004 and B32003.
- The positive balance value at A32004 (+\$2.72) means one extra starting bike there would cost \$2.72 more, because it would have to be trucked out.
- Shadow prices should not be added together, because several constraints describe the same bottleneck.

## 2.6 Limitations

The model is a station-to-station transportation model rather than a detailed multi-stop vehicle-routing model.

The model allows a station to receive and send bikes in the same solution. For example, station B32067 receives 4 bikes and sends out 10. This represents an intermediate transfer in the transportation model.

The model also assumes that starting bikes are represented by the prepared station data (half of each station's docks) and that the morning demand estimates are based on the selected time window and are deterministic averages over 21 weekdays. Net flow is used, so a station that empties at 8 AM and refills by 9 AM looks fine. The \$10 penalty per lost trip is an assumption.

Future extensions could include:

- A detailed multi-stop vehicle-routing model
- A depot or storage location
- Time-dependent demand
- More accurate real-time starting inventories
- Additional months of demand data
- A decision on A32004: more docks, a replacement station, or a depot
