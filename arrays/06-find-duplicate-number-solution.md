# Find the Duplicate Number

## Problem Description

Given an array of integers `nums` containing `n + 1` integers where each integer is in the range `[1, n]` inclusive. There is only one repeated number in `nums`, return this repeated number. You must solve the problem without modifying the array `nums` and using only constant extra space.

**Constraints:**
- 1 <= n <= 10^5
- nums.length == n + 1
- 1 <= nums[i] <= n
- All integers appear only once except for one integer which appears two or more times

---

## Examples

### Example 1:
```
Input: nums = [1,3,4,2,2]
Output: 2
Explanation: 2 appears twice.
```

### Example 2:
```
Input: nums = [3,1,3,4,2]
Output: 3
Explanation: 3 appears twice.
```

### Example 3:
```
Input: nums = [3,3,3,3,3]
Output: 3
Explanation: 3 appears five times.
```

---

## Approach/Intuition

**Key Constraint:** Cannot modify array and must use O(1) space.

**Floyd's Cycle Detection (Tortoise and Hare):**
- Treat array as a linked list where `nums[i]` points to index `nums[i]`
- Since there's a duplicate, there must be a cycle
- Use slow and fast pointers to detect cycle
- Find the entrance to the cycle (which is the duplicate number)

**Why it works:**
- Since values are in range [1, n] and array has n+1 elements, we can use indices as "next" pointers
- The duplicate value creates multiple pointers to same index, forming a cycle
- Finding cycle entrance gives us the duplicate

---

## Algorithm Steps

1. **Phase 1: Detect cycle**
   - Use slow (moves 1 step) and fast (moves 2 steps) pointers
   - Move until they meet inside the cycle

2. **Phase 2: Find entrance**
   - Reset one pointer to start
   - Move both pointers one step at a time
   - Where they meet is the duplicate number

---

## Java Solution

**Optimal: Floyd's Cycle Detection (O(1) Space)**
```java
class Solution {
    public int findDuplicate(int[] nums) {
        // Phase 1: Find intersection point in the cycle
        int slow = nums[0];
        int fast = nums[0];

        do {
            slow = nums[slow];           // Move 1 step
            fast = nums[nums[fast]];     // Move 2 steps
        } while (slow != fast);

        // Phase 2: Find entrance to the cycle (duplicate number)
        slow = nums[0];
        while (slow != fast) {
            slow = nums[slow];
            fast = nums[fast];
        }

        return slow;  // or fast, both point to duplicate
    }
}
```

**Alternative: HashSet (O(n) Space - violates constraint)**
```java
class Solution {
    public int findDuplicate(int[] nums) {
        Set<Integer> seen = new HashSet<>();

        for (int num : nums) {
            if (seen.contains(num)) {
                return num;
            }
            seen.add(num);
        }

        return -1;
    }
}
```

**Alternative: Sort and Compare (Modifies array - violates constraint)**
```java
class Solution {
    public int findDuplicate(int[] nums) {
        Arrays.sort(nums);

        for (int i = 1; i < nums.length; i++) {
            if (nums[i] == nums[i - 1]) {
                return nums[i];
            }
        }

        return -1;
    }
}
```

---

## Complexity Analysis

**Floyd's Cycle Detection:**
- **Time Complexity:** O(n)
  - Phase 1: At most O(n) steps to detect cycle
  - Phase 2: At most O(n) steps to find entrance
  - Total: O(n)

- **Space Complexity:** O(1)
  - Only using two pointer variables
  - No modification to original array

**HashSet Approach:**
- **Time:** O(n), **Space:** O(n) - violates space constraint

**Sort Approach:**
- **Time:** O(n log n), **Space:** O(1) - violates no-modify constraint

---

## Additional Notes

- **Edge Cases:**
  - Minimum array size [1, 1]
  - Duplicate appears exactly twice
  - Duplicate appears multiple times
  - Duplicate is 1 or n

- **Common Mistakes:**
  - Not understanding why cycle detection works here
  - Trying to use extra space (HashSet)
  - Modifying the array (sorting)
  - Confusing with "Missing Number" problem

- **Why Floyd's Algorithm Works:**
  - Array values act as "next" pointers
  - Duplicate creates multiple pointers to same node
  - This forms a cycle in the implicit linked list
  - Cycle entrance = duplicate value

- **Visualization:**
  ```
  nums = [1,3,4,2,2]
  Index: 0 1 2 3 4

  0 → 1 → 3 → 2 → 4 → 2 (cycle back to index 2)
  ```

- **Similar Problems:**
  - Linked List Cycle II
  - Find Missing Number
  - Happy Number
