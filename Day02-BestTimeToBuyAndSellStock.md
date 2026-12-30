# Day 2 — Best Time to Buy and Sell Stock

**Problem:** Given `prices[]`, buy on one day and sell on a later day. Return max profit, or 0 if no profit possible.
Example: `[7,1,5,3,6,4]` → `5` (buy at 1, sell at 6)

## Approach
Track the minimum price seen so far. At each day, profit if sold today = price - minPrice. Keep the maximum.
One pass, no nested loops.

## Solution (Java)
```java
class Solution {
    public int maxProfit(int[] prices) {
        int minPrice = Integer.MAX_VALUE;
        int maxProfit = 0;
        for (int price : prices) {
            if (price < minPrice) {
                minPrice = price;              // cheaper day to buy
            } else if (price - minPrice > maxProfit) {
                maxProfit = price - minPrice;  // better day to sell
            }
        }
        return maxProfit;
    }
}
```

## Complexity
- Time: O(n) — single pass
- Space: O(1) — two variables

## Interview tip
Say brute force first (check every buy/sell pair, O(n²)), then optimise: "I only need the minimum price so far, so one pass is enough."
