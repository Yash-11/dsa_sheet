# Two Pointers and Sliding Window - Solution Files Progress

## Overview
This folder contains solution files for important two-pointer and sliding-window problems for interview preparation.

## Solutions Created (27 out of 27) ✅

### Two Pointers (10/10)
- [x] 01 - Two Sum II (sorted array) ✓
- [x] 02 - 3Sum ✓
- [x] 03 - 4Sum ✓
- [x] 04 - Container With Most Water ✓
- [x] 05 - Trapping Rain Water ✓
- [x] 06 - Remove Duplicates from Sorted Array ✓
- [x] 07 - Move Zeroes ✓
- [x] 08 - Sort Colors ✓
- [x] 09 - Pair with Given Difference ✓
- [x] 10 - Boats to Save People ✓

### Sliding Window - Easy (2/2)
- [x] 11 - Maximum Sum Subarray of Size K ✓
- [x] 12 - First Negative Number in Every Window of Size K ✓

### Sliding Window - Medium (11/11)
- [x] 13 - Longest Substring Without Repeating Characters ✓
- [x] 14 - Longest Repeating Character Replacement ✓
- [x] 15 - Max Consecutive Ones III ✓
- [x] 16 - Fruit Into Baskets (at most 2 types) ✓
- [x] 17 - Number of Substrings Containing All Three Characters ✓
- [x] 18 - Count Number of Nice Subarrays ✓
- [x] 19 - Minimum Size Subarray Sum ✓
- [x] 20 - Subarray Product Less Than K ✓
- [x] 21 - Permutation in String ✓
- [x] 22 - Find All Anagrams in a String ✓
- [x] 23 - Grumpy Bookstore Owner ✓

### Sliding Window - Hard (4/4)
- [x] 24 - Minimum Window Substring ✓
- [x] 25 - Sliding Window Maximum ✓
- [x] 26 - Subarrays with K Different Integers ✓
- [x] 27 - Minimum Window Subsequence ✓

## Key Patterns Covered

### ✅ Opposite-Ends Two Pointers (sorted / narrowing)
- Two Sum II, 3Sum, 4Sum, Container With Most Water, Trapping Rain Water,
  Pair with Given Difference

### ✅ Fast/Slow (In-Place Overwrite) Pointers
- Remove Duplicates from Sorted Array, Move Zeroes, Sort Colors (Dutch National Flag)

### ✅ Sort + Greedy Pairing
- Boats to Save People

### ✅ Fixed-Size Sliding Window
- Maximum Sum Subarray of Size K, First Negative Number in Every Window of Size K,
  Permutation in String, Find All Anagrams in a String

### ✅ Variable-Size Sliding Window (Expand/Shrink)
- Longest Substring Without Repeating Characters, Longest Repeating Character Replacement,
  Max Consecutive Ones III, Fruit Into Baskets, Minimum Size Subarray Sum,
  Subarray Product Less Than K, Grumpy Bookstore Owner

### ✅ "Exactly K" via atMost(k) − atMost(k−1)
- Count Number of Nice Subarrays, Subarrays with K Different Integers

### ✅ Monotonic Deque
- Sliding Window Maximum

### ✅ Two-Pass Forward-Match / Backward-Shrink
- Minimum Window Subsequence

### ✅ Need/Have Frequency Map + Formed Counter
- Minimum Window Substring

## Solution File Format

Each solution includes:
1. **Problem Description** - Clear statement with constraints
2. **Examples** - Multiple test cases with explanations, including edge cases
3. **Approach/Intuition** - Why two pointers / sliding window works, key insights
4. **Algorithm Steps** - Step-by-step breakdown
5. **Java Solution** - Optimal approach, with a brute-force/alternative approach where useful
6. **Complexity Analysis** - Time and space analysis
7. **Additional Notes** - Edge cases, common mistakes, alternative approaches, similar problems, follow-ups

## Important Templates

### Opposite-Ends Two Pointers (sorted array)
```java
int left = 0, right = n - 1;
while (left < right) {
    int sum = arr[left] + arr[right];
    if (sum == target) { /* found */ break; }
    else if (sum < target) left++;
    else right--;
}
```

### Variable-Size Sliding Window
```java
int left = 0, best = 0;
for (int right = 0; right < n; right++) {
    // expand window by including arr[right]
    while (/* window invalid */) {
        // shrink from the left
        left++;
    }
    best = Math.max(best, right - left + 1);
}
```

### Exactly K via atMost(k) − atMost(k−1)
```java
int exactlyK(int[] nums, int k) {
    return atMost(nums, k) - atMost(nums, k - 1);
}
```

### Monotonic Deque (Sliding Window Maximum)
```java
Deque<Integer> deque = new ArrayDeque<>(); // stores indices, decreasing values
for (int i = 0; i < n; i++) {
    if (!deque.isEmpty() && deque.peekFirst() <= i - k) deque.pollFirst();
    while (!deque.isEmpty() && nums[deque.peekLast()] <= nums[i]) deque.pollLast();
    deque.offerLast(i);
    if (i >= k - 1) result[i - k + 1] = nums[deque.peekFirst()];
}
```

## Priority Problems (Interview Favorites)

### Must Know ✅
- Two Sum II / 3Sum ✓
- Container With Most Water / Trapping Rain Water ✓
- Longest Substring Without Repeating Characters ✓
- Minimum Window Substring ✓
- Sliding Window Maximum ✓
- Minimum Size Subarray Sum ✓

### Should Know
- Sort Colors ✓
- Longest Repeating Character Replacement ✓
- Fruit Into Baskets ✓
- Permutation in String / Find All Anagrams in a String ✓

### Good to Know
- 4Sum ✓
- Subarrays with K Different Integers ✓
- Grumpy Bookstore Owner ✓
- Minimum Window Subsequence ✓

## Study Tips

1. **Master the Two Core Templates:**
   - **Opposite-ends narrowing** (sorted array, monotonic decision to move left/right)
   - **Expand/shrink window** (variable-length, condition-based)

2. **Pattern Recognition:**
   - **Sorted array + pair/triplet target** → opposite-ends two pointers
   - **Contiguous subarray/substring with a size or sum/count condition** → sliding window
   - **Need the max/min in every window of fixed size** → monotonic deque
   - **"Exactly K" occurrences** → atMost(k) − atMost(k−1) trick
   - **Order-preserving subsequence match** → two-pass forward/backward window

3. **Common Pitfalls:**
   - 3Sum/4Sum: forgetting to skip duplicates for all pointers, not just the outer loop
   - Sliding window: shrinking with `if` instead of `while`, or forgetting to shrink after invalidating the window
   - Monotonic deque: comparing values incorrectly (must evict `<=`, not `<`, to keep strict decreasing order)
   - "Exactly K": trying to directly slide a window for "exactly," instead of decomposing into two "at most" calls

4. **When to Use Two Pointers vs. Sliding Window:**
   - Two pointers: array is sorted (or can be sorted) and you're searching for pairs/triplets
   - Sliding window: contiguous range problem where growing/shrinking the range changes a trackable quantity (sum, count, distinct elements, frequency)

## Generate More Solutions

Use prompt from `../prompts-and-templates.md`:

```
Create a solution file for: [QUESTION_NAME]
Include: problem description, examples, approach,
Java solution, complexity analysis, edge cases
```

## Related Topics
- Arrays & Strings
- Hashing (frequency maps power most sliding-window problems)
- Sorting (foundation for two-pointer narrowing)
- Greedy (Boats to Save People, Grumpy Bookstore Owner)

## Next Steps
- Re-solve each problem from scratch, focusing on correctly identifying which of the two core templates applies
- Practice the atMost(k) − atMost(k−1) trick until it's automatic — it recurs across many "exactly K" problems
- Time yourself on the "Must Know" list under interview conditions
