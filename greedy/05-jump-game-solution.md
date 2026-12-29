# Jump Game

## Problem Description

You are given an integer array `nums`. You are initially positioned at the array's **first index**, and each element in the array represents your maximum jump length at that position.

Return `true` if you can reach the last index, or `false` otherwise.

**Constraints:**
- 1 <= nums.length <= 10^4
- 0 <= nums[i] <= 10^5

---

## Examples

### Example 1:
```
Input: nums = [2,3,1,1,4]
Output: true
Explanation: Jump 1 step from index 0 to 1, then 3 steps to the last index.
```

### Example 2:
```
Input: nums = [3,2,1,0,4]
Output: false
Explanation: You will always arrive at index 3 no matter what. Its maximum jump length
is 0, which makes it impossible to reach the last index (index 4).
```

### Example 3:
```
Input: nums = [0]
Output: true
Explanation: You start at the last index already (single-element array), so you are
already there — no jump needed.
```

---

## Approach/Intuition

This is a **greedy reachability** problem. Instead of trying every possible sequence of jumps (which would be exponential), we track the **farthest index reachable so far** as we scan left to right.

**Key Insight:** At each index `i`, if `i` is within the farthest reachable range established by previous positions, we can update that farthest reachable range to `max(farthest, i + nums[i])`. If at any point the current index `i` exceeds the farthest reachable range (meaning we could never have arrived at `i` in the first place), we know it's impossible to proceed further, so we can return `false` immediately.

**Why greedy works:**
- We don't need to know the *exact path* of jumps — we only need to know the *maximum extent* we can reach at any point during the scan. This is because if we can reach some index `j`, we can also reach any index `< j` that was reachable en route (since jump lengths only add reach, never remove it), and the best strategy to maximize future reach is to always consider the single farthest boundary rather than tracking multiple possible paths.
- Formally: let `farthest` be the maximum of `i + nums[i]` over all `i` processed so far that were themselves reachable. If `farthest >= n - 1` at any point, the last index is reachable. If we ever reach an index `i > farthest` before that happens, no jump sequence could have gotten us there, so it's unreachable — and by extension, neither is the end.

**Strategy:**
1. Traverse the array left to right, maintaining `farthest`, the maximum index reachable so far.
2. At each index `i`, first check if `i` is beyond `farthest` — if so, we're stuck, return `false`.
3. Otherwise, update `farthest = max(farthest, i + nums[i])`.
4. If `farthest` ever reaches or exceeds the last index, return `true` (can short-circuit early).

---

## Algorithm Steps

1. Initialize `farthest = 0`.
2. For `i` from `0` to `nums.length - 1`:
   - If `i > farthest`, return `false` (index `i` is unreachable).
   - Update `farthest = max(farthest, i + nums[i])`.
   - If `farthest >= nums.length - 1`, return `true` (last index is reachable; can stop early).
3. Return `true` (loop completed, meaning the last index was reached during the scan).

---

## Java Solution

```java
class Solution {
    public boolean canJump(int[] nums) {
        int n = nums.length;
        int farthest = 0; // farthest index reachable so far

        for (int i = 0; i < n; i++) {
            // If current index is beyond what we can reach, we're stuck
            if (i > farthest) {
                return false;
            }

            // Update the farthest reachable index from this position
            farthest = Math.max(farthest, i + nums[i]);

            // Early exit: if we can already reach (or pass) the last index
            if (farthest >= n - 1) {
                return true;
            }
        }

        return true; // reached end of loop without getting stuck
    }
}
```

**Alternative: Backward Greedy (Reduce to a "Good Index" Target)**
```java
class Solution {
    public boolean canJump(int[] nums) {
        int n = nums.length;
        int lastGoodIndex = n - 1; // the leftmost index known to reach the end

        // Scan backward: check if each index can reach the current "good" index
        for (int i = n - 2; i >= 0; i--) {
            if (i + nums[i] >= lastGoodIndex) {
                lastGoodIndex = i; // this index can also reach the end
            }
        }

        return lastGoodIndex == 0; // can index 0 reach the end?
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Both the forward and backward greedy approaches make a single linear pass through `nums`.

**Space Complexity:** O(1)
- Only a constant number of variables (`farthest` or `lastGoodIndex`) are used.

---

## Additional Notes

- **Edge Cases:**
  - Single-element array → always `true` (already at the last index, no jump needed).
  - `nums[0] == 0` with more than one element → `false` immediately (stuck at index 0).
  - A `0` in the middle that is "jumped over" by an earlier large jump → still `true`, since we never need to land exactly on that index.
  - All elements are large enough to jump directly to the end from index 0 → `true`.

- **Common Mistakes:**
  - Forgetting the early-stuck check (`i > farthest`) and only updating `farthest`, which can lead to incorrectly returning `true` even when a `0` blocks all further progress (the loop would just stop updating `farthest` but not explicitly detect failure).
  - Confusing this problem with **Jump Game II**, which asks for the *minimum number of jumps* rather than simple reachability — these require different (though related) greedy techniques.
  - Using recursion/backtracking to try all jump lengths from each index — correct but exponential time (O(2^n) worst case) without memoization.

- **Alternative Approaches:**
  - **Dynamic Programming (Bottom-Up):** `dp[i] = true` if index `i` is reachable and there exists some `j < i` with `dp[j] == true` and `j + nums[j] >= i`. This is O(n^2) in the worst case and strictly worse than the O(n) greedy — included here only as a conceptual stepping stone.
  - **Backward Greedy:** Shown above — start from the last index and check if each preceding index can "jump" to the current known-good target, shrinking the target leftward. Equally O(n) but sometimes considered more intuitive.

- **Similar Problems:**
  - Jump Game II (minimum jumps to reach the end)
  - Jump Game III (can reach an index with value 0, via jumps of `i ± nums[i]`)
  - Jump Game IV (BFS-based, jumps to any index with the same value)
  - Gas Station

- **Follow-up:**
  - What is the *minimum* number of jumps needed to reach the end? (This is Jump Game II — requires tracking level-by-level reachable ranges, similar to a BFS layer.)
  - What if negative jump values were allowed (moving backward)? The problem would require full graph reachability (BFS/DFS) instead of a simple greedy scan.
