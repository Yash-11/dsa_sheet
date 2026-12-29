# Dynamic Programming - Solution Files Progress

## Overview
This folder contains solution files for important Dynamic Programming problems - one of the most critical topics for technical interviews.

## Solutions Created (6 out of 62)

### 1D DP (3/14)
- [x] 01 - Climbing Stairs ✓ (Fibonacci pattern)
- [ ] 02 - Fibonacci Number
- [x] 03 - House Robber ✓ (Take or skip pattern)
- [ ] 04 - House Robber II
- [ ] 05 - Maximum Subarray (already in Arrays folder)
- [ ] 06 - Decode Ways
- [x] 07 - Coin Change ✓ (Unbounded knapsack)
- [ ] 08-14 - Other 1D DP problems

### 2D / Grid DP (1/8)
- [x] 15 - Unique Paths ✓ (Classic grid DP)
- [ ] 16 - Unique Paths II
- [ ] 17 - Minimum Path Sum
- [ ] 18-22 - Other grid problems

### Subsequence / String DP (1/10)
- [x] 23 - Longest Common Subsequence ✓ (Classic 2D DP)
- [ ] 24-32 - Other string DP problems

### Knapsack Pattern (1/8)
- [ ] 33 - 0/1 Knapsack
- [ ] 34 - Unbounded Knapsack
- [ ] 35 - Subset Sum Problem
- [x] 36 - Partition Equal Subset Sum ✓ (0/1 knapsack variant)
- [ ] 37-40 - Other knapsack problems

### Other Patterns (0/22)
- Interval DP, Stock problems, Tree DP, Advanced DP

---

## ✅ Core DP Patterns Covered

### Pattern 1: Fibonacci/Climbing Stairs
```java
dp[i] = dp[i-1] + dp[i-2]
// Extends to many variations
```

### Pattern 2: House Robber (Take or Skip with Constraint)
```java
dp[i] = max(nums[i] + dp[i-2], dp[i-1])
// Rob current or skip current
```

### Pattern 3: Unbounded Knapsack (Coin Change)
```java
for (int i = 1; i <= amount; i++) {
    for (int coin : coins) {
        if (coin <= i) {
            dp[i] = min(dp[i], 1 + dp[i-coin]);
        }
    }
}
```

### Pattern 4: 0/1 Knapsack (Partition Equal Subset Sum)
```java
for (int num : nums) {
    for (int j = target; j >= num; j--) {  // Backward!
        dp[j] = dp[j] || dp[j-num];
    }
}
```

### Pattern 5: Grid DP (Unique Paths)
```java
dp[i][j] = dp[i-1][j] + dp[i][j-1]
// Paths from above + paths from left
```

### Pattern 6: LCS (Longest Common Subsequence)
```java
if (s1[i] == s2[j]) {
    dp[i][j] = 1 + dp[i-1][j-1];
} else {
    dp[i][j] = max(dp[i-1][j], dp[i][j-1]);
}
```

---

## 🎯 Essential DP Concepts

### What is Dynamic Programming?
```
DP = Recursion + Memoization + Optimal Substructure

Key ingredients:
1. Overlapping subproblems (avoid recomputation)
2. Optimal substructure (solution built from subproblems)
3. State definition (what does dp[i] represent?)
4. Recurrence relation (how to compute dp[i]?)
5. Base cases (where to start?)
```

### Top-Down vs Bottom-Up

**Top-Down (Recursion + Memoization)**
```java
int memo[];
int solve(int n) {
    if (base_case) return value;
    if (memo[n] != -1) return memo[n];
    memo[n] = recurrence_relation;
    return memo[n];
}
```

**Bottom-Up (Tabulation)**
```java
int dp[];
dp[base] = value;
for (int i = ...) {
    dp[i] = recurrence_relation;
}
return dp[n];
```

### Space Optimization

**From 2D to 1D:**
```java
// 2D: dp[i][j] depends on dp[i-1][j] and dp[i][j-1]
// 1D: Only keep current and previous row

int[] prev = new int[n];
int[] curr = new int[n];
// Update curr based on prev
```

**From 1D to O(1):**
```java
// If dp[i] only depends on dp[i-1] and dp[i-2]
int prev2 = base1;
int prev1 = base2;
for (...) {
    int current = f(prev1, prev2);
    prev2 = prev1;
    prev1 = current;
}
```

---

## 📚 DP Problem Categories

### 1. Linear DP (1D)
- Fibonacci, Climbing Stairs
- House Robber variations
- Decode Ways
- Jump Game

### 2. Grid DP (2D Path Problems)
- Unique Paths
- Minimum Path Sum
- Triangle
- Dungeon Game

### 3. String DP
- LCS (Longest Common Subsequence)
- Edit Distance
- Palindrome problems
- Pattern matching

### 4. Knapsack Variants
- 0/1 Knapsack (each item once)
- Unbounded Knapsack (infinite items)
- Subset Sum
- Partition problems

### 5. Interval DP
- Matrix Chain Multiplication
- Burst Balloons
- Palindrome Partitioning

### 6. Tree DP
- Maximum Path Sum
- House Robber III
- Diameter

### 7. Digit DP
- Count numbers with property
- Sum of digits

### 8. Bitmask DP
- Traveling Salesman
- Assignment problems

---

## 🔑 How to Identify DP Problems

### Keywords to Watch For:
- "Maximum/Minimum"
- "Count number of ways"
- "Longest/Shortest"
- "Optimal"
- "All possible ways"

### DP vs Greedy:
```
DP: Need to try all possibilities
Greedy: Local optimal leads to global optimal

Example:
Coin Change: DP ✓ (greedy fails)
Activity Selection: Greedy ✓ (simpler)
```

### DP vs Divide & Conquer:
```
D&C: Subproblems are independent
DP: Subproblems overlap (reuse solutions)

Example:
Merge Sort: D&C (no overlap)
Fibonacci: DP (heavy overlap)
```

---

## 💡 DP Problem-Solving Framework

### Step 1: Define State
```
What does dp[i] (or dp[i][j]) represent?
Example: dp[i] = max profit up to day i
```

### Step 2: Find Recurrence
```
How does current state relate to previous states?
Example: dp[i] = max(dp[i-1], prices[i] - minPrice)
```

### Step 3: Identify Base Cases
```
What are the simplest cases?
Example: dp[0] = 0, dp[1] = nums[0]
```

### Step 4: Determine Order
```
What order to fill the DP table?
Example: Left to right, top to bottom
```

### Step 5: Optimize Space
```
Can we reduce space complexity?
Example: 2D → 1D → O(1)
```

---

## 🎓 Common DP Patterns

### Pattern 1: Decision at Each Step
```
At each position, make a choice:
- Take or skip (House Robber)
- Include or exclude (Knapsack)
- Buy, sell, or hold (Stock problems)
```

### Pattern 2: Path Counting
```
Count paths/ways to reach state:
- Climbing Stairs
- Unique Paths
- Coin Change II
```

### Pattern 3: Sequence Optimization
```
Find optimal subsequence:
- LCS, LIS
- Edit Distance
- Palindrome problems
```

### Pattern 4: Resource Allocation
```
Distribute limited resources:
- Knapsack variations
- Partition problems
```

---

## 🚫 Common Mistakes

### 1. Wrong State Definition
```
❌ dp[i] = answer for index i (vague)
✓ dp[i] = maximum sum ending at index i
```

### 2. Missing Base Cases
```
❌ Starting loop from 0 without initialization
✓ Initialize dp[0], dp[1] explicitly
```

### 3. Wrong Loop Order
```
❌ for (int i...) for (int j...) in wrong order
✓ Ensure dependencies are computed first
```

### 4. Space Optimization Errors
```
❌ Going forward in 1D knapsack (uses item twice)
✓ Going backward in 1D knapsack
```

### 5. Overflow Issues
```
❌ int dp[] for large products/sums
✓ Use long dp[] when needed
```

---

## 📊 Interview Preparation Strategy

### Priority 1 (Must Know): ✅
- [x] Climbing Stairs
- [x] House Robber
- [x] Coin Change
- [x] Longest Common Subsequence
- [x] Unique Paths
- [x] Partition Equal Subset Sum

### Priority 2 (Should Know):
- [ ] Longest Increasing Subsequence
- [ ] Edit Distance
- [ ] 0/1 Knapsack
- [ ] Minimum Path Sum
- [ ] Word Break

### Priority 3 (Good to Know):
- [ ] Best Time to Buy/Sell Stock variants
- [ ] Matrix Chain Multiplication
- [ ] Palindrome Partitioning
- [ ] Burst Balloons

---

## 💬 Interview Tips

### 1. **Always Start with Recursion**
```
Write recursive solution first
Identify overlapping subproblems
Add memoization
Convert to bottom-up if needed
```

### 2. **Draw DP Table**
```
Visualize with small example
Fill table step by step
Shows you understand the pattern
```

### 3. **Explain State Clearly**
```
"dp[i] represents..."
"To compute dp[i], we need..."
"Base case is when..."
```

### 4. **Discuss Optimizations**
```
Start with 2D if needed
Show 1D optimization
Mention O(1) if possible
```

### 5. **Time/Space Complexity**
```
State number of states
Transition cost per state
Total: states × transition cost
```

---

## 🔗 Related Topics
- Recursion (foundation for DP)
- Memoization (top-down DP)
- Greedy (alternative when DP not needed)
- Divide and Conquer (related paradigm)

---

## 📖 Resources for Further Study

### Classic DP Problems (Must Practice):
1. Fibonacci variations
2. Knapsack family
3. LCS family
4. Grid path problems
5. Stock trading problems

### Advanced DP (After Mastering Basics):
1. Digit DP
2. Bitmask DP
3. DP on Trees
4. DP with Data Structures
5. Matrix Exponentiation

---

**Remember:** DP is about recognizing patterns! Once you've solved ~30-40 DP problems, you'll start seeing the patterns everywhere. Practice is key! 🚀
