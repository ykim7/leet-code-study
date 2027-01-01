# LC 108. Convert Sorted Array to Binary Search Tree

> 🔁 **Must review:** Trace the midpoint and the two slices for `[-10, -3, 0, 5, 9]`. Explain why the slices take `O(n log n)` time overall but only `O(n)` extra space at any one time.

## Problem Summary

Convert a sorted array of unique integers into a height-balanced binary search tree (BST).

## Pattern

Recursive tree construction using divide and conquer.

## Why This Pattern

The middle value divides the sorted array into two nearly equal halves. Smaller values belong in the left subtree, and larger values belong in the right subtree.

## Key Insight

Choose the middle value as the root of each subarray. Repeating that split at every recursive call keeps the subtrees balanced.

## Approach

1. Return `null` if the array is empty.
2. Find the middle index and create a `TreeNode` from that value.
3. Build the left subtree from `nums.slice(0, mid)` and the right subtree from `nums.slice(mid + 1)`.
4. Attach both subtrees and return the node.

## Common Traps

- **Exclude the midpoint from both slices.** `slice(0, mid)` stops before `mid`, and `slice(mid + 1)` starts after it. The midpoint has already become a node.
- **Account for `slice()` copying.** Creating one node per value is `O(n)` work, but slicing copies elements at every recursion level.
- **Either middle element works for an even-length array.** `Math.floor(nums.length / 2)` selects the second of the two middle elements.

## Time & Space Complexity

- Time: `O(n log n)`, where `n` is the array length. The slices at each recursion level copy a total of at most `n` elements. Multiply the `O(n)` work per level by `O(log n)` levels to get `O(n log n)`.
- Extra space: `O(n)` excluding the returned tree. The active subarrays shrink by about half along one recursive path, so their sizes add up to `O(n)`. The call stack uses `O(log n)` space.
- Output space: `O(n)` for the `n` tree nodes.

## My TypeScript Solution

```ts
function sortedArrayToBST(nums: number[]): TreeNode | null {
    if (nums.length === 0) return null;


    const mid = Math.floor(nums.length / 2);
    const node = new TreeNode(nums[mid]);


    node.left = sortedArrayToBST(nums.slice(0, mid));
    node.right = sortedArrayToBST(nums.slice(mid + 1));


    return node;
};
```
