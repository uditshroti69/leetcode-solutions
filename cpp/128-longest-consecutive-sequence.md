# 128. Longest Consecutive Sequence (Medium)

Evening C++ practice - 26 December 2026

## Approach

Put all numbers in an unordered_set for O(1) lookups. Only start counting from a number whose predecessor (x - 1) is not in the set, so each sequence is walked exactly once from its true start. Expand forward while the next number exists and track the longest run.

## Code (C++)

```cpp
class Solution {
public:
    int longestConsecutive(vector<int>& nums) {
        unordered_set<int> s(nums.begin(), nums.end());
        int best = 0;
        for (int x : s) {
            if (!s.count(x - 1)) {
                int cur = x, len = 1;
                while (s.count(cur + 1)) { ++cur; ++len; }
                best = max(best, len);
            }
        }
        return best;
    }
};
```

## Complexity

- Time: O(n)
- Space: O(n)

Accepted: 85/85 test cases, 90 ms runtime (beats 77.36%), 88.93 MB memory (beats 45.57%).
