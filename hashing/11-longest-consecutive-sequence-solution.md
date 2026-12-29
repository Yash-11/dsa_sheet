# Longest Consecutive Sequence

## Problem Description

Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence.

You must write an algorithm that runs in `O(n)` time.

**Constraints:**
- 0 <= nums.length <= 10^5
- -10^9 <= nums[i] <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [100,4,200,1,3,2]
Output: 4
Explanation: The longest consecutive elements sequence is [1, 2, 3, 4]. Therefore its length is 4.
```

### Example 2:
```
Input: nums = [0,3,7,2,5,8,4,6,0,1]
Output: 9
Explanation: The longest consecutive sequence is [0, 1, 2, 3, 4, 5, 6, 7, 8], length 9.
             Note that duplicate 0s do not extend the sequence further.
```

### Example 3:
```
Input: nums = []
Output: 0
Explanation: An empty array has no consecutive sequence, so the answer is 0.
```

---

## Approach/Intuition

The naive idea is to **sort** the array and scan for consecutive runs, which works but costs O(n log n) — too slow given the problem explicitly demands O(n).

**Key Insight — hashing for O(1) existence checks:** If we dump all numbers into a **HashSet**, we get O(1) average-time lookups to check "does `x` exist in the array?". This lets us check, for any number, whether `number - 1` and `number + 1` are present without scanning the whole array again.

**The critical trick — only start counting from sequence starts:** If we naively tried extending a sequence from *every* number in the array, we'd redundantly re-count the same sequence many times (once from each of its members), degrading to O(n^2) in the worst case (e.g., a single run of `n` consecutive numbers would be re-walked from every starting point).

The fix: for each number `num` in the set, we only begin counting a sequence from it if `num - 1` is **NOT** in the set. This means `num` is guaranteed to be the **smallest element of its consecutive sequence** (a "sequence start"). Every consecutive run has exactly one such start, so each run gets counted **exactly once**, from its true beginning, walking forward (`num+1`, `num+2`, ...) until the chain breaks.

This one change — skipping any number that has a left neighbor in the set — is what takes the algorithm from O(n^2) down to true O(n) amortized, because across the entire array, the total work done by all the inner "extend the sequence" while-loops sums to O(n) (each number is visited by at most one extension chain, the one starting from its sequence's true start).

---

## Algorithm Steps

1. If `nums` is empty, return `0`.
2. Insert all elements of `nums` into a `HashSet<Integer>` called `numSet` (this also naturally deduplicates).
3. Initialize `longestStreak = 0`.
4. For each `num` in `numSet`:
   - Check if `num - 1` exists in `numSet`.
   - **If it does**, skip this number — it is not the start of a sequence (some other number will/has already counted this run from its true start).
   - **If it does not**, `num` is a sequence start:
     - Set `currentNum = num` and `currentStreak = 1`.
     - While `currentNum + 1` exists in `numSet`:
       - Increment `currentNum` and `currentStreak`.
     - Update `longestStreak = max(longestStreak, currentStreak)`.
5. Return `longestStreak`.

---

## Java Solution

**HashSet with Sequence-Start Optimization (O(n))**
```java
class Solution {
    public int longestConsecutive(int[] nums) {
        if (nums.length == 0) {
            return 0;
        }

        // Dump all numbers into a set for O(1) average lookups and automatic dedup
        Set<Integer> numSet = new HashSet<>();
        for (int num : nums) {
            numSet.add(num);
        }

        int longestStreak = 0;

        for (int num : numSet) {
            // Only attempt to build a sequence if num is the START of a sequence,
            // i.e., num - 1 is NOT present. This guarantees each sequence is
            // walked exactly once, from its true beginning.
            if (!numSet.contains(num - 1)) {
                int currentNum = num;
                int currentStreak = 1;

                // Extend forward as far as the consecutive chain goes
                while (numSet.contains(currentNum + 1)) {
                    currentNum++;
                    currentStreak++;
                }

                longestStreak = Math.max(longestStreak, currentStreak);
            }
        }

        return longestStreak;
    }
}
```

**Sorting Approach (O(n log n), simpler but slower)**
```java
class Solution {
    public int longestConsecutive(int[] nums) {
        if (nums.length == 0) {
            return 0;
        }

        // Sort so that consecutive values (if present) become adjacent
        Arrays.sort(nums);

        int longestStreak = 1;
        int currentStreak = 1;

        for (int i = 1; i < nums.length; i++) {
            if (nums[i] == nums[i - 1]) {
                continue; // Skip duplicates, they don't break or extend the streak
            } else if (nums[i] == nums[i - 1] + 1) {
                currentStreak++; // Extend the current run
            } else {
                // Run broken, start a new one
                longestStreak = Math.max(longestStreak, currentStreak);
                currentStreak = 1;
            }
        }

        // Account for a run that extends to the very end of the array
        return Math.max(longestStreak, currentStreak);
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- **HashSet approach:** O(n) — building the set is O(n). The nested while loop looks like it could be O(n^2), but because we only enter it from true sequence starts, every number in the array is visited by at most one "extend" walk across the entire execution. Summed over all sequence starts, the total work of all inner while-loops is O(n), so the overall complexity is O(n) + O(n) = O(n).
- **Sorting approach:** O(n log n), dominated by the sort.

**Space Complexity:**
- **HashSet approach:** O(n) — the HashSet stores up to `n` distinct integers.
- **Sorting approach:** O(1) to O(n), depending on the sort algorithm's internal space usage (Java's `Arrays.sort` for primitives is an in-place dual-pivot quicksort, O(log n) stack space; for boxed types it may use O(n) auxiliary space with TimSort).

---

## Additional Notes

- **Edge Cases:**
  - Empty array → return 0.
  - Array with all identical elements (e.g., `[5, 5, 5]`) → longest streak is 1 (duplicates collapse to a single value in the set).
  - Array with a single element → longest streak is 1.
  - Negative numbers and numbers spanning a huge range — the HashSet approach handles this fine since it doesn't depend on the value range, only on the count of elements.

- **Common Mistakes:**
  - Forgetting the "sequence start" check (`!numSet.contains(num - 1)`) and instead trying to extend a sequence from every number — this degrades performance to O(n^2) in the worst case (e.g., array `[1,2,3,...,100000]`).
  - Using a `List` instead of a `HashSet` for existence checks, which makes each `contains()` call O(n), destroying the overall time complexity.
  - Not deduplicating input — though a HashSet handles this automatically, a naive sorting solution must explicitly skip over duplicate adjacent values.
  - Confusing this problem with "longest increasing subsequence," which is a completely different (subsequence, not consecutive-value) problem solved with dynamic programming.

- **Alternative Approaches:**
  - **Union-Find (Disjoint Set Union):** Map each number to a DSU node and union `num` with `num + 1` whenever both exist; the answer is the size of the largest connected component. Works but is more complex and typically slower in practice than the HashSet approach for this specific problem.
  - **Sorting:** Simpler to reason about and implement, but does not meet the O(n) requirement.

- **Similar Problems:**
  - Longest Increasing Subsequence (different problem — order matters, values need not be consecutive)
  - Binary Tree Longest Consecutive Sequence
  - Consecutive Numbers Sum

- **Follow-up:**
  - What if you needed to return the actual sequence, not just its length? (Track `currentNum` at the point `currentStreak` was maximized, then reconstruct the range.)
  - What if the array were streamed and couldn't fit in memory? (Would require external sorting or approximate streaming techniques.)
