# Subarrays with K Different Integers

## Problem Description

Given an integer array `nums` and an integer `k`, return the number of **good subarrays** of `nums`.

A **good array** is an array where the number of **different** integers in that array is exactly `k`.

- For example, `[1,2,3,1,2]` has `3` different integers: `1`, `2`, and `3`.

A **subarray** is a **contiguous** part of an array.

**Constraints:**
- 1 <= nums.length <= 2 * 10^4
- 1 <= nums[i], k <= nums.length

---

## Examples

### Example 1:
```
Input: nums = [1,2,1,2,3], k = 2
Output: 7
Explanation: Subarrays formed with exactly 2 different integers: [1,2], [2,1], [1,2], [2,3], [1,2,1], [2,1,2], [1,2,1,2]
```

### Example 2:
```
Input: nums = [1,2,1,3,4], k = 3
Output: 3
Explanation: Subarrays formed with exactly 3 different integers: [1,2,1,3], [2,1,3], [1,3,4]
```

### Example 3:
```
Input: nums = [1,2,1,2,3], k = 4
Output: 0
Explanation: No subarray of nums contains 4 distinct integers (the whole array only has 3 distinct values), so the answer is 0.
```

---

## Approach/Intuition

Counting subarrays with **exactly** `k` distinct integers directly is awkward with a sliding window, because a standard window naturally answers "**at most** k" type questions cleanly (grow while valid, shrink when it becomes invalid) — but "exactly k" doesn't shrink/grow monotonically in the same simple way (adding an element can jump distinct-count from `k-1` straight past `k` without ever stopping exactly at `k` for long).

**Key Insight — reduce "exactly k" to two "at most" problems:**
```
exactly(k) = atMost(k) - atMost(k - 1)
```
This identity holds because `atMost(k)` counts every subarray with `1, 2, ..., or k` distinct integers, and `atMost(k - 1)` counts every subarray with `1, 2, ..., or k-1` distinct integers. Subtracting removes everything except subarrays with *exactly* `k` distinct integers. This is the exact same trick used in **Count Number of Nice Subarrays** in this folder (where "exactly k odd numbers" = "atMost(k) - atMost(k-1)" using odd-count instead of distinct-count as the quantity being bounded) — the general pattern applies whenever you can write a clean, monotonic "at most X" sliding window helper.

**Why `atMost(k)` is a clean sliding window:** As `right` expands, the number of distinct integers in `[left, right]` can only increase or stay the same. So we can maintain a frequency map and a `left` pointer: whenever the window has more than `k` distinct integers, shrink `left` until it has at most `k` again. Crucially, for **each** `right`, once the window `[left, right]` satisfies "at most k distinct", **every** subarray ending at `right` and starting anywhere in `[left, right]` also satisfies "at most k distinct" (shrinking the window can only reduce distinct count further). So the number of valid subarrays ending at this `right` is exactly `right - left + 1` — we add this to a running total for each `right`.

**Putting it together:** Compute `atMost(nums, k)` and `atMost(nums, k - 1)` independently (using the same sliding-window helper with different `k`), and return their difference.

---

## Algorithm Steps

1. Define a helper `atMost(nums, k)` that counts subarrays with **at most** `k` distinct integers:
   - Maintain a frequency map `count` for elements currently in the window `[left, right]`, and `distinct` = number of keys in `count` with a positive frequency.
   - For each `right`, add `nums[right]` to `count`; if its frequency just became `1`, increment `distinct`.
   - While `distinct > k`: remove `nums[left]` from `count` (decrement its frequency); if its frequency hits `0`, decrement `distinct`; then increment `left`.
   - Add `right - left + 1` to the running total (this is the count of valid subarrays ending exactly at `right`).
   - Return the total after processing all `right`.
2. In the main function, return `atMost(nums, k) - atMost(nums, k - 1)`.

---

## Java Solution

**"At Most K" Sliding Window Trick (Optimal)**
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int subarraysWithKDistinct(int[] nums, int k) {
        // exactly(k) = atMost(k) - atMost(k - 1)
        return atMost(nums, k) - atMost(nums, k - 1);
    }

    // Counts the number of subarrays containing AT MOST k distinct integers
    private int atMost(int[] nums, int k) {
        if (k < 0) return 0; // guard for atMost(-1) when k = 0 edge case

        Map<Integer, Integer> count = new HashMap<>();
        int left = 0;
        int distinct = 0;
        int total = 0;

        for (int right = 0; right < nums.length; right++) {
            int val = nums[right];
            count.merge(val, 1, Integer::sum);
            if (count.get(val) == 1) {
                distinct++; // saw this value for the first time in the window
            }

            // Shrink from the left while we exceed k distinct integers
            while (distinct > k) {
                int leftVal = nums[left];
                count.put(leftVal, count.get(leftVal) - 1);
                if (count.get(leftVal) == 0) {
                    distinct--; // this value is now fully gone from the window
                }
                left++;
            }

            // Every subarray ending at `right` and starting in [left, right]
            // has at most k distinct integers.
            total += right - left + 1;
        }

        return total;
    }
}
```

**Direct "Exactly K" with Two Frequency Maps (More Complex, Same Idea Split Out)**
```java
import java.util.HashMap;
import java.util.Map;

class Solution {
    public int subarraysWithKDistinct(int[] nums, int k) {
        return atMostK(nums, k) - atMostK(nums, k - 1);
    }

    private int atMostK(int[] nums, int k) {
        if (k <= 0) return 0;
        Map<Integer, Integer> freq = new HashMap<>();
        int left = 0, result = 0;

        for (int right = 0; right < nums.length; right++) {
            freq.merge(nums[right], 1, Integer::sum);

            while (freq.size() > k) {
                int leftVal = nums[left];
                freq.put(leftVal, freq.get(leftVal) - 1);
                if (freq.get(leftVal) == 0) {
                    freq.remove(leftVal); // fully drop the key so freq.size() reflects distinct count
                }
                left++;
            }

            result += right - left + 1;
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each call to `atMost` is a standard single-pass sliding window: `right` advances n times, and `left` advances at most n times total across the whole call (never resets backward), so each call is O(n).
- We call `atMost` twice, so overall it's O(2n) = O(n).

**Space Complexity:** O(k)
- The frequency map holds at most `k + 1` distinct keys at any point during the shrink-correction (it briefly touches `k+1` before shrinking back to `k`), so space is O(min(k, n)) — bounded by the number of distinct values that can appear in a window.

---

## Additional Notes

- **Edge Cases:**
  - `k == 1` — count subarrays with exactly one distinct value; `atMost(0)` correctly returns `0` via the guard, so the formula reduces to just `atMost(1)`
  - `k` larger than the total number of distinct values in `nums` — no subarray can have that many distinct integers, answer is `0` (both `atMost(k)` and `atMost(k-1)` end up counting the same total, and subtract to `0`... more precisely `atMost(k)` saturates once k exceeds available distinct values, matching `atMost` of any larger k)
  - `nums` has all identical elements — only `k == 1` yields a nonzero answer (every subarray), all other `k` give `0`
  - Single-element array — only `k == 1` gives `1` (the array itself), everything else is `0`

- **Common Mistakes:**
  - Trying to solve "exactly k" directly with a single sliding window and a naive shrink/grow — distinct-count isn't monotonic in the way that admits a simple two-pointer expand/contract for an exact-match target, unlike sum-based problems
  - Forgetting the guard for `atMost(k - 1)` when `k == 0`... though per constraints `k >= 1` so `atMost(0)` is the smallest ever called, and it correctly returns `0` (no subarray can have 0 distinct integers since arrays are non-empty)
  - Removing a key from the map only by decrementing without checking if the count hit zero — leaves "ghost" entries that inflate `distinct`/`freq.size()` counts incorrectly
  - Off-by-one when adding `right - left + 1` — this must be added on **every** iteration of `right` (not just when the window changes), since it represents all valid subarrays ending at the current `right`

- **Visualization:**
  ```
  nums = [1,2,1,2,3], k = 2

  atMost(k=2):
   right=0(1): window[0,0] distinct=1 <=2, add 1  -> total=1
   right=1(2): window[0,1] distinct=2 <=2, add 2  -> total=3
   right=2(1): window[0,2] distinct=2 <=2, add 3  -> total=6
   right=3(2): window[0,3] distinct=2 <=2, add 4  -> total=10
   right=4(3): window[0,4] distinct=3 >2, shrink:
       remove nums[0]=1 (count 1->1, still >0, distinct stays 3... )
       actually count[1] was 2, becomes 1, still >0 so distinct unchanged, left=1, still distinct=3>2
       remove nums[1]=2 (count 2->1), distinct unchanged, left=2, still distinct=3>2
       remove nums[2]=1 (count 1->0), distinct=2, left=3, now distinct=2<=2 stop
       window[3,4] add 2 -> total=12
   atMost(2) = 12

  atMost(k=1):
   right=0(1): distinct=1<=1, add 1 -> total=1
   right=1(2): distinct=2>1, shrink until distinct=1: remove nums[0], left=1, window[1,1] add 1 -> total=2
   right=2(1): distinct=2>1 (window[1,2]={2,1}), shrink: remove nums[1]=2, left=2, window[2,2] add 1 -> total=3
   right=3(2): distinct=2>1, shrink: remove nums[2]=1, left=3, window[3,3] add 1 -> total=4
   right=4(3): distinct=2>1, shrink: remove nums[3]=2, left=4, window[4,4] add 1 -> total=5
   atMost(1) = 5

  exactly(2) = atMost(2) - atMost(1) = 12 - 5 = 7   matches expected output
  ```

- **Alternative Approaches:**
  - Brute force: enumerate all O(n²) subarrays and count distinct integers in each with a HashSet — O(n³) time (or O(n²) with incremental distinct tracking), far too slow for `n` up to 2 * 10^4
  - The `atMost(k) - atMost(k-1)` pattern generalizes to any "exactly k" sliding-window counting problem where the underlying quantity (distinct count, odd-count, etc.) is monotonic non-decreasing as the window expands

- **Similar Problems:**
  - Count Number of Nice Subarrays (same atMost(k) - atMost(k-1) trick, counting odd numbers instead of distinct values)
  - Fruit Into Baskets (special case: "at most 2 distinct")
  - Subarray Product Less Than K
  - Binary Subarrays With Sum

- **Follow-up:**
  - What if the query asked for "at least k distinct" instead of "exactly k"? (Equivalent to `total subarrays - atMost(k - 1)`)
  - What if we needed to answer many different `k` queries efficiently on the same array? (Precompute prefix-based structures, or accept O(n) per query since `atMost` is already linear)
