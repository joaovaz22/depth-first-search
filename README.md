# Depth-First Search (DFS)

Implementation of **Depth-First Search (DFS)** on graphs in C.

This repository contains:
- An implementation of DFS (recursive) for graph traversal.
- Utility functions to build a graph and run DFS from a given source (and/or across all vertices).
- Clear separation between `src/` (code) and supporting documents (assignment and report in Portuguese).
---

## Project Structure
- `DFS.c` → Source code in C 
- `relatorio.pdf` → Project report (Portuguese) 
- `enunciado.pdf` → Assignment statement (Portuguese)  

---

## Build & Run

### Compile (GCC)
```bash
gcc -O3 -Wall -ansi src/dfs.c -o dfs -lm
```

## Notes
- Implemented in C for performance and clarity.
- Time complexity: **O(V + E)**; Space complexity: **O(V + E)** for adjacency representation.
- Written originally as part of a university assignment (Análise e Síntese de Algoritmos).
- Compatible with automated judging (reads from **stdin**, writes to **stdout**).
