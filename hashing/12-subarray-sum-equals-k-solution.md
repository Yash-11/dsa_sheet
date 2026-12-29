# Subarray Sum Equals K

## Problem Description

Given an array of integers `nums` and an integer `k`, return the **total number of subarrays** whose sum equals `k`.

A subarray is a **contiguous** non-empty sequence of elements within an array.

**Constraints:**
- 1 <= nums.length <= 2 * 10^4
- -1000 <= nums[i] <= 1000
- -10^7 <= k <= 10^7

---

## Examples

### Example 1:
```
Input: nums = [1,1,1], k = 2
Output: 2
Explanation: The subarrays [1,1] (indices 0-1) and [1,1] (indices 1-2) both sum to 2.
```

### Example 2:
```
Input: nums = [1,2,3], k = 3
Output: 2
Explanation: The subarrays [1,2] (indices 0-1) and [3] (index 2) both sum to 3.
```

### Example 3:
```
Input: nums = [1,-1,0], k = 0
Output: 3
Explanation: Three subarrays sum to 0: [1,-1] (indices 0-1), [0] (index 2),
             and [1,-1,0] (indices 0-2).
             This example highlights that negative numbers make the two-pointer/sliding-window
             technique invalid here, since the running sum is not monotonic.
```

---

## Approach/Intuition

**Why sliding window fails:** With only positive numbers, we could use a sliding window (two pointers) since expanding the window always increases the sum and shrinking it always decreases the sum — the sum changes monotonically. But this problem allows **negative numbers**, so the running sum can go up and down unpredictably as the window changes. A sliding window cannot reliably decide when to shrink, so we need a different technique entirely.

**Key Insight — Prefix Sums:** Define `prefixSum[i]` as the sum of all elements from index `0` to `i-1` (i.e., `prefixSum[0] = 0`, and `prefixSum[i] = nums[0] + nums[1] + ... + nums[i-1]`). Then the sum of any subarray `nums[i..j]` (inclusive) can be computed in O(1) as:

```
sum(nums[i..j]) = prefixSum[j+1] - prefixSum[i]
```

We want to count pairs `(i, j)` where `sum(nums[i..j]) == k`, which is equivalent to:

```
prefixSum[j+1] - prefixSum[i] == k
  =>  prefixSum[i] == prefixSum[j+1] - k
```

**Why hashing works here:** As we scan through the array computing a running prefix sum, at each position `j`, we want to know: "how many earlier prefix sums equal `currentPrefixSum - k`?" If we maintain a **HashMap<Integer, Integer>** that maps `prefixSum value -> count of times it has occurred so far`, we can answer that question in O(1) average time at every step, instead of re-scanning all previous prefix sums (which would be O(n^2)).

So the algorithm becomes: walk through the array once, maintaining a running sum. At each step, check how many times `runningSum - k` has been seen before (that count is exactly the number of new subarrays ending at the current index that sum to `k`), add that count to the answer, then record the current running sum in the map (incrementing its count).

**Why start the map with `{0: 1}`:** This accounts for subarrays that start from index 0. If `runningSum == k` exactly at some point, we need `runningSum - k == 0` to be "found" in the map — and since a prefix sum of `0` naturally exists before we've consumed any elements, we seed the map with `prefixSum[0] = 0` occurring once.

---

## Algorithm Steps

1. Create a `HashMap<Integer, Integer>` called `prefixSumCount` to store `(prefix sum value) -> (number of times seen)`.
2. Initialize `prefixSumCount.put(0, 1)` — this represents the empty prefix (before any elements), needed to correctly count subarrays starting at index 0.
3. Initialize `runningSum = 0` and `count = 0`.
4. For each number `num` in `nums`:
   - Add `num` to `runningSum`.
   - Compute `complement = runningSum - k`.
   - If `prefixSumCount` contains `complement`, add `prefixSumCount.get(complement)` to `count` — each occurrence represents a valid subarray ending at the current index.
   - Increment `prefixSumCount.get(runningSum)` by 1 (or insert it with value 1 if not present).
5. Return `count`.

---

## Java Solution

**Prefix Sum + HashMap (Optimal, O(n))**
```java
class Solution {
    public int subarraySum(int[] nums, int k) {
        // Maps a prefix sum value to the number of times it has occurred
        Map<Integer, Integer> prefixSumCount = new HashMap<>();
        // Seed with prefix sum 0 occurring once, to correctly count subarrays
        // that start at index 0 and sum exactly to k.
        prefixSumCount.put(0, 1);

        int runningSum = 0;
        int count = 0;

        for (int num : nums) {
            runningSum += num;

            // We want prefixSum[i] such that runningSum - prefixSum[i] == k
            // i.e., prefixSum[i] == runningSum - k
            int complement = runningSum - k;

            // Every previous prefix sum equal to 'complement' marks a valid subarray
            // ending at the current index with sum exactly k.
            if (prefixSumCount.containsKey(complement)) {
                count += prefixSumCount.get(complement);
            }

            // Record the current running sum's occurrence for future iterations
            prefixSumCount.merge(runningSum, 1, Integer::sum);
        }

        return count;
    }
}
```

**Brute Force (O(n^2), for comparison)**
```java
class Solution {
    public int subarraySum(int[] nums, int k) {
        int count = 0;

        // Try every possible starting index i
        for (int i = 0; i < nums.length; i++) {
            int sum = 0;
            // Extend the subarray ending at j, accumulating the sum incrementally
            // (this avoids the naive O(n^3) approach of re-summing from scratch each time)
            for (int j = i; j < nums.length; j++) {
                sum += nums[j];
                if (sum == k) {
                    count++;
                }
            }
        }

        return count;
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- **Prefix Sum + HashMap approach:** O(n) — a single pass through the array, with O(1) average-time HashMap lookups and insertions at each step.
- **Brute force approach:** O(n^2) — for each of the `n` starting indices, we extend the subarray up to `n` times, accumulating the sum incrementally (avoiding a naive O(n^3) re-sum from scratch, which would occur if we recomputed the sum from index `i` to `j` every time instead of maintaining a running `sum` variable).

**Space Complexity:**
- **Prefix Sum + HashMap approach:** O(n) — in the worst case, all prefix sums are distinct, requiring `n + 1` entries in the HashMap.
- **Brute force approach:** O(1) — no extra data structures beyond a few counters.

---

## Additional Notes

- **Edge Cases:**
  - `k = 0` with alternating positive/negative numbers that cancel out (e.g., `[1, -1, 0]`) — multiple overlapping subarrays can sum to zero.
  - All elements equal to `k` individually (e.g., `nums = [3,3,3]`, `k = 3`) — each single-element subarray counts separately.
  - Negative numbers in `nums`, which is exactly why prefix sums (not sliding window) are required.
  - `k` larger than the sum of the entire array → answer is 0.
  - Single-element array where `nums[0] == k` → answer is 1.

- **Common Mistakes:**
  - Forgetting to seed the map with `prefixSumCount.put(0, 1)`, which silently undercounts all subarrays that start at index 0 and happen to sum to `k`.
  - Attempting a sliding-window / two-pointer approach, which is **invalid** here because `nums` can contain negative numbers, making the running sum non-monotonic.
  - Updating `prefixSumCount` for the current `runningSum` **before** checking for the complement — this would incorrectly let a subarray "match against itself" with zero length, e.g., incorrectly counting an empty subarray when `k == 0`. Always check the complement first, then update the map.
  - Confusing this with "Maximum Subarray Sum" (Kadane's algorithm), which is a different problem (finding the maximum sum, not counting subarrays with an exact target sum).

- **Alternative Approaches:**
  - **Brute force with running sum:** O(n^2) time, O(1) space — acceptable for small inputs but too slow for `nums.length` up to 2*10^4 in the worst case (~4*10^8 operations).
  - **Naive triple-nested brute force:** O(n^3) — recomputes the subarray sum from scratch for every `(i, j)` pair instead of maintaining a running sum; avoid this.
  - **Prefix sum array without hashing:** You could precompute a `prefixSum[]` array and then check all O(n^2) pairs `(i, j)` for `prefixSum[j] - prefixSum[i] == k` — this is still O(n^2) since it doesn't leverage hashing to skip the pairwise comparison.

- **Similar Problems:**
  - Subarray Sum Equals K II / Continuous Subarray Sum (checks for sum being a multiple of k)
  - Maximum Size Subarray Sum Equals K
  - Contiguous Array (equal number of 0s and 1s)
  - Binary Subarrays With Sum

- **Follow-up:**
  - Can you also return the actual subarrays, not just the count? (You'd need to store lists of indices per prefix sum instead of just counts.)
  - What if you needed to find the number of subarrays with sum **divisible by** k instead of equal to k? (Use `runningSum % k` as the map key instead of the raw running sum — see "Continuous Subarray Sum" and "Subarray Sums Divisible by K".)
