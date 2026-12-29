# Reverse Bits

## Problem Description

Reverse bits of a given 32-bit unsigned integer.

**Note:**
- In some languages like Java, there is no unsigned integer type. In this case, both input and output will be given as a signed integer type. They should not affect your implementation, as the integer's internal binary representation is the same, whether it is signed or unsigned.
- In Java, the compiler represents signed integers using 2's complement notation.

**Constraints:**
- Input is a binary string of length 32

---

## Examples

### Example 1:
```
Input: n = 00000010100101000001111010011100
Output:    964176192 (00111001011110000010100101000000)
Explanation: Reverse the bits of the input binary string
```

### Example 2:
```
Input: n = 11111111111111111111111111111101
Output:   3221225471 (10111111111111111111111111111111)
```

---

## Approach/Intuition

**Goal:** Reverse the order of all 32 bits.

**Multiple Approaches:**

**Approach 1: Bit by Bit**
- Process each bit from right to left
- Build result from left to right
- Shift operations to move bits

**Approach 2: Divide and Conquer (Optimal for repeated calls)**
- Swap adjacent bits
- Then swap adjacent pairs
- Continue doubling the swap size

**Strategy (Bit by Bit):**
1. Initialize result = 0
2. For each of 32 bits:
   - Extract rightmost bit of n
   - Add it to result
   - Shift result left (except for last iteration)
   - Shift n right
3. Return result

---

## Algorithm Steps

**Bit by Bit Approach:**
1. Initialize `result = 0`
2. For i = 0 to 31:
   - Left shift result by 1: `result <<= 1`
   - Extract rightmost bit of n: `n & 1`
   - Add bit to result: `result |= (n & 1)`
   - Right shift n by 1: `n >>= 1`
3. Return result

**Alternative: Process with Power**
1. For each bit position i (0 to 31):
   - If bit i is set in n
   - Set bit (31-i) in result

---

## Java Solution

**Approach 1: Bit by Bit (Clean)**
```java
public class Solution {
    public int reverseBits(int n) {
        int result = 0;

        for (int i = 0; i < 32; i++) {
            // Left shift result to make room for next bit
            result <<= 1;

            // Extract rightmost bit of n and add to result
            result |= (n & 1);

            // Move to next bit of n
            n >>= 1;
        }

        return result;
    }
}
```

**Approach 2: Extract and Place**
```java
public class Solution {
    public int reverseBits(int n) {
        int result = 0;

        for (int i = 0; i < 32; i++) {
            // Extract bit at position i from right
            int bit = (n >> i) & 1;

            // Place it at position (31-i) from right
            result |= (bit << (31 - i));
        }

        return result;
    }
}
```

**Approach 3: Divide and Conquer (Optimal for Multiple Calls)**
```java
public class Solution {
    public int reverseBits(int n) {
        // Swap adjacent bits
        n = ((n & 0xAAAAAAAA) >>> 1) | ((n & 0x55555555) << 1);

        // Swap adjacent pairs
        n = ((n & 0xCCCCCCCC) >>> 2) | ((n & 0x33333333) << 2);

        // Swap adjacent nibbles
        n = ((n & 0xF0F0F0F0) >>> 4) | ((n & 0x0F0F0F0F) << 4);

        // Swap adjacent bytes
        n = ((n & 0xFF00FF00) >>> 8) | ((n & 0x00FF00FF) << 8);

        // Swap adjacent 16-bit blocks
        n = (n >>> 16) | (n << 16);

        return n;
    }
}
```

**Approach 4: Using Integer.reverse (Built-in)**
```java
public class Solution {
    public int reverseBits(int n) {
        return Integer.reverse(n);
    }
}
```

**Approach 5: With Memoization (For Repeated Calls)**
```java
public class Solution {
    private final Map<Integer, Integer> cache = new HashMap<>();

    public int reverseBits(int n) {
        if (cache.containsKey(n)) {
            return cache.get(n);
        }

        int result = 0;
        for (int i = 0; i < 32; i++) {
            result <<= 1;
            result |= (n & 1);
            n >>= 1;
        }

        cache.put(n, result);
        return result;
    }
}
```

---

## Complexity Analysis

**Bit by Bit:**
- **Time Complexity:** O(1)
  - Fixed 32 iterations

- **Space Complexity:** O(1)

**Divide and Conquer:**
- **Time Complexity:** O(1)
  - Fixed 5 operations

- **Space Complexity:** O(1)

**With Memoization:**
- **Time Complexity:** O(1) amortized
  - O(1) for cached, O(32) for first call

- **Space Complexity:** O(n)
  - n = number of unique inputs cached

---

## Additional Notes

- **Edge Cases:**
  - All zeros
  - All ones
  - Alternating bits (01010101...)
  - Powers of 2
  - Negative numbers

- **Common Mistakes:**
  - Using signed shift `>>` instead of unsigned `>>>`
  - Not handling all 32 bits
  - Off-by-one errors in loop
  - Confusion with signed/unsigned

- **Unsigned Right Shift (`>>>`) vs Signed (`>>`):**
  ```
  For negative numbers:
  >> : Fills with 1s (sign bit)
  >>>: Fills with 0s (logical shift)

  -1 (all 1s):
  -1 >> 1  = -1 (still all 1s)
  -1 >>> 1 = 2147483647 (leading 0)
  ```

- **Step-by-step Example:**
  ```
  Input:  00000010100101000001111010011100

  Process bit by bit (right to left):

  Iteration 1: result = 0, extract 0
               result = 0

  Iteration 2: result << 1 = 0, extract 0
               result = 00

  ...

  Iteration 32: Final bit
               result = 00111001011110000010100101000000

  Output: 964176192
  ```

- **Divide and Conquer Explanation:**
  ```
  Step 1: Swap every 2 bits
  10|11|01|00 → 01|11|10|00

  Step 2: Swap every 4 bits
  0111|1000 → 1000|0111

  Step 3: Swap every 8 bits
  Step 4: Swap every 16 bits

  Each step doubles the swap size
  ```

- **Mask Constants Explained:**
  ```
  0xAAAAAAAA = 10101010... (even bits)
  0x55555555 = 01010101... (odd bits)
  0xCCCCCCCC = 11001100... (pairs)
  0x33333333 = 00110011... (pairs)
  0xF0F0F0F0 = 11110000... (nibbles)
  0x0F0F0F0F = 00001111... (nibbles)
  ```

- **Visualization:**
  ```
  Original: 1011
  Step 1:   1101 (result after bit 0)
  Step 2:   1110 (result after bit 1)
  Step 3:   1110 (result after bit 2)
  Step 4:   1101 (result after bit 3)
  Reversed: 1101
  ```

- **Applications:**
  - Network programming (byte order conversion)
  - Graphics (image flipping)
  - Cryptography
  - Data compression
  - Hardware simulation

- **Similar Problems:**
  - Reverse Integer
  - Reverse String
  - Palindrome Number
  - Number of 1 Bits
  - Power of Two

- **Follow-up:**
  - What if we need to reverse only k bits?
  - What if we need to reverse bytes instead of bits?
  - Can we do it without loops? (Divide and conquer)

- **Interview Tips:**
  - Start with bit-by-bit approach (easiest to explain)
  - Walk through small example (8 bits)
  - Mention divide and conquer for bonus points
  - Explain why unsigned shift is important
  - Can mention memoization if asked about optimization

- **Byte Reversal (Related):**
  ```java
  int reverseBytes(int n) {
      return ((n & 0xFF000000) >>> 24) |
             ((n & 0x00FF0000) >>> 8)  |
             ((n & 0x0000FF00) << 8)   |
             ((n & 0x000000FF) << 24);
  }
  ```

- **Why Divide and Conquer is Faster:**
  ```
  Bit by bit: 32 iterations with shifts
  Divide & conquer: 5 operations total

  For repeated calls on same values: memoization helps
  For CPU-level optimization: divide & conquer better
  ```
