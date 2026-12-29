# 3Sum

## Problem Description

Given an integer array `nums`, return all the triplets `[nums[i], nums[j], nums[k]]` such that `i != j`, `i != k`, and `j != k`, and `nums[i] + nums[j] + nums[k] == 0`. Notice that the solution set must not contain duplicate triplets.

**Constraints:**
- 3 <= nums.length <= 3000
- -10^5 <= nums[i] <= 10^5

---

## Examples

### Example 1:
```
Input: nums = [-1,0,1,2,-1,-4]
Output: [[-1,-1,2],[-1,0,1]]
Explanation:
nums[0] + nums[1] + nums[2] = (-1) + 0 + 1 = 0.
nums[1] + nums[2] + nums[4] = 0 + 1 + (-1) = 0.
nums[0] + nums[3] + nums[4] = (-1) + 2 + (-1) = 0.
The distinct triplets are [-1,0,1] and [-1,-1,2].
```

### Example 2:
```
Input: nums = [0,1,1]
Output: []
Explanation: The only possible triplet does not sum up to 0.
```

### Example 3:
```
Input: nums = [0,0,0]
Output: [[0,0,0]]
Explanation: The only possible triplet sums up to 0.
```

---

## Approach/Intuition

**Key Insight:** Fix one number, then use two-pointer technique to find pairs that sum to negative of fixed number.

**Strategy:**
1. Sort the array (allows us to use two pointers and skip duplicates)
2. Fix first number with loop
3. Use two pointers (left and right) to find pairs that sum to `-nums[i]`
4. Skip duplicates to avoid duplicate triplets

**Why sorting helps:**
- Enables two-pointer technique
- Makes it easy to skip duplicates
- Ensures we can move pointers efficiently

---

## Algorithm Steps

1. Sort the array
2. Loop through array with index `i` (up to length - 2):
   - Skip duplicate values for `i`
   - Set `left = i + 1`, `right = length - 1`
   - While `left < right`:
     - Calculate sum = nums[i] + nums[left] + nums[right]
     - If sum == 0: add triplet, skip duplicates, move both pointers
     - If sum < 0: move left pointer right
     - If sum > 0: move right pointer left
3. Return result list

---

## Java Solution

```java
class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();

        // Sort array to enable two-pointer technique
        Arrays.sort(nums);

        for (int i = 0; i < nums.length - 2; i++) {
            // Skip duplicates for first number
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }

            int left = i + 1;
            int right = nums.length - 1;
            int target = -nums[i];  // We need two numbers that sum to this

            while (left < right) {
                int sum = nums[left] + nums[right];

                if (sum == target) {
                    // Found a valid triplet
                    result.add(Arrays.asList(nums[i], nums[left], nums[right]));

                    // Skip duplicates for second number
                    while (left < right && nums[left] == nums[left + 1]) {
                        left++;
                    }

                    // Skip duplicates for third number
                    while (left < right && nums[right] == nums[right - 1]) {
                        right--;
                    }

                    // Move both pointers
                    left++;
                    right--;
                } else if (sum < target) {
                    left++;  // Need larger sum
                } else {
                    right--;  // Need smaller sum
                }
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n²)
- Sorting: O(n log n)
- Outer loop: O(n)
- Inner two-pointer loop: O(n)
- Total: O(n log n) + O(n²) = O(n²)

**Space Complexity:** O(1) or O(n)
- O(1) if we don't count output space
- O(n) if we count output space for result list
- Sorting may use O(log n) or O(n) depending on implementation

---

## Additional Notes

- **Edge Cases:**
  - Array with less than 3 elements
  - All same numbers
  - No valid triplets
  - Multiple duplicate triplets

- **Common Mistakes:**
  - Not sorting the array first
  - Not skipping duplicates (results in duplicate triplets)
  - Wrong boundary conditions for two pointers
  - Including same element multiple times (i, j, k must be distinct indices)

- **Why Skip Duplicates:**
  ```
  [-2, -2, 0, 0, 2, 2]
  If we don't skip:
  i=0: [-2, 0, 2]
  i=1: [-2, 0, 2] (duplicate!)
  ```

- **Optimization:**
  - Early termination: if `nums[i] > 0`, break (no more triplets possible)
  - If `nums[i] + nums[i+1] + nums[i+2] > 0`, break
  - If `nums[i] + nums[right-1] + nums[right] < 0`, continue

- **Related Problems:**
  - Two Sum
  - 4Sum
  - 3Sum Closest
  - 3Sum Smaller

- **Follow-up:**
  - What if we need to find triplets summing to a target k (not just 0)?
  - Answer: Same approach, just use `target - nums[i]` instead of `-nums[i]`
