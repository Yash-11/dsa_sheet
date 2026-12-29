# Two Sum

## Problem Description

Given an array of integers `nums` and an integer `target`, return the indices of the two numbers such that they add up to `target`.

You may assume that each input would have **exactly one solution**, and you may not use the *same* element twice.

You can return the answer in any order.

**Constraints:**
- 2 <= nums.length <= 10^4
- -10^9 <= nums[i] <= 10^9
- -10^9 <= target <= 10^9
- Only one valid answer exists

---

## Examples

### Example 1:
```
Input: nums = [2,7,11,15], target = 9
Output: [0,1]
Explanation: Because nums[0] + nums[1] == 9, we return [0, 1]
```

### Example 2:
```
Input: nums = [3,2,4], target = 6
Output: [1,2]
Explanation: nums[1] + nums[2] == 2 + 4 == 6, so we return [1, 2]
```

### Example 3:
```
Input: nums = [3,3], target = 6
Output: [0,1]
Explanation: The same value can appear twice as long as they are different indices (0 and 1)
```

---

## Approach/Intuition

**Brute Force (O(n²)):** For every element, scan the rest of the array to find its complement (`target - nums[i]`). This works but re-scans the array from scratch for every index, doing a lot of repeated work.

**Key Insight:** Instead of searching for the complement *after* fixing an index, we can remember every value we've already seen (and its index) as we walk the array once. Then, at each new index, we just check: "have I already seen `target - nums[i]`?" A **HashMap** gives us `O(1)` average lookup and insertion, so this check is essentially free.

**Why hashing works here:**
- We need fast membership testing ("does this value exist among the previously seen numbers?") plus the ability to retrieve the associated index.
- A `HashMap<Integer, Integer>` mapping `value -> index` gives both in O(1) average time, turning the nested-loop search into a single linear pass.
- We only need to store elements *before* the current index, which also naturally avoids using the same element twice.

**Strategy:**
1. Walk through `nums` once, keeping a map of value → index for everything seen so far.
2. At each index `i`, compute `complement = target - nums[i]`.
3. If `complement` is already in the map, we found our pair — return `[map.get(complement), i]`.
4. Otherwise, insert `nums[i] -> i` into the map and continue.

---

## Algorithm Steps

1. Create an empty `HashMap<Integer, Integer>` called `seen` (value → index).
2. Iterate over `nums` with index `i` from `0` to `n - 1`:
   - Compute `complement = target - nums[i]`.
   - If `seen` contains `complement`, return `new int[]{seen.get(complement), i}`.
   - Otherwise, put `nums[i] -> i` into `seen`.
3. Since the problem guarantees exactly one solution, the loop is guaranteed to return before it ends. (Return an empty/placeholder array afterward to satisfy the compiler.)

---

## Java Solution

**Optimal: One-Pass Hash Map**
```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        // Map from value -> index of that value
        Map<Integer, Integer> seen = new HashMap<>();

        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];

            // Check if the complement was already seen earlier in the array
            if (seen.containsKey(complement)) {
                return new int[] { seen.get(complement), i };
            }

            // Remember this value and its index for future lookups
            seen.put(nums[i], i);
        }

        // Problem guarantees a solution exists, so this line is unreachable
        throw new IllegalArgumentException("No two sum solution exists");
    }
}
```

**Brute Force: Nested Loop**
```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        for (int i = 0; i < nums.length; i++) {
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[i] + nums[j] == target) {
                    return new int[] { i, j };
                }
            }
        }
        throw new IllegalArgumentException("No two sum solution exists");
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Optimal: A single pass through the array; each `containsKey`/`get`/`put` on the HashMap is O(1) on average.
- Brute force (for comparison): O(n²) due to the nested loop checking every pair.

**Space Complexity:** O(n)
- The HashMap can store up to `n` entries in the worst case (when the match is found at the very last element).
- Brute force uses O(1) extra space but pays for it with much slower runtime.

---

## Additional Notes

- **Edge Cases:**
  - Two identical values summing to the target (e.g., `[3,3]`, `target = 6`) — handled correctly because we check `seen` *before* inserting the current element, so an element never pairs with itself.
  - Negative numbers and negative targets — HashMap handles any `Integer` key, including negatives, without special casing.
  - Smallest valid input size (`nums.length == 2`).

- **Common Mistakes:**
  - Inserting `nums[i]` into the map *before* checking for the complement — this can incorrectly let an element pair with itself.
  - Using a `HashSet` instead of a `HashMap` when you actually need the *index*, not just whether the value exists.
  - Forgetting that indices, not values, must be returned.
  - Assuming the array is sorted (it isn't guaranteed to be) and trying to apply two-pointer directly without sorting (which would also scramble original indices).

- **Alternative Approaches:**
  - **Two-Pointer after sorting:** Sort a copy of `(value, originalIndex)` pairs, then use two pointers from both ends. Works in O(n log n) time but requires tracking original indices separately since sorting destroys the original order.
  - **Two-Pass Hash Map:** First build the map with all values, then loop again checking complements. Slightly less efficient than one-pass since it does two full traversals, and needs extra care to avoid matching an element with itself.

- **Similar Problems:**
  - 3Sum
  - 4Sum
  - Two Sum II - Input Array Is Sorted
  - Two Sum III - Data Structure Design
  - Subarray Sum Equals K

- **Follow-up:**
  - What if the array is already sorted? (Two-pointer technique becomes O(n) with O(1) extra space.)
  - What if you need *all* pairs that sum to target, not just one? (Requires handling duplicates carefully.)
  - What if the input is a stream and you can't store the whole array? (Two Sum III - Data Structure Design.)
