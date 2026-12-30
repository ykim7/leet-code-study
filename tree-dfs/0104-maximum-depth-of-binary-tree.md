# LC 104. Maximum Depth of Binary Tree

> 🔁 **Must review:** Trace the recursive calls for `[1, null, 2]` and explain how the return values build up from `null` to the root.

## Problem Summary

Return the number of nodes on the longest path from the root to a leaf. An empty tree has depth `0`.

## Pattern

Recursive depth-first search (DFS), combining results after visiting both children.

## Why This Pattern

Each child is the root of a smaller tree. The same function can find the maximum depth of either subtree.

## Key Insight

Once both recursive calls return, take the greater of the two subtree depths and add `1` to count the current node.

## Approach

1. If the current node is `null`, return `0`.
2. Recursively find the depths of the left and right subtrees.
3. Use the ternary operator to choose the greater depth and add `1`.

For `[1, null, 2]`, both children of `2` return `0`, so `2` returns `1`. At the root, the left subtree returns `0` and the right subtree returns `1`, so the root returns `2`.

## Common Traps

- **The example array is a level-order representation.** The function receives a `TreeNode | null`, so access children through `root.left` and `root.right`.
- **Count nodes, not edges.** A leaf has depth `1` because both of its children have depth `0`, and the leaf itself adds `1`.
- **Take the greater depth, not their sum.** A root-to-leaf path continues through only one child at each node.

## Time & Space Complexity

- Time: `O(n)`, where `n` is the number of nodes, because each node is visited once.
- Extra space: `O(h)` for the recursion stack, where `h` is the tree's maximum depth. This is `O(n)` in the worst case for a tree shaped like a chain and `O(log n)` for a balanced tree.

## My TypeScript Solution

```ts
function maxDepth(root: TreeNode | null): number {    if (root === null) return 0;


    const leftDepth = maxDepth(root.left);
    const rightDepth = maxDepth(root.right);


    return leftDepth>rightDepth?leftDepth+1:rightDepth+1
};
```
