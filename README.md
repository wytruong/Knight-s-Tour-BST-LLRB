
---

## 2. README for Knight’s Tour + BST/LLRB (Lab 6)

Repo name idea: `knights-tour-llrb` or `knightstour-ai`.

```markdown
# Knight’s Tour Solver with BST and LLRB Trees

This project implements the **Knight’s Tour** puzzle on an arbitrary-size chessboard and uses two different tree structures to drive an AI solver:

- Unbalanced **Binary Search Tree (BST)**
- **Left-Leaning Red–Black Tree (LLRB)**

The AI uses **Warnsdorff’s heuristic** to choose moves and compares the performance and balance properties of BST vs LLRB.

Built as part of **ICS 46: Data Structure Implementation** at UC Irvine.

---

## Problem Overview

The Knight’s Tour is a sequence of legal knight moves that visits **every square exactly once**. The knight moves in an L-shape: two squares in one direction and one square perpendicular.

This project:

- Represents the board as a 2D grid
- Tracks visited/unvisited squares
- Generates legal moves from the current position
- Uses a greedy AI to attempt a full tour

---

## Key Components

- **KnightTourBoard**
  - Initializes the board for arbitrary width/height
  - Tracks visited squares and move counts
  - Provides:
    - `isValidMove()`
    - `makeMove()`
    - `getLegalMoves()`

- **ScoredMove**
  - Represents a (row, column) move plus its “Warnsdorff score”
  - Supports comparisons so it can be stored in BST / LLRB

- **BinaryTree (BST)**
  - Standard binary search tree storing `ScoredMove`
  - Supports insertions, `findMin()`, and height measurement

- **LLRB Tree**
  - Balanced BST variant that maintains red/black properties
  - Ensures logarithmic-time operations in practice
  - Used to compare against the unbalanced BST

- **AIPlayer**
  - For each step:
    - Computes all legal moves
    - Scores each move by counting forward legal moves (Warnsdorff’s heuristic)
    - Inserts `ScoredMove` objects into both BST and LLRB
    - Picks the best move via `findMin()`
    - Records tree heights / other metrics
  - Continues until either:
    - The tour is complete, or
    - No legal moves remain

- **HumanPlayer (optional)**
  - Allows manual play: shows the board and lets a user choose valid moves

---

## Project Structure

```text
KnightsTour/
├── build/
├── gtest/
│   └── test_lab.cpp
├── include/
│   ├── AIPlayer.hpp
│   ├── BinaryTree.hpp
│   ├── BinaryTree.tpp
│   ├── HumanPlayer.hpp
│   ├── KnightMove.hpp
│   ├── KnightTourBoard.hpp
│   ├── KnightTourGame.hpp
│   ├── Player.hpp
│   └── ScoredMove.hpp
├── src/
│   ├── AIPlayer.cpp
│   ├── HumanPlayer.cpp
│   ├── KnightTourBoard.cpp
│   ├── KnightTourGame.cpp
│   └── main.cpp
└── CMakeLists.txt

Build Instructions
# From the repo root
mkdir -p build
cd build

cmake ..
make
Binaries will be created under build/bin.


Running:
From inside build/bin:
# Run the main Knight's Tour program (AI + optional human mode)
./knightstour
# Run unit tests
./knightstour_tests


Depending on your command-line options (if implemented), you can:
Choose board size (e.g., 8×8, 10×10)
Select starting position
Switch between AI and human mode

What This Demonstrates
How a greedy heuristic (Warnsdorff’s rule) can be used to approximate solutions for combinatorial problems

The effect of tree balancing:
BST may become skewed with unlucky insert orders
LLRB keeps tree height near O(log n)
Integration of data structures (BST/LLRB) with an application-level problem (Knight’s Tour)
