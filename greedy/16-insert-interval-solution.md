# Insert Interval

## Problem Description

You are given an array of non-overlapping intervals `intervals` where `intervals[i] = [start_i, end_i]` represent the start and the end of the `i`-th interval, and `intervals` is sorted in ascending order by `start_i`. You are also given an interval `newInterval = [start, end]`.

Insert `newInterval` into `intervals` such that `intervals` is still sorted in ascending order by `start_i` and `intervals` still does not have two intervals that overlap. Merge overlapping intervals if necessary. Return `intervals` after the insertion.

**Note:** You don't need to modify `intervals` in-place. You can make a new array and return it.

**Constraints:**
- 0 <= intervals.length <= 10^4
- intervals[i].length == 2
- 0 <= start_i <= end_i <= 10^5
- `intervals` is sorted in ascending order by `start_i`
- newInterval.length == 2
- 0 <= start <= end <= 10^5

---

## Examples

### Example 1:
```
Input: intervals = [[1,3],[6,9]], newInterval = [2,5]
Output: [[1,5],[6,9]]
Explanation: [2,5] overlaps [1,3], merging into [1,5]. [6,9] stays separate.
```

### Example 2:
```
Input: intervals = [[1,2],[3,5],[6,7],[8,10],[12,16]], newInterval = [4,8]
Output: [[1,2],[3,10],[12,16]]
Explanation: [4,8] overlaps with [3,5],[6,7],[8,10], merging them all into [3,10].
```

### Example 3:
```
Input: intervals = [], newInterval = [5,7]
Output: [[5,7]]
Explanation: With no existing intervals, the new interval is simply added.
```

---

## Approach/Intuition

**Key Insight:** Because `intervals` is already sorted and non-overlapping, we don't need to re-sort anything. We can classify every existing interval into exactly one of three groups relative to `newInterval`:

1. **Entirely before** `newInterval` (its `end < newInterval.start`) — no overlap, copy it as-is.
2. **Overlapping** `newInterval` (its `start <= newInterval.end` AND its `end >= newInterval.start`) — merge it into `newInterval` by expanding `newInterval`'s bounds.
3. **Entirely after** `newInterval` (its `start > newInterval.end`) — no overlap, copy it as-is.

**Greedy Strategy:** Since the input is sorted, group 1 intervals always come first, then a contiguous block of group 2 (overlapping) intervals, then group 3. We can process left to right in a single linear scan:
- Add all intervals that end before `newInterval` starts.
- Greedily absorb every interval that overlaps `newInterval` by expanding `newInterval`'s start to the min and end to the max — this is safe because merging is associative and order-independent once we know they all overlap the growing interval.
- Add the (possibly expanded) `newInterval`.
- Add all remaining intervals that start after `newInterval` ends.

This avoids any need to sort (O(n) total instead of O(n log n)) and is a direct, one-pass greedy merge.

---

## Algorithm Steps

1. Initialize an empty result list and an index `i = 0`.
2. **Phase 1 — Before:** While `i < n` and `intervals[i][1] < newInterval[0]`, add `intervals[i]` to result and increment `i`.
3. **Phase 2 — Merge overlapping:** While `i < n` and `intervals[i][0] <= newInterval[1]`, merge:
   - `newInterval[0] = min(newInterval[0], intervals[i][0])`
   - `newInterval[1] = max(newInterval[1], intervals[i][1])`
   - increment `i`
4. Add the (possibly merged/expanded) `newInterval` to the result.
5. **Phase 3 — After:** While `i < n`, add the remaining `intervals[i]` to result and increment `i`.
6. Return the result as a 2D array.

---

## Java Solution

```java
class Solution {
    public int[][] insert(int[][] intervals, int[] newInterval) {
        List<int[]> result = new ArrayList<>();
        int n = intervals.length;
        int i = 0;

        // Phase 1: Add all intervals ending strictly before newInterval starts
        while (i < n && intervals[i][1] < newInterval[0]) {
            result.add(intervals[i]);
            i++;
        }

        // Phase 2: Merge all intervals that overlap with newInterval
        // Overlap condition: intervals[i][0] <= newInterval[1]
        // (we already know intervals[i][1] >= newInterval[0] since phase 1 stopped)
        int mergedStart = newInterval[0];
        int mergedEnd = newInterval[1];
        while (i < n && intervals[i][0] <= mergedEnd) {
            mergedStart = Math.min(mergedStart, intervals[i][0]);
            mergedEnd = Math.max(mergedEnd, intervals[i][1]);
            i++;
        }
        result.add(new int[]{mergedStart, mergedEnd});

        // Phase 3: Add all remaining intervals that start after newInterval ends
        while (i < n) {
            result.add(intervals[i]);
            i++;
        }

        return result.toArray(new int[result.size()][]);
    }
}
```

**Alternative: reuse Merge Intervals by appending and re-sorting (simpler but slower)**
```java
class Solution {
    public int[][] insert(int[][] intervals, int[] newInterval) {
        int n = intervals.length;
        int[][] combined = new int[n + 1][];
        System.arraycopy(intervals, 0, combined, 0, n);
        combined[n] = newInterval;

        // Sort by start, then merge exactly like the Merge Intervals problem
        Arrays.sort(combined, (a, b) -> a[0] - b[0]);

        List<int[]> merged = new ArrayList<>();
        for (int[] interval : combined) {
            if (merged.isEmpty() || merged.get(merged.size() - 1)[1] < interval[0]) {
                merged.add(interval);
            } else {
                merged.get(merged.size() - 1)[1] =
                    Math.max(merged.get(merged.size() - 1)[1], interval[1]);
            }
        }
        return merged.toArray(new int[merged.size()][]);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- The main solution makes a single linear pass through `intervals` — each interval is visited exactly once across the three phases.
- The alternative (sort-based) solution is O(n log n) due to sorting.

**Space Complexity:** O(n)
- For the result list holding up to `n + 1` intervals (output space; not counting the returned array itself).

---

## Additional Notes

- **Edge Cases:**
  - Empty `intervals` array — result is just `[newInterval]`.
  - `newInterval` overlaps none of the existing intervals — inserted in its sorted position untouched.
  - `newInterval` overlaps all existing intervals — result is a single merged interval.
  - `newInterval` is a single point, e.g., `[5,5]` — still needs to be handled correctly by the same overlap logic.
  - `newInterval` extends beyond every existing interval, e.g., inserted at the very end or covering the entire range.

- **Common Mistakes:**
  - Using `<` instead of `<=` in the overlap check (`intervals[i][0] <= newInterval[1]`), which would fail to merge touching intervals.
  - Forgetting that after Phase 2 finishes, `newInterval`'s bounds may have changed — must add the **updated** interval, not the original parameter.
  - Trying to mutate `newInterval` directly instead of using local `mergedStart`/`mergedEnd` variables (works but is less explicit and can be error-prone if `newInterval` is reused elsewhere).
  - Re-sorting the whole array when it's already guaranteed sorted — wastes an O(log n) factor unnecessarily.

- **Alternative Approaches:**
  - Binary search to quickly find the insertion boundaries (start of overlap window and end of overlap window) before doing the merge — reduces to O(log n) for locating boundaries, though the merge/copy itself is still O(n) since intervals must be output.
  - Treat it as a specific case of general Merge Intervals (append + sort + merge), trading simplicity of code reuse for a worse O(n log n) time complexity.

- **Similar Problems:**
  - Merge Intervals
  - Non-overlapping Intervals
  - My Calendar I / II / III
  - Interval List Intersections

- **Follow-up:**
  - How would you handle a large number of successive insertions efficiently? Consider a balanced BST or interval tree to support O(log n) insert/merge per operation instead of O(n) per call.
