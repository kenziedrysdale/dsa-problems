# [A-08] Graphs: Grids, Union-Find & Topological Sort

| | |
|---|---|
| **Track** | A — DSA / LeetCode patterns |
| **Time** | 10h (one chunk) |
| **Energy** | **Hard-focus** — graphs are the highest-leverage DSA topic after trees, and four distinct templates live here. Reserve a sharp session. |
| **Prerequisites** | [A-04](A-04-trees-bfs-dfs.md) (BFS/DFS on trees — graphs generalize them), [A-07](A-07-backtracking.md) (grid DFS from *Word Search*). |
| **One-line goal** | Model any problem as a graph and instantly pick the right tool — BFS for shortest unweighted path, DFS for connectivity/cycles, union-find for dynamic connectivity, topological sort for dependency ordering — quoting complexity in V and E. |

> **Many "hard" problems are graphs in disguise** — grids, dependency ordering, connectivity. The senior bar isn't writing BFS; it's *recognizing the graph instantly* and choosing BFS vs DFS vs union-find vs topo sort **with a reason**.

---

## Time budget (sums to 10:00)

| Sub-block | Time |
|---|---|
| Re-warm (DFS / grid backtracking) | 0:20 |
| Learn graph reps + the 4 templates | 0:40 |
| Grid DFS/BFS set 1 — 4 problems | 2:20 |
| Grid DFS/BFS set 2 — 3 problems | 1:40 |
| Break | 0:20 |
| Union-Find set — 3 problems | 1:30 |
| Topological sort set — 3 problems | 1:50 |
| Word Ladder + cold redo | 0:40 |
| Wrap / self-test | 0:40 |
| **Total** | **10:00** |

---

## Re-warm — 0:20

- [ ] **Re-derive a grid DFS from blank** ([A-07](A-07-backtracking.md) *Word Search*) — it's literally DFS on an implicit grid graph, the perfect on-ramp.
- [ ] **Flashcards:** recursion-with-visited; queue-based BFS shape.
- [ ] One-line aloud: *"BFS vs DFS — which gives shortest path in an unweighted graph, and why?"*

---

## Learn graph reps + the 4 templates — 0:40

**Three representations** — know all three cold:
- **Adjacency list** (default for sparse graphs).
- **Adjacency matrix** (dense graphs / O(1) edge lookup).
- **Implicit grid graph** — neighbors are up/down/left/right (and sometimes diagonals); no explicit edge list.

**Four templates to reproduce from a blank screen:**
1. **BFS** (queue + visited set) — shortest path in an *unweighted* graph, level expansion, multi-source fill.
2. **DFS** (recursive *and* iterative) — connectivity, cycle detection, flood fill.
3. **Union-Find** with **path compression + union by rank** — dynamic connectivity, counting components; near-O(α(n)) per op.
4. **Topological sort** — both **Kahn's (BFS over in-degrees)** and **DFS post-order**; a cycle ⇒ no valid topo order (so topo sort doubles as cycle detection on a DAG).

For every grid problem define four things up front: **what's a node, what's an edge, what counts as "visited," and the boundary conditions.** Skipping this is where grid bugs come from.

> **Learn it from the source:** CP-Algorithms (cp-algorithms.com) **Graph** section — the BFS, DFS, connected-components, *DSU (Disjoint Set Union)*, and *topological sort* articles are the cleanest reference implementations anywhere. Sedgewick & Wayne, *Algorithms* (4th ed.) **Part II / Ch. 4 "Graphs"** (Undirected/Directed Graphs, plus its free booksite algs4.cs.princeton.edu and the **Princeton Algorithms Coursera Part II**). Skiena, *The Algorithm Design Manual* (3rd ed.) Ch. 5–7 (graph traversal, weighted graphs) for the *modeling* instinct — "what is the graph here?"

---

## Grid DFS/BFS set 1 — 4 problems — 2:20

The LeetCode *Graphs* spine (all on **Top 150** / **Blind 75**). ~35 min each; struggle ~25 min, then re-implement.

1. [**Number of Islands**](https://leetcode.com/problems/number-of-islands/) (LC 200) — flood fill; the canonical grid DFS/BFS.
2. [**Max Area of Island**](https://leetcode.com/problems/max-area-of-island/) (LC 695) — DFS that *returns a count* and aggregates.
3. [**Clone Graph**](https://leetcode.com/problems/clone-graph/) (LC 133) — traversal + a hashmap of original→clone (handle cycles).
4. [**Rotting Oranges**](https://leetcode.com/problems/rotting-oranges/) (LC 994) — **multi-source BFS** with time layers (seed the queue with all rotten cells at once).

---

## Grid DFS/BFS set 2 — 3 problems — 1:40

5. [**Pacific Atlantic Water Flow**](https://leetcode.com/problems/pacific-atlantic-water-flow/) (LC 417) — reverse the problem: BFS/DFS *inward from each border*, intersect reachable sets.
6. [**Surrounded Regions**](https://leetcode.com/problems/surrounded-regions/) (LC 130) — border DFS to mark survivors, then flip the rest.
7. [**Walls and Gates**](https://leetcode.com/problems/walls-and-gates/) (LC 286) — multi-source BFS distance fill from all gates simultaneously.

> **Senior bar:** recognize *Pacific Atlantic* and *Surrounded Regions* as **reverse-reachability from the border** rather than per-cell search — that reframing is the whole insight.

---

## Break — 0:20

Walk. Union-find and topo sort are new mental machinery — clear the grid stuff out first.

---

## Union-Find set — 3 problems — 1:30

8. [**Number of Connected Components in an Undirected Graph**](https://leetcode.com/problems/number-of-connected-components-in-an-undirected-graph/) (LC 323) — union-find core; components = number of distinct roots.
9. [**Graph Valid Tree**](https://leetcode.com/problems/graph-valid-tree/) (LC 261) — a tree iff connected **and** acyclic: n-1 edges + no union of already-connected nodes.
10. [**Redundant Connection**](https://leetcode.com/problems/redundant-connection/) (LC 684) — the edge that creates a cycle is the first union of two already-connected nodes.

> **Senior bar:** state the **near-O(α(n))** complexity with path compression + union by rank, and why union-find beats repeated DFS for *dynamic* connectivity (edges arriving over time).

---

## Topological sort set — 3 problems — 1:50

11. [**Course Schedule**](https://leetcode.com/problems/course-schedule/) (LC 207) — cycle detection / topo feasibility (can all courses be finished?).
12. [**Course Schedule II**](https://leetcode.com/problems/course-schedule-ii/) (LC 210) — return a valid order via **Kahn's** (repeatedly remove in-degree-0 nodes).
13. [**Alien Dictionary**](https://leetcode.com/problems/alien-dictionary/) (LC 269) — a senior favorite: **derive edges** from adjacent words' first differing character, then topo sort; detect the invalid-ordering / cycle case and the prefix edge case.

> **Senior bar:** for *Alien Dictionary*, explain exactly how you build edges from the word order and how you detect an impossible ordering (cycle, or a longer word preceding its own prefix).

---

## Word Ladder + cold redo — 0:40

14. [**Word Ladder**](https://leetcode.com/problems/word-ladder/) (LC 127) — BFS over an *implicit* word graph (edge = one-letter transformation); shortest transformation = BFS level count. (~25 min)
- [ ] Redo **Number of Islands** OR **Course Schedule** from blank, aloud (~15 min). Log any failure.

---

## Wrap / self-test — 0:40

Aloud:

1. Given a problem, how do you decide between BFS, DFS, union-find, and topo sort?
2. Why does BFS (not DFS) give the shortest path in an unweighted graph?
3. Write union-find's two optimizations from memory — what does each buy you, and what's the resulting complexity?
4. Kahn's vs DFS post-order topo sort — how does each detect a cycle?
5. *Alien Dictionary* — how do you derive the edges?

**Log (5 min):** problems solved/failed; which of the four templates is still shaky.

---

## If you only have a short window

- **2h:** Re-warm + learn reps/templates + *Number of Islands* and *Max Area of Island*.
- **4h:** Through grid set 1.
- **6h:** Add grid set 2 + the break.
- **7.5h:** Add the union-find set.
- **9.5h:** Add the topo sort set.
- **10h:** Add Word Ladder + cold redo + wrap. Full chunk.

The grids (first ~4h) and the union-find/topo half are a clean seam for two sittings.

---

## Done-checklist

- [ ] ~14 graph problems solved; failed ones logged.
- [ ] All four templates (BFS, DFS, union-find, both topo variants) reproducible from a blank screen.
- [ ] You can pick the right traversal for a new problem *with a stated reason*.
- [ ] Union-find with path compression + union by rank written from memory; α(n) complexity stated.
- [ ] *Alien Dictionary* edge-derivation + cycle detection understood.
- [ ] *Number of Islands*/*Course Schedule* redone cold.

---

## Feeds into / spaced-rep queue

- **Triggers:** "grid → implicit graph, define node/edge/visited"; "dynamic connectivity → union-find"; "ordering with dependencies → topo sort"; "shortest unweighted path → BFS."
- **Re-derive list:** union-find (both optimizations), Kahn's, *Number of Islands*, *Course Schedule II*.
- **Revisited by:** [A-09](A-09-dynamic-programming-1d.md) — memoized DFS is the on-ramp to DP ("recursion + a memo"). [A-10](A-10-dp-2d-and-advanced-graphs.md) — **weighted** graphs (Dijkstra) and MST build directly on this; **Kruskal reuses union-find from this chunk.**

---

## Resources

- **Problems:** LeetCode **[Top 150](https://leetcode.com/studyplan/top-interview-150/)** (*Graph General* / *Graph BFS* sections) and **[LeetCode 75](https://leetcode.com/studyplan/leetcode-75/)** (Graphs DFS/BFS) — plus a couple of *Advanced Graphs* you'll finish in [A-10](A-10-dp-2d-and-advanced-graphs.md). Overlaps **Blind 75** / **[Grind 75](https://www.techinterviewhandbook.org/grind75)**. [Problem lists in README appendix](README.md#resource-appendix).
- **Graph depth:** CP-Algorithms (cp-algorithms.com) **Graph** section (BFS/DFS, connected components, DSU, topological sort); Sedgewick & Wayne, *Algorithms* (4th ed.) **Ch. 4 "Graphs"** + booksite (algs4.cs.princeton.edu) + **Princeton Algorithms Coursera Part II**; Skiena, *The Algorithm Design Manual* (3rd ed.) Ch. 5 (graph traversal) for problem-modeling.

---

## Cross-references

- **Prerequisites:** [A-04](A-04-trees-bfs-dfs.md) (BFS/DFS), [A-07](A-07-backtracking.md) (grid DFS).
- **Follow-on:** [A-09](A-09-dynamic-programming-1d.md) (1-D DP) — memoized DFS bridges traversal into DP; and [A-10](A-10-dp-2d-and-advanced-graphs.md) (2-D DP + **Advanced Graphs**) where Dijkstra/MST/Bellman-Ford complete the graph toolkit and Kruskal reuses this chunk's union-find.
- **Program home / resource appendix:** [README.md](README.md).
