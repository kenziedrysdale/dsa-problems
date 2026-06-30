# [A-09] 1-D Dynamic Programming

| | |
|---|---|
| **Track** | A — DSA / LeetCode patterns |
| **Time** | 10h (one chunk) |
| **Energy** | **Hard-focus** — DP is the topic that most often sinks otherwise-strong candidates. It's not raw difficulty; it's a thinking framework that has to be installed deliberately. Give it your sharpest session. |
| **Prerequisites** | [A-08](A-08-graphs.md) (memoized DFS — DP is "recursion + a memo"), [A-06](A-06-intervals-and-greedy.md) (*Maximum Subarray*, the greedy↔DP bridge). |
| **One-line goal** | Stop fearing DP: take any 1-D problem and articulate **state, recurrence, base case, evaluation order, answer location** — moving fluidly between top-down memoization and bottom-up tabulation, and doing the space optimization when only the last 1–2 states matter. |

> **Part one of a deliberate two-part DP arc.** **A-09 (this chunk, 1-D) → [A-10](A-10-dp-2d-and-advanced-graphs.md) (2-D DP + advanced graphs).** Do not skip the foundations here — A-10 assumes them; 2-D DP is the exact same thinking with a second index. Come into A-10 warm.

---

## Time budget (sums to 10:00)

| Sub-block | Time |
|---|---|
| Re-warm (memoized DFS + Kadane) | 0:20 |
| Learn the 6-step DP framework | 0:40 |
| Foundations set — 5 problems | 2:30 |
| Break | 0:20 |
| Fluency set — 5 problems | 2:50 |
| Consolidate set — 4 problems | 2:40 |
| Wrap / self-test | 0:40 |
| **Total** | **10:00** |

---

## Re-warm — 0:20

- [ ] **Recall the bridge:** redo or re-derive *Maximum Subarray* from [A-06](A-06-intervals-and-greedy.md) — keeping a running "best ending here." That "best ending at i" framing **is** the DP state pattern you'll reuse all chunk.
- [ ] **Flashcards:** the idea that DP = "recursion + a memo" (the demystifier from memoized DFS in [A-08](A-08-graphs.md)).
- [ ] One-line aloud: *"When I'm stuck on a DP, what's the single most useful question?"* (Answer, locked in below: **"What is the state?"** — not the code.)

---

## Learn the 6-step DP framework — 0:40

**Memorize this and apply it to EVERY problem this chunk. No exceptions.**

1. **Define the state** — what does `dp[i]` *mean*, in one English sentence? If you can't say it, you can't solve it.
2. **Recurrence** — how does `dp[i]` relate to smaller states?
3. **Base case(s).**
4. **Evaluation order** — which states must exist before `dp[i]` is computed?
5. **Answer location** — `dp[n]`? `max(dp)`? a running variable?
6. **Optimize** — if only the last *k* states are used, drop the array to *k* variables (rolling window).

**How to study (the part that makes DP click):**
- Solve each problem **top-down first** (recursion + memo) — it's closest to the natural "try all options" instinct and easiest to derive. *Then* rewrite it **bottom-up** (tabulation). Doing both for the same problem is the unlock.
- **Write the state definition as a comment before you write any code.** Every problem this chunk.
- After solving, do the **space optimization even if not required** — it forces you to understand the dependency window.
- Struggle-then-solution: ~25 min. But for DP the unblock is almost always *"what is the state?"*, not the code.

> **Learn it from the source:** CLRS, *Introduction to Algorithms* (4th ed.) **Ch. 14 "Dynamic Programming"** (rod cutting → the four-step DP method → optimal-substructure and overlapping-subproblems analysis) is the canonical text. **MIT 6.006 Introduction to Algorithms (OCW, free)** — **Erik Demaine's DP lectures** ("DP: Fibonacci, Shortest Paths" and the follow-ups) frame *every* DP as "subproblems + guessing + recurrence + memoize + order," which is exactly this 6-step framework. CP-Algorithms (cp-algorithms.com) for worked 1-D DP (e.g. LIS, knapsack) reference code.

---

## Foundations set — 5 problems — 2:30

The LeetCode *1-D DP* spine (all on **Top 150** / **Blind 75**). Top-down then bottom-up for each; ~30 min each.

1. [**Climbing Stairs**](https://leetcode.com/problems/climbing-stairs/) (LC 70) — the "hello world" of DP; the Fibonacci recurrence. Do it space-optimized (two rolling variables) to feel step 6.
2. [**Min Cost Climbing Stairs**](https://leetcode.com/problems/min-cost-climbing-stairs/) (LC 746) — choose the cheaper predecessor.
3. [**House Robber**](https://leetcode.com/problems/house-robber/) (LC 198) — include/exclude with a one-gap constraint.
4. [**House Robber II**](https://leetcode.com/problems/house-robber-ii/) (LC 213) — circular variant: two linear passes (rob first-to-second-last, or second-to-last), take the max.
5. [**Maximum Subarray**](https://leetcode.com/problems/maximum-subarray/) (LC 53) — Kadane's, now reframed explicitly as DP: state = best subarray *ending at* i. The greedy↔DP bridge from [A-06](A-06-intervals-and-greedy.md).

---

## Break — 0:20

Walk. DP fatigue is real; the framework consolidates with rest.

---

## Fluency set — 5 problems — 2:50

The middle band where DP gets genuinely useful. ~34 min each.

6. [**Coin Change**](https://leetcode.com/problems/coin-change/) (LC 322) — unbounded knapsack, min coins. A must-know.
7. [**Coin Change II**](https://leetcode.com/problems/coin-change-ii/) (LC 518) — *count combinations*. **Loop order matters** (coins outer, amount inner → combinations; swap → permutations). Be able to explain *why* — that's the senior-distinguishing detail.
8. [**Longest Increasing Subsequence**](https://leetcode.com/problems/longest-increasing-subsequence/) (LC 300) — O(n²) DP first; then mention the O(n log n) patience-sort / binary-search trick.
9. [**Word Break**](https://leetcode.com/problems/word-break/) (LC 139) — DP over string prefixes against a dictionary; state = "is prefix of length i segmentable?"
10. [**Partition Equal Subset Sum**](https://leetcode.com/problems/partition-equal-subset-sum/) (LC 416) — subset-sum / 0-1 knapsack as a boolean DP over reachable sums.

---

## Consolidate set — 4 problems — 2:40

The trickier 1-D cases (and a preview of the 2-D world). ~40 min each, including the space-opt pass.

11. [**Decode Ways**](https://leetcode.com/problems/decode-ways/) (LC 91) — count-paths DP with nasty base/zero cases (a leading '0', "10"/"20" vs "30").
12. [**Maximum Product Subarray**](https://leetcode.com/problems/maximum-product-subarray/) (LC 152) — track **both** min and max ending here (a negative flips them).
13. [**Longest Palindromic Substring**](https://leetcode.com/problems/longest-palindromic-substring/) (LC 5) — expand-around-center. **Note the 2-D DP version coming in [A-10](A-10-dp-2d-and-advanced-graphs.md)** — same idea, full table.
14. [**Palindromic Substrings**](https://leetcode.com/problems/palindromic-substrings/) (LC 647) — count palindromes; same expand-around-center machinery.

> **Senior bar:** state every recurrence in one line, give time/space complexity, and offer the space-optimized version. For *Coin Change II*, explain *why* loop order changes combinations vs permutations.

---

## Wrap / self-test — 0:40

Aloud:

1. Recite the 6-step DP framework.
2. Pick any problem you solved and state its `dp[i]` definition in one English sentence.
3. Top-down vs bottom-up — when do you prefer each, and how do you convert one to the other?
4. *Coin Change II* — why does loop order decide combinations vs permutations?
5. *Maximum Product Subarray* — why must you track the running min as well as the max?

**Log (5 min):** problems solved/failed; for the failures, was it the *state* or the *code* that blocked you? (Almost always the state.)

---

## If you only have a short window

- **2h:** Re-warm + learn the 6-step framework + *Climbing Stairs* and *House Robber* (both framings).
- **3.5h:** Finish the foundations set.
- **6.5h:** Through the fluency set (the break + 5 problems).
- **9.5h:** Add the consolidate set.
- **10h:** Add the wrap. Full chunk.

If you can only do part of this before [A-10](A-10-dp-2d-and-advanced-graphs.md), prioritize the **foundations + fluency** sets — *Coin Change*, *LIS*, and *Word Break* are the direct seeds for 2-D DP.

---

## Done-checklist

- [ ] ~14 1-D DP problems solved; failed ones logged.
- [ ] The 6-step framework reproducible from memory.
- [ ] At least 4 problems done **both** top-down and bottom-up, with a space-optimized version.
- [ ] You wrote a one-sentence state definition before coding every problem.
- [ ] You can explain the *Coin Change II* loop-order subtlety.
- [ ] *Maximum Subarray* understood as the greedy↔DP bridge.

---

## Feeds into / spaced-rep queue

- **The 6-step DP framework** goes to the front of the deck — it seeds [A-10](A-10-dp-2d-and-advanced-graphs.md) directly.
- **State-definition prompts** for *Coin Change*, *LIS*, *Word Break*.
- **Trigger:** "1-D dp[i] vs when you need a 2-D table `dp[i][j]`" — the recognition skill A-10 leans on.
- **Re-derive list:** *Coin Change*, *Longest Increasing Subsequence*, one failed problem to redo cold.
- **Revisited by:** [A-10](A-10-dp-2d-and-advanced-graphs.md) — *Longest Palindromic Substring* gets its 2-D table; the whole framework gains a second index.

---

## Resources

- **Problems:** LeetCode **[Top 150](https://leetcode.com/studyplan/top-interview-150/)** (*1-D DP* section) and **[LeetCode 75](https://leetcode.com/studyplan/leetcode-75/)** (DP); **[Grind 75](https://www.techinterviewhandbook.org/grind75)** / **Blind 75** cover the foundational subset if time-boxed. [Problem lists in README appendix](README.md#resource-appendix).
- **DP depth:** CLRS, *Introduction to Algorithms* (4th ed.) **Ch. 14 "Dynamic Programming"** (the four-step method, optimal substructure, overlapping subproblems); **MIT 6.006 (OCW) — Erik Demaine's DP lectures** (subproblems + guessing + recurrence + memoize + order); CP-Algorithms (cp-algorithms.com) for LIS / knapsack reference code.
- **Watch (passive):** the **MIT 6.006 Demaine DP lecture videos** on OCW frame everything as **state + recurrence** — the single best passive resource for this chunk.

---

## Cross-references

- **Prerequisites:** [A-08](A-08-graphs.md) (memoized DFS), [A-06](A-06-intervals-and-greedy.md) (*Maximum Subarray* greedy↔DP bridge).
- **Follow-on — the second half of the DP arc:** [A-10](A-10-dp-2d-and-advanced-graphs.md) (2-D DP + Advanced Graphs). **A-09 ↔ A-10 are the two-part DP arc; re-warm this chunk's framework before starting A-10.**
- **Program home / resource appendix:** [README.md](README.md).
