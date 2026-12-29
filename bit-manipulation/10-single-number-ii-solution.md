# Single Number II

## Problem Description

Given an integer array `nums` where every element appears three times except for one, which appears exactly once. Find the single element and return it. You must implement a solution with a linear runtime complexity and use only constant extra space.

**Constraints:**
- 1 <= nums.length <= 3 * 10^4
- -2^31 <= nums[i] <= 2^31 - 1
- Each element appears exactly three times except for one element which appears once

---

## Examples

### Example 1:
```
Input: nums = [2,2,3,2]
Output: 3
```

### Example 2:
```
Input: nums = [0,1,0,1,0,1,99]
Output: 99
```

---

## Approach/Intuition

**Key Challenge:** XOR doesn't work here (a ^ a ^ a = a, not 0)

**Multiple Approaches:**

**Approach 1: Bit Counting (Most Intuitive)**
- For each bit position (0-31):
  - Count how many numbers have that bit set
  - If count % 3 != 0, the single number has that bit set
  - Build result bit by bit

**Approach 2: State Machine with Bit Manipulation**
- Use two variables (ones, twos) to track bit occurrences
- ones: bits that appeared once or four times
- twos: bits that appeared twice or five times
- Reset when a bit appears three times

**Why Bit Counting Works:**
```
Numbers appearing 3 times contribute 3k bits at each position
Single number contributes 0 or 1 bit
Total bits % 3 gives the single number's bit
```

---

## Algorithm Steps

**Bit Counting Approach:**
1. For each bit position i (0 to 31):
   - Count how many numbers have bit i set
   - If `count % 3 == 1`, set bit i in result
2. Return result

**State Machine Approach:**
1. Initialize ones = 0, twos = 0
2. For each number:
   - Update twos: add bits that appear second time
   - Update ones: add bits that appear first time
   - Reset bits that appeared three times from both
3. Return ones (contains single number)

---

## Java Solution

**Approach 1: Bit Counting (Most Intuitive)**
```java
class Solution {
    public int singleNumber(int[] nums) {
        int result = 0;

        // Check each of 32 bits
        for (int i = 0; i < 32; i++) {
            int count = 0;

            // Count how many numbers have bit i set
            for (int num : nums) {
                if (((num >> i) & 1) == 1) {
                    count++;
                }
            }

            // If count is not multiple of 3, single number has this bit
            if (count % 3 != 0) {
                result |= (1 << i);
            }
        }

        return result;
    }
}
```

**Approach 2: State Machine (Optimal)**
```java
class Solution {
    public int singleNumber(int[] nums) {
        int ones = 0;  // Bits that appeared once (or 4, 7, ...)
        int twos = 0;  // Bits that appeared twice (or 5, 8, ...)

        for (int num : nums) {
            // Add to twos if it's already in ones
            twos |= (ones & num);

            // Add to ones
            ones ^= num;

            // Remove bits that appeared three times
            int threes = ones & twos;
            ones &= ~threes;
            twos &= ~threes;
        }

        return ones;
    }
}
```

**Approach 3: Generic Bit Manipulation**
```java
class Solution {
    public int singleNumber(int[] nums) {
        int ones = 0, twos = 0;

        for (int num : nums) {
            ones = (ones ^ num) & ~twos;
            twos = (twos ^ num) & ~ones;
        }

        return ones;
    }
}
```

**Approach 4: Sum Method (Uses Extra Space)**
```java
class Solution {
    public int singleNumber(int[] nums) {
        Set<Long> set = new HashSet<>();
        long sumSet = 0;
        long sumNums = 0;

        for (int num : nums) {
            if (set.add(num)) {
                sumSet += num;
            }
            sumNums += num;
        }

        return (int) ((3 * sumSet - sumNums) / 2);
    }
}
```

**Approach 5: HashMap (Not Optimal - O(n) Space)**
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

        return -1;
    }
}
```

---

## Complexity Analysis

**Bit Counting:**
- **Time Complexity:** O(32n) = O(n)
  - 32 bits × n numbers

- **Space Complexity:** O(1)

**State Machine:**
- **Time Complexity:** O(n)
  - Single pass through array

- **Space Complexity:** O(1)

**HashMap:**
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

---

## Additional Notes

- **Edge Cases:**
  - Single element array
  - Single number is 0
  - Single number is negative
  - Single number is maximum/minimum int

- **Common Mistakes:**
  - Trying to use XOR directly (doesn't work for 3x repetition)
  - Not handling negative numbers correctly
  - Integer overflow in sum approach

- **Why XOR Doesn't Work:**
  ```
  a ^ a = 0  (works for 2x repetition)
  a ^ a ^ a = a  (doesn't cancel for 3x!)

  Need different approach for 3x repetition
  ```

- **Bit Counting Visualization:**
  ```
  nums = [2, 2, 3, 2]
  Binary:
  2: 010
  2: 010
  3: 011
  2: 010

  Bit 0: 0+0+1+0 = 1 (1%3=1) → set in result
  Bit 1: 1+1+1+1 = 4 (4%3=1) → set in result
  Bit 2: 0+0+0+0 = 0 (0%3=0) → not set

  Result: 011 = 3 ✓
  ```

- **State Machine Logic:**
  ```
  ones: tracks bits seen odd number of times (1, 4, 7, ...)
  twos: tracks bits seen even number of times (2, 5, 8, ...)

  When bit appears 3 times: reset from both
  After all numbers: ones has single number's bits
  ```

- **State Machine Example:**
  ```
  nums = [2, 2, 2, 3]

  Process 2 (010):
  ones = 010, twos = 000

  Process 2 (010):
  ones = 000, twos = 010

  Process 2 (010):
  ones = 000, twos = 000 (reset after 3)

  Process 3 (011):
  ones = 011, twos = 000

  Result: ones = 3 ✓
  ```

- **Mathematical Approach:**
  ```
  3 × (sum of unique) - (sum of all) = 2 × single number

  Example: [2, 2, 2, 3]
  Unique: {2, 3}, sum = 5
  All: 2+2+2+3 = 9
  3×5 - 9 = 15 - 9 = 6
  6 / 2 = 3 ✓
  ```

- **General Pattern for k Repetitions:**
  ```
  For "appears k times except one":
  - Bit counting: count % k
  - Need log₂(k) state variables
  - For k=2: 1 variable (XOR)
  - For k=3: 2 variables (ones, twos)
  - For k=4: 2 variables
  ```

- **Applications:**
  - Error detection in data transmission
  - Finding anomalies in sensor data
  - Cryptographic applications
  - Hardware testing

- **Similar Problems:**
  - Single Number (appears twice)
  - Single Number III (two singles)
  - Missing Number
  - Find the Duplicate Number

- **Follow-up:**
  - What if elements appear k times? (generalize bit counting)
  - What if two elements appear once? (Single Number III)
  - What about space optimization? (Bit counting is already O(1))

- **Interview Tips:**
  - Start with bit counting (easier to explain)
  - Explain why XOR doesn't work for 3x
  - Walk through bit counting example
  - Mention state machine as optimization
  - Discuss generalization to k repetitions

- **Why State Machine is Harder:**
  ```
  Bit counting: Intuitive, easy to explain
  State machine: Faster, but requires deep bit manipulation understanding

  In interview: Start with bit counting
  If asked to optimize: Explain state machine
  ```

- **Generalized Solution for k:**
  ```java
  // For any k (number of repetitions)
  int singleNumber(int[] nums, int k) {
      int result = 0;
      for (int i = 0; i < 32; i++) {
          int count = 0;
          for (int num : nums) {
              if (((num >> i) & 1) == 1) {
                  count++;
              }
          }
          if (count % k != 0) {
              result |= (1 << i);
          }
      }
      return result;
  }
  ```
