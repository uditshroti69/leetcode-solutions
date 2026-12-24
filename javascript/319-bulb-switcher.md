# 319. Bulb Switcher (Medium)

Daily Challenge - 24 December 2026

## Approach
A bulb ends up on only if it is toggled an odd number of times. Bulb `i` is toggled once for each divisor of `i`, and only perfect squares have an odd number of divisors. So the answer is the count of perfect squares up to `n`, which is `floor(sqrt(n))`.

## Code (JavaScript)
```js
var bulbSwitch = function(n) {
    return Math.floor(Math.sqrt(n));
};
```

## Complexity
- Time: O(1)
- Space: O(1)

Accepted: 35/35 test cases, 0 ms runtime (beats 100%).
