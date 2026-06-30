# [A-04] Trees: BFS / DFS

| Field | Value |
|---|---|
| **Track** | A — DSA / LeetCode patterns |
| **Time** | 10h (one chunk) |
| **Energy** | Hard-focus |
| **Prerequisites** | [A-03](A-03-binary-search-and-linked-lists.md) (recursion + pointer fluency) |
| **One-line goal** | Make recursive DFS, iterative DFS, and BFS muscle memory, and learn to thread state through a tree (return values vs. parameters) — the foundation for graphs, tries, and DP-on-trees. |

Trees are the single largest pattern bucket in coding problems and the gateway to graphs ([A-08](A-08-graphs.md)), tries ([A-05](A-05-tries-and-heaps.md)), and tree-shaped DP. The core skill is fluently switching between recursive DFS, iterative DFS with a stack, and BFS with a queue — and reasoning about what information flows *down* (parameters) versus *up* (return values).

---

## Time budget (sums to 10:00)

| Sub-block | Time |
|---|---|
| Re-warm (spaced rep from A-03) | 0:20 |
| Learn the pattern — traversals 3 ways | 0:50 |
| Problem set 1 — DFS basics (5) | 2:20 |
| Problem set 2 — Subtree & LCA (2) | 1:00 |
| Problem set 3 — BFS / level order (3) | 1:50 |
| Problem set 4 — BST properties (2) | 1:10 |
| Problem set 5 — Construct & hard (3) | 1:50 |
| Wrap / self-test | 0:40 |
| **Total** | **10:00** |

---

### Re-warm (spaced rep from A-03) — 0:20

- [ ] Re-derive **Reverse Linked List** and the **binary-search template** from blank.
- [ ] Flash the fast/slow pointer pattern and "binary search on the answer" trigger.
- [ ] Slot one failed-problem redo into a set below.

Recursion on a linked list (one child) generalizes to recursion on a tree (two children) — keep that bridge in mind.

### Learn the pattern — traversals 3 ways — 0:50

Reference treatments: **CLRS (4th ed.) ch. 12 "Binary Search Trees"** and **§20.x / ch. 22 (BFS & DFS)** for the traversal algorithms and their O(V+E) analysis; **Sedgewick & Wayne §3.2–3.3** ([algs4 booksite](https://algs4.cs.princeton.edu/32bst/)) for clean BST code; Erik Demaine's **MIT 6.006 (OCW)** lectures on binary trees / traversal for a lecture walkthrough. Then implement, on a scratch tree, each traversal **at least once** so the machinery is automatic:

- **Recursive DFS** — pre/in/post-order; the recursion stack carries state.
- **Iterative DFS** — explicit stack (needed when recursion is disallowed or depth blows the stack).
- **BFS** — a queue, processing level by level; pop the whole current level by tracking `len(queue)`.

The senior mental model: decide **what each node returns up** (e.g., its subtree height, whether it's valid) versus **what flows down** (e.g., allowed value range, depth). Most tree problems are one of these two shapes.

**Senior bar:** switch fluidly between the three traversals and state time/space (O(n) time; O(h) recursion stack vs O(w) BFS queue).

### Problem set 1 — DFS basics (5) — 2:20

Struggle ~25 min before any solution; re-implement from memory.

1. [**Invert Binary Tree**](https://leetcode.com/problems/invert-binary-tree/) (LC 226) — the classic; swap children recursively.
2. [**Maximum Depth of Binary Tree**](https://leetcode.com/problems/maximum-depth-of-binary-tree/) (LC 104) — return height up.
3. [**Same Tree**](https://leetcode.com/problems/same-tree/) (LC 100) — parallel recursion over two trees.
4. [**Diameter of Binary Tree**](https://leetcode.com/problems/diameter-of-binary-tree/) (LC 543) — return height up while updating a global max path; the "return one thing, track another" shape.
5. [**Balanced Binary Tree**](https://leetcode.com/problems/balanced-binary-tree/) (LC 110) — return height, short-circuit with a sentinel when unbalanced.

### Problem set 2 — Subtree & LCA (2) — 1:00

6. [**Subtree of Another Tree**](https://leetcode.com/problems/subtree-of-another-tree/) (LC 572) — Same-Tree check at each node.
7. [**Lowest Common Ancestor of a Binary Search Tree**](https://leetcode.com/problems/lowest-common-ancestor-of-a-binary-search-tree/) (LC 235) — exploit BST ordering to walk down in O(h).

### Problem set 3 — BFS / level order (3) — 1:50

8. [**Binary Tree Level Order Traversal**](https://leetcode.com/problems/binary-tree-level-order-traversal/) (LC 102) — the canonical queue + level-size loop.
9. [**Binary Tree Right Side View**](https://leetcode.com/problems/binary-tree-right-side-view/) (LC 199) — BFS, take the last node of each level.
10. [**Count Good Nodes in Binary Tree**](https://leetcode.com/problems/count-good-nodes-in-binary-tree/) (LC 1448) — DFS carrying the max-so-far down the path (state flowing *down*).

### Problem set 4 — BST properties (2) — 1:10

11. [**Validate Binary Search Tree**](https://leetcode.com/problems/validate-binary-search-tree/) (LC 98) — thread an allowed `(min, max)` range down; the textbook "state flows down" problem.
12. [**Kth Smallest Element in a BST**](https://leetcode.com/problems/kth-smallest-element-in-a-bst/) (LC 230) — in-order traversal yields sorted order; stop at k.

### Problem set 5 — Construct & hard (3) — 1:50

13. [**Construct Binary Tree from Preorder and Inorder Traversal**](https://leetcode.com/problems/construct-binary-tree-from-preorder-and-inorder-traversal/) (LC 105) — preorder gives roots, inorder splits left/right.
14. [**Binary Tree Maximum Path Sum**](https://leetcode.com/problems/binary-tree-maximum-path-sum/) (LC 124, Hard) — return best downward path up, update a global best that may bend through a node.
15. [**Serialize and Deserialize Binary Tree**](https://leetcode.com/problems/serialize-and-deserialize-binary-tree/) (LC 297, Hard) — pre-order with null markers; the capstone. (If short on time, do this one last.)

### Wrap / self-test — 0:40

Aloud:

- Give the three traversals and the space complexity of each (recursion stack vs BFS queue).
- For Validate BST, what flows down the recursion and why isn't a per-node `left < root < right` check sufficient?
- In Diameter / Max Path Sum, why do you *return* one value but *track* another globally?
- How does in-order traversal of a BST give sorted output, and how does Kth Smallest exploit it?

Close by re-deriving **Level Order Traversal** and **Validate BST** from blank. Log to the [progress tracker](README.md#progress-tracker).

---

## If you only have a short window

- **2h window:** Re-warm + Learn traversals + start Problem set 1.
- **4h window:** Through Problem set 2 (DFS + subtree/LCA).
- **6h window:** Add Problem set 3 (BFS).
- **8h+:** Add Problem sets 4–5 and the self-test.

End every partial session by re-deriving one traversal from blank.

---

## Done-checklist

- [ ] ~15 problems solved across DFS, BFS, BST, and construction; failures logged.
- [ ] Recursive DFS, iterative DFS, and BFS all implemented from memory.
- [ ] Can articulate "state down (params) vs result up (return)" with a concrete example.
- [ ] Level Order and Validate BST re-derivable from blank.
- [ ] All four self-test questions answerable aloud.
- [ ] Progress tracker updated.

---

## Feeds into / spaced-rep queue

Add to the deck (review at the start of [A-05](A-05-tries-and-heaps.md)):

- The three traversals + their space costs; BFS level-size loop.
- "State flows down (params) vs result flows up (return)" framing.
- Re-derive list: Level Order Traversal, Validate BST, Binary Tree Maximum Path Sum.

Trees feed directly into **[A-05](A-05-tries-and-heaps.md)** (a trie is a tree), **[A-08](A-08-graphs.md)** (DFS/BFS generalize to graphs with a visited set), and tree-shaped DP in the DP chunks.

---

## Resources

- **Problem lists:** LeetCode [Top 150](https://leetcode.com/studyplan/top-interview-150/) and [LeetCode 75](https://leetcode.com/studyplan/leetcode-75/) (binary-tree problems); [Blind 75 / Grind 75](https://www.techinterviewhandbook.org/grind75/). See [README problem lists](README.md#problem-lists).
- **Educational:** CLRS (4th ed.) ch. 12 (Binary Search Trees) and ch. 22 (BFS/DFS); Sedgewick & Wayne §3.2–3.3 ([algs4 booksite](https://algs4.cs.princeton.edu/32bst/)); [MIT 6.006 (OCW)](https://ocw.mit.edu/courses/6-006-introduction-to-algorithms-spring-2020/) binary-tree lectures. See [README DSA sources](README.md#track-a--dsa-educational-sources).
- Struggle-then-solution rule: [README](README.md#how-to-use-this-program).

---

## Cross-references

- **Prerequisites:** [A-03-binary-search-and-linked-lists.md](A-03-binary-search-and-linked-lists.md).
- **Follow-on:** [A-05-tries-and-heaps.md](A-05-tries-and-heaps.md) — a trie is a tree; heaps are complete binary trees.
- **Related:** DFS/BFS here generalize to [A-08-graphs.md](A-08-graphs.md); tree recursion underlies DP-on-trees in [A-09-dynamic-programming-1d.md](A-09-dynamic-programming-1d.md).
- Master index: [README.md](README.md).
