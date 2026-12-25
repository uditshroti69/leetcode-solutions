# 347. Top K Frequent Elements (Medium)

Evening C++ practice - 25 December 2026

## Approach

Count frequencies with an unordered_map. Place each value in a bucket indexed by its frequency, since a frequency is between 1 and n. Scan buckets from high to low frequency and collect values until k are found. This avoids sorting and gives linear time.

## Code (C++)

```cpp
class Solution {
public:
    vector<int> topKFrequent(vector<int>& nums, int k) {
        unordered_map<int, int> freq;
        for (int x : nums) ++freq[x];
        vector<vector<int>> buckets(nums.size() + 1);
        for (auto& p : freq) buckets[p.second].push_back(p.first);
        vector<int> ans;
        for (int f = (int)nums.size(); f >= 1 && (int)ans.size() < k; --f) {
            for (int x : buckets[f]) {
                ans.push_back(x);
                if ((int)ans.size() == k) break;
            }
        }
        return ans;
    }
};
```

## Complexity

- Time: O(n)
- Space: O(n)

Accepted: 26/26 test cases, 2 ms runtime (beats 83.24%).
