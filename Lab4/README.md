# Lab 4: Adversarial Search and Constraint Satisfaction Problems

## Duration
4 Hours

## Lab Objectives
- Understand game playing and adversarial search
- Implement minimax algorithm with alpha-beta pruning
- Solve constraint satisfaction problems
- Apply to Nepali games and puzzles

## Topics Covered

### Part A: Adversarial Search (Game Playing)
1. **Game Theory Basics**
   - Two-player zero-sum games
   - Perfect information games
   - Game tree structure

2. **Minimax Algorithm**
   - Max and Min nodes
   - Terminal node evaluation
   - Recursive minimax
   - Decision making in adversarial settings

3. **Alpha-Beta Pruning**
   - Pruning technique
   - Alpha and beta values
   - Efficiency improvements
   - Move ordering impact

4. **Game-Specific Enhancements**
   - Transposition tables
   - Iterative deepening
   - Evaluation functions
   - Opening/Endgame databases

### Part B: Constraint Satisfaction Problems (CSP)
1. **CSP Formulation**
   - Variables and domains
   - Constraints (unary, binary, n-ary)
   - Constraint graph

2. **Constraint Propagation**
   - Node consistency
   - Arc consistency (AC-3 algorithm)
   - Path consistency

3. **Backtracking Search**
   - Chronological backtracking
   - Variable and value ordering
   - Constraint checking

4. **CSP Enhancements**
   - Forward checking
   - Minimum remaining values heuristic
   - Least constraining value

5. **Applications**
   - Cryptarithmetic puzzles
   - Sudoku solving
   - Scheduling problems
   - Graph coloring

### Part C: Nepali Applications
- Bagh-Chal (Nepali board game)
- Cryptarithmetic puzzles in Nepali context
- Scheduling for Nepali festivals

## Practical Exercises

### Exercise 1: Tic-Tac-Toe AI
**Objective**: Implement minimax for Tic-Tac-Toe
```python
class TicTacToeAI:
    def minimax(self, board, depth, is_max):
        # Implement minimax algorithm
        pass
    
    def alpha_beta_prune(self, board, depth, alpha, beta, is_max):
        # Implement alpha-beta pruning
        pass
    
    def get_best_move(self, board):
        # Use minimax to find best move
        pass
```

### Exercise 2: Alpha-Beta Pruning Analysis
**Objective**: Compare minimax with and without pruning
- Implement both versions
- Count nodes evaluated
- Measure execution time
- Analyze pruning effectiveness
- Create performance comparison graphs

### Exercise 3: Bagh-Chal (Nepali Game) AI
**Objective**: Implement AI for Bagh-Chal
- Understand game rules (Tiger vs Goats)
- Design evaluation function
- Implement minimax for game tree
- Create playable AI opponent
- Test against human players

### Exercise 4: Cryptarithmetic Puzzle Solver
**Objective**: Solve SEND + MORE = MONEY using CSP
```python
# Variables: S, E, N, D, M, O, R, Y
# Domain: 0-9
# Constraints:
#   - All different
#   - SEND + MORE = MONEY (arithmetic)
#   - S ≠ 0, M ≠ 0
```
- Implement constraint propagation
- Use backtracking with forward checking
- Test on multiple cryptarithmetic puzzles

### Exercise 5: Sudoku Solver
**Objective**: Solve Sudoku using CSP techniques
- Model Sudoku as CSP
- Implement AC-3 algorithm for constraint propagation
- Use backtracking with MRV heuristic
- Optimize with naked singles and hidden singles
- Compare with brute-force approaches

### Exercise 6: Graph Coloring Problem
**Objective**: Solve graph coloring using CSP
- Model problem as CSP
- Implement backtracking solver
- Test on various graph types
- Analyze minimum chromatic number finding

## Learning Outcomes
By the end of this lab, you should be able to:
- Implement minimax and alpha-beta pruning
- Design game-playing AI
- Formulate problems as CSPs
- Apply constraint propagation techniques
- Solve complex puzzles efficiently

## Resources
- Russell & Norvig: AI (Chapter 5-6)
- Adversarial search slides: Unit_04_Adversarial_Search_CSP.md
- CSP libraries: python-constraint
- Bagh-Chal rules and strategy guides

## Lab Report Requirements
Submit:
1. Tic-Tac-Toe AI implementation with minimax
2. Alpha-beta pruning analysis and comparison
3. Bagh-Chal game AI with evaluation function
4. Cryptarithmetic puzzle solver
5. Sudoku solver using CSP
6. Graph coloring solver
7. Performance analysis for all exercises
8. Documentation and code comments
