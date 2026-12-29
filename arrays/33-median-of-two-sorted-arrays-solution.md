# Median of Two Sorted Arrays

## Problem Description

Given two sorted arrays `nums1` and `nums2` of sizes `m` and `n` respectively, return the median of the two sorted arrays combined. The overall run time complexity should be `O(log(m+n))`.

**Constraints:**
- nums1.length == m
- nums2.length == n
- 0 <= m <= 1000
- 0 <= n <= 1000
- 1 <= m + n <= 2000
- -10^6 <= nums1[i], nums2[i] <= 10^6

---

## Examples

### Example 1:
```
Input: nums1 = [1,3], nums2 = [2]
Output: 2.00000
Explanation: Merged array = [1,2,3], median is 2.
```

### Example 2:
```
Input: nums1 = [1,2], nums2 = [3,4]
Output: 2.50000
Explanation: Merged array = [1,2,3,4], median is (2+3)/2 = 2.5.
```

---

## Approach/Intuition

**Naive Approach:** Merge both arrays and find the median directly — O(m+n) time.

**Optimal Approach (Binary Search on the Smaller Array, O(log(min(m,n)))):**
- The median splits the combined array into a left half and a right half of (nearly) equal size.
- Binary search on how many elements to take from the smaller array (`nums1`), call it `cut1`. The remaining elements needed from the left half come from `nums2`: `cut2 = (m+n+1)/2 - cut1`.
- We want: `max(left of nums1) <= min(right of nums2)` AND `max(left of nums2) <= min(right of nums1)`.
- If not satisfied, adjust the binary search range on `cut1`: if `nums1's left max > nums2's right min`, we took too many from nums1, so move the binary search left; otherwise move right.
- Once the correct partition is found:
  - If `(m+n)` is odd, the median is `max(left parts)`.
  - If even, the median is `(max(left parts) + min(right parts)) / 2.0`.
- Always binary search on the smaller array to guarantee O(log(min(m,n))) time and valid index ranges.

**Key Insight:** We don't need to actually merge — we only need to find the correct partition point via binary search, using boundary comparisons to validate a candidate partition in O(1).

---

## Algorithm Steps

1. Ensure `nums1` is the smaller array (swap if necessary).
2. Binary search `cut1` in range `[0, m]`.
3. Compute `cut2 = (m + n + 1) / 2 - cut1`.
4. Define boundary values:
   - `left1 = (cut1 == 0) ? -INF : nums1[cut1-1]`, `right1 = (cut1 == m) ? +INF : nums1[cut1]`.
   - `left2 = (cut2 == 0) ? -INF : nums2[cut2-1]`, `right2 = (cut2 == n) ? +INF : nums2[cut2]`.
5. If `left1 <= right2` and `left2 <= right1`, the partition is correct:
   - If total length is odd, return `max(left1, left2)`.
   - Else return `(max(left1, left2) + min(right1, right2)) / 2.0`.
6. If `left1 > right2`, move `cut1` left (`high = cut1 - 1`).
7. Else move `cut1` right (`low = cut1 + 1`).

---

## Java Solution

```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        // Ensure nums1 is the smaller array for O(log(min(m,n))) binary search
        if (nums1.length > nums2.length) {
            return findMedianSortedArrays(nums2, nums1);
        }

        int m = nums1.length, n = nums2.length;
        int low = 0, high = m;
        int half = (m + n + 1) / 2;

        while (low <= high) {
            int cut1 = (low + high) / 2;
            int cut2 = half - cut1;

            int left1 = (cut1 == 0) ? Integer.MIN_VALUE : nums1[cut1 - 1];
            int right1 = (cut1 == m) ? Integer.MAX_VALUE : nums1[cut1];
            int left2 = (cut2 == 0) ? Integer.MIN_VALUE : nums2[cut2 - 1];
            int right2 = (cut2 == n) ? Integer.MAX_VALUE : nums2[cut2];

            if (left1 <= right2 && left2 <= right1) {
                // Correct partition found
                if ((m + n) % 2 == 0) {
                    return (Math.max(left1, left2) + Math.min(right1, right2)) / 2.0;
                } else {
                    return Math.max(left1, left2);
                }
            } else if (left1 > right2) {
                high = cut1 - 1; // took too many from nums1, shift left
            } else {
                low = cut1 + 1;  // took too few from nums1, shift right
            }
        }

        throw new IllegalArgumentException("Input arrays are not sorted");
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log(min(m, n)))
- Binary search runs over the smaller array's index range.

**Space Complexity:** O(1)
- Only a few variables are used; no auxiliary arrays.

---

## Additional Notes

- **Edge Cases:**
  - One array is empty → median is simply the median of the other array (handled naturally since cut1/cut2 boundaries collapse to sentinels).
  - Arrays of very different sizes.
  - Duplicate values across both arrays.

- **Common Mistakes:**
  - Binary searching on the larger array, which can lead to invalid `cut2` values (negative or out of range).
  - Forgetting to use `Integer.MIN_VALUE`/`MAX_VALUE` sentinels for out-of-range partition boundaries.
  - Off-by-one errors in computing `half = (m+n+1)/2`.

- **Alternative Approaches:**
  - Merge and pick the middle: O(m+n) time, O(1) space with a two-pointer merge that stops once the median position is reached — simpler to reason about but doesn't meet the O(log(m+n)) requirement.
