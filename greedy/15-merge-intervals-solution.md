# Merge Intervals

## Problem Description

Given an array of `intervals` where `intervals[i] = [start_i, end_i]`, merge all overlapping intervals, and return an array of the non-overlapping intervals that cover all the intervals in the input.

**Constraints:**
- 1 <= intervals.length <= 10^4
- intervals[i].length == 2
- 0 <= start_i <= end_i <= 10^4

---

## Examples

### Example 1:
```
Input: intervals = [[1,3],[2,6],[8,10],[15,18]]
Output: [[1,6],[8,10],[15,18]]
Explanation: Since intervals [1,3] and [2,6] overlap, merge them into [1,6].
```

### Example 2:
```
Input: intervals = [[1,4],[4,5]]
Output: [[1,5]]
Explanation: Intervals [1,4] and [4,5] are considered overlapping because they touch at 4.
```

### Example 3:
```
Input: intervals = [[1,4],[0,4]]
Output: [[0,4]]
Explanation: After sorting by start, [0,4] comes first, and [1,4] is fully contained within it.
```

---

## Approach/Intuition

**Key Insight:** Two intervals can only possibly overlap if they are next to each other once the array is sorted by start time. If we sort the intervals by their start value, any interval that overlaps with the "current" merged interval must appear immediately after it in this sorted order (its start is less than or equal to the current merged interval's end).

**Greedy Strategy:**
1. Sort all intervals by their starting point.
2. Walk through the sorted intervals, keeping track of a "current" merged interval.
3. For each new interval, greedily decide: does it overlap with the current merged interval?
   - If `newInterval.start <= current.end`, they overlap — extend `current.end` to `max(current.end, newInterval.end)`.
   - Otherwise, the current merged interval is finalized (no future interval can ever merge with it again, because starts only increase), so push it to the result and start a new "current" interval.

**Why greedy works (exchange argument):** After sorting by start, once we move past an interval without merging it, no interval that appears later (with an even larger start) can ever overlap with it, since overlap requires `start <= end` of something already finalized, and starts are non-decreasing. This means the locally greedy choice of "merge if possible, otherwise close out and move on" is also globally optimal — we never need to revisit a decision.

---

## Algorithm Steps

1. If `intervals` has 0 or 1 elements, return it as-is.
2. Sort `intervals` in ascending order by the start value (`intervals[i][0]`).
3. Initialize a result list and add the first interval as the current merged interval.
4. Iterate over the remaining intervals:
   - Let `last` be the last interval added to the result.
   - If the current interval's start `<= last[1]` (its end), merge: set `last[1] = max(last[1], interval[1])`.
   - Otherwise, add the current interval to the result as a new, separate interval.
5. Convert the result list back into a 2D array and return it.

---

## Java Solution

```java
class Solution {
    public int[][] merge(int[][] intervals) {
        if (intervals == null || intervals.length <= 1) {
            return intervals;
        }

        // Step 1: Sort intervals by start time
        Arrays.sort(intervals, (a, b) -> Integer.compare(a[0], b[0]));

        List<int[]> merged = new ArrayList<>();
        // Seed with the first interval
        merged.add(intervals[0]);

        for (int i = 1; i < intervals.length; i++) {
            int[] current = intervals[i];
            int[] lastMerged = merged.get(merged.size() - 1);

            if (current[0] <= lastMerged[1]) {
                // Overlaps with the last merged interval -> extend its end
                lastMerged[1] = Math.max(lastMerged[1], current[1]);
            } else {
                // No overlap -> this interval starts a new merged group
                merged.add(current);
            }
        }

        return merged.toArray(new int[merged.size()][]);
    }
}
```

**Alternative: building a brand-new array instead of mutating in place**
```java
class Solution {
    public int[][] merge(int[][] intervals) {
        Arrays.sort(intervals, (a, b) -> a[0] - b[0]);

        List<int[]> result = new ArrayList<>();
        int start = intervals[0][0];
        int end = intervals[0][1];

        for (int i = 1; i < intervals.length; i++) {
            if (intervals[i][0] <= end) {
                // Overlap: extend the running interval
                end = Math.max(end, intervals[i][1]);
            } else {
                // Gap found: close out the running interval
                result.add(new int[]{start, end});
                start = intervals[i][0];
                end = intervals[i][1];
            }
        }
        // Add the final running interval
        result.add(new int[]{start, end});

        return result.toArray(new int[result.size()][]);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting the intervals dominates the cost at O(n log n).
- The single pass merging intervals afterward is O(n).

**Space Complexity:** O(n)
- O(n) for the result list (or the sort's auxiliary array, depending on JDK sort implementation).
- Sorting `int[][]` uses a comparator-based sort (TimSort), which needs O(n) extra space.

---

## Additional Notes

- **Edge Cases:**
  - Single interval: return it unchanged.
  - Fully overlapping intervals, e.g., `[[1,10],[2,3]]` → `[[1,10]]`.
  - Touching intervals, e.g., `[1,4]` and `[4,5]` — must be treated as overlapping (`<=`, not `<`).
  - Already sorted, non-overlapping intervals — result equals input.
  - Intervals given in random order — sorting handles this automatically.

- **Common Mistakes:**
  - Using `<` instead of `<=` when checking overlap, which misses touching intervals like `[1,4]` and `[4,5]`.
  - Forgetting to sort first — the merging logic only works because starts are non-decreasing.
  - Comparing only against the immediately previous input interval instead of the last **merged** interval (a later interval might need to merge with a group formed several steps earlier).
  - Off-by-one errors when deciding whether intervals are "adjacent" vs. "overlapping".

- **Alternative Approaches:**
  - Using a sweep-line with +1/-1 events at start/end points and tracking active interval count (useful for counting overlaps but overkill for simple merging).
  - Union-Find, treating overlapping intervals as connected components (more complex, unnecessary here).

- **Similar Problems:**
  - Insert Interval
  - Non-overlapping Intervals
  - Meeting Rooms / Meeting Rooms II
  - Interval List Intersections

- **Follow-up:**
  - What if intervals are streamed one at a time (can't sort upfront)? Consider a balanced BST/TreeMap keyed by start time.
  - What if you need to support frequent insertions after the initial merge? A self-balancing interval tree becomes useful.
