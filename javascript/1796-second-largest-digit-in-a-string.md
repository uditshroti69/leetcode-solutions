# 1796. Second Largest Digit in a String (Easy)

Daily Challenge - 2 January 2027

## Approach
Scan the string once, ignoring non-digit characters. Track the largest digit seen and the second largest distinct digit: when a digit beats the largest, the old largest becomes second; when it sits strictly between them, it becomes the new second. Return the second largest, or -1 if there is none.

## Code (JavaScript)
```js
/**
 * @param {string} s
 * @return {number}
 */
var secondHighest = function(s) {
    let largest = -1;
    let secondLargest = -1;

    for (const ch of s) {
        if (ch < '0' || ch > '9') continue;
        const digit = ch.charCodeAt(0) - 48;

        if (digit > largest) {
            secondLargest = largest;
            largest = digit;
        } else if (digit < largest && digit > secondLargest) {
            secondLargest = digit;
        }
    }

    return secondLargest;
};
```

## Complexity
- Time: O(n)
- Space: O(1)

Accepted on LeetCode on 2 January 2027: 301/301 testcases, 3 ms, 63.42 MB.
