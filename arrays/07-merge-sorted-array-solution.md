# Merge Sorted Array

## Problem Description

You are given two integer arrays `nums1` and `nums2`, sorted in non-decreasing order, and two integers `m` and `n`, representing the number of elements in `nums1` and `nums2` respectively.

`nums1` has a total length of `m + n` — the first `m` elements denote the elements that should be merged, and the last `n` elements are set to `0` and should be ignored. Merge `nums2` into `nums1` so that the result is sorted in non-decreasing order, in-place.

**Constraints:**
- nums1.length == m + n
- nums2.length == n
- 0 <= m, n <= 200
- 1 <= m + n <= 200
- -10^9 <= nums1[i], nums2[j] <= 10^9

---

## Examples

### Example 1:
```
Input: nums1 = [1,2,3,0,0,0], m = 3, nums2 = [2,5,6], n = 3
Output: [1,2,2,3,5,6]
Explanation: The merged result is [1,2,2,3,5,6].
```

### Example 2:
```
Input: nums1 = [1], m = 1, nums2 = [], n = 0
Output: [1]
Explanation: nums2 is empty, so nums1 stays [1].
```

---

## Approach/Intuition

**Naive Approach:** Copy `nums2` into the tail of `nums1`, then sort the whole array — O((m+n) log(m+n)) time.

**Optimal Approach (Merge from the back):**
- Since `nums1` has extra space at the end, merging from the front would require shifting elements.
- Instead, merge from the **back**: compare the largest remaining elements of both arrays and place the bigger one at the last free slot.
- Use three pointers: `i` (last valid element of nums1), `j` (last element of nums2), `k` (last index of nums1, i.e. m+n-1).
- This avoids overwriting elements in nums1 that haven't been compared yet.

**Key Insight:** Filling from the end lets us use the already-sorted suffix of `nums1` without needing auxiliary space.

---

## Algorithm Steps

1. Initialize `i = m - 1`, `j = n - 1`, `k = m + n - 1`.
2. While `i >= 0` and `j >= 0`:
   - If `nums1[i] > nums2[j]`, place `nums1[i]` at `nums1[k]`, decrement `i` and `k`.
   - Else place `nums2[j]` at `nums1[k]`, decrement `j` and `k`.
3. If `j >= 0` still remains (leftover elements in nums2), copy them into the front of `nums1`.
4. No need to handle leftover `i` — those elements are already in place.

---

## Java Solution

```java
class Solution {
    public void merge(int[] nums1, int m, int[] nums2, int n) {
        int i = m - 1;       // last valid element in nums1
        int j = n - 1;       // last element in nums2
        int k = m + n - 1;   // last index to fill in nums1

        // Merge from the back
        while (i >= 0 && j >= 0) {
            if (nums1[i] > nums2[j]) {
                nums1[k--] = nums1[i--];
            } else {
                nums1[k--] = nums2[j--];
            }
        }

        // Copy any remaining elements from nums2
        while (j >= 0) {
            nums1[k--] = nums2[j--];
        }
        // Remaining elements in nums1 (if any) are already in correct position
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(m + n)
- Each element from both arrays is visited and placed exactly once.

**Space Complexity:** O(1)
- Merging is done in-place using the extra space already present in `nums1`.

---

## Additional Notes

- **Edge Cases:**
  - `n == 0`: nums2 is empty, nums1 remains unchanged.
  - `m == 0`: nums1's real data is empty, just copy nums2 in.
  - Duplicate values across both arrays.

- **Common Mistakes:**
  - Merging from the front, which overwrites unprocessed elements of nums1.
  - Forgetting to copy leftover elements of nums2 when nums1's elements run out first.

- **Alternative Approaches:**
  - Copy + Sort: O((m+n) log(m+n)) time, simpler but slower.
