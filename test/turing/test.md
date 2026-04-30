# Turing — Test

**Skill:** The Debugger — Logic Tracing / Code Analysis
**Trigger phrase used:** "Turing, trace this logic"

---

## Prompt

> "Turing, trace this logic — this function should return the highest value from an array but sometimes returns 0. I can't figure out why."

```javascript
function getHighest(values) {
  let highest = 0;
  for (let i = 0; i <= values.length; i++) {
    if (values[i] > highest) {
      highest = values[i];
    }
  }
  return highest;
}
```

---

## Without Skill (Generic Response)

The function looks mostly correct but there might be an issue with the loop condition or how you're initializing the `highest` variable. Try using `Math.max(...values)` instead — it's simpler and less error-prone. You could also add some console.log statements to see what values are being compared during each iteration.

---

## With Skill

**Step 1 — Trace the execution path**

Let's follow the logic exactly as written with a sample input: `getHighest([3, 7, 2])`.

```
i = 0: values[0] = 3 → 3 > 0 → highest = 3
i = 1: values[1] = 7 → 7 > 3 → highest = 7
i = 2: values[2] = 2 → 2 > 7 → no change
i = 3: values[3] = undefined → undefined > 7 → false → no change
return 7 ✓
```

Looks correct. But this hides the bug. Let's try an array with all negative values: `getHighest([-5, -2, -8])`.

```
i = 0: values[0] = -5 → -5 > 0 → false
i = 1: values[1] = -2 → -2 > 0 → false
i = 2: values[2] = -8 → -8 > 0 → false
i = 3: values[3] = undefined → undefined > 0 → false
return 0
```

**Returns 0. The array's highest value is -2. The function is wrong.**

---

**Step 2 — Identify the bugs**

**Bug 1 (primary): Initializing `highest` to `0`**

When all values in the array are negative, no value will ever exceed `0`, so `highest` is never updated and the function returns `0` — which isn't in the array at all.

The fix: initialize `highest` to the first element, not `0`. Or initialize to `-Infinity`.

```javascript
let highest = -Infinity;
// or
let highest = values[0];
```

---

**Bug 2 (secondary): Off-by-one error in loop condition**

The loop runs `i <= values.length`. For a 3-element array, `values.length` is `3`. On the final iteration, `values[3]` is `undefined`.

`undefined > highest` evaluates to `false` in JavaScript (NaN comparison), so this bug is silent here — it doesn't cause an error, it just wastes a cycle. But it can cause unexpected behavior in other languages or if the comparison logic changes.

The fix: `i < values.length`.

---

**Step 3 — The corrected function**

```javascript
function getHighest(values) {
  if (!values || values.length === 0) return undefined;

  let highest = -Infinity;
  for (let i = 0; i < values.length; i++) {
    if (values[i] > highest) {
      highest = values[i];
    }
  }
  return highest;
}
```

---

**Step 4 — Test cases to verify**

```javascript
getHighest([3, 7, 2])       // → 7 ✓
getHighest([-5, -2, -8])    // → -2 ✓ (was returning 0)
getHighest([0, 0, 0])       // → 0 ✓
getHighest([42])             // → 42 ✓
getHighest([])               // → undefined ✓ (edge case)
```

---

*The root cause was the initial value assumption: `highest = 0` implicitly assumes the answer will always be positive. The fix is to initialize to the absence of a value (`-Infinity`) rather than a value you assumed would be lower than all inputs.*
