# Connect 4 AI Agent: Adversarial Search

## Overview

An interactive Connect 4 AI Agent implementing adversarial search algorithms, developed as part of the Artificial Intelligence course for the Computer and Communications Engineering program at Alexandria National University. The entire application—including game logic, heuristic evaluation, and live search-tree visualization—is built inside a single, dependency-free HTML file.

## Game Rules & Mechanics

* **Grid:** Standard 7-column by 6-row vertical grid.
* **Winning Condition:** Play continues until the board is completely full. The winner is the player who accumulates the highest total number of length-4 windows (connect-fours) across the board.

## Algorithms Implemented

1. **Plain Minimax:** A standard depth-limited adversarial search without pruning.
2. **Alpha-Beta Pruning:** An optimized Minimax search using centre-out move ordering to heavily prune branches, achieving performance close to the theoretical $O(b^{m/2})$ bound.
3. **Expectiminimax (Stochastic Variant):** Models a probabilistic version of the game where a dropped disc has a 0.6 probability of landing in the chosen column and a 0.2 probability of slipping into an adjacent column.

## Heuristic Evaluation Function

To evaluate non-terminal states at the depth limit, the agent uses a custom heuristic function that sums five independent components across every length-4 window:

* **Window Potential:** Non-linear scoring for 1, 2, 3, or 4 friendly pieces.
* **Connect-Four Bonus:** Point bonus (+5000) for completed windows.
* **Open-Three Threat:** Point bonus (+30) for having 3 friendly pieces and exactly 1 empty cell.
* **Centre Column Control:** Extra points (+4 per piece) for occupying the strategic centre column.
* **Mixed-Window Neutralisation:** Windows containing discs from both players score zero, as neither side can complete them.

## Features

* **Zero Installation:** Runs directly in any modern web browser (Chrome, Firefox, Edge, Safari).
* **Live SVG Tree Diagram:** Generates a visual, color-coded search-tree diagram after every AI move, highlighting node types, depths, backed-up heuristic values, and pruned branches.
* **Interactive UI:** Configure the search algorithm and depth limit ($K$) on the fly.

## Installation and Usage

1. Clone this repository to your local machine.
2. Open `connect4.html` directly in any modern web browser. No server, compilation, or external dependencies required.

## Project Author

* Mohamed Alaa Eldeen Taha