# [A-05] Tries & Heaps / Priority Queue

| Field | Value |
|---|---|
| **Track** | A — DSA / LeetCode patterns |
| **Time** | 10h (one chunk) |
| **Energy** | Hard-focus |
| **Prerequisites** | [A-04](A-04-trees-bfs-dfs.md) (trees + recursion); hash maps from [A-01](A-01-arrays-and-hashing.md) |
| **One-line goal** | Build a reusable trie node and reflexively reach for a heap on any "top-K / k-th / merge-k / streaming median" prompt. |

A trie (prefix tree) *is* the algorithm for autocomplete, spell-check, and prefix queries — it directly powers the typeahead system-design case (chunk B-08). A heap gives O(log n) access to the min/max and is the go-to for "top K", "k-th largest", "merge k sorted", and streaming medians. Both are recognize-the-signal patterns: once you see the trigger, the structure writes itself.

---

## Time budget (sums to 10:00)

| Sub-block | Time |
|---|---|
| Re-warm (spaced rep from A-04) | 0:20 |
| Learn the pattern — Tries | 0:40 |
| Problem set 1 — Tries (3) | 2:00 |
| Learn the pattern — Heaps / Priority Queue | 0:40 |
| Problem set 2 — Heap core (4) | 2:20 |
| Problem set 3 — Heap advanced (3) | 2:20 |
| Consolidation — re-derive from blank | 1:00 |
| Wrap / self-test | 0:40 |
| **Total** | **10:00** |

---

### Re-warm (spaced rep from A-04) — 0:20

- [ ] Re-derive **Level Order Traversal** and **Validate BST** from blank.
- [ ] Flash the three traversals and "state down vs result up."
- [ ] Slot one failed-problem redo into a set below.

A trie is just a tree with up-to-26 children; a binary heap is a complete binary tree stored in an array — both lean on the tree intuition from [A-04](A-04-trees-bfs-dfs.md).

### Learn the pattern — Tries — 0:40

The authoritative treatment of string symbol tables is **Sedgewick & Wayne, *Algorithms* (4th ed.) §5.2 "Tries"** ([algs4 booksite](https://algs4.cs.princeton.edu/52trie/)) — read it for R-way vs ternary tries and the space/time trade. Build the trie node **once** and reuse it:

```
class TrieNode:
    children = {}          # char -> TrieNode
    is_end   = False
```

`insert`, `search`, and `startsWith` are all "walk character by character, creating/following children." Triggers:

- "Prefix" / "starts with" / autocomplete → trie.
- "Add and search words with wildcards" → trie + DFS over children on `.`.
- "Many words to match against a grid/string" → trie to share prefixes (prunes massively).

**Senior bar:** implement insert/search/startsWith cleanly and reason about the space/time trade vs. a hash set (a trie shares prefixes and supports prefix queries a hash set can't).

### Problem set 1 — Tries (3) — 2:00

Struggle ~25 min before any solution; re-implement from memory.

1. [**Implement Trie (Prefix Tree)**](https://leetcode.com/problems/implement-trie-prefix-tree/) (LC 208) — the node struct + the three operations.
2. [**Design Add and Search Words Data Structure**](https://leetcode.com/problems/design-add-and-search-words-data-structure/) (LC 211) — wildcard `.` forces DFS branching across children.
3. [**Word Search II**](https://leetcode.com/problems/word-search-ii/) (LC 212) — trie of the word list + DFS on the grid; the trie prunes dead branches. (This previews backtracking — see [A-07](A-07-backtracking.md).)

### Learn the pattern — Heaps / Priority Queue — 0:40

For the data structure itself, **CLRS (4th ed.) ch. 6 "Heapsort" (incl. §6.5 Priority Queues)** and **Sedgewick & Wayne §2.4 "Priority Queues"** ([algs4 booksite](https://algs4.cs.princeton.edu/24pq/)) cover the binary-heap array layout, sift-up/sift-down, and the O(n) heapify proof. Then learn your language's built-in cold: `heapq` (Python, min-heap — negate for max), `PriorityQueue`/`priority_queue` (Java/C++). Key facts: push/pop O(log n), peek O(1), heapify O(n). Triggers:

- "Top K / K-th largest/smallest" → heap of size k → O(n log k), beating a full O(n log n) sort.
- "Merge k sorted lists/streams" → heap of the k heads.
- "Running/streaming median" → **two heaps** (max-heap low half, min-heap high half).
- "Schedule by frequency / always take the most-X" → heap keyed by that quantity.

**Senior bar:** recognize the heap signal instantly and know *when a size-k heap beats sorting* — O(n log k) vs O(n log n) — and say it out loud.

### Problem set 2 — Heap core (4) — 2:20

4. [**Kth Largest Element in a Stream**](https://leetcode.com/problems/kth-largest-element-in-a-stream/) (LC 703) — maintain a size-k min-heap.
5. [**Last Stone Weight**](https://leetcode.com/problems/last-stone-weight/) (LC 1046) — repeatedly pop the two largest (max-heap).
6. [**K Closest Points to Origin**](https://leetcode.com/problems/k-closest-points-to-origin/) (LC 973) — size-k heap by distance; classic top-K.
7. [**Kth Largest Element in an Array**](https://leetcode.com/problems/kth-largest-element-in-an-array/) (LC 215) — heap solution, then mention Quickselect O(n) average as the senior follow-up.

### Problem set 3 — Heap advanced (3) — 2:20

8. [**Task Scheduler**](https://leetcode.com/problems/task-scheduler/) (LC 621) — greedy with a frequency heap (or math); schedule the most-frequent task first.
9. [**Design Twitter**](https://leetcode.com/problems/design-twitter/) (LC 355) — merge each followee's recent tweets with a heap; a mini system-design-flavored problem.
10. [**Find Median from Data Stream**](https://leetcode.com/problems/find-median-from-data-stream/) (LC 295) — the **two-heap** pattern; balance the halves on every insert. This trick recurs — over-learn it.

### Consolidation — re-derive from blank — 1:00

Close everything; re-derive: the **trie node + three operations**, the **size-k top-K heap** template, and the **two-heap median**. Write trigger flashcards: "prefix → trie"; "top-K → heap of size k (O(n log k))"; "streaming median → two heaps."

### Wrap / self-test — 0:40

Aloud:

- When does a trie beat a hash set, and what does it cost in space?
- Why is a size-k heap O(n log k) for top-K, and when does that actually matter?
- Walk the two-heap median: which heap holds which half, and how do you rebalance on insert?
- For Kth Largest in an Array, contrast the heap solution with Quickselect — when would you prefer each?

Log to the [progress tracker](README.md#progress-tracker).

---

## If you only have a short window

- **2h window:** Re-warm + Learn Tries + Problem set 1.
- **4h window:** Add Learn Heaps + Problem set 2.
- **6h window:** Add Problem set 3 (advanced heaps).
- **8h+:** Add consolidation and self-test.

Always close a partial session by re-deriving the trie node or the two-heap median from blank.

---

## Done-checklist

- [ ] ~10 problems solved (3 tries, 7 heaps); failures logged.
- [ ] Trie node + insert/search/startsWith re-derivable from blank.
- [ ] Heap built-in fluent; size-k top-K and two-heap median automatic.
- [ ] Can state the O(n log k) vs O(n log n) trade-off aloud.
- [ ] All four self-test questions answerable aloud.
- [ ] Progress tracker updated.

---

## Feeds into / spaced-rep queue

Add to the deck (review at the start of [A-06](A-06-intervals-and-greedy.md)):

- Trie insert/search/startsWith; trie-as-prefix-share insight.
- "Top-K → heap of size k" trigger; two-heap median; merge-k-sorted-with-a-heap.
- Re-derive list: Implement Trie, K Closest Points to Origin, Find Median from Data Stream.

Tries feed the typeahead/autocomplete system-design case (chunk B-08) and pair with backtracking in [A-07](A-07-backtracking.md) (Word Search II). Heaps reappear in interval scheduling ([A-06](A-06-intervals-and-greedy.md), Meeting Rooms II) and in Dijkstra's algorithm ([A-10](A-10-dp-2d-and-advanced-graphs.md)).

---

## Resources

- **Problem lists:** LeetCode [Top 150](https://leetcode.com/studyplan/top-interview-150/) and [LeetCode 75](https://leetcode.com/studyplan/leetcode-75/) (trie and heap problems); [Blind 75 / Grind 75](https://www.techinterviewhandbook.org/grind75/). See [README problem lists](README.md#problem-lists).
- **Educational:** CLRS (4th ed.) ch. 6 (Heapsort & Priority Queues); Sedgewick & Wayne §2.4 (Priority Queues) and §5.2 (Tries), [algs4 booksite](https://algs4.cs.princeton.edu/24pq/). See [README DSA sources](README.md#track-a--dsa-educational-sources).
- Struggle-then-solution rule: [README](README.md#how-to-use-this-program).

---

## Cross-references

- **Prerequisites:** [A-04-trees-bfs-dfs.md](A-04-trees-bfs-dfs.md); hashing from [A-01-arrays-and-hashing.md](A-01-arrays-and-hashing.md).
- **Follow-on:** [A-06-intervals-and-greedy.md](A-06-intervals-and-greedy.md) — Meeting Rooms II combines heaps with intervals.
- **Related:** Word Search II previews [A-07-backtracking.md](A-07-backtracking.md); heaps power Dijkstra in [A-10-dp-2d-and-advanced-graphs.md](A-10-dp-2d-and-advanced-graphs.md); tries power the typeahead case (chunk B-08).
- Master index: [README.md](README.md).
