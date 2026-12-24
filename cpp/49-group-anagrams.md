# 49. Group Anagrams (Medium)

Evening C++ practice - 24 December 2026

## Approach
Sort each string to form a canonical key, since anagrams sort to the same key. Group strings by that key in an unordered_map, then collect the groups as the answer.

## Code (C++)
```cpp
class Solution {
public:
    vector<vector<string>> groupAnagrams(vector<string>& strs) {
        unordered_map<string, vector<string>> groups;
        for (const string& s : strs) {
            string key = s;
            sort(key.begin(), key.end());
            groups[key].push_back(s);
        }
        vector<vector<string>> ans;
        ans.reserve(groups.size());
        for (auto& [key, group] : groups) {
            ans.push_back(move(group));
        }
        return ans;
    }
};
```

## Complexity
- Time: O(n * k log k), n strings of max length k
- Space: O(n * k)

Accepted: 130/130 test cases, 13 ms runtime (beats 93.02%).
