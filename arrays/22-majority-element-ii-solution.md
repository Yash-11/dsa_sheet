# Majority Element II (more than n/3 times)

## Problem Description

Given an integer array `nums` of size `n`, return all elements that appear more than `⌊n/3⌋` times. You may assume there are no more than 2 such elements (this follows from the pigeonhole principle).

**Constraints:**
- 1 <= nums.length <= 5 * 10^4
- -10^9 <= nums[i] <= 10^9

---

## Examples

### Example 1:
```
Input: nums = [3,2,3]
Output: [3]
Explanation: 3 appears 2 times, which is more than floor(3/3)=1.
```

### Example 2:
```
Input: nums = [1,1,1,3,3,2,2,2]
Output: [1,2]
Explanation: Both 1 and 2 appear more than floor(8/3)=2 times.
```

---

## Approach/Intuition

**Why at most 2 candidates?** If an element appears more than n/3 times, at most 2 such elements can exist (3 elements each appearing more than n/3 times would require more than n total elements).

**Boyer-Moore Voting Algorithm (extended to n/3):**
- Maintain two candidates (`cand1`, `cand2`) and two counters (`count1`, `count2`).
- For each number:
  - If it matches an existing candidate, increment that candidate's counter.
  - Else if a counter is at 0, claim that slot for the new candidate with count 1.
  - Else, decrement both counters (this number "cancels out" one vote from each candidate).
- After this pass, `cand1` and `cand2` are the only possible majority elements — but they must be verified with an actual count pass, since the voting process doesn't guarantee they meet the n/3 threshold.

**Key Insight:** This generalizes the classic Boyer-Moore majority vote (for n/2) to track two candidates instead of one, since up to 2 elements can exceed n/3.

---

## Algorithm Steps

1. Initialize `cand1 = cand2 = null (sentinel)`, `count1 = count2 = 0`.
2. First pass — find candidates:
   - For each `num` in `nums`:
     - If `num == cand1`, `count1++`.
     - Else if `num == cand2`, `count2++`.
     - Else if `count1 == 0`, set `cand1 = num`, `count1 = 1`.
     - Else if `count2 == 0`, set `cand2 = num`, `count2 = 1`.
     - Else, `count1--`, `count2--`.
3. Second pass — verify: count actual occurrences of `cand1` and `cand2` in `nums`.
4. Add each candidate whose actual count exceeds `n/3` to the result.

---

## Java Solution

```java
import java.util.*;

class Solution {
    public List<Integer> majorityElement(int[] nums) {
        int n = nums.length;
        int cand1 = 0, cand2 = 0, count1 = 0, count2 = 0;
        boolean hasCand1 = false, hasCand2 = false;

        // Phase 1: find up to two potential candidates
        for (int num : nums) {
            if (hasCand1 && num == cand1) {
                count1++;
            } else if (hasCand2 && num == cand2) {
                count2++;
            } else if (count1 == 0) {
                cand1 = num;
                count1 = 1;
                hasCand1 = true;
            } else if (count2 == 0) {
                cand2 = num;
                count2 = 1;
                hasCand2 = true;
            } else {
                count1--;
                count2--;
            }
        }

        // Phase 2: verify candidates by actual counting
        int actualCount1 = 0, actualCount2 = 0;
        for (int num : nums) {
            if (hasCand1 && num == cand1) actualCount1++;
            if (hasCand2 && num == cand2) actualCount2++;
        }

        List<Integer> result = new ArrayList<>();
        if (actualCount1 > n / 3) result.add(cand1);
        if (actualCount2 > n / 3) result.add(cand2);

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Two linear passes over the array (candidate finding + verification).

**Space Complexity:** O(1)
- Only a constant number of variables are used (excluding the output list, which holds at most 2 elements).

---

## Additional Notes

- **Edge Cases:**
  - Array with only 1 or 2 elements — every element trivially exceeds n/3.
  - No element appears more than n/3 times — result is empty.
  - Both candidates end up equal in edge scenarios — the `hasCand1`/`hasCand2` flags plus verification pass prevent double-counting.

- **Common Mistakes:**
  - Skipping the verification pass — the candidates from voting are not guaranteed to actually exceed n/3.
  - Using a plain `int` sentinel (like `Integer.MIN_VALUE`) instead of a boolean flag, which fails if that sentinel value is actually present in `nums`.

- **Alternative Approaches:**
  - Hash map counting: count frequency of every element, then filter those exceeding n/3 — O(n) time, O(n) space, simpler to write but uses more memory.
