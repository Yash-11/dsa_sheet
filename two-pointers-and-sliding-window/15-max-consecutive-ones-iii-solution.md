# Max Consecutive Ones III

## Problem Description

Given a binary array `nums` and an integer `k`, return the maximum number of consecutive `1`'s in the array if you can flip at most `k` `0`'s.

**Constraints:**
- 1 <= nums.length <= 10^5
- `nums[i]` is either `0` or `1`
- 0 <= k <= nums.length

---

## Examples

### Example 1:
```
Input: nums = [1,1,1,0,0,0,1,1,1,1,0], k = 2
Output: 6
Explanation: [1,1,1,0,0,1,1,1,1,1,1]
Underlined numbers were flipped from 0 to 1. The longest subarray is underlined.
```

### Example 2:
```
Input: nums = [0,0,1,1,0,0,1,1,1,0,1,1,0,0,0,1,1,1,1], k = 3
Output: 10
Explanation: [0,0,1,1,1,1,1,1,1,1,1,1,0,0,0,1,1,1,1]
Underlined numbers were flipped from 0 to 1. The longest subarray is underlined.
```

### Example 3:
```
Input: nums = [0,0,0], k = 0
Output: 0
Explanation: No 1's exist and we cannot flip any 0's, so the longest run of 1's is 0.
```

---

## Approach/Intuition

This is the classic **variable-size sliding window** pattern. Instead of thinking "flip up to `k` zeros," reframe the problem as: **find the longest subarray that contains at most `k` zeros** (the zeros inside that window are the ones we'd flip to 1).

**Key Insight:** As we scan the array with a right pointer expanding the window, we track how many zeros are currently inside `[left, right]`. As long as that zero count is `<= k`, the window is valid and we can keep expanding. The moment the zero count exceeds `k`, the window has "too many zeros to flip" — we shrink from the left until it's valid again.

Because both pointers only ever move forward (never backward), each element is visited at most twice (once by `right`, once by `left`), giving an O(n) scan instead of the O(n·k) or O(n²) brute-force of checking every possible window.

**Why we never need to shrink the window size on record-keeping:** A subtle but common optimization is to never let the window shrink below its best-known size — instead of moving `left` back and forth, once the window becomes invalid we just slide it forward by one on each side. This still finds the correct maximum length (though the standard "shrink until valid" version below is easier to reason about and equally O(n)).

---

## Algorithm Steps

1. Initialize `left = 0`, `zeroCount = 0`, and `maxLength = 0`
2. Iterate `right` from `0` to `nums.length - 1`:
   - If `nums[right] == 0`, increment `zeroCount`
   - While `zeroCount > k` (window has more zeros than we're allowed to flip):
     - If `nums[left] == 0`, decrement `zeroCount`
     - Increment `left` (shrink window from the left)
   - Update `maxLength = max(maxLength, right - left + 1)`
3. Return `maxLength`

---

## Java Solution

**Sliding Window (Optimal)**
```java
class Solution {
    public int longestOnes(int[] nums, int k) {
        int left = 0;
        int zeroCount = 0;
        int maxLength = 0;

        for (int right = 0; right < nums.length; right++) {
            // Expand window: include nums[right]
            if (nums[right] == 0) {
                zeroCount++;
            }

            // Shrink window while it has more zeros than we're allowed to flip
            while (zeroCount > k) {
                if (nums[left] == 0) {
                    zeroCount--;
                }
                left++;
            }

            // Window [left, right] is now valid (contains at most k zeros)
            maxLength = Math.max(maxLength, right - left + 1);
        }

        return maxLength;
    }
}
```

**Brute Force (for comparison)**
```java
class Solution {
    public int longestOnes(int[] nums, int k) {
        int n = nums.length;
        int maxLength = 0;

        // Try every possible subarray
        for (int i = 0; i < n; i++) {
            int zeros = 0;
            for (int j = i; j < n; j++) {
                if (nums[j] == 0) {
                    zeros++;
                }
                if (zeros > k) {
                    break; // too many zeros, no point extending further from i
                }
                maxLength = Math.max(maxLength, j - i + 1);
            }
        }

        return maxLength;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- `right` scans the array once (n steps)
- `left` also only ever moves forward, and across the entire run it advances at most n times total
- So the total work across all iterations is O(n), not O(n²), even though there's a nested `while` loop

**Space Complexity:** O(1)
- Only a constant number of extra variables (`left`, `zeroCount`, `maxLength`) are used regardless of input size

---

## Additional Notes

- **Edge Cases:**
  - `k = 0`: equivalent to finding the longest run of consecutive 1's with no flips allowed
  - `k >= nums.length`: the entire array can be flipped to all 1's, answer is `nums.length`
  - All zeros with `k = 0`: answer is `0`
  - All ones: answer is `nums.length` regardless of `k`

- **Common Mistakes:**
  - Resetting `zeroCount` to 0 every time the window becomes invalid instead of just decrementing for the element leaving the window (loses correctness and turns the algorithm into O(n²))
  - Using `if` instead of `while` when shrinking — a single shrink step may not always be enough to make the window valid again
  - Forgetting that the window boundaries are inclusive, so length is `right - left + 1`

- **Visualization:**
  ```
  nums = [1,1,1,0,0,0,1,1,1,1,0]  (indices 0..10), k = 2

  right=5: window=[0..5], values "111000", zeroCount=3 > k → shrink left
           left advances 0→1→2→3→4, decrementing zeroCount each time a 0 leaves,
           stopping at left=4 where window=[4..5]="00", zeroCount=2 (valid)

  right=9: window=[4..9], values "001111", zeroCount=2 ≤ k → valid, length=6
           maxLength updated to 6

  right=10: nums[10]=0 → zeroCount=3 > k → shrink left to 5
            window=[5..10], values "0,1,1,1,1,0", zeroCount=2, length=6 (ties the max)

  Final answer: maxLength = 6 (matches Example 1's expected output)
  ```

- **Alternative Approaches:**
  - Prefix sums of zero counts + binary search for each `left`: O(n log n), more complex than the direct two-pointer scan
  - Same "at most k" sliding window template used in Fruit Into Baskets and Longest Substring with At Most K Distinct Characters

- **Similar Problems:**
  - Max Consecutive Ones (k = 0 special case)
  - Max Consecutive Ones II (k = 1 special case)
  - Longest Repeating Character Replacement (same pattern with character frequency instead of zero count)
  - Fruit Into Baskets

- **Follow-up:**
  - What if flips must be reported (indices of zeros flipped), not just the count? (Track `left`/`right` at the point `maxLength` was last updated)
  - What if `k` changes dynamically with queries? (Would likely need a different data structure, e.g., a segment tree over zero positions)
