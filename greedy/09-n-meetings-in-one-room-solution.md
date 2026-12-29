# N Meetings in One Room (Activity Selection)

## Problem Description

There is one meeting room. You are given `n` meetings, each with a **start time** and a **finish time**, represented by arrays `start[]` and `end[]`. A meeting `i` occupies the room during the half-open interval `[start[i], end[i]]` — a meeting that finishes at time `t` frees the room at time `t`, so another meeting can start at time `t` in the same room (finish and start can be equal, they do not conflict).

Find the **maximum number of meetings** that can be performed in that single meeting room, given that only one meeting can be held in the room at any given time.

**Constraints:**
- 1 <= n <= 10^5
- 0 <= start[i] < end[i] <= 10^5
- Two meetings `i` and `j` conflict if their intervals overlap, i.e., `start[i] < end[j]` and `start[j] < end[i]` (a meeting ending exactly when another starts is **not** a conflict).

---

## Examples

### Example 1:
```
Input: start = [1, 3, 0, 5, 8, 5], end = [2, 4, 6, 7, 9, 9]
Output: 4
Explanation: Meetings (as [start, end], 1-indexed positions):
  1:[1,2] 2:[3,4] 3:[0,6] 4:[5,7] 5:[8,9] 6:[5,9]
A valid selection maximizing count is meetings 1, 2, 4, 5
-> [1,2], [3,4], [5,7], [8,9] — 4 non-overlapping meetings.
```

### Example 2:
```
Input: start = [10, 12, 20], end = [20, 25, 30]
Output: 1
Explanation: All three meetings overlap with each other in some way
([10,20] overlaps [12,25], and [12,25] overlaps [20,30]), so at
most one meeting can be held. Picking [10,20] (or any single one)
gives the maximum count of 1.
```

### Example 3 (touching intervals, edge case):
```
Input: start = [1, 2, 3], end = [2, 3, 4]
Output: 3
Explanation: [1,2], [2,3], [3,4] — each meeting starts exactly when
the previous one ends, so the room is free in time and none of them
conflict. All 3 can be scheduled.
```

---

## Approach/Intuition

This is the classic **Activity Selection Problem**. The intuitive but wrong idea is to greedily pick the meeting with the **shortest duration** first — this can fail because a short meeting positioned awkwardly can block two longer, non-overlapping meetings.

**Key Insight (why "earliest finish time" greedy works):**
- If we always pick the **available meeting that finishes earliest**, we leave the maximum possible remaining time on the table for future meetings.
- **Exchange argument proof sketch:** Suppose an optimal solution `OPT` does not pick the meeting `m` with the globally earliest finish time as its first meeting, but instead picks some other meeting `m'` first (which finishes later than `m`). Since `m` finishes no later than `m'`, replacing `m'` with `m` in `OPT` cannot cause any conflict with the meetings that come after `m'` in `OPT` (because `m` frees the room at least as early). So we get another optimal solution that does start with `m`. By induction, this greedy exchange can be repeated for every subsequent choice, proving the earliest-finish-time greedy is optimal.
- Sorting by finish time and greedily picking any meeting whose start time is `>=` the finish time of the last selected meeting is therefore guaranteed to produce the maximum count.

---

## Algorithm Steps

1. Pair up each meeting's `(start, end)` (optionally keep original index if the actual meeting order/labels are needed in the output).
2. **Sort all meetings by their finish time (end) in ascending order.**
3. Initialize `count = 1` (select the first meeting, i.e., the one with the earliest finish time) and `lastEnd = end` of that first meeting.
4. Iterate through the remaining sorted meetings:
   - If the current meeting's `start >= lastEnd`, select it: increment `count`, and update `lastEnd` to this meeting's `end`.
   - Otherwise, skip this meeting (it conflicts with the last selected one).
5. Return `count` — the maximum number of meetings that can be held.

---

## Java Solution

```java
import java.util.Arrays;
import java.util.Comparator;

class Solution {
    // Helper class to keep (start, end) pairs together while sorting.
    // GfG's exact signature works with parallel start[]/end[] arrays,
    // so we bundle them here for a clean single sort by finish time.
    static class Meeting {
        int start;
        int end;

        Meeting(int start, int end) {
            this.start = start;
            this.end = end;
        }
    }

    public int maxMeetings(int[] start, int[] end) {
        int n = start.length;
        Meeting[] meetings = new Meeting[n];
        for (int i = 0; i < n; i++) {
            meetings[i] = new Meeting(start[i], end[i]);
        }

        // Greedy choice: sort by finish time ascending
        Arrays.sort(meetings, Comparator.comparingInt(m -> m.end));

        int count = 1;                     // first meeting (earliest finish) is always taken
        int lastEnd = meetings[0].end;

        for (int i = 1; i < n; i++) {
            // Room is free again once lastEnd is reached, so start == lastEnd is allowed
            if (meetings[i].start >= lastEnd) {
                count++;
                lastEnd = meetings[i].end;
            }
        }

        return count;
    }
}
```

**Variant: Returning the actual list of selected meeting indices**
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Comparator;
import java.util.List;

class Solution {
    static class Meeting {
        int index; // 1-based original position, often required by GfG variants
        int start;
        int end;

        Meeting(int index, int start, int end) {
            this.index = index;
            this.start = start;
            this.end = end;
        }
    }

    public List<Integer> maxMeetingsIndices(int[] start, int[] end) {
        int n = start.length;
        Meeting[] meetings = new Meeting[n];
        for (int i = 0; i < n; i++) {
            meetings[i] = new Meeting(i + 1, start[i], end[i]);
        }

        Arrays.sort(meetings, Comparator.comparingInt(m -> m.end));

        List<Integer> selected = new ArrayList<>();
        selected.add(meetings[0].index);
        int lastEnd = meetings[0].end;

        for (int i = 1; i < n; i++) {
            if (meetings[i].start >= lastEnd) {
                selected.add(meetings[i].index);
                lastEnd = meetings[i].end;
            }
        }

        return selected; // Note: not necessarily in original input order
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting the `n` meetings by finish time dominates the cost: `O(n log n)`.
- The single linear scan to select meetings is `O(n)`.
- Total: `O(n log n)`.

**Space Complexity:** O(n)
- The `Meeting[]` array holds `n` objects.
- Sorting an object array in Java uses `O(n)` auxiliary space (TimSort / merge sort for objects).

---

## Additional Notes

- **Edge Cases:**
  - Single meeting → answer is always `1`.
  - All meetings identical `[s, e]` → answer is `1` (all conflict).
  - All meetings back-to-back and touching (`end[i] == start[i+1]`) → all can be scheduled.
  - Meetings already sorted by finish time → algorithm still works correctly (sorting is idempotent).

- **Common Mistakes:**
  - Sorting by **start time** instead of **finish time** — this is the classic wrong greedy that can produce suboptimal counts.
  - Sorting by **duration** (shortest job first) — also a common wrong greedy; a short meeting can still block two longer, non-conflicting ones.
  - Using strict `>` instead of `>=` when comparing `start` against `lastEnd` — since a meeting ending at `t` frees the room at `t`, a meeting starting exactly at `t` is valid and should be counted.

- **Alternative Approaches:**
  - This problem is a special case of **Weighted Interval Scheduling** where every meeting has equal weight (1). With unequal weights/profits, a DP approach (binary search + DP) is needed instead of pure greedy — see the Job Sequencing / IPO family of problems.

- **Similar Problems:**
  - Non-overlapping Intervals (LeetCode 435) — the complement of this problem (minimize removals instead of maximize kept meetings)
  - Minimum Number of Platforms
  - Merge Intervals
  - Minimum Number of Arrows to Burst Balloons

- **Follow-up:**
  - What if you also needed the actual list of chosen meetings, not just the count? (Shown in the second Java solution above.)
  - What if meetings had weights/profits and you wanted to maximize total profit instead of count? (This becomes Weighted Job Scheduling, solved with DP + binary search, not pure greedy.)
