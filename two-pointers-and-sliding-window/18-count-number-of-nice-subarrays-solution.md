# Count Number of Nice Subarrays

## Problem Description

Given an array of integers `nums` and an integer `k`. A continuous subarray is called **nice** if there are `k` odd numbers on it.

Return the number of **nice** sub-arrays.

**Constraints:**
- 1 <= nums.length <= 50000
- 1 <= nums[i] <= 10^5
- 1 <= k <= nums.length

---

## Examples

### Example 1:
```
Input: nums = [1,1,2,1,1], k = 3
Output: 2
Explanation: The only sub-arrays with 3 odd numbers are [1,1,2,1] and [1,2,1,1].
```

### Example 2:
```
Input: nums = [2,4,6], k = 1
Output: 0
Explanation: There is no odd numbers in the array.
```

### Example 3:
```
Input: nums = [2,2,2,1,2,2,1,2,2,2], k = 2
Output: 16
Explanation: There are 16 subarrays containing exactly 2 odd numbers.
```

---

## Approach/Intuition

At first glance this looks like it wants a sliding window that maintains "exactly k odd numbers," but exact-count windows are awkward: unlike "at most k" or "at least k," the set of valid windows for "exactly k" is **not monotonic** — growing or shrinking a valid window by one element can just as easily break validity as fix it. That non-monotonicity is exactly what a two-pointer window relies on, so a window tracking "exactly k" directly doesn't slide cleanly.

**The reusable trick: `exactly(k) = atMost(k) - atMost(k - 1)`**

Instead of counting subarrays with *exactly* `k` odd numbers directly, count two easier quantities that both *are* monotonic and sliding-window-friendly:
- `atMost(k)` = number of subarrays with **at most** `k` odd numbers (0, 1, ..., or k odd numbers)
- `atMost(k - 1)` = number of subarrays with **at most** `k - 1` odd numbers (0, 1, ..., or k-1 odd numbers)

Every subarray counted in `atMost(k)` has somewhere between `0` and `k` odd numbers. Every subarray counted in `atMost(k - 1)` has between `0` and `k - 1` odd numbers — this is a **subset** of what `atMost(k)` counts. Subtracting removes all the subarrays with `0` through `k-1` odd numbers, leaving exactly the subarrays with precisely `k` odd numbers:

```
atMost(k)              = subarrays with 0, 1, 2, ..., k       odd numbers
atMost(k - 1)           = subarrays with 0, 1, 2, ..., k-1     odd numbers
atMost(k) - atMost(k-1) = subarrays with exactly k             odd numbers
```

**Why `atMost(k)` is easy with a sliding window:** "At most k" is monotonic — if a window `[left, right]` has at most `k` odd numbers, shrinking it (moving `left` right) can only keep or reduce the odd count, so it stays valid; growing it can only keep the same or increase the count. This means the standard expand-right/shrink-left-until-valid window works perfectly, and — crucially — **for each fixed `right`, every subarray `[i, right]` for `i` from `left` to `right` is automatically valid** (since removing elements from the left only ever removes odd numbers, never adds them). So we can add `(right - left + 1)` to the running total at every step, which counts *all* valid subarrays ending at `right` in O(1) per step, rather than enumerating them one by one.

This "exactly = atMost(k) − atMost(k−1)" transformation is a general-purpose technique: any time a problem asks for subarrays/substrings satisfying an *exact* count of some property, and "at most" that count is sliding-window-friendly, this subtraction trick converts the hard "exactly" version into two easy "at most" computations.

---

## Algorithm Steps

**Helper: `atMost(nums, k)` — count subarrays with at most k odd numbers**
1. If `k < 0`, return `0` (no valid subarrays possible)
2. Initialize `left = 0`, `oddCount = 0`, `result = 0`
3. Iterate `right` from `0` to `nums.length - 1`:
   - If `nums[right]` is odd, increment `oddCount`
   - While `oddCount > k`:
     - If `nums[left]` is odd, decrement `oddCount`
     - Increment `left`
   - Add `(right - left + 1)` to `result` (count every subarray ending at `right` that starts anywhere from `left` to `right`)
4. Return `result`

**Main function:**
1. Return `atMost(nums, k) - atMost(nums, k - 1)`

---

## Java Solution

**Sliding Window with atMost(k) − atMost(k−1) (Optimal)**
```java
class Solution {
    public int numberOfSubarrays(int[] nums, int k) {
        return atMost(nums, k) - atMost(nums, k - 1);
    }

    // Counts the number of subarrays containing AT MOST k odd numbers.
    private int atMost(int[] nums, int k) {
        if (k < 0) {
            return 0; // no subarray can have a negative number of odd numbers
        }

        int left = 0;
        int oddCount = 0;
        int result = 0;

        for (int right = 0; right < nums.length; right++) {
            if (nums[right] % 2 == 1) {
                oddCount++;
            }

            // Shrink window while it has more than k odd numbers
            while (oddCount > k) {
                if (nums[left] % 2 == 1) {
                    oddCount--;
                }
                left++;
            }

            // Every subarray [i, right] for i in [left, right] has at most k
            // odd numbers, so add all of them at once
            result += right - left + 1;
        }

        return result;
    }
}
```

**Direct "Exactly k" via Prefix Sum of Odd Counts (Alternative)**

Transform each number into 1 (odd) or 0 (even), take a running prefix sum `oddSoFar`, and use a hash map to count how many earlier prefix sums equal `oddSoFar - k` (classic "subarray sum equals k" pattern applied to parity):
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int numberOfSubarrays(int[] nums, int k) {
        Map<Integer, Integer> prefixCount = new HashMap<>();
        prefixCount.put(0, 1); // empty prefix has 0 odd numbers

        int oddSoFar = 0;
        int result = 0;

        for (int num : nums) {
            if (num % 2 == 1) {
                oddSoFar++;
            }
            // If some earlier prefix had exactly (oddSoFar - k) odd numbers,
            // the subarray between that prefix and here has exactly k odd numbers
            result += prefixCount.getOrDefault(oddSoFar - k, 0);
            prefixCount.put(oddSoFar, prefixCount.getOrDefault(oddSoFar, 0) + 1);
        }

        return result;
    }
}
```

**Brute Force (for comparison)**
```java
class Solution {
    public int numberOfSubarrays(int[] nums, int k) {
        int n = nums.length;
        int count = 0;

        for (int i = 0; i < n; i++) {
            int odds = 0;
            for (int j = i; j < n; j++) {
                if (nums[j] % 2 == 1) {
                    odds++;
                }
                if (odds == k) {
                    count++;
                } else if (odds > k) {
                    break; // odds only increases from here, no point continuing
                }
            }
        }

        return count;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- The `atMost` helper is called twice, each doing a single O(n) sliding-window pass (right scans once, left only ever moves forward)
- Two O(n) passes is still O(n) overall
- The prefix-sum alternative is also O(n) with O(1) amortized HashMap operations

**Space Complexity:** O(1)
- The sliding window solution only uses a constant number of variables
- The prefix-sum alternative uses O(n) space in the worst case for the hash map (up to n+1 distinct prefix values)

---

## Additional Notes

- **Edge Cases:**
  - `k` equals the total number of odd numbers in the array: only subarrays spanning all the odds (with valid extensions of even numbers on both sides) count
  - No odd numbers in `nums` and `k >= 1`: answer is `0`
  - `k = 0`: this becomes "count subarrays with zero odd numbers," i.e., maximal runs of even numbers — handled correctly since `atMost(nums, -1)` returns `0` and `atMost(nums, 0)` counts exactly the all-even subarrays
  - All elements odd: reduces to counting subarrays of a specific fixed length `k` within a fully-odd array

- **Common Mistakes:**
  - Trying to write a single sliding window that tracks "exactly k" directly by growing/shrinking on both sides — this breaks because the valid window set isn't contiguous/monotonic for exact counts
  - Forgetting to guard `k - 1` going negative (must return 0 for `atMost(nums, -1)`, not throw or miscount)
  - In the prefix-sum approach, forgetting to seed `prefixCount` with `{0: 1}` for the empty prefix, which undercounts subarrays that start at index 0

- **Visualization:**
  ```
  nums = [1,1,2,1,1], k = 3

  atMost(nums, 3): every window can have up to 3 odds — since the array only
                   has 4 odd numbers total spread with 1 even in the middle,
                   most windows qualify. atMost(3) = 14

  atMost(nums, 2): windows limited to at most 2 odds. atMost(2) = 12

  numberOfSubarrays = atMost(3) - atMost(2) = 14 - 12 = 2 ✓ matches Example 1
  ```

- **Alternative Approaches:**
  - Prefix sum + HashMap (shown above) — conceptually simpler for those familiar with "Subarray Sum Equals K," and avoids writing a helper function, at the cost of O(n) space
  - The atMost(k) − atMost(k−1) trick is reusable well beyond this problem

- **Similar Problems:**
  - Subarrays with K Different Integers (exact-k technique, same atMost(k) − atMost(k−1) idea applied to distinct-element counts)
  - Binary Subarrays With Sum (exact-sum version of the same trick for binary arrays)
  - Subarray Sum Equals K (the general prefix-sum analog)
  - Max Consecutive Ones III

- **Follow-up:**
  - How would you count subarrays with **at least** k odd numbers instead of exactly k? (`total subarrays - atMost(k - 1)`, where `total subarrays = n*(n+1)/2`)
  - How would you extend this to count subarrays with an odd count **within a range** `[k1, k2]`? (`atMost(k2) - atMost(k1 - 1)`)
