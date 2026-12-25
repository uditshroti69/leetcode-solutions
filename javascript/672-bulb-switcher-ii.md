# 672. Bulb Switcher II (Medium)

Daily Challenge - 25 December 2026

## Approach
Each button pressed twice cancels out, so only the parity of presses per button matters. Pressing the same button twice also lets extra presses be wasted in pairs, so the number of reachable states stops growing after a few presses.

Case analysis:
- `presses = 0`: only the starting state, so 1.
- `n = 1`: the bulb can be on or off, so 2.
- `n = 2`: 3 states with 1 press, all 4 states with 2 or more presses.
- `n >= 3`: 4 states with 1 press, 7 states with 2 presses, and the maximum 8 states with 3 or more presses (the first 3 bulbs already determine the rest, giving at most 2^3 states).

## Code (JavaScript)
```js
/**
 * @param {number} n
 * @param {number} presses
 * @return {number}
 */
var flipLights = function(n, presses) {
    if (presses === 0) return 1;
    if (n === 1) return 2;
    if (n === 2) return presses === 1 ? 3 : 4;
    if (presses === 1) return 4;
    if (presses === 2) return 7;
    return 8;
};
```

## Complexity
- Time: O(1)
- Space: O(1)

Verified locally against brute-force enumeration for small n and presses. LeetCode submission pending sign-in on 25 December 2026.
