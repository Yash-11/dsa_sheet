# Job Sequencing Problem (Maximize Profit with Deadlines)

## Problem Description

Given a set of `n` jobs where each job `i` has a **deadline** `deadline[i]` and an associated **profit** `profit[i]`, and:
- Each job takes exactly **1 unit of time** to complete.
- Only **one job can be scheduled at a time**.
- A job earns its profit **only if it is completed by (on or before) its deadline**.
- A job can be scheduled at any time slot `1, 2, ..., deadline[i]` as long as that slot is free.

Find the **maximum total profit** achievable and the **number of jobs** done to achieve that profit, by scheduling a subset of jobs into available time slots.

**Constraints:**
- 1 <= n <= 10^5
- 1 <= deadline[i] <= n
- 1 <= profit[i] <= 5000
- Each job ID is unique; jobs are 1-indexed for output purposes in typical GfG statements

---

## Examples

### Example 1:
```
Input: Jobs = [(id=1, deadline=4, profit=20),
               (id=2, deadline=1, profit=10),
               (id=3, deadline=1, profit=40),
               (id=4, deadline=1, profit=30)]
Output: Count = 2, Profit = 60
Explanation: Job 3 (profit 40) is scheduled at slot 1 (its only
option). Job 1 (profit 20) is scheduled at slot 4 (deadline 4).
Jobs 2 and 4 cannot fit because slot 1 is already taken by the
higher-profit Job 3. Total profit = 40 + 20 = 60, 2 jobs done.
```

### Example 2:
```
Input: Jobs = [(id=1, deadline=2, profit=100),
               (id=2, deadline=1, profit=19),
               (id=3, deadline=2, profit=27),
               (id=4, deadline=1, profit=25),
               (id=5, deadline=1, profit=15)]
Output: Count = 2, Profit = 127
Explanation: Sorted by profit descending: Job1(100,d2), Job3(27,d2),
Job4(25,d1), Job2(19,d1), Job5(15,d1).
Job1 -> slot 2 (latest available slot <= its deadline).
Job3 -> deadline 2, but slot 2 taken; try slot 1 -> free, take it.
Job4, Job2, Job5 all need slot 1 or 2, both now full -> skipped.
Total profit = 100 + 27 = 127, 2 jobs done.
```

### Example 3 (all deadlines are 1, edge case):
```
Input: Jobs = [(id=1, deadline=1, profit=5),
               (id=2, deadline=1, profit=10),
               (id=3, deadline=1, profit=3)]
Output: Count = 1, Profit = 10
Explanation: Only one time slot (slot 1) ever exists since every
deadline is 1, so only the single highest-profit job can ever be
scheduled, regardless of how many jobs there are.
```

---

## Approach/Intuition

The intuition is: to maximize total profit, we should **always try to include the highest-profit jobs first**, and for each job, schedule it **as late as possible** (but still on or before its deadline) so that earlier time slots remain open for other jobs that might have tighter deadlines.

**Key Insight (why greedy + "latest available slot" works):**
- **Greedy by profit:** If we must eventually drop some jobs due to slot conflicts, we always prefer to drop the lowest-profit ones. Sorting jobs by profit in descending order and greedily trying to place each one guarantees we never displace a higher-profit job in favor of a lower-profit one — an exchange argument shows that any optimal schedule can be reordered to match this greedy priority without decreasing total profit.
- **Schedule as late as possible:** For a chosen job with deadline `d`, we should occupy the **latest free slot `<= d`**, not the earliest. Occupying an early slot needlessly can block a *different, later-considered* job that has a smaller deadline and therefore fewer slot options. By taking the latest available slot, we keep maximum flexibility (all earlier slots) open for jobs with tighter deadlines that come later in the profit-sorted order.
- This combination — sort by profit descending, then greedily place each job in the latest free slot up to its deadline — is the classic **Job Sequencing** greedy, efficiently implemented using either a boolean `slot[]` array with backward search, or (for large `n`) a **Disjoint Set Union (Union-Find)** to jump directly to the next free slot.

---

## Algorithm Steps

1. Collect all jobs as `(id, deadline, profit)` tuples.
2. **Sort jobs by profit in descending order.**
3. Find `maxDeadline` = the maximum deadline among all jobs. Create a boolean array `slot[1..maxDeadline]`, all initialized to `false` (free).
4. Initialize `totalProfit = 0`, `jobCount = 0`.
5. For each job (in profit-descending order):
   - Search backward from `min(job.deadline, maxDeadline)` down to `1` for the first free slot.
   - If a free slot `t` is found:
     - Mark `slot[t] = true`.
     - Add `job.profit` to `totalProfit`, increment `jobCount`.
6. Return `jobCount` and `totalProfit` (and optionally the list of scheduled job IDs).

---

## Java Solution

```java
import java.util.Arrays;
import java.util.Comparator;

class Solution {
    // Helper class bundling a job's id, deadline, and profit.
    // Not a strict LeetCode signature since this is a GfG-style problem;
    // returns [countOfJobsDone, totalProfit] as commonly expected.
    static class Job {
        int id;
        int deadline;
        int profit;

        Job(int id, int deadline, int profit) {
            this.id = id;
            this.deadline = deadline;
            this.profit = profit;
        }
    }

    public int[] jobSequencing(int[] id, int[] deadline, int[] profit) {
        int n = id.length;
        Job[] jobs = new Job[n];
        int maxDeadline = 0;
        for (int i = 0; i < n; i++) {
            jobs[i] = new Job(id[i], deadline[i], profit[i]);
            maxDeadline = Math.max(maxDeadline, deadline[i]);
        }

        // Greedy choice 1: process highest-profit jobs first
        Arrays.sort(jobs, Comparator.comparingInt((Job j) -> j.profit).reversed());

        // slot[t] = true means time slot t (1-indexed) is occupied
        boolean[] slot = new boolean[maxDeadline + 1];

        int jobCount = 0;
        int totalProfit = 0;

        for (Job job : jobs) {
            // Greedy choice 2: place this job in the LATEST free slot <= its deadline
            for (int t = Math.min(job.deadline, maxDeadline); t >= 1; t--) {
                if (!slot[t]) {
                    slot[t] = true;
                    jobCount++;
                    totalProfit += job.profit;
                    break; // move on to the next job
                }
            }
        }

        return new int[]{jobCount, totalProfit};
    }
}
```

**Optimized Approach using Disjoint Set Union (for large n / many deadlines)**
```java
import java.util.Arrays;
import java.util.Comparator;

class Solution {
    static class Job {
        int id, deadline, profit;
        Job(int id, int deadline, int profit) {
            this.id = id; this.deadline = deadline; this.profit = profit;
        }
    }

    private int[] parent;

    // Find the latest free slot <= x using path compression (DSU)
    private int find(int x) {
        if (parent[x] == x) return x;
        return parent[x] = find(parent[x]);
    }

    public int[] jobSequencing(int[] id, int[] deadline, int[] profit) {
        int n = id.length;
        Job[] jobs = new Job[n];
        int maxDeadline = 0;
        for (int i = 0; i < n; i++) {
            jobs[i] = new Job(id[i], deadline[i], profit[i]);
            maxDeadline = Math.max(maxDeadline, deadline[i]);
        }

        Arrays.sort(jobs, Comparator.comparingInt((Job j) -> j.profit).reversed());

        // parent[t] initially points to itself; parent[0] is a sentinel "no slot left"
        parent = new int[maxDeadline + 1];
        for (int t = 0; t <= maxDeadline; t++) parent[t] = t;

        int jobCount = 0;
        int totalProfit = 0;

        for (Job job : jobs) {
            int availableSlot = find(Math.min(job.deadline, maxDeadline));
            if (availableSlot > 0) {
                parent[availableSlot] = availableSlot - 1; // occupy it, link to previous slot
                jobCount++;
                totalProfit += job.profit;
            }
        }

        return new int[]{jobCount, totalProfit};
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- **Boolean array approach:** O(n log n + n * d) where `d` is the max deadline — sorting is `O(n log n)`, and in the worst case each job scans backward through up to `d` slots, giving `O(n * d)` which can degrade to `O(n^2)` when `d ≈ n`.
- **DSU approach:** O(n log n + n * α(n)) where `α` is the inverse Ackermann function (effectively constant) — sorting dominates, and each `find` operation with path compression is nearly `O(1)` amortized. This is the preferred approach for large `n`.

**Space Complexity:** O(n)
- The `Job[]` array and `slot[]`/`parent[]` arrays are each sized proportional to `n` (or `maxDeadline`, which is bounded by `n`).

---

## Additional Notes

- **Edge Cases:**
  - All jobs have the same deadline `d` → at most `d` jobs can ever be scheduled, regardless of `n`.
  - All deadlines equal to `1` → only the single highest-profit job can be scheduled.
  - `n = 1` → that one job is always scheduled if its deadline is `>= 1`.
  - Negative or zero profits are not expected per constraints, but if allowed, jobs with non-positive profit should simply never be worth scheduling.

- **Common Mistakes:**
  - Scheduling each job in the **earliest** free slot instead of the **latest** — this greedily "uses up" flexibility that a later (lower-profit but tighter-deadline) job might have needed, and can undercount total achievable jobs (though total profit still tends to work out due to profit-first ordering, job **count** and optimal packing can suffer).
  - Sorting jobs by deadline instead of profit — this optimizes for scheduling many jobs but does not maximize total profit, which is the actual objective.
  - Off-by-one errors treating deadlines as 0-indexed slots instead of 1-indexed time units.
  - Forgetting that `maxDeadline` might be less than `n` — the slot array should be sized by `maxDeadline`, not blindly by `n`.

- **Alternative Approaches:**
  - A **min-heap** approach: sort jobs by deadline ascending, and maintain a min-heap of profits of currently scheduled jobs; if a new job's deadline allows another slot, push it; otherwise, if its profit exceeds the heap's minimum, swap it in. This is an alternative greedy formulation that also achieves `O(n log n)`.

- **Similar Problems:**
  - Fractional Knapsack (also profit-per-unit greedy, but divisible items instead of discrete deadlines)
  - N Meetings in One Room (deadline-free version, maximize count instead of profit)
  - IPO (LeetCode) — greedy + heap for maximizing capital under project constraints

- **Follow-up:**
  - What if jobs could take more than 1 unit of time to complete? (This becomes a much harder scheduling problem, generally requiring DP or more advanced techniques — no longer straightforward greedy.)
  - What if you needed to output the actual sequence/order of jobs by time slot, not just the count and profit? (Track job IDs alongside slots in the `slot[]`/`parent[]` structures.)
