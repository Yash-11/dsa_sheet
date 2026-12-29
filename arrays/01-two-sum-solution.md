# Two Sum

## Problem Description

Given an array of integers `nums` and an integer `target`, return indices of the two numbers such that they add up to `target`. You may assume that each input would have exactly one solution, and you may not use the same element twice. You can return the answer in any order.

**Constraints:**
- 2 <= nums.length <= 10^4
- -10^9 <= nums[i] <= 10^9
- -10^9 <= target <= 10^9
- Only one valid answer exists

---

## Examples

### Example 1:
```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: Because nums[0] + nums[1] == 9, we return [0, 1].
```

### Example 2:
```
Input: nums = [3,2,4], target = 6
Output: [1,2]
Explanation: nums[1] + nums[2] == 6, so return [1, 2].
```

### Example 3:
```
Input: nums = [3,3], target = 6
Output: [0,1]
Explanation: Both elements at index 0 and 1 sum to 6.
```

---

## Approach/Intuition

**Brute Force Approach:** Check every pair of numbers - this takes O(n²) time.

**Optimal Approach (Hash Map):**
- For each number, we need to find if `target - current_number` exists in the array
- Use a hash map to store numbers we've seen and their indices
- For each element, check if `target - nums[i]` exists in the hash map
- If it exists, we found our pair; if not, add current element to hash map

**Key Insight:** Trading space for time - using O(n) extra space to reduce time from O(n²) to O(n).

---

## Algorithm Steps

1. Create a hash map to store number -> index mapping
2. Iterate through the array
3. For each element, calculate `complement = target - nums[i]`
4. Check if complement exists in hash map
5. If yes, return [map.get(complement), i]
6. If no, add current element and its index to hash map
7. Continue until pair is found

---

## Java Solution

```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        // Hash map to store number and its index
        Map<Integer, Integer> map = new HashMap<>();

        // Iterate through array
        for (int i = 0; i < nums.length; i++) {
            // Calculate complement
            int complement = target - nums[i];

            // Check if complement exists in map
            if (map.containsKey(complement)) {
                // Found the pair, return indices
                return new int[] {map.get(complement), i};
            }

            // Add current number and index to map
            map.put(nums[i], i);
        }

        // No solution found (shouldn't reach here given constraints)
        return new int[] {};
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- We traverse the array once (n elements)
- Hash map lookup and insertion are O(1) on average
- Total: O(n)

**Space Complexity:** O(n)
- In worst case, we store n-1 elements in hash map before finding the answer
- Hash map space: O(n)

---

## Additional Notes

- **Edge Cases:**
  - Array with exactly 2 elements (minimum size)
  - Negative numbers in array
  - Target is negative
  - Same number used twice (different indices)

- **Common Mistakes:**
  - Using the same element twice (check `i != j`)
  - Not checking if element exists in map before accessing
  - Sorting the array first (this changes indices)

- **Alternative Approaches:**
  - Brute Force: O(n²) time, O(1) space - nested loops
  - Two Pointer: Only works if array is sorted, but sorting changes indices
