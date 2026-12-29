# Prompts and Templates for DSA Preparation

## Prompts Used to Generate Question Files

### Initial Setup Prompt
```
create a folder of binary search, in that folder make a file which will have the most important dsa questions related to binary search, i want them for my job switch preparation. In this file keep only the questions, don't add solutions etc
```

### Expanding to All Topics Prompt
```
make folders for other topics as well which is required for dsa preparation
```

---

## Prompt to Generate Solution Files

Use this prompt to generate detailed solution files for any question:

```
Create a solution file for the question: [QUESTION_NAME]

The solution file should include:

1. **Problem Description**: Clear statement of the problem with constraints

2. **Examples**:
   - Example 1 with input, output, and explanation
   - Example 2 with input, output, and explanation
   - Edge cases if applicable

3. **Approach/Intuition**:
   - Explain the thought process
   - Why this approach works
   - Key insights

4. **Algorithm Steps**:
   - Step-by-step breakdown of the solution

5. **Java Solution**:
   - Clean, well-commented code
   - Follow Java best practices
   - Include class structure if needed

6. **Complexity Analysis**:
   - Time Complexity: O(?)
   - Space Complexity: O(?)
   - Explanation of why

7. **Additional Notes** (if applicable):
   - Edge cases to handle
   - Common mistakes
   - Alternative approaches
   - Follow-up questions

Format the solution in markdown with proper code blocks.
```

---

## Template for Solution Files

```markdown
# [Question Name]

## Problem Description

[Clear problem statement with constraints]

**Constraints:**
- [constraint 1]
- [constraint 2]

---

## Examples

### Example 1:
```
Input: [input]
Output: [output]
Explanation: [why]
```

### Example 2:
```
Input: [input]
Output: [output]
Explanation: [why]
```

---

## Approach/Intuition

[Explain the thought process and key insights]

---

## Algorithm Steps

1. [Step 1]
2. [Step 2]
3. [Step 3]
...

---

## Java Solution

```java
class Solution {
    public [returnType] [methodName]([parameters]) {
        // Your solution here
    }
}
```

---

## Complexity Analysis

**Time Complexity:** O(?)
- [Explanation]

**Space Complexity:** O(?)
- [Explanation]

---

## Additional Notes

- **Edge Cases:** [list edge cases]
- **Common Mistakes:** [list common mistakes]
- **Alternative Approaches:** [list if any]
```

---

## Quick Prompt Examples for Specific Questions

### Example 1: Binary Search
```
Create a solution file for "Binary Search on a sorted array" following the template above.
```

### Example 2: Two Sum
```
Create a solution file for "Two Sum" with:
- Problem description
- 2 examples
- Approach explanation (both brute force and optimal hash map approach)
- Java solution (optimal approach)
- Time and space complexity
```

### Example 3: LRU Cache
```
Create a solution file for "LRU Cache" including:
- Problem description with get() and put() operations
- Examples showing cache eviction
- Detailed explanation of doubly linked list + hash map approach
- Complete Java implementation with both data structures
- Complexity analysis
```

---

## Prompt for Batch Solution Generation

```
Create solution files for the following questions from [TOPIC]:

1. [Question 1]
2. [Question 2]
3. [Question 3]

For each question, create a separate markdown file named [question-name]-solution.md with:
- Problem description
- Examples (at least 2)
- Approach explanation
- Java solution with comments
- Time and space complexity
- Edge cases
```

---

## Notes for Using These Prompts

- Replace `[QUESTION_NAME]` with the actual question name
- Replace `[TOPIC]` with the relevant topic (arrays, strings, etc.)
- For complex questions, ask for multiple approaches (brute force, optimal)
- Request explanations in simple terms for better understanding
- Ask for diagram descriptions if the problem involves visual concepts
- Can request additional programming languages if needed (Python, C++, etc.)
