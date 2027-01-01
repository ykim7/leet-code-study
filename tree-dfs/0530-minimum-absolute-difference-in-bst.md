# LC 530. Minimum Absolute Difference in BST

> 🔁 **Must review:** Trace an inorder traversal by hand, then explain why comparing adjacent values is enough and why the two passes take `O(n)` time in total.

## Problem Summary

Given a binary search tree (BST), return the smallest absolute difference between the values of any two distinct nodes.

## Pattern

Inorder depth-first search (DFS), followed by a scan of adjacent values.

## Why This Pattern

Visiting a BST in left–node–right order yields its values in sorted order, so no separate sort is needed.

## Key Insight

The smallest difference in a sorted array occurs between adjacent values. If a pair has a value between its endpoints, at least one adjacent gap within that interval is no larger than the pair's difference.

## Approach

1. Traverse the BST in inorder and append each visited value to `values`.
2. Start `minDiff` at `Infinity`. Scan from index `1` and compare each value with its predecessor.
3. Return the smallest difference found.

## Common Traps

- **Compare only adjacent values.** There are `n - 1` adjacent pairs, so a nested loop over all pairs is unnecessary.
- **Inorder gives sorted values because this is a BST.** The same traversal does not necessarily sort an arbitrary binary tree.
- **An absolute value is unnecessary here.** Each value is at least as large as the previous one, so `values[i] - values[i - 1]` is already nonnegative.

## Time & Space Complexity

- Time: `O(n)`, where `n` is the number of nodes. Inorder traversal visits each node once, and the subsequent scan makes `n - 1` comparisons.
- Extra space: `O(n)`. The array holds `n` values, and the recursion stack uses `O(h)` space for a tree of height `h`. Since `h` is at most `n`, the total is `O(n)`.

## My TypeScript Solution

```ts
function getMinimumDifference(root: TreeNode | null): number {
    if(root === null) return 0;

    const values: number[] = [];


    function inorder(node: TreeNode | null): void{
        if(node === null) return;


        inorder(node.left);
        values.push(node.val);
        inorder(node.right);
    }


    inorder(root);


    let minDiff = Infinity;


    for (let i = 1; i < values.length; i++) {
        const diff = values[i] - values[i - 1];
        minDiff = Math.min(minDiff, diff);
    }


    return minDiff;
};
```
