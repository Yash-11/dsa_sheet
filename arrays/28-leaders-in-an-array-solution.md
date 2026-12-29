# Leaders in an Array

## Problem Description

Given an array `nums`, an element is called a **leader** if it is strictly greater than all elements to its right. The rightmost element is always a leader. Return all leaders in the order they appear in the array.

**Constraints:**
- 1 <= nums.length <= 10^5
- -10^9 <= nums[i] <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [16,17,4,3,5,2]
Output: [17,5,2]
Explanation: 17 > all elements to its right (4,3,5,2); 5 > (2); 2 is the last element.
```

### Example 2:
```
Input: nums = [1,2,3,4,0]
Output: [4,0]
Explanation: Only 4 and 0 have nothing greater to their right.
```

---

## Approach/Intuition

**Brute Force:** For each element, scan all elements to its right and check if it's greater than all of them — O(n²) time.

**Optimal Approach (Right-to-Left Scan):**
- Traverse the array from right to left while maintaining `maxSoFar`, the maximum value seen so far (from the right).
- The rightmost element is always a leader (nothing to its right).
- An element is a leader if and only if it is strictly greater than `maxSoFar` (the max of everything to its right).
- Update `maxSoFar` after processing each element, then reverse the collected leaders at the end (since we collect them right-to-left but must output left-to-right).

**Key Insight:** By scanning from the right, we only need to track a single running maximum instead of re-scanning the suffix for every element.

---

## Algorithm Steps

1. Initialize an empty list `leaders` and `maxSoFar = Integer.MIN_VALUE`.
2. Traverse `nums` from the last index to the first:
   - If `nums[i] > maxSoFar`, it's a leader: add it to `leaders` and update `maxSoFar = nums[i]`.
3. Reverse `leaders` to restore left-to-right order.
4. Return `leaders`.

---

## Java Solution

```java
import java.util.*;

class Solution {
    public List<Integer> leaders(int[] nums) {
        List<Integer> leaders = new ArrayList<>();
        int maxSoFar = Integer.MIN_VALUE;

        // Traverse from right to left
        for (int i = nums.length - 1; i >= 0; i--) {
            if (nums[i] > maxSoFar) {
                leaders.add(nums[i]);
                maxSoFar = nums[i];
            }
        }

        Collections.reverse(leaders); // restore original left-to-right order
        return leaders;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- One right-to-left pass plus a reversal of the result, both linear.

**Space Complexity:** O(1) extra (excluding the output list)
- Only a single running maximum variable is tracked.

---

## Additional Notes

- **Edge Cases:**
  - Single-element array → that element is the only (and always a) leader.
  - Strictly decreasing array → every element is a leader.
  - Strictly increasing array → only the last element is a leader.

- **Common Mistakes:**
  - Using `>=` instead of `>`, which would incorrectly treat equal-valued duplicates to the right as still being a leader.
  - Forgetting to reverse the result after collecting leaders right-to-left.

- **Alternative Approaches:**
  - Precompute a suffix-max array, then scan left to right comparing each element to the suffix max at the next index — same O(n) complexity but uses O(n) extra space instead of O(1).
