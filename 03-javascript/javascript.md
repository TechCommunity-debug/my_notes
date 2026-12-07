# JavaScript

### What are the different data types present in javascript?

JavaScript has 8 data types.

- Seven are primitives: `string`, `number`, `bigint`, `boolean`, `undefined`, `null` and `symbol`. They're immutable and copied by value.
- The eighth is `object`, which covers arrays, functions, dates and so on. Objects are mutable and copied by reference. You check a type with typeof, with two known quirks: typeof null returns "object", and typeof of a function returns "function"."

```javascript
// ---------- Primitives (immutable, copied by value) ----------
let name = "John"; // String     → typeof "string"
let age = 25; // Number     → typeof "number"
let big = 12345678901234567890n; // BigInt → typeof "bigint"
let isAdmin = true; // Boolean    → typeof "boolean"
let x; // Undefined  → typeof "undefined"
let empty = null; // Null       → typeof "object" (known bug)
let id = Symbol("id"); // Symbol     → typeof "symbol"

// ---------- Non-primitive (mutable, copied by reference) ----------
let user = { name: "John", age: 25 }; // Object   → typeof "object"
let nums = [1, 2, 3]; // Array    → typeof "object" (use Array.isArray)
let greet = function () {}; // Function → typeof "function"

// ---------- Immutable vs mutable ----------
let s = "hi";
s[0] = "H"; // ignored, s is still "hi"
let o = { a: 1 };
o.a = 2; // works, o.a is now 2

// ---------- By value vs by reference ----------
let a = 10;
let b = a;
b = 20; // a stays 10
let o1 = { x: 1 };
let o2 = o1;
o2.x = 5; // o1.x becomes 5
```

---

<br>

### Explain Hoisting in javascript.

- Hoisting means that before code runs, JavaScript registers every declaration at the top of its scope (global and local).
- `var` variables are set to `undefined`, so reading them early gives undefined.
- `let`, `const` and `class` are hoisted but stay in the Temporal Dead Zone, so reading them early throws a `ReferenceError`.
- `Function declarations` are hoisted completely, so you can call them before they're defined, but `function expressions` and `arrow functions` can't be called early.

---

<br>

### What is the debugger statement in JavaScript?

The `debugger` statement is a breakpoint written into the code. When DevTools is open, execution pauses there so you can inspect variables and step through the code. When DevTools is closed, it has no effect. You should remove it before production.

```javascript
function calculateTotal(price, qty) {
  let total = price * qty;
  debugger; // execution pauses here if DevTools is open
  return total + 10;
}

calculateTotal(100, 2);
```

---

<br>

### Difference between “ == “ and “ === “ operators.

- `==` is **_loose equality_**. It converts the types before comparing, so 2 == "2" is true.
- `===` is **_strict equality_**. It doesn't convert, so the value and the type must both match, and 2 === "2" is false.
- Prefer `===` to avoid surprises like 0 == "" being true. The common exception is `x == null`, which checks for both null and undefined in one go.

```javascript
0 == ""; // true  ("" becomes 0)
0 == "0"; // true
"" == "0"; // false (both are strings, so no conversion)
false == "0"; // true
null == undefined; // true
null === undefined; // false
NaN == NaN; // false (NaN never equals anything, even itself)
```

---

<br>

### Difference between var and let keyword in javascript.

- `var` is `function-scoped`, can be `redeclared`, and is `hoisted` as undefined.

```javascript
var g = 1; // outside any function → global

function test() {
  var f = 2; // inside a function → only usable inside test()

  if (true) {
    var blockVar = 3; // inside a block → the block is IGNORED, so it's usable anywhere in test()
  }
  console.log(blockVar); // 3 ✅
}

test();
console.log(g); // 1 ✅
console.log(f); // ReferenceError ❌ (it's limited to the function)
```

- `let` is `block-scoped`, **_can't be redeclared in the same scope_**, and is **_hoisted but stays in the Temporal Dead Zone, so reading it before its declaration throws an error_**. That's why let in a loop gives each iteration its own copy. In modern code, use let or const and avoid var.

```javascript
let g = 1; // outside any block or function → global

function test() {
  let f = 2; // inside a function → only usable inside test()

  if (true) {
    let blockLet = 3; // inside a block → only usable inside this if block
    console.log(blockLet); // 3 ✅
    console.log(f); // 2 ✅ (the inner block can see the outer function's variable)
  }

  console.log(blockLet); // ReferenceError ❌ (the block limits it)
}

test();
console.log(g); // 1 ✅ (global, usable everywhere)
console.log(f); // ReferenceError ❌ (it's limited to the function)
```

```javascript
// ---------- var: redeclaration ALLOWED ----------
var a = 1;
var a = 2; // ✅ no error, this just replaces the old value
console.log(a); // 2

function testVar() {
  var x = 10;
  if (true) {
    var x = 20; // ✅ allowed, and it's the SAME x (var ignores the block)
  }
  console.log(x); // 20 (the outer x was overwritten)
}
testVar();

// ---------- let: redeclaration NOT allowed in the same scope ----------
let b = 1;
let b = 2; // ❌ SyntaxError: Identifier 'b' has already been declared

let c = 1;
c = 2; // ✅ reassigning is fine, only redeclaring is blocked

function testLet() {
  let y = 10;
  if (true) {
    let y = 20; // ✅ allowed, because this is a NEW y in a different block
    console.log(y); // 20
  }
  console.log(y); // 10 (the outer y is untouched)
}
testLet();
```

---

<br>
