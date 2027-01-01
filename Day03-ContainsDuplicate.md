# Day 3 — Contains Duplicate

**Problem:** Given `nums[]`, return `true` if any value appears at least twice, else `false`.
Example: `[1,2,3,1]` → `true`, `[1,2,3,4]` → `false`

## Approach
Walk the array once, storing seen values in a HashSet. If a value is already in the set, it's a duplicate.

## Solution (Java)
```java
import java.util.HashSet;
import java.util.Set;

class Solution {
    public boolean containsDuplicate(int[] nums) {
        Set<Integer> seen = new HashSet<>();
        for (int num : nums) {
            if (!seen.add(num)) {   // add() returns false if already present
                return true;
            }
        }
        return false;
    }
}
```

## Complexity
- Time: O(n) — single pass, HashSet add is O(1) average
- Space: O(n) — set holds up to all elements

## Interview tip
Mention alternatives: brute force O(n²), sorting O(n log n) with O(1) extra space. HashSet trades space for speed — say that trade-off out loud.
