# Jump Game II

## Problem Description

You are given a **0-indexed** array of integers `nums` of length `n`. You are initially positioned at index `0`.

Each element `nums[i]` represents the maximum length of a forward jump from index `i`. In other words, if you are at index `i`, you can jump to any index `(i + j)` where:
- `0 <= j <= nums[i]` and
- `i + j < n`

Return the **minimum number of jumps** to reach index `n - 1`. The test cases are generated such that you can always reach index `n - 1`.

**Constraints:**
- 1 <= nums.length <= 10^4
- 0 <= nums[i] <= 1000
- It's guaranteed that you can reach `nums[n - 1]`

---

## Examples

### Example 1:
```
Input: nums = [2,3,1,1,4]
Output: 2
Explanation: The minimum number of jumps to reach the last index is 2.
Jump 1 step from index 0 to 1, then 3 steps to the last index.
```

### Example 2:
```
Input: nums = [2,3,0,1,4]
Output: 2
Explanation: Jump 1 step from index 0 to index 1 (or index 2), then jump 3 steps
(or 2 steps) to reach the last index.
```

### Example 3:
```
Input: nums = [1]
Output: 0
Explanation: We are already at the last index, so no jumps are needed.
```

---

## Approach/Intuition

This is a **greedy BFS-style level-by-level** problem. We think of the array as being partitioned into "levels" reachable by 0 jumps, 1 jump, 2 jumps, and so on — similar to a breadth-first search on an implicit graph where each index `i` has edges to `i+1, i+2, ..., i+nums[i]`.

**Key Insight:** Instead of exploring every possible jump path, we track the boundary of the current "jump level" — the range of indices reachable using exactly `jumps` jumps so far. As we scan through the current level's indices, we compute the farthest index reachable with **one more jump**. Once we've scanned past the current level's boundary, we know we must increment our jump count and move the boundary to the farthest point discovered.

**Why greedy works (BFS layering):**
- This is equivalent to BFS on a graph where node `i` connects to nodes `i+1` through `i+nums[i]`, and we want the shortest path (minimum edges) from node `0` to node `n-1`.
- In BFS, all nodes reachable within `k` steps form a "level." The greedy technique here implicitly computes each BFS level's boundary by tracking `currentEnd` (the end of the current level, i.e., farthest reachable with `jumps` jumps) and `farthest` (the farthest reachable with `jumps + 1` jumps, updated as we scan through the current level).
- Because every index within the current level can be used to extend the reach for the next level, taking the *maximum* extension across the whole level greedily finds the true farthest boundary for level `jumps + 1` — matching exactly what BFS would compute, but in O(n) instead of needing an explicit queue.

**Strategy:**
1. Maintain `jumps` (jump count so far), `currentEnd` (farthest index reachable with the current number of jumps), and `farthest` (farthest index reachable with one additional jump, updated as we scan).
2. Scan through indices `0` to `n-2` (we don't need to jump *from* the last index).
3. At each index, update `farthest = max(farthest, i + nums[i])`.
4. When we reach `currentEnd` (finished exploring the current level), increment `jumps` and set `currentEnd = farthest` (move to the next level's boundary).

---

## Algorithm Steps

1. If `n <= 1`, return `0` (already at the destination).
2. Initialize `jumps = 0`, `currentEnd = 0`, `farthest = 0`.
3. For `i` from `0` to `n - 2`:
   - Update `farthest = max(farthest, i + nums[i])`.
   - If `i == currentEnd` (we've exhausted the current jump level):
     - Increment `jumps`.
     - Set `currentEnd = farthest`.
     - (Optional early exit: if `currentEnd >= n - 1`, break.)
4. Return `jumps`.

---

## Java Solution

```java
class Solution {
    public int jump(int[] nums) {
        int n = nums.length;
        if (n <= 1) {
            return 0; // already at the last index
        }

        int jumps = 0;       // number of jumps taken so far
        int currentEnd = 0;  // farthest index reachable with 'jumps' jumps (end of current level)
        int farthest = 0;    // farthest index reachable with 'jumps + 1' jumps (being computed)

        // We don't need to process the last index since we stop once we can reach it
        for (int i = 0; i < n - 1; i++) {
            // Extend the farthest reach possible from within the current level
            farthest = Math.max(farthest, i + nums[i]);

            // We've reached the boundary of the current jump level;
            // time to "commit" to a jump and move to the next level
            if (i == currentEnd) {
                jumps++;
                currentEnd = farthest;

                // Early exit: if we can already reach the last index, stop
                if (currentEnd >= n - 1) {
                    break;
                }
            }
        }

        return jumps;
    }
}
```

**Alternative: Explicit BFS Simulation**
```java
class Solution {
    public int jump(int[] nums) {
        int n = nums.length;
        if (n <= 1) return 0;

        int jumps = 0;
        int i = 0;

        while (i < n - 1) {
            if (i + nums[i] >= n - 1) {
                // Can reach the end directly from here
                return jumps + 1;
            }

            // Among reachable indices from i, pick the one that itself can jump the farthest
            int maxReach = -1;
            int nextIndex = i;
            for (int j = i + 1; j <= i + nums[i]; j++) {
                if (j + nums[j] > maxReach) {
                    maxReach = j + nums[j];
                    nextIndex = j;
                }
            }

            i = nextIndex;
            jumps++;
        }

        return jumps;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- The primary greedy level-tracking solution makes a single linear pass through `nums`.
- The alternative explicit simulation is O(n) amortized as well, though it can look like O(n^2) at first glance — each index is visited at most once across all inner loop iterations combined in the worst analysis, but a cleaner mental model is the primary solution above.

**Space Complexity:** O(1)
- Only a constant number of variables (`jumps`, `currentEnd`, `farthest`) are used.

---

## Additional Notes

- **Edge Cases:**
  - Single-element array → 0 jumps needed.
  - Two-element array `[k, x]` with `k >= 1` → always 1 jump.
  - Large jump values that let you reach the end from index 0 directly → 1 jump.
  - Array with a `0` in a "safe" position that doesn't block progress (already skippable by an earlier larger jump).

- **Common Mistakes:**
  - Confusing this with **Jump Game** (which only asks *whether* the end is reachable, using a simpler single-pointer greedy). Jump Game II needs the level-tracking approach because it must *count* jumps, not just determine reachability.
  - Iterating up to `n - 1` (inclusive) instead of `n - 2`, which can cause an unnecessary extra jump count to be considered from the last index itself.
  - Forgetting the early-exit / boundary check `i == currentEnd`, leading to either incorrect jump counts or redundant processing.
  - Off-by-one errors when transitioning `currentEnd = farthest`.

- **Alternative Approaches:**
  - **Dynamic Programming:** `dp[i]` = minimum jumps to reach index `i`, computed as `min(dp[j] + 1)` for all `j` that can reach `i`. This is O(n^2) in the worst case and significantly slower than the O(n) greedy BFS-layering approach.
  - **True BFS with a Queue:** Explicitly enqueue reachable indices level by level — conceptually clean but uses O(n) extra space for the queue/visited set, whereas the greedy approach achieves the same result in O(1) space.

- **Similar Problems:**
  - Jump Game (reachability only)
  - Jump Game III
  - Jump Game IV
  - Minimum Number of Taps to Open to Water a Garden (same level-tracking greedy pattern)

- **Follow-up:**
  - What if you also needed to *reconstruct the actual path* of jumps taken, not just the count? You'd need to track, for each level transition, which index provided the farthest reach, then backtrack.
  - What if backward jumps were also allowed? The problem becomes a true shortest-path graph problem (BFS/Dijkstra depending on weights) rather than a simple greedy scan.
