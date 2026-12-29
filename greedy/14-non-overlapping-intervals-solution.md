# Non-overlapping Intervals

## Problem Description

Given an array of intervals `intervals` where `intervals[i] = [start_i, end_i]`, return the **minimum number of intervals you need to remove** so that the rest of the intervals are **non-overlapping**.

Intervals that only **touch** at a point (e.g., `[1,2]` and `[2,3]`) are considered **non-overlapping**.

**Constraints:**
- 1 <= intervals.length <= 10^5
- intervals[i].length == 2
- -5 * 10^4 <= start_i < end_i <= 5 * 10^4

---

## Examples

### Example 1:
```
Input: intervals = [[1,2],[2,3],[3,4],[1,3]]
Output: 1
Explanation: [1,3] overlaps with both [1,2] and [2,3] (it shares
range with each). Remove [1,3] and the rest — [1,2],[2,3],[3,4] —
are non-overlapping.
```

### Example 2:
```
Input: intervals = [[1,2],[1,2],[1,2]]
Output: 2
Explanation: All three intervals are identical and mutually
overlapping. You need to remove 2 of them, keeping just 1, to
make the remaining set non-overlapping.
```

### Example 3 (touching intervals, edge case):
```
Input: intervals = [[1,2],[2,3]]
Output: 0
Explanation: These intervals only touch at point 2 and do not
actually overlap, so no removal is needed.
```

---

## Approach/Intuition

This is the complement of the **Activity Selection / N Meetings in One Room** problem: instead of maximizing the number of intervals *kept* (non-overlapping), we want to minimize the number *removed*. These are directly related: `minimumRemovals = n - maximumNonOverlappingIntervalsKept`.

**Key Insight (why "sort by end time" greedy works):**
- The same exchange argument used in Activity Selection applies here: if we always greedily keep the interval that **finishes earliest** among the currently available ones, we preserve the maximum possible room for future intervals to also not overlap.
- **Exchange argument sketch:** Consider any optimal solution. Among the intervals in that solution overlapping in some region, we can always replace whichever one has a later end time with the one whose end time is earliest at each decision point without decreasing the total count kept — because a smaller end time can only make it easier (never harder) for the next interval to also be compatible. Repeating this substitution transforms *any* optimal solution into the greedy solution without changing its size, proving greedy's optimality.
- So: **sort intervals by their end time in ascending order.** Walk through them, greedily keeping any interval whose start is `>=` the end of the last **kept** interval; every interval that conflicts with the last kept one must be removed (and specifically, we conceptually "discard" the one with the later end time when two conflict, which is automatically the newly-considered one, since we always keep track of the earliest-ending interval seen so far).
- Count how many intervals get skipped (removed) — that count is the answer.

---

## Algorithm Steps

1. If `intervals.length <= 1`, return `0` (nothing to remove).
2. **Sort intervals by end time (`intervals[i][1]`) in ascending order.**
3. Initialize `removals = 0` and `lastEnd = intervals[0][1]` (end of the first, earliest-finishing interval — always kept).
4. For each subsequent interval `[start, end]` (from index 1 onward, in sorted order):
   - If `start < lastEnd`: this interval **overlaps** the last kept interval — it must be removed.
     - Increment `removals`.
     - (Do **not** update `lastEnd` — keep the earlier, more restrictive end time, since it gives more future flexibility.)
   - Else (`start >= lastEnd`): this interval does **not** overlap — keep it.
     - Update `lastEnd = end`.
5. Return `removals`.

---

## Java Solution

```java
import java.util.Arrays;
import java.util.Comparator;

class Solution {
    public int eraseOverlapIntervals(int[][] intervals) {
        int n = intervals.length;
        if (n <= 1) {
            return 0; // 0 or 1 interval is trivially non-overlapping
        }

        // Greedy choice: sort by end time ascending
        Arrays.sort(intervals, Comparator.comparingInt(interval -> interval[1]));

        int removals = 0;
        int lastEnd = intervals[0][1]; // end time of the first kept interval

        for (int i = 1; i < n; i++) {
            int start = intervals[i][0];
            int end = intervals[i][1];

            if (start < lastEnd) {
                // Overlaps with the last kept interval -> must remove this one
                // (we keep the earlier-ending interval since it's less restrictive)
                removals++;
            } else {
                // No overlap -> keep this interval, update the tracked end time
                lastEnd = end;
            }
        }

        return removals;
    }
}
```

**Alternative Framing: Compute Max Non-Overlapping Kept, Then Subtract**
```java
import java.util.Arrays;
import java.util.Comparator;

class Solution {
    // Equivalent approach: directly count the maximum number of intervals
    // that CAN be kept (same logic as Activity Selection), then subtract from n.
    public int eraseOverlapIntervals(int[][] intervals) {
        int n = intervals.length;
        if (n <= 1) return 0;

        Arrays.sort(intervals, Comparator.comparingInt(interval -> interval[1]));

        int kept = 1;
        int lastEnd = intervals[0][1];

        for (int i = 1; i < n; i++) {
            if (intervals[i][0] >= lastEnd) {
                kept++;
                lastEnd = intervals[i][1];
            }
        }

        return n - kept; // total minus what we could keep = minimum removals
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting the intervals by end time dominates: `O(n log n)`.
- The single linear pass to count overlaps/removals is `O(n)`.
- Total: `O(n log n)`.

**Space Complexity:** O(n) or O(log n)
- Java's `Arrays.sort` on an object/2D array uses a TimSort variant requiring `O(n)` auxiliary space in the worst case.
- Excluding sort's internal space, the algorithm itself only uses O(1) extra variables (`removals`, `lastEnd`).

---

## Additional Notes

- **Edge Cases:**
  - Single interval → `0` removals.
  - All intervals identical → `n - 1` removals (keep only one).
  - No intervals overlap at all → `0` removals.
  - Intervals that only touch at endpoints (e.g., `[1,2]` and `[2,3]`) → **not** considered overlapping, so no removal needed for touching pairs.

- **Common Mistakes:**
  - Sorting by **start time** instead of **end time** — this is the most common error and can produce a suboptimal (too large) removal count.
  - Using `<=` instead of `<` when checking `start < lastEnd` for overlap — since touching intervals (`start == lastEnd`) are explicitly allowed and should NOT count as overlapping.
  - Updating `lastEnd` even when an interval is removed (overlapping) — this is wrong; you must keep the smaller/earlier `lastEnd` from the previously kept interval, since it offers strictly more flexibility for future intervals.
  - Trying to greedily sort by interval length (shortest first) — this fails; the classic counterexample is a short interval that sits in the "middle" and blocks two other longer non-overlapping intervals, similar to Activity Selection.

- **Alternative Approaches:**
  - Computing the maximum number of non-overlapping intervals that can be **kept** (identical to N Meetings in One Room / Activity Selection) and subtracting from `n`, as shown in the second Java solution — conceptually identical, just framed as "maximize kept" instead of "minimize removed."

- **Similar Problems:**
  - N Meetings in One Room (Activity Selection) — the "maximize kept" mirror of this problem
  - Minimum Number of Arrows to Burst Balloons (LeetCode 452) — nearly identical greedy, with touching intervals treated as overlapping instead
  - Merge Intervals (LeetCode 56)
  - Meeting Rooms II / Minimum Number of Platforms

- **Follow-up:**
  - What if touching intervals *were* considered overlapping (as in the Burst Balloons problem)? (Just change the comparison from `start < lastEnd` to `start <= lastEnd`.)
  - What if you needed to output the actual list of intervals removed, not just the count? (Track indices of skipped intervals during the pass.)
