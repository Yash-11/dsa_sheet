# 4Sum

## Problem Description

Given an array `nums` of `n` integers, return an array of all the **unique** quadruplets `[nums[a], nums[b], nums[c], nums[d]]` such that:
- `0 <= a, b, c, d < n`
- `a`, `b`, `c`, and `d` are **distinct**
- `nums[a] + nums[b] + nums[c] + nums[d] == target`

You may return the answer in **any order**.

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
Explanation:
These are the three distinct quadruplets whose elements sum to 0. Order of output/quadruplets does not matter.
```

### Example 2:
```
Input: nums = [2,2,2,2,2], target = 8
Output: [[2,2,2,2]]
Explanation: The only quadruplet using four of the five 2's sums to 8; since all four chosen values are identical there is only one unique quadruplet.
```

### Example 3:
```
Input: nums = [1,2,3], target = 6
Output: []
Explanation: The array has fewer than 4 elements needed... (in general, if no combination of 4 distinct-index elements sums to target, return an empty list)
```

---

## Approach/Intuition

4Sum extends the same idea as 3Sum by one more level: **fix two numbers with nested loops, then use two pointers to solve the remaining Two Sum on the sorted sub-array.**

**Key Insight:** After sorting, fix `nums[i]` and `nums[j]` (`i < j`) with two nested loops, reducing the problem to finding `left` and `right` pointers between `j+1` and `n-1` such that `nums[left] + nums[right] == target - nums[i] - nums[j]` — exactly the Two Sum II pattern.

**Why sorting still works with 4 numbers:**
1. It enables the innermost two-pointer scan, same as in 3Sum.
2. It groups duplicates together so we can skip repeated `i`, `j`, `left`, and `right` values in O(1) amortized per skip, avoiding duplicate quadruplets without a hash set.
3. It enables two pruning optimizations: if the smallest possible sum with the current `i` (using the next three smallest numbers) already exceeds `target`, no larger `i` can work — break. Conversely if the largest possible sum with the current `i` (using the three largest numbers) is still less than `target`, this `i` can never reach `target` — skip to the next `i`. The same pruning applies one level deeper for `j`.
4. **Overflow caution:** with `nums[i]` up to `10^9` in magnitude and four terms, the sum can overflow a 32-bit `int` (max sum ≈ 4×10^9). We must use `long` arithmetic when summing.

---

## Algorithm Steps

1. Sort `nums` in ascending order
2. For each index `i` from `0` to `n - 4`:
   - Skip duplicate `i` values (`i > 0 && nums[i] == nums[i-1]`)
   - Prune: if `nums[i]` plus the three smallest remaining numbers > `target`, break (all further `i` are even larger)
   - Prune: if `nums[i]` plus the three largest numbers < `target`, continue to next `i`
   - For each index `j` from `i + 1` to `n - 3`:
     - Skip duplicate `j` values relative to the previous `j` in this `i` iteration
     - Apply the same min-sum / max-sum pruning for `j`
     - Set `left = j + 1`, `right = n - 1`
     - While `left < right`:
       - Compute `sum = nums[i] + nums[j] + nums[left] + nums[right]` (as `long`)
       - If `sum == target`: record the quadruplet, skip duplicates at `left` and `right`, then move both pointers inward
       - If `sum < target`: increment `left`
       - If `sum > target`: decrement `right`
3. Return the list of collected quadruplets

---

## Java Solution

**Two-Pointer Approach (Optimal)**
```java
import java.util.ArrayList;
import java.util.Arrays;
import java.util.List;

class Solution {
    public List<List<Integer>> fourSum(int[] nums, int target) {
        List<List<Integer>> result = new ArrayList<>();
        int n = nums.length;
        if (n < 4) {
            return result;
        }

        Arrays.sort(nums); // Enables two-pointer scan + duplicate skipping + pruning

        for (int i = 0; i < n - 3; i++) {
            // Skip duplicate values for the first element
            if (i > 0 && nums[i] == nums[i - 1]) {
                continue;
            }

            // Prune: smallest possible sum with this i is already too big
            long minSum = (long) nums[i] + nums[i + 1] + nums[i + 2] + nums[i + 3];
            if (minSum > target) {
                break;
            }

            // Prune: largest possible sum with this i is still too small
            long maxSum = (long) nums[i] + nums[n - 1] + nums[n - 2] + nums[n - 3];
            if (maxSum < target) {
                continue;
            }

            for (int j = i + 1; j < n - 2; j++) {
                // Skip duplicate values for the second element
                if (j > i + 1 && nums[j] == nums[j - 1]) {
                    continue;
                }

                long minSum2 = (long) nums[i] + nums[j] + nums[j + 1] + nums[j + 2];
                if (minSum2 > target) {
                    break;
                }

                long maxSum2 = (long) nums[i] + nums[j] + nums[n - 1] + nums[n - 2];
                if (maxSum2 < target) {
                    continue;
                }

                int left = j + 1;
                int right = n - 1;

                while (left < right) {
                    long sum = (long) nums[i] + nums[j] + nums[left] + nums[right];

                    if (sum == target) {
                        result.add(Arrays.asList(nums[i], nums[j], nums[left], nums[right]));

                        // Skip duplicates for the third element
                        while (left < right && nums[left] == nums[left + 1]) {
                            left++;
                        }
                        // Skip duplicates for the fourth element
                        while (left < right && nums[right] == nums[right - 1]) {
                            right--;
                        }

                        left++;
                        right--;
                    } else if (sum < target) {
                        left++;  // Sum too small, increase it
                    } else {
                        right--; // Sum too large, decrease it
                    }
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
    public List<List<Integer>> fourSum(int[] nums, int target) {
        Arrays.sort(nums);
        Set<List<Integer>> uniqueQuads = new HashSet<>();
        int n = nums.length;

        // O(n^4) - check every possible quadruplet
        for (int i = 0; i < n - 3; i++) {
            for (int j = i + 1; j < n - 2; j++) {
                for (int k = j + 1; k < n - 1; k++) {
                    for (int l = k + 1; l < n; l++) {
                        long sum = (long) nums[i] + nums[j] + nums[k] + nums[l];
                        if (sum == target) {
                            uniqueQuads.add(Arrays.asList(nums[i], nums[j], nums[k], nums[l]));
                        }
                    }
                }
            }
        }

        return new ArrayList<>(uniqueQuads);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n^3)
- Sorting takes O(n log n)
- Two nested loops for `i` and `j` give O(n^2), and for each pair the inner two-pointer scan is O(n)
- Overall dominated by O(n^2) * O(n) = O(n^3); the min-sum/max-sum pruning reduces the constant factor substantially in practice but doesn't change the worst-case bound

**Space Complexity:** O(log n) to O(n)
- Space used by the sort
- Not counting the output list, which the problem requires us to build

---

## Additional Notes

- **Edge Cases:**
  - Fewer than 4 elements in `nums` → return empty list immediately
  - All elements identical (e.g., five `2`s with target `8`) → must still produce only one quadruplet
  - Target requires very large or very negative sums → verify `long` is used to avoid `int` overflow
  - Multiple valid quadruplets sharing some but not all values

- **Common Mistakes:**
  - Using `int` for the running sum — `nums[i]` can be up to `10^9` in magnitude, and four such values summed can overflow a 32-bit `int`
  - Forgetting to skip duplicates at all four levels (`i`, `j`, `left`, `right`), producing duplicate quadruplets in the result
  - Off-by-one errors in loop bounds (`i < n - 3`, `j < n - 2`) when reserving room for the remaining pointers
  - Skipping the pruning steps — not wrong, just significantly slower on large/skewed inputs

- **Visualization:**
  ```
  nums = [-2,-1,0,0,1,2] (sorted), target = 0

  i=0 (-2), j=1 (-1): left=2, right=5 -> sum=-2-1+0+2=-1 <0, left++
                       left=3, right=5 -> sum=-2-1+0+2=-1 <0, left++
                       left=4, right=5 -> sum=-2-1+1+2=0  ✓ add [-2,-1,1,2]

  i=0 (-2), j=2 (0):  left=3, right=5 -> sum=-2+0+0+2=0  ✓ add [-2,0,0,2]

  i=1 (-1), j=2 (0):  left=3, right=4 -> sum=-1+0+0+1=0  ✓ add [-1,0,0,1]

  Result: [[-2,-1,1,2],[-2,0,0,2],[-1,0,0,1]]
  ```

- **Alternative Approaches:**
  - Generalized k-Sum recursion: recursively reduce k-Sum to (k-1)-Sum by fixing one element at a time, bottoming out at Two Sum II with two pointers — elegant and reusable for any `k`
  - Hash-set-based pair lookup for the last two elements instead of two pointers — also O(n^3) but with extra space and messier deduplication

- **Similar Problems:**
  - 3Sum
  - Two Sum II - Input Array Is Sorted
  - 3Sum Closest
  - 4Sum II (different variant using four separate arrays and hashing)

- **Follow-up:**
  - How would you generalize this to k-Sum for arbitrary `k`? (Recursive reduction down to a 2-pointer base case, as noted above)
  - How would you handle extremely large arrays where even O(n^3) is too slow? (No general sub-cubic algorithm exists for exact k-Sum; approximate or bucketed approaches would be needed depending on constraints)
