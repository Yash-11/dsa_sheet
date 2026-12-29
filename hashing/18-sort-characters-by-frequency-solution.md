# Sort Characters By Frequency

## Problem Description

Given a string `s`, sort it in **decreasing order** based on the frequency of the characters. The frequency of a character is the number of times it appears in the string. Return the sorted string. If there are multiple valid answers, return **any of them**.

**Constraints:**
- 1 <= s.length <= 5 * 10^5
- `s` consists of uppercase and lowercase English letters and digits

---

## Examples

### Example 1:
```
Input: s = "tree"
Output: "eert"
Explanation: 'e' appears twice while 'r' and 't' both appear once.
So 'e' must appear before both 'r' and 't'. "eetr" is also a valid answer.
```

### Example 2:
```
Input: s = "cccaaa"
Output: "cccaaa"
Explanation: Both 'c' and 'a' appear three times, so "aaaccc" is also a valid answer.
Note that "cacaca" is incorrect, as the same characters must be together.
```

### Example 3:
```
Input: s = "Aabb"
Output: "bbAa"
Explanation: "bbaA" is also a valid answer, but "Aabb" is incorrect.
Note that 'A' and 'a' are treated as two different characters (case-sensitive).
```

---

## Approach/Intuition

**Brute Force / Direct Sort (O(n log n)):** Count the frequency of each character using a HashMap, then sort the distinct characters by frequency in descending order (comparison-based sort), and finally build the output string by repeating each character according to its count.

**Key Insight — Bounded frequency range enables Bucket Sort:** Just like "Top K Frequent Elements," a character's frequency can range only from `1` to `n` (the string's length). This bounded range means we can use **bucket sort** instead of a comparison sort: `bucket[f]` holds all characters that occur exactly `f` times. We then walk the buckets from the highest frequency down to `1`, appending each character `f` times to the result. This achieves `O(n)` time overall, better than the `O(d log d)` (or `O(n log n)`) required by a comparison-based sort.

**Why hashing works here:**
- We need to count how many times each character appears. A `HashMap<Character, Integer>` (or a fixed-size array, since the alphabet is bounded to letters + digits) gives O(1) average increment per character, producing all frequencies in a single O(n) pass.
- The subsequent "group by frequency" step (bucket sort) then only needs to iterate over the *distinct* characters (at most 62 — 26 lowercase + 26 uppercase + 10 digits), which is a small constant, making the whole grouping step effectively O(1) extra beyond the initial counting pass.

**Strategy (Bucket Sort):**
1. Count each character's frequency using a HashMap (or int array).
2. Create buckets indexed by frequency (0 to n), where `bucket[f]` is a list of characters with that exact frequency.
3. Walk buckets from `n` down to `1`; for each character found, append it to the result `f` times.

---

## Algorithm Steps

1. Build a `HashMap<Character, Integer>` called `freq`, counting occurrences of each character in `s`.
2. Let `n = s.length()`. Create `List<Character>[] buckets` of size `n + 1` (index = frequency), each initialized as an empty list.
3. For each entry `(ch, count)` in `freq`, add `ch` to `buckets[count]`.
4. Create a `StringBuilder result`.
5. Iterate `i` from `n` down to `1`:
   - For each character `ch` in `buckets[i]`:
     - Append `ch` to `result`, repeated `i` times.
6. Return `result.toString()`.

---

## Java Solution

**Optimal: Bucket Sort — O(n) Time**
```java
class Solution {
    public String frequencySort(String s) {
        int n = s.length();

        // Step 1: Count frequency of each character
        Map<Character, Integer> freq = new HashMap<>();
        for (char ch : s.toCharArray()) {
            freq.put(ch, freq.getOrDefault(ch, 0) + 1);
        }

        // Step 2: Bucket sort — bucket[i] holds all characters with frequency exactly i.
        // Frequency ranges from 1 to n, so we need n+1 buckets (index 0 unused).
        List<Character>[] buckets = new List[n + 1];
        for (int i = 0; i <= n; i++) {
            buckets[i] = new ArrayList<>();
        }
        for (Map.Entry<Character, Integer> entry : freq.entrySet()) {
            buckets[entry.getValue()].add(entry.getKey());
        }

        // Step 3: Walk buckets from highest frequency to lowest, building the result
        StringBuilder result = new StringBuilder(n);
        for (int i = n; i >= 1; i--) {
            for (char ch : buckets[i]) {
                for (int repeat = 0; repeat < i; repeat++) {
                    result.append(ch);
                }
            }
        }

        return result.toString();
    }
}
```

**Alternative: HashMap + Comparison Sort — O(n log n)**
```java
class Solution {
    public String frequencySort(String s) {
        // Step 1: Count frequency of each character
        Map<Character, Integer> freq = new HashMap<>();
        for (char ch : s.toCharArray()) {
            freq.put(ch, freq.getOrDefault(ch, 0) + 1);
        }

        // Step 2: Sort distinct characters by frequency, descending
        List<Character> chars = new ArrayList<>(freq.keySet());
        chars.sort((a, b) -> freq.get(b) - freq.get(a));

        // Step 3: Build the result string by repeating each character per its count
        StringBuilder result = new StringBuilder(s.length());
        for (char ch : chars) {
            int count = freq.get(ch);
            for (int i = 0; i < count; i++) {
                result.append(ch);
            }
        }

        return result.toString();
    }
}
```

**Alternative: Max-Heap (PriorityQueue) — O(n log d)**
```java
class Solution {
    public String frequencySort(String s) {
        // Step 1: Count frequency of each character
        Map<Character, Integer> freq = new HashMap<>();
        for (char ch : s.toCharArray()) {
            freq.put(ch, freq.getOrDefault(ch, 0) + 1);
        }

        // Step 2: Max-heap ordered by frequency (highest frequency first)
        PriorityQueue<Character> maxHeap = new PriorityQueue<>(
            (a, b) -> freq.get(b) - freq.get(a)
        );
        maxHeap.addAll(freq.keySet());

        // Step 3: Poll characters in frequency order and build the result
        StringBuilder result = new StringBuilder(s.length());
        while (!maxHeap.isEmpty()) {
            char ch = maxHeap.poll();
            int count = freq.get(ch);
            for (int i = 0; i < count; i++) {
                result.append(ch);
            }
        }

        return result.toString();
    }
}
```

---

## Complexity Analysis

**Time Complexity:**
- Bucket Sort: **O(n)** — counting is O(n); bucket construction is O(d) ≤ O(n) where `d` is the number of distinct characters (at most 62 here); the final walk appends each of the `n` characters exactly once across all buckets, O(n) total.
- Comparison Sort: **O(n log d)** — counting is O(n); sorting the `d` distinct characters is O(d log d), which is effectively O(1) since `d <= 62` is a small constant, but building the result string is still O(n); in general (unbounded alphabet) this would be O(n + d log d).
- Max-Heap: **O(n log d)** — similar reasoning; heap operations cost O(log d) each over `d` distinct characters, plus O(n) to build the final string.
- In practice, since the alphabet here is bounded to 62 characters, all three approaches are effectively O(n) — the distinction matters more when the "alphabet" (distinct element count) can scale with `n`, as in Top K Frequent Elements with arbitrary integers.

**Space Complexity:** O(n)
- The frequency map holds at most `d` (≤ 62) entries — O(1) effectively, but O(n) in the general/unbounded case.
- Bucket Sort: the bucket array has `n + 1` slots, and collectively the buckets hold at most `d` characters — O(n) dominated by the array allocation itself.
- The result `StringBuilder` holds `n` characters regardless of approach.

---

## Additional Notes

- **Edge Cases:**
  - All characters identical (e.g., `"aaaa"`) — single bucket at the maximum frequency; output equals input.
  - All characters distinct (e.g., `"abcd"`) — every character has frequency 1; any permutation is valid since ties can be returned in any order.
  - Single-character string — trivially returns the input unchanged.
  - Mixed case and digits (e.g., `"Aa11"`) — treated as fully distinct characters; case-sensitivity and digit characters need no special handling since `HashMap<Character, Integer>` handles any `char` value uniformly.

- **Common Mistakes:**
  - Treating uppercase and lowercase letters as the same character (e.g., normalizing case) — the problem is case-sensitive; `'A'` and `'a'` must be counted and output separately.
  - Off-by-one on bucket array size — frequencies range from `1` to `n`, requiring `n + 1` slots to index up to `n` directly.
  - Forgetting that ties in frequency can be output in **any order** — there's no need for a secondary tiebreak (e.g., alphabetical) unless the specific problem variant requires it.
  - Using `String` concatenation (`result += ch`) in a loop instead of `StringBuilder` — this is O(n²) due to repeated string copying, and can cause TLE on large inputs (`s.length()` up to 5 × 10^5).

- **Visualization (Bucket Sort):**
  ```
  s = "tree", n = 4

  freq = {'t':1, 'r':1, 'e':2}

  buckets (index = frequency):
    buckets[0] = []
    buckets[1] = ['t', 'r']
    buckets[2] = ['e']
    buckets[3] = []
    buckets[4] = []

  Scan from i=4 down to i=1:
    i=4,3: empty
    i=2: buckets[2] = ['e'] -> append 'e' x2 -> result = "ee"
    i=1: buckets[1] = ['t','r'] -> append 't' x1, 'r' x1 -> result = "eetr"

  Output: "eetr" (or "eert", both valid — order among same-frequency chars doesn't matter)
  ```

- **Alternative Approaches:**
  - **Fixed-size array instead of HashMap:** Since the alphabet is bounded (letters + digits, 62 possible characters), you could use an `int[128]` (or `int[62]` with an index mapping) instead of a `HashMap<Character, Integer>` for slightly better constant-factor performance, avoiding hashing overhead entirely.
  - **Counting sort variant:** The bucket-sort approach here is essentially a counting sort applied to frequency values rather than the characters themselves.

- **Similar Problems:**
  - Top K Frequent Elements
  - Top K Frequent Words
  - Sort Array by Increasing Frequency
  - Rearrange String k Distance Apart

- **Follow-up:**
  - What if the alphabet were Unicode (much larger than 62 characters)? A `HashMap<Character, Integer>` remains necessary (a fixed array would be wasteful or infeasible), but the bucket-sort technique still applies since the *frequency* range is still bounded by `n`, regardless of alphabet size.
  - What if you needed to preserve the original relative order among characters with equal frequency (a "stable" sort)? Use an ordered collection (e.g., `LinkedHashMap` for counting, preserving insertion order) so that within each bucket, characters appear in their first-seen order.
