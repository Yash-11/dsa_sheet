# Counting Bits

## Problem Description

Given an integer `n`, return an array `ans` of length `n + 1` such that for each `i` (0 <= i <= n), `ans[i]` is the number of 1's in the binary representation of `i`.

**Constraints:**
- 0 <= n <= 10^5

**Follow-up:**
- Can you do it in O(n) time?
- Can you do it in one pass?
- Can you do it without using any built-in function?

---

## Examples

### Example 1:
```
Input: n = 2
Output: [0,1,1]
Explanation:
0 → 0 (0 ones)
1 → 1 (1 one)
2 → 10 (1 one)
```

### Example 2:
```
Input: n = 5
Output: [0,1,1,2,1,2]
Explanation:
0 → 0     (0 ones)
1 → 1     (1 one)
2 → 10    (1 one)
3 → 11    (2 ones)
4 → 100   (1 one)
5 → 101   (2 ones)
```

---

## Approach/Intuition

**Naive Approach:** Count bits for each number → O(n × 32) = O(n)

**Optimal Approach: Dynamic Programming**

**Key Insight:** Use previously computed results!

**Three DP Patterns:**

**Pattern 1: Last Set Bit (i & (i-1))**
```
ans[i] = ans[i & (i-1)] + 1
Removing last set bit relates to previous result
```

**Pattern 2: Right Shift (i >> 1)**
```
ans[i] = ans[i >> 1] + (i & 1)
Shifting right relates to half the number
```

**Pattern 3: Least Significant Bit (i & 1)**
```
ans[i] = ans[i / 2] + (i % 2)
Similar to right shift but more explicit
```

**Why DP Works:**
```
Number 6 = 110
Related to 3 = 011 (6 >> 1)
ans[6] = ans[3] + (6 is odd? 1 : 0)
       = 2 + 0 = 2 ✓
```

---

## Algorithm Steps

**Approach 1: Last Set Bit**
1. Create array ans of size n+1
2. ans[0] = 0
3. For i from 1 to n:
   - ans[i] = ans[i & (i-1)] + 1
4. Return ans

**Approach 2: Right Shift**
1. Create array ans of size n+1
2. For i from 0 to n:
   - ans[i] = ans[i >> 1] + (i & 1)
3. Return ans

---

## Java Solution

**Approach 1: DP with Last Set Bit (Elegant)**
```java
class Solution {
    public int[] countBits(int n) {
        int[] ans = new int[n + 1];

        for (int i = 1; i <= n; i++) {
            // Remove last set bit, add 1
            ans[i] = ans[i & (i - 1)] + 1;
        }

        return ans;
    }
}
```

**Approach 2: DP with Right Shift**
```java
class Solution {
    public int[] countBits(int n) {
        int[] ans = new int[n + 1];

        for (int i = 1; i <= n; i++) {
            // ans[i] = count of i/2 + last bit
            ans[i] = ans[i >> 1] + (i & 1);
        }

        return ans;
    }
}
```

**Approach 3: DP with Division**
```java
class Solution {
    public int[] countBits(int n) {
        int[] ans = new int[n + 1];

        for (int i = 1; i <= n; i++) {
            ans[i] = ans[i / 2] + (i % 2);
        }

        return ans;
    }
}
```

**Approach 4: Naive (Count Each Number)**
```java
class Solution {
    public int[] countBits(int n) {
        int[] ans = new int[n + 1];

        for (int i = 0; i <= n; i++) {
            ans[i] = countSetBits(i);
        }

        return ans;
    }

    private int countSetBits(int n) {
        int count = 0;
        while (n != 0) {
            n &= (n - 1);  // Brian Kernighan's
            count++;
        }
        return count;
    }
}
```

**Approach 5: Using Built-in**
```java
class Solution {
    public int[] countBits(int n) {
        int[] ans = new int[n + 1];

        for (int i = 0; i <= n; i++) {
            ans[i] = Integer.bitCount(i);
        }

        return ans;
    }
}
```

**Approach 6: Pattern Recognition (Powers of 2)**
```java
class Solution {
    public int[] countBits(int n) {
        int[] ans = new int[n + 1];
        int powerOf2 = 1;

        for (int i = 1; i <= n; i++) {
            // When we reach next power of 2, reset
            if (i == powerOf2 * 2) {
                powerOf2 *= 2;
            }

            // Count = 1 + count of (i - current power of 2)
            ans[i] = 1 + ans[i - powerOf2];
        }

        return ans;
    }
}
```

---

## Complexity Analysis

**DP Approaches (1, 2, 3):**
- **Time Complexity:** O(n)
  - Single pass, O(1) per number

- **Space Complexity:** O(1)
  - Only output array (doesn't count)

**Naive Approach:**
- **Time Complexity:** O(n × k)
  - k = number of set bits (up to 32)
  - Still O(n) with constant factor

- **Space Complexity:** O(1)

---

## Additional Notes

- **Edge Cases:**
  - n = 0 → [0]
  - n = 1 → [0, 1]
  - Powers of 2 (1, 2, 4, 8, ...)
  - Numbers just before powers of 2 (3, 7, 15, ...)

- **Common Mistakes:**
  - Array size should be n+1, not n
  - Not initializing ans[0] = 0
  - Confusing division with right shift

- **Pattern Visualization:**
  ```
  i   Binary  Bits  Calculation
  0   0       0     base case
  1   1       1     ans[0] + 1 = 1
  2   10      1     ans[1] + 0 = 1
  3   11      2     ans[1] + 1 = 2
  4   100     1     ans[2] + 0 = 1
  5   101     2     ans[2] + 1 = 2
  6   110     2     ans[3] + 0 = 2
  7   111     3     ans[3] + 1 = 3
  8   1000    1     ans[4] + 0 = 1
  ```

- **Why i & (i-1) Works:**
  ```
  i=6: 110
  i-1=5: 101
  i&(i-1)=4: 100

  ans[6] = ans[4] + 1
         = 1 + 1 = 2 ✓

  Removing rightmost 1 gives a smaller solved subproblem
  ```

- **Why i >> 1 Works:**
  ```
  i=6: 110
  i>>1=3: 011

  ans[6] = ans[3] + (6 & 1)
         = 2 + 0 = 2 ✓

  Right shift removes last bit, then add it back if it was 1
  ```

- **Pattern in Output:**
  ```
  Powers of 2 pattern:
  [0, 1, 1, 2, 1, 2, 2, 3, 1, 2, 2, 3, 2, 3, 3, 4, ...]
   0  1  2  3  4  5  6  7  8  9 10 11 12 13 14 15

  Range [2^k, 2^(k+1)-1] has pattern of [1, 2^k-1] + 1
  ```

- **Mathematical Property:**
  ```
  Total 1's from 0 to 2^n - 1 = n × 2^(n-1)

  Example: 0 to 7 (2^3-1)
  Total 1's = 3 × 2^2 = 12 ✓
  (0+1+1+2+1+2+2+3 = 12)
  ```

- **Space Optimization (Not Applicable):**
  ```
  Can't optimize output array (we need to return all values)
  But computation is already O(1) extra space
  ```

- **Applications:**
  - Hamming distance calculations
  - Error detection codes
  - Population count in databases
  - Bitmap indexing

- **Similar Problems:**
  - Number of 1 Bits
  - Hamming Distance
  - Binary Watch
  - Prime Number of Set Bits

- **Follow-up Answers:**
  - O(n) time? ✓ All DP approaches
  - One pass? ✓ All DP approaches
  - Without built-in? ✓ Approaches 1-3

- **Interview Tips:**
  - Start with naive approach (shows you understand problem)
  - Identify DP opportunity (use previous results)
  - Explain relationship: i & (i-1) or i >> 1
  - Walk through small example (n=5)
  - Mention O(n) time, O(1) extra space

- **Which Approach to Present:**
  ```
  Best: i & (i-1) - most elegant
  Alternative: i >> 1 - easier to understand
  Both are O(n) and acceptable
  ```

- **Comparison with Hamming Weight:**
  ```
  Hamming Weight: Count bits in one number
  Counting Bits: Count bits for range [0, n]

  Key difference: Can reuse previous results here!
  ```

- **Extended Pattern:**
  ```
  For range [0, 2^k]:
  - Exactly 2^(k-1) × k total 1's
  - Symmetric around middle
  - Each bit position contributes equally
  ```
