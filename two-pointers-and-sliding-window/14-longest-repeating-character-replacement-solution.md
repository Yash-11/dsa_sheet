# Longest Repeating Character Replacement

## Problem Description

You are given a string `s` consisting of only uppercase English letters and an integer `k`. You can choose up to `k` characters of the string and replace them with any other uppercase English letter.

Return the length of the longest substring containing the same letter you can get after performing the above operations.

**Constraints:**
- 1 <= s.length <= 10^5
- `s` consists of only uppercase English letters
- 0 <= k <= s.length

---

## Examples

### Example 1:
```
Input: s = "ABAB", k = 2
Output: 4
Explanation: Replace the two 'A's with two 'B's or vice versa, resulting in "BBBB" or "AAAA"
```

### Example 2:
```
Input: s = "AABABBA", k = 1
Output: 4
Explanation: Replace the one 'A' in the middle with 'B' to get "AABBBBA"
The substring "BBBB" has the longest repeating letters, which is 4
There may exist other ways to achieve this answer too
```

### Example 3:
```
Input: s = "ABCDE", k = 1
Output: 2
Explanation: With only 1 replacement allowed, the best we can do is turn any 2 adjacent characters into the same letter, e.g. "AACDE" -> "AA" has length 2
```

---

## Approach/Intuition

**Brute force** would try every substring and check whether it can be converted to a single repeated character within `k` replacements, giving O(n^2) or worse.

**Key Insight:** For a window (substring) of length `windowLength` containing a most-frequent character with count `maxFreq`, the number of characters that need to be **replaced** to make the whole window a single repeated character is exactly `windowLength - maxFreq` (replace every character that isn't the majority character). The window is **valid** (achievable within budget) if and only if:

```
windowLength - maxFreq <= k
```

So this becomes a **variable-size sliding window** problem: expand the window by moving `right`, tracking a frequency count of characters in the window and the maximum frequency (`maxFreq`) seen so far. If the window ever becomes invalid (`windowLength - maxFreq > k`), shrink it from the left by one.

**Clever trick:** We don't need to *decrease* `maxFreq` when shrinking the window, even if the character leaving the window was the most frequent one. This is because we're only interested in the **maximum window size ever achieved** — if `maxFreq` is stale (too high for the current window), the window simply won't grow again until a new, valid larger window is found with an equal or higher true max frequency. This means the window size never shrinks below its previous maximum, only slides — turning what looks like it needs a full recheck into an O(1) update per step.

**Why sliding window works here:** The validity condition `windowLength - maxFreq <= k` can be checked in O(1) once we maintain running counts, and both `left` and `right` only move forward, giving an overall O(n) (or O(26n) for the alphabet) scan.

---

## Algorithm Steps

1. Initialize a frequency array `count[26]` for uppercase letters, `left = 0`, `maxFreq = 0`, `maxLength = 0`
2. Iterate `right` from `0` to `s.length() - 1`:
   - Increment `count[s.charAt(right) - 'A']`
   - Update `maxFreq = Math.max(maxFreq, count[s.charAt(right) - 'A'])`
   - Compute current window length: `windowLength = right - left + 1`
   - If `windowLength - maxFreq > k` (window invalid, too many replacements needed):
     - Decrement `count[s.charAt(left) - 'A']`
     - Increment `left` (shrink window by one from the left)
   - Update `maxLength = Math.max(maxLength, right - left + 1)` (recompute window length after any shrink)
3. Return `maxLength`

---

## Java Solution

**Sliding Window with Frequency Count - O(n)**
```java
class Solution {
    public int characterReplacement(String s, int k) {
        int[] count = new int[26];  // frequency of each uppercase letter in the current window
        int left = 0;
        int maxFreq = 0;    // highest frequency of any single character seen in any window so far
        int maxLength = 0;

        for (int right = 0; right < s.length(); right++) {
            char c = s.charAt(right);
            count[c - 'A']++;
            maxFreq = Math.max(maxFreq, count[c - 'A']);

            int windowLength = right - left + 1;

            // If replacements needed (windowLength - maxFreq) exceed budget k, shrink window
            if (windowLength - maxFreq > k) {
                char leftChar = s.charAt(left);
                count[leftChar - 'A']--;
                left++;
                // Note: we intentionally do NOT recompute maxFreq here.
                // maxFreq may become stale (too high) for the shrunk window, but that's fine:
                // it only prevents the window from growing again until a genuinely
                // larger valid window is found, which doesn't affect the final answer.
            }

            maxLength = Math.max(maxLength, right - left + 1);
        }

        return maxLength;
    }
}
```

**Alternative: Explicit Recompute of maxFreq (less efficient, easier to reason about)**
```java
class Solution {
    public int characterReplacement(String s, int k) {
        int[] count = new int[26];
        int left = 0;
        int maxLength = 0;

        for (int right = 0; right < s.length(); right++) {
            count[s.charAt(right) - 'A']++;

            // Recompute maxFreq by scanning the count array each time (O(26) per step)
            int maxFreq = 0;
            for (int freq : count) {
                maxFreq = Math.max(maxFreq, freq);
            }

            while ((right - left + 1) - maxFreq > k) {
                count[s.charAt(left) - 'A']--;
                left++;
                // maxFreq would need to be recomputed again here for full correctness
                maxFreq = 0;
                for (int freq : count) {
                    maxFreq = Math.max(maxFreq, freq);
                }
            }

            maxLength = Math.max(maxLength, right - left + 1);
        }

        return maxLength;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Each character is visited once by `right`, and `left` only ever moves forward (at most n times total across the whole run)
- Updating `maxFreq` and the count array is O(1) per step in the optimized version
- Total: O(n) (technically O(26n) if recomputing maxFreq by scanning the count array, since the alphabet size is a constant 26, this is still considered O(n))

**Space Complexity:** O(1)
- The frequency array has a fixed size of 26 (uppercase English letters), independent of input size

---

## Additional Notes

- **Edge Cases:**
  - `k == 0`: no replacements allowed, answer is the longest run of a single repeated character already present in the string
  - `k >= s.length()`: entire string can be made into one repeated character, answer is `s.length()`
  - String with a single character: answer is `1` regardless of `k`
  - String where all characters are already identical: answer is `s.length()`

- **Common Mistakes:**
  - Trying to always keep `maxFreq` perfectly accurate after shrinking the window — this adds unnecessary complexity/inefficiency; it's not needed for correctness since the answer only cares about the maximum window length ever achieved, not needing precise mid-shrink recalculation
  - Off-by-one errors in the validity check: should be `windowLength - maxFreq > k` (strictly greater means invalid), not `>=`
  - Forgetting to decrement the count of the character leaving the window when shrinking
  - Confusing this problem with "Longest Substring with At Most K Distinct Characters" — this problem is about repeating a *single* character, not limiting distinct character count

- **Visualization:**
  ```
  s = "AABABBA", k = 1

  right=0 'A': count[A]=1, maxFreq=1, len=1, 1-1=0<=1 -> maxLength=1
  right=1 'A': count[A]=2, maxFreq=2, len=2, 2-2=0<=1 -> maxLength=2
  right=2 'B': count[B]=1, maxFreq=2, len=3, 3-2=1<=1 -> maxLength=3
  right=3 'A': count[A]=3, maxFreq=3, len=4, 4-3=1<=1 -> maxLength=4
  right=4 'B': count[B]=2, maxFreq=3, len=5, 5-3=2>1 -> shrink: count[A]--(left=0 'A')=2, left=1
               recheck len=4 (not rechecked explicitly, maxLength stays 4)
  right=5 'B': count[B]=3, maxFreq=3 (stale, still valid), len=5(right=5,left=1), 5-3=2>1
               -> shrink: count[A]--(left=1 'A')=1, left=2
  right=6 'A': count[A]=2, maxFreq=3(stale), len=5(right=6,left=2), 5-3=2>1
               -> shrink: count[B]--(left=2 'B')=2, left=3
               maxLength stays 4

  Result: 4  (matches "AABB" -> B B B B after replacing one A with B, or similar)
  ```

- **Alternative Approaches:**
  - Binary search on the answer length combined with a validity check for each candidate length: O(n log n), more complex, not necessary here
  - Recomputing `maxFreq` by scanning the full count array on every shrink: correct but does extra constant-factor work compared to the "stale maxFreq" trick

- **Similar Problems:**
  - Longest Substring Without Repeating Characters
  - Max Consecutive Ones III
  - Fruit Into Baskets (at most 2 types)
  - Longest Subarray with Ones after Replacement

- **Follow-up:**
  - What if the alphabet were lowercase and uppercase mixed (52 letters)? (Simply extend the frequency array size to 52 and adjust the index mapping)
  - What if you needed to return the actual resulting substring rather than just its length? (Track `left`/`right` boundaries at the point `maxLength` is updated)
