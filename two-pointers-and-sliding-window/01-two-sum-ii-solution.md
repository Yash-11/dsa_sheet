# Two Sum II - Input Array Is Sorted

## Problem Description

Given a **1-indexed** array of integers `numbers` that is already **sorted in non-decreasing order**, find two numbers such that they add up to a specific `target` number. Let these two numbers be `numbers[index1]` and `numbers[index2]` where `1 <= index1 < index2 <= numbers.length`.

Return the indices of the two numbers, `index1` and `index2`, **added by one** as an integer array `[index1, index2]` of length 2.

The tests are generated such that there is **exactly one solution**. You **may not** use the same element twice.

Your solution must use only constant extra space.

**Constraints:**
- 2 <= numbers.length <= 3 * 10^4
- -1000 <= numbers[i] <= 1000
- `numbers` is sorted in non-decreasing order
- -1000 <= target <= 1000
- The tests are generated such that there is exactly one solution

---

## Examples

### Example 1:
```
Input: numbers = [2,7,11,15], target = 9
Output: [1,2]
Explanation: The sum of 2 and 7 is 9. Therefore, index1 = 1, index2 = 2. We return [1, 2].
```

### Example 2:
```
Input: numbers = [2,3,4], target = 6
Output: [1,3]
Explanation: The sum of 2 and 4 is 6. Therefore index1 = 1, index2 = 3. We return [1, 3].
```

### Example 3:
```
Input: numbers = [-1,0], target = -1
Output: [1,2]
Explanation: The sum of -1 and 0 is -1. Therefore index1 = 1, index2 = 2. We return [1, 2].
```

---

## Approach/Intuition

Because the array is **already sorted**, we don't need a hash map to find the complement in O(1) — we can exploit the ordering directly with two pointers.

**Key Insight:** Place one pointer `left` at the start and another `right` at the end of the array.
- If `numbers[left] + numbers[right]` is **too small**, the only way to increase the sum is to move `left` rightward (since the array is sorted, moving right increases the value at `left`).
- If the sum is **too large**, the only way to decrease it is to move `right` leftward.
- If the sum equals `target`, we've found our answer.

Because we move `left` forward or `right` backward on every step (never both stay still, never move away from a valid answer), we shrink the search window by exactly one element each iteration and are guaranteed to find the unique pair (if it exists) without ever needing extra space.

**Why this works (and why sorting matters):** In an unsorted array we'd need a hash set to remember "have I seen `target - x` before?" in O(n) time/space. Here, sortedness lets us reason monotonically about the sum as pointers move, replacing the hash set with O(1) space.

---

## Algorithm Steps

1. Initialize `left = 0` and `right = numbers.length - 1`
2. While `left < right`:
   - Compute `sum = numbers[left] + numbers[right]`
   - If `sum == target`, return `[left + 1, right + 1]` (convert to 1-indexed)
   - If `sum < target`, increment `left` (need a bigger sum)
   - If `sum > target`, decrement `right` (need a smaller sum)
3. The problem guarantees a solution exists, so the loop always returns before pointers cross

---

## Java Solution

**Two-Pointer Approach (Optimal)**
```java
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        int left = 0;
        int right = numbers.length - 1;

        while (left < right) {
            int sum = numbers[left] + numbers[right];

            if (sum == target) {
                // Convert to 1-indexed as required by the problem
                return new int[]{left + 1, right + 1};
            } else if (sum < target) {
                left++;   // Need a larger sum, move left pointer right
            } else {
                right--;  // Need a smaller sum, move right pointer left
            }
        }

        // Guaranteed by problem constraints to always find a pair
        return new int[]{-1, -1};
    }
}
```

**Brute Force (for comparison)**
```java
class Solution {
    public int[] twoSum(int[] numbers, int target) {
        for (int i = 0; i < numbers.length; i++) {
            for (int j = i + 1; j < numbers.length; j++) {
                if (numbers[i] + numbers[j] == target) {
                    return new int[]{i + 1, j + 1};
                }
            }
        }
        return new int[]{-1, -1};
    }
}
```

**Hash Map Approach (works even if unsorted, but uses extra space)**
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int[] twoSum(int[] numbers, int target) {
        Map<Integer, Integer> seen = new HashMap<>(); // value -> index

        for (int i = 0; i < numbers.length; i++) {
            int complement = target - numbers[i];
            if (seen.containsKey(complement)) {
                return new int[]{seen.get(complement) + 1, i + 1};
            }
            seen.put(numbers[i], i);
        }

        return new int[]{-1, -1};
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each iteration moves `left` forward or `right` backward, so the pointers can move a combined total of at most `n` times before they meet

**Space Complexity:** O(1)
- Only two integer pointers are used; no auxiliary data structures — this is the key requirement the problem asks for (unlike the unsorted Two Sum, which needs O(n) hash map space)

---

## Additional Notes

- **Edge Cases:**
  - Array of exactly two elements (the only possible pair)
  - Negative numbers in the array (e.g., `[-1, 0]`)
  - Target achieved using the first and last elements
  - Duplicate values in the array (e.g., `[3, 3]`, target `6`)

- **Common Mistakes:**
  - Forgetting to convert 0-indexed positions to 1-indexed before returning
  - Using `left <= right` instead of `left < right`, which could reuse the same element twice
  - Applying a hash-set solution when the problem explicitly asks for O(1) space — misses the intent of the exercise
  - Not realizing the array being sorted is what enables the two-pointer trick — this same code will NOT work correctly if the input isn't sorted

- **Visualization:**
  ```
  numbers = [2, 7, 11, 15], target = 9

  Step 1: left=0(2), right=3(15), sum=17 > 9 → right--
  Step 2: left=0(2), right=2(11), sum=13 > 9 → right--
  Step 3: left=0(2), right=1(7),  sum=9 == 9 → return [1, 2]
  ```

- **Alternative Approaches:**
  - Hash map lookup: O(n) time, O(n) space — necessary for the *unsorted* version (LeetCode's original "Two Sum")
  - Binary search for each element's complement: O(n log n) time, O(1) space — works but is asymptotically worse than the two-pointer scan

- **Similar Problems:**
  - Two Sum (unsorted array version)
  - 3Sum
  - 4Sum
  - Two Sum IV - Input is a BST

- **Follow-up:**
  - What if the array could contain duplicate answers, and we need all pairs, not just one? (Would need to skip duplicates while scanning, similar to 3Sum)
  - What if the array is not sorted and cannot be sorted (order matters for the original indices)? (Falls back to the hash map approach)
