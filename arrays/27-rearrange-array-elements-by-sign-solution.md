# Rearrange Array Elements by Sign

## Problem Description

You are given an array `nums` of size `n` containing an **equal** number of positive and negative integers. Rearrange the array so that positive and negative numbers alternate, starting with a positive number, while preserving the relative order of positive numbers among themselves and negative numbers among themselves.

**Constraints:**
- 2 <= nums.length <= 2 * 10^5
- nums.length is even
- 1 <= |nums[i]| <= 10^5
- nums consists of an equal number of positive and negative integers
- No element is `0`

---

## Examples

### Example 1:
```
Input: nums = [3,1,-2,-5,2,-4]
Output: [3,-2,1,-5,2,-4]
Explanation: Positives [3,1,2] and negatives [-2,-5,-4] each keep their relative order, alternating starting with positive.
```

### Example 2:
```
Input: nums = [-1,1]
Output: [1,-1]
```

---

## Approach/Intuition

**Naive Approach:** Separate into two lists (positives, negatives), then merge alternately into a new array — O(n) time, O(n) space, two passes plus a merge.

**Optimal Approach (Single Pass, O(n) space, O(n) time):**
- Since positives and negatives are equal in count and must alternate starting with positive, in the final array all even indices (0, 2, 4, ...) hold positives (in original relative order) and all odd indices (1, 3, 5, ...) hold negatives (in original relative order).
- Traverse the input once; maintain two separate index pointers, `posIndex = 0` and `negIndex = 1`.
- Place each positive number at `result[posIndex]` and advance `posIndex += 2`; place each negative number at `result[negIndex]` and advance `negIndex += 2`.

**Key Insight:** Because the counts are guaranteed equal, we know exactly which output slots (even vs. odd) belong to positives vs. negatives — this lets us fill a result array in a single pass instead of building two lists and merging.

---

## Algorithm Steps

1. Create a result array of size `n`.
2. Initialize `posIndex = 0`, `negIndex = 1`.
3. Traverse `nums`:
   - If the current number is positive, place it at `result[posIndex]`, then `posIndex += 2`.
   - If negative, place it at `result[negIndex]`, then `negIndex += 2`.
4. Return `result`.

---

## Java Solution

```java
class Solution {
    public int[] rearrangeArray(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        int posIndex = 0, negIndex = 1;

        for (int num : nums) {
            if (num > 0) {
                result[posIndex] = num;
                posIndex += 2;
            } else {
                result[negIndex] = num;
                negIndex += 2;
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass over the input array.

**Space Complexity:** O(n)
- A new result array of the same size is allocated (rearranging in-place while preserving both relative orders is not generally possible without extra space).

---

## Additional Notes

- **Edge Cases:**
  - Smallest valid input: `nums.length == 2` with one positive and one negative.
  - Input already alternating correctly.

- **Common Mistakes:**
  - Assuming unequal counts of positives/negatives (problem guarantees equal counts; a general version would need to append leftover elements at the end).
  - Losing relative order by sorting or using a data structure that doesn't preserve insertion order.

- **Alternative Approaches:**
  - Two-list-then-merge: collect positives and negatives into separate lists, then interleave them — same complexity but uses more intermediate memory.
