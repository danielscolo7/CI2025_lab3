# Computational Intelligence — Lab 3  
### All-Pairs Shortest Paths (APSP) Solver

This project implements a complete system to compute the shortest paths between all pairs of nodes in a dynamically generated graph.  
The entire work is organized modularly: problem generation, algorithm implementation, result caching, and an interactive query function.

## 1. Overview

The notebook addresses the **APSP (All-Pairs Shortest Paths)** problem using **SSSP (Single-Source Shortest Path)** algorithms.  
The weight matrix is generated through `create_problem`, which allows you to control:

- graph size  
- edge density  
- noise level in the weights  
- presence or absence of negative values  

The main workflow of the notebook consists of:

1. generating a realistic and complex cost matrix,  
2. building a directed graph using NetworkX,  
3. running the optimal algorithm for each starting node,  
4. storing each result in `my_results_cache`,  
5. providing an immediate function (`findAB`) to query already computed paths.

## 2. Main Features

- **Complete and fast APSP** through N executions of SSSP.  
- **Automatic algorithm selection**:
  - `my_dijkstra` when no negative weights are present;  
  - `my_bellman_ford_numba` to handle negative weights or negative cycles.
- **Robust detection of edge cases**:
  - no path → infinite cost  
  - negative cycle → cost –∞  
- **High performance** thanks to:
  - Numba for the most expensive part of Bellman-Ford,  
  - use of heapq in Dijkstra,  
  - an O(N) caching-based strategy, much more efficient than the classic O(N²) approach.
- **Interactive queries** via `findAB(start, end)`.


## 3. How to Use It

### 3.1 Set the parameters  
In the main cell (cell 6) you can configure:

- `PARAM_SIZE`  
- `PARAM_DENSITY`  
- `PARAM_NOISE`  
- `PARAM_NEGATIVE`

These determine the structure of the graph and which algorithm will be selected.

### 3.2 Run all cells  
Cell 6 executes the core of the project: for each node `s`, it computes the paths to all others and stores them in `my_results_cache`.  
At the end it will display:

- total execution time  
- a small sample of paths

### 3.3 Query the paths  
In the final cell you can use:

```python
findAB(a, b)
