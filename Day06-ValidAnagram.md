# Day 6 — Valid Anagram

**Problem:** Given strings `s` and `t`, return `true` if `t` is an anagram of `s` (same letters, same counts).
Example: `s = "anagram", t = "nagaram"` → `true`; `s = "rat", t = "car"` → `false`

## Approach — Frequency Count
Lengths differ → false. Count letters of `s` in a 26-size array, subtract letters of `t`. All zeros → anagram.

## Solution (Java)
```java
class Solution {
    public boolean isAnagram(String s, String t) {
        if (s.length() != t.length()) return false;
        int[] count = new int[26];
        for (int i = 0; i < s.length(); i++) {
            count[s.charAt(i) - 'a']++;
            count[t.charAt(i) - 'a']--;
        }
        for (int c : count) {
            if (c != 0) return false;
        }
        return true;
    }
}
```

## Complexity
- Time: O(n) — single pass
- Space: O(1) — fixed 26 array

## Interview tip
Sorting is O(n log n). Frequency array is O(n) and shows you know the alphabet is bounded. For Unicode, switch to HashMap.
