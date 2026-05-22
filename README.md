# Sudoku Solver using Simulated Annealing

A Sudoku Solver built using the Simulated Annealing optimization algorithm.
This project applies concepts of Soft Computing and Artificial Intelligence to solve Sudoku puzzles by minimizing conflicts through probabilistic optimization.

# Overview

Simulated Annealing (SA) is a stochastic optimization technique inspired by the annealing process in metallurgy.
Instead of using brute force or backtracking, this solver intelligently searches for solutions by:

generating neighboring Sudoku states
evaluating conflicts
probabilistically accepting worse states to escape local minima
gradually cooling toward an optimal solution

The algorithm attempts to minimize the Sudoku error function until a valid solution is obtained.

# Features
Solves standard Sudoku puzzles
Uses Simulated Annealing optimization
Probabilistic escape from local minima
Dynamic temperature cooling
Conflict-based fitness evaluation
Lightweight Python implementation
Demonstrates AI + Soft Computing concepts

# Technologies Used
Python
NumPy
Random module
