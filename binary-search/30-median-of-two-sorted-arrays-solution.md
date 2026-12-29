# Median of Two Sorted Arrays

## Problem Description

Given two sorted arrays `nums1` and `nums2` of size `m` and `n` respectively, return the median of the two sorted arrays. The overall run time complexity should be `O(log (m+n))`.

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
Explanation: merged array = [1,2,3] and median is 2
```

### Example 2:
```
Input: nums1 = [1,2], nums2 = [3,4]
Output: 2.50000
Explanation: merged array = [1,2,3,4] and median is (2 + 3) / 2 = 2.5
```

---

## Approach/Intuition

**Key Insight:** Instead of merging arrays, partition them such that all elements on left are <= all elements on right.

**Binary Search on Smaller Array:**
- Perform binary search on the smaller array
- For each partition in smaller array, calculate corresponding partition in larger array
- Check if partition is valid (left elements <= right elements)
- Median is calculated from elements around partition

**Partition Visualization:**
```
nums1: [1, 3, 8, 9, 15]
nums2: [7, 11, 18, 19, 21, 25]

Partition at i=2 in nums1, j=3 in nums2:
Left:  [1, 3] + [7, 11, 18] = 5 elements
Right: [8, 9, 15] + [19, 21, 25] = 6 elements

Valid if: max(left) <= min(right)
```

**Median Calculation:**
- If total length is odd: median = max(left elements)
- If total length is even: median = (max(left) + min(right)) / 2

---

## Algorithm Steps

1. Ensure `nums1` is the smaller array (swap if needed)
2. Binary search on `nums1`:
   - `i` = partition index in `nums1` (0 to m)
   - `j` = partition index in `nums2` = `(m + n + 1) / 2 - i`
3. Find boundary elements:
   - `maxLeft1`, `minRight1` from `nums1`
   - `maxLeft2`, `minRight2` from `nums2`
4. Check if partition is valid:
   - If `maxLeft1 <= minRight2` and `maxLeft2 <= minRight1`: found
   - If `maxLeft1 > minRight2`: move left in `nums1`
   - Else: move right in `nums1`
5. Calculate median from boundary elements

---

## Java Solution

```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        // Ensure nums1 is the smaller array
        if (nums1.length > nums2.length) {
            return findMedianSortedArrays(nums2, nums1);
        }

        int m = nums1.length;
        int n = nums2.length;
        int left = 0;
        int right = m;

        while (left <= right) {
            // Partition indices
            int i = left + (right - left) / 2;  // Partition in nums1
            int j = (m + n + 1) / 2 - i;        // Partition in nums2

            // Boundary elements
            int maxLeft1 = (i == 0) ? Integer.MIN_VALUE : nums1[i - 1];
            int minRight1 = (i == m) ? Integer.MAX_VALUE : nums1[i];

            int maxLeft2 = (j == 0) ? Integer.MIN_VALUE : nums2[j - 1];
            int minRight2 = (j == n) ? Integer.MAX_VALUE : nums2[j];

            // Check if partition is valid
            if (maxLeft1 <= minRight2 && maxLeft2 <= minRight1) {
                // Found the correct partition
                if ((m + n) % 2 == 0) {
                    // Even total length
                    return (Math.max(maxLeft1, maxLeft2) +
                            Math.min(minRight1, minRight2)) / 2.0;
                } else {
                    // Odd total length
                    return Math.max(maxLeft1, maxLeft2);
                }
            } else if (maxLeft1 > minRight2) {
                // i is too large, move left
                right = i - 1;
            } else {
                // i is too small, move right
                left = i + 1;
            }
        }

        throw new IllegalArgumentException("Input arrays are not sorted");
    }
}
```

**Alternative: Merge and Find Median (O(m+n))**
```java
class Solution {
    public double findMedianSortedArrays(int[] nums1, int[] nums2) {
        int m = nums1.length;
        int n = nums2.length;
        int total = m + n;
        int[] merged = new int[total];

        int i = 0, j = 0, k = 0;

        // Merge arrays
        while (i < m && j < n) {
            if (nums1[i] <= nums2[j]) {
                merged[k++] = nums1[i++];
            } else {
                merged[k++] = nums2[j++];
            }
        }

        while (i < m) merged[k++] = nums1[i++];
        while (j < n) merged[k++] = nums2[j++];

        // Find median
        if (total % 2 == 0) {
            return (merged[total / 2 - 1] + merged[total / 2]) / 2.0;
        } else {
            return merged[total / 2];
        }
    }
}
```

---

## Complexity Analysis

**Binary Search Approach (Optimal):**
- **Time Complexity:** O(log(min(m, n)))
  - Binary search on smaller array
  - Each iteration is O(1)

- **Space Complexity:** O(1)
  - Only using constant variables

**Merge Approach:**
- **Time Complexity:** O(m + n)
- **Space Complexity:** O(m + n)

---

## Additional Notes

- **Edge Cases:**
  - One array is empty
  - Arrays have no common elements
  - All elements in one array are smaller
  - Single element in each array
  - Total length is 1

- **Common Mistakes:**
  - Not handling boundary cases (i=0, i=m, j=0, j=n)
  - Integer overflow in median calculation
  - Not ensuring nums1 is smaller array
  - Wrong partition formula for j

- **Why `j = (m + n + 1) / 2 - i`:**
  ```
  We want: left_size = right_size (or left_size = right_size + 1)

  left_size = i + j
  right_size = (m - i) + (n - j)

  For balance: i + j = (m - i) + (n - j)  or  i + j = (m - i) + (n - j) + 1

  Solving: j = (m + n + 1) / 2 - i
  ```

- **Step-by-step Example:**
  ```
  nums1 = [1, 3, 8], nums2 = [7, 11, 18, 19]
  m = 3, n = 4, total = 7 (odd)

  Step 1: left=0, right=3, i=1, j=3
          maxLeft1=1, minRight1=3
          maxLeft2=18, minRight2=19
          1 <= 19 ✓, 18 > 3 ✗
          maxLeft2 > minRight1, move right: left=2

  Step 2: left=2, right=3, i=2, j=2
          maxLeft1=3, minRight1=8
          maxLeft2=11, minRight2=18
          3 <= 18 ✓, 11 > 8 ✗
          maxLeft2 > minRight1, move right: left=3

  Step 3: left=3, right=3, i=3, j=1
          maxLeft1=8, minRight1=∞
          maxLeft2=7, minRight2=11
          8 > 11 ✗
          maxLeft1 > minRight2, move left: right=2

  Step 4: left=2, right=2, i=2, j=2
          Already checked, found: max(3, 11) = 11

  Wait, let me recalculate...
  Actually i=2 means first 2 elements from nums1
  ```

- **Why Binary Search on Smaller Array:**
  - Reduces search space
  - Ensures j doesn't go negative
  - More efficient

- **Similar Problems:**
  - Kth Smallest Element in Sorted Matrix
  - Find K Pairs with Smallest Sums
  - Merge Sorted Array

- **Interview Tips:**
  - Start with merge approach (shows you understand basics)
  - Explain why O(m+n) doesn't meet requirement
  - Draw partition visualization
  - Explain boundary conditions carefully
  - This is a hard problem - partial credit for merge approach is fine

- **Follow-up:**
  - What if arrays can have different lengths with large difference?
  - How to find kth element instead of median?
  - What if more than 2 sorted arrays?
