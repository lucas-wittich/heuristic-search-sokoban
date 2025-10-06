# Sokoban — Heuristic Search (DFS, BFS, Greedy, A*)

Implementation of a **Sokoban** solver and playable game in Python with:
- Uninformed search: **DFS**, **BFS**
- Informed search: **Greedy**, **A\*** (admissible heuristics: Manhattan, Misplaced)
- (Optional) deadlock checks to cut useless expansions

-- 
## Requirements

To run the code, you need:
- Python ≥ 3.10

## Execution

1. Clone this repository:
   ```sh
   git clone https://github.com/lucas-wittich/heuristic-search-sokoban
   cd 72.27-SIA/TP1/Sokoban
   ```

2. Run the code:

   ```sh
   python <file-to-run.py>
   ```

   - [`sokoban.py`](Sokoban/sokoban.py)  
   Play Sokoban manually using the **W A S D** keys
   Optional: Select a difficulty (easy, medium, hard)
   ```sh
   python sokoban.py --difficulty <desired-difficulty> 
   ```

   - [`dfs.py`](Sokoban/dfs.py)  
   Solve Sokoban using the **Depth-First Search (DFS)** algorithm

   - [`bfs.py`](Sokoban/bfs.py)  
   Solve Sokoban using the **Breadth-First Search (BFS)** algorithm

   - [`greedy.py`](Sokoban/greedy.py)  
   Solve Sokoban with **Greedy Search**  
   Heuristics: **Manhattan Distance** and **Misplaced Pieces**

   - [`astar.py`](Sokoban/astar.py)  
   Solve Sokoban using the **A\*** algorithm  
   Heuristics: **Manhattan Distance** and **Misplaced Pieces**

   - [`main.py`](Sokoban/main.py)  
   Runs several games with all the different algorithms and yields both plots and summaries of their performances. 

3. Review the generated results in the console output.

## Notes

- The game uses **three fixed boards**.
- Deadlock pruning can dramatically reduce expansions on certain layouts.

---


