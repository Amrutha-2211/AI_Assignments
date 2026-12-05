# Telangana District Coloring Using CSP and AC-3 Algorithm

## Project Overview

This project implements the Graph Coloring problem for the 33 districts of Telangana state using a Constraint Satisfaction Problem (CSP) approach.

The objective is to assign one of four colors (Red, Green, Blue, and Yellow) to each district such that no two adjacent districts share the same color.

The problem is solved using the **AC-3 (Arc Consistency Algorithm 3)** combined with Backtracking Search to obtain a valid coloring assignment.

## Objectives

- Represent the 33 districts of Telangana as an undirected graph.
- Define adjacency constraints between neighboring districts.
- Formulate the graph coloring problem as a CSP.
- Implement the REVISE function for domain reduction.
- Apply AC-3 to maintain arc consistency.
- Combine AC-3 with backtracking to find a complete solution.
- Visualize and validate the final graph coloring.

## Technologies Used

- Python
- NetworkX – Graph creation and manipulation.
- Matplotlib – Graph visualization.
- Pandas – Storing and exporting results.
- Collections (deque) – Managing the AC-3 queue.

## Problem Formulation

The graph coloring problem is represented using the following CSP components:

**1. Variables:** Each of the 33 Telangana districts represents a variable.

**2. Domains:** Each district can be assigned one of four colors:

- Red
- Green
- Blue
- Yellow

**3. Constraints:** Adjacent districts must have different colors.

\[
Color(D_i) \neq Color(D_j)
\]

## Algorithm: AC-3

AC-3 is a constraint propagation algorithm that maintains arc consistency by removing unsupported values from variable domains.

### Implementation Steps

1. Construct an undirected graph representing Telangana districts.
2. Initialize each district with four possible colors.
3. Create a queue containing all directed arcs.
4. Apply the REVISE function to remove unsupported colors.
5. Continue constraint propagation until the queue becomes empty or a domain becomes empty.
6. Apply backtracking search with AC-3 to find a complete coloring.
7. Validate the solution by checking all adjacency constraints.
8. Visualize the graph and export the results.

## Backtracking Search

Backtracking is combined with AC-3 to find a complete assignment.

The implementation uses the following strategies:

- **Minimum Remaining Values (MRV):** Selects the district with the smallest remaining domain.
- **Degree Heuristic:** In case of a tie, prioritizes the district with the highest number of neighbors.
- **Constraint Propagation:** Runs AC-3 after each color assignment to reduce inconsistent domain values.

## How to Run

1. Open Google Colab.
2. Create a new Python notebook.
3. Copy and execute the project code cells sequentially.
4. Install the required libraries if they are not already available:

```python
!pip install networkx matplotlib pandas
```

5. Execute all cells to generate the coloring solution, visualization, and CSV output.

## Expected Outputs

The program generates:

| Output | Description |
|---|---|
| District coloring solution | Assigned color for each of the 33 districts |
| Graph visualization | Colored graph showing districts and adjacency relationships |
| Validation results | Number of conflicts and validity of the solution |
| `telangana_district_coloring.csv` | CSV file containing district names and assigned colors |
| `telangana_graph_coloring.png` | PNG image of the final graph visualization |

## Validation

The solution is checked using the following conditions:

- All 33 districts are assigned a color.
- Only the four specified colors are used.
- No adjacent districts share the same color.
- The total number of conflicts should be zero.

A valid solution is indicated by:

```text
Total districts colored: 33
Number of conflicts: 0
Valid coloring: True
```

## Conclusion

By combining AC-3 constraint propagation with backtracking search, the program efficiently finds a complete coloring assignment that satisfies the defined adjacency constraints.

## Note

The district adjacency relationships are manually defined in the graph using the provided edge list. The correctness of the final coloring depends on the accuracy of these adjacency relationships.
