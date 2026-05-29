# Lab 3: Problem Solving Using Search

## Duration
8 Hours

## Lab Objectives
- Implement uninformed search algorithms
- Implement informed search algorithms
- Compare search algorithm performance
- Apply search to real-world problems

## Topics Covered

### Part A: Uninformed Search (Blind Search)
1. **Breadth-First Search (BFS)**
   - Implementation and analysis
   - Time and space complexity
   - Optimal for uniform cost

2. **Depth-First Search (DFS)**
   - Recursive and iterative implementation
   - Advantages and limitations
   - Stack-based approach

3. **Uniform Cost Search (UCS)**
   - Dijkstra-like algorithm
   - Optimal cost solution
   - Priority queue implementation

4. **Iterative Deepening DFS (IDDFS)**
   - Combines benefits of BFS and DFS
   - Memory efficiency
   - Optimal completeness

5. **Bidirectional Search**
   - Forward and backward search
   - Meeting in the middle
   - Efficiency improvements

### Part B: Informed Search (Heuristic Search)
1. **Greedy Best-First Search**
   - Heuristic function design
   - Speed vs optimality
   - A* with h(n) only

2. **A* Search Algorithm**
   - f(n) = g(n) + h(n)
   - Admissible heuristics
   - Optimality proof
   - Real-world applications

3. **Hill Climbing**
   - Local search
   - Steepest ascent variant
   - Plateaus and local maxima

4. **Simulated Annealing**
   - Probabilistic acceptance
   - Temperature schedule
   - Escaping local optima

5. **Genetic Algorithms**
   - Population-based search
   - Crossover and mutation
   - Fitness functions
   - Convergence analysis

### Part C: Applications
- Kathmandu-Pokhara routing problem
- EBC (Everest Base Camp) trekking path optimization
- Puzzle solving (8-puzzle, N-puzzle)

## Practical Exercises

### Exercise 1: Implement Uninformed Search Algorithms
**Objective**: Code and test uninformed search methods
```python
# Implement: BFS, DFS, UCS, IDDFS, Bidirectional Search
# Test on: Maze, Map, Graph problems
# Compare: Time, Space, Path length
```

### Exercise 2: Implement Informed Search Algorithms
**Objective**: Code heuristic-based search
```python
# Implement: Greedy Best-First, A*, Hill Climbing
# Design admissible heuristics
# Compare against uninformed search
```

### Exercise 3: Nepal Routing Problem
**Objective**: Solve real-world routing using Kathmandu-Pokhara
- Create a weighted graph of major cities
- Implement A* with appropriate heuristic (e.g., straight-line distance)
- Find optimal routes considering:
  - Distance
  - Travel time
  - Cost
- Visualize results

### Exercise 4: EBC Trekking Path Optimization
**Objective**: Plan optimal trekking route to Everest Base Camp
- Model trekking stages as graph
- Include constraints:
  - Altitude acclimatization
  - Available lodges
  - Food supplies
- Find optimal path considering fitness and resources

### Exercise 5: N-Puzzle Solver
**Objective**: Solve 8-puzzle and 15-puzzle
- Implement multiple search algorithms
- Design effective heuristics:
  - Manhattan distance
  - Misplaced tiles
- Compare performance metrics

### Exercise 6: Algorithm Comparison Analysis
**Objective**: Comprehensive comparison study
- Create benchmark problems
- Measure for each algorithm:
  - Solution optimality
  - Execution time
  - Memory usage
  - Nodes expanded
- Create comparison table and analysis

## Learning Outcomes
By the end of this lab, you should be able to:
- Implement all major search algorithms
- Understand time/space complexity trade-offs
- Design appropriate heuristics
- Apply search to real-world problems
- Analyze and compare algorithm performance

## Resources
- Russell & Norvig: Artificial Intelligence (Chapter 3-4)
- Search algorithms slides: Unit_03_Problem_Solving_Search.md
- Visualization tools: NetworkX, Matplotlib
- Nepal geographic data for routing problems

## Lab Report Requirements
Submit:
1. Implementation of all search algorithms
2. Test cases and performance analysis
3. Nepal routing solution with visualization
4. EBC trekking optimization with constraints
5. N-puzzle solver with heuristic analysis
6. Comprehensive algorithm comparison table
7. Code documentation and README
