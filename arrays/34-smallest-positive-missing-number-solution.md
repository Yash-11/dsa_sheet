# Smallest Positive Missing Number

## Problem Description

Given an unsorted integer array `nums`, find the smallest missing positive integer (i.e., the smallest positive integer that does **not** appear in the array).

**Constraints:**
- 1 <= nums.length <= 10^5
- -2^31 <= nums[i] <= 2^31 - 1

**Note:** This is the same underlying problem as *First Missing Positive*.

---

## Examples

### Example 1:
```
Input: nums = [1,2,0]
Output: 3
Explanation: 1 and 2 are present, 3 is the smallest missing positive.
```

### Example 2:
```
Input: nums = [3,4,-1,1]
Output: 2
Explanation: 1 is present, 2 is missing.
```

---

## Approach/Intuition

**Key Observation:** For an array of size `n`, the answer must lie in the range `[1, n+1]`. If all numbers `1..n` were present, the answer would be `n+1`; otherwise it's the smallest missing value within `1..n`.

**Optimal Approach (Index as Hash / Cyclic Placement, O(n) time, O(1) extra space):**
- Place each value `v` (where `1 <= v <= n`) at index `v-1` by swapping, so that ideally `nums[i] == i+1` for every valid slot.
- Ignore values that are `<= 0` or `> n` — they can never be "the answer" and can't be placed within bounds.
- After placing everything possible, scan the array: the first index `i` where `nums[i] != i+1` means `i+1` is the missing number.
- If every index matches, the answer is `n+1`.

**Key Insight:** Using the array itself as a hash table (via swapping into the "correct" position) avoids extra space while still achieving O(n) time, since each element is swapped into place at most once.

---

## Algorithm Steps

1. Let `n = nums.length`.
2. For each index `i` from `0` to `n-1`:
   - While `nums[i]` is in range `[1, n]` and `nums[nums[i]-1] != nums[i]` (not already correctly placed), swap `nums[i]` with `nums[nums[i]-1]`.
3. Scan the array again: for each index `i`, if `nums[i] != i+1`, return `i+1`.
4. If no mismatch is found, return `n+1`.

---

## Java Solution

```java
class Solution {
    public int firstMissingPositive(int[] nums) {
        int n = nums.length;

        // Place each value v (1 <= v <= n) at index v-1
        for (int i = 0; i < n; i++) {
            while (nums[i] > 0 && nums[i] <= n && nums[nums[i] - 1] != nums[i]) {
                swap(nums, i, nums[i] - 1);
            }
        }

        // First index where value doesn't match (i+1) reveals the missing number
        for (int i = 0; i < n; i++) {
            if (nums[i] != i + 1) {
                return i + 1;
            }
        }

        // All values 1..n are present
        return n + 1;
    }

    private void swap(int[] nums, int i, int j) {
        int temp = nums[i];
        nums[i] = nums[j];
        nums[j] = temp;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Although there's a `while` loop inside a `for` loop, each swap places at least one element into its final correct position, so the total number of swaps across the entire run is bounded by `n`.

**Space Complexity:** O(1)
- The rearrangement happens in-place; no extra hash set or array is used.

---

## Additional Notes

- **Edge Cases:**
  - Array with all negative numbers or zeros → answer is `1`.
  - Array containing exactly `1..n` in some order → answer is `n+1`.
  - Duplicate values (e.g., `[1,1]`) → handled correctly since the swap condition checks `nums[nums[i]-1] != nums[i]` to avoid infinite loops on duplicates.

- **Common Mistakes:**
  - Infinite looping when swapping duplicate values — must check that the target position doesn't already hold the correct value before swapping.
  - Using a hash set (valid but O(n) space) when the problem often expects O(1) extra space as a follow-up constraint.

- **Alternative Approaches:**
  - Hash Set: insert all positive numbers into a set, then check `1, 2, 3, ...` sequentially until one is missing — O(n) time, O(n) space, simpler to implement.
