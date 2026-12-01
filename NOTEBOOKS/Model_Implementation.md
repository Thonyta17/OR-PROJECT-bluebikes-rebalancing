# Part 2: Optimization Model, Code, and Results

## 2.1 Model Implementation

The Part 1 formulation was implemented in Python using PuLP. The model uses 12 Bluebikes stations and determines how many bikes should be moved between stations overnight.

The decision variables are:

- \(x_{ij}\): number of bikes moved from station \(i\) to station \(j\)
- \(y_{ij}\): number of truck trips from station \(i\) to station \(j\)
- \(I_i\): final number of bikes at station \(i\) after rebalancing

The objective is to minimize the total overnight rebalancing cost:

\[
\min \sum_{i,j}(c_f+c_m d_{ij})y_{ij}
\]

where:

- \(c_f\) is the fixed cost per truck trip
- \(c_m\) is the cost per mile
- \(d_{ij}\) is the distance between stations

The model includes the following constraints:

1. Inventory balance at every station.
2. Minimum bikes required for morning departures.
3. Sufficient empty docks for morning arrivals.
4. Truck capacity.
5. Bike availability at origin stations.
6. Maximum number of truck trips.

The base-case assumptions are:

- Truck capacity: 10 bikes per trip
- Cost per mile: \$1.50
- Fixed cost per trip: \$25
- Maximum trips per night: 12

No depot is included because the Part 1 formulation defines movements directly between the selected stations. Bikes that are not moved remain at stations with available dock capacity.

## 2.2 Base-Case Results

The model returned an optimal solution.

| Measure | Result |
|---|---:|
| Number of stations | 12 |
| Starting bikes | 130 |
| Minimum total bikes required | 46 |
| Maximum allowed inventory | 176 |
| Total bike movements | 35 |
| Total truck trips | 5 |
| Total cost | \$130.95 |
| Solver status | Optimal |

The base-case solution satisfies all station-level inventory requirements.

The total cost is calculated as:

\[
5(25)+1.50(0.515+1.052+1.084+0.725+0.593)
= \$130.95 \approx \$130.96
\]

The code also verified that:

- Total inventory is conserved.
- No station exceeds its maximum allowed inventory.
- Every station meets its minimum morning bike requirement.
- No station sends more bikes than it initially has.
- No truck carries more than 10 bikes.
- The total number of trips does not exceed 12.

All verification checks returned `True`.

## 2.3 What-If Analysis

Three alternative scenarios were tested.

| Scenario | Status | Total cost | Trips | Bike movements | Unmet demand |
|---|---|---:|---:|---:|---:|
| Base case | Optimal | \$130.95 | 5 | 35 | 0 |
| 10% budget cut | Infeasible | — | — | — | — |
| Larger truck: 15 bikes | Optimal | \$130.78 | 5 | 32 | 0 |
| Busier month: 25% higher demand | Optimal | \$157.09 | 6 | 54 | 0 |

### Budget Cut

The budget-cut scenario reduced the available budget to 90% of the base-case cost. This scenario was infeasible because the reduced budget was below the minimum cost needed to satisfy all station requirements.

This result indicates that the base-case cost is necessary under the current hard constraints.

### Larger Truck

Increasing truck capacity from 10 to 15 bikes reduced the total cost from \$130.95 to \$130.78 and reduced bike movements from 35 to 32.

The number of trips remained unchanged at 5, so the cost improvement was relatively small.

### Busier Month

The busier-month scenario increased morning requirements by 25%. The total cost increased to \$157.09, the number of trips increased from 5 to 6, and the number of bike movements increased from 35 to 54.

This indicates that the system is sensitive to higher morning demand.

## 2.4 Binding Constraints

Binding constraints are constraints that are exactly active at the optimal solution.

The base-case solution contains the following binding constraints:

- A32009 reaches its minimum inventory requirement.
- C32008 reaches its minimum inventory requirement.
- A32004 reaches both its minimum and maximum inventory limits.
- B32003 reaches its maximum allowed inventory.
- B32067 reaches its maximum allowed inventory.
- D32032 reaches its maximum allowed inventory.
- C32008, B32067, and A32004 use all available bikes for outgoing movements.
- The route from B32067 to B32005 uses the full truck capacity of 10 bikes.

The maximum-trip constraint is not binding because only 5 of the allowed 12 trips are used.

These binding constraints identify the stations and routes that most restrict the current rebalancing plan.

## 2.5 Shadow Price Analysis

Shadow prices were calculated using the linear programming relaxation of the model. In the relaxation, the integer restrictions on the bike and trip variables were removed.

This approach was used because standard shadow prices are not directly defined for a mixed-integer model.

A negative shadow price means that relaxing a constraint could reduce the objective value. The absolute value shows the approximate marginal cost reduction for one additional unit of capacity or inventory allowance.

The meaningful non-zero shadow prices are:

| Constraint | Type | Station or route | Shadow price |
|---|---|---|---:|
| `truck_capacity_A32004_B32005` | Truck capacity | A32004 to B32005 | -2.7168 |
| `maximum_inventory_A32004` | Maximum inventory | A32004 | -2.7168 |
| `maximum_inventory_B32003` | Maximum inventory | B32003 | -2.6857 |
| `truck_capacity_B32067_B32016` | Truck capacity | B32067 to B32016 | -2.6089 |
| `maximum_inventory_B32067` | Maximum inventory | B32067 | -2.6089 |
| `maximum_inventory_D32032` | Maximum inventory | D32032 | -2.6088 |
| `truck_capacity_D32032_B32016` | Truck capacity | D32032 to B32016 | -2.6088 |
| `truck_capacity_A32004_B32063` | Truck capacity | A32004 to B32063 | -2.5890 |
| `maximum_inventory_C32008` | Maximum inventory | C32008 | -2.5772 |
| `truck_capacity_C32008_B32005` | Truck capacity | C32008 to B32005 | -2.5772 |
| `truck_capacity_B32003_B32063` | Truck capacity | B32003 to B32063 | -2.5579 |
| `truck_capacity_B32067_B32037` | Truck capacity | B32067 to B32037 | -2.5320 |
| `maximum_inventory_B32063` | Maximum inventory | B32063 | -0.1278 |
| `maximum_inventory_B32037` | Maximum inventory | B32037 | -0.0770 |

The largest shadow price is associated with A32004. Its maximum-inventory shadow price is approximately -\$2.72 per additional allowable bike. This means that allowing one additional bike to remain at A32004 could reduce the LP-relaxation objective by approximately \$2.72 under the current assumptions.

The results suggest that A32004, B32003, B32067, D32032, and C32008 are the most restrictive stations in the current model.

Shadow prices should not be added together because several constraints may describe the same underlying operational bottleneck. They should be interpreted as local marginal values from the LP relaxation rather than exact savings in the integer model.

## 2.6 Limitations

The model is a station-to-station transportation model rather than a detailed multi-stop vehicle-routing model.

The model allows a station to receive and send bikes in the same solution. For example, station B32067 may receive some bikes and send out more bikes. This represents an intermediate transfer in the transportation model.

The model also assumes that starting bikes are represented by the prepared station data and that the morning demand estimates are based on the selected time window.

Future extensions could include:

- A detailed multi-stop vehicle-routing model
- A depot or storage location
- Time-dependent demand
- More accurate real-time starting inventories
- Additional months of demand data
