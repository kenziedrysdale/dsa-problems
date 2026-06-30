# [A-03] Binary Search & Linked Lists

| Field | Value |
|---|---|
| **Track** | A — DSA / LeetCode patterns |
| **Time** | 10h (one chunk) |
| **Energy** | Hard-focus |
| **Prerequisites** | [A-02](A-02-sliding-window-and-stack.md) (which assumes [A-01](A-01-arrays-and-hashing.md)) |
| **One-line goal** | Lock one binary-search template you never get off-by-one, and make pointer manipulation (dummy head, fast/slow) leak-free and automatic. |

Binary search collapses any monotonic search space to O(log n) — and the real skill is *spotting* a hidden monotonic predicate ("binary search on the answer"). Linked lists test careful pointer state: reversal, fast/slow cycle detection, and dummy-head edge handling. Both are the backbone of half the medium problems you'll ever see.

---

## Time budget (sums to 10:00)

| Sub-block | Time |
|---|---|
| Re-warm (spaced rep from A-02) | 0:20 |
| Learn the pattern — Binary Search (one template) | 0:40 |
| Problem set 1 — Binary Search core (3) | 1:40 |
| Problem set 2 — Binary search on the answer / rotated (3) | 1:40 |
| Learn the pattern — Linked List toolkit | 0:40 |
| Problem set 3 — Linked List core (3) | 1:40 |
| Problem set 4 — Linked List harder (4) | 2:00 |
| Consolidation — re-derive from blank | 0:40 |
| Wrap / self-test | 0:40 |
| **Total** | **10:00** |

---

### Re-warm (spaced rep from A-02) — 0:20

- [ ] Re-derive the **sliding-window template** (on Longest Substring Without Repeating) and **Daily Temperatures** from blank.
- [ ] Flash the monotonic-stack "next greater" trigger and the window grow/shrink invariant.
- [ ] Slot one failed-problem redo into a set below.

### Learn the pattern — Binary Search (one template) — 0:40

Ground it first: **CLRS, *Introduction to Algorithms* (4th ed.) §2.3 & ch. 12** treats binary search and its invariants rigorously, and **Sedgewick & Wayne §1.1 / §3.1** ([algs4 booksite](https://algs4.cs.princeton.edu/31elementary/)) shows the canonical implementation. Then commit to **one** template and reuse it everywhere until off-by-one errors disappear. A clean half-open form:

```
lo, hi = 0, n            # search space [lo, hi)
while lo < hi:
    mid = lo + (hi - lo) // 2
    if condition(mid): hi = mid      # mid might be the answer; keep it
    else:              lo = mid + 1  # mid is not; discard
return lo                            # first index where condition is true
```

The deeper skill: **recognize a monotonic predicate** even when there's no sorted array — "smallest eating speed that finishes in time," "minimum capacity," etc. That's *binary search on the answer.*

**Senior bar:** get boundaries exactly right (when `lo < hi` vs `lo <= hi`, what `mid` rounds to, why no infinite loop) and state the invariant: "everything left of `lo` is false, everything at/right of `hi` is true."

### Problem set 1 — Binary Search core (3) — 1:40

1. [**Binary Search**](https://leetcode.com/problems/binary-search/) (LC 704) — the bare template.
2. [**Search a 2D Matrix**](https://leetcode.com/problems/search-a-2d-matrix/) (LC 74) — treat the matrix as one sorted array via index math.
3. [**Koko Eating Bananas**](https://leetcode.com/problems/koko-eating-bananas/) (LC 875) — the canonical *binary-search-on-the-answer*: search over eating speeds, feasibility predicate is monotonic.

### Problem set 2 — Binary search on the answer / rotated (3) — 1:40

4. [**Find Minimum in Rotated Sorted Array**](https://leetcode.com/problems/find-minimum-in-rotated-sorted-array/) (LC 153) — compare `mid` to `hi` to pick the half with the pivot.
5. [**Search in Rotated Sorted Array**](https://leetcode.com/problems/search-in-rotated-sorted-array/) (LC 33) — identify which half is sorted, then decide.
6. [**Time Based Key-Value Store**](https://leetcode.com/problems/time-based-key-value-store/) (LC 981) — binary search for the largest timestamp ≤ target; a "real" binary-search application.

### Learn the pattern — Linked List toolkit — 0:40

For the structure and pointer mechanics, **CLRS ch. 10 "Elementary Data Structures"** (linked lists) and **Sedgewick & Wayne §1.3** are the reference treatments. The toolkit: a **dummy head** to kill edge cases, **fast/slow pointers** (cycle detection, finding the middle), and **in-place reversal** (track prev/cur/next). Triggers:

- "Reverse / reorder in place" → prev/cur/next reversal, no extra list.
- "Detect a cycle / find the middle / find kth from end" → fast & slow pointers.
- "Merge / insert / delete with messy head edge cases" → dummy head node.

**Senior bar:** manipulate pointers with no leaks or lost nodes; reach for a dummy head reflexively; reason about O(1) space.

### Problem set 3 — Linked List core (3) — 1:40

7. [**Reverse Linked List**](https://leetcode.com/problems/reverse-linked-list/) (LC 206) — the prev/cur/next archetype; do it iteratively *and* recursively.
8. [**Merge Two Sorted Lists**](https://leetcode.com/problems/merge-two-sorted-lists/) (LC 21) — dummy head + tail splice.
9. [**Linked List Cycle**](https://leetcode.com/problems/linked-list-cycle/) (LC 141) — Floyd's fast/slow tortoise-and-hare.

### Problem set 4 — Linked List harder (4) — 2:00

10. [**Reorder List**](https://leetcode.com/problems/reorder-list/) (LC 143) — find middle (fast/slow) → reverse second half → interleave. Composes three sub-techniques.
11. [**Remove Nth Node From End of List**](https://leetcode.com/problems/remove-nth-node-from-end-of-list/) (LC 19) — gap of n between two pointers + dummy head.
12. [**Add Two Numbers**](https://leetcode.com/problems/add-two-numbers/) (LC 2) — digit-by-digit with carry; dummy head.
13. [**LRU Cache**](https://leetcode.com/problems/lru-cache/) (LC 146) — hash map + doubly linked list for O(1) get/put; the senior-favorite design problem. (If short on time, do this one last and skip Add Two Numbers.)

### Consolidation — re-derive from blank — 0:40

Close everything; re-derive: the **binary-search template**, **Reverse Linked List**, **Linked List Cycle**, and the **LRU Cache** node-splice logic. Write trigger flashcards: "monotonic predicate → binary search on the answer"; "cycle/middle → fast & slow"; "messy head → dummy node."

### Wrap / self-test — 0:40

Aloud:

- Why does your template never infinite-loop, and what's the loop invariant?
- How do you *spot* that a problem is binary-search-on-the-answer when there's no sorted array?
- Why does the fast/slow pointer meet inside a cycle (and how do you then find the cycle's start)?
- Why does a dummy head simplify list edits, and where would a naive solution lose a node?

Log to the [progress tracker](README.md#progress-tracker).

---

## If you only have a short window

- **2h window:** Re-warm + Learn Binary Search + Problem set 1.
- **4h window:** Through Problem set 2 (all of binary search).
- **6h window:** Add Learn Linked List + Problem set 3.
- **8h+:** Add Problem set 4, consolidation, and self-test.

---

## Done-checklist

- [ ] ~13 problems solved (6 binary search, 7 linked list); failures logged.
- [ ] One binary-search template re-derivable from blank with no off-by-one.
- [ ] Reverse List (both ways), cycle detection, and dummy-head merge automatic.
- [ ] LRU Cache implemented (hash map + doubly linked list).
- [ ] All four self-test questions answerable aloud.
- [ ] Progress tracker updated.

---

## Feeds into / spaced-rep queue

Add to the deck (review at the start of [A-04](A-04-trees-bfs-dfs.md)):

- Binary-search template + the "binary search on the answer" trigger.
- Fast/slow pointer pattern; dummy-head trick; in-place reversal.
- Re-derive list: Binary Search, Koko Eating Bananas, Reverse Linked List, LRU Cache.

Binary search reappears inside graph/DP problems ([A-10](A-10-dp-2d-and-advanced-graphs.md)); recursion practice here is the warm-up for tree traversal in [A-04](A-04-trees-bfs-dfs.md).

---

## Resources

- **Problem lists:** LeetCode [Top 150](https://leetcode.com/studyplan/top-interview-150/) and [LeetCode 75](https://leetcode.com/studyplan/leetcode-75/) (binary-search and linked-list problems); [Blind 75 / Grind 75](https://www.techinterviewhandbook.org/grind75/). See [README problem lists](README.md#problem-lists).
- **Educational:** CLRS (4th ed.) §2.3 & ch. 10, 12; Sedgewick & Wayne §1.1, §1.3, §3.1 ([algs4 booksite](https://algs4.cs.princeton.edu/31elementary/)). See [README DSA sources](README.md#track-a--dsa-educational-sources).
- Struggle-then-solution rule: [README](README.md#how-to-use-this-program).

---

## Cross-references

- **Prerequisites:** [A-02-sliding-window-and-stack.md](A-02-sliding-window-and-stack.md).
- **Follow-on:** [A-04-trees-bfs-dfs.md](A-04-trees-bfs-dfs.md) — recursion on lists generalizes to recursion on trees.
- **Related:** binary search on the answer recurs in [A-10-dp-2d-and-advanced-graphs.md](A-10-dp-2d-and-advanced-graphs.md).
- Master index: [README.md](README.md).
