# Count Set Bits (Brian Kernighan's Algorithm)

## Problem Description

Write a function that takes an unsigned integer and returns the number of '1' bits it has (also known as the Hamming weight).

**Constraints:**
- The input is a binary string of length 32
- 0 <= n <= 2^31 - 1

---

## Examples

### Example 1:
```
Input: n = 11
Output: 3
Explanation: 11 in binary is 1011, which has three 1's
```

### Example 2:
```
Input: n = 128
Output: 1
Explanation: 128 in binary is 10000000, which has one 1
```

### Example 3:
```
Input: n = 4294967293
Output: 31
Explanation: 11111111111111111111111111111101 has 31 ones
```

---

## Approach/Intuition

**Multiple Approaches:**

**Approach 1: Simple Loop**
- Check each bit from right to left
- Count how many are set to 1

**Approach 2: Brian Kernighan's Algorithm (Optimal)**
- Key insight: `n & (n - 1)` removes the rightmost set bit
- Count how many times we can do this until n becomes 0

**Why Brian Kernighan's works:**
```
n     = 1011000  (88)
n-1   = 1010111  (87)
n&(n-1) = 1010000  (80)  → removed rightmost 1

Continue until n = 0
Number of iterations = number of set bits
```

**Approach 3: Built-in Function**
- Use `Integer.bitCount()` in Java

---

## Algorithm Steps

**Brian Kernighan's Algorithm:**
1. Initialize count = 0
2. While n != 0:
   - Do `n = n & (n - 1)` (removes rightmost set bit)
   - Increment count
3. Return count

**Simple Loop:**
1. Initialize count = 0
2. For each of 32 bits:
   - If bit is set, increment count
   - Right shift n by 1
3. Return count

---

## Java Solution

**Approach 1: Brian Kernighan's Algorithm (Optimal)**
```java
public class Solution {
    public int hammingWeight(int n) {
        int count = 0;

        while (n != 0) {
            n = n & (n - 1);  // Remove rightmost set bit
            count++;
        }

        return count;
    }
}
```

**Approach 2: Simple Loop**
```java
public class Solution {
    public int hammingWeight(int n) {
        int count = 0;

        for (int i = 0; i < 32; i++) {
            if ((n & 1) == 1) {  // Check if rightmost bit is 1
                count++;
            }
            n >>>= 1;  // Unsigned right shift
        }

        return count;
    }
}
```

**Approach 3: Checking Each Bit with Mask**
```java
public class Solution {
    public int hammingWeight(int n) {
        int count = 0;
        int mask = 1;

        for (int i = 0; i < 32; i++) {
            if ((n & mask) != 0) {
                count++;
            }
            mask <<= 1;  // Move mask to next bit
        }

        return count;
    }
}
```

**Approach 4: Using Built-in**
```java
public class Solution {
    public int hammingWeight(int n) {
        return Integer.bitCount(n);
    }
}
```

**Approach 5: Divide and Conquer (Advanced)**
```java
public class Solution {
    public int hammingWeight(int n) {
        n = (n & 0x55555555) + ((n >>> 1) & 0x55555555);
        n = (n & 0x33333333) + ((n >>> 2) & 0x33333333);
        n = (n & 0x0f0f0f0f) + ((n >>> 4) & 0x0f0f0f0f);
        n = (n & 0x00ff00ff) + ((n >>> 8) & 0x00ff00ff);
        n = (n & 0x0000ffff) + ((n >>> 16) & 0x0000ffff);
        return n;
    }
}
```

---

## Complexity Analysis

**Brian Kernighan's Algorithm:**
- **Time Complexity:** O(k)
  - k = number of set bits
  - Best case: O(1) when n = 0
  - Worst case: O(32) when all bits are set

- **Space Complexity:** O(1)

**Simple Loop:**
- **Time Complexity:** O(32) = O(1)
  - Always checks all 32 bits

- **Space Complexity:** O(1)

**Divide and Conquer:**
- **Time Complexity:** O(1)
  - Fixed number of operations

- **Space Complexity:** O(1)

---

## Additional Notes

- **Edge Cases:**
  - n = 0 (no set bits)
  - n = 1 (one set bit)
  - n = -1 (all 32 bits set in two's complement)
  - Powers of 2 (exactly one set bit)

- **Common Mistakes:**
  - Using signed right shift `>>` instead of unsigned `>>>` for negative numbers
  - Not handling negative numbers correctly
  - Infinite loop with wrong shift operation

- **Why `n & (n - 1)` Works:**
  ```
  Example: n = 12 (binary: 1100)

  Step 1: n = 12 = 1100
          n-1 = 11 = 1011
          n & (n-1) = 1000 (removed rightmost 1)

  Step 2: n = 8 = 1000
          n-1 = 7 = 0111
          n & (n-1) = 0000 (removed rightmost 1)

  Step 3: n = 0, stop
  Count = 2 ✓
  ```

- **Bitwise Operations Reference:**
  ```
  & (AND): Both bits must be 1
  | (OR):  At least one bit is 1
  ^ (XOR): Bits are different
  ~ (NOT): Flips all bits
  << (Left shift): Multiply by 2
  >> (Signed right shift): Divide by 2, preserves sign
  >>> (Unsigned right shift): Divide by 2, fills with 0
  ```

- **Visualization:**
  ```
  n = 23 = 10111

  Iteration 1: 10111 & 10110 = 10110 (count=1)
  Iteration 2: 10110 & 10101 = 10100 (count=2)
  Iteration 3: 10100 & 10011 = 10000 (count=3)
  Iteration 4: 10000 & 01111 = 00000 (count=4)

  Result: 4 set bits ✓
  ```

- **Applications:**
  - Error detection and correction
  - Network subnet calculations
  - Graphics and image processing
  - Cryptography
  - DNA sequence analysis

- **Similar Problems:**
  - Hamming Distance (XOR + count bits)
  - Power of Two (exactly one set bit)
  - Counting Bits (for range 0 to n)
  - Reverse Bits

- **Interview Tips:**
  - Explain Brian Kernighan's algorithm (shows advanced knowledge)
  - Walk through example with binary representation
  - Mention time complexity advantage (O(k) vs O(32))
  - Can mention built-in function but show you know the algorithm

- **Why Use `>>>` Instead of `>>`:**
  ```
  For negative numbers:
  >> fills with 1s (sign bit)
  >>> fills with 0s (logical shift)

  -1 >> 1  = -1 (11111111... stays 11111111...)
  -1 >>> 1 = 2147483647 (fills with 0)
  ```

- **Power of Two Check (Related):**
  ```java
  boolean isPowerOfTwo(int n) {
      return n > 0 && (n & (n - 1)) == 0;
  }
  // Power of 2 has exactly one set bit
  ```

- **Historical Context:**
  - Brian Kernighan: Co-author of "The C Programming Language"
  - This algorithm appears in his 1988 book
  - Elegant example of bit manipulation
