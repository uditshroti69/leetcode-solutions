# 42. Trapping Rain Water (Hard)

Evening C++ practice - 29 December 2026

Problem: https://leetcode.com/problems/trapping-rain-water/

## Approach

Use two pointers from both ends, tracking the highest wall seen from the left and from the right. The water above a position is limited by the lower of the two maximums, so settle the side with the smaller height first: update that side's maximum, add the difference between the maximum and the current height, then move that pointer inward.

## Code (C++)

```cpp
class Solution {
public:
    int trap(vector<int>& height) {
        int l = 0, r = (int)height.size() - 1, lm = 0, rm = 0, ans = 0;
        while (l < r) {
            if (height[l] < height[r]) {
                lm = max(lm, height[l]);
                ans += lm - height[l];
                ++l;
            } else {
                rm = max(rm, height[r]);
                ans += rm - height[r];
                --r;
            }
        }
        return ans;
    }
};
```

## Complexity

- Time: O(n)
- Space: O(1)

Accepted: 326/326 test cases, 0 ms runtime (beats 100.00%), 26.18 MB memory (beats 38.05%).
Submission: https://leetcode.com/problems/trapping-rain-water/submissions/2227454470/
