# 3964. Minimum Lights to Illuminate a Road (Medium)

Problem: https://leetcode.com/problems/minimum-lights-to-illuminate-a-road/

## Approach
Mark existing coverage with a difference array, then sweep left to right greedily placing each new bulb (radius 1) as far right as possible - centered at i+1 - whenever position i is still dark.

## Code (JavaScript)
```js
/**
 * @param {number[]} lights
 * @return {number}
 */
var minLights = function(lights) {
    const n = lights.length;
    const diff = new Array(n + 1).fill(0);

    for (let i = 0; i < n; i++) {
        if (lights[i] > 0) {
            const left = Math.max(0, i - lights[i]);
            const right = Math.min(n - 1, i + lights[i]);
            diff[left]++;
            diff[right + 1]--;
        }
    }

    let existing = 0;
    let addedCoverUntil = -1;
    let answer = 0;

    for (let i = 0; i < n; i++) {
        existing += diff[i];
        if (existing === 0 && i > addedCoverUntil) {
            answer++;
            addedCoverUntil = Math.min(n - 1, i + 2);
        }
    }

    return answer;
};
```

## Complexity
- Time: O(n) - two linear passes
- Space: O(n) - the difference array
