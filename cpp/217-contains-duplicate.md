# 217. Contains Duplicate (Easy)

Evening C++ practice - 31 December 2026

Problem: https://leetcode.com/problems/contains-duplicate/

## Approach

Make one pass with a hash set of values already seen. If the current value is already in the set, a duplicate exists and the answer is true. If the pass finishes with every value new, there is no duplicate.

## Code (C++)

```cpp
class Solution {
public:
    bool containsDuplicate(vector<int>& nums) {
        unordered_set<int> seen;
        for (int x : nums) {
            if (seen.count(x)) return true;
            seen.insert(x);
        }
        return false;
    }
};
```

## Complexity

- Time: O(n)
- Space: O(n)

Accepted: 80/80 test cases, 85 ms runtime (beats 54.60%), 112.92 MB memory (beats 33.36%).
Submission: https://leetcode.com/problems/contains-duplicate/submissions/2228916999/
