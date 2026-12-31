# 121. Best Time to Buy and Sell Stock (Easy)

Evening C++ practice - 30 December 2026

Problem: https://leetcode.com/problems/best-time-to-buy-and-sell-stock/

## Approach

Track the lowest price seen so far. For each day, the best profit from selling that day is the price minus the lowest price before it; keep the maximum over all days in one pass.

## Code (C++)

```cpp
class Solution {
public:
    int maxProfit(vector<int>& prices) {
        int lowest = prices[0];
        int best = 0;
        for (int price : prices) {
            lowest = min(lowest, price);
            best = max(best, price - lowest);
        }
        return best;
    }
};
```

## Complexity

- Time: O(n)
- Space: O(1)

Accepted: 213/213 test cases, 1 ms runtime (beats 60.31%), 97.24 MB memory (beats 57.15%).
Submission: https://leetcode.com/problems/best-time-to-buy-and-sell-stock/submissions/2228207066/
