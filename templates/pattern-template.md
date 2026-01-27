# Pattern Name

## When to Use

- What kind of problems this pattern is suitable for
- Typical problem descriptions or constraints

## Pattern Recognition Clues

- Signals in the problem statement
- Keywords or conditions that hint at this pattern

## Core Idea

- The fundamental concept of this pattern
- Any invariant that must be maintained

## Typical Structure (JavaScript)

```js
// Example skeleton (adjust as needed)
let left = 0;

for (let right = 0; right < arr.length; right++) {
  // expand window / move pointer

  while (/* condition breaks */) {
    // shrink window / adjust state
    left++;
  }

  // update result
}
```
