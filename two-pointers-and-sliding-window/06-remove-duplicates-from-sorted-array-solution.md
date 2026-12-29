# Remove Duplicates from Sorted Array

## Problem Description

Given an integer array `nums` sorted in **non-decreasing order**, remove the duplicates **in-place** such that each unique element appears only **once**. The relative order of the elements should be kept the **same**. Then return the number of unique elements in `nums`.

Consider the number of unique elements of `nums` to be `k`. To get accepted, you need to do the following things:
- Change the array `nums` such that the first `k` elements of `nums` contain the unique elements in the order they were present in `nums` initially. The remaining elements of `nums` are not important, as well as the size of `nums`.
- Return `k`.

**Constraints:**
- 1 <= nums.length <= 3 * 10^4
- -100 <= nums[i] <= 100
- `nums` is sorted in non-decreasing order

---

## Examples

### Example 1:
```
Input: nums = [1,1,2]
Output: 2, nums = [1,2,_]
Explanation: Your function should return k = 2, with the first two elements of nums being 1 and 2 respectively.
It does not matter what you leave beyond the returned k (hence they are underscores).
```

### Example 2:
```
Input: nums = [0,0,1,1,1,2,2,3,3,4]
Output: 5, nums = [0,1,2,3,4,_,_,_,_,_]
Explanation: Your function should return k = 5, with the first five elements of nums being 0, 1, 2, 3, and 4 respectively.
It does not matter what you leave beyond the returned k.
```

### Example 3:
```
Input: nums = [1]
Output: 1, nums = [1]
Explanation: A single-element array has exactly one unique element already.
```

---

## Approach/Intuition

This is the classic **fast/slow pointer** (also called read/write pointer) pattern for in-place array compaction.

**Key Insight:** Because the array is sorted, all duplicate values are guaranteed to be **adjacent**. This means we never need to look ahead more than one element back — a value is a duplicate if and only if it equals the value immediately before it in the (growing) unique prefix.

**Strategy:** Use two pointers moving in the *same direction*, unlike the "opposite ends" two-pointer pattern seen in problems like Two Sum II:
- `slow` marks the boundary of the unique elements written so far — everything at index `< slow` is finalized and unique.
- `fast` scans ahead through the array looking for the next value that differs from the last written value.

Whenever `fast` finds a new, distinct value, we "write" it into position `slow` and advance `slow`. Elements between the old and new `slow` positions get silently overwritten by later unique values, and anything beyond the final `slow` is irrelevant per the problem statement.

**Why this is O(n) and in-place:** `fast` visits every element exactly once, and `slow` never moves faster than `fast`, so we never overwrite a value before `fast` has already read it.

---

## Algorithm Steps

1. If the array is empty, return `0`
2. Initialize `slow = 1` (index 0 is trivially unique, it has nothing before it)
3. For `fast` from `1` to `n - 1`:
   - If `nums[fast] != nums[slow - 1]` (current value differs from the last written unique value):
     - Set `nums[slow] = nums[fast]`
     - Increment `slow`
4. Return `slow` (the count of unique elements, which is also the length of the unique prefix)

---

## Java Solution

**Two-Pointer (Fast/Slow) Approach (Optimal)**
```java
class Solution {
    public int removeDuplicates(int[] nums) {
        if (nums.length == 0) {
            return 0;
        }

        // slow marks the next position to write a unique value;
        // everything before it (indices 0..slow-1) is the finalized unique prefix
        int slow = 1;

        for (int fast = 1; fast < nums.length; fast++) {
            // Because the array is sorted, duplicates are always adjacent,
            // so comparing against the last written value is enough
            if (nums[fast] != nums[slow - 1]) {
                nums[slow] = nums[fast];
                slow++;
            }
        }

        return slow;
    }
}
```

**Alternative Formulation (comparing against nums[slow] before increment)**
```java
class Solution {
    public int removeDuplicates(int[] nums) {
        if (nums.length == 0) {
            return 0;
        }

        int slow = 0; // index of the last unique element written

        for (int fast = 1; fast < nums.length; fast++) {
            if (nums[fast] != nums[slow]) {
                slow++;
                nums[slow] = nums[fast];
            }
        }

        return slow + 1; // count of unique elements
    }
}
```

**Brute Force with Extra Space (for comparison, not in-place)**
```java
import java.util.LinkedHashSet;
import java.util.Set;

class Solution {
    public int removeDuplicates(int[] nums) {
        // Not O(1) space, but conceptually simple: collect unique values,
        // then copy them back into the original array
        Set<Integer> uniqueValues = new LinkedHashSet<>();
        for (int num : nums) {
            uniqueValues.add(num);
        }

        int i = 0;
        for (int value : uniqueValues) {
            nums[i++] = value;
        }

        return uniqueValues.size();
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- `fast` traverses the entire array exactly once
- `slow` only ever moves forward, at most `n` times total

**Space Complexity:** O(1)
- Modifies `nums` in-place using only two integer pointers, meeting the problem's in-place requirement
- (The brute-force alternative uses O(n) extra space for the set and is shown only for contrast)

---

## Additional Notes

- **Edge Cases:**
  - Empty array → return `0` immediately (guard against `nums.length == 0`, though constraints say `length >= 1`)
  - Single-element array → already has exactly 1 unique element
  - Array with no duplicates at all → `slow` advances every iteration, final `k == n`
  - Array where every element is identical → `k == 1`

- **Common Mistakes:**
  - Comparing `nums[fast]` to `nums[fast - 1]` instead of to the last *written* unique value (`nums[slow - 1]`) — these coincide before any duplicates are skipped but diverge once duplicates start being overwritten
  - Trying to use a `HashSet` or extra array — technically works but violates the O(1) extra space expectation of the "in-place" requirement
  - Forgetting that the array is sorted and instead writing an O(n^2) or O(n log n) dedup algorithm meant for unsorted input
  - Off-by-one when initializing `slow` (starting at `0` vs `1` changes the comparison logic — see the two equivalent formulations above)

- **Visualization:**
  ```
  nums = [0,0,1,1,1,2,2,3,3,4]
           0 1 2 3 4 5 6 7 8 9  (indices)

  slow=1
  fast=1: nums[1]=0 == nums[0]=0 -> skip
  fast=2: nums[2]=1 != nums[0]=0 -> write nums[1]=1, slow=2
  fast=3: nums[3]=1 == nums[1]=1 -> skip
  fast=4: nums[4]=1 == nums[1]=1 -> skip
  fast=5: nums[5]=2 != nums[1]=1 -> write nums[2]=2, slow=3
  fast=6: nums[6]=2 == nums[2]=2 -> skip
  fast=7: nums[7]=3 != nums[2]=2 -> write nums[3]=3, slow=4
  fast=8: nums[8]=3 == nums[3]=3 -> skip
  fast=9: nums[9]=4 != nums[3]=3 -> write nums[4]=4, slow=5

  Result: nums = [0,1,2,3,4,_,_,_,_,_], return k = 5
  ```

- **Alternative Approaches:**
  - Set-based deduplication with a copy-back pass: O(n) time but O(n) space — doesn't satisfy the "in-place" spirit of the problem
  - Binary search to find the next distinct value's boundary — theoretically interesting for arrays with very long runs of duplicates, but adds complexity without improving worst-case time

- **Similar Problems:**
  - Remove Duplicates from Sorted Array II (allow up to 2 occurrences)
  - Remove Element
  - Move Zeroes
  - Remove Duplicates from Sorted List

- **Follow-up:**
  - What if duplicates could appear up to twice (not just once)? (LeetCode's "Remove Duplicates from Sorted Array II" — track a count or compare against `nums[slow - 2]`)
  - What if the array were unsorted? (Would require a hash set to track seen values, losing the O(1) space property)
