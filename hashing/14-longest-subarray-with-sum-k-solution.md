# Longest Subarray with Sum K

## Problem Description

Given an array of integers `nums` (which **may contain negative numbers, zero, and positive numbers**) and an integer `k`, find the length of the **longest contiguous subarray** whose elements sum up to exactly `k`. If no such subarray exists, return `0`.

**Constraints:**
- 1 <= nums.length <= 10^5
- -10^4 <= nums[i] <= 10^4
- -10^9 <= k <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [10, 5, 2, 7, 1, -10], k = 15
Output: 6
Explanation: The entire array sums to 15 (10+5+2+7+1-10 = 15), and it is the longest such subarray.
```

### Example 2:
```
Input: nums = [-1, 1, 1], k = 1
Output: 3
Explanation: The whole array [-1, 1, 1] sums to 1, and has length 3, longer than [1] alone (length 1).
```

### Example 3:
```
Input: nums = [1, 2, 3], k = 6
Output: 3
Explanation: The whole array sums to 6.
```

---

## Approach/Intuition

**Brute Force (O(n²) or O(n³)):** For every pair of start and end indices, compute the sum of the subarray and check if it equals `k`, tracking the maximum length. Using a running sum as the inner loop advances brings this down to O(n²); recomputing the sum from scratch each time is O(n³).

**Key Insight — Prefix Sums:** Let `prefixSum[i]` be the sum of `nums[0..i]` (inclusive). The sum of the subarray `(i, j]` (i.e., from index `i+1` to `j`) is `prefixSum[j] - prefixSum[i]`. We want this to equal `k`, i.e.:

```
prefixSum[j] - prefixSum[i] = k
  =>  prefixSum[i] = prefixSum[j] - k
```

So, as we scan and compute `prefixSum[j]` at each index `j`, we just need to check: "has the value `prefixSum[j] - k` appeared before as some earlier prefix sum?" If yes, the subarray between that earlier index and `j` sums to exactly `k`.

**Why hashing works here (and why we need the array to allow negatives):**
- A `HashMap<Integer, Integer>` mapping `prefixSum -> earliestIndex` gives O(1) average lookup, letting us answer "has this prefix sum occurred before, and where first?" in constant time.
- We store only the **first** occurrence of each prefix sum, because we want to *maximize* the subarray length `j - i`, and an earlier `i` always gives a longer (or equal) subarray.
- This general approach handles **negative numbers correctly** — a sliding window cannot, because negative numbers break the monotonic "grow/shrink" relationship between window size and window sum. Prefix-sum + hashmap works regardless of sign.

**Special case — all positive numbers (or all non-negative):** If it's guaranteed that `nums[i] >= 0` for all `i`, prefix sums are strictly non-decreasing, so a simpler **sliding window / two-pointer** technique works in O(n) time and O(1) extra space: expand the window by moving `right`, and shrink it from `left` whenever the window sum exceeds `k`. This avoids the hashmap entirely but only works when there are no negative numbers (since a negative number could make it beneficial to keep an "oversized" sum window, which breaks the shrink logic).

**Strategy (general, prefix-sum + hashmap):**
1. Maintain a running `prefixSum` and a map `firstIndexOfSum` (prefix sum → first index it occurred at).
2. At each index `j`, check if `prefixSum - k` exists in the map. If so, update `maxLen` using that earlier index.
3. Only insert `prefixSum -> j` into the map if this prefix sum hasn't been seen before (to preserve the earliest index).
4. Special-case `prefixSum == k` directly (equivalent to the subarray starting from index 0), handled naturally by seeding the map with `{0 -> -1}`.

---

## Algorithm Steps

**General approach (prefix sum + HashMap) — works with negative numbers:**

1. Create a `HashMap<Integer, Integer>` called `firstIndexOfSum`.
2. Seed it with `firstIndexOfSum.put(0, -1)` — an empty prefix (before index 0) has sum 0.
3. Initialize `prefixSum = 0` and `maxLen = 0`.
4. For each index `j` from `0` to `n - 1`:
   - `prefixSum += nums[j]`.
   - Compute `need = prefixSum - k`.
   - If `firstIndexOfSum` contains `need`:
     - `maxLen = max(maxLen, j - firstIndexOfSum.get(need))`.
   - If `prefixSum` is **not** already in `firstIndexOfSum`, insert `firstIndexOfSum.put(prefixSum, j)` (only record the first occurrence).
5. Return `maxLen`.

**Alternative (sliding window) — only valid when all elements are non-negative:**

1. Initialize `left = 0`, `sum = 0`, `maxLen = 0`.
2. For `right` from `0` to `n - 1`:
   - `sum += nums[right]`.
   - While `sum > k` and `left <= right`: subtract `nums[left]` from `sum` and increment `left`.
   - If `sum == k`: `maxLen = max(maxLen, right - left + 1)`.
3. Return `maxLen`.

---

## Java Solution

**Optimal (General Case, Handles Negatives): Prefix Sum + HashMap**
```java
class Solution {
    public int longestSubarray(int[] nums, int k) {
        // Maps a prefix sum value -> the earliest index at which it occurred.
        // Seed with sum 0 at index -1 so a subarray starting at index 0 is also covered.
        Map<Integer, Integer> firstIndexOfSum = new HashMap<>();
        firstIndexOfSum.put(0, -1);

        int prefixSum = 0;
        int maxLen = 0;

        for (int j = 0; j < nums.length; j++) {
            prefixSum += nums[j];

            // We want prefixSum[j] - prefixSum[i] == k  =>  prefixSum[i] == prefixSum[j] - k
            int need = prefixSum - k;

            if (firstIndexOfSum.containsKey(need)) {
                int earlierIndex = firstIndexOfSum.get(need);
                maxLen = Math.max(maxLen, j - earlierIndex);
            }

            // Only store the FIRST time this prefix sum appears, to maximize future lengths.
            firstIndexOfSum.putIfAbsent(prefixSum, j);
        }

        return maxLen;
    }
}
```

**Alternative (Only Valid for Non-Negative Arrays): Sliding Window, O(1) Space**
```java
class Solution {
    public int longestSubarray(int[] nums, int k) {
        // PRECONDITION: all nums[i] >= 0. Does NOT work correctly with negative numbers.
        int left = 0;
        int sum = 0;
        int maxLen = 0;

        for (int right = 0; right < nums.length; right++) {
            sum += nums[right];

            // Shrink window from the left while sum exceeds k
            while (sum > k && left <= right) {
                sum -= nums[left];
                left++;
            }

            if (sum == k) {
                maxLen = Math.max(maxLen, right - left + 1);
            }
        }

        return maxLen;
    }
}
```

**Brute Force: O(n²) with Running Sum**
```java
class Solution {
    public int longestSubarray(int[] nums, int k) {
        int n = nums.length;
        int maxLen = 0;

        for (int i = 0; i < n; i++) {
            int sum = 0;
            for (int j = i; j < n; j++) {
                sum += nums[j];
                if (sum == k) {
                    maxLen = Math.max(maxLen, j - i + 1);
                }
            }
        }

        return maxLen;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- General (HashMap) approach: A single pass through the array; each `containsKey`/`get`/`putIfAbsent` is O(1) on average.
- Sliding window (non-negative only): Each element is added once and removed at most once, so it's also O(n) amortized, with a smaller constant factor and no extra hashing overhead.
- Brute force (for comparison): O(n²).

**Space Complexity:**
- General (HashMap) approach: O(n) — the map can hold up to `n + 1` distinct prefix sums.
- Sliding window: O(1) — only pointers and a running sum are used.

---

## Additional Notes

- **Edge Cases:**
  - No subarray sums to `k` — return `0`.
  - Entire array itself sums to `k` — handled by the seeded `{0 -> -1}` entry.
  - Array contains a single element equal to `k`.
  - `k = 0` with negative numbers present — general approach still works correctly; sliding window does NOT (since window sum isn't monotonic with negatives).
  - All negative numbers with negative `k`.

- **Common Mistakes:**
  - Applying the sliding-window technique to arrays containing negative numbers — this silently produces wrong answers because shrinking the window when `sum > k` may skip over a valid longer subarray.
  - Overwriting an existing prefix sum's index in the map with a later index — this shrinks candidate subarray lengths. Always use `putIfAbsent` (or an explicit `containsKey` check) to preserve the *first* occurrence.
  - Forgetting to seed the map with `{0 -> -1}`, which misses subarrays starting at index 0.
  - Confusing this problem (longest subarray with sum == k) with "Subarray Sum Equals K" (count of subarrays with sum == k) — the counting variant sums up frequencies instead of tracking first occurrence, since every past occurrence, not just the first, contributes to the count.

- **Visualization:**
  ```
  nums = [10, 5, 2, 7, 1, -10], k = 15

  index:        -1   0   1   2   3   4    5
  prefixSum:      0  10  15  17  24  25   15

  At j=1 (prefixSum=15): need = 15-15 = 0, found at index -1 -> len = 1-(-1) = 2
  At j=5 (prefixSum=15): need = 15-15 = 0, found at index -1 -> len = 5-(-1) = 6  (best)
  Note: prefixSum=15 already existed at j=1, but we keep the FIRST occurrence (-1),
  not the one at j=1, since -1 is earlier and gives a longer subarray.
  ```

- **Alternative Approaches:**
  - **Sliding Window** — O(n) time, O(1) space, but ONLY correct when every element is non-negative.
  - **Brute force prefix sums with nested loop** — O(n²), useful only for validating correctness on tiny inputs.

- **Similar Problems:**
  - Subarray Sum Equals K (count version)
  - Contiguous Array (special case where k = 0 on a transformed +1/-1 array)
  - Maximum Size Subarray Sum Equals K (LeetCode 325 — same technique)
  - Minimum Size Subarray Sum (sliding window, non-negative only)

- **Follow-up:**
  - What if you need the shortest subarray with sum k instead of the longest? That changes the strategy — for longest, keep the *first* occurrence of each prefix sum; for shortest, you'd typically need a different technique (e.g., a monotonic deque) since "keep only the most recent occurrence" doesn't directly minimize length either, especially with negatives.
  - What if the array is a stream and you can't store the whole prefix sum history in memory? You'd need approximate or windowed techniques.
