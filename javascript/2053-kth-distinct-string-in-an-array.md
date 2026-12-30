# 2053. Kth Distinct String in an Array (Easy)

Daily Challenge - 30 December 2026

## Approach
Count how many times each string appears using a Map. Then scan the array again in original order, decrementing k for each string whose count is exactly 1, and return the string when k reaches 0. If fewer than k distinct strings exist, return an empty string.

## Code (JavaScript)
```js
/**
 * @param {string[]} arr
 * @param {number} k
 * @return {string}
 */
var kthDistinct = function(arr, k) {
    const counts = new Map();

    for (const value of arr) {
        counts.set(value, (counts.get(value) || 0) + 1);
    }

    for (const value of arr) {
        if (counts.get(value) === 1) {
            k--;
            if (k === 0) {
                return value;
            }
        }
    }

    return "";
};
```

## Complexity
- Time: O(n)
- Space: O(n)

Accepted on LeetCode on 30 December 2026: 66/66 testcases, 4 ms, 59.00 MB.
