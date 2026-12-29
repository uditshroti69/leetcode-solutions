# 3530. Maximum Profit from Valid Topological Order in DAG (Hard)

Problem: https://leetcode.com/problems/maximum-profit-from-valid-topological-order-in-dag/

## Approach
DP over subsets: dp[mask] is the best profit for placing exactly the nodes in mask first. The next position is popcount(mask) + 1. A node can be placed next only when all its prerequisites are already in mask, adding score[node] * position. Iterate masks in increasing order and relax transitions to mask with that node added; the answer is dp[full mask].

## Code (JavaScript)
```js
/**
 * @param {number} n
 * @param {number[][]} edges
 * @param {number[]} score
 * @return {number}
 */
var maxProfit = function(n, edges, score) {
    const prereq = new Int32Array(n);
    for (const [u, v] of edges) {
        prereq[v] |= 1 << u;
    }
    const size = 1 << n;
    const dp = new Int32Array(size).fill(-1);
    dp[0] = 0;
    const pop = new Uint8Array(65536);
    for (let i = 1; i < 65536; i++) {
        pop[i] = pop[i >> 1] + (i & 1);
    }
    const full = size - 1;
    for (let mask = 0; mask < size; mask++) {
        const cur = dp[mask];
        if (cur < 0) continue;
        const pos = pop[mask & 65535] + pop[mask >>> 16] + 1;
        let rem = full ^ mask;
        while (rem !== 0) {
            const bit = rem & -rem;
            const i = 31 - Math.clz32(bit);
            if ((prereq[i] & ~mask) === 0) {
                const next = mask | bit;
                const val = cur + score[i] * pos;
                if (val > dp[next]) dp[next] = val;
            }
            rem ^= bit;
        }
    }
    return dp[full];
};
```

## Complexity
- Time: O(n * 2^n) - each mask tries each remaining node
- Space: O(2^n) - the dp array over subsets
