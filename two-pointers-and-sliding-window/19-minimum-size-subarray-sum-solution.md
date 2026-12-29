# Minimum Size Subarray Sum

## Problem Description

Given an array of positive integers `nums` and a positive integer `target`, return the **minimal length** of a subarray whose sum is greater than or equal to `target`. If there is no such subarray, return `0` instead.

**Constraints:**
- 1 <= target <= 10^9
- 1 <= nums.length <= 10^5
- 1 <= nums[i] <= 10^4

---

## Examples

### Example 1:
```
Input: target = 7, nums = [2,3,1,2,4,3]
Output: 2
Explanation: The subarray [4,3] has the minimal length under the problem constraint.
```

### Example 2:
```
Input: target = 4, nums = [1,4,4]
Output: 1
Explanation: The subarray [4] (either one) already meets the target with length 1.
```

### Example 3:
```
Input: target = 11, nums = [1,1,1,1,1,1,1,1]
Output: 0
Explanation: The total sum of the array is 8, which is less than 11, so no subarray can reach the target.
```

---

## Approach/Intuition

Because every element in `nums` is **strictly positive**, the prefix sum of the array is **strictly increasing**. That single fact is what makes a sliding window work here.

**Key Insight:** As the window `[left, right]` expands (moving `right` forward), its sum only grows, since we're always adding a positive number. As the window shrinks (moving `left` forward), its sum only shrinks, since we're always removing a positive number. This monotonic relationship between window size and window sum means: **once a window's sum is `>= target`, we should immediately try shrinking it from the left** to see if a smaller window still satisfies the condition — and we keep shrinking as long as it does, since we're hunting for the *minimal* length.

This gives the classic "expand right until valid, then shrink left while still valid, recording the best length" sliding window template. Every element is added to the window exactly once (by `right`) and removed at most once (by `left`), so the whole scan is O(n) despite the nested loop.

**Why this fails without positivity:** If `nums` could contain negative numbers, growing the window wouldn't guarantee a larger sum, and shrinking wouldn't guarantee a smaller one — the monotonic assumption breaks, and a sliding window is no longer valid (a prefix-sum + monotonic-deque approach would be needed instead).

---

## Algorithm Steps

1. Initialize `left = 0`, `sum = 0`, `minLength = Integer.MAX_VALUE`
2. Iterate `right` from `0` to `nums.length - 1`:
   - Add `nums[right]` to `sum` (expand window)
   - While `sum >= target`:
     - Update `minLength = min(minLength, right - left + 1)`
     - Subtract `nums[left]` from `sum` and increment `left` (shrink window from the left)
3. Return `minLength` if it was updated at least once, otherwise return `0`

---

## Java Solution

**Sliding Window (Optimal)**
```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int left = 0;
        int sum = 0;
        int minLength = Integer.MAX_VALUE;

        for (int right = 0; right < nums.length; right++) {
            sum += nums[right]; // expand window to include nums[right]

            // Shrink window from the left as long as it still meets the target,
            // trying to find a smaller valid window
            while (sum >= target) {
                minLength = Math.min(minLength, right - left + 1);
                sum -= nums[left];
                left++;
            }
        }

        return minLength == Integer.MAX_VALUE ? 0 : minLength;
    }
}
```

**Prefix Sum + Binary Search (Alternative, O(n log n))**
```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int n = nums.length;
        int[] prefix = new int[n + 1]; // prefix[i] = sum of nums[0..i-1]
        for (int i = 0; i < n; i++) {
            prefix[i + 1] = prefix[i] + nums[i];
        }

        int minLength = Integer.MAX_VALUE;

        // For each starting index, binary search for the smallest end index
        // such that prefix[end] - prefix[start] >= target
        for (int start = 0; start < n; start++) {
            int needed = target + prefix[start];
            int end = lowerBound(prefix, start + 1, n + 1, needed);
            if (end <= n) {
                minLength = Math.min(minLength, end - start);
            }
        }

        return minLength == Integer.MAX_VALUE ? 0 : minLength;
    }

    // Returns the smallest index in [lo, hi) where arr[index] >= key
    private int lowerBound(int[] arr, int lo, int hi, int key) {
        while (lo < hi) {
            int mid = lo + (hi - lo) / 2;
            if (arr[mid] < key) {
                lo = mid + 1;
            } else {
                hi = mid;
            }
        }
        return lo;
    }
}
```

**Brute Force (for comparison)**
```java
class Solution {
    public int minSubArrayLen(int target, int[] nums) {
        int n = nums.length;
        int minLength = Integer.MAX_VALUE;

        for (int i = 0; i < n; i++) {
            int sum = 0;
            for (int j = i; j < n; j++) {
                sum += nums[j];
                if (sum >= target) {
                    minLength = Math.min(minLength, j - i + 1);
                    break; // no point extending further from i once satisfied
                }
            }
        }

        return minLength == Integer.MAX_VALUE ? 0 : minLength;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- The sliding window solution: `right` scans the array once, and `left` only ever moves forward, for a combined total of at most `2n` pointer movements
- The binary search alternative is O(n log n): n starting points, each doing an O(log n) binary search over the prefix sum array

**Space Complexity:**
- Sliding window: O(1) — only a handful of scalar variables
- Prefix sum + binary search: O(n) — for the prefix sum array

---

## Additional Notes

- **Edge Cases:**
  - No subarray reaches `target` (e.g., total array sum `< target`): return `0`
  - A single element already `>= target`: minimum length is `1`
  - The entire array is required to reach `target`: minimum length equals `nums.length`
  - `target` exactly equals the sum of some subarray (not `>`, but `==`): still counts, since the condition is `sum >= target`

- **Common Mistakes:**
  - Using `if (sum >= target)` instead of `while (sum >= target)` — a single `if` shrinks by only one element and may miss an even smaller valid window
  - Forgetting to initialize `minLength` to a sentinel value (like `Integer.MAX_VALUE`) and mistakenly returning it directly instead of converting to `0` when no valid window was found
  - Attempting this exact sliding-window approach on arrays containing negative numbers — it silently produces wrong answers since the monotonic sum assumption no longer holds

- **Visualization:**
  ```
  target = 7, nums = [2,3,1,2,4,3]

  right=0: sum=2                              (< 7, keep expanding)
  right=1: sum=5                              (< 7)
  right=2: sum=6                              (< 7)
  right=3: sum=8 >= 7 → minLength=4 (window [0,3])
           shrink: sum=6 (removed nums[0]=2), left=1           (< 7, stop shrinking)
  right=4: sum=10 >= 7 → minLength=min(4,4)=4 (window [1,4])
           shrink: sum=7 (removed nums[1]=3), left=2 → still >=7 → minLength=min(4,3)=3 (window [2,4])
           shrink: sum=6 (removed nums[2]=1), left=3           (< 7, stop)
  right=5: sum=9 >= 7 → minLength=min(3,3)=3 (window [3,5])
           shrink: sum=7 (removed nums[3]=2), left=4 → still >=7 → minLength=min(3,2)=2 (window [4,5]=[4,3])
           shrink: sum=3 (removed nums[4]=4), left=5           (< 7, stop)

  Final minLength = 2 ✓ matches Example 1 ([4,3])
  ```

- **Alternative Approaches:**
  - Binary search on the prefix sum array — useful to know as a fallback pattern, though strictly worse here since positivity already enables the O(n) window
  - A Fenwick tree / segment tree based approach would generalize to allow updates to `nums`, but is overkill for a static array

- **Similar Problems:**
  - Max Consecutive Ones III (same "expand right, shrink left while invalid/valid" template)
  - Subarray Product Less Than K
  - Smallest Subarray with a Given Sum (identical problem, different platforms)
  - Minimum Window Substring

- **Follow-up:**
  - What if `nums` could contain negative numbers? (Sliding window breaks; would need prefix sums with a monotonic deque, O(n) time)
  - What if there were multiple queries with different `target` values on the same array? (Precompute the prefix sum array once, then binary search per query in O(log n) each)
