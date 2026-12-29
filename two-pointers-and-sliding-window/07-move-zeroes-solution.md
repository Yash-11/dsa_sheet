# Move Zeroes

## Problem Description

Given an integer array `nums`, move all `0`'s to the end of it while maintaining the **relative order** of the non-zero elements.

**Note** that you must do this **in-place** without making a copy of the array.

**Constraints:**
- 1 <= nums.length <= 10^4
- -2^31 <= nums[i] <= 2^31 - 1

---

## Examples

### Example 1:
```
Input: nums = [0,1,0,3,12]
Output: [1,3,12,0,0]
Explanation: All non-zero elements (1, 3, 12) keep their relative order, and the two zeroes are pushed to the end.
```

### Example 2:
```
Input: nums = [0]
Output: [0]
Explanation: A single zero has nowhere to move; the array stays the same.
```

### Example 3:
```
Input: nums = [1,0,2,0,0,3,4]
Output: [1,2,3,4,0,0,0]
Explanation: The non-zero elements 1, 2, 3, 4 keep their original relative order, followed by all three zeroes.
```

---

## Approach/Intuition

This is another instance of the **fast/slow pointer** (read/write pointer) pattern, closely related to Remove Duplicates from Sorted Array and Remove Element — the shared theme is **in-place array partitioning while preserving relative order**.

**Key Insight:** We want to partition the array into "non-zero elements" (compacted to the front, in original order) followed by "zero elements" (filling the rest). We can do this in a single pass:
- `slow` marks the next position where a non-zero value should be written — everything before it is the finalized, compacted non-zero prefix.
- `fast` scans through the array looking for non-zero values.

Whenever `fast` finds a non-zero value, we place it at `nums[slow]` and advance `slow`. Because `slow` never moves faster than `fast`, we never lose data — any element at `nums[slow]` about to be overwritten has already been read by `fast` in an earlier (or the same) iteration.

**Handling the trailing zeroes:** After the main scan, every index from `slow` to the end must be zero (since all non-zero values have already been moved to the front). Rather than tracking which of these were "original" zeroes, we simply fill the remaining tail with zeroes — this is safe and simple.

**Alternative "swap" formulation:** Instead of a separate fill-pass, we can swap `nums[slow]` and `nums[fast]` whenever `nums[fast]` is non-zero. This keeps every element that's already been passed over in a valid state at all times (zeroes get pushed backward incrementally) and avoids a second pass, at the cost of some extra (harmless) swaps when `slow == fast`.

---

## Algorithm Steps

**Two-pass version (write non-zero, then fill zero):**
1. Initialize `slow = 0`
2. For `fast` from `0` to `n - 1`:
   - If `nums[fast] != 0`, set `nums[slow] = nums[fast]` and increment `slow`
3. For all indices from `slow` to `n - 1`, set `nums[i] = 0`

**Single-pass swap version:**
1. Initialize `slow = 0`
2. For `fast` from `0` to `n - 1`:
   - If `nums[fast] != 0`:
     - Swap `nums[slow]` and `nums[fast]`
     - Increment `slow`

---

## Java Solution

**Two-Pointer Swap Approach (Optimal, single pass)**
```java
class Solution {
    public void moveZeroes(int[] nums) {
        int slow = 0; // next position to place a non-zero value

        for (int fast = 0; fast < nums.length; fast++) {
            if (nums[fast] != 0) {
                // Swap brings the non-zero value to `slow` and pushes
                // whatever was at `slow` (0 or already-placed value) to `fast`
                int temp = nums[slow];
                nums[slow] = nums[fast];
                nums[fast] = temp;
                slow++;
            }
        }
    }
}
```

**Two-Pointer Overwrite-Then-Fill Approach (Alternative, two passes, fewer writes)**
```java
class Solution {
    public void moveZeroes(int[] nums) {
        int slow = 0;

        // Pass 1: compact all non-zero values to the front, in order
        for (int fast = 0; fast < nums.length; fast++) {
            if (nums[fast] != 0) {
                nums[slow] = nums[fast];
                slow++;
            }
        }

        // Pass 2: fill the remaining tail with zeroes
        for (int i = slow; i < nums.length; i++) {
            nums[i] = 0;
        }
    }
}
```

**Brute Force with Extra Space (for comparison, not in-place)**
```java
class Solution {
    public void moveZeroes(int[] nums) {
        int n = nums.length;
        int[] result = new int[n];
        int index = 0;

        // Copy non-zero values first
        for (int num : nums) {
            if (num != 0) {
                result[index++] = num;
            }
        }
        // Remaining positions in `result` default to 0

        System.arraycopy(result, 0, nums, 0, n);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Both the swap version and the overwrite-then-fill version make a single pass with `fast`, doing O(1) work per element
- `slow` only moves forward, so total pointer movement is bounded by `n`

**Space Complexity:** O(1)
- All approaches shown (except the explicit brute-force comparison) modify `nums` in-place using only a couple of integer variables

---

## Additional Notes

- **Edge Cases:**
  - Array of all zeroes → nothing changes
  - Array with no zeroes → nothing changes (every element is already "non-zero compacted")
  - Single-element array → trivially already correct
  - Zeroes already at the end → the swap version does redundant self-swaps but remains correct; the overwrite-fill version does no unnecessary writes in this case beyond re-zeroing the tail

- **Common Mistakes:**
  - Using `nums[fast] > 0` instead of `nums[fast] != 0` — the array can contain **negative** non-zero numbers, which must also be preserved and moved
  - Not preserving relative order — e.g., naively swapping zero/non-zero pairs found anywhere in the array without a consistent forward scan can reorder non-zero elements
  - Allocating a new array or list — violates the explicit "in-place, no copy" requirement of the problem
  - In the swap approach, forgetting that `slow <= fast` always holds, so the swap never accidentally overwrites an unread element

- **Visualization:**
  ```
  nums = [0,1,0,3,12]
           0 1 2 3 4   (indices)

  Swap approach:
  slow=0
  fast=0: nums[0]=0 -> skip
  fast=1: nums[1]=1 != 0 -> swap(nums[0],nums[1]) -> [1,0,0,3,12], slow=1
  fast=2: nums[2]=0 -> skip
  fast=3: nums[3]=3 != 0 -> swap(nums[1],nums[3]) -> [1,3,0,0,12], slow=2
  fast=4: nums[4]=12 != 0 -> swap(nums[2],nums[4]) -> [1,3,12,0,0], slow=3

  Result: [1,3,12,0,0]
  ```

- **Alternative Approaches:**
  - Copy to a new array (shown above): O(n) time, O(n) space — simple but violates the in-place constraint
  - Overwrite-then-fill: O(n) time, O(1) space, does fewer total writes than the swap version when there are many zeroes (since it doesn't write zero values back into already-zero positions during the compaction pass)
  - Swap version: O(n) time, O(1) space, single pass, but performs some redundant swaps when `slow == fast`

- **Similar Problems:**
  - Remove Element
  - Remove Duplicates from Sorted Array
  - Sort Colors (Dutch National Flag problem)
  - Segregate positive and negative numbers in an array

- **Follow-up:**
  - What if we needed to minimize the total number of write operations? (Prefer the overwrite-then-fill version, since it only writes to an index when the value there actually changes, especially when the input has very few zeroes)
  - What if we needed to move all zeroes to the front instead of the end? (Same pattern with a pointer scanning from the end backward, or by inverting the condition)
