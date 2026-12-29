# Power of Two

## Problem Description

Given an integer `n`, return `true` if it is a power of two. Otherwise, return `false`. An integer `n` is a power of two if there exists an integer `x` such that `n == 2^x`.

**Constraints:**
- -2^31 <= n <= 2^31 - 1

**Follow-up:** Could you solve it without loops/recursion?

---

## Examples

### Example 1:
```
Input: n = 1
Output: true
Explanation: 2^0 = 1
```

### Example 2:
```
Input: n = 16
Output: true
Explanation: 2^4 = 16
```

### Example 3:
```
Input: n = 3
Output: false
Explanation: 3 is not a power of 2
```

### Example 4:
```
Input: n = 0
Output: false
```

### Example 5:
```
Input: n = -16
Output: false
Explanation: Negative numbers can't be powers of 2
```

---

## Approach/Intuition

**Key Insight:** Powers of 2 in binary have exactly ONE set bit.

**Binary Representation of Powers of 2:**
```
1   = 0001  (2^0)
2   = 0010  (2^1)
4   = 0100  (2^2)
8   = 1000  (2^3)
16  = 10000 (2^4)
```

**Non-powers of 2 have multiple set bits:**
```
3   = 0011  (2 bits set)
5   = 0101  (2 bits set)
6   = 0110  (2 bits set)
7   = 0111  (3 bits set)
```

**Brian Kernighan's Trick:**
- `n & (n - 1)` removes the rightmost set bit
- For power of 2, this should result in 0
- Also need to check n > 0 (positive)

---

## Algorithm Steps

**Bit Manipulation Approach:**
1. Check if n > 0 (must be positive)
2. Check if `n & (n - 1) == 0` (exactly one set bit)
3. Return true if both conditions met

**Alternative: Count Set Bits**
1. Count number of set bits
2. Return true if count == 1 and n > 0

---

## Java Solution

**Approach 1: Bit Manipulation (Optimal)**
```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        // Must be positive and have exactly one set bit
        return n > 0 && (n & (n - 1)) == 0;
    }
}
```

**Approach 2: Count Set Bits**
```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        if (n <= 0) return false;
        return Integer.bitCount(n) == 1;
    }
}
```

**Approach 3: Using Log (Math Approach)**
```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        if (n <= 0) return false;

        // If n is power of 2, log2(n) should be an integer
        double log2 = Math.log(n) / Math.log(2);
        return log2 == Math.floor(log2);
    }
}
```

**Approach 4: Iterative Division**
```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        if (n <= 0) return false;

        while (n % 2 == 0) {
            n /= 2;
        }

        return n == 1;
    }
}
```

**Approach 5: Using Largest Power of 2**
```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        // Largest power of 2 in 32-bit integer: 2^30 = 1073741824
        return n > 0 && (1073741824 % n == 0);
    }
}
```

**Approach 6: Check Against All Powers**
```java
class Solution {
    public boolean isPowerOfTwo(int n) {
        if (n <= 0) return false;

        // Check against all 31 possible powers of 2
        for (int i = 0; i < 31; i++) {
            if ((1 << i) == n) {
                return true;
            }
        }

        return false;
    }
}
```

---

## Complexity Analysis

**Bit Manipulation (Optimal):**
- **Time Complexity:** O(1)
  - Constant time operations

- **Space Complexity:** O(1)

**Count Set Bits:**
- **Time Complexity:** O(1)
  - Fixed 32 bits to check

- **Space Complexity:** O(1)

**Iterative Division:**
- **Time Complexity:** O(log n)
  - Divides n by 2 repeatedly

- **Space Complexity:** O(1)

---

## Additional Notes

- **Edge Cases:**
  - n = 0 (not a power of 2)
  - n = 1 (2^0 = 1, is a power of 2)
  - Negative numbers (can't be powers of 2)
  - Very large powers (2^30 is max for 32-bit int)

- **Common Mistakes:**
  - Forgetting to check n > 0
  - Not handling n = 1 correctly
  - Using signed vs unsigned operations

- **Why `n & (n - 1) == 0` Works:**
  ```
  Power of 2:
  n   = 8 = 1000
  n-1 = 7 = 0111
  n & (n-1) = 0000 ✓

  Not power of 2:
  n   = 6 = 0110
  n-1 = 5 = 0101
  n & (n-1) = 0100 ✗ (not zero)
  ```

- **Visualization:**
  ```
  Powers of 2:        Binary
  1                   0001
  2                   0010
  4                   0100
  8                   1000
  16                  10000

  Pattern: Exactly one 1 followed by zeros
  ```

- **Mathematical Property:**
  ```
  For n = 2^k:
  n     has bit set at position k
  n-1   has all bits set from 0 to k-1
  n & (n-1) = 0 (no overlapping bits)
  ```

- **Related Bit Tricks:**
  ```java
  // Check if n is power of 4
  boolean isPowerOfFour(int n) {
      return n > 0 && (n & (n - 1)) == 0 && (n & 0xAAAAAAAA) == 0;
  }

  // Get rightmost set bit
  int getRightmostSetBit(int n) {
      return n & -n;
  }

  // Check if only one bit is set (same as power of 2)
  boolean onlyOneBitSet(int n) {
      return n > 0 && (n & (n - 1)) == 0;
  }
  ```

- **All 32-bit Powers of 2:**
  ```
  2^0  = 1
  2^1  = 2
  2^2  = 4
  ...
  2^30 = 1073741824
  2^31 = -2147483648 (negative in two's complement)
  ```

- **Applications:**
  - Memory allocation (sizes are powers of 2)
  - Hash table sizing
  - Binary tree properties
  - Bitset operations
  - Fast modulo operations (n % 2^k = n & (2^k - 1))

- **Similar Problems:**
  - Power of Three
  - Power of Four
  - Happy Number
  - Ugly Number
  - Count Set Bits

- **Interview Tips:**
  - Start with the bit manipulation approach (shows expertise)
  - Explain why exactly one set bit means power of 2
  - Draw binary representation for clarity
  - Mention O(1) time complexity
  - Can discuss alternative approaches

- **Why This is Better Than Division:**
  ```
  Division approach: O(log n) time
  Bit manipulation: O(1) time

  Also avoids:
  - Division by zero checks
  - Floating point errors
  - Loop overhead
  ```

- **Follow-up Questions:**
  - Power of Three: Can't use `n & (n-1)` (3 is not 2^k)
  - Power of Four: Additional constraint on bit position
  - Check if number is 2^k - 1: Use `(n & (n + 1)) == 0`
