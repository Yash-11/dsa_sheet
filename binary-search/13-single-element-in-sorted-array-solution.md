# Single Element in a Sorted Array

## Problem Description

You are given a sorted array `nums` consisting of only integers where every element appears exactly twice, except for one element which appears exactly once. Return the single element that appears only once. The algorithm must run in `O(log n)` time and `O(1)` space.

**Constraints:**
- 1 <= nums.length <= 10^5
- 0 <= nums[i] <= 10^5

---

## Examples

### Example 1:
```
Input: nums = [1,1,2,3,3,4,4,8,8]
Output: 2
```

### Example 2:
```
Input: nums = [3,3,7,7,10,11,11]
Output: 10
```

---

## Approach/Intuition

- Before the single element, pairs are aligned so that the first occurrence of each pair sits at an **even** index and the second at an **odd** index (e.g., indices 0-1, 2-3, ...).
- After the single element, this alignment flips — pairs start at **odd** indices instead.
- Binary search on this parity property: pick `mid`, and force it to an even index (if `mid` is odd, decrement it) to check the pair pattern.
  - If `nums[mid] == nums[mid + 1]`, the pairing is still "normal" up to and including `mid+1`, so the single element lies to the right: `low = mid + 2`.
  - Else, the pairing has already broken by `mid`, meaning the single element is at `mid` or to its left: `high = mid`.

**Key Insight:** The single element shifts the even/odd index pairing pattern for everything after it — binary search can exploit this shift to locate the transition point in O(log n).

---

## Algorithm Steps

1. Initialize `low = 0`, `high = n - 1`.
2. While `low < high`:
   - `mid = low + (high - low) / 2`.
   - If `mid` is odd, decrement `mid` (ensure we always compare an even-indexed element with its expected pair).
   - If `nums[mid] == nums[mid + 1]`, the single element is to the right: `low = mid + 2`.
   - Else, the single element is at `mid` or to the left: `high = mid`.
3. Return `nums[low]`.

---

## Java Solution

```java
class Solution {
    public int singleNonDuplicate(int[] nums) {
        int low = 0, high = nums.length - 1;

        while (low < high) {
            int mid = low + (high - low) / 2;

            // Ensure mid is even so nums[mid], nums[mid+1] represents an expected pair
            if (mid % 2 == 1) {
                mid--;
            }

            if (nums[mid] == nums[mid + 1]) {
                // Pairing still intact up through mid+1; single element is to the right
                low = mid + 2;
            } else {
                // Pairing already broken; single element is at mid or to the left
                high = mid;
            }
        }

        return nums[low];
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log n)
- Each iteration halves the search range.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - Single-element array → that element is the answer.
  - Single element at the very start or very end of the array.
  - All pairs before the single element, or all pairs after it.

- **Common Mistakes:**
  - Forgetting to force `mid` to an even index before comparing, which breaks the pairing logic.
  - Using XOR-based linear scan (works, but is O(n), not meeting the O(log n) requirement even though it correctly finds the answer via `nums[0] ^ nums[1] ^ ... ^ nums[n-1]`).

- **Alternative Approaches:**
  - XOR all elements together: pairs cancel out (`x ^ x = 0`), leaving only the single element — O(n) time, O(1) space, simpler but not O(log n) as required here.
