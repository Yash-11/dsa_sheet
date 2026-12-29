# 3Sum

## Problem Description

Given an integer array `nums`, return all the triplets `[nums[i], nums[j], nums[k]]` such that `i != j`, `i != k`, and `j != k`, and `nums[i] + nums[j] + nums[k] == 0`.

Notice that the solution set must **not contain duplicate triplets**.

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
nums[0] + nums[1] + nums[2] = (-1) + 0 + 1 = 0
nums[1] + nums[2] + nums[4] = 0 + 1 + (-1) = 0
nums[0] + nums[3] + nums[4] = (-1) + 2 + (-1) = 0
The distinct triplets are [-1,0,1] and [-1,-1,2].
Notice that the order of the output and the order of the triplets does not matter.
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

3Sum is essentially "Two Sum II" wrapped in an outer loop, once we **sort the array first**.

**Key Insight:** Fix one number `nums[i]` and reduce the problem to finding two other numbers that sum to `-nums[i]` — exactly the Two Sum II problem on the remaining sorted sub-array. Sorting is what makes the two-pointer narrowing valid, and it also makes duplicate triplets trivial to skip because equal values become adjacent.

**Why sort first:**
1. It enables the two-pointer technique for the inner search (same logic as Two Sum II).
2. It lets us break early once `nums[i] > 0` (three sorted non-negative numbers can never sum to zero unless all are zero, and any further `i` will only be larger).
3. It groups duplicate values together, so we can skip repeats with a simple `while` check instead of a hash set.

**Avoiding duplicate triplets:** After sorting, if the current outer element equals the previous one we already tried, skip it — any triplet starting with it would have been found already. The same logic applies inside the two-pointer scan: after finding a valid triplet, skip over any repeated values at both `left` and `right` before continuing.

---

## Algorithm Steps

1. Sort `nums` in ascending order
2. For each index `i` from `0` to `n - 3`:
   - If `nums[i] > 0`, break — no further triplet can sum to zero
   - If `i > 0 && nums[i] == nums[i - 1]`, skip (avoid duplicate triplets starting with the same value)
   - Set `left = i + 1`, `right = n - 1`
   - While `left < right`:
     - Compute `sum = nums[i] + nums[left] + nums[right]`
     - If `sum == 0`: record the triplet, then advance `left` and retreat `right`, skipping any duplicate values at each side
     - If `sum < 0`: increment `left` (need a larger sum)
     - If `sum > 0`: decrement `right` (need a smaller sum)
3. Return the list of collected triplets

---

## Java Solution

**Two-Pointer Approach (Optimal)**
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        List<List<Integer>> result = new ArrayList<>();
        Arrays.sort(nums);  // Sorting enables two-pointer narrowing + duplicate skipping
        int n = nums.length;

        for (int i = 0; i < n - 2; i++) {
            // Smallest number in the triplet is already positive -> no zero sum possible
            if (nums[i] > 0) {
                break;
            }

            // Skip duplicate values for the first element of the triplet
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }

            int left = i + 1;
            int right = n - 1;

            while (left < right) {
                int sum = nums[i] + nums[left] + nums[right];

                if (sum == 0) {
                    result.add(Arrays.asList(nums[i], nums[left], nums[right]));

                    // Skip duplicates for the second element
                    while (left < right && nums[left] == nums[left + 1]) {
                        left++;
                    }
                    // Skip duplicates for the third element
                    while (left < right && nums[right] == nums[right - 1]) {
                        right--;
                    }

                    left++;
                    right--;
                } else if (sum < 0) {
                    left++;  // Sum too small, increase it
                } else {
                    right--; // Sum too large, decrease it
                }
            }
        }

        return result;
    }
}
```

**Brute Force (for comparison)**
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.HashSet;
import java.util.List;
import java.util.Set;

class Solution {
    public List<List<Integer>> threeSum(int[] nums) {
        Arrays.sort(nums);
        Set<List<Integer>> uniqueTriplets = new HashSet<>();
        int n = nums.length;

        // O(n^3) - check every possible triplet
        for (int i = 0; i < n - 2; i++) {
            for (int j = i + 1; j < n - 1; j++) {
                for (int k = j + 1; k < n; k++) {
                    if (nums[i] + nums[j] + nums[k] == 0) {
                        uniqueTriplets.add(Arrays.asList(nums[i], nums[j], nums[k]));
                    }
                }
            }
        }

        return new ArrayList<>(uniqueTriplets);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n^2)
- Sorting takes O(n log n)
- The outer loop runs O(n) times, and for each outer iteration the inner two-pointer scan is O(n)
- Overall dominated by the nested loop: O(n^2)

**Space Complexity:** O(log n) to O(n)
- Space used by the sorting algorithm (Java's `Arrays.sort` on primitives uses a dual-pivot quicksort, O(log n) stack space on average)
- Not counting the output list itself, which is required by the problem

---

## Additional Notes

- **Edge Cases:**
  - Array with fewer than 3 elements → not possible per constraints, but guard against it in general-purpose code
  - All elements are zero → single triplet `[0,0,0]`
  - No triplet sums to zero → return empty list
  - Array with many duplicate values → must not produce duplicate triplets

- **Common Mistakes:**
  - Forgetting to sort first — the two-pointer technique and the `break` optimization both depend on sorted order
  - Using a `HashSet<List<Integer>>` to deduplicate instead of skipping in-place — works but wastes time and space compared to the pointer-skipping technique
  - Skipping duplicates incorrectly (e.g., checking `nums[i] == nums[i+1]` instead of `nums[i] == nums[i-1]`), which can skip valid triplets
  - Not skipping duplicates for `left`/`right` after finding a valid triplet, producing repeated answers

- **Visualization:**
  ```
  nums = [-4,-1,-1,0,1,2] (sorted)

  i=0 (-4): left=1, right=5 -> sum=-4-1+2=-3 <0, left++
            left=2, right=5 -> sum=-4-1+2=-3 <0, left++
            left=3, right=5 -> sum=-4+0+2=-2 <0, left++
            left=4, right=5 -> sum=-4+1+2=-1 <0, left++ (left==right, stop)

  i=1 (-1): left=2, right=5 -> sum=-1-1+2=0  ✓ add [-1,-1,2]
            skip dup left/right, left=3, right=4
            sum=-1+0+1=0  ✓ add [-1,0,1]

  i=2 (-1): duplicate of nums[1], skip

  Result: [[-1,-1,2], [-1,0,1]]
  ```

- **Alternative Approaches:**
  - Hash set per fixed `i`: for each `i`, use a hash set to find `nums[j] + nums[k] == -nums[i]` in O(n) — also O(n^2) overall but with extra O(n) space and trickier duplicate handling
  - Brute force O(n^3) with a `HashSet<List<Integer>>` for deduplication — simple but far too slow for large inputs

- **Similar Problems:**
  - Two Sum II - Input Array Is Sorted
  - 4Sum
  - 3Sum Closest
  - 3Sum Smaller

- **Follow-up:**
  - How would you find all triplets summing to an arbitrary `target` instead of 0? (Trivial change: compare `sum` to `target` instead of `0`)
  - How would you extend this to k-Sum for general `k`? (Recursive reduction: fix elements one at a time until 2 remain, then two-pointer)
