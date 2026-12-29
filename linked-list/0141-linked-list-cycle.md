# LC 141. Linked List Cycle

## Problem Summary

Given the `head` of a singly linked list, return whether following `next` leads back to a node already visited. LeetCode uses `pos` to describe where the tail connects in the examples; the function receives only `head`.

## Pattern

Linked list traversal with a set of visited nodes.

## Why This Pattern

Each node points to just one next node. If the traversal reaches the same node twice, it will follow the same path again and never reach `null`.

## Key Insight

Store the nodes themselves in a `Set<ListNode>`. Two nodes with the same `val` can still be different objects.

### Set Quick Reference

- `new Set<ListNode>()` creates an empty set of nodes. Adding the same node twice does not create a duplicate.
- `set.has(node)` checks whether that exact node is already stored; `set.add(node)` records it. These operations are typically `O(1)` on average.

## Approach

1. Start at `head` and keep track of the current node.
2. If the current node is already in the set, return `true`. Otherwise, add it to the set and advance to `current.next`.
3. If the traversal reaches `null`, return `false`.

## Common Traps

- **Array lookup can make the traversal `O(n²)`.** The first approach used `includes()` on an array of visited nodes. On a list with no cycle, it can scan `0 + 1 + ... + (n - 1)` previous entries in total. A `Set` avoids rescanning the visited nodes on each step.
- **Advance with `current.next`.** Using `head.next` every time sends the traversal back to the second node, which can produce a false cycle.
- **Check before adding.** Adding a node first would make `has()` return `true` even on its first visit.

## Time & Space Complexity

- Time: `O(n)` on average, where `n` is the number of distinct nodes reachable from `head`. Each step uses a set lookup and adds at most one node.
- Extra space: `O(n)` because the set can store every reachable node.

## My TypeScript Solution

```ts
function hasCycle(head: ListNode | null): boolean {
    let prevNode = new Set<ListNode>();
    let current = head
    while(current != null){
        if(prevNode.has(current)) return true
        prevNode.add(current)
        current = current.next
    }
    return false;

};


/*
Time Complexity : O(n)
Space Complexity : O(n)
 */
```
