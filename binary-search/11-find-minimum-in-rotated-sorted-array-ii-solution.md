# Find Minimum in Rotated Sorted Array II (with duplicates)

## Problem Description

Suppose an array of length `n` sorted in ascending order is rotated between 1 and n times. The array may contain **duplicates**. Given the rotated sorted array `nums`, return the minimum element.

**Constraints:**
- 1 <= n <= 5000
- -5000 <= nums[i] <= 5000
- `nums` is sorted and rotated between 1 and n times

---

## Examples

### Example 1:
```
Input: nums = [1,3,5]
Output: 1
Explanation: Original array was not effectively rotated (or rotated by its full length).
```

### Example 2:
```
Input: nums = [2,2,2,0,1]
Output: 0
```

---

## Approach/Intuition

- Similar to the no-duplicates version, but duplicates create ambiguity when `nums[mid] == nums[high]` — we can't tell which side the minimum lies on.
- Use binary search comparing `nums[mid]` to `nums[high]`:
  - If `nums[mid] > nums[high]`, minimum is strictly in the right half: `low = mid + 1`.
  - If `nums[mid] < nums[high]`, minimum is at `mid` or in the left half: `high = mid`.
  - If `nums[mid] == nums[high]`, we cannot determine which side is safe to discard, so we conservatively shrink the range by `high--` (since `nums[high]` is a duplicate of `nums[mid]`, discarding it doesn't lose the minimum).

**Key Insight:** The `nums[mid] == nums[high]` case is the only difference from the unique-elements version, and it's resolved by simply shrinking `high` by one instead of jumping — this keeps correctness at the cost of worst-case O(n) time.

---

## Algorithm Steps

1. Initialize `low = 0`, `high = n - 1`.
2. While `low < high`:
   - `mid = low + (high - low) / 2`.
   - If `nums[mid] > nums[high]`, `low = mid + 1`.
   - Else if `nums[mid] < nums[high]`, `high = mid`.
   - Else (`nums[mid] == nums[high]`), `high--`.
3. Return `nums[low]`.

---

## Java Solution

```java
class Solution {
    public int findMin(int[] nums) {
        int low = 0, high = nums.length - 1;

        while (low < high) {
            int mid = low + (high - low) / 2;

            if (nums[mid] > nums[high]) {
                low = mid + 1; // minimum is strictly to the right
            } else if (nums[mid] < nums[high]) {
                high = mid;    // minimum is mid or to the left
            } else {
                high--; // nums[mid] == nums[high], safely shrink the ambiguous duplicate
            }
        }

        return nums[low];
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(log n) average, O(n) worst case
- Worst case occurs with many duplicates (e.g., all elements equal), forcing the `high--` shrink each step.

**Space Complexity:** O(1)
- Only a constant number of variables are used.

---

## Additional Notes

- **Edge Cases:**
  - All elements identical → the array has no unique minimum position, but the value returned is still correct; time degrades to O(n).
  - Array not effectively rotated.
  - Single-element array.

- **Common Mistakes:**
  - Decrementing `low` instead of `high` in the ambiguous case, or vice versa — must shrink from the side being compared against (`high`) to avoid discarding the actual minimum.
  - Applying the no-duplicates logic directly, which fails when `nums[mid] == nums[high]` gives no directional information.

- **Alternative Approaches:**
  - Linear scan: O(n) time, O(1) space — no worse than the true worst case of the binary search approach, and simpler to write when duplicates are expected to be common.
