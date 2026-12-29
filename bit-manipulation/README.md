# Bit Manipulation - Solution Files Progress

## Overview
This folder contains solution files for important bit manipulation problems for interview preparation.

## Solutions Created (7 out of 20)

### Easy (4/9)
- [ ] 01 - Check if number is odd or even
- [ ] 02 - Swap without temp variable
- [ ] 03 - Check if Kth bit is set
- [x] 04 - Count Set Bits (Brian Kernighan's) ✓
- [x] 05 - Power of Two ✓
- [x] 06 - Single Number ✓
- [ ] 07 - Number of 1 Bits (same as #4)
- [x] 08 - Reverse Bits ✓
- [ ] 09 - Missing Number (XOR approach)

### Medium (3/9)
- [x] 10 - Single Number II ✓
- [x] 11 - Single Number III ✓
- [ ] 12 - Subsets using Bitmask
- [x] 13 - Counting Bits ✓
- [ ] 14 - Bitwise AND of Numbers Range
- [ ] 15 - Minimum Flips
- [ ] 16 - Find XOR from L to R
- [ ] 17 - Divide Two Integers
- [ ] 18 - Sum of Two Integers

### Hard (0/2)
- [ ] 19 - Maximum XOR of Two Numbers
- [ ] 20 - Count Total Set Bits from 1 to N

## Key Concepts Covered

### ✅ Fundamental Operations
- Counting set bits (Brian Kernighan's)
- Checking power of two
- Reversing bits
- XOR properties and applications

### ✅ XOR Magic
- Single number problems (all variations)
- Canceling duplicates
- Finding missing/duplicate numbers

### ✅ Dynamic Programming with Bits
- Counting bits for range
- Optimizing with previous results

### ⏳ Advanced Patterns (Not Yet Covered)
- Bitmask in DP
- Trie-based XOR problems
- Bit manipulation for division/multiplication
- Range operations

## Essential Bit Operations Reference

### Basic Operations
```java
// Check if bit k is set
boolean isSet = (n & (1 << k)) != 0;

// Set bit k
n |= (1 << k);

// Clear bit k
n &= ~(1 << k);

// Toggle bit k
n ^= (1 << k);

// Get rightmost set bit
int rightmost = n & -n;

// Remove rightmost set bit
n &= (n - 1);

// Check if power of 2
boolean isPow2 = n > 0 && (n & (n - 1)) == 0;
```

### Bitwise Operators
```
&  (AND):  Both bits 1 → 1
|  (OR):   Any bit 1 → 1
^  (XOR):  Bits different → 1
~  (NOT):  Flip all bits
<< (Left shift):  Multiply by 2
>> (Signed right): Divide by 2, preserve sign
>>> (Unsigned right): Divide by 2, fill with 0
```

### XOR Properties
```java
a ^ a = 0        // Self-canceling
a ^ 0 = a        // Identity
a ^ b = b ^ a    // Commutative
(a ^ b) ^ c = a ^ (b ^ c)  // Associative
```

## Common Bit Manipulation Tricks

### 1. Brian Kernighan's Algorithm
```java
// Count set bits in O(k) where k = number of set bits
int count = 0;
while (n != 0) {
    n &= (n - 1);  // Remove rightmost set bit
    count++;
}
```

### 2. Isolate Rightmost Set Bit
```java
int rightmost = n & -n;  // Two's complement trick
```

### 3. Check Power of Two
```java
boolean isPowerOfTwo = n > 0 && (n & (n - 1)) == 0;
```

### 4. Swap Without Temp
```java
a ^= b;
b ^= a;
a ^= b;
```

### 5. Get/Set/Clear/Toggle Bit
```java
int getBit(int n, int k) { return (n >> k) & 1; }
int setBit(int n, int k) { return n | (1 << k); }
int clearBit(int n, int k) { return n & ~(1 << k); }
int toggleBit(int n, int k) { return n ^ (1 << k); }
```

## Problem Patterns

### Pattern 1: Single Number Variants
**Core Idea:** XOR properties to cancel duplicates
- Single Number: a ^ a = 0
- Single Number II: Bit counting mod 3
- Single Number III: Partition by differing bit

### Pattern 2: Bit Counting
**Core Idea:** Count set bits efficiently
- Brian Kernighan's: O(k) time
- DP approach: Use previous results
- Applications: Hamming weight, distance

### Pattern 3: Power of Two
**Core Idea:** Exactly one set bit
- Check: `n & (n-1) == 0`
- Applications: Memory alignment, hash tables

### Pattern 4: Bit Manipulation DP
**Core Idea:** Use bits as state
- Bitmask DP
- Subset enumeration
- Traveling salesman (TSP)

### Pattern 5: XOR Range Queries
**Core Idea:** Prefix XOR
- XOR from L to R
- Count subarrays with given XOR

## Interview Preparation Checklist

### Must Know ✅
- [x] Count Set Bits (Brian Kernighan's)
- [x] Power of Two
- [x] Single Number
- [x] Reverse Bits
- [x] Counting Bits

### Should Know
- [x] Single Number II
- [x] Single Number III
- [ ] Subsets using Bitmask
- [ ] Bitwise AND of Range

### Advanced (Bonus)
- [ ] Maximum XOR (Trie approach)
- [ ] Divide Two Integers
- [ ] Sum Without Arithmetic Operators

## Common Pitfalls

1. **Signed vs Unsigned Shifts**
   ```java
   >> : Arithmetic shift (preserves sign)
   >>>: Logical shift (fills with 0)
   ```

2. **Integer Overflow**
   ```java
   // Be careful with left shifts
   1 << 31  // Becomes negative (sign bit)
   1L << 31 // Use long if needed
   ```

3. **Two's Complement**
   ```java
   -n = ~n + 1  // Understanding this is crucial
   ```

4. **Bit Position Confusion**
   ```java
   // Bit positions are 0-indexed from right
   1 << 0  // Rightmost bit
   1 << 31 // Leftmost bit (sign bit for int)
   ```

## Applications

1. **Performance Optimization**
   - Fast multiplication/division by powers of 2
   - Efficient modulo operations
   - Set/map using bitmasks

2. **Space Optimization**
   - Store boolean flags compactly
   - Represent subsets
   - Compression algorithms

3. **Algorithms**
   - Finding duplicates/missing numbers
   - Subset generation
   - DP with bitmasks (TSP, assignment)

4. **Systems Programming**
   - Permissions (chmod)
   - Network masks
   - Hardware interfacing

## Study Tips

1. **Master the Basics First**
   - Understand each operator thoroughly
   - Practice basic operations (set, clear, toggle)
   - Learn two's complement representation

2. **Memorize Key Tricks**
   - Brian Kernighan's algorithm
   - Power of two check
   - Rightmost bit isolation
   - XOR swap

3. **Practice Pattern Recognition**
   - When to use XOR (canceling duplicates)
   - When to use bit counting
   - When to use bitmask DP

4. **Draw Binary Representations**
   - Always visualize in binary
   - Track bit changes step-by-step
   - Helps catch mistakes

## Generate More Solutions

Use prompt from `../prompts-and-templates.md`:

```
Create a solution file for: [BIT_MANIPULATION_PROBLEM]
Include: problem description, binary examples,
approach with bit operations, Java solution,
complexity analysis, bit manipulation tricks
```

## Interview Tips

1. **Always Explain in Binary**
   - Draw numbers in binary
   - Show bit-by-bit operations
   - Makes your logic crystal clear

2. **Mention Complexity**
   - Bit operations are O(1)
   - Brian Kernighan's is O(k) not O(32)
   - Space is usually O(1)

3. **Know Alternatives**
   - Show optimal bit manipulation approach
   - Mention brute force alternative
   - Explain why bits are better

4. **Watch for Edge Cases**
   - Zero and negative numbers
   - Integer overflow
   - All bits set/clear

## Related Topics
- Mathematics (number theory)
- Dynamic Programming (bitmask DP)
- Hashing (bit-based hash functions)
- Algorithms (divide and conquer)

## Next Steps
- Complete basic operations (odd/even, swap, Kth bit)
- Practice bitmask DP problems
- Study advanced XOR problems (maximum XOR)
- Learn Trie-based bit manipulation

---

**Remember:** Bit manipulation is about recognizing patterns and knowing the right tricks. The problems themselves are often simple once you know the technique!
