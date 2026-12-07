# Richest Customer Wealth

- **LeetCode:** [1672 - Richest Customer Wealth]
- **Difficulty:** Easy
- **Language:** Java

## Approach
1. Initialize `maxWealth = 0`.
2. Use an outer loop to traverse each customer.
3. Calculate each customer's total wealth using an inner loop.
4. Compare the current wealth with `maxWealth`.
5. Update `maxWealth` if the current wealth is greater.
6. Return the maximum wealth.

## Complexity Analysis
- **Time Complexity:** O(m × n)
- **Space Complexity:** O(1)