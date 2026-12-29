# Brick Wall

## Problem Description

There is a rectangular brick wall in front of you with `n` rows of bricks. The `ith` row has some number of bricks each of the same height (unit height) but they can be of different widths. The total width of each row is the same.

Draw a vertical line from the top to the bottom and cross the least bricks. If your line goes through the edge of a brick, then the brick is not considered as crossed. You cannot draw a line just along one of the two vertical edges of the wall, in which case the line will obviously cross no bricks.

Given the 2D array `wall` that contains the information about the wall, return the minimum number of crossed bricks after drawing such a vertical line.

**Constraints:**
- `n == wall.length`
- `1 <= n <= 10^4`
- `1 <= wall[i].length <= 10^4`
- `1 <= sum(wall[i].length) <= 2 * 10^4`
- `sum(wall[i]) is the same for each row i`
- `1 <= wall[i][j] <= 2^31 - 1`

---

## Examples

### Example 1:
```
Input: wall = [[1,2,2,1],[3,1,2],[1,3,2],[2,4],[3,1,2],[1,3,1,1]]
Output: 2
Explanation: Row widths sum to 6 for every row. The gaps (cumulative widths, excluding
the final edge at 6) per row are:
Row 0: [1,3,5]
Row 1: [3,4]
Row 2: [1,4]
Row 3: [2]
Row 4: [3,4]
Row 5: [1,4,5]
The value 4 appears in rows 1, 2, 4, 5 -> 4 gaps at position 4.
Drawing a line at width 4 crosses only the 2 rows that do NOT have a gap there
(row 0 and row 3), so the minimum crossed bricks is 6 - 4 = 2.
```

### Example 2:
```
Input: wall = [[1],[1],[1]]
Output: 3
Explanation: Every row is a single brick spanning the full width, so there are no
internal gaps at all. Any vertical line must cross every one of the 3 bricks.
```

### Example 3:
```
Input: wall = [[1,5],[1,2,3],[1,4]]
Output: 0
Explanation: Row widths sum to 6. Cumulative gaps (excluding the final edge):
Row 0: [1]
Row 1: [1,3]
Row 2: [1]
Position 1 has a gap in all 3 rows, so a line drawn at width 1 crosses 0 bricks --
it passes cleanly through an existing gap in every single row.
```

---

## Approach/Intuition

The key reframing of this problem: **maximize the number of rows we can pass *through* (i.e., through an existing gap between two bricks) rather than minimize the number of bricks we cross.** Since every row has the same total width and a vertical line crosses exactly `n` rows total, `bricks_crossed = n - (rows_with_a_gap_at_this_x_position)`. So minimizing crossed bricks is equivalent to finding the vertical position (other than the two outer edges) where the **most rows happen to have a brick boundary (a "gap")**.

**Why hashing?** For each row, compute the running (cumulative) sum of brick widths from left to right — these are the x-coordinates of every internal edge in that row (excluding the final cumulative sum, which is just the wall's total width / the right edge, since a line there wouldn't cross any bricks but is disallowed as it's the wall's own edge). Use a `HashMap<Integer, Integer>` to count, across all rows, how many times each edge position occurs. The position with the **highest count** is where we should draw our line — it passes through the most existing gaps, crossing the fewest bricks.

**Why exclude the last cumulative sum per row?** The last cumulative sum in any row always equals the wall's total width, i.e., the right-hand edge of the wall. A line drawn there is "along one of the two vertical edges," which the problem explicitly disallows (it also isn't a meaningful "gap" — it's outside the bricks entirely).

**Final answer:** `n - max(gapCounts.values())`, or simply `n` if the wall has no internal gaps at all (e.g., every row is one single brick, so the hashmap stays empty and there's nowhere to draw a line without crossing every brick).

---

## Algorithm Steps

1. Initialize a `HashMap<Integer, Integer>` called `gapCount` to record how many rows have an edge at each cumulative width position.
2. Initialize `maxGap = 0` to track the highest count found for any single position.
3. For each row in `wall`:
   - Initialize a running sum `width = 0`.
   - Iterate over all bricks **except the last one** in the row (the last brick's right edge is the wall's outer edge, which must be excluded):
     - Add the current brick's width to `width`.
     - Increment `gapCount.get(width)` by 1 (default 0 if not present).
     - Update `maxGap = max(maxGap, gapCount.get(width))`.
4. Return `wall.length - maxGap` (the number of rows total minus the most rows sharing a common gap).

---

## Java Solution

```java
class Solution {
    public int leastBricks(List<List<Integer>> wall) {
        // Maps a cumulative x-position (edge/gap) -> number of rows that have
        // a brick boundary at that exact position
        Map<Integer, Integer> gapCount = new HashMap<>();
        int maxGap = 0; // the highest number of rows sharing a common gap position

        for (List<Integer> row : wall) {
            int width = 0;
            // Skip the last brick: its right edge is the wall's outer edge,
            // and a line drawn there crosses nothing but is disallowed.
            for (int i = 0; i < row.size() - 1; i++) {
                width += row.get(i);

                // Record that this row has a gap at position `width`
                int count = gapCount.getOrDefault(width, 0) + 1;
                gapCount.put(width, count);

                maxGap = Math.max(maxGap, count);
            }
        }

        // Rows not passing through the best gap position are the rows we must cross
        return wall.size() - maxGap;
    }
}
```

**Alternative: Using an Array for Explicit Iteration Clarity**
```java
class Solution {
    public int leastBricks(List<List<Integer>> wall) {
        Map<Integer, Integer> gapCount = new HashMap<>();
        int maxGap = 0;

        for (List<Integer> row : wall) {
            int width = 0;
            int n = row.size();
            for (int i = 0; i < n; i++) {
                width += row.get(i);
                // Only count internal gaps: skip the wall's own right edge
                if (i == n - 1) {
                    break;
                }
                gapCount.merge(width, 1, Integer::sum); // increment or initialize to 1
                maxGap = Math.max(maxGap, gapCount.get(width));
            }
        }

        return wall.size() - maxGap;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(N)
- Where `N` is the total number of bricks across the entire wall (`sum of wall[i].length` for all rows), since we visit each brick exactly once to compute cumulative sums and update the hashmap. Each hashmap operation is O(1) on average.

**Space Complexity:** O(N)
- In the worst case, every brick boundary is at a unique position, so the hashmap can hold up to `N` distinct keys (one entry per internal edge across all rows).

---

## Additional Notes

- **Edge Cases:**
  - A wall with a single row — the answer is simply the number of internal gaps skipped equals `n - maxGap` where `n = 1`, so the answer is always `0` (a line can always be drawn through some gap in the single row, or if the row is one brick, crosses that one brick).
  - Every row is a single brick spanning the entire width (no internal edges anywhere) — `gapCount` stays empty, `maxGap` stays `0`, and the answer correctly evaluates to `wall.size()` (must cross every brick).
  - All rows perfectly aligned at the same internal positions — `maxGap` equals `wall.size()`, giving an answer of `0`.

- **Common Mistakes:**
  - Forgetting to exclude the last brick's cumulative sum in each row, which would incorrectly let the algorithm "find" a gap at the wall's own outer edge and report an artificially better (or wrong) answer.
  - Confusing "maximize gap count" with "minimize crossed bricks" and returning `maxGap` directly instead of `wall.size() - maxGap`.
  - Iterating with `i <= row.size() - 1` (i.e., including the last brick) by an off-by-one error.
  - Assuming the hashmap key should be the brick's *width* rather than its *cumulative position* — the whole point is aligning edges across rows by absolute x-coordinate, not by individual brick sizes.

- **Alternative Approaches:**
  - **Sorting-based:** Collect all `(row, cumulative position)` gap pairs, sort by position, and scan for the position with the most occurrences. This works but is strictly worse than hashing (O(N log N) vs O(N)) since we don't need order, only frequency.
  - **Prefix sum array (if widths were small/bounded):** If the total wall width were small, a fixed-size counting array indexed by position could replace the hashmap, but widths can be as large as `2^31 - 1`, making direct array indexing infeasible — HashMap is the appropriate general-purpose tool here.

- **Similar Problems:**
  - Maximum Size Subarray Sum Equals K (prefix-sum + hashmap pattern)
  - Contiguous Array
  - Continuous Subarray Sum

- **Follow-up:**
  - What if the wall could have gaps precisely aligned at more than one equally-good position — does the algorithm need to return all of them? (Not required here; any position achieving `maxGap` is equally valid since we only need the *count*.)
  - How would you adapt this if the line could be diagonal rather than strictly vertical?
