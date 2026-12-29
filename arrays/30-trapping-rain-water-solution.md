# Trapping Rain Water

## Problem Description

Given `n` non-negative integers representing an elevation map where the width of each bar is `1`, compute how much water it can trap after raining.

**Constraints:**
- n == height.length
- 1 <= n <= 2 * 10^4
- 0 <= height[i] <= 10^5

---

## Examples

### Example 1:
```
Input: height = [0,1,0,2,1,0,1,3,2,1,2,1]
Output: 6
Explanation: The elevation map traps 6 units of water.

    █
█   █ █   █
█ █ █████ █
0 1 0 2 1 0 1 3 2 1 2 1
```

### Example 2:
```
Input: height = [4,2,0,3,2,5]
Output: 9
```

---

## Approach/Intuition

**Key Insight:** Water trapped at index i = min(max height on left, max height on right) - height[i]

**Multiple Approaches:**

**1. Brute Force:** For each position, find max left and max right → O(n²)

**2. Prefix/Suffix Arrays:** Precompute max left and max right for each position → O(n) time, O(n) space

**3. Two Pointers (Optimal):** Process from both ends, keep track of max heights → O(n) time, O(1) space

**4. Stack:** Monotonic decreasing stack to find boundaries → O(n) time, O(n) space

---

## Algorithm Steps (Two Pointers)

1. Initialize left = 0, right = n - 1
2. Initialize leftMax = 0, rightMax = 0, water = 0
3. While left < right:
   - If height[left] < height[right]:
     - If height[left] >= leftMax: update leftMax
     - Else: water += leftMax - height[left]
     - Move left pointer right
   - Else (symmetric case for right):
     - If height[right] >= rightMax: update rightMax
     - Else: water += rightMax - height[right]
     - Move right pointer left
4. Return water

---

## Java Solution

**Optimal: Two Pointers (O(1) Space)**
```java
class Solution {
    public int trap(int[] height) {
        if (height == null || height.length == 0) {
            return 0;
        }

        int left = 0;
        int right = height.length - 1;
        int leftMax = 0;
        int rightMax = 0;
        int water = 0;

        while (left < right) {
            if (height[left] < height[right]) {
                // Process left side
                if (height[left] >= leftMax) {
                    leftMax = height[left];  // Update max
                } else {
                    water += leftMax - height[left];  // Trap water
                }
                left++;
            } else {
                // Process right side
                if (height[right] >= rightMax) {
                    rightMax = height[right];  // Update max
                } else {
                    water += rightMax - height[right];  // Trap water
                }
                right--;
            }
        }

        return water;
    }
}
```

**Alternative: Prefix/Suffix Arrays**
```java
class Solution {
    public int trap(int[] height) {
        int n = height.length;
        if (n == 0) return 0;

        int[] leftMax = new int[n];
        int[] rightMax = new int[n];

        // Fill leftMax array
        leftMax[0] = height[0];
        for (int i = 1; i < n; i++) {
            leftMax[i] = Math.max(leftMax[i - 1], height[i]);
        }

        // Fill rightMax array
        rightMax[n - 1] = height[n - 1];
        for (int i = n - 2; i >= 0; i--) {
            rightMax[i] = Math.max(rightMax[i + 1], height[i]);
        }

        // Calculate water
        int water = 0;
        for (int i = 0; i < n; i++) {
            water += Math.min(leftMax[i], rightMax[i]) - height[i];
        }

        return water;
    }
}
```

**Alternative: Stack**
```java
class Solution {
    public int trap(int[] height) {
        Stack<Integer> stack = new Stack<>();
        int water = 0;

        for (int i = 0; i < height.length; i++) {
            while (!stack.isEmpty() && height[i] > height[stack.peek()]) {
                int bottom = stack.pop();

                if (stack.isEmpty()) break;

                int distance = i - stack.peek() - 1;
                int boundedHeight = Math.min(height[i], height[stack.peek()]) - height[bottom];
                water += distance * boundedHeight;
            }

            stack.push(i);
        }

        return water;
    }
}
```

---

## Complexity Analysis

**Two Pointers (Optimal):**
- **Time Complexity:** O(n)
  - Single pass through array
  - Each element processed once

- **Space Complexity:** O(1)
  - Only using constant variables

**Prefix/Suffix Arrays:**
- **Time Complexity:** O(n)
  - Three passes through array

- **Space Complexity:** O(n)
  - Two arrays of size n

**Stack:**
- **Time Complexity:** O(n)
  - Each element pushed/popped at most once

- **Space Complexity:** O(n)
  - Stack can hold all elements in worst case

---

## Additional Notes

- **Edge Cases:**
  - Empty array
  - Flat surface (all same height)
  - Strictly increasing/decreasing (no water)
  - Single peak

- **Common Mistakes:**
  - Not understanding why two pointers work
  - Wrong formula for water calculation
  - Not handling edge cases

- **Why Two Pointers Work:**
  ```
  Water at position i depends on min(leftMax, rightMax)

  If height[left] < height[right]:
    - We know rightMax >= height[right] > height[left]
    - So min(leftMax, rightMax) = leftMax (rightMax doesn't matter)
    - Safe to calculate water at left position

  The smaller side determines the water level!
  ```

- **Visualization:**
  ```
  height = [0,1,0,2,1,0,1,3,2,1,2,1]

  Position 2: leftMax=1, rightMax=3, water = min(1,3) - 0 = 1
  Position 4: leftMax=2, rightMax=3, water = min(2,3) - 1 = 1
  Position 5: leftMax=2, rightMax=3, water = min(2,3) - 0 = 2
  ...

  Total = 6 units
  ```

- **Similar Problems:**
  - Container With Most Water (different - no filling between)
  - Trapping Rain Water II (3D version)
  - Product of Array Except Self (similar prefix/suffix pattern)

- **Interview Tips:**
  - Start with brute force explanation
  - Optimize to prefix/suffix arrays
  - Then optimize to two pointers
  - Explain why two pointers work
