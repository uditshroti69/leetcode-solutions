# 278. First Bad Version (Easy)

Daily Challenge - 1 January 2027

## Approach
Binary search over versions 1..n, keeping the first bad version inside [left, right]. If mid is bad, move right to mid; otherwise move left past mid, so left ends as the first bad version.

## Code (JavaScript)
```js
var solution = function(isBadVersion) {
    return function(n) {
        let left = 1;
        let right = n;
        while (left < right) {
            const mid = left + Math.floor((right - left) / 2);
            if (isBadVersion(mid)) {
                right = mid;
            } else {
                left = mid + 1;
            }
        }
        return left;
    };
};
```

## Complexity
- Time: O(log n)
- Space: O(1)

Accepted on LeetCode on 1 January 2027: 24/24 testcases, 43 ms, 55.81 MB.
