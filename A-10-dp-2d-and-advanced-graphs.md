# [A-10] 2-D DP & Advanced Graphs (Dijkstra / MST)

| | |
|---|---|
| **Track** | A — DSA / LeetCode patterns |
| **Time** | 10h (one chunk) |
| **Energy** | **Hard-focus** — the genuinely hard DP (edit distance, LCS) plus weighted-graph algorithms. The final and most demanding DSA pattern chunk. |
| **Prerequisites** | [A-09](A-09-dynamic-programming-1d.md) (the 6-step 1-D DP framework — **required**), [A-08](A-08-graphs.md) (graph traversal + **union-find, reused by Kruskal**), [A-05](A-05-tries-and-heaps.md) (min-heap, powers Dijkstra). |
| **One-line goal** | Set up a 2-D DP table (`dp[i][j]` in one sentence, derive the recurrence, fix borders, read off the answer) for grid / string-pair / knapsack problems; and implement Dijkstra, an MST, and Bellman-Ford-style bounded shortest paths, choosing the right one with justification. |

> **Part two of the DP arc.** **[A-09](A-09-dynamic-programming-1d.md) (1-D) → A-10 (this chunk, 2-D).** 2-D DP is the same state/recurrence thinking with a second index — re-warm the 1-D framework first or this chunk will feel harder than it is.

---

## Time budget (sums to 10:00)

| Sub-block | Time |
|---|---|
| Re-warm (1-D DP framework + graph) | 0:20 |
| Learn 2-D DP setup (the second index) | 0:30 |
| 2-D DP set 1 — 3 problems | 2:00 |
| 2-D DP set 2 — 3 problems | 1:40 |
| Break | 0:20 |
| 2-D DP set 3 — 3 problems | 1:40 |
| Learn Dijkstra + MST | 0:30 |
| Advanced graphs set — 6 problems | 2:20 |
| Wrap / self-test | 0:40 |
| **Total** | **10:00** |

---

## Re-warm — 0:20 (critical this chunk)

- [ ] **Redo 1 blank-screen 1-D DP** from [A-09](A-09-dynamic-programming-1d.md) — *Coin Change* or *Longest Increasing Subsequence*. Today's 2-D DP *is* an extension of it.
- [ ] **Redo / re-derive 1 graph** from [A-08](A-08-graphs.md) — *Course Schedule II* or *Number of Connected Components* — since advanced graphs build on basic traversal + union-find.
- [ ] **Flashcards:** the **6-step DP framework** front and center. You'll apply the same six steps with two indices today.

---

## Learn 2-D DP setup (the second index) — 0:30

The entire unlock is: **what do the *two* indices mean?**

- **String-pair problems:** `dp[i][j]` = the answer for "first i characters of A and first j characters of B." (LCS, Edit Distance, Distinct Subsequences, Interleaving String.)
- **Grid problems:** `dp[i][j]` = the answer for cell (i, j). (Unique Paths.)
- **Knapsack/index×value:** `dp[i][s]` = "using the first i items, can I reach sum s / how many ways." (Target Sum, Coin Change II as a table.)

Method, every time:
1. Name the two indices in one sentence (do this *before* coding).
2. **Draw the small table and fill the borders/base row+column by hand**, then code from what you see.
3. Top-down memo first if the recurrence reads more clearly that way; convert to the table after.

> **Learn it from the source:** CLRS, *Introduction to Algorithms* (4th ed.) **Ch. 14 "Dynamic Programming"** — §14.4 "Longest common subsequence" is the canonical 2-D table; the optimal-substructure analysis generalizes to edit distance / knapsack. CP-Algorithms (cp-algorithms.com) — the *Edit distance / Levenshtein*, *LCS*, and *Knapsack* articles for clean table-filling reference code.

---

## 2-D DP set 1 — 3 problems — 2:00

The LeetCode *2-D DP* spine (all on **Top 150** / **Blind 75**). ~40 min each; struggle ~25 min, then re-implement.

1. [**Unique Paths**](https://leetcode.com/problems/unique-paths/) (LC 62) — grid path counting; the gentlest 2-D table (`dp[i][j] = dp[i-1][j] + dp[i][j-1]`).
2. [**Longest Common Subsequence**](https://leetcode.com/problems/longest-common-subsequence/) (LC 1143) — the canonical string-pair 2-D DP; match → diagonal+1, else → max of the two neighbors.
3. [**Edit Distance**](https://leetcode.com/problems/edit-distance/) (LC 72) — the three-way recurrence (insert / delete / replace); a senior favorite. Be able to state the recurrence *verbally*.

---

## 2-D DP set 2 — 3 problems — 1:40

4. [**Coin Change II**](https://leetcode.com/problems/coin-change-ii/) (LC 518, revisited as 2-D) — see the full table behind the optimized 1-D version you did in [A-09](A-09-dynamic-programming-1d.md).
5. [**Target Sum**](https://leetcode.com/problems/target-sum/) (LC 494) — assign +/−; subset-sum framing (DP over index × running sum, offset for negatives).
6. [**Longest Palindromic Subsequence**](https://leetcode.com/problems/longest-palindromic-subsequence/) (LC 516) — it's just LCS of the string vs. its reverse.

---

## Break — 0:20

Walk. You're switching from DP to weighted graphs after this — clear the table machinery out.

---

## 2-D DP set 3 — 3 problems — 1:40

7. [**Interleaving String**](https://leetcode.com/problems/interleaving-string/) (LC 97) — 2-D boolean DP over two source strings (`dp[i][j]` = can s3's first i+j chars be formed from s1[:i] and s2[:j]).
8. [**Best Time to Buy and Sell Stock with Cooldown**](https://leetcode.com/problems/best-time-to-buy-and-sell-stock-with-cooldown/) (LC 309) — DP with explicit **states** (hold / sold / rest) per day — a state-machine flavor of DP.
9. [**Distinct Subsequences**](https://leetcode.com/problems/distinct-subsequences/) (LC 115) — count matchings, a hard 2-D DP (how many ways s contains t as a subsequence).

> **Senior bar:** for *Edit Distance*, state the recurrence aloud; for the stock problem, name the three states and their transitions.

---

## Learn Dijkstra + MST — 0:30

Memorize the two algorithms and the **selection rule**:

- **Dijkstra** (single-source shortest path, non-negative weights): min-heap of `(dist, node)`; pop the closest, **relax** its edges, **skip stale heap entries**. Complexity **O(E log V)**. **Fails with negative edges** → use Bellman-Ford.
- **MST** — one of:
  - **Kruskal** = sort edges by weight + **union-find** (reuse [A-08](A-08-graphs.md)); add an edge iff it joins two components (the cut property). O(E log E).
  - **Prim** = grow a tree from a seed with a min-heap of crossing edges.
- **Selection rule to recite:** unweighted/unit-weight → **BFS**; non-negative weights → **Dijkstra**; negative edges or bounded-hop → **Bellman-Ford**; all-pairs on a small graph → **Floyd-Warshall**.

> **Learn it from the source:** CLRS, *Introduction to Algorithms* (4th ed.) — **Ch. 22 "Single-Source Shortest Paths"** (Dijkstra §22.3, Bellman-Ford §22.1), **Ch. 23 "All-Pairs Shortest Paths"** (Floyd-Warshall), and **Ch. 21 "Minimum Spanning Trees"** (Kruskal §21.2 using disjoint-sets, Prim §21.2, and the cut property §21.1). CP-Algorithms (cp-algorithms.com) — the *Dijkstra*, *Bellman-Ford*, *Floyd-Warshall*, and *MST (Kruskal / Prim)* articles for battle-tested reference implementations (including the stale-heap-entry handling).

---

## Advanced graphs set — 6 problems — 2:20

The LeetCode *Advanced Graphs* set (on **Top 150** / **Blind 75**). ~23 min each.

10. [**Network Delay Time**](https://leetcode.com/problems/network-delay-time/) (LC 743) — Dijkstra from a source (heap).
11. [**Min Cost to Connect All Points**](https://leetcode.com/problems/min-cost-to-connect-all-points/) (LC 1584) — **MST** (Prim or Kruskal) on a complete graph; explain Kruskal's union-find reuse + the cut property.
12. [**Cheapest Flights Within K Stops**](https://leetcode.com/problems/cheapest-flights-within-k-stops/) (LC 787) — Bellman-Ford / Dijkstra-with-a-k-state; explain *why plain Dijkstra is wrong* under the K-stop constraint.
13. [**Swim in Rising Water**](https://leetcode.com/problems/swim-in-rising-water/) (LC 778) — Dijkstra / binary-search hybrid on a grid (minimize the max edge on the path).
14. [**Reconstruct Itinerary**](https://leetcode.com/problems/reconstruct-itinerary/) (LC 332) — Hierholzer's / Eulerian path (DFS that consumes edges).
15. [**Find the City With the Smallest Number of Neighbors at a Threshold Distance**](https://leetcode.com/problems/find-the-city-with-the-smallest-number-of-neighbors-at-a-threshold-distance/) (LC 1334) — Floyd-Warshall (all-pairs) or repeated Dijkstra.

> **Senior bar:** for *Cheapest Flights* explain why the K-stop bound breaks Dijkstra's greedy invariant; for MST explain the cut property and the union-find reuse; quote complexities (Dijkstra O(E log V), Kruskal O(E log E)).

---

## Wrap / self-test — 0:40

Aloud:

1. How do you decide what the two indices `dp[i][j]` mean for a string-pair problem vs a grid?
2. State the *Edit Distance* recurrence verbally.
3. Walk Dijkstra: what's on the heap, what does "relax" do, why skip stale entries, and why does it fail on negative edges?
4. Kruskal vs Prim — how does Kruskal reuse union-find, and what's the cut property?
5. BFS vs Dijkstra vs Bellman-Ford vs Floyd-Warshall — give the one-line selection rule for each.

**Log (5 min):** problems solved/failed; whether 2-D DP now feels like "1-D with another index" or still mysterious.

---

## If you only have a short window

- **2h:** Re-warm + learn 2-D setup + *Unique Paths* and *LCS*.
- **3h:** Finish 2-D DP set 1 (through *Edit Distance*).
- **5h:** Add 2-D DP set 2.
- **7h:** Add 2-D DP set 3 (the full 2-D DP half).
- **7.5h:** Learn Dijkstra + MST.
- **10h:** Add the advanced graphs set + wrap. Full chunk.

The 2-D DP half (first ~7h) and the advanced-graphs half are a clean seam for two sittings.

---

## Done-checklist

- [ ] ~15 problems solved across 2-D DP and advanced graphs; failed ones logged.
- [ ] A 2-D DP recurrence (e.g. *Edit Distance*), **Dijkstra**, and one **MST** reproducible from a blank screen.
- [ ] You can name the two indices for any string-pair / grid / knapsack DP before coding.
- [ ] The BFS/Dijkstra/Bellman-Ford/Floyd-Warshall selection rule is automatic.
- [ ] You can explain why *Cheapest Flights* breaks plain Dijkstra, and Kruskal's union-find reuse.
- [ ] DP arc complete: 1-D ([A-09](A-09-dynamic-programming-1d.md)) + 2-D, both top-down and bottom-up.

---

## Feeds into / spaced-rep queue

- **Triggers:** "two strings / grid / index×sum → 2-D table"; the BFS/Dijkstra/Bellman-Ford/Floyd-Warshall selection rule; Kruskal=sort+union-find, Prim=heap-grow.
- **Re-derive list:** *Edit Distance* recurrence, *Network Delay Time* (Dijkstra), *Min Cost to Connect All Points* (MST); one failed problem to redo cold.
- **Deck status:** this completes the Track-A pattern library — from here, everything in the deck is **fair game for mixed/random timed simulation** (no hints, ~45 min, talk aloud). That randomized practice is the next step, not a new pattern.

---

## Resources

- **Problems:** LeetCode **[Top 150](https://leetcode.com/studyplan/top-interview-150/)** (*2-D DP* + graph sections) and **[LeetCode 75](https://leetcode.com/studyplan/leetcode-75/)**; overlaps **Blind 75** / **[Grind 75](https://www.techinterviewhandbook.org/grind75)**. [Problem lists in README appendix](README.md#resource-appendix).
- **2-D DP + shortest-path/MST depth:** CLRS, *Introduction to Algorithms* (4th ed.) — Ch. 14 (DP / LCS), Ch. 21 (MST: Kruskal, Prim, cut property), Ch. 22 (Dijkstra, Bellman-Ford), Ch. 23 (Floyd-Warshall); CP-Algorithms (cp-algorithms.com) — Dijkstra, Bellman-Ford, Floyd-Warshall, MST, and edit-distance/LCS articles for reference implementations.

---

## Cross-references

- **Prerequisites:** [A-09](A-09-dynamic-programming-1d.md) (1-D DP framework — **required**), [A-08](A-08-graphs.md) (traversal + union-find for Kruskal), [A-05](A-05-tries-and-heaps.md) (heap for Dijkstra).
- **The DP arc:** [A-09](A-09-dynamic-programming-1d.md) ↔ A-10 — 1-D and 2-D are one continuous two-part arc; this chunk closes it.
- **Final Track-A pattern chunk** — completes the DSA pattern library. Subsequent practice is mixed/timed simulation and timed drills (Track D), drawing on this full deck.
- **Program home / resource appendix:** [README.md](README.md).
