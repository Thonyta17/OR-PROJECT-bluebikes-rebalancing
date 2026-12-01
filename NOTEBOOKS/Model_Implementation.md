# Part 2: Optimization Model Implementation and Results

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

where \(c_f\) is the fixed cost per truck trip, \(c_m\) is the cost per mile, and \(d_{ij}\) is the distance between stations.

The model includes the following constraints:

1. Inventory balance at every station.
2. Minimum bikes required for morning departures.
3. Sufficient empty docks for morning arrivals.
4. Truck capacity.
5. Bike availability at origin stations.
6. Maximum number of overnight trips.

The base-case assumptions are:

- Truck capacity: 10 bikes per trip
- Cost per mile: \$1.50
- Fixed cost per trip: \$25
- Maximum trips per night: 12

No depot is included because the Part 1 formulation defines movements directly between the selected stations. Bikes that are not moved remain at stations with available dock capacity.

## 2.2 Optimization Results

The model returned an optimal solution.

| Measure | Result |
|---|---:|
| Number of stations | 12 |
| Starting bikes | 130 |
| Minimum total bikes required | 46 |
| Maximum allowed inventory | 176 |
| Total bike movements | 35 |
| Total truck trips | 5 |
| Total cost | \$130.96 |
| Solver status | Optimal |

The recommended movements are:

| From station | To station | Bikes moved | Truck trips | Distance |
|---|---|---:|---:|---:|
| C32008 | B32005 | 9 | 1 | 0.515 miles |
| B32003 | B32067 | 4 | 1 | 1.052 miles |
| B32067 | B32005 | 10 | 1 | 1.084 miles |
| D32032 | B32016 | 5 | 1 | 0.725 miles |
| A32004 | B32063 | 7 | 1 | 0.593 miles |

The total cost is:

\[
5(25)+1.50(0.515+1.052+1.084+0.725+0.593)
= \$130.95 \approx \$130.96
\]

## 2.3 Verification

The solution satisfies all model constraints:

- Total inventory is conserved.
- Every station meets its minimum bike requirement.
- Every station has enough empty docks for expected arrivals.
- No station sends more bikes than it initially has.
- No truck carries more than 10 bikes.
- The total number of trips does not exceed 12.

Therefore, the model provides a feasible and optimal overnight rebalancing plan under the stated assumptions.

## 2.4 Interpretation and Limitation

The result represents 35 bike movements across 5 truck trips. This does not necessarily mean that 35 unique bicycles were moved because some bicycles may be transported more than once.

The model allows a station to receive and send bikes in the same solution. For example, station B32067 receives 4 bikes and sends out 10 bikes. This means that the current formulation is a station-to-station transportation model rather than a detailed multi-stop vehicle-routing model.

A future extension could prevent intermediate transfers or explicitly model truck routes with multiple stops.
