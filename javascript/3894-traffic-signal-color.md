# 3894. Traffic Signal Color (Easy)

Problem: https://leetcode.com/problems/traffic-signal-color/

## Approach
Check the timer value against each signal range in order: 0 means Green, exactly 30 means Orange, and anything above 30 up to 90 means Red. Any other value falls through to Invalid.

## Code (JavaScript)
```js
var trafficSignal = function(timer) {
    if (timer === 0) return "Green";
    if (timer === 30) return "Orange";
    if (timer > 30 && timer <= 90) return "Red";
    return "Invalid";
};
```

## Complexity
- Time: O(1) - a fixed number of comparisons
- Space: O(1) - no extra data structures
