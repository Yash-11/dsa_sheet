# Contiguous Array

## Problem Description

Given a binary array `nums`, return the maximum length of a contiguous subarray that contains an **equal number of `0`s and `1`s**.

**Constraints:**
- 1 <= nums.length <= 10^5
- `nums[i]` is either `0` or `1`

---

## Examples

### Example 1:
```
Input: nums = [0,1]
Output: 2
Explanation: [0, 1] is the longest subarray with an equal number of 0s and 1s.
```

### Example 2:
```
Input: nums = [0,1,0]
Output: 2
Explanation: [0, 1] (or [1, 0]) is the longest subarray with equal number of 0s and 1s.
```

### Example 3:
```
Input: nums = [0,0,1,0,0,0,1,1]
Output: 6
Explanation: The subarray [1,0,0,0,1,1] (indices 2 to 7) has three 0s and three 1s.
```

---

## Approach/Intuition

**Brute Force (O(n²)):** For every pair of start and end indices, count the number of 0s and 1s in that subarray and check if they're equal, tracking the maximum length found. This re-scans overlapping ranges repeatedly.

**Key Insight — Turn "equal count" into "sum equals zero":** Replace every `0` in the array with `-1`. Now the subarray `[i, j]` has an equal number of 0s and 1s **if and only if** the sum of the transformed elements in that range is `0`. This converts the problem into: *find the longest subarray whose sum is 0*, which is the classic "Longest Subarray with Sum K" pattern (here K = 0).

**Why hashing works here:**
- Define `prefixSum[i]` = sum of the transformed array from index `0` to `i-1`.
- The sum of the subarray `(i, j]` is `prefixSum[j] - prefixSum[i]`. This is `0` exactly when `prefixSum[j] == prefixSum[i]` — i.e., the same prefix sum value has been seen before.
- So we only need to find, for each prefix sum value, the **earliest index** at which it occurred. The distance between that first occurrence and the current index is a candidate subarray length with sum 0.
- A `HashMap<Integer, Integer>` mapping `prefixSum -> firstIndex` gives O(1) average lookup, turning an O(n²) brute force into a single O(n) pass.
- We store only the **first** occurrence of each prefix sum, because we want the *longest* subarray — an earlier index maximizes the length `j - i`.

**Strategy:**
1. Initialize `count = 0` (running sum, where `0` counts as `-1` and `1` counts as `+1`).
2. Use a map `firstIndexOfSum` seeded with `{0 -> -1}` (an empty prefix, before the array starts, has sum 0).
3. Walk through the array, updating `count`. If `count` has been seen before, the subarray between that earlier index and now has sum 0 — update the max length. Otherwise, record the current index as the first occurrence of this sum.

---

## Algorithm Steps

1. Create a `HashMap<Integer, Integer>` called `firstIndexOfSum`.
2. Seed it with `firstIndexOfSum.put(0, -1)` — an empty prefix (before index 0) has a running sum of 0.
3. Initialize `count = 0` and `maxLen = 0`.
4. For each index `i` from `0` to `n - 1`:
   - If `nums[i] == 1`, do `count++`; else (`nums[i] == 0`) do `count--`.
   - If `firstIndexOfSum` contains `count`:
     - `maxLen = max(maxLen, i - firstIndexOfSum.get(count))`.
   - Else:
     - `firstIndexOfSum.put(count, i)` (record only the first time this sum appears).
5. Return `maxLen`.

---

## Java Solution

**Optimal: Prefix Sum + HashMap (treat 0 as -1)**
```java
class Solution {
    public int findMaxLength(int[] nums) {
        // Maps a running sum value -> the earliest index at which that sum occurred.
        // Seed with sum 0 occurring at index -1 (before the array starts),
        // so a subarray starting at index 0 can also achieve a balance of zero.
        Map<Integer, Integer> firstIndexOfSum = new HashMap<>();
        firstIndexOfSum.put(0, -1);

        int count = 0;   // running sum, treating 0 as -1 and 1 as +1
        int maxLen = 0;

        for (int i = 0; i < nums.length; i++) {
            count += (nums[i] == 1) ? 1 : -1;

            if (firstIndexOfSum.containsKey(count)) {
                // Same running sum seen before => the subarray between
                // that earlier index and now has an equal number of 0s and 1s.
                int earlierIndex = firstIndexOfSum.get(count);
                maxLen = Math.max(maxLen, i - earlierIndex);
            } else {
                // Only record the FIRST occurrence to maximize future subarray length.
                firstIndexOfSum.put(count, i);
            }
        }

        return maxLen;
    }
}
```

**Brute Force: Check Every Subarray**
```java
class Solution {
    public int findMaxLength(int[] nums) {
        int n = nums.length;
        int maxLen = 0;

        for (int i = 0; i < n; i++) {
            int zeros = 0, ones = 0;
            for (int j = i; j < n; j++) {
                if (nums[j] == 0) zeros++;
                else ones++;

                if (zeros == ones) {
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
- Optimal: A single pass through the array; each HashMap `containsKey`/`get`/`put` is O(1) on average.
- Brute force (for comparison): O(n²) due to checking every pair of start/end indices.

**Space Complexity:** O(n)
- The HashMap can store up to `n + 1` distinct prefix-sum keys in the worst case (running sum ranges roughly from `-n` to `n`).

---

## Additional Notes

- **Edge Cases:**
  - Array with a single element (`[0]` or `[1]`) — answer is always `0` since it's impossible to have equal 0s and 1s.
  - All same values (`[1,1,1,1]`) — answer is `0`.
  - Already balanced full array (`[0,1,0,1]`) — answer is `n`.
  - Balance achieved only via the seeded `{0 -> -1}` entry (e.g., `[0,1]` → subarray from index 0 to 1, length 2).

- **Common Mistakes:**
  - Forgetting to seed the map with `{0 -> -1}` — this misses subarrays that start at index 0 and are already balanced.
  - Overwriting the first occurrence of a sum with a later index — this shrinks the candidate subarray length instead of maximizing it.
  - Using `count == 0` as the termination condition instead of checking the map — misses subarrays that don't start from index 0.
  - Off-by-one when computing length: it's `i - earlierIndex`, not `i - earlierIndex + 1`, because `earlierIndex` itself is *excluded* from the subarray (it marks the prefix boundary).

- **Visualization:**
  ```
  nums  = [0, 0, 1, 0, 0, 0, 1, 1]
  as ±1 = [-1,-1, 1,-1,-1,-1, 1, 1]

  index:      -1   0   1   2   3   4   5   6   7
  count:       0  -1  -2  -1  -2  -3  -4  -3  -2
  first seen: {0:-1, -1:0, -2:1, -3:4, -4:5}

  At i=7, count=-2, first seen at index 1
  maxLen = 7 - 1 = 6  → subarray [1,0,0,0,1,1] (indices 2..7)
  ```

- **Alternative Approaches:**
  - **Sliding Window:** Does NOT work directly here, because the transformed array contains negative values (-1s), and sliding window relies on a monotonic relationship between window size and sum, which breaks with negative numbers.
  - **Prefix Sum without HashMap:** Could precompute a `prefixSum` array and brute-force compare pairs, but that's still O(n²) — the HashMap is what makes it O(n).

- **Similar Problems:**
  - Subarray Sum Equals K
  - Longest Subarray with Sum K
  - Maximum Size Subarray Sum Equals K
  - Binary Subarrays With Sum

- **Follow-up:**
  - What if the array contained values other than 0/1 (e.g., a general balance problem)? The same "prefix sum + first occurrence in HashMap" pattern generalizes directly.
  - What if you needed to *count* all such balanced subarrays instead of finding the longest one? Then you'd sum up frequencies of repeated prefix sums instead of tracking first occurrence (see "Count of Subarrays with Given XOR" for the counting variant of this pattern).
