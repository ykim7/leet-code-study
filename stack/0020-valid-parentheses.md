# LC 20. Valid Parentheses

## Problem Summary

Return whether every bracket is matched with the same type of bracket and all pairs close in the correct order.

## Pattern

Stack with a right-to-left scan.

## Why This Pattern

Brackets can be nested, so each opening bracket must match the most recently seen closing bracket that has not been paired yet when scanning from right to left.

## Key Insight

Keep unmatched closing brackets on a stack. An opening bracket can only match the top of the stack; looking deeper would skip a closing bracket and break the nesting order.

## Approach

1. Map each opening bracket to its matching closing bracket and start at the last character.
2. Push each closing bracket onto the stack. For an opening bracket, return `false` if the stack is empty or the top does not match. Otherwise, pop the top.
3. After scanning the string, return `false` if `closeBracketStation[0]` is present. Otherwise, return `true`.

## Common Traps

- **`Record<string, string>`** is a TypeScript type for an object with string keys and string values. Here, it maps each opening bracket to its matching closing bracket.
- **`array[-1]` does not read the last element.** Use `array[array.length - 1]` to look at the top without removing it. `array.at(-1)` also works where `Array.prototype.at` is supported.
- **Check for leftover closing brackets.** For `s = '())'`, the opening bracket matches one `)`, but another `)` remains on the stack. Returning `true` unconditionally would miss this case.

## Time & Space Complexity

- Time: `O(n)` because each bracket is visited once and pushed or popped at most once.
- Extra space: `O(n)` because the stack can hold up to `n` closing brackets. The bracket map has three entries and takes `O(1)` space.

## My TypeScript Solution

```ts
function isValid(s: string): boolean {    /*
    case 1 - example 2:
    paired close bracket just followed by open braket
    case 2 - example 4:
    paired close bracket is the last element of the array.
    */

    let closeBracketStation: String[] = [];
    const bracketPairMap: Record<string, string> = { "(": ")", "{": "}", "[": "]",};
    let i = s.length-1;


    while (i>=0){
        if(!(s[i] in bracketPairMap)){
            closeBracketStation.push(s[i])
        }else{
            if(bracketPairMap[s[i]] == closeBracketStation[closeBracketStation.length-1]){
                closeBracketStation.pop()
            }else{
                return false
            }
        }
        i--
    }


    if (closeBracketStation[0]){
        return false
    }


    return true
};
```

## Improved TypeScript Solution

This version keeps the right-to-left scan. When an opening bracket is found, `pop()` removes and returns the closing bracket to compare. If the stack is empty, `pop()` returns `undefined`, which does not match any expected closing bracket.

The final `stack.length === 0` check states the requirement directly: no unmatched closing brackets can remain. The stack uses `string[]` because it stores primitive strings. These changes simplify the code without changing its `O(n)` time or `O(n)` extra space.

```ts
function isValid(s: string): boolean {
    const stack: string[] = [];
    const bracketPairMap: Record<string, string> = { '(': ')', '{': '}', '[': ']' };

    for (let i = s.length - 1; i >= 0; i--) {
        const bracket = s[i];

        if (bracket in bracketPairMap) {
            if (stack.pop() !== bracketPairMap[bracket]) return false;
        } else {
            stack.push(bracket);
        }
    }

    return stack.length === 0;
}
```
