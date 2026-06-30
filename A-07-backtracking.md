# [A-07] Backtracking

| | |
|---|---|
| **Track** | A — DSA / LeetCode patterns |
| **Time** | 10h (one chunk) |
| **Energy** | **Hard-focus** — backtracking is one template applied with discipline, but the decision-tree reasoning and complexity analysis demand a clear head. Do this when you're fresh. |
| **Prerequisites** | [A-04](A-04-trees-bfs-dfs.md) (recursion / DFS — backtracking *is* DFS over a decision tree). [A-05](A-05-tries-and-heaps.md) helpful (*Word Search II* combined trie + backtracking). |
| **One-line goal** | Make the "choose / explore / un-choose" skeleton muscle memory, and adapt it on sight to subsets, combinations, permutations, grid search, and partitioning — always quoting the complexity as a function of branching factor and depth. |

> **Backtracking is the universal tool for "generate all / find one valid" combinatorial problems.** The junior version is "brute-force everything." The senior version is: recognize the decision-tree shape, prune intelligently, state complexity precisely (`n!` vs `2^n` vs `b^d`), and know when a DP reformulation beats exhaustive search.

---

## Time budget (sums to 10:00)

| Sub-block | Time |
|---|---|
| Re-warm (DFS / recursion) | 0:20 |
| Learn the backtracking skeleton | 0:40 |
| Subset & combination set — 4 problems | 2:40 |
| Break | 0:20 |
| Permutation set — 2 problems | 1:20 |
| Mapping & grid set — 3 problems | 2:00 |
| N-Queens (the prune-heavy classic) | 1:00 |
| Cold redo + complexity drill | 1:00 |
| Wrap / self-test | 0:40 |
| **Total** | **10:00** |

---

## Re-warm — 0:20

- [ ] **Re-derive a tree DFS from blank** ([A-04](A-04-trees-bfs-dfs.md)) — recursive pre-order. Backtracking is the same recursion plus an explicit *undo* step.
- [ ] **Flashcards:** the recursion-with-state idea; "when do I need a `visited` set / `used[]` array?"
- [ ] One-line aloud: *"What does the 'un-choose' step actually undo, and what breaks if I forget it?"*

---

## Learn the backtracking skeleton — 0:40

Memorize this until it's automatic — you will write it from blank in every problem below:

```
def backtrack(path, choices):
    if is_solution(path):
        record(path); return
    for choice in choices:
        if not valid(choice):        # prune
            continue
        path.add(choice)             # choose
        backtrack(path, next(choices))  # explore
        path.remove(choice)          # un-choose  ← the part everyone forgets
```

Two habits that make this pattern click:

1. **Draw the decision tree for a tiny input (n=3) before coding.** The *shape* of the tree tells you how to structure the loop:
   - **Subsets** → include/exclude at each element (binary tree, 2^n leaves), or the `start`-index loop.
   - **Combinations** → loop from a `start` index so you never revisit earlier elements (no permuted duplicates).
   - **Permutations** → loop over *all* elements with a `used[]` set (order matters, n! leaves).
2. **Handle duplicates with sort + skip:** sort the input, and `if i > start and nums[i] == nums[i-1]: continue` to skip duplicate siblings at the same tree level.

Pruning is what separates senior backtracking from brute force — cut branches the moment they can't lead to a solution.

> **Learn it from the source:** Skiena, *The Algorithm Design Manual* (3rd ed.) Ch. 9 "Combinatorial Search and Heuristic Methods" — his `backtrack` framework (with the explicit `construct_candidates` / `is_a_solution` / pruning hooks) is exactly the skeleton above, and the §9.x N-Queens / Sudoku case studies show pruning in action. CP-Algorithms (cp-algorithms.com) — the *backtracking* / *generating combinations, permutations, subsets* articles for clean reference code and the duplicate-skip trick.

---

## Subset & combination set — 4 problems — 2:40

The LeetCode *Backtracking* spine (all on **Top 150** / **Blind 75**). ~40 min each; struggle ~25 min, then re-implement from memory.

1. [**Subsets**](https://leetcode.com/problems/subsets/) (LC 78) — the canonical include/exclude tree. Your reference implementation.
2. [**Subsets II**](https://leetcode.com/problems/subsets-ii/) (LC 90) — duplicates → sort + skip duplicate siblings.
3. [**Combination Sum**](https://leetcode.com/problems/combination-sum/) (LC 39) — reuse-allowed; the `start`-index pattern (don't advance `start` when reuse is permitted).
4. [**Combination Sum II**](https://leetcode.com/problems/combination-sum-ii/) (LC 40) — each element used once + dedup; advance `start` *and* skip duplicates.

> **Senior bar:** explain why *Combination Sum* keeps `start` fixed (reuse) while *Combination Sum II* advances it (each used once), and how the sort+skip kills duplicate subsets.

---

## Break — 0:20

Walk. The decision-tree visualizations consolidate better after a real pause.

---

## Permutation set — 2 problems — 1:20

5. [**Permutations**](https://leetcode.com/problems/permutations/) (LC 46) — `used[]` set, branching factor n, n! leaves.
6. [**Permutations II**](https://leetcode.com/problems/permutations-ii/) (LC 47) — permutations with duplicates; sort + skip when `nums[i]==nums[i-1]` and `nums[i-1]` is unused at this level.

> **Senior bar:** quote the complexity out loud — *Permutations* is **O(n · n!)** (n! permutations, O(n) to build each).

---

## Mapping & grid set — 3 problems — 2:00

7. [**Letter Combinations of a Phone Number**](https://leetcode.com/problems/letter-combinations-of-a-phone-number/) (LC 17) — mapping-driven branching (digit → letters); branching factor varies per level.
8. [**Word Search**](https://leetcode.com/problems/word-search/) (LC 79) — **backtracking on a grid** with visited marking; choose a cell, explore 4 neighbors, un-mark on return. This is the bridge to [A-08](A-08-graphs.md) (it's DFS on an implicit grid graph).
9. [**Palindrome Partitioning**](https://leetcode.com/problems/palindrome-partitioning/) (LC 131) — partition the string + validity prune (only recurse into substrings that are palindromes).

> **Senior bar:** for *Word Search*, the un-choose is un-marking the visited cell — forgetting it corrupts other paths. State why.

---

## N-Queens (the prune-heavy classic) — 1:00

10. [**N-Queens**](https://leetcode.com/problems/n-queens/) (LC 51) — place one queen per row; track attacked **columns** and both **diagonals** with sets (`col`, `row+col`, `row-col`). The whole problem is aggressive pruning — you only recurse into safe squares.

This one earns its own block: it's the purest demonstration that smart pruning turns an impossible search space into a tractable one. Get the diagonal-indexing trick into memory.

---

## Cold redo + complexity drill — 1:00

- [ ] Redo **Subsets** OR **Permutations** from a fully blank screen, talking aloud (~20 min).
- [ ] Redo the **N-Queens** setup (the three attack-sets) from blank (~20 min).
- [ ] **Complexity drill (~20 min):** for each problem type, write the time complexity from memory: subsets `O(n·2^n)`, permutations `O(n·n!)`, combination sum (depends on target/candidates), N-Queens (bounded by `n!` with heavy pruning). Being able to state these instantly is a senior tell.

---

## Wrap / self-test — 0:40

Aloud:

1. Recite the choose/explore/un-choose skeleton. What does the un-choose step undo?
2. Subsets vs combinations vs permutations — how does each change the loop (`start` index vs `used[]`)?
3. How do you dedup with duplicate inputs, and why does it require sorting first?
4. What's the complexity of *Permutations*, and why?
5. When would you *abandon* backtracking for DP? (When overlapping subproblems make exhaustive search exponential where memoization is polynomial — foreshadows [A-09](A-09-dynamic-programming-1d.md).)

**Log (5 min):** problems solved/failed; whether the skeleton is now automatic or you still had to look it up.

---

## If you only have a short window

- **2h:** Re-warm + learn the skeleton + *Subsets* and *Subsets II*.
- **3h:** Add the rest of the subset/combination set.
- **5h:** Through the permutation set.
- **7h:** Add the mapping & grid set.
- **8h:** Add N-Queens.
- **10h:** Add the cold redo + complexity drill + wrap. Full chunk.

---

## Done-checklist

- [ ] All 10 problems solved; failed ones logged.
- [ ] Choose/explore/un-choose skeleton reproducible from a blank screen.
- [ ] You can state how the loop differs for subsets vs combinations vs permutations.
- [ ] Duplicate-handling (sort + skip) understood and applied.
- [ ] Complexity quotable for each problem type (`2^n`, `n!`, etc.).
- [ ] N-Queens diagonal-pruning trick in memory.
- [ ] *Subsets*/*Permutations* and N-Queens setup redone cold.

---

## Feeds into / spaced-rep queue

- **Triggers:** "generate all / find one valid → backtracking"; the skeleton; `start`-index vs `used[]`; sort+skip dedup; complexity per shape.
- **Re-derive list:** *Subsets*, *Permutations*, *N-Queens* setup, *Word Search*.
- **Revisited by:** [A-08](A-08-graphs.md) — *Word Search* is DFS on a grid; backtracking instincts become graph traversal. [A-09](A-09-dynamic-programming-1d.md) — the "when does exhaustive search become DP" question is answered there.

---

## Resources

- **Problems:** LeetCode **[Top 150](https://leetcode.com/studyplan/top-interview-150/)** (*Backtracking* section) and **[LeetCode 75](https://leetcode.com/studyplan/leetcode-75/)**; heavy overlap with **Blind 75** and **[Grind 75](https://www.techinterviewhandbook.org/grind75)** ([problem lists in README appendix](README.md#resource-appendix)).
- **Backtracking depth:** Skiena, *The Algorithm Design Manual* (3rd ed.) Ch. 9 "Combinatorial Search" — the `backtrack` framework + N-Queens/Sudoku case studies; CP-Algorithms (cp-algorithms.com) — *backtracking* and *generating subsets / combinations / permutations* articles for reference implementations and the dedup trick.
- **Visualization:** draw decision trees by hand — this beats any video for this pattern. For the trie+backtracking combo ([**Word Search II**](https://leetcode.com/problems/word-search-ii/)), see [A-05](A-05-tries-and-heaps.md).

---

## Cross-references

- **Prerequisites:** [A-04](A-04-trees-bfs-dfs.md) (DFS/recursion), [A-05](A-05-tries-and-heaps.md) (trie+backtracking combo).
- **Previous DSA chunk:** [A-06](A-06-intervals-and-greedy.md) (Intervals + Greedy).
- **Follow-on:** [A-08](A-08-graphs.md) (Graphs) — *Word Search*'s grid DFS generalizes to flood-fill, connectivity, and traversal.
- **Program home / resource appendix:** [README.md](README.md).
