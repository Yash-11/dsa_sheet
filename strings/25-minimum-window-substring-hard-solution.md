# Minimum Window Substring (Hard, #25)

## Note on Duplicate Entry

This question appears twice in `string-questions.md`: as item **#15** (Medium) and again as item **#25** (Hard). Both refer to the exact same LeetCode problem — "Minimum Window Substring" (given `s` and `t`, find the smallest substring of `s` containing every character of `t`).

The full solution — problem description, examples, sliding-window approach, algorithm steps, Java code, and complexity analysis — is documented once, in:

**[`15-minimum-window-substring-solution.md`](./15-minimum-window-substring-solution.md)**

Refer to that file for the complete write-up. No separate solution is duplicated here to avoid maintaining two copies of the same content that could drift out of sync.

---

## Quick Reference

- **Approach:** Variable-size sliding window with a character-frequency hash map, expanding `right` until all of `t`'s characters are covered, then contracting `left` to find the minimum valid window.
- **Time Complexity:** O(|s| + |t|)
- **Space Complexity:** O(|s| + |t|)
