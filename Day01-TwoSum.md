# Day 1: Two Sum 🌸
**Topic:** Arrays / HashMap | **Difficulty:** Easy | **Platform:** LeetCode

## Brute Force
```java
class Solution {
    public int[] twoSum(int[] nums, int target) {
        for (int i = 0; i < nums.length; i++) {
            for (int j = i + 1; j < nums.length; j++) {
                if (nums[i] + nums[j] == target) {
                    return new int[]{i, j};
                }
            }
        }
        return new int[]{};
    }
}
```
Use two nested loops to check every possible pair. If sum equals target, return indices.
**Time:** O(n²) | **Space:** O(1)

## Optimal - HashMap
```java
import java.util.HashMap;

class Solution {
    public int[] twoSum(int[] nums, int target) {
        HashMap<Integer, Integer> map = new HashMap<>();
        for (int i = 0; i < nums.length; i++) {
            int complement = target - nums[i];
            if (map.containsKey(complement)) {
                return new int[]{map.get(complement), i};
            }
            map.put(nums[i], i);
        }
        return new int[]{};
    }
}
```
Store numbers and indices in HashMap. For each number, check if complement (target - current) exists. If yes return both indices, else store current.
**Time:** O(n) | **Space:** O(n)
