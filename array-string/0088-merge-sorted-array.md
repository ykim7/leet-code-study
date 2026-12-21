# LC 88. Merge Sorted Array

## Problem Summary

Merge the first `m` elements of `nums1` and all `n` elements of `nums2` into `nums1` in nondecreasing order. Update `nums1` in place and return nothing.

## Pattern

Two pointers, moving from right to left.

## Why This Pattern

Both arrays are sorted, so the largest unread value is at the end of one of the two ranges.

## Key Insight

Writing from the end of `nums1` uses the reserved space first and avoids overwriting unread values.

## Approach

1. Start the read indices at `m - 1` for `nums1` and `n - 1` for `nums2`. Start writing at `m + n - 1`.
2. Write the larger remaining value and move its read index left. If `nums1` runs out first, fill the remaining slots from `nums2`.
3. Once `nums2` runs out, any unread values in `nums1` are already in place.

## Common Traps

- **`concat(...)`** returns a new combined array and leaves the original unchanged. Ignoring its return value leaves the original as it was.
- **`slice(start, end)`** returns a shallow copy from `start` up to, but excluding, `end`. It leaves the original unchanged. `nums1.slice(0, m)` copies the valid part of `nums1`; `nums2` is already length `n`.
- **`pop()`** removes and returns the last element, reducing the array's length. **`delete arr[i]`** leaves a hole at index `i` without shifting elements or changing the length.
- **`splice(start, deleteCount, ...items)`** changes the original array and returns the removed elements. `arr.splice(i, 0, value)` inserts before index `i` and shifts later values right; `arr[i] = value` overwrites the existing slot.
- **`m` and `n` mark the valid ranges.** Zero can be a valid value. Swapping `m - 1` and `n - 1` can make a read go out of bounds.

## Time & Space Complexity

- Time: `O(m + n)` — the write index visits each slot once.
- Extra space: `O(1)` — only indices are stored.

## My TypeScript Solution

```ts
/**
 * Do not return anything, modify nums1 in-place instead.
 */
function merge(nums1: number[], m: number, nums2: number[], n: number): void {
    let nums1_idx = m - 1;
    let nums2_idx = n - 1;

    for (let i = m + n - 1; i >= 0; i--) {
        if (nums1_idx >= 0 && nums1[nums1_idx] >= nums2[nums2_idx]) {
            nums1[i] = nums1[nums1_idx];
            nums1_idx--;
        } else if (nums2_idx >= 0) {
            nums1[i] = nums2[nums2_idx];
            nums2_idx--;
        }
    }
}
```
