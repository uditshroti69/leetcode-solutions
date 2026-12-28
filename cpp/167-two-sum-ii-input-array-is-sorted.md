# 167. Two Sum II - Input Array Is Sorted (Medium)

Evening C++ practice - 27 December 2026

## Approach

The array is sorted, so use two pointers from both ends. If the sum equals the target, return the 1-indexed positions. If the sum is too small, move the left pointer right to increase it. If the sum is too large, move the right pointer left to decrease it. Each step eliminates one position, so the scan is linear.

## Code (C++)

```cpp
class Solution {
public:
    vector<int> twoSum(vector<int>& numbers, int target) {
        int l = 0, r = (int)numbers.size() - 1;
        while (l < r) {
            int s = numbers[l] + numbers[r];
            if (s == target) return {l + 1, r + 1};
            else if (s < target) ++l;
            else --r;
        }
        return {};
    }
};
```

## Complexity

- Time: O(n)
- Space: O(1)

Accepted: 26/26 test cases, 0 ms runtime (beats 100.00%), 25.54 MB memory (beats 30.31%).
Submission: https://leetcode.com/problems/two-sum-ii-input-array-is-sorted/submissions/2225968652/
