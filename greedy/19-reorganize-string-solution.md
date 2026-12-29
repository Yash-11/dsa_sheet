# Reorganize String

## Problem Description

Given a string `s`, rearrange the characters of `s` so that any two adjacent characters are not the same.

Return **any** possible rearrangement of `s` or return `""` if not possible.

**Constraints:**
- 1 <= s.length <= 500
- `s` consists of lowercase English letters only

---

## Examples

### Example 1:
```
Input: s = "aab"
Output: "aba"
Explanation: "aba" satisfies the requirement (no two adjacent characters are the same).
"baa" would also be an invalid rearrangement since it has adjacent 'a's; "aba" is a valid one.
```

### Example 2:
```
Input: s = "aaab"
Output: ""
Explanation: 'a' appears 3 times out of 4 total characters. Since 3 > ceil(4/2) = 2,
it is impossible to arrange without two 'a's being adjacent.
```

### Example 3:
```
Input: s = "vvvlo"
Output: "vlvov"
Explanation: 'v' appears 3 times out of 5 characters, which is <= ceil(5/2) = 3, so a
valid arrangement exists. Multiple correct outputs are possible.
```

---

## Approach/Intuition

**Key Insight (feasibility check):** A valid rearrangement exists if and only if the most frequent character's count does not exceed `ceil(n / 2)`, where `n` is the total string length. Intuitively, if one character appears more than half (rounded up) of the total length, there simply aren't enough "gaps" of other characters to separate its occurrences.

**Greedy Strategy — Max-Heap by Frequency:**
1. Count the frequency of each character.
2. If the max frequency exceeds `(n + 1) / 2`, it's impossible — return `""`.
3. Otherwise, use a **max-heap** (priority queue ordered by descending frequency) to always place the **currently most frequent remaining character** next in the result.
4. To avoid placing the same character twice in a row, hold back the most-recently-used character for one step: pop the most frequent character, append it to the result, decrement its count, and instead of immediately re-inserting it, temporarily "wait" — insert it back into the heap only after the *next* character has been placed. This guarantees we never place two identical characters consecutively, because we always interleave with the next-most-frequent available character before reusing any character.

**Why greedy works:** Always choosing the currently most frequent character (among those not just used) minimizes the risk of "running out of room" later. Frequent characters are the bottleneck resource — placing them as early and evenly as possible spreads them out over the string, leaving smaller-count characters to fill in the remaining gaps flexibly at the end. This greedy choice is provably safe given the feasibility precondition is satisfied.

---

## Algorithm Steps

1. Count the frequency of each character in `s` (26-size array since lowercase only).
2. Determine `maxFreq` (highest frequency) and check if `maxFreq > (n + 1) / 2`; if so, return `""`.
3. Build a max-heap of `(character, frequency)` pairs, ordered by frequency descending.
4. Use a `StringBuilder` for the result and a "previous" placeholder to hold the last-used character for one iteration:
   - While the heap is not empty:
     - Pop the character with the highest remaining frequency, call it `current`.
     - Append `current`'s character to the result and decrement its frequency.
     - If there was a `previous` character held back with remaining frequency > 0, push it back into the heap.
     - Set `previous = current` (to be re-inserted next iteration, one step later).
5. Return the built string (its length will naturally equal `n` if the feasibility check passed).

---

## Java Solution

```java
class Solution {
    public String reorganizeString(String s) {
        int n = s.length();
        int[] freq = new int[26];
        for (char c : s.toCharArray()) {
            freq[c - 'a']++;
        }

        // Step 1: Feasibility check — most frequent char can't exceed ceil(n/2)
        int maxFreq = 0;
        for (int f : freq) {
            maxFreq = Math.max(maxFreq, f);
        }
        if (maxFreq > (n + 1) / 2) {
            return "";
        }

        // Step 2: Max-heap ordered by descending frequency
        PriorityQueue<int[]> maxHeap = new PriorityQueue<>((a, b) -> b[1] - a[1]);
        for (int c = 0; c < 26; c++) {
            if (freq[c] > 0) {
                maxHeap.offer(new int[]{c, freq[c]});
            }
        }

        StringBuilder result = new StringBuilder();
        int[] previous = null;  // holds the last-used char to delay its reinsertion by 1 step

        while (!maxHeap.isEmpty()) {
            int[] current = maxHeap.poll();
            result.append((char) ('a' + current[0]));
            current[1]--;  // used one occurrence

            // Re-insert the previously used character now that a new char has been placed
            if (previous != null && previous[1] > 0) {
                maxHeap.offer(previous);
            }

            previous = current;  // hold this one back until the next iteration
        }

        return result.length() == n ? result.toString() : "";
    }
}
```

**Alternative: bucket-fill by frequency into even/odd index slots (no heap needed)**
```java
class Solution {
    public String reorganizeString(String s) {
        int n = s.length();
        int[] freq = new int[26];
        for (char c : s.toCharArray()) {
            freq[c - 'a']++;
        }

        int maxFreq = 0;
        for (int f : freq) {
            maxFreq = Math.max(maxFreq, f);
        }
        if (maxFreq > (n + 1) / 2) {
            return "";
        }

        // Order characters by descending frequency so the most frequent
        // character gets filled first (and therefore gets the most spread-out slots)
        Integer[] order = new Integer[26];
        for (int c = 0; c < 26; c++) order[c] = c;
        Arrays.sort(order, (a, b) -> freq[b] - freq[a]);

        char[] result = new char[n];
        int index = 0;  // fills 0, 2, 4, ... then wraps to 1, 3, 5, ...

        for (int c : order) {
            while (freq[c] > 0) {
                if (index >= n) {
                    index = 1;  // even slots exhausted, switch to odd slots
                }
                result[index] = (char) ('a' + c);
                index += 2;
                freq[c]--;
            }
        }

        return new String(result);
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n log k)
- Where `n` is the string length and `k` is the number of distinct characters (at most 26).
- Since `k <= 26` is constant, this is effectively O(n log 26) = O(n) in practice, but formally each of the `n` heap operations costs O(log k).
- The bucket-fill alternative runs in O(n) time (no heap needed, since it only requires finding the single max-frequency character up front).

**Space Complexity:** O(k) = O(1)
- The frequency array and heap hold at most 26 entries (bounded by the lowercase alphabet), so this is effectively constant extra space.
- The output string itself is O(n), but that's required output space.

---

## Additional Notes

- **Edge Cases:**
  - Single character string, e.g., `"a"` → `"a"` (trivially valid).
  - String where one character exceeds `ceil(n/2)`, e.g., `"aaab"` → `""`.
  - String with exactly `ceil(n/2)` of the most frequent char, e.g., `"aab"` (n=3, ceil=2) → valid, e.g., `"aba"`.
  - All characters identical, e.g., `"aaa"` → `""` (since 3 > ceil(3/2) = 2).
  - Two characters each with count `n/2`, e.g., `"aabb"` → valid, e.g., `"abab"`.

- **Common Mistakes:**
  - Using `n/2` instead of `(n+1)/2` (or equivalently `Math.ceil(n/2.0)`) for the feasibility threshold — this off-by-one causes valid inputs to be incorrectly rejected for odd-length strings.
  - Re-inserting the just-used character into the heap immediately instead of delaying by one step — this can lead to the same character being placed twice in a row when it's still the most frequent remaining character.
  - Forgetting the feasibility check entirely and instead trying to detect infeasibility only after getting stuck mid-construction (works, but is less clean and can loop or throw errors).

- **Alternative Approaches:**
  - **Bucket-fill by even/odd indices** (shown above): sort characters by frequency, place the most frequent character at even indices `0, 2, 4, ...` (wrapping to odd indices if it runs out of even slots), then fill remaining characters similarly — O(n) time, no heap required. This works because the most frequent character, if feasible, can always be spread out this way without collision.
  - **Sorting-based**: sort characters by frequency, then interleave using a two-pointer technique alternating between the first half (by frequency, sorted characters) and second half of a temp array, then re-map — a common trick but essentially equivalent in spirit to the bucket-fill approach.

- **Similar Problems:**
  - Task Scheduler
  - Rearrange String k Distance Apart
  - Distant Barcodes
  - Sort Characters By Frequency

- **Follow-up:**
  - What if the constraint were "no two identical characters within distance k" instead of just adjacent (k=1)? This generalizes directly to Task Scheduler / Rearrange String k Distance Apart, using a cooldown queue alongside the max-heap.
