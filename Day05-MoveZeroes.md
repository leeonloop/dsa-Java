# Day 5 — Move Zeroes

**Problem:** Move all `0`s to the end, keeping the order of non-zero elements. In-place.
Example: `[0,1,0,3,12]` → `[1,3,12,0,0]`

## Approach — Two Pointers
`insertPos` marks where the next non-zero goes. Copy every non-zero forward, then fill the rest with zeros.

## Solution (Java)
```java
class Solution {
    public void moveZeroes(int[] nums) {
        int insertPos = 0;
        for (int num : nums) {
            if (num != 0) {
                nums[insertPos++] = num;
            }
        }
        while (insertPos < nums.length) {
            nums[insertPos++] = 0;
        }
    }
}
```

## Complexity
- Time: O(n) — single pass
- Space: O(1) — in-place, no extra array

## Interview tip
Say "stable partition" — order of non-zeroes is preserved. Swap-based version also works but does extra writes; copy-forward is cleaner.
