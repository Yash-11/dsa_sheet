# IPO (Maximize Capital)

## Problem Description

Suppose LeetCode will start its **IPO** soon. In order to sell a good price of its shares to Venture Capital, LeetCode decides to work on some projects to increase its capital before the IPO. Since it has limited resources, it can only finish at most `k` distinct projects before the IPO. Help LeetCode design the best way to maximize its total capital after finishing at most `k` distinct projects.

You are given `n` projects where the `i`th project has a pure profit `profits[i]` and a minimum capital `capital[i]` needed to start it.

Initially, you have `w` capital. When you finish a project, you will obtain its pure profit, and the profit will be added to your total capital.

Pick a list of **at most `k`** distinct projects from given projects to **maximize your final capital**, and return the final maximized capital.

The answer is guaranteed to fit in a 32-bit signed integer.

**Constraints:**
- 1 <= k <= 10^5
- 0 <= w <= 10^9
- n == profits.length == capital.length
- 1 <= n <= 10^5
- 0 <= profits[i] <= 10^4
- 0 <= capital[i] <= 10^9

---

## Examples

### Example 1:
```
Input: k = 2, w = 0, profits = [1,2,3], capital = [0,1,1]
Output: 4
Explanation:
Since your initial capital is 0, you can only start the project indexed 0.
After finishing it you will obtain profit 1 and your capital becomes 1.
With capital 1, you can either start the project indexed 1 or the project indexed 2.
Since you can choose at most 2 projects, you need to choose the second project (profit 3) to maximize your capital.
Therefore, the final maximized capital is 0 + 1 + 3 = 4.
```

### Example 2:
```
Input: k = 3, w = 0, profits = [1,2,3], capital = [0,1,2]
Output: 6
Explanation: With w=0, only project 0 is affordable (profit 1). Capital becomes 1.
Now project 1 is affordable (profit 2). Capital becomes 3.
Now project 2 is affordable (profit 3). Capital becomes 6.
All 3 projects completed, exactly k=3 allowed.
```

---

## Approach/Intuition

**Greedy + Two Heaps (Min-Heap on Capital, Max-Heap on Profit)**

**Key Insight:** At any point, among all projects whose capital requirement we can currently afford, the best choice is always to pick the one with the **highest profit** — doing so maximizes our capital as much as possible right now, which can only *unlock more (or equally many) future projects*, never fewer. So greedily picking the max-profit affordable project at each of the `k` steps is optimal.

**Why the heap-based greedy exchange argument is correct:**
- Suppose at some step we have capital `w'` and a set `A` of currently affordable projects (capital[i] <= w'). Choosing the project with maximum profit `p_max` from `A` gives new capital `w' + p_max`.
- Claim: this is never worse than choosing any other affordable project `p' < p_max` at this step. If an optimal solution chose `p'` instead of `p_max` at this step, consider swapping: use `p_max` here instead. Since `p_max >= p'`, our capital after this step is at least as large in every possible future step, meaning **every** project that was affordable using `p'` remains affordable using `p_max` (a superset or equal set of options at every future point). So swapping `p'` for `p_max` can never make the final answer worse — it is always at least as good.
- Repeating this exchange for each of the `k` steps shows that a purely greedy "always pick max profit among currently affordable projects" strategy achieves the optimal (or tied for optimal) total, hence it is a valid greedy algorithm.
- **Efficient implementation:** Naively finding "max profit among affordable projects" at each of the `k` steps would require re-scanning all `n` projects each time (O(n*k)). Instead:
  - Sort all projects by required capital ascending.
  - Use a pointer to add all projects that become newly affordable (capital <= current capital) into a **max-heap keyed by profit**.
  - At each step, pop the top of the max-heap (highest profit among all affordable projects seen so far) and add its profit to capital.
  - This way, each project enters the max-heap exactly once (O(log n) per insertion) and is popped at most once, giving O(n log n) total instead of O(n*k).

**Strategy:**
1. Pair up `(capital[i], profits[i])` for all projects and sort by capital ascending.
2. Use a max-heap (by profit) to hold all projects that are currently affordable.
3. Repeat `k` times (or until no more affordable projects exist):
   - Push all projects from the sorted list whose capital <= current `w` into the max-heap.
   - If the max-heap is empty, break (no more projects can ever be afforded).
   - Pop the highest-profit project, add its profit to `w`.
4. Return `w`.

---

## Algorithm Steps

1. Let `n = profits.length`. Create an array of index pairs `(capital[i], profits[i])`, sorted by `capital` ascending.
2. Create a max-heap `maxProfitHeap` ordered by profit descending (in Java, a `PriorityQueue<Integer>` with a reverse comparator, or store profits with `Collections.reverseOrder()`).
3. Initialize `ptr = 0` (pointer into the sorted-by-capital array) and current capital `curCapital = w`.
4. Repeat up to `k` times:
   - While `ptr < n` and `sortedProjects[ptr].capital <= curCapital`: push `sortedProjects[ptr].profit` into `maxProfitHeap`, increment `ptr`.
   - If `maxProfitHeap` is empty, break out of the loop early (no affordable projects remain).
   - Pop the top profit from `maxProfitHeap` and add it to `curCapital`.
5. Return `curCapital`.

---

## Java Solution

```java
class Solution {
    public int findMaximizedCapital(int k, int w, int[] profits, int[] capital) {
        int n = profits.length;

        // Pair (capital, profit) and sort ascending by capital requirement
        int[][] projects = new int[n][2];
        for (int i = 0; i < n; i++) {
            projects[i][0] = capital[i];
            projects[i][1] = profits[i];
        }
        Arrays.sort(projects, (a, b) -> Integer.compare(a[0], b[0]));

        // Max-heap keyed by profit: always lets us grab the best affordable project
        PriorityQueue<Integer> maxProfitHeap = new PriorityQueue<>(Collections.reverseOrder());

        long curCapital = w;   // use long defensively, though answer fits in int
        int ptr = 0;

        for (int i = 0; i < k; i++) {
            // Add every project that is now affordable with current capital
            while (ptr < n && projects[ptr][0] <= curCapital) {
                maxProfitHeap.offer(projects[ptr][1]);
                ptr++;
            }

            // No affordable project available -> cannot do more projects, stop early
            if (maxProfitHeap.isEmpty()) {
                break;
            }

            // Greedily take the highest-profit affordable project
            curCapital += maxProfitHeap.poll();
        }

        return (int) curCapital;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting projects by capital: O(n log n).
- Each project is pushed into the max-heap at most once: O(n log n) total for all heap insertions.
- At most `k` pops from the heap: O(k log n), but `k <= n` effectively bounds useful pops to `n`, so this term is also O(n log n) in the worst case.
- Overall: O(n log n) (the `k` loop itself runs at most `min(k, n)` useful iterations before the heap starves).

**Space Complexity:** O(n)
- The sorted `projects` array uses O(n) space.
- The max-heap can hold up to all `n` profits in the worst case: O(n).

---

## Additional Notes

- **Edge Cases:**
  - `w` is large enough to afford every project immediately: simply take the top `k` profits.
  - No project is ever affordable (`capital[0] > w`): return `w` unchanged.
  - `k` greater than `n`: effectively capped at doing all `n` projects (loop breaks early once heap is empty and pointer exhausted).
  - Projects with `capital[i] == 0`: affordable from the very start.
  - Duplicate capital or profit values: handled naturally by the heap/sort, no special casing needed.

- **Common Mistakes:**
  - Re-scanning the full project list at every one of the `k` steps instead of using a pointer + heap — this degrades to O(n*k), too slow for `n, k` up to `10^5`.
  - Using a min-heap instead of a max-heap for profits (should always pop the *highest* profit among affordable projects).
  - Forgetting to check "capital <= curCapital" using the *current* (possibly updated) capital — must re-check affordability after each profit is added, since capital changes over time.
  - Not breaking early when the max-heap is empty and no new projects can become affordable — could lead to an infinite or incorrect loop if not handled.

- **Visualization:**
  ```
  k = 2, w = 0, profits = [1,2,3], capital = [0,1,1]

  sorted by capital: [(0,1), (1,2), (1,3)]

  Step 1: curCapital=0
    push (0,1) since capital 0 <= 0 -> heap: [1]
    (1,2) and (1,3) not yet affordable (capital 1 > 0)
    pop max = 1 -> curCapital = 0 + 1 = 1

  Step 2: curCapital=1
    push (1,2) and (1,3), both capital 1 <= 1 -> heap: [2, 3]
    pop max = 3 -> curCapital = 1 + 3 = 4

  k=2 steps done -> return 4
  ```

- **Alternative Approaches:**
  - A TreeMap keyed by capital (mapping to a list/multiset of profits) combined with a separate max-heap works similarly but adds unnecessary complexity over the simple sort + pointer approach.
  - Brute force: at each of the `k` steps, linearly scan all `n` projects for the max-profit affordable one — O(n*k), too slow for large inputs but conceptually simpler.

- **Similar Problems:**
  - Minimum Number of Refueling Stops (same "sort by threshold + max-heap of unlocked options" greedy pattern)
  - Course Schedule III (same two-structure greedy pattern, but with a min-heap for "undo" instead of a max-heap for "select")
  - Task Scheduler

- **Follow-up:**
  - What if projects could be revisited or repeated? (Would need a different model entirely, since profits/capital are per-project one-time events here.)
  - What if there were a time limit per project instead of just a capital limit? (Would combine this greedy with scheduling constraints, likely needing DP or more advanced greedy/heap combination.)
