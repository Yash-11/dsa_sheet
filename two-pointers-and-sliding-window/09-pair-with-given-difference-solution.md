# Pair with Given Difference

## Problem Description

Given an unsorted array `arr` of `n` distinct integers and a non-negative value `n` (the target difference, often called `diff`), find if there exists a pair of elements in the array whose difference is equal to `diff`. Return `true` if such a pair exists, otherwise return `false`.

Formally, find indices `i` and `j` such that `arr[i] - arr[j] == diff` (or equivalently `|arr[i] - arr[j]| == diff`).

**Constraints:**
- 1 <= arr.length <= 10^5
- 0 <= arr[i] <= 10^5
- 0 <= diff <= 10^5
- Array elements may not be distinct in general, but this classic version assumes distinct elements

---

## Examples

### Example 1:
```
Input: arr = [5, 20, 3, 2, 50, 80], diff = 78
Output: true
Explanation: 80 - 2 = 78, so the pair (80, 2) has the required difference
```

### Example 2:
```
Input: arr = [90, 70, 20, 80, 50], diff = 45
Output: false
Explanation: No pair of elements in the array has a difference of exactly 45
```

### Example 3:
```
Input: arr = [1, 8, 3, 4, 6], diff = 0
Output: false
Explanation: With diff = 0, we would need two equal elements at different indices; since all elements are distinct, no such pair exists
```

---

## Approach/Intuition

**Brute force** would check every pair, giving O(n^2). We can do better by **sorting the array first**, which lets us use two pointers to search for the pair in linear time after the sort.

**Key Insight:** After sorting, for any pair `(arr[i], arr[j])` with `i < j`, we know `arr[j] >= arr[i]`. So we are always looking for `arr[j] - arr[i] == diff` (assuming `diff >= 0`). We can maintain two pointers `lo` and `hi`, both starting at index 0, and grow the "gap" between them:

- If the current difference `arr[hi] - arr[lo]` is **too small**, we need a bigger gap, so advance `hi`
- If the current difference is **too large**, shrink the gap by advancing `lo`
- If it **matches** `diff`, we found our pair

**Why two pointers works here:** Once sorted, the difference `arr[hi] - arr[lo]` changes monotonically as we move either pointer — moving `hi` right only increases (or keeps) the difference, and moving `lo` right only decreases (or keeps) it. This monotonicity means we never need to backtrack: each pointer only moves forward, giving an O(n) scan after the O(n log n) sort.

Special case: if `diff == 0`, we are looking for a duplicate value (since elements are otherwise distinct, this returns false; if duplicates were allowed it would return true when any repeat exists).

---

## Algorithm Steps

1. If `diff < 0`, treat it as `Math.abs(diff)` (the problem is symmetric) — or handle explicitly depending on problem statement
2. Sort the array in ascending order
3. Initialize `lo = 0`, `hi = 0`
4. While `hi < n`:
   - If `lo == hi`, increment `hi` (avoid comparing an element with itself)
   - Else if `arr[hi] - arr[lo] == diff`, return `true`
   - Else if `arr[hi] - arr[lo] > diff`, increment `lo` (gap too large, shrink it)
   - Else, increment `hi` (gap too small, grow it)
5. If the loop finishes without finding a match, return `false`

---

## Java Solution

**Sort + Two Pointer Approach**
```java
class Solution {
    public boolean findPair(int[] arr, int diff) {
        int n = arr.length;
        // Difference is symmetric, so work with the absolute value
        diff = Math.abs(diff);

        // Step 1: sort the array so differences become monotonic
        Arrays.sort(arr);

        int lo = 0;
        int hi = 0;

        // Step 2: two-pointer scan
        while (hi < n) {
            if (lo == hi) {
                // Never compare an element with itself
                hi++;
            } else {
                int currentDiff = arr[hi] - arr[lo];
                if (currentDiff == diff) {
                    return true;  // Found the pair
                } else if (currentDiff > diff) {
                    lo++;  // Gap too large, shrink from the left
                } else {
                    hi++;  // Gap too small, grow from the right
                }
            }
        }

        return false;  // No pair found
    }
}
```

**Alternative: HashSet Approach**
```java
class Solution {
    public boolean findPair(int[] arr, int diff) {
        diff = Math.abs(diff);
        Set<Integer> seen = new HashSet<>();

        for (int num : arr) {
            // Check if a number exists such that num - x == diff or x - num == diff
            if (seen.contains(num - diff) || seen.contains(num + diff)) {
                if (diff != 0) return true;
            }
            // Special handling for diff == 0: need to detect an actual duplicate
            if (diff == 0 && seen.contains(num)) {
                return true;
            }
            seen.add(num);
        }

        return false;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log n)
- Sorting the array dominates the cost: O(n log n)
- The two-pointer scan afterward is O(n), since each pointer moves forward at most n times
- Total: O(n log n)

**Space Complexity:** O(1) extra (excluding sort's internal space)
- The two-pointer approach sorts in-place and uses only a constant number of pointer variables
- (Java's `Arrays.sort` for primitives is a dual-pivot quicksort using O(log n) stack space internally)

*(The HashSet alternative runs in O(n) time but uses O(n) extra space — a classic time/space trade-off versus the two-pointer approach.)*

---

## Additional Notes

- **Edge Cases:**
  - `diff == 0`: looking for duplicates rather than a "different" pair
  - Array with only one element: no pair possible, always false
  - Negative `diff` input: normalize using absolute value since difference pairs are symmetric
  - All elements identical (if duplicates allowed) with `diff == 0`: should return true

- **Common Mistakes:**
  - Forgetting to skip the `lo == hi` case, which would incorrectly compare an element with itself (always giving a difference of 0)
  - Not sorting first, then trying to apply two pointers on an unsorted array (the monotonicity property required for two pointers only holds after sorting)
  - Off-by-one direction errors: advancing the wrong pointer when the difference is too large vs. too small
  - Mishandling `diff == 0` if duplicates are allowed in the input

- **Visualization:**
  ```
  arr = [5, 20, 3, 2, 50, 80], diff = 78
  Sorted: [2, 3, 5, 20, 50, 80]

  lo=0(2), hi=0(2): lo==hi, hi++ -> hi=1
  lo=0(2), hi=1(3): diff=1 < 78, hi++
  lo=0(2), hi=2(5): diff=3 < 78, hi++
  lo=0(2), hi=3(20): diff=18 < 78, hi++
  lo=0(2), hi=4(50): diff=48 < 78, hi++
  lo=0(2), hi=5(80): diff=78 == 78 -> return true
  ```

- **Alternative Approaches:**
  - **HashSet:** O(n) time, O(n) space — for each element `x`, check if `x + diff` or `x - diff` exists in the set of seen elements. Faster asymptotically but uses extra memory; this is the classic hashing-family solution to the same problem
  - **Binary Search:** Sort the array, then for each element `arr[i]` binary search for `arr[i] + diff`. O(n log n) time, O(1) extra space, similar to two pointers but with an extra log factor per lookup

- **Similar Problems:**
  - Two Sum
  - Two Sum II - Input Array Is Sorted
  - 3Sum
  - Minimum Absolute Difference in an Array

- **Follow-up:**
  - What if the array contains duplicates? (Requires extra care when `diff == 0`)
  - Can you return the actual pair instead of just true/false? (Track and return `arr[lo]`, `arr[hi]` at the point of match)
