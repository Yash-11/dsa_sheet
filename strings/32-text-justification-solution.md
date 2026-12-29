# Text Justification

## Problem Description

Given an array of strings `words` and a width `maxWidth`, format the text such that each line has exactly `maxWidth` characters and is fully (left and right) justified. Pack as many words as possible in each line. Extra spaces between words on a line should be distributed as evenly as possible; if the number of spaces doesn't divide evenly, the extra spaces go to the leftmost gaps first. The last line, and any line with only one word, should be left-justified with no extra space between words, padded with spaces on the right to reach `maxWidth`.

**Constraints:**
- 1 <= words.length <= 300
- 1 <= words[i].length <= 20
- `words[i]` consists of only English letters and symbols
- 1 <= maxWidth <= 100
- `words[i].length <= maxWidth`

---

## Examples

### Example 1:
```
Input: words = ["This", "is", "an", "example", "of", "text", "justification."], maxWidth = 16
Output:
[
   "This    is    an",
   "example  of text",
   "justification.  "
]
Explanation: Words are greedily packed per line, then spaces distributed evenly (extra to the left) except on the last line.
```

### Example 2:
```
Input: words = ["What","must","be","acknowledgment","shall","be"], maxWidth = 16
Output:
[
  "What   must   be",
  "acknowledgment  ",
  "shall be        "
]
Explanation: "acknowledgment" alone fills a line (left-justified, padded right); the final line is also left-justified since it's the last line.
```

---

## Approach/Intuition

- Process words **greedily**: for each line, keep adding words as long as they (plus one separating space each) fit within `maxWidth`.
- Once a line's word group is determined, justify it:
  - **Normal lines with multiple words:** Distribute the total available space as evenly as possible across the gaps between words. If it doesn't divide evenly, the leftmost gaps get one extra space each.
  - **Last line, or a line with only one word:** Left-justify — join words with a single space, then pad the remainder with spaces on the right.

**Key Insight:** The two justification rules (even-distribution vs. left-justify) are structurally different, so they need separate handling — trying to force one formula to cover both cases usually leads to bugs. Detecting "last line" and "single word" as special cases up front keeps the logic clean.

---

## Algorithm Steps

1. Initialize `result = []`, `i = 0` (index into `words`).
2. While `i < words.length`:
   - Determine which words fit on the current line: greedily add `words[i], words[i+1], ...` while the cumulative length (words + minimum one space between each) stays `<= maxWidth`.
   - Let this be `lineWords`, spanning indices `[i, j)`.
   - If `j == words.length` (last line) or `lineWords.size() == 1` (single word line):
     - Left-justify: join with single spaces, then pad with spaces on the right to reach `maxWidth`.
   - Else (normal full line):
     - Compute `totalSpaces = maxWidth - (sum of word lengths)`.
     - Compute `gaps = lineWords.size() - 1`.
     - `spacesPerGap = totalSpaces / gaps`, `extraSpaces = totalSpaces % gaps`.
     - Build the line: for each gap, add `spacesPerGap` spaces, plus one extra space to the first `extraSpaces` gaps.
   - Append the built line to `result`, set `i = j`.
3. Return `result`.

---

## Java Solution

```java
class Solution {
    public List<String> fullJustify(String[] words, int maxWidth) {
        List<String> result = new ArrayList<>();
        int i = 0;
        int n = words.length;

        while (i < n) {
            // Determine how many words fit on this line
            int j = i;
            int lineLength = 0;
            while (j < n && lineLength + words[j].length() + (j - i) <= maxWidth) {
                lineLength += words[j].length();
                j++;
            }

            int numWords = j - i;
            boolean isLastLine = (j == n);

            StringBuilder line = new StringBuilder();

            if (isLastLine || numWords == 1) {
                // Left-justify: single space between words, pad right with spaces
                for (int k = i; k < j; k++) {
                    line.append(words[k]);
                    if (k < j - 1) {
                        line.append(' ');
                    }
                }
                while (line.length() < maxWidth) {
                    line.append(' ');
                }
            } else {
                // Fully justify: distribute spaces evenly, extra spaces to leftmost gaps
                int totalSpaces = maxWidth - lineLength;
                int gaps = numWords - 1;
                int spacesPerGap = totalSpaces / gaps;
                int extraSpaces = totalSpaces % gaps;

                for (int k = i; k < j; k++) {
                    line.append(words[k]);
                    if (k < j - 1) {
                        int spacesToAdd = spacesPerGap + ((k - i) < extraSpaces ? 1 : 0);
                        for (int s = 0; s < spacesToAdd; s++) {
                            line.append(' ');
                        }
                    }
                }
            }

            result.add(line.toString());
            i = j;
        }

        return result;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Where n is the total number of characters across all words; each word and space is processed a constant number of times across the line-building process.

**Space Complexity:** O(n)
- The result list stores all output lines, whose total length is proportional to the input size (plus padding, bounded by `maxWidth` per line).

---

## Additional Notes

- **Edge Cases:**
  - A single word longer than fits with any neighbor on one line (that word occupies its own line, left-justified/padded).
  - The last line (always left-justified regardless of word count).
  - A line with exactly one word that isn't the last line (also left-justified — there's only one gap-less word, so even distribution doesn't apply).
  - Words array with only one word total (single line, left-justified and padded).
- **Common Mistakes:**
  - Applying even-space distribution to the last line (it must be left-justified instead).
  - Applying even-space distribution to a single-word line, which would cause a divide-by-zero (`gaps = 0`).
  - Off-by-one errors in the greedy line-fitting check (remember to account for at least one space between each pair of words: `lineLength + words[j].length() + (j - i) <= maxWidth`, where `j - i` counts the minimum spaces needed so far).
  - Incorrectly distributing extra spaces to the rightmost gaps instead of the leftmost ones.
- **Alternative Approaches:**
  - Precompute prefix sums of word lengths to speed up the greedy line-fitting check, though the straightforward accumulation is already O(n) overall.
