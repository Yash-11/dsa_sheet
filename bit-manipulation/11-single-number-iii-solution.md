# Single Number III

## Problem Description

Given an integer array `nums`, in which exactly two elements appear only once and all the other elements appear exactly twice. Find the two elements that appear only once. You can return the answer in any order. You must write an algorithm that runs in linear runtime complexity and uses only constant extra space.

**Constraints:**
- 2 <= nums.length <= 3 * 10^4
- -2^31 <= nums[i] <= 2^31 - 1
- Each number appears exactly twice except for two numbers that appear once

---

## Examples

### Example 1:
```
Input: nums = [1,2,1,3,2,5]
Output: [3,5]
Explanation: 3 and 5 appear once
```

### Example 2:
```
Input: nums = [-1,0]
Output: [-1,0]
```

### Example 3:
```
Input: nums = [0,1]
Output: [0,1]
```

---

## Approach/Intuition

**Challenge:** Two single numbers instead of one.

**Key Insight:**
1. XOR all numbers → get XOR of the two single numbers (a ^ b)
2. Find any set bit in (a ^ b) → this bit differs between a and b
3. Partition numbers into two groups based on this bit
4. XOR each group separately to find a and b

**Why This Works:**
```
All numbers: [1, 2, 1, 3, 2, 5]
XOR all: 1^2^1^3^2^5 = 3^5 = 6 (binary: 110)

Bit 1 is set in result (3^5)
Means 3 and 5 differ at bit 1

Partition by bit 1:
Group 1 (bit 1 = 0): [1, 1, 5] → XOR = 5
Group 2 (bit 1 = 1): [2, 2, 3] → XOR = 3
```

---

## Algorithm Steps

1. XOR all numbers → get `xor = a ^ b`
2. Find any set bit in xor (use rightmost: `xor & -xor`)
3. Partition numbers into two groups:
   - Group 1: numbers with that bit set
   - Group 2: numbers with that bit not set
4. XOR each group to find the two single numbers
5. Return the two numbers

---

## Java Solution

**Optimal Approach**
```java
class Solution {
    public int[] singleNumber(int[] nums) {
        // Step 1: XOR all numbers to get a ^ b
        int xor = 0;
        for (int num : nums) {
            xor ^= num;
        }

        // Step 2: Find rightmost set bit in xor
        // This bit is different in a and b
        int rightmostBit = xor & -xor;

        // Step 3 & 4: Partition and find the two numbers
        int num1 = 0, num2 = 0;

        for (int num : nums) {
            if ((num & rightmostBit) == 0) {
                num1 ^= num;  // Group 1
            } else {
                num2 ^= num;  // Group 2
            }
        }

        return new int[]{num1, num2};
    }
}
```

**Alternative: Finding Any Set Bit**
```java
class Solution {
    public int[] singleNumber(int[] nums) {
        int xor = 0;
        for (int num : nums) {
            xor ^= num;
        }

        // Find any set bit (using different method)
        int setBit = 1;
        while ((xor & setBit) == 0) {
            setBit <<= 1;
        }

        int num1 = 0, num2 = 0;
        for (int num : nums) {
            if ((num & setBit) == 0) {
                num1 ^= num;
            } else {
                num2 ^= num;
            }
        }

        return new int[]{num1, num2};
    }
}
```

**Using HashSet (Not Optimal - O(n) Space)**
```java
class Solution {
    public int[] singleNumber(int[] nums) {
        Set<Integer> set = new HashSet<>();

        for (int num : nums) {
            if (!set.add(num)) {
                set.remove(num);  // Remove duplicate
            }
        }

        int[] result = new int[2];
        int i = 0;
        for (int num : set) {
            result[i++] = num;
        }

        return result;
    }
}
```

**Using HashMap (Not Optimal)**
```java
class Solution {
    public int[] singleNumber(int[] nums) {
        Map<Integer, Integer> count = new HashMap<>();

        for (int num : nums) {
            count.put(num, count.getOrDefault(num, 0) + 1);
        }

        int[] result = new int[2];
        int i = 0;

        for (Map.Entry<Integer, Integer> entry : count.entrySet()) {
            if (entry.getValue() == 1) {
                result[i++] = entry.getKey();
            }
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Optimal Approach:**
- **Time Complexity:** O(n)
  - Two passes through array
  - Each element processed twice

- **Space Complexity:** O(1)
  - Only using constant variables

**HashMap/HashSet:**
- **Time Complexity:** O(n)
- **Space Complexity:** O(n)

---

## Additional Notes

- **Edge Cases:**
  - Minimum array size (two elements)
  - Negative numbers
  - Zero as one of the singles
  - Large numbers

- **Common Mistakes:**
  - Not understanding partition step
  - Using wrong bit to partition
  - Forgetting duplicates also get partitioned correctly

- **Why `-xor` Gets Rightmost Set Bit:**
  ```
  xor  =  00110100  (52)
  -xor =  11001100  (-52 in two's complement)

  xor & -xor = 00000100  (isolates rightmost set bit)

  Two's complement flips all bits and adds 1
  This clever trick isolates the rightmost 1
  ```

- **Step-by-step Example:**
  ```
  nums = [1, 2, 1, 3, 2, 5]

  Step 1: XOR all
  1^2^1^3^2^5 = 3^5 = 6 (binary: 110)

  Step 2: Rightmost bit
  6 & -6 = 110 & 11111010 = 010 = 2

  Step 3: Partition by bit 1
  Group 1 (bit 1 = 0): 1, 1, 5
  Group 2 (bit 1 = 1): 2, 2, 3

  Step 4: XOR each group
  Group 1: 1^1^5 = 5
  Group 2: 2^2^3 = 3

  Result: [5, 3] ✓
  ```

- **Why Partition Works:**
  ```
  The differing bit separates a and b
  Duplicates stay together (same bit value)
  Each group becomes "Single Number I" problem
  ```

- **Visualization:**
  ```
  a = 3 = 011
  b = 5 = 101

  a ^ b = 110 (bits that differ)

  Choose any set bit (say bit 1):
  - If bit 1 is set: includes b=5 and its duplicates
  - If bit 1 is not set: includes a=3 and its duplicates
  ```

- **Two's Complement Review:**
  ```
  To get -x:
  1. Flip all bits (~x)
  2. Add 1

  Example: x = 6 = 00000110
  ~x = 11111001
  ~x + 1 = 11111010 = -6

  x & -x isolates rightmost set bit
  ```

- **Alternative Bit Isolation:**
  ```java
  // Method 1: x & -x (what we used)
  int rightmost = xor & -xor;

  // Method 2: x & ~(x-1)
  int rightmost = xor & ~(xor - 1);

  // Method 3: Find first set bit manually
  int rightmost = 1;
  while ((xor & rightmost) == 0) {
      rightmost <<= 1;
  }
  ```

- **Why Any Set Bit Works:**
  ```
  Any bit where a and b differ will partition correctly
  Rightmost is just convenient to find
  Could use leftmost, middle, or any set bit
  ```

- **Applications:**
  - Error detection (find two corrupted bits)
  - Network packet analysis
  - Finding anomalies in data streams

- **Similar Problems:**
  - Single Number (one single, rest twice)
  - Single Number II (one single, rest thrice)
  - Missing Number
  - Find the Duplicate Number

- **Follow-up:**
  - What if three numbers appear once? (complex, need more partitioning)
  - What if we can use extra space? (HashSet simpler but less impressive)
  - Can we find them without loops? (No, must process all elements)

- **Interview Tips:**
  - Start by explaining Single Number I
  - Show how XOR gives a ^ b
  - Explain partition strategy clearly
  - Draw binary representation example
  - Walk through bit isolation step
  - Emphasize O(1) space achievement

- **Common Interview Follow-up:**
  ```
  Q: Why does XOR work for two numbers but not more?
  A: XOR of all gives XOR of singles. For two, we can partition.
     For three or more, partition becomes ambiguous.

  Q: Can we use different bit for partition?
  A: Yes, any set bit in (a^b) works. We use rightmost for convenience.
  ```

- **Extension to k Single Numbers:**
  ```
  For k single numbers appearing once (rest twice):
  - Need to partition into k groups
  - Requires more complex bit manipulation
  - Usually becomes impractical for k > 2
  ```
