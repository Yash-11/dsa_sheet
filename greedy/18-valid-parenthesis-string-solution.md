# Valid Parenthesis String

## Problem Description

Given a string `s` containing only three types of characters: `'('`, `')'` and `'*'`, return `true` if `s` is valid.

The following rules define a valid string:
- Any left parenthesis `'('` must have a corresponding right parenthesis `')'`.
- Any right parenthesis `')'` must have a corresponding left parenthesis `'('`.
- Left parenthesis `'('` must go before the corresponding right parenthesis `')'`.
- `'*'` could be treated as a single right parenthesis `')'`, a single left parenthesis `'('`, or an empty string `""`.

**Constraints:**
- 1 <= s.length <= 100
- `s[i]` is `'('`, `')'` or `'*'`

---

## Examples

### Example 1:
```
Input: s = "()"
Output: true
Explanation: The string is already a valid parenthesis sequence with no wildcards.
```

### Example 2:
```
Input: s = "(*)"
Output: true
Explanation: The '*' can be treated as an empty string, leaving "()", which is valid.
```

### Example 3:
```
Input: s = "(*))"
Output: true
Explanation: Treat the '*' as '(': the string becomes "((" + "))" = "(())", which is
a valid, fully balanced sequence.
```

---

## Approach/Intuition

**Key Insight:** Instead of trying every possible assignment of `'*'` (which would be exponential — 3 choices per wildcard), track a **range** of possible "open parenthesis counts" as we scan left to right. Because `'*'` can be `(`, `)`, or nothing, at each position the number of currently-unmatched `'('` characters isn't a single number — it's a range `[low, high]` of possibilities.

**Greedy Strategy:**
- `low` = the minimum possible number of unmatched open parentheses, assuming we resolve every `'*'` as pessimistically as possible (i.e., as `')'` or empty, to close things out as early as possible).
- `high` = the maximum possible number of unmatched open parentheses, assuming we resolve every `'*'` as optimistically as possible (i.e., as `'('`, to keep options open as long as possible).

For each character:
- `'('` → both `low` and `high` increase by 1 (a definite open).
- `')'` → both `low` and `high` decrease by 1 (a definite close).
- `'*'` → `low` decreases by 1 (treat as `')'` in the worst case) and `high` increases by 1 (treat as `'('` in the best case).

**Pruning:** If `high` ever drops below 0, it means even in the best-case interpretation of all wildcards so far, we have more `)` than `(` — no valid assignment can save us, so we can return `false` immediately. Also, `low` should never go below 0 — clamp it at 0, since we can always choose to treat a `'*'` as empty rather than `')'` if `low` would otherwise go negative (there's no forced requirement to actually close early).

**Final Check:** At the end, the string is valid if and only if `low == 0` is achievable, i.e., `0` lies within the range `[low, high]`. Since we clamp `low` at 0 throughout, the string is valid if and only if `low == 0` at the end (meaning zero unmatched opens is one of the achievable outcomes).

**Why greedy works:** The range `[low, high]` compactly represents *all* reachable states without needing to enumerate every combination. As long as the range never becomes empty (`high < 0` never happens) and `low` is correctly clamped, the range always represents an exact, valid set of reachable "unmatched open" counts — this is a well-known and provably correct technique for this problem.

---

## Algorithm Steps

1. Initialize `low = 0` and `high = 0` (both represent counts of unmatched `'('`).
2. For each character `c` in `s`:
   - If `c == '('`: `low++`, `high++`.
   - If `c == ')'`: `low--`, `high--`.
   - If `c == '*'`: `low--`, `high++`.
   - If `high < 0`, return `false` immediately (too many `)` even in the best case).
   - Clamp `low` to `0` if it goes negative (`low = Math.max(low, 0)`).
3. After processing all characters, return `true` if `low == 0`, else `false`.

---

## Java Solution

```java
class Solution {
    public boolean checkValidString(String s) {
        // low  = minimum possible number of unmatched '(' so far
        // high = maximum possible number of unmatched '(' so far
        int low = 0;
        int high = 0;

        for (char c : s.toCharArray()) {
            if (c == '(') {
                low++;
                high++;
            } else if (c == ')') {
                low--;
                high--;
            } else { // c == '*'
                low--;   // worst case: treat '*' as ')'
                high++;  // best case: treat '*' as '('
            }

            // If even the best case has more ')' than '(', it's unrecoverable
            if (high < 0) {
                return false;
            }

            // low can't go below 0 — we always have the option to treat '*' as empty
            // instead of ')', so an "impossible" negative low is not actually forced
            low = Math.max(low, 0);
        }

        // Valid if zero unmatched '(' is an achievable outcome
        return low == 0;
    }
}
```

**Alternative: two-pass linear scan (left-to-right + right-to-left)**
```java
class Solution {
    public boolean checkValidString(String s) {
        int n = s.length();

        // Left-to-right pass: treat '*' as '(' or empty; ensure balance never goes negative
        // (i.e., every ')' can be matched by something at or before it)
        int balance = 0;
        for (int i = 0; i < n; i++) {
            if (s.charAt(i) != ')') balance++;
            else balance--;
            if (balance < 0) return false;
        }
        if (balance != 0) {
            // Right-to-left pass: treat '*' as ')' or empty; ensure balance never goes negative
            // (i.e., every '(' can be matched by something at or after it)
            balance = 0;
            for (int i = n - 1; i >= 0; i--) {
                if (s.charAt(i) != '(') balance++;
                else balance--;
                if (balance < 0) return false;
            }
        }
        return true;
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(n)
- Single pass through the string using the `low`/`high` range technique.
- The alternative two-pass approach is also O(n) (two linear scans = still linear overall).

**Space Complexity:** O(1)
- Only a constant number of integer variables (`low`, `high` or `balance`) are used regardless of input size.

---

## Additional Notes

- **Edge Cases:**
  - Empty-like effective string after all `'*'` become `""`, e.g., `"*"` → `true` (treat as empty string).
  - All wildcards, e.g., `"***"` → `true` (can form `""`, `"()"` won't fit oddly but various combos work; specifically `(` `)` and empty).
  - Only closing parens with no way to balance, e.g., `")("` → `false`.
  - Long run of `'('` with no matching `')'` or `'*'`, e.g., `"((("` → `false`.

- **Common Mistakes:**
  - Forgetting to clamp `low` at 0 — leads to false negatives where a valid string is incorrectly rejected.
  - Returning `false` only at the very end instead of early-exiting when `high < 0` — not incorrect, but misses an important optimization and obscures why the check works.
  - Confusing `low`/`high` roles — `low` should shrink fastest (pessimistic/worst case), `high` should grow fastest (optimistic/best case).
  - Trying a brute-force/backtracking solution over all `3^k` wildcard assignments (k = number of `'*'`) — correct but exponential time, fails for larger inputs.

- **Alternative Approaches:**
  - **Two-pass scan** (shown above): one pass validates that opens are never "outraced" by closes (treating `*` generously as `(`), and a second pass (right-to-left) validates the symmetric condition for closes — also O(n) time, O(1) space.
  - **Stack-based backtracking with two stacks**: maintain separate stacks for indices of `'('` and `'*'` positions, greedily matching each `')'` against the top of the `'('` stack first, falling back to the `'*'` stack — O(n) time, O(n) space.
  - **DP approach**: `dp[i][j]` = can the substring `s[i:]` be balanced starting with `j` unmatched opens — O(n^2) time, more general but unnecessary here given the O(n) greedy exists.

- **Similar Problems:**
  - Valid Parentheses (no wildcards)
  - Minimum Add to Make Parentheses Valid
  - Remove Invalid Parentheses
  - Score of Parentheses

- **Follow-up:**
  - Can you also return one valid assignment of `'*'` characters (not just true/false)? Track choices during the two-stack backtracking approach and reconstruct.
  - What if there were more wildcard types (e.g., a char that could only be `'('` or empty)? The `[low, high]` range technique generalizes as long as each character's effect on balance is expressible as an interval.
