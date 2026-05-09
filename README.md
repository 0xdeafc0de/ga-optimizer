# CLSP with Genetic Algorithms

Constrained lot-sizing / JIT-style procurement optimization using a genetic algorithm.

This repository focuses on the optimization approach and simulation model, so the method can be implemented in any language.

## Genetic Algorithm Basics

A Genetic Algorithm (GA) is a population-based optimization method inspired by natural selection.

Instead of improving a single solution step-by-step, GA evolves a **population** of candidate solutions over many generations.

### Core Concepts

1. **Chromosome**: A full candidate solution.
   In this project: a 15-gene integer vector (`3 components x 5 days`).
2. **Gene**: One decision variable inside a chromosome.
   In this project: order quantity for one component on one day.
3. **Fitness**: A score used to rank solutions.
   In this project: total cost for feasible plans, penalized cost for infeasible plans.
4. **Selection**: How parents are chosen for reproduction.
   In this project: tournament selection.
5. **Crossover**: Combining two parent chromosomes to produce offspring.
   In this project: one-point crossover.
6. **Mutation**: Random small changes to maintain diversity and explore new regions.
   In this project: random bounded integer perturbation per gene.
7. **Elitism**: Copying top solutions directly to next generation.
   In this project: best `k` individuals survive unchanged each generation.
8. **Restart Strategy**: Running GA multiple times with different random seeds.
   In this project: multi-restart search to improve robustness and escape weak local minima.

### Why GA Fits This Problem

This CLSP/JIT setup is discrete, constrained, and time-coupled (via lead times).  
GA is useful here because it can search complex, non-convex decision spaces and discover non-obvious trade-offs between ordering frequency and holding inventory.

## Problem Summary

Plan 5 days of procurement for:

- Wheels
- Engines
- Chassis

while minimizing total cost under lead-time and inventory constraints.

### Inputs

- Production target: 10 cars/day for 5 days
- Daily component demand:
  - Wheels: 40
  - Engines: 10
  - Chassis: 10
- Lead times:
  - Wheels: 1 day
  - Engines: 3 days
  - Chassis: 2 days
- Costs:
  - Fixed order cost: `$50` per day with at least one order
  - Holding cost: `$2` per unit/day (end-of-day inventory)
- Capacity:
  - Warehouse limit controlled by `warehouseMax`

## Optimization Model

### Decision Variables

A chromosome of 15 integers:

- `3 components x 5 days`
- each gene = order quantity for one component on one day

### Objective

Minimize:

- `Total Cost = Order Cost + Holding Cost`

### Constraints

- No stockout (must satisfy daily demand for all components)
- End-of-day total inventory must not exceed warehouse capacity

## Simulation Logic

For each day and component:

- `arrivals[day] = orders[day - lead_time]` (if index is valid)
- `end = start + arrivals - used`

The implementation validates inventory balance explicitly each day.

## Fitness Strategy

Penalty-based constrained GA:

- Feasible solution fitness = total cost
- Infeasible solution fitness = total cost + large penalty + weighted violations

## GA Components

- Random bounded integer initialization
- Tournament selection
- One-point crossover
- Mutation with bounds clamp
- Elitism
- Multi-restart runs with different seeds

