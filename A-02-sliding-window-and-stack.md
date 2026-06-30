# [A-02] Sliding Window & Stack

| Field | Value |
|---|---|
| **Track** | A — DSA / LeetCode patterns |
| **Time** | 10h (one chunk) |
| **Energy** | Hard-focus |
| **Prerequisites** | [A-01](A-01-arrays-and-hashing.md) (hash maps + two pointers) |
| **One-line goal** | Own the sliding-window invariant (when to grow vs. shrink) and the monotonic-stack signal ("next greater/smaller"), the two patterns that dominate string/array screens. |

Sliding window is the canonical technique for "longest/shortest substring/subarray with property X." The stack — especially the monotonic stack — models nesting and "next greater/smaller." Both are high-frequency and both reward a crisp invariant you can state aloud.

---

## Time budget (sums to 10:00)

| Sub-block | Time |
|---|---|
| Re-warm (spaced rep from A-01) | 0:20 |
| Learn the pattern — Sliding Window | 0:40 |
| Problem set 1 — Sliding Window core (3) | 2:00 |
| Problem set 2 — Sliding Window hard (2) | 1:40 |
| Learn the pattern — Stack & monotonic stack | 0:40 |
| Problem set 3 — Stack core (4) | 2:00 |
| Problem set 4 — Stack hard (2) | 1:20 |
| Consolidation — re-derive from blank | 0:40 |
| Wrap / self-test | 0:40 |
| **Total** | **10:00** |

---

### Re-warm (spaced rep from A-01) — 0:20

Because sessions are irregular, assume decay. Pull from the [A-01](A-01-arrays-and-hashing.md) spaced-rep queue:

- [ ] Re-derive **Two Sum** and **3Sum** from a blank screen. If either fails, it re-enters the active queue.
- [ ] Flash the hash-map complement trigger and the converging-two-pointer template.
- [ ] Glance at your failed-problems list; slot one redo into a problem set below.

The link: sliding window *is* two pointers where both indices move forward and the gap between them is the window.

### Learn the pattern — Sliding Window — 0:40

Read the [USACO Guide "Sliding Window" module](https://usaco.guide/gold/sliding-window) and the sliding-window section of **Laaksonen, *Competitive Programmer's Handbook* (free PDF), ch. 8–9**, then close them and work from the template:

```
expand right; while window invalid: shrink left; update answer
```

The whole skill is naming the **invariant** and knowing exactly when the window grows vs. shrinks. Triggers:

- "Longest/shortest contiguous subarray/substring with property X" → sliding window.
- "At most K distinct" / "no repeats" / "≤ k replacements" → maintain a window state and shrink when violated.
- Fixed-size window → slide a constant-width frame.

**Senior bar:** state the invariant cleanly and say precisely the condition under which you shrink.

### Problem set 1 — Sliding Window core (3) — 2:00

Struggle ~25 min before any solution; re-implement from memory after.

1. [**Best Time to Buy and Sell Stock**](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) (LC 121) — min-so-far / single-pass window framing.
2. [**Longest Substring Without Repeating Characters**](https://leetcode.com/problems/longest-substring-without-repeating-characters/) (LC 3) — the archetype; shrink on a repeat.
3. [**Longest Repeating Character Replacement**](https://leetcode.com/problems/longest-repeating-character-replacement/) (LC 424) — window valid while `windowLen − maxFreq ≤ k`; the subtle invariant.

### Problem set 2 — Sliding Window hard (2) — 1:40

4. [**Permutation in String**](https://leetcode.com/problems/permutation-in-string/) (LC 567) — fixed-size window + frequency match.
5. [**Minimum Window Substring**](https://leetcode.com/problems/minimum-window-substring/) (LC 76) — variable window with a "need/have" counter; the hardest standard window problem. (If time is tight, do this one and defer Permutation in String.)

> Optional extra rep if ahead of schedule: [**Sliding Window Maximum**](https://leetcode.com/problems/sliding-window-maximum/) (LC 239) — a monotonic *deque*, which bridges nicely into the stack pattern below.

### Learn the pattern — Stack & monotonic stack — 0:40

A plain stack models matched pairs and nesting (LIFO). The **monotonic stack** keeps elements in increasing or decreasing order and is the go-to for "next greater/smaller element" in O(n). For the data structure itself see **Sedgewick & Wayne, *Algorithms* (4th ed.) §1.3 "Stacks and Queues"** ([algs4 booksite](https://algs4.cs.princeton.edu/13stacks/)); for the monotonic-stack technique see **Skiena, *ADM* ch. 3** and the [USACO Guide "Stacks" / monotonic-stack material](https://usaco.guide/gold/stacks). Triggers:

- Matched/nested brackets, undo, expression evaluation → plain stack.
- "Next greater / next smaller / nearest larger to the right" → monotonic stack; pop while the new element breaks monotonicity.
- "Largest rectangle / span / temperature wait" → monotonic stack of indices.

**Senior bar:** recognize the monotonic-stack signal instantly and explain why each element is pushed and popped at most once (amortized O(n)).

### Problem set 3 — Stack core (4) — 2:00

6. [**Valid Parentheses**](https://leetcode.com/problems/valid-parentheses/) (LC 20) — matched-pair stack; the canonical intro.
7. [**Min Stack**](https://leetcode.com/problems/min-stack/) (LC 155) — auxiliary stack tracking the running min.
8. [**Evaluate Reverse Polish Notation**](https://leetcode.com/problems/evaluate-reverse-polish-notation/) (LC 150) — operand stack.
9. [**Daily Temperatures**](https://leetcode.com/problems/daily-temperatures/) (LC 739) — your first true monotonic stack (next-warmer-day).

### Problem set 4 — Stack hard (2) — 1:20

10. [**Car Fleet**](https://leetcode.com/problems/car-fleet/) (LC 853) — sort by position, monotonic stack of arrival times.
11. [**Largest Rectangle in Histogram**](https://leetcode.com/problems/largest-rectangle-in-histogram/) (LC 84) — the monotonic-stack masterpiece; popping computes the maximal rectangle for each bar. Talk through why each bar's left/right bounds are resolved exactly when it's popped.

### Consolidation — re-derive from blank — 0:40

Close everything and re-derive from blank: the **sliding-window template** (on Longest Substring Without Repeating), **Daily Temperatures**, and the **Largest Rectangle** pop logic. Write trigger flashcards: "longest/shortest with property → window + invariant"; "next greater/smaller → monotonic stack."

### Wrap / self-test — 0:40

Aloud:

- State the sliding-window invariant for Longest Repeating Character Replacement — exactly when does the window shrink?
- Why is a monotonic stack O(n) even though it has a nested-looking pop loop?
- In Largest Rectangle in Histogram, what does popping a bar tell you, and what are its left/right boundaries?
- When would you reach for a monotonic deque instead of a stack?

Log problems, time, and weak areas in the [progress tracker](README.md#progress-tracker).

---

## If you only have a short window

- **2h window:** Re-warm + Learn Sliding Window + Problem set 1.
- **4h window:** Through Problem set 2 (all of sliding window).
- **6h window:** Add Learn Stack + Problem set 3.
- **8h+:** Add Problem set 4, consolidation, and self-test.

Always end a partial session with one blank-screen re-derivation.

---

## Done-checklist

- [ ] ~11 problems solved (5 sliding window, 6 stack); failures logged.
- [ ] Sliding-window template and monotonic-stack template re-derivable from blank.
- [ ] Can state the LC 424 invariant and the LC 84 pop logic aloud.
- [ ] Trigger flashcards written for both patterns.
- [ ] Progress tracker updated.

---

## Feeds into / spaced-rep queue

Add to the deck (review at the start of [A-03](A-03-binary-search-and-linked-lists.md)):

- Sliding-window grow/shrink invariant; the "need/have" counter (Min Window Substring).
- Monotonic-stack "next greater" trigger; amortized-O(n) argument.
- Re-derive list: Longest Substring Without Repeating, Daily Temperatures, Largest Rectangle in Histogram.

Monotonic-stack thinking reappears in histogram/DP-style problems later; the window invariant is a recurring tool in string problems throughout Track A.

---

## Resources

- **Problem lists:** LeetCode [Top 150](https://leetcode.com/studyplan/top-interview-150/) and [LeetCode 75](https://leetcode.com/studyplan/leetcode-75/) (sliding-window and stack problems); [Blind 75 / Grind 75](https://www.techinterviewhandbook.org/grind75/). See [README problem lists](README.md#problem-lists).
- **Educational:** Sedgewick & Wayne, *Algorithms* (4th ed.) §1.3 ([algs4 booksite](https://algs4.cs.princeton.edu/13stacks/)); Skiena, *ADM* ch. 3; Laaksonen, *Competitive Programmer's Handbook* ch. 8–9; [USACO Guide sliding window / stacks](https://usaco.guide/gold/sliding-window). See [README DSA sources](README.md#track-a--dsa-educational-sources).
- Struggle-then-solution rule and pattern taxonomy: [README](README.md#how-to-use-this-program).

---

## Cross-references

- **Prerequisites:** [A-01-arrays-and-hashing.md](A-01-arrays-and-hashing.md).
- **Follow-on:** [A-03-binary-search-and-linked-lists.md](A-03-binary-search-and-linked-lists.md).
- **Related:** the two-pointer mechanics from [A-01](A-01-arrays-and-hashing.md) are the substrate for sliding window; monotonic-stack ideas resurface in the DP chunks ([A-09](A-09-dynamic-programming-1d.md)).
- Master index: [README.md](README.md).
