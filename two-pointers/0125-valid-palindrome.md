# LC 125. Valid Palindrome

## Problem Summary

Return whether the string reads the same forward and backward after ignoring case and removing non-alphanumeric characters.

## Pattern

Two pointers with mirrored indices.

## Why This Pattern

Every character in the filtered array has a matching position counted from the other end.

## Key Insight

For a filtered array of length `k`, the mirror of index `i` is `k - 1 - i`. Each pair only needs to be compared once.

## Approach

1. Split the string into an array, then keep only letters and digits and convert them to lowercase.
2. Compare each character in the first half with its mirror. Return `false` on the first mismatch; otherwise return `true`.

## Common Traps

- **`s.split('')`** turns an ASCII string into an array of characters: `'Ab1'.split('')` returns `['A', 'b', '1']`.
- **`/[a-zA-Z0-9]/.test(ch)`** returns `true` when `ch` contains an ASCII letter or digit. A space or punctuation mark by itself returns `false`.
- **`ch.toLowerCase()`** returns the lowercase string and leaves the original unchanged. Digits stay the same.
- **An empty filtered array is valid.** An input like `' '` becomes `[]` after filtering. There are no pairs to compare, so the result is `true`.

## Time & Space Complexity

- Time: `O(n)` for splitting, filtering, and comparing, where `n` is the length of the input string.
- Extra space: `O(n)` for the original and filtered character arrays.

## My TypeScript Solution

```ts
function isPalindrome(s: string): boolean {
    let originalString: string[] = s.split('');
    let filteredString: string[] = [];

    for (let i = 0; i < s.length; i++) {
        if (/[a-zA-Z0-9]/.test(originalString[i])) {
            filteredString.push(originalString[i].toLowerCase());
        }
    }

    for (let i = 0; i < filteredString.length / 2; i++) {
        if (filteredString[i] != filteredString[filteredString.length - 1 - i]) return false;
    }

    return true;
}
```
