# 3842. Toggle Light Bulbs (Easy)

Daily Challenge - 26 December 2026

## Approach
Keep a Set of bulbs that are currently on. For each bulb in the input, remove it from the Set if it is already on, otherwise add it. After processing all toggles, the Set contains exactly the bulbs that remain on, so return them sorted in ascending numeric order.

## Code (JavaScript)
```js
/**
 * @param {number[]} bulbs
 * @return {number[]}
 */
var toggleLightBulbs = function(bulbs) {
    const on = new Set();
    for (const bulb of bulbs) {
        if (on.has(bulb)) {
            on.delete(bulb);
        } else {
            on.add(bulb);
        }
    }
    return [...on].sort((a, b) => a - b);
};
```

## Complexity
- Time: O(n + k log k), where n is bulbs.length and k is the number of bulbs left on, due to the final sort.
- Space: O(k) for the Set and output array.

Accepted on LeetCode on 26 December 2026: 1000/1000 testcases passed, runtime 7 ms, memory 66.26 MB. Daily streak: 3 days.
