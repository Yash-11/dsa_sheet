# 4Sum

## Problem Description

Given an array `nums` of `n` integers and an integer `target`, return all unique quadruplets `[nums[a], nums[b], nums[c], nums[d]]` such that:
- `a`, `b`, `c`, `d` are distinct indices
- `nums[a] + nums[b] + nums[c] + nums[d] == target`

The result must not contain duplicate quadruplets.

**Constraints:**
- 1 <= nums.length <= 200
- -10^9 <= nums[i] <= 10^9
- -10^9 <= target <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [1,0,-1,0,-2,2], target = 0
Output: [[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]
```

### Example 2:
```
Input: nums = [2,2,2,2,2], target = 8
Output: [[2,2,2,2]]
```

---

## Approach/Intuition

This is a generalization of 3Sum: fix two elements with nested loops, then use the two-pointer technique on the remaining sorted subarray for the last two elements.

- Sort the array first — this enables the two-pointer technique and makes duplicate-skipping straightforward.
- Fix the first two numbers with two nested loops (`i` and `j`).
- For the remaining window, use `left` and `right` pointers moving toward each other to find pairs that complete the target sum.
- Skip over duplicate values at every level (`i`, `j`, `left`, `right`) to avoid duplicate quadruplets in the result.
- Use `long` for the running sum to avoid integer overflow when adding up to four `10^9`-magnitude values.

**Key Insight:** Sorting + fixing outer indices + two pointers reduces what would be an O(n⁴) brute force to O(n³).

---

## Algorithm Steps

1. Sort `nums`.
2. Loop `i` from `0` to `n-4`, skipping duplicate values of `nums[i]`.
3. Loop `j` from `i+1` to `n-3`, skipping duplicate values of `nums[j]`.
4. Set `left = j+1`, `right = n-1`.
5. While `left < right`:
   - Compute `sum = nums[i] + nums[j] + nums[left] + nums[right]` (as `long`).
   - If `sum == target`, record the quadruplet, then move `left` and `right` inward while skipping duplicates.
   - If `sum < target`, move `left` right.
   - If `sum > target`, move `right` left.
6. Return the collected list of quadruplets.

---

## Java Solution

```java
import java.util.*;

class Solution {
    public List<List<Integer>> fourSum(int[] nums, int target) {
        List<List<Integer>> result = new ArrayList<>();
        int n = nums.length;
        if (n < 4) return result;

        Arrays.sort(nums);

        for (int i = 0; i < n - 3; i++) {
            if (i > 0 && nums[i] == nums[i - 1]) continue; // skip duplicate i

            for (int j = i + 1; j < n - 2; j++) {
                if (j > i + 1 && nums[j] == nums[j - 1]) continue; // skip duplicate j

                int left = j + 1, right = n - 1;
                while (left < right) {
                    long sum = (long) nums[i] + nums[j] + nums[left] + nums[right];

                    if (sum == target) {
                        result.add(Arrays.asList(nums[i], nums[j], nums[left], nums[right]));
                        left++;
                        right--;
                        // skip duplicates for left and right
                        while (left < right && nums[left] == nums[left - 1]) left++;
                        while (left < right && nums[right] == nums[right + 1]) right--;
                    } else if (sum < target) {
                        left++;
                    } else {
                        right--;
                    }
                }
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n³)
- Two nested loops (O(n²)) combined with a linear two-pointer scan (O(n)).

**Space Complexity:** O(1) extra (excluding the output list)
- Sorting may use O(log n) space; the output itself is not counted toward auxiliary space.

---

## Additional Notes

- **Edge Cases:**
  - Array with fewer than 4 elements → return empty list.
  - All elements identical and target matches 4× that value.
  - Very large/small values requiring `long` arithmetic to avoid overflow.

- **Common Mistakes:**
  - Using `int` for the sum, causing overflow with extreme values.
  - Forgetting to skip duplicates at all four pointer levels, producing duplicate quadruplets.

- **Alternative Approaches:**
  - Generalized k-Sum recursion: reduces k-Sum to (k-1)-Sum recursively until reaching 2Sum with two pointers — cleaner for generalizing beyond 4Sum.
