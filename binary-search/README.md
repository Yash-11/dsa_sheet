# Binary Search - Solution Files Progress

## Overview
This folder contains solution files for important binary search problems for interview preparation.

## Solutions Created (6 out of 44)

### Easy (2/7)
- [x] 01 - Binary Search on a sorted array ✓
- [x] 02 - Search Insert Position ✓
- [ ] 03 - First and Last Position of Element
- [ ] 04 - Count occurrences in sorted array
- [ ] 05 - Square root using binary search
- [ ] 06 - Valid Perfect Square
- [ ] 07 - Guess Number Higher or Lower

### Medium (2/22)
- [x] 08 - Search in Rotated Sorted Array ✓
- [ ] 09 - Search in Rotated Sorted Array II
- [ ] 10 - Find Minimum in Rotated Sorted Array
- [ ] 11 - Find Minimum in Rotated Sorted Array II
- [ ] 12 - Find Peak Element
- [ ] 13 - Single Element in Sorted Array
- [x] 14 - Koko Eating Bananas ✓ (Binary Search on Answer)
- [ ] 15-29 - Other medium problems

### Hard (1/15)
- [x] 30 - Median of Two Sorted Arrays ✓
- [ ] 31-44 - Other hard problems

## Key Patterns Covered

### ✅ Standard Binary Search
- Basic binary search template
- Lower/upper bound finding
- Search insert position

### ✅ Modified Binary Search
- Rotated sorted array
- Peak finding
- Mountain array

### ✅ Binary Search on Answer
- Koko Eating Bananas
- Capacity problems
- Minimization/maximization

### ⏳ Not Yet Covered
- Count-based problems
- 2D matrix search
- Mathematical applications (sqrt, pow)

## Solution File Format

Each solution includes:
1. **Problem Description** - Clear statement with constraints
2. **Examples** - Multiple test cases with explanations
3. **Approach/Intuition** - Why binary search works, key insights
4. **Algorithm Steps** - Step-by-step breakdown
5. **Java Solution** - Multiple approaches when applicable
6. **Complexity Analysis** - Time and space analysis
7. **Additional Notes** - Edge cases, common mistakes, templates

## Important Binary Search Templates

### Standard Binary Search
```java
int left = 0, right = n - 1;
while (left <= right) {
    int mid = left + (right - left) / 2;
    if (nums[mid] == target) return mid;
    else if (nums[mid] < target) left = mid + 1;
    else right = mid - 1;
}
```

### Lower Bound (First position >= target)
```java
int left = 0, right = n;
while (left < right) {
    int mid = left + (right - left) / 2;
    if (nums[mid] < target) left = mid + 1;
    else right = mid;
}
return left;
```

### Binary Search on Answer
```java
int left = minPossible, right = maxPossible;
while (left < right) {
    int mid = left + (right - left) / 2;
    if (isValid(mid)) right = mid;  // Can we do better?
    else left = mid + 1;            // Need larger value
}
return left;
```

## Priority Problems (Interview Favorites)

### Must Know ✅
- Binary Search ✓
- Search Insert Position ✓
- Search in Rotated Sorted Array ✓
- Median of Two Sorted Arrays ✓

### Should Know
- Find Peak Element
- Single Element in Sorted Array
- Koko Eating Bananas ✓
- Search a 2D Matrix

### Good to Know
- Capacity to Ship Packages
- Split Array Largest Sum
- Book Allocation Problem

## Study Tips

1. **Master the Template:**
   - Understand `left + (right - left) / 2` (prevents overflow)
   - Know when to use `left <= right` vs `left < right`
   - Practice updating left/right correctly

2. **Pattern Recognition:**
   - **Standard BS:** Search in sorted array
   - **Modified BS:** Rotated, peak, mountain arrays
   - **BS on Answer:** Optimization problems with monotonic property

3. **Common Pitfalls:**
   - Integer overflow with `(left + right) / 2`
   - Infinite loops from wrong pointer updates
   - Off-by-one errors
   - Not considering all edge cases

4. **When to Use Binary Search:**
   - Array is sorted
   - Need O(log n) time
   - Can eliminate half of search space
   - Problem has monotonic property

## Generate More Solutions

Use prompt from `../prompts-and-templates.md`:

```
Create a solution file for: [QUESTION_NAME]
Include: problem description, examples, approach,
Java solution, complexity analysis, edge cases
```

## Related Topics
- Arrays (for understanding sorted arrays)
- Divide and Conquer
- Recursion
- Two Pointers

## Next Steps
- Complete remaining Easy problems (foundation)
- Focus on "Binary Search on Answer" pattern (powerful technique)
- Practice Hard problems for interviews (Median of Two Sorted Arrays)
