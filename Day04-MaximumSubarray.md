# Day 4 — Maximum Subarray (Kadane's Algorithm)

**Problem:** Given `nums[]`, find the contiguous subarray with the largest sum.
Example: `[-2,1,-3,4,-1,2,1,-5,4]` → `6` (subarray `[4,-1,2,1]`)

## Approach — Kadane's
At each element decide: extend the current subarray, or start fresh from here.
If the running sum goes negative, it only hurts — reset it.

## Solution (Java)
```java
class Solution {
    public int maxSubArray(int[] nums) {
        int maxSum = nums[0];
        int currentSum = nums[0];
        for (int i = 1; i < nums.length; i++) {
            currentSum = Math.max(nums[i], currentSum + nums[i]);
            maxSum = Math.max(maxSum, currentSum);
        }
        return maxSum;
    }
}
```

## Complexity
- Time: O(n) — single pass
- Space: O(1)

## Interview tip
Start `maxSum` with `nums[0]`, not 0 — all-negative arrays must return the least negative number. That edge case is exactly what interviewers check.
