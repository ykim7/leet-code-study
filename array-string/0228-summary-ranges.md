# LC 228. Summary Ranges

## Problem Summary

Group a sorted array of unique integers into the smallest list of ranges that covers exactly those integers. Format a single number as `"a"` and a range as `"a->b"`.

## Pattern

Array traversal: scan consecutive runs with one index.

## Why This Pattern

The numbers are already sorted, so a range can continue only if the next number is exactly one greater than the current number.

## Key Insight

Save the first number in each range, then move the index forward until the range ends. The index is now at the last number in that range.

## Approach

1. Start at index `i = 0`. At the beginning of each range, save `nums[i]` as `start`.
2. While the next element exists and is consecutive, increment `i`.
3. Read `nums[i]` as `end`. Add `"start"` if both endpoints are equal, or `"start->end"` otherwise.
4. Increment `i` once more to reach the next range.

## Common Traps

- **`while` loops** fit this scan because each range can have a different length. The outer loop starts a range; the inner loop extends it as long as the next number is consecutive.
- **Check the boundary first.** `i + 1 < nums.length` ensures that `nums[i + 1]` exists. An empty input skips the outer loop and returns `[]`.
- **The ternary operator** (`condition ? valueIfTrue : valueIfFalse`) chooses between the two output formats without duplicating the `push` call.
- **Template literals** use backticks and `${expression}` to insert values into strings. For example, `` `${start}->${end}` `` produces `"4->6"` when `start` is `4` and `end` is `6`.

## Time & Space Complexity

- Time: `O(n)`, where `n` is the length of `nums`. Both loops move the same index forward, so no element is revisited by the scan.
- Extra space: `O(1)` excluding the returned array. The output takes `O(n)` space in the worst case, when every number forms its own range.

## My TypeScript Solution

```ts
function summaryRanges(nums: number[]): string[] {
    const outputString: string[] = [];
    let i = 0;

    while (i < nums.length) {
        const start = nums[i];

        while (i + 1 < nums.length && nums[i + 1] === nums[i] + 1) {
            i++;
        }

        const end = nums[i];
        outputString.push(start === end ? `${start}` : `${start}->${end}`);
        i++;
    }

    return outputString;
}
```
