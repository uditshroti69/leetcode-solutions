# 53. Maximum Subarray (Medium)

Evening C++ practice - 1 January 2027

## Approach

Kadane's algorithm: keep the best subarray sum ending at the current index. Either extend the previous run by adding the current value, or restart a new subarray at the current value, whichever is larger. Track the maximum seen.

## Code (C++)

```cpp
class Solution {
public:
    int maxSubArray(vector<int>& nums) {
        int best = nums[0], cur = nums[0];
        for (int i = 1; i < (int)nums.size(); ++i) {
            cur = max(nums[i], cur + nums[i]);
            best = max(best, cur);
        }
        return best;
    }
};
```

## Complexity

- Time: O(n)
- Space: O(1)

Accepted on LeetCode on 1 January 2027: 210/210 testcases, 2 ms runtime, 71.49 MB memory.
