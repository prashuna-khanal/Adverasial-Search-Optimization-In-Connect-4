# Adversarial Search — Connect Four

This project implements **Adversarial Search for Connect Four** using **Depth-Limited Minimax with Alpha-Beta Pruning**.

The implementation demonstrates how an AI agent can make decisions in a competitive game where both players have opposing objectives.

## Project Overview

Connect Four is used because its search space is much larger than simpler games such as Tic-Tac-Toe.

The project includes:

- Connect Four environment
- 6×7 game board
- State representation
- Gravity-based piece placement
- Legal action generation
- Game result and terminal-state detection
- Win detection
- Heuristic evaluation function
- Human vs Human gameplay
- Depth-Limited Minimax
- Alpha-Beta pruning
- Center-first move ordering
- Interactive board visualization
- Search performance testing

## Requirements

- Python 3.10
- JupyterLab / Jupyter Notebook
- NumPy
- Matplotlib
- ipympl
- IPython kernel

## Project Structure

```text
minimax/
│
├── minimax.ipynb
├── requirements.txt
├── README.md
└── .venv/
```

> `.venv/` is the local Python virtual environment and normally should not be uploaded to GitHub.

## Python Environment

The project uses a dedicated Python virtual environment.

The Jupyter kernel is registered with the display name:

```text
Python (Minimax)
```

The notebook file is:

```text
minimax.ipynb
```

## Installation

### 1. Open the project folder

Open a terminal in the project directory:

```bash
cd minimax
```

### 2. Create a virtual environment

On Windows:

```bash
python -m venv .venv
```

### 3. Install the required packages

```bash
.venv\Scripts\python.exe -m pip install --upgrade pip
```

Then install the project dependencies:

```bash
.venv\Scripts\python.exe -m pip install -r requirements.txt
```

### 4. Install the Jupyter kernel

```bash
.venv\Scripts\python.exe -m pip install ipykernel
```

Register the environment as a Jupyter kernel:

```bash
.venv\Scripts\python.exe -m ipykernel install --user --name minimax --display-name "Python (Minimax)"
```

### 5. Start JupyterLab

```bash
jupyter lab
```

Open:

```text
minimax.ipynb
```

### 6. Select the correct kernel

Inside JupyterLab, select:

**Kernel → Change Kernel → Python (Minimax)**

Make sure the notebook is running with the **Python (Minimax)** kernel rather than the system Python kernel.

## Verify Installation

Run the following in a notebook cell:

```python
import sys
import numpy
import matplotlib
import ipympl

print("Python:", sys.version)
print("Python executable:", sys.executable)
print("NumPy:", numpy.__version__)
print("Matplotlib:", matplotlib.__version__)
print("ipympl:", ipympl.__version__)
```

The Python executable should point to the project's `.venv` directory.

For example:

```text
...\minimax\.venv\Scripts\python.exe
```

## Running the Notebook

Open:

```text
minimax.ipynb
```

and run the cells from top to bottom.

The notebook is organized into the following stages:

### Step 1 — Environment + Initial State

Creates the Connect Four environment using a:

```text
6 × 7
```

board.

An empty cell is represented by `0`.

### Step 2 — State Description

The board uses:

```text
 0  → Empty
 1  → Red
-1  → Yellow
```

Red is the maximizing player and Yellow is the minimizing player.

Players place pieces by selecting a column, and gravity causes the piece to occupy the lowest available position.

### Step 3 — Formal Game Functions

The implementation defines the main game functions:

- `PLAYER()`
- `ACTIONS()`
- `RESULT()`
- `_winner()`
- `TERMINAL()`
- `UTILITY()`

These functions define how the game state changes and how terminal states are detected.

### Step 4 — Heuristic Evaluation

Non-terminal states are evaluated using a heuristic function.

The heuristic evaluates groups of four cells and gives higher scores to favorable Red positions and negative scores to dangerous Yellow positions.

The center column also receives a bonus because it participates in more possible four-in-a-row combinations.

### Step 5 — Human vs Human

The notebook provides an interactive Connect Four board.

Players can click on a column to drop their piece.

The game detects:

- Red wins
- Yellow wins
- Draws

### Step 6 — Depth-Limited Minimax + Alpha-Beta Pruning

The AI uses depth-limited Minimax instead of searching the entire Connect Four game tree.

The search uses:

```text
Maximizing player → Red
Minimizing player → Yellow
```

Alpha-Beta pruning is used to avoid searching branches that cannot affect the final decision.

The pruning condition is:

```python
if alpha >= beta:
    break
```

### Step 7 — Center-First Move Ordering

Moves are searched starting from the center:

```text
[3, 2, 4, 1, 5, 0, 6]
```

This can improve Alpha-Beta pruning because strong candidate moves are considered earlier.

## Test Result

The depth-5 Minimax + Alpha-Beta search was tested from the initial empty board.

The observed result was:

```text
Search Depth: 5
Best Move (Column): 3
Evaluation Score: 12
Nodes Visited: 641
Branches Pruned: 110
```

The AI selected **column 3**, the center column.

During the search:

- 641 nodes were visited.
- 110 branches were pruned.
- The search depth was 5.

This demonstrates that Alpha-Beta pruning was successfully applied to reduce unnecessary search.

## Technologies Used

- Python 3.10
- NumPy
- Matplotlib
- ipympl
- JupyterLab
- Minimax
- Alpha-Beta Pruning

## Learning Objective

The main objective of this project is to demonstrate **adversarial search** in a game environment.

The project shows how:

1. A game can be represented as a state space.
2. Actions can generate new states.
3. Minimax can select moves against an opponent.
4. A heuristic can evaluate non-terminal states.
5. Depth limits make large search spaces manageable.
6. Alpha-Beta pruning can reduce unnecessary search while preserving the Minimax result.
