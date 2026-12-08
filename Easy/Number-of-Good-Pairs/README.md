# Number of Good Pairs

- **LeetCode:** [1512 - Number of Good Pairs](https://leetcode.com/problems/number-of-good-pairs/)
- **Difficulty:** Easy
- **Language:** Java

## Approach
1. Initialize `count = 0`.
2. Use nested loops to check pairs of elements.
3. Start the inner loop from `i + 1` to avoid duplicate pairs.
4. If `nums[i] == nums[j]`, increment count.
5. Return the total count.

## Complexity Analysis
- **Time Complexity:** O(n²)
- **Space Complexity:** O(1)