# 125. Valid Palindrome (Easy)

Evening C++ practice - 28 December 2026

## Approach

Use two pointers from both ends. Skip any character that is not alphanumeric, then compare the two characters in lowercase. If any pair differs, it is not a palindrome. If the pointers meet with every pair matching, it is.

## Code (C++)

```cpp
class Solution {
public:
    bool isPalindrome(string s) {
        int l = 0, r = (int)s.size() - 1;
        while (l < r) {
            while (l < r && !isalnum((unsigned char)s[l])) ++l;
            while (l < r && !isalnum((unsigned char)s[r])) --r;
            if (tolower((unsigned char)s[l]) != tolower((unsigned char)s[r])) return false;
            ++l;
            --r;
        }
        return true;
    }
};
```

## Complexity

- Time: O(n)
- Space: O(1)

Accepted: 494/494 test cases, 2 ms runtime (beats 44.17%), 9.71 MB memory (beats 73.34%).
Submission: https://leetcode.com/problems/valid-palindrome/submissions/2226686469/
