# [A-06] Intervals & Greedy

| | |
|---|---|
| **Track** | A — DSA / LeetCode patterns |
| **Time** | 10h (one chunk) |
| **Energy** | **Mixed** — intervals are mechanical once you sort; greedy is short bursts of hard "why is this correct?" thinking. Good chunk for a day you're sharp but not at peak. |
| **Prerequisites** | [A-05](A-05-tries-and-heaps.md) (heaps — *Meeting Rooms II* uses a min-heap; sorting intuition). Arrays/sorting from [A-01](A-01-arrays-and-hashing.md). |
| **One-line goal** | Make interval sort-and-sweep automatic, and install the greedy mindset — recognize when a local choice is provably globally optimal, and when greedy silently fails so you reach for DP/heap instead. |

> **The two halves are deliberately different energy.** Intervals reward a clean template and careful edge-case handling — it's calm, pattern-matching work. Greedy is the opposite: short to code, dangerous to get wrong. The senior signal in greedy is *the argument*, not the code. Budget your focus accordingly.

---

## Time budget (sums to 10:00)

| Sub-block | Time |
|---|---|
| Re-warm (heaps + sorting) | 0:20 |
| Learn the interval pattern | 0:30 |
| Interval problem set — 5 problems | 2:30 |
| Learn the greedy mindset + exchange argument | 0:40 |
| Greedy set 1 — 3 problems | 2:00 |
| Break | 0:20 |
| Greedy set 2 — 3 problems | 2:00 |
| Mixed cold redo (1 interval + 1 greedy from blank) | 1:00 |
| Wrap / self-test | 0:40 |
| **Total** | **10:00** |

---

## Re-warm — 0:20

Sessions are irregular; assume decay. Before new material:

- [ ] **Re-derive the heap built-in from blank** ([A-05](A-05-tries-and-heaps.md)): push/pop, and the "top-K → heap of size k" trigger. *Meeting Rooms II* in this chunk is intervals + a heap, so this warms the exact muscle.
- [ ] **Flashcards:** sort-then-sweep trigger; "when does a heap of size k beat full sorting" (O(n log k) vs O(n log n)).
- [ ] One-line aloud: *"What makes a problem a greedy problem instead of a DP problem?"* (You'll answer it properly in the greedy block — say your current guess now.)

---

## Learn the interval pattern — 0:30

The whole family is one move: **sort by start time, then sweep left to right comparing each interval to the running "current" one.** A few reflexes to lock in:

- **Always sort first.** The sort key is almost always `start`; for greedy interval-scheduling (max non-overlapping) it's `end`. Be able to say *why* for each.
- **Overlap test:** intervals `a` and `b` (a before b) overlap iff `b.start <= a.end`. Draw the timeline every time — off-by-one on `<` vs `<=` is the classic bug.
- **Merge move:** on overlap, extend `current.end = max(current.end, b.end)`; otherwise emit `current` and start a new one.
- **The min-heap variant** (*Meeting Rooms II*): sort by start, push end times onto a min-heap; the heap's size at any moment is the number of concurrent intervals.

Write the merge skeleton once on paper, then reuse it across all five problems.

> **Learn it from the source:** Skiena, *The Algorithm Design Manual* (3rd ed.) §1.2 (the movie-scheduling / interval problem that motivates the whole "sort and sweep" instinct) and the greedy chapter; CP-Algorithms — the *Scheduling / sorting events* and *interval* write-ups (cp-algorithms.com) for clean reference implementations.

---

## Interval problem set — 5 problems — 2:30

The LeetCode *Intervals* spine (all on **Top 150** / **Blind 75**). ~30 min each; struggle ~25 min before the editorial, then re-implement from memory the same session.

1. [**Insert Interval**](https://leetcode.com/problems/insert-interval/) (LC 57) — sweep with three phases: before, overlapping (merge), after.
2. [**Merge Intervals**](https://leetcode.com/problems/merge-intervals/) (LC 56) — the canonical sort-then-sweep; this is your template.
3. [**Non-overlapping Intervals**](https://leetcode.com/problems/non-overlapping-intervals/) (LC 435) — greedy: sort by **end**, keep the earliest-finishing, count removals. (First taste of greedy living inside intervals.)
4. [**Meeting Rooms**](https://leetcode.com/problems/meeting-rooms/) (LC 252) — can one person attend all? Sort and check any overlap.
5. [**Meeting Rooms II**](https://leetcode.com/problems/meeting-rooms-ii/) (LC 253) — minimum rooms = max concurrency. **Heap + intervals combined** — the payoff problem that reuses your A-05 heap.

> **Senior bar:** handle the overlap edge cases precisely (touching endpoints, fully-contained intervals) and *justify the sort key* — `start` for merging, `end` for max-scheduling. State complexity: O(n log n) dominated by the sort.

---

## Learn the greedy mindset + exchange argument — 0:40

Greedy is "make the locally optimal choice and never reconsider." It's easy to code and easy to be **silently wrong**. The senior skill is the proof, not the loop.

For every greedy you write, force yourself to answer two questions:

1. **Exchange argument:** *why* is the local choice safe globally? The standard form: "take any optimal solution; if it differs from my greedy choice, I can swap in my choice without making it worse — therefore a greedy-aligned optimal exists." Practice saying this out loud.
2. **The counterexample test:** *what input would break a naive greedy?* If you can't construct one (or argue none exists), you don't understand the problem yet — and a wrong greedy that passes small tests is the worst outcome.

Also internalize the **greedy-vs-DP fork**: when local choices have downstream consequences that a single pass can't see, greedy fails and you need DP (you'll feel this directly in [A-09](A-09-dynamic-programming-1d.md) — *Maximum Subarray* is the bridge problem that lives in both worlds).

> **Learn it from the source:** Skiena, *The Algorithm Design Manual* (3rd ed.) §1.4 ("Take-Home Lessons" on when greedy is correct) and the greedy-algorithms chapter — Skiena is unusually good at the *"how do I know greedy is safe?"* reasoning. CP-Algorithms (cp-algorithms.com) for worked greedy/scheduling problems with proofs.

---

## Greedy set 1 — 3 problems — 2:00

1. [**Maximum Subarray**](https://leetcode.com/problems/maximum-subarray/) (LC 53) — Kadane's: keep a running "best ending here," reset when it goes negative. The gateway greedy/DP hybrid — note both framings; it returns in [A-09](A-09-dynamic-programming-1d.md).
2. [**Jump Game**](https://leetcode.com/problems/jump-game/) (LC 55) — track furthest reachable index; reachable iff you never fall behind.
3. [**Jump Game II**](https://leetcode.com/problems/jump-game-ii/) (LC 45) — greedy BFS-layer counting: expand the current "frontier" of reach, increment jumps when you cross it.

> For each: state the **invariant** the loop maintains and the **counterexample** a wrong greedy would produce.

---

## Break — 0:20

Walk, don't scroll. Greedy correctness arguments need a fresh head. Let set 1's invariants settle.

---

## Greedy set 2 — 3 problems — 2:00

4. [**Gas Station**](https://leetcode.com/problems/gas-station/) (LC 134) — running-tank greedy; the key insight: if total gas ≥ total cost, the unique start is just past the lowest running deficit. Prove *why it works*.
5. [**Hand of Straights**](https://leetcode.com/problems/hand-of-straights/) (LC 846) — greedy with a sorted map / min-heap structure: always start the next group from the smallest remaining card.
6. [**Merge Triplets to Form Target Triplet**](https://leetcode.com/problems/merge-triplets-to-form-target-triplet/) (LC 1899) — greedy filter: ignore any triplet exceeding the target on any axis; OR the rest.

> **Senior bar:** for *Gas Station* especially, don't just code the two-pass trick — articulate the exchange/deficit argument that makes the single greedy start correct.

---

## Mixed cold redo — 1:00

The point of this chunk is recall under decay, not first-time solving.

- [ ] **Merge Intervals** from a fully blank screen, talking aloud. (~25 min)
- [ ] **Jump Game II** OR **Gas Station** from blank, stating the invariant before you code. (~25 min)
- [ ] Log anything you fumbled to the failed-problems list (~10 min).

---

## Wrap / self-test — 0:40

Say these **aloud** (the spoken answer is the real test):

1. Why do you sort intervals by `start` for merging but by `end` for maximum non-overlapping scheduling?
2. Two intervals — what's the exact overlap condition, and where's the off-by-one trap?
3. How does *Meeting Rooms II* use a heap, and what does the heap's size represent?
4. State the exchange argument for *Gas Station* (or *Jump Game*). What input breaks a naive greedy?
5. *Maximum Subarray* — give both the greedy framing and the DP framing in one sentence each.

Then **log (5 min):** problems solved, ones you failed, and one sentence on whether greedy *clicked* or still feels like guessing. If it still feels like guessing, that's expected — the rigor comes from forcing the exchange argument every single time.

---

## If you only have a short window

Use the sub-block estimates to split cleanly:

- **2h:** Re-warm + learn the interval pattern + the first 2 interval problems (Insert / Merge).
- **3h:** Add the rest of the interval set (through *Meeting Rooms II*).
- **6h:** Through greedy set 1 (the learn block + 3 problems).
- **8h:** Add greedy set 2.
- **10h:** Add the mixed cold redo + wrap. Full chunk.

Intervals (first ~3:20) and greedy (the rest) are a natural seam — do them in separate sittings if needed.

---

## Done-checklist

- [ ] All 5 interval problems solved; sort-then-sweep merge template reproducible from blank.
- [ ] *Meeting Rooms II* solved with a heap; you can explain what the heap size means.
- [ ] All 6 greedy problems solved.
- [ ] For each greedy problem you can state the invariant **and** a breaking counterexample (or argue none exists).
- [ ] *Maximum Subarray* understood as both greedy and DP.
- [ ] 1 interval + 1 greedy problem redone cold from blank.
- [ ] Failed problems logged to the review queue.

---

## Feeds into / spaced-rep queue

Add to the deck:

- **Triggers:** "intervals → sort then sweep"; sort key `start` (merge) vs `end` (max-scheduling); "max concurrency → min-heap of end times."
- **Greedy:** the exchange-argument prompt for *Gas Station* and *Jump Game*; the greedy-vs-DP fork.
- **Re-derive list:** *Merge Intervals*, *Meeting Rooms II*, *Jump Game II*.
- **Revisited by:** [A-09](A-09-dynamic-programming-1d.md) — *Maximum Subarray* (Kadane's) reappears as the on-ramp to 1-D DP; the greedy-vs-DP distinction is the whole point of that chunk.

---

## Resources

- **Problems:** LeetCode **[Top 150](https://leetcode.com/studyplan/top-interview-150/)** (*Intervals* section) and **[LeetCode 75](https://leetcode.com/studyplan/leetcode-75/)**; the greedy set overlaps **Blind 75** and **[Grind 75](https://www.techinterviewhandbook.org/grind75)** ([problem lists in README appendix](README.md#resource-appendix)).
- **Intervals / greedy depth:** Skiena, *The Algorithm Design Manual* (3rd ed.) — interval scheduling (§1.2) and the greedy-algorithms chapter (the best treatment of *when* a greedy choice is provably safe); CP-Algorithms (cp-algorithms.com) — scheduling and interval write-ups with reference code.
- **Greedy proofs:** CLRS, *Introduction to Algorithms* (4th ed.), Ch. 15 "Greedy Algorithms" (the exchange-argument / matroid framework) for the formal version — but the bar here is the *spoken* argument, not a written proof.

---

## Cross-references

- **Prerequisite:** [A-05](A-05-tries-and-heaps.md) (Tries + Heaps) — the heap powers *Meeting Rooms II*.
- **Follow-on (next DSA chunk):** [A-07](A-07-backtracking.md) (Backtracking) — exhaustive search, the other "generate/choose" toolkit.
- **Greedy resurfaces in:** [A-09](A-09-dynamic-programming-1d.md) (1-D DP) — *Maximum Subarray* is the shared bridge problem; the greedy-fails-here cases become DP.
- **Program home / resource appendix:** [README.md](README.md).
