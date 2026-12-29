# Rotate Array by K places

## Problem Description

Given an integer array `nums`, rotate the array to the right by `k` steps, where `k` is non-negative. Do this in-place.

**Constraints:**
- 1 <= nums.length <= 10^5
- -2^31 <= nums[i] <= 2^31 - 1
- 0 <= k <= 10^5

---

## Examples

### Example 1:
```
Input: nums = [1,2,3,4,5,6,7], k = 3
Output: [5,6,7,1,2,3,4]
Explanation: Rotate right by 3 steps.
```

### Example 2:
```
Input: nums = [-1,-100,3,99], k = 2
Output: [3,99,-1,-100]
```

---

## Approach/Intuition

**Naive Approach:** Rotate one step at a time, `k` times — O(n·k) time.

**Extra Array Approach:** Place each element `nums[i]` at position `(i + k) % n` in a new array, then copy back — O(n) time, O(n) space.

**Optimal Approach (Reversal Algorithm, in-place O(1) space):**
- Normalize `k = k % n` (rotating by n is a no-op).
- Reverse the entire array.
- Reverse the first `k` elements.
- Reverse the remaining `n - k` elements.

**Why this works:** Reversing the whole array puts the last `k` elements at the front but in reversed order, and the first `n-k` elements at the back, also reversed. Reversing each of those two segments individually restores their correct internal order while keeping them in their new (rotated) positions.

---

## Algorithm Steps

1. Compute `k = k % n` to handle `k >= n`.
2. Reverse the entire array `nums[0..n-1]`.
3. Reverse the subarray `nums[0..k-1]`.
4. Reverse the subarray `nums[k..n-1]`.

---

## Java Solution

```java
class Solution {
    public void rotate(int[] nums, int k) {
        int n = nums.length;
        k = k % n; // handle k larger than array length

        reverse(nums, 0, n - 1);   // reverse whole array
        reverse(nums, 0, k - 1);   // reverse first k elements
        reverse(nums, k, n - 1);   // reverse remaining elements
    }

    private void reverse(int[] nums, int left, int right) {
        while (left < right) {
            int temp = nums[left];
            nums[left] = nums[right];
            nums[right] = temp;
            left++;
            right--;
        }
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each reversal touches its range once; combined, every element is moved a constant number of times.

**Space Complexity:** O(1)
- All reversals happen in-place.

---

## Additional Notes

- **Edge Cases:**
  - `k = 0` or `k` is a multiple of `n` → array is unchanged after `k % n`.
  - `k > n` → normalized correctly via modulo.
  - Single-element array → rotation is a no-op.

- **Common Mistakes:**
  - Forgetting to take `k % n`, causing unnecessary or out-of-bounds work when `k >= n`.
  - Reversing in the wrong order (e.g., reversing the two halves before reversing the whole array) — the order matters for this specific technique.

- **Alternative Approaches:**
  - Cyclic replacements: move each element directly to its final position using cycle detection, handling `gcd(n, k)` cycles — O(n) time, O(1) space, but trickier to implement correctly.
