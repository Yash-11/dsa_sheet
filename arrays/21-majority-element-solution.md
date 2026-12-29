# Majority Element

## Problem Description

Given an array `nums` of size `n`, return the majority element. The majority element is the element that appears more than `⌊n / 2⌋` times. You may assume that the majority element always exists in the array.

**Constraints:**
- n == nums.length
- 1 <= n <= 5 * 10^4
- -10^9 <= nums[i] <= 10^9

**Follow-up:** Could you solve the problem in linear time and in O(1) space?

---

## Examples

### Example 1:
```
Input: nums = [3,2,3]
Output: 3
Explanation: 3 appears 2 times out of 3 (more than n/2)
```

### Example 2:
```
Input: nums = [2,2,1,1,1,2,2]
Output: 2
Explanation: 2 appears 4 times out of 7 (more than n/2)
```

---

## Approach/Intuition

**Boyer-Moore Voting Algorithm:**

**Key Insight:** If an element appears more than n/2 times, it will survive a "voting" process where each occurrence is a vote and canceling with different elements.

**Strategy:**
- Maintain a candidate and a count
- When count is 0, pick new candidate
- Increment count if current element matches candidate
- Decrement count otherwise
- The survivor is the majority element

**Why it works:**
- Majority element appears more than all other elements combined
- Even if we cancel all majority elements with non-majority elements, some majority elements will remain

---

## Algorithm Steps

1. Initialize `candidate` to any value (or first element)
2. Initialize `count` to 0
3. For each element in array:
   - If count == 0, set candidate to current element
   - If current element == candidate, increment count
   - Else decrement count
4. Return candidate (guaranteed to be majority element)

**Note:** If majority element is not guaranteed to exist, verify with a second pass.

---

## Java Solution

**Optimal: Boyer-Moore Voting (O(1) Space)**
```java
class Solution {
    public int majorityElement(int[] nums) {
        int candidate = 0;
        int count = 0;

        // Phase 1: Find candidate
        for (int num : nums) {
            if (count == 0) {
                candidate = num;  // Pick new candidate
            }

            if (num == candidate) {
                count++;  // Vote for candidate
            } else {
                count--;  // Vote against candidate
            }
        }

        // Phase 2: Verify (not needed if majority is guaranteed)
        // count = 0;
        // for (int num : nums) {
        //     if (num == candidate) count++;
        // }
        // return count > nums.length / 2 ? candidate : -1;

        return candidate;
    }
}
```

**Alternative: HashMap (O(n) Space)**
```java
class Solution {
    public int majorityElement(int[] nums) {
        Map<Integer, Integer> counts = new HashMap<>();

        for (int num : nums) {
            counts.put(num, counts.getOrDefault(num, 0) + 1);

            if (counts.get(num) > nums.length / 2) {
                return num;
            }
        }

        return -1;  // Should never reach if majority exists
    }
}
```

**Alternative: Sorting (O(n log n) Time)**
```java
class Solution {
    public int majorityElement(int[] nums) {
        // If element appears > n/2 times, it must be at index n/2 after sorting
        Arrays.sort(nums);
        return nums[nums.length / 2];
    }
}
```

---

## Complexity Analysis

**Boyer-Moore Voting:**
- **Time Complexity:** O(n)
  - Single pass through array
  - Constant time operations per element

- **Space Complexity:** O(1)
  - Only using two variables
  - No extra data structures

**HashMap Approach:**
- **Time Complexity:** O(n)
- **Space Complexity:** O(n) - storing counts

**Sorting Approach:**
- **Time Complexity:** O(n log n)
- **Space Complexity:** O(1) or O(n) depending on sort implementation

---

## Additional Notes

- **Edge Cases:**
  - Single element array
  - All same elements
  - Majority element is negative
  - Minimum majority (n/2 + 1 occurrences)

- **Common Mistakes:**
  - Not handling count == 0 correctly
  - Confusing >= n/2 with > n/2
  - Assuming array is sorted
  - Not verifying candidate when majority is not guaranteed

- **Visualization:**
  ```
  nums = [2, 2, 1, 1, 1, 2, 2]

  i=0: num=2, count=0 → candidate=2, count=1
  i=1: num=2, count=1 → count=2
  i=2: num=1, count=2 → count=1
  i=3: num=1, count=1 → count=0
  i=4: num=1, count=0 → candidate=1, count=1
  i=5: num=2, count=1 → count=0
  i=6: num=2, count=0 → candidate=2, count=1

  Result: candidate=2 (but wrong!)

  Need verification pass: 2 appears 4 times (> 7/2)
  ```

  **Wait, let me recalculate:**
  ```
  nums = [2, 2, 1, 1, 1, 2, 2]

  i=0: count=0 → candidate=2, count=1
  i=1: 2==2 → count=2
  i=2: 1!=2 → count=1
  i=3: 1!=2 → count=0
  i=4: count=0 → candidate=1, count=1
  i=5: 2!=1 → count=0
  i=6: count=0 → candidate=2, count=1

  Final candidate=2 ✓ (appears 4/7 times)
  ```

- **Why Sorting Works:**
  - If element appears > n/2 times, it must occupy the middle position
  - Proof: Even if all other elements come before or after, majority element extends beyond middle

- **Similar Problems:**
  - Majority Element II (> n/3 times)
  - Find All Majority Elements
  - Single Number (appears once, rest twice)

- **Follow-up:**
  - What if we need elements appearing > n/3 times?
  - Answer: Modified Boyer-Moore with 2 candidates (at most 2 such elements)
