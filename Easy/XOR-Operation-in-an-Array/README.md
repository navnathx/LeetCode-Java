# XOR Operation in an Array

- **LeetCode:** [1486 - XOR Operation in an Array](https://leetcode.com/problems/xor-operation-in-an-array/)
- **Difficulty:** Easy
- **Language:** Java

## Approach
1. Initialize `ans = 0`.
2. Use a loop from `0` to `n - 1`.
3. Calculate each element using `start + 2 * i`.
4. Apply XOR (`^`) to the running result.
5. Return the final XOR result.

## Complexity Analysis
- **Time Complexity:** O(n)
- **Space Complexity:** O(1)
