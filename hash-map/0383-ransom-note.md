# LC 383. Ransom Note

## Problem Summary

Return whether `ransomNote` can be built from the characters in `magazine`. Each occurrence of a character in `magazine` can be used once.

## Pattern

Hash map for character frequencies.

## Why This Pattern

Character order does not matter, but each letter must appear in `magazine` at least as many times as it appears in `ransomNote`.

## Key Insight

For each letter, subtract the number of available copies from the number of required copies. A positive count means the letter is still needed; a negative count means there are extra copies.

## Approach

1. Loop through `ransomNote` and increment each letter's count, starting from zero if it is missing.
2. Loop through `magazine` and decrement each letter's count, also starting from zero if it is missing.
3. Return `false` if any count is positive. Otherwise, return `true`.

## Common Traps

- **`for (const char of str)`** iterates over a string directly, so there is no need to call `split('')`.
- **`{ [key: string]: number }`** lets an object store a numeric count for each letter. A missing key returns `undefined` at runtime, so `ransomHashMap[char] ?? 0` starts its count at zero.
- **A letter being present is not enough.** If `ransomNote = 'aa'` and `magazine = 'ab'`, the count for `a` is `1`, so the result is `false`.
- **Negative counts are valid.** A letter that appears only in `magazine` ends up with a negative count and does not prevent us from building the note.

## Time & Space Complexity

- Time: `O(n + m)` for scanning both strings, where `n` and `m` are the lengths of `ransomNote` and `magazine`, respectively. The final loop checks at most 26 keys.
- Extra space: `O(1)` because the inputs contain only lowercase English letters, so the map holds at most 26 keys. With a variable alphabet, it uses `O(k)` space for `k` distinct characters across both strings.

## My TypeScript Solution

```ts
function canConstruct(ransomNote: string, magazine: string): boolean {
    const ransomHashMap: { [key: string]: number } = {};

    for (const char of ransomNote) {
        const count = ransomHashMap[char] ?? 0;
        ransomHashMap[char] = count + 1;
    }

    for (const char of magazine) {
        const count = ransomHashMap[char] ?? 0;
        ransomHashMap[char] = count - 1;
    }

    for (const char in ransomHashMap) {
        if (ransomHashMap[char] > 0) return false;
    }

    return true;
}
```
