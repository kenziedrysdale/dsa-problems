# [A-01] Arrays & Hashing + Two Pointers

| Field | Value |
|---|---|
| **Track** | A — DSA / LeetCode patterns |
| **Time** | 10h (one chunk) |
| **Energy** | Hard-focus |
| **Prerequisites** | none (this is the entry point for Track A) |
| **One-line goal** | Make the hash-map space/time trade and the two-pointer move automatic, so O(n²) brute forces collapse to O(n) without thinking. |

This is the foundation chunk for the whole DSA track. Everything compounds on it — the hash map is the single most useful tool in coding problems, and two pointers is the first "drop a dimension of work" technique. Go slower than feels necessary; automatic fundamentals here free your brain for the hard chunks later.

---

## Time budget (sums to 10:00)

| Sub-block | Time |
|---|---|
| Orientation & setup (Track A entry) | 0:20 |
| Learn the pattern — Arrays & Hashing | 0:40 |
| Problem set 1 — Arrays & Hashing core (4) | 2:20 |
| Problem set 2 — Arrays & Hashing harder (3) | 1:40 |
| Learn the pattern — Two Pointers | 0:30 |
| Problem set 3 — Two Pointers (4) | 2:30 |
| Consolidation — re-derive from blank | 1:20 |
| Wrap / self-test | 0:40 |
| **Total** | **10:00** |

---

### Orientation & setup (Track A entry) — 0:20

This is the first chunk of Track A, so instead of a spaced-rep re-warm, do a one-time setup so you never lose time to tooling again:

- [ ] Pick **one** primary problem-solving language (Python for speed; C++/Java if that's your strength) and have a fast edit→run loop ready.
- [ ] Accounts live: LeetCode, plus its [Top 150](https://leetcode.com/studyplan/top-interview-150/) and [LeetCode 75](https://leetcode.com/studyplan/leetcode-75/) study plans.
- [ ] Flashcard system live (Anki or paper). Create a **"DSA patterns"** deck.
- [ ] Create a single **failed-problems list** file — anything you can't solve unaided goes here, and later chunks redo it.
- [ ] Skim the [README](README.md) so the 36-chunk arc is in your head, and read the [struggle-then-solution rule](README.md#how-to-use-this-program).

---

### Learn the pattern — Arrays & Hashing — 0:40

Ground the pattern in a real reference, then **close it** and work from memory. Read **Sedgewick & Wayne, *Algorithms* (4th ed.) §3.4 "Hash Tables"** (free [algs4 booksite](https://algs4.cs.princeton.edu/34hash/)) for how hashing and collision resolution actually work, and skim **Skiena, *The Algorithm Design Manual* (3rd ed.), ch. 3 (Data Structures)** for the judgment of *when* to reach for a dictionary. The core idea: a hash map (or set) trades O(n) space for O(1) average lookup, which turns a nested-loop O(n²) scan into a single O(n) pass. Internalize these triggers:

- "Have I seen this value / its complement before?" → hash set / hash map.
- "Count occurrences" → frequency map (`Counter` / `dict`).
- "Group by a canonical key" (sorted string, char-count tuple) → map of key → list.
- "O(1) lookup needed inside a loop" → precompute a map first.

**Senior bar:** state your time/space trade-off out loud and justify it. Mention the hash-collision / worst-case-O(n) caveat when it's relevant.

### Problem set 1 — Arrays & Hashing core (4) — 2:20

Struggle ~25 min before viewing any solution; then close the solution and re-implement from memory.

1. [**Contains Duplicate**](https://leetcode.com/problems/contains-duplicate/) (LC 217) — the canonical set lookup.
2. [**Valid Anagram**](https://leetcode.com/problems/valid-anagram/) (LC 242) — frequency map equality.
3. [**Two Sum**](https://leetcode.com/problems/two-sum/) (LC 1) — complement lookup in a map; the archetype.
4. [**Group Anagrams**](https://leetcode.com/problems/group-anagrams/) (LC 49) — canonical-key bucketing (sorted string or 26-count tuple).

### Problem set 2 — Arrays & Hashing harder (3) — 1:40

5. [**Top K Frequent Elements**](https://leetcode.com/problems/top-k-frequent-elements/) (LC 347) — frequency map + bucket sort (O(n)) instead of sorting (O(n log n)). Note the trade-off out loud.
6. [**Product of Array Except Self**](https://leetcode.com/problems/product-of-array-except-self/) (LC 238) — prefix/suffix products, no division; the "two-pass" trick.
7. [**Longest Consecutive Sequence**](https://leetcode.com/problems/longest-consecutive-sequence/) (LC 128) — set membership to extend runs in O(n); the insight is only starting a count from a sequence's left edge.

### Learn the pattern — Two Pointers — 0:30

Two pointers exploits sorted structure or symmetry to drop a dimension of work — from O(n²) pair-checking to O(n). For the underlying reasoning see **Skiena, *ADM* ch. 3–4** (array/sorting techniques) and the [USACO Guide "Two Pointers" module](https://usaco.guide/silver/two-pointers). Triggers:

- Sorted array + "find a pair/triple summing to X" → converge two pointers from the ends.
- Palindrome / mirror checks → pointers from both ends moving inward.
- "Move the pointer that can still improve the answer" (e.g., widest container).

**Senior bar:** prove *why* the move is correct — explain why you never skip a valid pair when you advance a pointer.

### Problem set 3 — Two Pointers (4) — 2:30

8. [**Valid Palindrome**](https://leetcode.com/problems/valid-palindrome/) (LC 125) — inward two pointers + char filtering.
9. [**Two Sum II — Input Array Is Sorted**](https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/) (LC 167) — converging pointers; contrast with the hash-map Two Sum.
10. [**3Sum**](https://leetcode.com/problems/3sum/) (LC 15) — fix one element, two-pointer the rest; handle duplicate-skipping carefully. The most-asked problem in this set.
11. [**Container With Most Water**](https://leetcode.com/problems/container-with-most-water/) (LC 11) — greedy two-pointer move; articulate why moving the shorter wall is the only move that can help.

### Consolidation — re-derive from blank — 1:20

Close everything. From a blank screen, re-derive: **Two Sum**, **3Sum**, **Group Anagrams**, **Container With Most Water**. Anything you can't reproduce unaided goes on the failed-problems list and into the next chunk's re-warm. Write a one-line "trigger" flashcard for each of the two patterns (e.g., "complement lookup → hash map"; "sorted pair-sum → converging two pointers").

### Wrap / self-test — 0:40

Say these aloud (the senior bar is *explaining*, not just coding):

- When does a hash map turn O(n²) into O(n), and what do you pay for it?
- Why is the two-pointer move in 3Sum correct — why can't you miss a valid triple?
- Why does moving the shorter wall in Container With Most Water never lose the optimum?
- What's the worst-case complexity of a hash map, and when would it bite you?

Then log: problems solved, time spent, and your honest weak areas in the [progress tracker](README.md#progress-tracker).

---

## If you only have a short window

Use the sub-block budget to take a clean partial bite:

- **2h window:** Orientation + Learn Arrays & Hashing + Problem set 1.
- **4h window:** Through Problem set 2 (all of Arrays & Hashing).
- **6h window:** Add Learn Two Pointers + Problem set 3.
- **8h+:** Add consolidation and the wrap/self-test.

Always close with at least one blank-screen re-derivation, even in a short session — that's where retention comes from.

---

## Done-checklist

- [ ] 11 problems solved (7 Arrays & Hashing, 4 Two Pointers); failures logged.
- [ ] Can re-derive Two Sum, 3Sum, Group Anagrams, Container With Most Water from blank.
- [ ] Two trigger flashcards written (hash-map complement; converging two pointers).
- [ ] All four self-test questions answerable aloud.
- [ ] Progress tracker row updated with weak areas.

---

## Feeds into / spaced-rep queue

Add to the deck (review at the start of [A-02](A-02-sliding-window-and-stack.md)):

- Hash-map "trade space for O(1)" trigger; frequency-map and canonical-key bucketing.
- Two-pointer correctness argument; the converging-pointer template.
- Re-derive list: Two Sum, 3Sum, Container With Most Water.

This chunk feeds directly into **[A-02](A-02-sliding-window-and-stack.md)** (sliding window is "two pointers that both move forward") and underpins every later array/string problem. The frequency-map habit recurs in [A-05](A-05-tries-and-heaps.md) (top-K with heaps).

---

## Resources

- **Problem lists:** LeetCode's [Top 150](https://leetcode.com/studyplan/top-interview-150/) and [LeetCode 75](https://leetcode.com/studyplan/leetcode-75/) study plans cover the Arrays & Hashing and Two Pointers material; [Blind 75 / Grind 75](https://www.techinterviewhandbook.org/grind75/) for a final pass. See [README problem lists](README.md#problem-lists).
- **Educational:** Sedgewick & Wayne, *Algorithms* (4th ed.) §1.3 (Bags/Stacks/Queues) and §3.4 (Hash Tables), free [algs4 booksite](https://algs4.cs.princeton.edu/home/); Skiena, *The Algorithm Design Manual* (3rd ed.) ch. 3–4; [USACO Guide Two Pointers](https://usaco.guide/silver/two-pointers). See [README DSA sources](README.md#track-a--dsa-educational-sources).
- Pattern taxonomy and the struggle-then-solution rule: [README](README.md#how-to-use-this-program).

---

## Cross-references

- **Prerequisites:** none.
- **Follow-on:** [A-02-sliding-window-and-stack.md](A-02-sliding-window-and-stack.md) — sliding window builds directly on the two-pointer mechanics here.
- **Later revisits:** frequency maps reappear in [A-05-tries-and-heaps.md](A-05-tries-and-heaps.md); the consolidation/re-derive habit is the model for every chunk's re-warm.
- Master index: [README.md](README.md).
