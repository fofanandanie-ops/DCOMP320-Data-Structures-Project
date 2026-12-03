# DCOMP320 — Data Structures and Algorithms Project

## Group & Course Information
* **Course / Module:** DCOMP320 — Data Structures and Algorithms Analysis
* **Class:** BICT 1101
* **Semester:** Semester 3
* **Lecturer:** Miss Hawa Kallon
* **Group:** 6

### Group Members
| No. | Student Name | Student ID |
| :---: | :--- | :--- |
| 1 | Daniel Michael Fofanah | 905006072 |
| 2 | Mamadu Alieu bundu | 905005994 |

---

## Project Overview
This repository contains the Python implementations and technical project report solving classical problems in data structures and algorithms:
1. **Stack (`stack.py`):** Last-In, First-Out (LIFO) abstract data type implementation (`push`, `pop`, `peek`, `is_empty`, `display`).
2. **Tower of Hanoi (`tower_of_hanoi.py`):** Recursive divide-and-conquer solution displaying step-by-step disk transfers ($2^n - 1$ minimum moves).
3. **Binary Tree Traversals (`binary_tree.py`):** Pre-order, In-order, Post-order (recursive), and Level-order (FIFO queue) traversals across a 31-node complete binary tree.
4. **Huffman Coding (`huffman_coding.py`):** Greedy prefix-free compression for symbols `{a: 2, b: 4, c: 8, d: 16, e: 16}`, producing optimal binary codes with a weighted length of **96 bits**.
5. **Graph Algorithms (`graph_algorithms.py`):** Adjacency matrix generation, Dijkstra's single-source shortest-path algorithm (`A -> L = 20` on Figure 1; `A -> J = 10` on Figure 2), Prim's Minimum Spanning Tree (`35` on Figure 1; `42` on Figure 2), and NetworkX/Matplotlib visualizations.

---

## Repository Contents
* `main.py` — Unified entry point that runs all five modules sequentially.
* `stack.py` — LIFO stack class and demonstration.
* `tower_of_hanoi.py` — Recursive Tower of Hanoi solver.
* `binary_tree.py` — 31-node binary tree structure and four traversal algorithms.
* `huffman_coding.py` — Min-heap Huffman tree builder and prefix code generator.
* `graph_algorithms.py` — Adjacency matrices, Dijkstra's algorithm, Prim's MST, and graph plots.
* `DCOMP320_Data_Structures_Project_Report.docx` — Complete project report with diagrams, execution screenshots, analysis, and Harvard references.
* `DCOMP320_Project_Submission.zip` — Zipped submission package containing all source files and the report.

---

## How to Run in Visual Studio Code

1. **Open the Project Folder:** Open `DCOMP320_Data_Structures_Project` in VS Code.
2. **Install Required Visualization Libraries:** Open the VS Code terminal (`Ctrl + ` `) and run:
   ```bash
   python -m pip install matplotlib networkx
   ```
3. **Execute the Main Program:**
   ```bash
   python main.py
   ```
4. When prompted for the Tower of Hanoi disk count, enter **`3`** (or any positive integer). Close the Figure 1 graph popup window to display the Figure 2 graph popup window.