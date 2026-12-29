# Hashing - Solution Files Progress

## Overview
This folder contains solution files for important hashing problems for interview preparation.

## Solutions Created (24 out of 24) ✅

### Easy (9/9)
- [x] 01 - Two Sum ✓
- [x] 02 - Valid Anagram ✓
- [x] 03 - Contains Duplicate ✓
- [x] 04 - Intersection of Two Arrays ✓
- [x] 05 - Intersection of Two Arrays II ✓
- [x] 06 - First Unique Character in a String ✓
- [x] 07 - Happy Number ✓
- [x] 08 - Isomorphic Strings ✓
- [x] 09 - Word Pattern ✓

### Medium (15/15)
- [x] 10 - Group Anagrams ✓
- [x] 11 - Longest Consecutive Sequence ✓
- [x] 12 - Subarray Sum Equals K ✓
- [x] 13 - Contiguous Array (equal 0s and 1s) ✓
- [x] 14 - Longest Subarray with Sum K ✓
- [x] 15 - Count of Subarrays with Given XOR ✓
- [x] 16 - 4Sum II ✓
- [x] 17 - Top K Frequent Elements ✓
- [x] 18 - Sort Characters By Frequency ✓
- [x] 19 - Encode and Decode TinyURL ✓
- [x] 20 - Design HashMap ✓
- [x] 21 - Brick Wall ✓
- [x] 22 - Maximum Size Subarray Sum Equals K ✓
- [x] 23 - Longest Substring Without Repeating Characters ✓
- [x] 24 - Minimum Window Substring ✓

## Key Patterns Covered

### ✅ Frequency Counting (HashMap/HashSet)
- Valid Anagram, Contains Duplicate, Intersection of Two Arrays (I & II),
  First Unique Character, Group Anagrams, Top K Frequent Elements, Sort Characters By Frequency

### ✅ Complement / Pair Lookup
- Two Sum, 4Sum II

### ✅ Cycle Detection with a HashSet
- Happy Number

### ✅ Bijective / Two-Way Mapping
- Isomorphic Strings, Word Pattern

### ✅ Set-Based Sequence Detection
- Longest Consecutive Sequence (only start counting from sequence starts)

### ✅ Prefix-Sum / Prefix-XOR + HashMap
- Subarray Sum Equals K, Contiguous Array, Longest Subarray with Sum K,
  Count of Subarrays with Given XOR, Maximum Size Subarray Sum Equals K, Brick Wall

### ✅ Sliding Window + HashMap
- Longest Substring Without Repeating Characters, Minimum Window Substring

### ✅ Design / Build-Your-Own Hash Structure
- Encode and Decode TinyURL, Design HashMap (implemented from scratch with buckets + chaining)

## Solution File Format

Each solution includes:
1. **Problem Description** - Clear statement with constraints
2. **Examples** - Multiple test cases with explanations, including edge cases
3. **Approach/Intuition** - Why hashing gives O(1) lookup, key insights
4. **Algorithm Steps** - Step-by-step breakdown
5. **Java Solution** - Optimal approach, with a brute-force/alternative approach where useful
6. **Complexity Analysis** - Time and space analysis
7. **Additional Notes** - Edge cases, common mistakes, alternative approaches, similar problems, follow-ups

## Important Hashing Templates

### Complement Lookup (Two Sum style)
```java
Map<Integer, Integer> seen = new HashMap<>();
for (int i = 0; i < nums.length; i++) {
    int complement = target - nums[i];
    if (seen.containsKey(complement)) return new int[]{seen.get(complement), i};
    seen.put(nums[i], i);
}
```

### Prefix-Sum Count (Subarray Sum Equals K style)
```java
Map<Integer, Integer> prefixCount = new HashMap<>();
prefixCount.put(0, 1); // empty prefix
int sum = 0, count = 0;
for (int num : nums) {
    sum += num;
    count += prefixCount.getOrDefault(sum - k, 0);
    prefixCount.merge(sum, 1, Integer::sum);
}
```

### Sliding Window with Frequency Map
```java
Map<Character, Integer> window = new HashMap<>();
int left = 0;
for (int right = 0; right < s.length(); right++) {
    window.merge(s.charAt(right), 1, Integer::sum);
    while (/* window invalid */) {
        window.merge(s.charAt(left), -1, Integer::sum);
        left++;
    }
    // update answer using window [left, right]
}
```

### Set-Based Sequence Start Detection (Longest Consecutive Sequence style)
```java
Set<Integer> set = new HashSet<>(Arrays.asList(nums));
for (int num : set) {
    if (!set.contains(num - 1)) { // only start counting from a sequence start
        int length = 1;
        while (set.contains(num + length)) length++;
        // update answer with length
    }
}
```

## Priority Problems (Interview Favorites)

### Must Know ✅
- Two Sum ✓
- Valid Anagram / Group Anagrams ✓
- Contains Duplicate ✓
- Subarray Sum Equals K ✓
- Longest Substring Without Repeating Characters ✓
- Top K Frequent Elements ✓

### Should Know
- Longest Consecutive Sequence ✓
- Minimum Window Substring ✓
- Isomorphic Strings / Word Pattern ✓
- 4Sum II ✓

### Good to Know
- Design HashMap ✓
- Encode and Decode TinyURL ✓
- Brick Wall ✓
- Count of Subarrays with Given XOR ✓

## Study Tips

1. **Master the Prefix-Sum + HashMap Pattern:**
   - This single pattern (with sum, XOR, or a 0/1 → -1 trick) solves problems 12–15 and 22 in this folder
   - Always ask: "am I counting occurrences, or storing first/last index?" — that decides the map's value type

2. **Pattern Recognition:**
   - **Need O(1) lookup for "have I seen this before?"** → HashSet
   - **Need to count frequencies or map key→value** → HashMap
   - **Need a running sum/XOR relationship between two indices** → prefix technique + HashMap
   - **Need a contiguous window satisfying a condition** → sliding window + HashMap

3. **Common Pitfalls:**
   - Forgetting to seed prefix-sum maps with `{0: 1}` (or index -1) for the "whole prefix counts" edge case
   - Using a HashMap when a fixed-size array (e.g., `int[26]` for lowercase letters) would be faster and simpler
   - Sliding window: forgetting to shrink the window correctly, or comparing map sizes instead of match counts in Minimum Window Substring
   - Reaching for `java.util.HashMap` in "design your own hash map" problems, defeating the point of the exercise

4. **When to Use Hashing:**
   - Need O(1) average-time lookup, insert, or existence check
   - Need to detect duplicates, pairs, or complements quickly
   - Need to group or bucket elements by some derived key (sorted string, frequency, remainder, etc.)

## Generate More Solutions

Use prompt from `../prompts-and-templates.md`:

```
Create a solution file for: [QUESTION_NAME]
Include: problem description, examples, approach,
Java solution, complexity analysis, edge cases
```

## Related Topics
- Arrays & Strings (most hashing problems operate on these)
- Two Pointers / Sliding Window (often paired with a frequency HashMap)
- Prefix Sums
- Design (custom data structure problems)

## Next Steps
- Re-solve each problem from scratch, focusing on the prefix-sum + HashMap pattern (it recurs constantly across mediums)
- Practice explaining the "why hashing gives O(1)" reasoning out loud — interviewers often ask you to justify it
- Time yourself on the "Must Know" list under interview conditions
