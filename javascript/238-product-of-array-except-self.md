# 238. Product of Array Except Self (Medium)

Problem: https://leetcode.com/problems/product-of-array-except-self/

## Approach
For each index, the answer is the product of everything on its left times the product of everything on its right. No division needed.

First pass, left to right: store the prefix product (product of all elements before the current index) directly in the answer array. Second pass, right to left: keep a running suffix product (product of all elements after the current index) and multiply it into the answer. The suffix is a single variable, so no extra array is needed.

Example: nums = [1, 2, 3, 4]
- After prefix pass: answer = [1, 1, 2, 6]
- Suffix pass multiplies in [24, 12, 4, 1] from the right
- Result: [24, 12, 8, 6]

## Code (JavaScript)
```js
var productExceptSelf = function(nums) {
    const n = nums.length;
    const answer = new Array(n);

    let prefix = 1;
    for (let i = 0; i < n; i++) {
        answer[i] = prefix;
        prefix *= nums[i];
    }

    let suffix = 1;
    for (let i = n - 1; i >= 0; i--) {
        answer[i] *= suffix;
        suffix *= nums[i];
    }

    return answer;
};
```

## Complexity
- Time: O(n) - two linear passes
- Space: O(1) extra - the output array does not count as extra space
