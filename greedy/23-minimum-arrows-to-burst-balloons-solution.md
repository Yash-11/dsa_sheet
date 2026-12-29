# Minimum Number of Arrows to Burst Balloons

## Problem Description

There are some spherical balloons taped onto a flat wall that represents the XY-plane. The balloons are represented as a 2D integer array `points` where `points[i] = [xstart, xend]` denotes a balloon whose **horizontal diameter** stretches between `xstart` and `xend`. You do not know the exact y-coordinates of the balloons.

Arrows can be shot up **directly vertically** (in the positive y-direction) from different points along the x-axis. A balloon with `xstart` and `xend` is **burst** by an arrow shot at `x` if `xstart <= x <= xend`. There is no limit to the number of arrows that can be shot. A shot arrow keeps traveling up infinitely, bursting any balloons in its path.

Given the array `points`, return the **minimum** number of arrows that must be shot to burst all balloons.

**Constraints:**
- 1 <= points.length <= 10^5
- points[i].length == 2
- -2^31 <= xstart < xend <= 2^31 - 1

---

## Examples

### Example 1:
```
Input: points = [[10,16],[2,8],[1,6],[7,12]]
Output: 2
Explanation: The balloons can be burst by 2 arrows:
- Shoot an arrow at x = 6, bursting the balloons [2,8] and [1,6].
- Shoot an arrow at x = 11, bursting the balloons [10,16] and [7,12].
```

### Example 2:
```
Input: points = [[1,2],[3,4],[5,6],[7,8]]
Output: 4
Explanation: One arrow needs to be shot for each balloon for a total of 4 arrows.
```

### Example 3:
```
Input: points = [[1,2],[2,3],[3,4],[4,5]]
Output: 2
Explanation: The balloons can be burst by 2 arrows:
- Shoot an arrow at x = 2, bursting the balloons [1,2] and [2,3].
- Shoot an arrow at x = 4, bursting the balloons [3,4] and [4,5].
(Touching intervals count as overlapping.)
```

---

## Approach/Intuition

**Greedy + Sorting by End Coordinate** solves this optimally.

**Key Insight:** This is essentially the classic "minimum number of points to stab all intervals" problem. If we sort balloons by their `xend`, then a greedy strategy of always shooting an arrow at the `xend` of the first unburst balloon is optimal.

**Why greedy works (exchange argument):**
- Sort all balloons by their ending x-coordinate (`xend`).
- Consider the balloon with the smallest `xend`, call it `B`. Any arrow that bursts `B` must be shot at some `x <= B.xend`. Among all valid positions to burst `B`, shooting exactly at `B.xend` is never worse than shooting anywhere to the left — because `x = B.xend` is the **rightmost** valid position for `B`, it maximizes the chance of also bursting other balloons that start before `B.xend` but extend further right.
- So, greedily shoot the first arrow at `B.xend`. This bursts every balloon whose interval contains `B.xend` (i.e., every balloon overlapping with `B`). Remove all those balloons and repeat on the rest.
- This greedy choice never increases the total arrow count compared to any optimal solution (a standard interval point-cover exchange argument), so repeating it for all balloons yields the true minimum.

**Strategy:**
1. Sort balloons by `xend` ascending.
2. Track the position of the last arrow shot (`arrowPos`), initialized to the `xend` of the first balloon (first arrow).
3. For each subsequent balloon, if its `xstart` is greater than `arrowPos`, it is not burst by the current arrow — shoot a new arrow at this balloon's `xend` and update `arrowPos`.
4. Otherwise, the balloon is already burst by the current arrow — skip it.

---

## Algorithm Steps

1. If `points` is empty, return `0`.
2. Sort `points` by the ending coordinate (`points[i][1]`) in ascending order.
3. Initialize `arrows = 1` and `arrowPos = points[0][1]` (shoot the first arrow at the end of the first balloon).
4. For each balloon `i` from `1` to `n - 1`:
   - If `points[i][0] > arrowPos` (this balloon starts after the current arrow's position, so it is not burst):
     - Shoot a new arrow: `arrows++`.
     - Update `arrowPos = points[i][1]`.
   - Else, this balloon is already burst by the current arrow — do nothing.
5. Return `arrows`.

---

## Java Solution

```java
class Solution {
    public int findMinArrowShots(int[][] points) {
        if (points.length == 0) {
            return 0;
        }

        // Sort balloons by their ending coordinate (ascending)
        // Use a comparator that avoids overflow with large coordinate values
        Arrays.sort(points, (a, b) -> Long.compare(a[1], b[1]));

        int arrows = 1;
        long arrowPos = points[0][1];   // position of the current arrow (use long: coords up to 2^31-1)

        for (int i = 1; i < points.length; i++) {
            // If this balloon starts after the current arrow's position,
            // it is not popped by the current arrow -> need a new arrow
            if (points[i][0] > arrowPos) {
                arrows++;
                arrowPos = points[i][1];   // new arrow shot at this balloon's end
            }
            // else: balloon overlaps with current arrow position, already burst
        }

        return arrows;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting the `points` array by end coordinate takes O(n log n).
- The single linear scan afterward takes O(n).

**Space Complexity:** O(log n) to O(n)
- Depends on the sorting algorithm's internal auxiliary space (Java's `Arrays.sort` for objects/arrays uses TimSort, which can use up to O(n) auxiliary space).
- No additional data structures needed beyond sorting.

---

## Additional Notes

- **Edge Cases:**
  - Single balloon: needs exactly 1 arrow.
  - All balloons overlap at a common point: 1 arrow suffices.
  - No balloons overlap at all: `n` arrows needed.
  - Touching endpoints (`[1,2]` and `[2,3]`) count as bursting together — use `>` not `>=` in the comparison.
  - Very large coordinates (`+/-2^31`) can overflow `int` subtraction; use direct comparisons or `long` instead of subtracting to compare.

- **Common Mistakes:**
  - Sorting by `xstart` instead of `xend` — this does not produce the optimal greedy choice.
  - Using `points[i][0] >= arrowPos` instead of `>` — this would incorrectly treat touching balloons as needing separate arrows.
  - Integer overflow when comparing coordinates near `Integer.MAX_VALUE`/`MIN_VALUE`, e.g. writing `b[1] - a[1]` in a comparator.
  - Forgetting the empty-array edge case.

- **Visualization:**
  ```
  points sorted by end: [1,6], [2,8], [7,12], [10,16]

  Arrow 1 @ x=6:  bursts [1,6] and [2,8] (2 <= 6)
                  [7,12] starts at 7 > 6 -> not burst

  Arrow 2 @ x=12: bursts [7,12] and [10,16] (10 <= 12)

  Total arrows = 2
  ```

- **Alternative Approaches:**
  - This problem is mathematically equivalent to "Non-overlapping Intervals" (LeetCode 435) — instead of counting removals to eliminate overlaps, we count arrows to cover all intervals; both use the same end-sorted greedy idea.
  - Sorting by `xstart` and merging overlapping intervals also works if adapted carefully but is more error-prone than the end-sorted approach.

- **Similar Problems:**
  - Non-overlapping Intervals
  - Merge Intervals
  - Meeting Rooms II / Minimum Number of Platforms
  - Interval List Intersections

- **Follow-up:**
  - What if arrows had a limited horizontal range they could burst (not infinite vertically)? (Changes to a more general interval-covering problem, potentially requiring different data structures.)
