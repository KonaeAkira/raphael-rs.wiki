## Introduction

### Problem definition

Given a configuration (recipe, crafter stats), we want to find a crafting macro that has the following properties:
* It finishes the craft (gets Progress to 100%).
* It achieves the highest Quality possible (it should be impossible to find a rotation that gives higher Quality).
* (Optional, To-do) The macro duration is minimized.

**Note:** In-game crafting has random conditions (Normal, Good, etc.) at each step. However, we will assume that the condition is always Normal.

## Solvers

What the user sees as the "Macro Solver" is actually a collection of 3 different solvers:
* Macro Solver (entry point, main search loop)
* Finish Solver (used for automatic branch pruning)
* Upper-bound Solver (used for automatic branch pruning)

### Macro Solver

#### Search space

**Definition**

The entire search space can be thought of as a directed graph, where:
* Each node represents a simulation state and each simulation state is represented by exactly one node.
* There is an edge from state `S` to state `S'` iff it is possible to get state `S'` from state `S` by applying a single action.

Because we assume that the condition is always Normal, the graph is actually acyclic.

**Search space explosion**

At the time of writing, there are ~27 actions that are relevant for crafting macros. With endgame crafting rotations easily requiring 20+ steps, the search space quickly grows out of control.

As an example, 20 steps with a branching factor of 27 results in 42391158275216203514294433201 total states. If we process 1 billion states per second (which is already a lot more than a normal consumer CPU can do), we would need to wait approximately 1344214810857 years.

De-duplicating states (only processing states that we have never seen before) helps, but the amount of states remains too large:

> Each state is characterized by the following parameters:
> * Main parameters: `Progress`, `Quality`, `Durability`, `CP`
> * Effects: `Inner Quiet`, `Waste Not`, `Innovation`, `Veneration`, `Great Strides`, `Muscle Memory`, `Manipulation`.
> * Last Action (needed for combos)
>
> Assuming 5000 Progress, 10000 Quality, 70 Durability, and 600 CP (which is very realistic for late-game crafts), the number of search states is just way too high.

#### Guided search