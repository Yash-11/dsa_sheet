# Subarray Sum Equals K

## Problem Description

Given an array of integers `nums` and an integer `k`, return the total number of subarrays whose sum equals `k`. A subarray is a contiguous non-empty sequence of elements within an array.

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
Explanation: Subarrays [1,1] (indices 0-1) and [1,1] (indices 1-2) both sum to 2.
```

### Example 2:
```
Input: nums = [1,2,3], k = 3
Output: 2
Explanation: [1,2] and [3] both sum to 3.
```

---

## Approach/Intuition

**Brute Force:** Check every subarray's sum — O(n²) time (or O(n³) if sums are recomputed naively).

**Optimal Approach (Prefix Sum + Hash Map):**
- Let `prefixSum[i]` be the sum of elements from index 0 to i.
- The sum of subarray `(j+1 ... i)` equals `prefixSum[i] - prefixSum[j]`.
- We want `prefixSum[i] - prefixSum[j] == k`, i.e., `prefixSum[j] == prefixSum[i] - k`.
- As we scan left to right maintaining a running sum, we look up how many earlier prefix sums equal `runningSum - k` using a hash map that counts occurrences of each prefix sum seen so far.
- Initialize the map with `{0: 1}` to correctly count subarrays that start from index 0.

**Key Insight:** Converting the subarray-sum question into "how many earlier prefix sums equal a target value" turns an O(n²) problem into O(n) using a hash map.

---

## Algorithm Steps

1. Create a hash map `prefixCount` initialized with `{0: 1}`.
2. Initialize `sum = 0` and `count = 0`.
3. For each number in `nums`:
   - Add it to `sum`.
   - If `prefixCount` contains `sum - k`, add its frequency to `count`.
   - Increment `prefixCount[sum]` by 1 (insert with count 1 if not present).
4. Return `count`.

---

## Java Solution

```java
import java.util.*;

class Solution {
    public int subarraySum(int[] nums, int k) {
        Map<Integer, Integer> prefixCount = new HashMap<>();
        prefixCount.put(0, 1); // empty prefix sum occurs once

        int sum = 0, count = 0;

        for (int num : nums) {
            sum += num;

            // Check how many prefixes had sum = (current sum - k)
            if (prefixCount.containsKey(sum - k)) {
                count += prefixCount.get(sum - k);
            }

            // Record current prefix sum
            prefixCount.put(sum, prefixCount.getOrDefault(sum, 0) + 1);
        }

        return count;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass through the array with O(1) average hash map operations.

**Space Complexity:** O(n)
- The hash map can store up to n distinct prefix sums.

---

## Additional Notes

- **Edge Cases:**
  - Negative numbers in the array (prefix sums can decrease, hash map handles this naturally).
  - `k = 0` with zero-sum subarrays present.
  - All elements equal to `k` individually.

- **Common Mistakes:**
  - Forgetting to initialize the map with `{0: 1}`, which undercounts subarrays starting at index 0.
  - Using a sliding window (two pointers) — this does **not** work here because the array can contain negative numbers, breaking the monotonic sum assumption sliding windows rely on.

- **Alternative Approaches:**
  - Brute force with prefix sum array (no hash map): O(n²) time, O(n) space — simpler but slower.
