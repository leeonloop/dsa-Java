# Day 7 - Valid Palindrome

**Problem:** Given string `s`, return `true` if it is a palindrome considering only alphanumeric characters and ignoring case.
Example: "A man, a plan, a canal: Panama" -> true; "race a car" -> false

## Approach - Two Pointers
One pointer from each end. Skip non-alphanumeric characters, compare lowercase.

## Solution (Java)
```java
class Solution {
    public boolean isPalindrome(String s) {
        int left = 0, right = s.length() - 1;
        while (left < right) {
            while (left < right && !Character.isLetterOrDigit(s.charAt(left))) left++;
            while (left < right && !Character.isLetterOrDigit(s.charAt(right))) right--;
            if (Character.toLowerCase(s.charAt(left)) != Character.toLowerCase(s.charAt(right))) {
                return false;
            }
            left++;
            right--;
        }
        return true;
    }
}
```

## Complexity
- Time: O(n)
- Space: O(1) - no cleaned copy of the string

## Interview tip
Don't build a filtered string first - two pointers in-place is the O(1) space answer.
