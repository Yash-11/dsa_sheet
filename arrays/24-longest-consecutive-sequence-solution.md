# Longest Consecutive Sequence

## Problem Description

Given an unsorted array of integers `nums`, return the length of the longest consecutive elements sequence. You must write an algorithm that runs in `O(n)` time.

**Constraints:**
- 0 <= nums.length <= 10^5
- -10^9 <= nums[i] <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [100,4,200,1,3,2]
Output: 4
Explanation: The longest consecutive sequence is [1, 2, 3, 4]. Length is 4.
```

### Example 2:
```
Input: nums = [0,3,7,2,5,8,4,6,0,1]
Output: 9
Explanation: The longest consecutive sequence is [0,1,2,3,4,5,6,7,8]. Length is 9.
```

---

## Approach/Intuition

**Key Insight:** Use a HashSet for O(1) lookup to build sequences.

**Strategy:**
1. Add all numbers to a HashSet
2. For each number, check if it's the start of a sequence (num-1 doesn't exist)
3. If it's a start, count how many consecutive numbers follow it
4. Track maximum length found

**Why HashSet:**
- O(1) lookup to check if number exists
- Allows us to identify sequence starts efficiently
- No need to sort (which would be O(n log n))

---

## Algorithm Steps

1. Add all numbers to HashSet (remove duplicates, enable O(1) lookup)
2. Initialize maxLength = 0
3. For each number in set:
   - If num-1 is NOT in set (this is a sequence start):
     - Initialize currentNum = num, currentLength = 1
     - While currentNum+1 exists in set:
       - Increment currentNum and currentLength
     - Update maxLength if currentLength is larger
4. Return maxLength

---

## Java Solution

**Optimal: O(n) Time, O(n) Space**
```java
class Solution {
    public int longestConsecutive(int[] nums) {
        if (nums.length == 0) return 0;

        Set<Integer> numSet = new HashSet<>();

        // Add all numbers to set
        for (int num : nums) {
            numSet.add(num);
        }

        int maxLength = 0;

        // Check each number as potential sequence start
        for (int num : numSet) {
            // Only start counting if this is the beginning of a sequence
            if (!numSet.contains(num - 1)) {
                int currentNum = num;
                int currentLength = 1;

                // Count consecutive numbers
                while (numSet.contains(currentNum + 1)) {
                    currentNum++;
                    currentLength++;
                }

                maxLength = Math.max(maxLength, currentLength);
            }
        }

        return maxLength;
    }
}
```

**Alternative: Sorting (O(n log n) Time)**
```java
class Solution {
    public int longestConsecutive(int[] nums) {
        if (nums.length == 0) return 0;

        Arrays.sort(nums);

        int maxLength = 1;
        int currentLength = 1;

        for (int i = 1; i < nums.length; i++) {
            // Skip duplicates
            if (nums[i] == nums[i - 1]) {
                continue;
            }

            // Consecutive number found
            if (nums[i] == nums[i - 1] + 1) {
                currentLength++;
            } else {
                // Sequence broken, restart
                maxLength = Math.max(maxLength, currentLength);
                currentLength = 1;
            }
        }

        return Math.max(maxLength, currentLength);
    }
}
```

---

## Complexity Analysis

**HashSet Approach (Optimal):**
- **Time Complexity:** O(n)
  - Building set: O(n)
  - Iterating through set: O(n)
  - Each number is visited at most twice (once as start, once in while loop)
  - Total: O(n)

- **Space Complexity:** O(n)
  - HashSet stores all unique numbers

**Sorting Approach:**
- **Time Complexity:** O(n log n)
  - Sorting dominates

- **Space Complexity:** O(1) or O(n)
  - Depends on sorting algorithm

---

## Additional Notes

- **Edge Cases:**
  - Empty array → return 0
  - Single element → return 1
  - All duplicates → return 1
  - No consecutive numbers → return 1
  - Entire array is consecutive → return n

- **Common Mistakes:**
  - Not checking if `num-1` exists (counting same sequence multiple times)
  - Not handling duplicates properly
  - Using sorting (violates O(n) time requirement)

- **Why Check `!numSet.contains(num - 1)`:**
  ```
  Without this check:
  [1, 2, 3, 4]

  Start from 1: count 1→2→3→4 = 4
  Start from 2: count 2→3→4 = 3
  Start from 3: count 3→4 = 2
  Start from 4: count 4 = 1

  Wasteful! We only want to start from sequence beginnings.
  ```

- **Step-by-step Example:**
  ```
  nums = [100, 4, 200, 1, 3, 2]
  set = {100, 4, 200, 1, 3, 2}

  num=100: 99 not in set ✓ start
           count: 100 (no 101) → length=1

  num=4: 3 in set ✗ skip (not a start)

  num=200: 199 not in set ✓ start
           count: 200 (no 201) → length=1

  num=1: 0 not in set ✓ start
         count: 1→2→3→4 (no 5) → length=4

  num=3: 2 in set ✗ skip
  num=2: 1 in set ✗ skip

  maxLength = 4
  ```

- **Similar Problems:**
  - Binary Tree Longest Consecutive Sequence
  - Longest Consecutive Sequence II
  - Maximum Length of Repeated Subarray

- **Follow-up:**
  - What if we need to return the actual sequence?
  - What if duplicates should count toward length?

- **Interview Tips:**
  - Mention sorting approach first (shows you understand basics)
  - Then explain why O(n log n) doesn't meet requirement
  - Introduce HashSet approach
  - Emphasize the optimization of starting only from sequence beginnings
