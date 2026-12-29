# Count Inversions (merge sort based)

## Problem Description

Given an array `nums` of `n` integers, count the number of **inversions**. An inversion is a pair of indices `(i, j)` such that `i < j` and `nums[i] > nums[j]`.

**Constraints:**
- 1 <= nums.length <= 10^5
- -10^9 <= nums[i] <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [2,4,1,3,5]
Output: 3
Explanation: Inversions are (2,1), (4,1), (4,3).
```

### Example 2:
```
Input: nums = [1,2,3]
Output: 0
Explanation: The array is already sorted, no inversions.
```

---

## Approach/Intuition

**Brute Force:** Check every pair `(i, j)` with `i < j` — O(n²) time.

**Optimal Approach (Modified Merge Sort, O(n log n)):**
- Inversions naturally show up while merging two sorted halves: if we're merging `left[]` and `right[]`, and we pick `right[j]` before `left[i]` (because `right[j] < left[i]`), then `left[i]` and **every remaining element** in `left[]` from `i` onward form inversions with `right[j]`, since `left` is already sorted.
- So during the merge step, whenever an element from the right half is placed before an element from the left half, add `(mid - i + 1)` (the count of remaining left-half elements) to the inversion count.
- Recursively count inversions in the left half, the right half, and the cross-inversions found during merging.

**Key Insight:** Merge sort already compares elements across the two halves in sorted order — we piggyback on that comparison to count cross-inversions in O(n) per merge level, giving O(n log n) overall instead of O(n²).

---

## Algorithm Steps

1. If the array has 0 or 1 elements, return 0 inversions.
2. Split the array into `left` half and `right` half; recursively count inversions in each.
3. Merge the two sorted halves back together:
   - Use two pointers `i` (left) and `j` (right).
   - If `left[i] <= right[j]`, place `left[i]` and advance `i`.
   - Else, place `right[j]`, advance `j`, and add `(mid - i + 1)` to the inversion count (all remaining elements in left from `i` to `mid` are greater than `right[j]`).
4. Sum: inversions in left + inversions in right + cross-inversions from the merge step.

---

## Java Solution

```java
class Solution {
    public long countInversions(int[] nums) {
        int[] temp = new int[nums.length];
        return mergeSortAndCount(nums, temp, 0, nums.length - 1);
    }

    private long mergeSortAndCount(int[] nums, int[] temp, int left, int right) {
        long count = 0;
        if (left < right) {
            int mid = left + (right - left) / 2;

            count += mergeSortAndCount(nums, temp, left, mid);
            count += mergeSortAndCount(nums, temp, mid + 1, right);
            count += merge(nums, temp, left, mid, right);
        }
        return count;
    }

    private long merge(int[] nums, int[] temp, int left, int mid, int right) {
        int i = left, j = mid + 1, k = left;
        long inversions = 0;

        while (i <= mid && j <= right) {
            if (nums[i] <= nums[j]) {
                temp[k++] = nums[i++];
            } else {
                // nums[i..mid] are all greater than nums[j] (left half is sorted)
                inversions += (mid - i + 1);
                temp[k++] = nums[j++];
            }
        }

        while (i <= mid) temp[k++] = nums[i++];
        while (j <= right) temp[k++] = nums[j++];

        // Copy merged (sorted) segment back into original array
        for (int p = left; p <= right; p++) {
            nums[p] = temp[p];
        }

        return inversions;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Standard merge sort recurrence: `T(n) = 2T(n/2) + O(n)`.

**Space Complexity:** O(n)
- A temporary array of size `n` is used for merging (reused across recursive calls).

---

## Additional Notes

- **Edge Cases:**
  - Already sorted array → 0 inversions.
  - Reverse sorted array → maximum possible inversions, `n*(n-1)/2`.
  - Array with duplicate values (`nums[i] <= nums[j]` treats equal values as not forming an inversion, matching the strict `>` definition).

- **Common Mistakes:**
  - Using `int` instead of `long` for the inversion count — for `n = 10^5`, the maximum count (~5×10^9) overflows a 32-bit integer.
  - Forgetting to copy the merged segment back into the original array, corrupting subsequent recursive merges.

- **Alternative Approaches:**
  - Binary Indexed Tree (Fenwick Tree) with coordinate compression: process elements right to left, querying/updating counts of smaller elements seen so far — also O(n log n), useful when inversions need to be computed alongside other range-query operations.
