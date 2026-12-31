# 1791. Find Center of Star Graph (Easy)

Daily Challenge - 31 December 2026

## Approach
In a star graph the center appears in every edge, so it must be the common node shared by the first two edges. Compare the first edge's endpoints against the second edge and return the shared one.

## Code (JavaScript)
```js
/**
 * @param {number[][]} edges
 * @return {number}
 */
var findCenter = function(edges) {
    const [a, b] = edges[0];
    const [c, d] = edges[1];
    return (a === c || a === d) ? a : b;
};
```

## Complexity
- Time: O(1)
- Space: O(1)

Accepted on LeetCode on 31 December 2026: 61/61 testcases, 0 ms, 74.87 MB.
