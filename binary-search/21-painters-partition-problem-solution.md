# Painter's Partition Problem

## Problem Description

Given an array `boards` where `boards[i]` represents the length of the `i`-th board, and an integer `k` representing the number of painters, assign contiguous boards to painters such that:
- Each painter paints a contiguous set of boards.
- Each unit length takes 1 unit of time to paint.
- Painters work simultaneously.

Minimize the **maximum time** taken by any painter to finish their assigned boards, and return this minimized time.

**Constraints:**
- 1 <= boards.length <= 10^5
- 1 <= boards[i] <= 10^9
- 1 <= k <= boards.length

---

## Examples

### Example 1:
```
Input: boards = [10,20,30,40], k = 2
Output: 60
Explanation: Split as [10,20,30] (60 units) and [40] (40 units); max time is 60, minimized.
```

### Example 2:
```
Input: boards = [10,10,10,10], k = 2
Output: 20
```

---

## Approach/Intuition

This problem is mathematically identical to "Allocate Minimum Number of Pages" and "Split Array Largest Sum" — boards ↔ pages/array elements, painters ↔ students/subarrays, and painting time ↔ page count/sum.

- The minimum possible time is `max(boards)` (some painter must handle the longest single board), and the maximum possible time is `sum(boards)` (one painter does everything).
- Binary search on the answer: for a candidate time `T`, check if boards can be partitioned among `k` painters such that no painter's total exceeds `T` — a greedy feasibility check identical in structure to the ship-capacity / book-allocation problems.

**Key Insight:** Once you recognize the "minimize the maximum load across k groups of contiguous elements" pattern, this problem, book allocation, ship capacity, and split-array-largest-sum all reduce to the exact same binary-search-on-answer template.

---

## Algorithm Steps

1. Set `low = max(boards)`, `high = sum(boards)`.
2. While `low < high`:
   - `mid = low + (high - low) / 2`.
   - If `paintersNeeded(boards, mid) <= k`, `high = mid` (try a smaller time).
   - Else, `low = mid + 1`.
3. Return `low`.

`paintersNeeded(boards, maxTime)`:
1. `painters = 1`, `currentSum = 0`.
2. For each board: if `currentSum + boards[i] > maxTime`, increment `painters` and reset `currentSum = 0`; add `boards[i]` to `currentSum`.
3. Return `painters`.

---

## Java Solution

```java
class Solution {
    public long paintersPartition(int[] boards, int k) {
        long low = 0, high = 0;
        for (int board : boards) {
            low = Math.max(low, board); // must accommodate the longest single board
            high += board;              // upper bound: one painter does everything
        }

        while (low < high) {
            long mid = low + (high - low) / 2;

            if (paintersNeeded(boards, mid) <= k) {
                high = mid; // this time works, try smaller
            } else {
                low = mid + 1;
            }
        }

        return low;
    }

    private int paintersNeeded(int[] boards, long maxTime) {
        int painters = 1;
        long currentSum = 0;

        for (int board : boards) {
            if (currentSum + board > maxTime) {
                painters++;
                currentSum = 0;
            }
            currentSum += board;
        }

        return painters;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log(sum(boards) - max(boards)))
- Binary search over the time range, with an O(n) feasibility check per candidate.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - `k == 1` → one painter does all boards, answer is `sum(boards)`.
  - `k == boards.length` → each painter handles one board, answer is `max(boards)`.
  - Board lengths up to `10^9` with up to `10^5` boards → use `long` for sums to avoid overflow.

- **Common Mistakes:**
  - Using `int` for the running sum, which can overflow given boards up to `10^9` with up to `10^5` of them (sum can reach ~10^14).
  - Not recognizing this as the same pattern as book allocation, leading to redundant re-derivation.

- **Alternative Approaches:**
  - Dynamic Programming with prefix sums: `dp[i][j]` = minimum max time for first `i` boards and `j` painters — O(n² * k), correct but much slower than binary search.
