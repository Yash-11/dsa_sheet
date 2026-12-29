# Single Number

## Problem Description

Given a non-empty array of integers `nums`, every element appears twice except for one. Find that single one. You must implement a solution with a linear runtime complexity and use only constant extra space.

**Constraints:**
- 1 <= nums.length <= 3 * 10^4
- -3 * 10^4 <= nums[i] <= 3 * 10^4
- Each element in the array appears twice except for one element which appears only once

---

## Examples

### Example 1:
```
Input: nums = [2,2,1]
Output: 1
```

### Example 2:
```
Input: nums = [4,1,2,1,2]
Output: 4
```

### Example 3:
```
Input: nums = [1]
Output: 1
```

---

## Approach/Intuition

**Key Insight:** XOR has special properties that make this problem trivial.

**XOR Properties:**
```
a ^ a = 0        (any number XOR itself is 0)
a ^ 0 = a        (any number XOR 0 is itself)
a ^ b ^ a = b    (XOR is commutative and associative)
```

**Strategy:**
- XOR all numbers together
- Duplicate numbers cancel out (become 0)
- Only the single number remains

**Why it works:**
```
nums = [4, 1, 2, 1, 2]
4 ^ 1 ^ 2 ^ 1 ^ 2
= 4 ^ (1 ^ 1) ^ (2 ^ 2)
= 4 ^ 0 ^ 0
= 4 ✓
```

---

## Algorithm Steps

1. Initialize `result = 0`
2. For each number in array:
   - XOR it with result: `result ^= num`
3. Return result

---

## Java Solution

**Approach 1: XOR (Optimal)**
```java
class Solution {
    public int singleNumber(int[] nums) {
        int result = 0;

        for (int num : nums) {
            result ^= num;  // XOR all numbers
        }

        return result;
    }
}
```

**Approach 1 (Alternative - Functional Style)**
```java
class Solution {
    public int singleNumber(int[] nums) {
        return Arrays.stream(nums).reduce(0, (a, b) -> a ^ b);
    }
}
```

**Approach 2: HashMap (Not Optimal - Uses O(n) Space)**
```java
class Solution {
    public int singleNumber(int[] nums) {
        Map<Integer, Integer> count = new HashMap<>();

        for (int num : nums) {
            count.put(num, count.getOrDefault(num, 0) + 1);
        }

        for (Map.Entry<Integer, Integer> entry : count.entrySet()) {
            if (entry.getValue() == 1) {
                return entry.getKey();
            }
        }

        return -1;  // Should never reach
    }
}
```

**Approach 3: HashSet (Not Optimal - Uses O(n) Space)**
```java
class Solution {
    public int singleNumber(int[] nums) {
        Set<Integer> set = new HashSet<>();

        for (int num : nums) {
            if (set.contains(num)) {
                set.remove(num);  // Remove duplicate
            } else {
                set.add(num);     // Add first occurrence
            }
        }

        return set.iterator().next();  // Return remaining element
    }
}
```

**Approach 4: Math (2 * sum of unique - sum of all)**
```java
class Solution {
    public int singleNumber(int[] nums) {
        Set<Integer> unique = new HashSet<>();
        int sumAll = 0;

        for (int num : nums) {
            unique.add(num);
            sumAll += num;
        }

        int sumUnique = 0;
        for (int num : unique) {
            sumUnique += num;
        }

        return 2 * sumUnique - sumAll;
    }
}
```

---

## Complexity Analysis

**XOR Approach (Optimal):**
- **Time Complexity:** O(n)
  - Single pass through array

- **Space Complexity:** O(1)
  - Only using one variable

**HashMap/HashSet:**
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

**Math Approach:**
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

---

## Additional Notes

- **Edge Cases:**
  - Single element array
  - Single number at beginning
  - Single number at end
  - Single number in middle
  - Large numbers (within int range)

- **Common Mistakes:**
  - Using HashMap when XOR is sufficient
  - Not understanding XOR properties
  - Trying to sort first (unnecessary)

- **XOR Truth Table:**
  ```
  A | B | A ^ B
  0 | 0 |   0
  0 | 1 |   1
  1 | 0 |   1
  1 | 1 |   0

  Key: Result is 1 only when bits are different
  ```

- **Step-by-step Example:**
  ```
  nums = [4, 1, 2, 1, 2]
  Binary:
  4 = 100
  1 = 001
  2 = 010
  1 = 001
  2 = 010

  XOR process:
  0   = 000
  ^4  = 100
  ^1  = 101
  ^2  = 111
  ^1  = 110
  ^2  = 100 = 4 ✓
  ```

- **Why XOR is Perfect for This:**
  ```
  Properties used:
  1. Self-inverse: a ^ a = 0
  2. Identity: a ^ 0 = a
  3. Commutative: a ^ b = b ^ a
  4. Associative: (a ^ b) ^ c = a ^ (b ^ c)

  These mean order doesn't matter, duplicates cancel
  ```

- **Visualization:**
  ```
  nums = [5, 3, 5, 3, 9]

  Think of it as:
  (5 ^ 5) ^ (3 ^ 3) ^ 9
  =   0   ^    0    ^ 9
  =             9

  Duplicates "cancel out" leaving single number
  ```

- **Mathematical Proof:**
  ```
  Let duplicate numbers be: a₁, a₁, a₂, a₂, ..., aₖ, aₖ
  Let single number be: b

  XOR of all:
  a₁ ^ a₁ ^ a₂ ^ a₂ ^ ... ^ aₖ ^ aₖ ^ b
  = 0 ^ 0 ^ ... ^ 0 ^ b
  = b ✓
  ```

- **Applications of XOR:**
  - Finding missing number
  - Swapping without temp variable
  - Finding two non-repeating elements
  - Encryption (simple XOR cipher)
  - Error detection
  - Parity checking

- **Similar Problems:**
  - Single Number II (appears 3 times)
  - Single Number III (two single numbers)
  - Missing Number (XOR approach)
  - Find the Duplicate Number
  - Find All Duplicates in Array

- **Follow-up Variations:**
  ```
  Q: What if every element appears 3 times except one?
  A: Use bit counting modulo 3 (see Single Number II)

  Q: What if two elements appear once, rest twice?
  A: XOR all, then partition based on rightmost set bit

  Q: What if we can't use XOR?
  A: Sum approach: 2*sum(unique) - sum(all)
  ```

- **Interview Tips:**
  - Immediately recognize XOR pattern
  - Explain XOR properties clearly
  - Walk through example with binary
  - Mention O(1) space as key advantage
  - Can mention alternative approaches but emphasize XOR is optimal

- **XOR Swap Trick (Related):**
  ```java
  // Swap without temp variable
  void swap(int a, int b) {
      a = a ^ b;
      b = a ^ b;  // b = (a ^ b) ^ b = a
      a = a ^ b;  // a = (a ^ b) ^ a = b
  }
  ```

- **Why This is Elegant:**
  ```
  HashMap: 20+ lines, O(n) space
  XOR: 3 lines, O(1) space

  Shows power of bit manipulation!
  ```
