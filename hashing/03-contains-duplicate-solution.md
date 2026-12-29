# Contains Duplicate

## Problem Description

Given an integer array `nums`, return `true` if any value appears **at least twice** in the array, and return `false` if every element is distinct.

**Constraints:**
- 1 <= nums.length <= 10^5
- -10^9 <= nums[i] <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [1,2,3,1]
Output: true
Explanation: The value 1 appears at both index 0 and index 3
```

### Example 2:
```
Input: nums = [1,2,3,4]
Output: false
Explanation: All elements are distinct
```

### Example 3:
```
Input: nums = [1,1,1,3,3,4,3,2,4,2]
Output: true
Explanation: Several values (1, 3, 4, 2) repeat, so we return true as soon as the first repeat is detected
```

---

## Approach/Intuition

This problem is fundamentally a membership-testing problem: "have I seen this value before?" A **HashSet** is the natural data structure for exactly this question, because it supports O(1) average-time insertion and lookup.

**Key Insight:** We don't need to know *how many times* each value repeats or *where* — we just need to know *if* any value repeats at all. That means we don't even need a HashMap with counts; a HashSet that simply records "seen" values is sufficient and slightly more memory-efficient.

**Strategy:**
1. Walk through the array once.
2. For each element, check if it's already in our "seen" set.
3. If it is, we found a duplicate — return `true` immediately (no need to keep scanning).
4. If it isn't, add it to the set and continue.
5. If we reach the end without finding a repeat, return `false`.

This gives us O(n) time in exchange for O(n) extra space — a classic time/space tradeoff versus the O(n log n) sorting approach or the O(n²) brute-force approach.

---

## Algorithm Steps

1. Create an empty `HashSet<Integer>` called `seen`.
2. Iterate over each `num` in `nums`:
   - If `seen` already contains `num`, return `true` immediately.
   - Otherwise, add `num` to `seen`.
3. If the loop completes without finding a duplicate, return `false`.

---

## Java Solution

**Optimal: HashSet**
```java
class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer> seen = new HashSet<>();

        for (int num : nums) {
            // If we've already recorded this value, it's a duplicate
            if (!seen.add(num)) {
                // Set.add() returns false if the element was already present
                return true;
            }
        }

        return false;  // No duplicates found
    }
}
```

**Alternative: Sorting**
```java
class Solution {
    public boolean containsDuplicate(int[] nums) {
        int[] sorted = nums.clone();
        Arrays.sort(sorted);

        // After sorting, duplicates end up adjacent to each other
        for (int i = 1; i < sorted.length; i++) {
            if (sorted[i] == sorted[i - 1]) {
                return true;
            }
        }

        return false;
    }
}
```

**Alternative: Compare Set Size to Array Length**
```java
class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer> unique = new HashSet<>();
        for (int num : nums) {
            unique.add(num);
        }
        // If any duplicates existed, the set would be smaller than the array
        return unique.size() != nums.length;
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- HashSet approach: O(n) — a single pass with O(1) average-time set operations.
- Sorting approach: O(n log n) — dominated by the sort.
- Brute force (nested loop, not shown): O(n²) — compares every pair.

**Space Complexity:**
- HashSet approach: O(n) — in the worst case (no duplicates), every element gets stored in the set.
- Sorting approach: O(1) extra space if sorting in place (ignoring the space used by the sort algorithm itself), or O(n) if a copy is made to avoid mutating the input, as shown above.

---

## Additional Notes

- **Edge Cases:**
  - Single-element array — always `false` (a lone element can't duplicate itself).
  - Array where the duplicate is the very first repeat encountered — early return saves time.
  - Very large arrays with no duplicates — HashSet approach still only needs one pass, but uses O(n) space.
  - Negative numbers and large value ranges — HashSet handles any `Integer`, no special range handling needed (unlike, say, a counting-sort-style bucket array).

- **Common Mistakes:**
  - Using `seen.contains(num)` followed by a separate `seen.add(num)` call — this works but does two lookups instead of one; `Set.add()` already returns `false` if the element existed, so a single call suffices.
  - Forgetting to return early on the first duplicate found, doing unnecessary extra work by scanning the whole array regardless.
  - Sorting the original array in place when the caller expects `nums` to remain unmodified — clone the array first if order must be preserved.
  - Using a `List` and calling `.contains()` in a loop — this degrades to O(n) per lookup, giving O(n²) overall instead of O(n).

- **Alternative Approaches:**
  - **Sorting:** O(n log n) time but O(1) extra space (if done in place) — a good tradeoff when memory is constrained and mutating the array is acceptable.
  - **Brute Force:** Compare every pair of elements — O(n²) time, O(1) space. Only reasonable for very small inputs.
  - **Bit manipulation / bitset:** If the value range is small and non-negative, a bitset can track "seen" more compactly than a general HashSet, but it's less flexible for arbitrary integer ranges (including negatives).

- **Similar Problems:**
  - Contains Duplicate II (duplicate within a distance `k`)
  - Contains Duplicate III (duplicate within a value and index range)
  - Find the Duplicate Number
  - Single Number

- **Follow-up:**
  - What if you need the *index* of the first duplicate, not just whether one exists? (Use a HashMap of value → first index instead of a HashSet.)
  - What if duplicates must be within `k` indices of each other? (Contains Duplicate II — use a sliding-window HashSet.)
  - What if memory is extremely constrained and sorting in place is acceptable? (Prefer the sorting approach for O(1) extra space.)
