# Maximum Size Subarray Sum Equals K

## Problem Description

Given an integer array `nums` and an integer `k`, return the maximum length of a subarray that sums to `k`. If there is not one, return `0` instead.

**Constraints:**
- `1 <= nums.length <= 2 * 10^5`
- `-10^4 <= nums[i] <= 10^4`
- `-10^9 <= k <= 10^9`

---

## Examples

### Example 1:
```
Input: nums = [1,-1,5,-2,3], k = 3
Output: 4
Explanation: The subarray [1, -1, 5, -2] sums to 3 and is the longest such subarray,
with length 4.
```

### Example 2:
```
Input: nums = [-2,-1,2,1], k = 1
Output: 2
Explanation: The subarray [-1, 2] sums to 1 and has length 2, which is the longest
subarray summing to 1.
```

### Example 3:
```
Input: nums = [1,2,3], k = 100
Output: 0
Explanation: No subarray sums to 100, so we return 0.
```

---

## Approach/Intuition

This is the **prefix sum + hashmap** pattern, closely related to "Subarray Sum Equals K" (counting subarrays) but asking for the *maximum length* instead of the *count* — a subtle but important difference that changes what we store in the hashmap.

**Key Insight:** Let `prefixSum[i]` be the sum of `nums[0..i-1]` (sum of the first `i` elements). The sum of any subarray `nums[j..i-1]` equals `prefixSum[i] - prefixSum[j]`. We want this difference to equal `k`, i.e., `prefixSum[i] - k = prefixSum[j]`. So, as we scan through the array computing a running prefix sum, at each index `i` we check: "have we seen a prefix sum equal to `currentSum - k` before, and if so, at what (earliest) index `j`?" The subarray `nums[j..i-1]` then has length `i - j`.

**Why store the FIRST occurrence index of each prefix sum (not update it)?** Since we want the *maximum length* subarray, and length is `i - j`, we want `j` to be as small (as early) as possible for a fixed `i`. If a given prefix sum value repeats later in the array, using its *first* occurrence as `j` always yields a longer (or equal) subarray than using any later occurrence. So the hashmap should only insert a prefix sum the first time it's seen, and never overwrite it on subsequent occurrences.

**Contrast with "Subarray Sum Equals K" (counting variant):** That problem increments a *count* for every prefix sum occurrence (since every past occurrence of `currentSum - k` starts a valid subarray, and we want to count all of them). This problem instead only cares about the *earliest* start point, since we want the longest subarray, not the total count of subarrays — hence "first occurrence index" instead of "frequency count."

**Base case:** Initialize the map with `prefixSum = 0 -> index = -1` before scanning. This correctly handles subarrays that start at index 0 (e.g., if `prefixSum[i] == k` exactly, the subarray `nums[0..i-1]` is valid, and looking up `currentSum - k = 0` should map to index `-1`, giving length `i - (-1) = i + 1`, i.e., the full prefix from index 0).

---

## Algorithm Steps

1. Initialize a `HashMap<Integer, Integer>` called `firstIndex` to map each prefix sum value to the earliest index at which it occurs.
2. Seed the map with `firstIndex.put(0, -1)` to correctly handle subarrays starting at index 0.
3. Initialize `sum = 0` (running prefix sum) and `maxLen = 0` (best answer found so far).
4. Iterate `i` from `0` to `n - 1`:
   - Add `nums[i]` to `sum`.
   - Compute `complement = sum - k`.
   - If `firstIndex` contains `complement`, a valid subarray ending at `i` exists: update `maxLen = max(maxLen, i - firstIndex.get(complement))`.
   - If `sum` is **not already** in `firstIndex`, insert `firstIndex.put(sum, i)` (only record the first time this prefix sum appears).
5. Return `maxLen`.

---

## Java Solution

```java
class Solution {
    public int maxSubArrayLen(int[] nums, int k) {
        // Maps prefix sum value -> earliest index at which that prefix sum occurred.
        // Seeded with (0 -> -1) so subarrays starting at index 0 are handled correctly.
        Map<Integer, Integer> firstIndex = new HashMap<>();
        firstIndex.put(0, -1);

        int sum = 0;    // running prefix sum: sum of nums[0..i]
        int maxLen = 0; // longest subarray length found so far

        for (int i = 0; i < nums.length; i++) {
            sum += nums[i];

            // We want a previous prefix sum `p` such that sum - p == k, i.e. p == sum - k.
            int complement = sum - k;

            if (firstIndex.containsKey(complement)) {
                // Subarray from (firstIndex[complement] + 1) to i sums to exactly k
                int length = i - firstIndex.get(complement);
                maxLen = Math.max(maxLen, length);
            }

            // Only store the FIRST time we see this prefix sum, to maximize
            // subarray length for any future match against it.
            firstIndex.putIfAbsent(sum, i);
        }

        return maxLen;
    }
}
```

**Brute Force (For Comparison)**
```java
class Solution {
    public int maxSubArrayLen(int[] nums, int k) {
        int n = nums.length;
        int maxLen = 0;

        // Try every possible subarray start point
        for (int start = 0; start < n; start++) {
            int sum = 0;
            // Extend the subarray end point, tracking the running sum
            for (int end = start; end < n; end++) {
                sum += nums[end];
                if (sum == k) {
                    maxLen = Math.max(maxLen, end - start + 1);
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
- Hashmap version: a single pass through `nums`, with O(1) average-time hashmap operations (`containsKey`, `get`, `putIfAbsent`) at each step.
- Brute force: O(n^2), since it tries every pair of start/end indices.

**Space Complexity:** O(n)
- Hashmap version: in the worst case (all prefix sums distinct), the map stores up to `n + 1` entries.
- Brute force: O(1) extra space, but at the cost of quadratic time.

---

## Additional Notes

- **Edge Cases:**
  - No subarray sums to `k` at all — the hashmap approach naturally returns `0` since `maxLen` is never updated.
  - The entire array sums to `k` — the seeded `(0, -1)` entry correctly gives a length of `n` (the whole array).
  - Negative numbers in `nums` — prefix sums are not necessarily monotonic, which is exactly why the sliding window technique used in "Longest Substring Without Repeating Characters" or purely positive-array two-pointer tricks don't directly apply here; the hashmap approach handles negatives correctly since it doesn't rely on any monotonic ordering.
  - `k` itself is negative — works identically since we're just comparing exact prefix sum differences.
  - Multiple subarrays achieve the same maximum length — any one of them is acceptable since we only need the length, not the subarray itself.

- **Common Mistakes:**
  - Forgetting to seed the map with `(0, -1)`, which breaks the case where a valid subarray starts at index 0.
  - Using `put()` instead of `putIfAbsent()` (or an explicit `containsKey` check) when recording a prefix sum — overwriting with a later index would shrink potential subarray lengths found in later iterations, since we lose the earliest occurrence.
  - Confusing this problem with "Subarray Sum Equals K" and incrementing a running count instead of tracking first-occurrence indices — that approach counts *all* subarrays but cannot recover the maximum length directly.
  - Attempting a sliding-window two-pointer approach directly (valid for all-positive arrays only) without accounting for negative numbers, which can make the window sum non-monotonic and break the two-pointer invariant.

- **Alternative Approaches:**
  - **Sliding window (only if all elements are guaranteed non-negative):** Since prefix sums would then be strictly non-decreasing, a two-pointer window could work, expanding and shrinking based on comparing the window sum to `k`. Not applicable here since `nums[i]` can be negative per the constraints.
  - **Brute force O(n^2):** Check every subarray explicitly; useful only as a correctness baseline for small inputs.

- **Similar Problems:**
  - Subarray Sum Equals K (count subarrays instead of max length)
  - Continuous Subarray Sum
  - Contiguous Array (maximum length subarray with equal 0s and 1s, a special case where k=0 after mapping 0->-1)
  - Brick Wall (prefix-sum + hashmap frequency counting pattern)

- **Follow-up:**
  - Can you also return one such subarray (not just its length)? (Yes — store `nums[j+1..i]` directly, or store the map and reconstruct from `firstIndex.get(complement) + 1` to `i`.)
  - What if you needed the maximum length subarray with sum **at most** `k` instead of exactly `k`? (Different technique — typically prefix sums combined with a monotonic structure or binary search rather than a plain hashmap.)
