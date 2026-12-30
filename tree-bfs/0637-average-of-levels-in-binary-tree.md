# LC 637. Average of Levels in Binary Tree

> 🔁 **Must review:** Trace how `level` and `nextLevel` change for `[3, 9, 20, null, null, 15, 7]`.

## Problem Summary

Return the average node value at each depth of a binary tree, starting at the root level.

## Pattern

Breadth-first search (BFS) using one array for the current level and another for the next level.

## Why This Pattern

The average depends on all nodes at the same depth. Level-order traversal processes those nodes together before moving down the tree.

## Key Insight

Keep the current level separate from its children. This lets you compute one average while collecting the nodes needed for the next average.

## Approach

1. Return `[]` if the root is `null`. Otherwise, start with `level = [root]`.
2. Record the size of the current level, reset the sum, and create an empty `nextLevel` array.
3. Add each current node's value to the sum and collect its non-null children in `nextLevel`.
4. Append `sum / count` to the result and replace `level` with `nextLevel`. Stop when `level` is empty.

For `[3, 9, 20, null, null, 15, 7]`, the levels are `[3]`, `[9, 20]`, and `[15, 7]`, so the result is `[3, 14.5, 11]`.

## Common Traps

- **Reset the sum at each level.** Carrying a previous level's sum forward gives the wrong average.
- **Divide by the size of the current level.** `nextLevel.length` counts children at the next depth.
- **Skip `null` children.** Missing children do not contribute to the sum or the node count.

## Time & Space Complexity

- Time: `O(n)`, where `n` is the number of nodes. Each node is processed once.
- Extra space: `O(w)` excluding the result, where `w` is the maximum number of nodes on any level. The two arrays hold at most two adjacent levels at once. This is `O(n)` in the worst case.
- Output space: `O(h)`, where `h` is the number of levels, because the result stores one average per level.

## My TypeScript Solution

```ts
function averageOfLevels(root: TreeNode | null): number[] {
    if(root == null) return [];


    let level: TreeNode[] = [root];
    let averages: number[] = [];

    while(level.length>0){
        const count = level.length;
        let sum = 0;
        const nextLevel: TreeNode[] = [];


        for (const node of level){
            sum += node.val;
            if(node.left !== null ) nextLevel.push(node.left);
            if(node.right !== null ) nextLevel.push(node.right);
        }


        averages.push(sum/count);
        level = nextLevel;


    }
    return averages;
};
```
