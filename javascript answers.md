# JavaScript: Interview Answers (Basic to Advanced)

Each topic has a short explanation, code, and **tricky questions with answers** at the end. Outputs assume a modern browser or Node 20+ unless stated otherwise.

---

## Contents

**Basics**
1. var, let, const, hoisting and the TDZ
2. Data types, == vs ===, coercion, truthy and falsy
3. Scope, arrow functions vs regular functions
4. The rules for `this`
5. Spread, rest, destructuring, array methods
6. Shallow vs deep copy

**Intermediate**
7. Closures
8. Prototypes and classes
9. call, apply, bind
10. Event loop
11. Promises
12. Higher-order functions, currying, debounce vs throttle, memoization
13. DOM events
14. ES modules vs CommonJS, generators, iterators, Symbol, WeakMap/WeakSet
15. Object.freeze vs seal, getters and setters, `?.` and `??`

**Advanced**
16. Polyfills: call, apply, bind, map, filter, reduce, Promise.all/allSettled/race/any, a basic Promise
17. Write from scratch: debounce, throttle, deep clone, deep equal, flatten, curry, compose/pipe, event emitter, LRU cache, retry with backoff, promise pool
18. Memory leaks and garbage collection
19. Proxy and Reflect
20. The browser: rendering, reflow vs repaint, Web Workers, storage
21. Web security: CORS, XSS, CSRF, CSP
22. Performance: lazy loading, tree shaking, Core Web Vitals
23. Mixed bag of tricky output questions

---

# BASICS

## 1. var, let, const, hoisting and the TDZ

### The differences

| | `var` | `let` | `const` |
|---|---|---|---|
| Scope | Function | Block `{ }` | Block `{ }` |
| Hoisted? | Yes, initialised to `undefined` | Yes, but **not initialised** (TDZ) | Yes, but **not initialised** (TDZ) |
| Redeclare in same scope | Allowed | SyntaxError | SyntaxError |
| Reassign | Allowed | Allowed | Not allowed (TypeError) |
| Must be initialised | No | No | Yes |
| Creates `window` property at top level | Yes (in classic scripts) | No | No |

### Hoisting
Before running code, the engine sets up every declaration in a scope. That is "hoisting". The declarations don't move; their names are just known from the start of the scope.

- `var`: the name exists and is `undefined` until the assignment line runs.
- `let`/`const`/`class`: the name exists but is **uninitialised**. Touching it before the declaration line throws `ReferenceError`. That stretch of code is the **temporal dead zone (TDZ)**.
- **Function declarations** are hoisted *with their body*, so you can call them before they appear.
- **Function expressions** (`var f = function(){}`, `const f = () => {}`) follow the rules of the variable they are assigned to.

```js
console.log(a); // undefined
var a = 1;

console.log(b); // ReferenceError: Cannot access 'b' before initialization
let b = 2;

hello();        // "hi": function declarations are fully hoisted
function hello() { console.log('hi'); }

greet();        // TypeError: greet is not a function (greet is undefined here)
var greet = function () {};
```

### `const` means the *binding* can't change, not the value
```js
const user = { name: 'A' };
user.name = 'B';   // fine, the object is mutable
user = {};         // TypeError: Assignment to constant variable.
```
To make the value immutable, use `Object.freeze` (see section 15).

### Why the TDZ exists
It catches bugs where you use a variable before it's set, and it makes `const` meaningful: a `const` can never be seen holding `undefined` before its real value.

### Tricky questions

**Q1. What prints?**
```js
var x = 1;
function f() {
  console.log(x);
  var x = 2;
}
f();
```
**`undefined`.** The local `var x` is hoisted to the top of `f` and shadows the outer `x`. At the `console.log` line it is still `undefined`.

**Q2. What prints?**
```js
let x = 1;
{
  console.log(x);
  let x = 2;
}
```
**ReferenceError.** The inner `let x` is hoisted to the top of the block, so the block's `x` is in the TDZ. It does not fall back to the outer `x`.

**Q3. `typeof` and the TDZ**
```js
console.log(typeof notDeclaredAnywhere); // "undefined": safe for undeclared names
console.log(typeof y);                    // ReferenceError: y is in the TDZ
let y = 1;
```

**Q4. Function vs var with the same name**
```js
console.log(typeof foo); // "function"
var foo = 1;
function foo() {}
console.log(typeof foo); // "number"
```
Function declarations are hoisted first. `var foo` without a value doesn't overwrite it. Then the line `foo = 1` runs.

**Q5. A classic**
```js
var a = 1;
function b() {
  a = 10;
  return;
  function a() {}
}
b();
console.log(a); // 1
```
`function a(){}` is hoisted inside `b`, creating a **local** `a`. So `a = 10` changes the local one, and the global stays `1`.

**Q6. `let` in a `switch`**
```js
switch (1) {
  case 1: let msg = 'one'; break;
  case 2: let msg = 'two'; break; // SyntaxError: msg already declared
}
```
The whole `switch` is one block. Wrap each `case` body in `{ }`.

---

## 2. Data types, == vs ===, coercion, truthy and falsy

### Types
- **7 primitive types:** `string`, `number`, `bigint`, `boolean`, `undefined`, `null`, `symbol`. Primitives are immutable and compared by value.
- **Object:** everything else (plain objects, arrays, functions, dates, maps). Compared by **reference**.

`typeof` results to remember:
```js
typeof null          // "object"  (a historic bug, never fixed)
typeof undefined     // "undefined"
typeof NaN           // "number"
typeof []            // "object"   → use Array.isArray([])
typeof function(){}  // "function"
typeof class {}      // "function"
typeof 10n           // "bigint"
typeof Symbol()      // "symbol"
```

### `===` vs `==`
- `===` (strict): no conversion. Different types means `false`.
- `==` (loose): converts types first, by these rules:
  1. Same type: behaves like `===`.
  2. `null == undefined` is `true`, and **neither equals anything else** (`null == 0` is `false`).
  3. Number vs string: the string becomes a number.
  4. Boolean vs anything: the boolean becomes a number (`true` → 1, `false` → 0).
  5. Object vs primitive: the object becomes a primitive (`valueOf()`, then `toString()`).
- `NaN` is not equal to anything, including itself.
- `Object.is(a, b)` is like `===` except `Object.is(NaN, NaN)` is `true` and `Object.is(0, -0)` is `false`.

**Rule of thumb:** always use `===`. The one accepted use of `==` is `x == null`, which checks for both `null` and `undefined`.

### Coercion
- `+` with any string operand **concatenates**; otherwise it adds numbers.
- `-`, `*`, `/`, `%` always convert to numbers.
- Unary `+x` converts to a number.
- An object becomes a primitive through `Symbol.toPrimitive`, then `valueOf`, then `toString`. Arrays become strings: `[1,2]` → `"1,2"`, `[]` → `""`. Plain objects become `"[object Object]"`.

### Falsy values (memorise all 8)
`false`, `0`, `-0`, `0n`, `""`, `null`, `undefined`, `NaN`.
Everything else is truthy, including `"0"`, `"false"`, `" "`, `[]`, `{}` and `function(){}`.

### Tricky questions

```js
"5" + 3          // "53"
"5" - 3          // 2
"5" * "2"        // 10
true + 1         // 2
null + 1         // 1     (null → 0)
undefined + 1    // NaN   (undefined → NaN)
[] + []          // ""
[] + {}          // "[object Object]"
[1, 2] + [3]     // "1,23"
+""              // 0
+" "             // 0
+"12px"          // NaN   (parseInt("12px") is 12)
1 + "1" - 1      // 10    ("11" - 1)
[] + null + 1    // "null1"
"b" + "a" + +"a" + "a"   // "baNaNa"
```

```js
[] == false      // true:  [] → "" → 0, false → 0
[] == ![]        // true:  ![] is false → 0; [] → "" → 0
[0] == false     // true
"" == 0          // true
null == 0        // false: null only equals undefined
null >= 0        // true:  relational operators DO convert null to 0
undefined == 0   // false
NaN == NaN       // false
[1,2,3] == "1,2,3" // true
```

```js
1 < 2 < 3        // true:  (1<2) → true → 1, and 1 < 3
3 > 2 > 1        // false: (3>2) → true → 1, and 1 > 1 is false
0.1 + 0.2 === 0.3  // false: floating point gives 0.30000000000000004
Math.abs(0.1 + 0.2 - 0.3) < Number.EPSILON // true: the safe comparison
typeof typeof 1  // "string"
```

**Q. `isNaN` vs `Number.isNaN`?**
`isNaN("abc")` is `true` because it converts first. `Number.isNaN("abc")` is `false` because it doesn't convert. Use `Number.isNaN`.

**Q. Why does `{} + []` give `0` in the console?**
At the start of a line, `{}` is read as an empty **block**, leaving `+[]`, which is `0`. Inside an expression, as in `console.log({} + [])`, you get `"[object Object]"`.

**Q. `Number.MAX_SAFE_INTEGER + 2`?**
Integers above 2^53 − 1 lose precision: `9007199254740993` prints as `9007199254740992`. Use `BigInt` for large integers, such as ids from a database.

**Q. How do you check an object's exact type?**
`Object.prototype.toString.call(x)` gives `"[object Array]"`, `"[object Date]"`, `"[object Null]"` and so on.

---

## 3. Scope, arrow functions vs regular functions

### Scope
- **Global scope:** visible everywhere.
- **Module scope:** top-level names in an ES module are private to that file.
- **Function scope:** `var` and parameters.
- **Block scope:** `let`, `const`, `class` inside `{ }`.
- **Lexical scoping:** a function's visible variables depend on **where it is written**, not where it is called. If a name isn't found locally, the engine looks outward (the **scope chain**) up to the global scope.
- **Shadowing:** an inner variable with the same name hides the outer one.

### Arrow functions vs regular functions

| | Regular function | Arrow function |
|---|---|---|
| `this` | Depends on how it's called | Taken from the surrounding scope (lexical); `call`/`bind` can't change it |
| `arguments` | Has its own | None (sees the outer function's) |
| Can use `new` | Yes (has `prototype`) | No: TypeError |
| `super`, `new.target` | Own | From the surrounding scope |
| Generator (`function*`) | Possible | Not possible |
| Syntax | `function f() {}` | `x => x * 2`, implicit return |
| Hoisting | Declarations fully hoisted | Follows `const`/`let` |

**When to use each**
- **Arrows:** callbacks (`map`, `setTimeout`, promise chains) and inside methods when you want the method's `this`.
- **Regular functions or method shorthand:** object methods that use `this`, constructors, prototype methods.

```js
const counter = {
  count: 0,
  start() {
    setInterval(() => {
      this.count++;            // the arrow keeps start()'s `this` → counter
    }, 1000);
  }
};
```

### Tricky questions

**Q1. What does `obj.arrow()` return?**
```js
const obj = {
  name: 'A',
  regular() { return this.name; },
  arrow: () => this.name,
};
obj.regular(); // "A"
obj.arrow();   // NOT "A"
```
The arrow takes `this` from where the object literal sits (module or global), not from `obj`. The result depends on where the code runs:
- an ES module: TypeError, because top-level `this` is `undefined`
- CommonJS: `undefined`
- a classic browser script: `window.name`, usually `""`

**Q2. Accidental globals**
```js
(function () {
  var a = b = 5;
})();
console.log(typeof a); // "undefined"
console.log(typeof b); // "number": b was never declared, so it became a global
```
`var a = b = 5` means `b = 5; var a = b;`. In strict mode, `b = 5` throws ReferenceError.

**Q3. `arguments` inside an arrow**
```js
function outer() {
  const inner = () => arguments[0];
  return inner('ignored');
}
outer('outer-arg'); // "outer-arg"
```

**Q4. Can you use `new` with an arrow?**
No. `new (() => {})` throws `TypeError: ... is not a constructor`.

**Q5. Why use an arrow class field as a React handler?**
`handleClick = () => {...}` keeps `this` bound to the instance, so passing `this.handleClick` as a callback doesn't lose `this`.

---

## 4. The rules for `this`

`this` is set **at call time**, by **how** the function is called. There are four rules, plus arrows. In order of priority:

1. **`new` binding:** `new Foo()` makes `this` the newly created object.
2. **Explicit binding:** `fn.call(obj)`, `fn.apply(obj)`, `fn.bind(obj)` make `this` be `obj`.
3. **Implicit binding:** `obj.fn()` makes `this` be `obj` (the object before the dot).
4. **Default binding:** a plain `fn()` makes `this` be `undefined` in strict mode (modules and classes are always strict), or `globalThis` in sloppy mode.
5. **Arrow functions** ignore all of the above and use the surrounding scope's `this`.

Notes:
- `bind` is permanent: `fn.bind(a).bind(b)` keeps `a`.
- `new` beats `bind`: `new (fn.bind(obj))()` still creates a new object.
- In DOM listeners added with a regular function, `this` is the element (`event.currentTarget`).

### Losing `this`
The most common bug:
```js
const user = {
  name: 'Kunal',
  greet() { console.log(this.name); }
};

user.greet();              // "Kunal"
const g = user.greet;
g();                       // undefined in sloppy mode, or TypeError in strict mode / classes
setTimeout(user.greet, 0); // same problem: the method is passed without its object

// Fixes:
setTimeout(() => user.greet(), 0);
setTimeout(user.greet.bind(user), 0);
```

### Tricky questions

**Q1.**
```js
const obj = {
  name: 'outer',
  inner: { name: 'inner', getName() { return this.name; } }
};
obj.inner.getName(); // "inner": only the object right before the dot counts
```

**Q2.**
```js
const o = {
  name: 'o',
  regular() { return function () { return this; }; },
  arrow()   { return () => this; },
};
o.regular()(); // undefined (strict) or globalThis (sloppy): a plain call
o.arrow()();   // o: the arrow keeps arrow()'s `this`
```

**Q3. Calling a constructor without `new`**
```js
function Person(name) { this.name = name; }
const p = Person('x'); // p is undefined; in sloppy mode globalThis.name is now 'x'
                       // in strict mode: TypeError (this is undefined)
```
Classes protect you: calling `Person()` on a class throws "Class constructor cannot be invoked without 'new'".

**Q4. Double bind**
```js
function show() { return this.v; }
show.bind({ v: 1 }).bind({ v: 2 })(); // 1
```

**Q5. `call` on an arrow**
```js
const f = () => this;
f.call({ a: 1 }); // not { a: 1 }: arrows ignore call/apply/bind
```

**Q6. A method used as a callback in a class**
```js
class Timer {
  seconds = 0;
  tick() { this.seconds++; }
  start() { setInterval(this.tick, 1000); } // TypeError: cannot read 'seconds' of undefined
}
// Fix: setInterval(() => this.tick(), 1000), or tick = () => { this.seconds++ }
```

---

## 5. Spread, rest, destructuring, array methods

### Spread `...` expands
```js
const a = [1, 2];
const b = [...a, 3];                    // [1, 2, 3] (a shallow copy)
const merged = { ...defaults, ...user }; // later keys win
Math.max(...a);                         // spread into arguments
const chars = [..."hi"];                // ["h", "i"]: works on any iterable
```
- Object spread copies **own enumerable** properties only, and is **shallow**.
- It reads getters and copies the **values**, not the getter functions.

### Rest `...` collects
```js
function sum(...nums) { return nums.reduce((t, n) => t + n, 0); } // must be the last parameter
const [first, ...others] = [1, 2, 3];      // first = 1, others = [2, 3]
const { password, ...safeUser } = user;    // a handy way to remove a key
```

### Destructuring
```js
const { name, age = 18, address: { city } = {} } = user; // defaults, nested, safe nested default
const { name: userName } = user;   // rename
let x = 1, y = 2;
[x, y] = [y, x];                   // swap
function draw({ width = 100, height = 50 } = {}) {} // defaults for parameters
```
**Defaults apply only for `undefined`, not `null`:**
```js
const { a = 5 } = { a: null }; // a is null
const { b = 5 } = {};          // b is 5
```

### Array methods

| Method | Returns | Changes the original? | Notes |
|---|---|---|---|
| `map(fn)` | New array, same length | No | Skips holes |
| `filter(fn)` | New array of the items that pass | No | |
| `reduce(fn, init)` | A single value | No | **Always pass `init`**; an empty array without it throws TypeError |
| `find(fn)` / `findLast` | First (or last) match, or `undefined` | No | `findIndex` gives -1 when nothing matches |
| `some(fn)` | true if any passes | No | Stops early; `[].some(...)` is `false` |
| `every(fn)` | true if all pass | No | Stops early; `[].every(...)` is `true` |
| `forEach(fn)` | `undefined` | No | Can't `break`; **doesn't wait for async callbacks** |
| `includes(x)` | boolean | No | Finds `NaN`; `indexOf` doesn't |
| `sort(fn)` | The same array | **Yes** | Compares as strings by default |
| `reverse`, `splice`, `push`, `pop`, `shift`, `unshift`, `fill` | | **Yes** | |
| `toSorted`, `toReversed`, `toSpliced`, `with` (ES2023) | New array | No | Non-mutating versions |
| `flat(depth)`, `flatMap(fn)` | New array | No | |
| `at(-1)` | The last item | No | |

```js
const orders = [{ total: 50, paid: true }, { total: 30, paid: false }];
const paidTotal = orders.filter(o => o.paid).reduce((sum, o) => sum + o.total, 0); // 50
const byStatus = Object.groupBy(orders, o => (o.paid ? 'paid' : 'unpaid'));      // ES2024
const unique = [...new Set([1, 1, 2])];                                          // [1, 2]
```

### Tricky questions

**Q1. `['1', '2', '3'].map(parseInt)`**
**`[1, NaN, NaN]`.** `map` passes `(value, index)`, so the calls are `parseInt('1', 0)` → 1 (radix 0 means auto), `parseInt('2', 1)` → NaN (radix 1 is invalid) and `parseInt('3', 2)` → NaN (3 isn't a binary digit). Fix: `.map(Number)` or `.map(s => parseInt(s, 10))`.

**Q2. `[10, 1, 3].sort()`**
**`[1, 10, 3]`**, because it compares strings. Use `.sort((a, b) => a - b)`.

**Q3. `Array(3).map((_, i) => i)`**
**`[ <3 empty items> ]`.** `map` skips holes. Use `Array.from({ length: 3 }, (_, i) => i)` to get `[0, 1, 2]`.

**Q4. async inside forEach**
```js
[1, 2, 3].forEach(async n => { await save(n); });
console.log('done'); // prints BEFORE any save finishes
```
`forEach` ignores the returned promises. Use `for (const n of arr) await save(n)` to run them in order, or `await Promise.all(arr.map(save))` to run them in parallel.

**Q5. `[NaN].indexOf(NaN)` vs `[NaN].includes(NaN)`**
`-1` vs `true`.

**Q6. `const arr = [1, 2, 3]; arr.length = 0; arr[0]`**
`undefined`. Setting `length` cuts the array.

**Q7. Is `reduce` without an initial value risky?**
Yes. On an empty array it throws `TypeError: Reduce of empty array with no initial value`. With objects, the first item becomes the accumulator, which is usually wrong.

---

## 6. Shallow vs deep copy

- **Assignment** (`b = a`) copies the **reference**: both names point to the same object.
- **Shallow copy** makes a new top-level object, but nested objects are still **shared**: `{...obj}`, `Object.assign({}, obj)`, `[...arr]`, `arr.slice()`, `Array.from(arr)`.
- **Deep copy** copies every level.

```js
const a = { x: { y: 1 } };
const b = { ...a };
b.x.y = 2;
console.log(a.x.y); // 2: nested object shared
```

### Ways to deep copy

**1. `structuredClone(obj)` (built in, the best default)**
- Handles `Date`, `Map`, `Set`, `RegExp`, typed arrays, `ArrayBuffer`, `Blob`, and **circular references**.
- **Throws** on functions, DOM nodes and symbols as values.
- Class instances come back as **plain objects** (the prototype is lost).
- Getters are read as values. Symbol keys and non-enumerable properties are dropped.

**2. `JSON.parse(JSON.stringify(obj))`: know its limits**
- `undefined`, functions and symbols are **dropped** from objects (and become `null` inside arrays).
- `Date` becomes an ISO **string**.
- `Map` and `Set` become `{}`.
- `NaN` and `Infinity` become `null`.
- Circular references throw TypeError. `BigInt` throws TypeError.
- Prototypes are lost.

```js
JSON.stringify({ a: undefined, b: () => 1, c: NaN, d: new Date(0), e: new Map([[1, 2]]) });
// '{"c":null,"d":"1970-01-01T00:00:00.000Z","e":{}}'
JSON.stringify([undefined, () => 1]); // "[null,null]"
```

**3. A library:** lodash `cloneDeep`.
**4. Hand-written:** see section 17.

### Tricky questions

**Q. Is `const copy = [...matrix]` a deep copy of a 2-D array?**
No. The rows are shared. Use `matrix.map(row => [...row])` or `structuredClone(matrix)`.

**Q. Why does React state need copies?**
React compares by reference. Mutating a nested object keeps the same reference, so React may not re-render. Copy each level you change: `setUser(u => ({ ...u, address: { ...u.address, city } }))`.

**Q. Does `Object.assign` copy getters?**
It calls the getter and copies the **value**. To copy the getter itself, use `Object.defineProperties(target, Object.getOwnPropertyDescriptors(source))`.

---

# INTERMEDIATE

## 7. Closures

**Definition:** a closure is a function together with the variables of the scope it was **created in**. The inner function keeps access to those variables even after the outer function has returned. Every JavaScript function is a closure.

**What they're used for**
- **Private state:** module pattern, counters, factories.
- **Partial application and currying:** `const add5 = add(5)`.
- **Memoization caches**, `once`, debounce and throttle (they remember the timer).
- **Event handlers and callbacks** that remember context.
- **React hooks:** each render's handlers close over that render's props and state.

```js
function createCounter() {
  let count = 0;                          // private: no outside access
  return {
    increment: () => ++count,
    decrement: () => --count,
    get value() { return count; },
  };
}
const c = createCounter();
c.increment(); c.increment();
console.log(c.value); // 2
console.log(c.count); // undefined: truly private
```

```js
function once(fn) {
  let called = false, result;
  return function (...args) {
    if (!called) { called = true; result = fn.apply(this, args); }
    return result;
  };
}
```

### The var-in-a-loop puzzle (asked constantly)
```js
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
// 3 3 3
```
**Why:** `var` is function-scoped, so there is **one** `i` shared by all three callbacks. By the time the timers run, the loop has finished and `i` is 3.

**Fixes**
```js
// 1. let: a new binding is created for each iteration
for (let i = 0; i < 3; i++) setTimeout(() => console.log(i), 0); // 0 1 2

// 2. IIFE: capture a copy
for (var i = 0; i < 3; i++) ((j) => setTimeout(() => console.log(j), 0))(i);

// 3. setTimeout's extra arguments
for (var i = 0; i < 3; i++) setTimeout(console.log, 0, i);
```

### Tricky questions

**Q1.**
```js
function makeFns() {
  var fns = [];
  for (var i = 0; i < 3; i++) fns.push(() => i);
  return fns;
}
makeFns().map(f => f()); // [3, 3, 3]
```

**Q2. Shadowing inside an IIFE**
```js
let count = 0;
const inc = (() => { let count = 0; return () => ++count; })();
inc(); inc();
console.log(count); // 0: inc changes its own private count
```

**Q3. Stale closure in React**
```js
useEffect(() => {
  const id = setInterval(() => setCount(count + 1), 1000);
  return () => clearInterval(id);
}, []); // count stays 1 forever
```
The interval closes over `count` from the **first render**, which is 0, so it keeps setting 0 + 1. Fix: `setCount(c => c + 1)`, or add `count` to the dependencies.

**Q4. Can closures leak memory?**
Yes. A long-lived closure, such as an event listener or interval, keeps every variable it references alive, including large objects. Remove listeners and clear timers, and don't capture what you don't need.

**Q5. Do closures copy variables?**
No. They keep a **live reference** to the variable, so they see later changes.
```js
let x = 1;
const getX = () => x;
x = 2;
getX(); // 2
```

---

## 8. Prototypes and classes

### The model
- Every object has a hidden link, `[[Prototype]]`, to another object or `null`. Read it with `Object.getPrototypeOf(obj)`; `obj.__proto__` is the old way.
- **Property lookup:** check the object itself, then its prototype, then that object's prototype, up to `null`. This is the **prototype chain**. Writing a property always writes on the object itself (unless a setter is found up the chain).
- Every regular function has a `.prototype` property. It is **not** the function's own prototype. It is the object that **instances created with `new`** will use as their `[[Prototype]]`.

**`__proto__` vs `prototype`, in one line:** `instance.__proto__ === Constructor.prototype`.

```js
function Dog(name) { this.name = name; }
Dog.prototype.bark = function () { return `${this.name} barks`; };

const d = new Dog('Rex');
d.bark();                                              // found on Dog.prototype
d.__proto__ === Dog.prototype;                         // true
Dog.prototype.constructor === Dog;                     // true
Object.getPrototypeOf(Dog.prototype) === Object.prototype; // true
Object.getPrototypeOf(Object.prototype);               // null: the end of the chain
Dog.__proto__ === Function.prototype;                  // true: Dog itself is a function
```

### What `new` does
1. Creates an empty object whose `[[Prototype]]` is `Constructor.prototype`.
2. Calls the constructor with `this` set to that object.
3. Returns that object, **unless** the constructor returns its own object.

```js
function myNew(Ctor, ...args) {
  const obj = Object.create(Ctor.prototype);
  const result = Ctor.apply(obj, args);
  return result !== null && (typeof result === 'object' || typeof result === 'function') ? result : obj;
}
```

### Inheritance without `class`
```js
function Animal(name) { this.name = name; }
Animal.prototype.speak = function () { return `${this.name} makes a sound`; };

function Dog(name) { Animal.call(this, name); }       // inherit the instance fields
Dog.prototype = Object.create(Animal.prototype);      // inherit the methods
Dog.prototype.constructor = Dog;                      // repair constructor
```

### Classes are mostly syntax sugar
```js
class Animal {
  #secret = 1;                      // truly private field
  static count = 0;                 // on the class itself
  constructor(name) { this.name = name; }
  speak() { return `${this.name} makes a sound`; } // goes on Animal.prototype
}
class Dog extends Animal {
  speak() { return super.speak() + ' (woof)'; }
}
```
`extends` links two chains: `Dog.prototype.__proto__ === Animal.prototype` (for methods) and `Dog.__proto__ === Animal` (for static members).

**How classes differ from constructor functions:**
- they are always in strict mode
- they are not usable before the declaration (TDZ)
- they must be called with `new`
- their methods are non-enumerable
- they support `#private` fields and `super`

### Tricky questions

**Q1. `typeof class {}`?** `"function"`.

**Q2. Methods in the constructor vs on the prototype**
```js
function A() { this.f = function () {}; } // a new function copy for EVERY instance
A.prototype.g = function () {};           // one shared function
```
The prototype version is better for memory. Class methods go on the prototype. Arrow class fields (`f = () => {}`) are per instance.

**Q3. Replacing the prototype after creating an instance**
```js
function A() {}
const a = new A();
A.prototype = { x: 1 };
a.x;               // undefined: a still points to the OLD prototype
a instanceof A;    // false: instanceof checks the CURRENT A.prototype
```

**Q4. `in` vs `hasOwn`**
```js
const o = Object.create({ inherited: 1 });
o.own = 2;
'inherited' in o;              // true: checks the chain
Object.hasOwn(o, 'inherited'); // false: own properties only
for (const k in o) console.log(k); // own, inherited: for...in walks the chain
Object.keys(o);                // ['own']
```

**Q5. An object with no prototype**
`Object.create(null)` has no `toString` and no `hasOwnProperty`. It's a clean dictionary that can't suffer prototype pollution.

**Q6. Prototype pollution**
If code merges untrusted JSON like `{"__proto__": {"isAdmin": true}}` into objects recursively, every object ends up with `isAdmin`. Defences: skip the `__proto__`, `constructor` and `prototype` keys, use `Object.create(null)` or `Map`, and validate input.

---

## 9. call, apply, bind

| | Runs now? | How arguments are passed | Returns |
|---|---|---|---|
| `fn.call(thisArg, a, b)` | Yes | One by one | Result of `fn` |
| `fn.apply(thisArg, [a, b])` | Yes | As an array | Result of `fn` |
| `fn.bind(thisArg, a)` | No | Pre-filled (partial application) | A **new function** |

```js
function introduce(greeting, punct) { return `${greeting}, I'm ${this.name}${punct}`; }
const me = { name: 'Kunal' };

introduce.call(me, 'Hi', '!');       // "Hi, I'm Kunal!"
introduce.apply(me, ['Hello', '.']); // "Hello, I'm Kunal."
const hey = introduce.bind(me, 'Hey');
hey('?');                            // "Hey, I'm Kunal?"
```

**Uses**
- Borrowing methods: `Array.prototype.slice.call(arguments)`, `Array.prototype.map.call('abc', c => c.toUpperCase())`.
- Fixing `this` for callbacks: `button.addEventListener('click', this.onClick.bind(this))`.
- Partial application: `const double = multiply.bind(null, 2)`.
- `Math.max.apply(null, arr)`, which is the old form of `Math.max(...arr)`.

### Tricky questions
- **`bind` twice:** the first `this` wins.
- **`bind`, then `new`:** `new` wins for `this`, but the pre-filled arguments still apply.
- **Arrows:** `call`, `apply` and `bind` can't change their `this` (arguments still pass through).
- **`fn.call(null)` in sloppy mode:** `this` becomes `globalThis`. In strict mode it stays `null`.
- **`call` with a primitive:** `fn.call(5)` boxes it to a `Number` object in sloppy mode; in strict mode `this` is `5`.
- **Removing a listener:** `el.removeEventListener('click', this.fn.bind(this))` **doesn't work**, because `bind` creates a new function each time. Store the bound function once and reuse it.

---

## 10. Event loop (asked almost every time)

### The model
JavaScript runs on **one thread** with **one call stack**. Slow work (timers, network, I/O) is handed to the browser or Node, and its callbacks are queued for later.

- **Call stack:** the functions running right now.
- **Macrotask (task) queue:** `setTimeout`, `setInterval`, I/O, UI events, `MessageChannel`, `setImmediate` (Node). The main script itself is the first task.
- **Microtask queue:** promise callbacks (`then`/`catch`/`finally`), the code after an `await`, `queueMicrotask`, `MutationObserver`.

**The loop:**
1. Run **one** macrotask until the stack is empty.
2. Run **all** microtasks, including any new ones added while running them.
3. The browser **may render** (style, layout, paint; `requestAnimationFrame` callbacks run just before this).
4. Go back to step 1.

**Key facts**
- Microtasks always run **before** the next timer, even `setTimeout(fn, 0)`.
- **A promise executor runs synchronously.** Only the `then` callbacks are asynchronous.
- In an `async` function, code runs synchronously **up to the first `await`**. Everything after the `await` is a microtask.
- `setTimeout(fn, 0)` means "at least 0 ms". Browsers clamp nested timers to at least 4 ms.
- If microtasks keep queueing more microtasks, the page **freezes** (no rendering, no timers).
- **Node** has its own loop phases: timers → pending callbacks → poll (I/O) → check (`setImmediate`) → close. `process.nextTick` runs **before** promise microtasks.

### Output questions

**Q1.**
```js
console.log('1');
setTimeout(() => console.log('2'), 0);
Promise.resolve().then(() => console.log('3'));
console.log('4');
```
**1, 4, 3, 2.** Synchronous code first, then microtasks, then the timer.

**Q2.**
```js
async function a() {
  console.log('a1');
  await b();
  console.log('a2');
}
async function b() { console.log('b'); }

console.log('start');
a();
console.log('end');
```
**start, a1, b, end, a2.** `b()` runs synchronously; only the line after `await` waits.

**Q3.**
```js
console.log(1);
setTimeout(() => console.log(2));
Promise.resolve().then(() => {
  console.log(3);
  setTimeout(() => console.log(4));
});
Promise.resolve().then(() => console.log(5));
setTimeout(() => console.log(6));
console.log(7);
```
**1, 7, 3, 5, 2, 6, 4.**
- Synchronous: 1, 7.
- Microtasks: 3 (which queues timer 4), then 5.
- Timers in the order they were queued: 2, 6, 4.

**Q4. The promise executor is synchronous**
```js
const p = new Promise(resolve => {
  console.log('A');
  resolve('B');
  console.log('C');
});
p.then(console.log);
console.log('D');
```
**A, C, D, B.** `resolve` doesn't stop the executor.

**Q5. Interleaving chains**
```js
Promise.resolve().then(() => console.log(1)).then(() => console.log(2));
Promise.resolve().then(() => console.log(3)).then(() => console.log(4));
```
**1, 3, 2, 4.** Each `.then` queues the next step only when the previous one finishes, so the two chains take turns.

**Q6. The classic interview question**
```js
async function async1() {
  console.log('async1 start');
  await async2();
  console.log('async1 end');
}
async function async2() { console.log('async2'); }

console.log('script start');
setTimeout(() => console.log('setTimeout'), 0);
async1();
new Promise(resolve => {
  console.log('promise1');
  resolve();
}).then(() => console.log('promise2'));
console.log('script end');
```
**script start, async1 start, async2, promise1, script end, async1 end, promise2, setTimeout.**

**Q7. Node: `nextTick` vs promises vs timers**
```js
setTimeout(() => console.log('timeout'));
setImmediate(() => console.log('immediate'));
process.nextTick(() => console.log('nextTick'));
Promise.resolve().then(() => console.log('promise'));
```
**nextTick, promise,** then `timeout` and `immediate` in **either order** from the main module (it depends on process timing). Inside an I/O callback, `immediate` always comes before `timeout`.

**Q8. Can try/catch catch an error thrown in setTimeout?**
```js
try { setTimeout(() => { throw new Error('x'); }); } catch (e) { /* never runs */ }
```
No. The callback runs later, on an empty stack, after the try/catch has finished. Handle the error inside the callback, or use promises with `.catch` or `await` in try/catch.

**Q9. Why does `while (Date.now() < end) {}` freeze the page?**
It blocks the single thread. No events, timers, promises or rendering can run until it ends. Split long work into chunks (`setTimeout`, `scheduler.yield()`) or move it to a Web Worker.

**Q10. Does `setTimeout(fn, 1000)` run after exactly 1 second?**
No. It runs **no earlier** than 1 s. If the stack is busy, it waits longer.

---

## 11. Promises

### States
`pending` → `fulfilled` (with a value) or `rejected` (with a reason). Once **settled** it never changes, and extra `resolve`/`reject` calls are ignored. Resolving with another promise (or any thenable) makes it **follow** that promise.

### Chaining
`then` **always returns a new promise**. What the handler does decides what that new promise becomes:
- returns a value → fulfilled with that value
- throws → rejected with the error
- returns a promise → follows that promise

`catch(fn)` is `then(undefined, fn)`. After a `catch` handles an error, the chain **continues as fulfilled**.
`finally(fn)` gets no argument and passes the original value or error through (unless `fn` throws).

```js
fetchUser()
  .then(user => fetchOrders(user.id)) // return the promise, don't nest
  .then(orders => render(orders))
  .catch(err => showError(err))       // catches an error from ANY step above
  .finally(() => hideSpinner());
```

### async/await
```js
async function load() {
  try {
    const user = await fetchUser();
    return await fetchOrders(user.id);
  } catch (err) {
    log(err);
    throw err; // re-throw so the caller knows
  }
}
```
An `async` function **always returns a promise**. `return x` becomes `Promise.resolve(x)`, and `throw` becomes a rejection.

### Combinators

| | Settles when | Result | Empty array |
|---|---|---|---|
| `Promise.all` | All fulfil, **or the first rejects** (fail fast) | Array of values, in input order | Resolves `[]` |
| `Promise.allSettled` | All settle; **never rejects** | `[{status:'fulfilled', value}, {status:'rejected', reason}]` | Resolves `[]` |
| `Promise.race` | **First to settle**, fulfilled or rejected | That value or reason | Stays **pending forever** |
| `Promise.any` | **First to fulfil**; rejects only if all reject | That value, or an `AggregateError` | Rejects with `AggregateError` |

When to use which:
- **`all`:** you need every result (a dashboard's widgets).
- **`allSettled`:** you want every outcome even if some fail (bulk uploads, partial results).
- **`race`:** timeouts.
- **`any`:** the fastest successful source (mirrors, fallbacks).


# Promise Combinators Deep Dive: `Promise.all`, `Promise.allSettled`, `Promise.race`, `Promise.any`

All four combinators take an iterable of promises/values and return a single `Promise`. They differ in **when they settle**, **what they resolve/reject with**, **how they handle early failure vs. full completion**, and **what happens on an empty input (`[]`)**.

---

## Quick Reference Matrix

| Combinator | Settles When | Resolves With | Rejects With | Empty Array `[]` |
| :--- | :--- | :--- | :--- | :--- |
| `Promise.all` | All fulfil, or the first rejects (fail fast) | Array of values, in input order | First rejection `reason` | Resolves `[]` |
| `Promise.allSettled` | All settle; never rejects | `[{ status: 'fulfilled', value }, { status: 'rejected', reason }]` | Never rejects | Resolves `[]` |
| `Promise.race` | First to settle, fulfilled or rejected | That `value` | That `reason` | Stays pending forever |
| `Promise.any` | First to fulfil; rejects only if all reject | That `value` | `AggregateError` (`.errors` array) | Rejects with `AggregateError` |

---

## 1. `Promise.all` — All Must Fulfil (Fail Fast)

### Mechanics
* **Settlement:** Resolves once **every** input promise fulfils. Rejects **immediately** as soon as **any single** input promise rejects.
* **Result ordering:** Preserves **input order**, not completion order. Even if `p2` resolves in `10ms` and `p1` resolves in `100ms`, `results[0]` is `p1`'s value and `results[1]` is `p2`'s value.
* **Empty iterable (`[]`):** Resolves immediately to `[]` because vacuously no promise rejected.
* **Non-promise items:** Values like `123` or `{ ok: true }` are normalized via `Promise.resolve(item)` and resolve to themselves.

### Code Example
```js
const p1 = new Promise((res) => setTimeout(() => res("first"), 100));
const p2 = Promise.resolve("second");

const results = await Promise.all([p1, p2]);
console.log(results); // ["first", "second"]
```

### Gotchas & Trade-offs
* **Fail-fast does NOT cancel other promises:** If `p1` rejects after `20ms`, `Promise.all` rejects immediately, but `p2` and `p3` continue running in the background. Use `AbortController` if you need to cancel in-flight requests.
* **Unhandled rejections:** If `p1` fails fast and `p2` later rejects on its own, make sure `p2` has error handling so it does not trigger an unhandled rejection error.

---

## 2. `Promise.allSettled` — Wait for Every Outcome

### Mechanics
* **Settlement:** Waits until **every** input promise has settled (either fulfilled or rejected). It **never rejects**.
* **Result shape:** Returns an array of outcome objects in **input order**:
  * `{ status: "fulfilled", value }`
  * `{ status: "rejected", reason }`
* **Empty iterable (`[]`):** Resolves immediately to `[]`.

### Code Example
```js
const outcomes = await Promise.allSettled([
  Promise.resolve("ok"),
  Promise.reject(new Error("boom")),
]);

console.log(outcomes);
// [
//   { status: "fulfilled", value: "ok" },
//   { status: "rejected", reason: Error: boom }
// ]
```

### Gotchas & Trade-offs
* **Latency is bounded by the slowest task:** Even if half the promises fail in `5ms`, `Promise.allSettled` still waits for the slowest promise to finish.
* **Great for partial-success workflows:** Ideal for batch updates, secondary enrichment calls, or fan-out notifications where one failure should not abort the rest.

---

## 3. `Promise.race` — First Settlement Wins (Fulfil or Reject)

### Mechanics
* **Settlement:** Settles as soon as the **first** input promise settles—whether by **fulfilling** or **rejecting**.
* **Result:** Adopts the exact fulfilled `value` or rejection `reason` of the winning (first-settled) promise.
* **Empty iterable (`[]`):** **Stays pending forever.** Because there are no promises in `[]` to ever settle, `await Promise.race([])` will never resolve or reject.

### Code Example (Timeout Pattern)
```js
function withTimeout(promise, ms) {
  let timerId;
  const timeout = new Promise((_, reject) => {
    timerId = setTimeout(() => reject(new Error(`Timed out after ${ms}ms`)), ms);
  });

  return Promise.race([promise, timeout]).finally(() => clearTimeout(timerId));
}
```

### Gotchas & Trade-offs
* **Fast rejection fails the race:** If a fast promise rejects before a slow promise resolves, `Promise.race` rejects with that error.
* **Resource cleanup:** Always clear timers (`clearTimeout`) and consider aborting slower requests when the race finishes early.

---

## 4. `Promise.any` — First Fulfilment Wins

### Mechanics
* **Settlement:** Resolves as soon as the **first** input promise **fulfils**, ignoring earlier rejections. Rejects **only** if **all** input promises reject.
* **Result:**
  * On first fulfilment: resolves with that fulfilled `value`.
  * When all reject: rejects with an **`AggregateError`**, where `err.errors` is an array of all rejection reasons in **input order**.
* **Empty iterable (`[]`):** Rejects immediately with an `AggregateError` (`err.errors` is `[]`), since zero promises fulfilled.

### Code Example
```js
try {
  const fastestSuccess = await Promise.any([
    Promise.reject(new Error("mirror 1 down")),
    new Promise((res) => setTimeout(() => res("mirror 2 data"), 80)),
    new Promise((res) => setTimeout(() => res("mirror 3 data"), 150)),
  ]);
  console.log(fastestSuccess); // "mirror 2 data"
} catch (err) {
  if (err instanceof AggregateError) {
    console.error("All failed:", err.errors);
  }
}
```

### Gotchas & Trade-offs
* **Great for redundancy / fallbacks:** Useful when querying multiple mirrors, caches, or fallback providers where any valid response is acceptable.
* **Error inspection:** Handle `AggregateError` properly—`err.message` alone is generic; inspect `err.errors` for individual failure reasons.

---

## Common Cross-Cutting Rules

1. **Promises start eagerly:** Passing `[fn1(), fn2()]` starts both `fn1` and `fn2` immediately. None of the four combinators schedule lazy execution or limit concurrency.
2. **Any iterable works:** All four accept arrays, `Set`s, generators, or any iterable, and return a `Promise` that resolves to a standard `Array` (when resolving to a list).
3. **Concurrency control is separate:** If you have thousands of async tasks and want at most `N` running at once, pool/chunk the tasks rather than passing all promises into `Promise.all` at once.
```js
const withTimeout = (p, ms) =>
  Promise.race([p, new Promise((_, rej) => setTimeout(() => rej(new Error('Timeout')), ms))]);
```

### Tricky questions

**Q1.**
```js
Promise.resolve(1)
  .then(x => x + 1)
  .then(() => { throw new Error('boom'); })
  .then(() => console.log('never'))
  .catch(e => { console.log(e.message); return 10; })
  .then(x => console.log(x));
// boom
// 10
```

**Q2. Second argument of `then` vs `catch`**
```js
Promise.reject(1)
  .then(() => console.log('a'), () => console.log('b'))
  .catch(() => console.log('c'));
// b: the rejection is handled by then's second argument, so the chain is fulfilled
```
Note: the second argument of `then` does **not** catch errors thrown in the first argument of the same `then`. A `.catch` afterwards does.

**Q3. Branching vs chaining**
```js
const p = Promise.resolve(1);
p.then(x => x * 2);
p.then(x => console.log(x)); // 1: both handlers hang off p, not off each other
```

**Q4.** `Promise.resolve(1).finally(() => 2).then(console.log)` prints **1**. `finally`'s return value is ignored.

**Q5.** `new Promise((res, rej) => { res(1); rej(2); res(3); }).then(console.log)` prints **1**. Only the first call counts.

**Q6. Sequential vs parallel**
```js
// Sequential: total time = A + B
const a = await getA();
const b = await getB();

// Parallel: total time = max(A, B)
const [a2, b2] = await Promise.all([getA(), getB()]);
```

**Q7. Can you cancel a promise?**
No. You cancel the **work** with `AbortController`, for example `fetch(url, { signal })` followed by `controller.abort()`, which rejects with an `AbortError`.

**Q8. Unhandled rejections**
A rejected promise with no handler triggers the `unhandledrejection` event in browsers. Node crashes by default (since Node 15). Always end chains with `catch` or use try/await.

**Q9. Does `await` work on non-promises?** Yes. `await 5` gives 5, after one microtask.

**Q10. `return` vs `return await` inside try/catch**
```js
async function f() {
  try {
    return fetchData();       // a rejection is NOT caught here: the promise is returned as-is
    // return await fetchData(); // a rejection IS caught by the catch below
  } catch (e) { /* ... */ }
}
```

---

## 12. Higher-order functions, currying, debounce vs throttle, memoization

### Higher-order functions
Functions that **take** a function or **return** one: `map`, `filter`, `reduce`, `setTimeout`, `debounce`, `memoize`, React HOCs. They let you separate *what* to do from *how* to repeat or control it.

### Currying vs partial application
- **Currying:** `f(a, b, c)` becomes `f(a)(b)(c)`, one argument at a time.
- **Partial application:** fix some arguments now and pass the rest later (`bind`, or a wrapper).
- **Why:** reusable specialised functions (`const logError = log('error')`), composition, configuration.

### Debounce vs throttle

| | Debounce | Throttle |
|---|---|---|
| Idea | Wait until the calls **stop** for X ms, then run once | Run **at most once every** X ms |
| Use for | Search box, autosave, window resize *end*, form validation | Scroll, mousemove, resize *during*, infinite scroll, analytics |
| Typing for 3 s with a 300 ms gap | Runs **once**, 300 ms after the last key | Runs about every 300 ms during the 3 s |
| Variants | Leading edge (run at the start) or trailing (run at the end) | Leading and/or trailing |

The code for both is in section 17.

### Memoization
Cache a function's results by its arguments, so repeated calls are instant. It **only works for pure functions** (same input, same output, no side effects).
```js
function memoize(fn, keyFn = (...args) => JSON.stringify(args)) {
  const cache = new Map();
  return function (...args) {
    const key = keyFn(...args);
    if (cache.has(key)) return cache.get(key);
    const result = fn.apply(this, args);
    cache.set(key, result);
    return result;
  };
}

const fib = memoize(n => (n < 2 ? n : fib(n - 1) + fib(n - 2)));
fib(50); // instant; plain recursion would take minutes
```

### Tricky questions
- **Memoizing with object arguments:** `JSON.stringify` keys are slow, break for functions and circular data, and depend on key order. Options: a custom key function, a `WeakMap` keyed by the object, or caching only the last call (like `useMemo` and `reselect`).
- **Memory:** an unbounded cache grows forever. Use an LRU limit or a `WeakMap`.
- **Memoizing an async function:** cache the **promise**, so parallel calls share one request, and delete it on rejection so failures aren't cached.
- **`useMemo`/`useCallback`** are memoization of the last render's value only, not a cache of everything.

---

## 13. DOM events

### The three phases
1. **Capture:** from `window` down to the target's parent.
2. **Target:** at the element that was clicked.
3. **Bubble:** from the target back up to `window`.

`addEventListener(type, fn)` listens in the **bubble** phase by default. Use `{ capture: true }` (or `true`) for the capture phase.

```html
<div id="outer"><button id="inner">Click</button></div>
```
```js
outer.addEventListener('click', () => console.log('outer bubble'));
outer.addEventListener('click', () => console.log('outer capture'), true);
inner.addEventListener('click', () => console.log('inner'));
// Clicking the button prints: outer capture, inner, outer bubble
```

### `target` vs `currentTarget`
- `event.target`: the element the event **started on** (the clicked one).
- `event.currentTarget`: the element whose **listener is running now**.

### Event delegation
Put **one listener on a parent** and work out which child was hit:
```js
document.querySelector('#todo-list').addEventListener('click', e => {
  const btn = e.target.closest('button.delete');
  if (!btn) return;
  removeTodo(btn.dataset.id);
});
```
**Benefits:** fewer listeners (less memory), and it works for **elements added later**. **Limits:** some events don't bubble (`focus` and `blur`, so use `focusin` and `focusout`; also `mouseenter`, `mouseleave` and `load`).

### `preventDefault` vs `stopPropagation`
- `preventDefault()`: stops the **browser's default action** (following a link, submitting a form, ticking a checkbox). The event **still propagates**.
- `stopPropagation()`: stops the event reaching **other elements**. The default action still happens.
- `stopImmediatePropagation()`: also stops the **other listeners on the same element**.
- `return false` does nothing in `addEventListener` (it only works in inline `onclick` attributes and jQuery).

### Useful options
```js
el.addEventListener('scroll', onScroll, { passive: true }); // promises no preventDefault, so scrolling stays smooth
el.addEventListener('click', onFirstClick, { once: true });  // removed automatically after one call
const controller = new AbortController();
el.addEventListener('click', handler, { signal: controller.signal });
controller.abort();                                          // removes the listener
```

### Custom events
```js
el.dispatchEvent(new CustomEvent('cart:add', { detail: { id: 7 }, bubbles: true }));
```

### Tricky questions
- **Does `stopPropagation` in a capture listener on the parent stop the child's listener?** Yes. The event never reaches the target.
- **Two listeners on one element:** they run in the order they were added.
- **React:** React attaches one listener at the **root** for each event type (delegation) and passes your handlers a synthetic event.
- **Why does a modal close when you click inside it?** The click bubbles up to the backdrop's listener. Check `e.target === e.currentTarget` on the backdrop, or stop propagation inside the modal.

---

## 14. ES modules vs CommonJS, generators, iterators, Symbol, WeakMap/WeakSet

### ES modules vs CommonJS

| | ES modules (ESM) | CommonJS (CJS) |
|---|---|---|
| Syntax | `import` / `export` | `require()` / `module.exports` |
| When resolved | **Statically**, before the code runs | At runtime, when `require` executes |
| Loading | Asynchronous | Synchronous |
| Exports | **Live bindings** (importers see later changes) | A copy of the exported object at require time (primitives copied) |
| Top-level `await` | Yes | No |
| Strict mode | Always | Only with `'use strict'` |
| Top-level `this` | `undefined` | `module.exports` |
| `__dirname` | Not available (use `import.meta.url`, or `import.meta.dirname` in Node 20.11+) | Available |
| Tree shaking | Yes (imports are static) | Hard |
| Conditional import | `await import('./x.js')` | `if (x) require('./x')` |
| In Node | `.mjs`, or `"type": "module"` in package.json | `.cjs`, or the default |

**Live bindings:**
```js
// counter.mjs
export let count = 0;
export function inc() { count++; }

// main.mjs
import { count, inc } from './counter.mjs';
inc();
console.log(count); // 1 (with CommonJS destructuring you'd still see 0)
```

**Trap:** `exports = { a: 1 }` does **nothing** in CommonJS, because it only reassigns a local variable. Use `module.exports = { a: 1 }` or `exports.a = 1`.

### Iterators and iterables
- An **iterator** is an object with `next()` that returns `{ value, done }`.
- An **iterable** has a `[Symbol.iterator]()` method that returns an iterator. Arrays, strings, `Map`, `Set`, `arguments` and NodeList are iterable. Plain objects are **not**.
- `for...of`, spread, destructuring, `Array.from` and `Promise.all` all use the iterator protocol.

```js
const range = {
  from: 1, to: 3,
  [Symbol.iterator]() {
    let cur = this.from, last = this.to;
    return { next: () => (cur <= last ? { value: cur++, done: false } : { value: undefined, done: true }) };
  },
};
[...range]; // [1, 2, 3]
```

### Generators
A `function*` can **pause** at each `yield` and resume later. Calling it returns an iterator; nothing runs until `next()` is called.
generator function in JavaScript is a special type of function that can pause its execution midway and resume later from the exact point where it stopped. Unlike regular functions that run from start to finish and return a single value, a generator yields multiple values one at a time on demand.
```js
function* idGenerator() {
  let id = 1;
  while (true) yield id++;  // an infinite but lazy sequence
}
const ids = idGenerator();
ids.next().value; // 1
ids.next().value; // 2
```
```js
function* numberGenerator() {
  yield {name:"test"}; // Pauses here on first .next()
  yield 2; // Pauses here on second .next()
  return 3; // Finishes on third .next()
}

const gen = numberGenerator();

console.log(gen.next()); // { value: { name: 'test' }, done: false }
console.log(gen.next()); // { value: 2, done: false }
console.log(gen.next()); // { value: 3, done: true }
console.log(gen.next()); // { value: undefined, done: true }
```
Uses: lazy or infinite sequences, custom iterables, pipelines over large data, redux-saga. Async generators (`async function*` with `for await...of`) suit streaming and paginated APIs.

**Tricky: two-way communication**
```js
function* g() {
  const x = yield 1;
  console.log('got', x);
  yield x * 2;
}
const it = g();
it.next();   // { value: 1, done: false }
it.next(5);  // logs "got 5" → { value: 10, done: false }
it.next();   // { value: undefined, done: true }
```
The value passed to `next(v)` becomes the result of the paused `yield`. The first `next()` argument is ignored.

### Symbol
A unique primitive, mostly used as a property key that can't collide with other keys.
```js
const id = Symbol('id');
const user = { name: 'A', [id]: 123 };
Object.keys(user);     // ['name']: symbols are hidden from keys, for...in and JSON.stringify
user[id];              // 123
Symbol('a') === Symbol('a');         // false
Symbol.for('a') === Symbol.for('a'); // true: a global registry
```
**Well-known symbols** change built-in behaviour: `Symbol.iterator`, `Symbol.asyncIterator`, `Symbol.toPrimitive`, `Symbol.hasInstance`, `Symbol.toStringTag`.

### Map vs Object, WeakMap/WeakSet
- **`Map`:** keys of **any type**, keeps insertion order, has `size`, fast to add and remove often, no prototype keys. Use it for dictionaries.
- **`WeakMap` / `WeakSet`:** keys must be **objects** (or non-registered symbols) and are held **weakly**. If nothing else references the key, it can be garbage-collected together with its value. They are **not iterable** and have **no `size`**, because their contents can change at any time.

Uses:
- extra data or private data attached to objects you don't own, such as DOM nodes
- caches keyed by object, which don't leak
- tracking visited objects (deep clone of circular data)

```js
const clickCounts = new WeakMap();
function track(el) { clickCounts.set(el, (clickCounts.get(el) ?? 0) + 1); }
// when el is removed from the DOM and dropped, its entry can be freed automatically
```

---

## 15. Object.freeze vs seal, getters and setters, `?.` and `??`

### Levels of protection (all **shallow**)

| | Add props | Delete props | Change values | Reconfigure |
|---|---|---|---|---|
| `Object.preventExtensions` | No | Yes | Yes | Yes |
| `Object.seal` | No | No | **Yes** | No |
| `Object.freeze` | No | No | **No** | No |

A forbidden change **fails silently in sloppy mode** and **throws TypeError in strict mode**. Check with `Object.isFrozen` / `Object.isSealed`.

```js
const cfg = Object.freeze({ a: 1, nested: { b: 2 } });
cfg.a = 9;         // ignored (or TypeError in strict mode)
cfg.nested.b = 9;  // works: freeze is shallow
```

```js
function deepFreeze(obj) {
  Object.values(obj).forEach(v => {
    if (v && typeof v === 'object' && !Object.isFrozen(v)) deepFreeze(v);
  });
  return Object.freeze(obj);
}
```

**`const` vs `freeze`:** `const` stops the **variable** being reassigned. `freeze` stops the **object** being changed.

### Getters, setters and property descriptors
```js
const user = {
  first: 'Kunal', last: 'K',
  get fullName() { return `${this.first} ${this.last}`; },
  set fullName(v) { [this.first, this.last] = v.split(' '); },
};
user.fullName = 'A B';
user.first; // "A"

Object.defineProperty(user, 'id', {
  value: 42, writable: false, enumerable: false, configurable: false,
});
```
Each property has a **descriptor**:
- a data property has `value` and `writable`; an accessor property has `get` and `set`
- both kinds have `enumerable` and `configurable`
- `defineProperty` defaults all the flags to `false`

### Optional chaining `?.`
It stops and returns `undefined` if the left side is `null` or `undefined`, and **skips the rest of the chain**.
```js
user?.address?.city;
user.getName?.();   // calls it only if the method exists
arr?.[0];
```
It can't be used on the left of `=`: `user?.name = 'x'` is a SyntaxError.

### Nullish coalescing `??`
It uses the right side **only when the left is `null` or `undefined`**. `||` uses it for **any falsy** value.
```js
0 || 10    // 10   (often a bug: 0 is a valid value)
0 ?? 10    // 0
'' ?? 'x'  // ''
null ?? 'x' // 'x'

settings.timeout ??= 3000; // assign only if null or undefined
count ||= 1;               // assign if falsy
user &&= normalize(user);  // assign if truthy
```
`a || b ?? c` is a **SyntaxError**. Mixing `??` with `||` or `&&` needs parentheses.

### Tricky questions
- `Object.freeze([1, 2]).push(3)` throws **TypeError** (`push` throws on a non-extensible array even in sloppy mode).
- **Is a frozen object's prototype frozen?** No. Only the object itself.
- **What does `?.` return for `null?.x`?** `undefined`, never `null`.
- **Why is `value || defaultValue` risky for numbers and forms?** `0`, `''` and `false` are replaced with the default. Use `??`.

---

# ADVANCED

## 16. Polyfills

### `call`, `apply`, `bind`
```js
Function.prototype.myCall = function (thisArg, ...args) {
  const ctx = thisArg == null ? globalThis : Object(thisArg); // box primitives
  const key = Symbol('fn');            // a unique key so no existing property is overwritten
  ctx[key] = this;                     // `this` is the function being called
  const result = ctx[key](...args);    // called as a method, so `this` is ctx
  delete ctx[key];
  return result;
};

Function.prototype.myApply = function (thisArg, args = []) {
  return this.myCall(thisArg, ...args);
};

Function.prototype.myBind = function (thisArg, ...boundArgs) {
  if (typeof this !== 'function') throw new TypeError('Bind must be called on a function');
  const fn = this;
  function bound(...args) {
    // When called with `new`, `this` is the new instance and thisArg is ignored
    const calledWithNew = this instanceof bound;
    return fn.apply(calledWithNew ? this : thisArg, [...boundArgs, ...args]);
  }
  if (fn.prototype) bound.prototype = Object.create(fn.prototype); // instances keep the prototype chain
  return bound;
};
```

### `map`, `filter`, `reduce`
```js
Array.prototype.myMap = function (callback, thisArg) {
  if (typeof callback !== 'function') throw new TypeError(`${callback} is not a function`);
  const result = new Array(this.length);
  for (let i = 0; i < this.length; i++) {
    if (i in this) result[i] = callback.call(thisArg, this[i], i, this); // skip holes like the real map
  }
  return result;
};

Array.prototype.myFilter = function (callback, thisArg) {
  const result = [];
  for (let i = 0; i < this.length; i++) {
    if (i in this && callback.call(thisArg, this[i], i, this)) result.push(this[i]);
  }
  return result;
};

Array.prototype.myReduce = function (callback, ...initial) {
  let i = 0;
  let acc;
  if (initial.length > 0) {
    acc = initial[0];                 // checks whether an initial value was PASSED, even undefined
  } else {
    while (i < this.length && !(i in this)) i++;
    if (i >= this.length) throw new TypeError('Reduce of empty array with no initial value');
    acc = this[i++];
  }
  for (; i < this.length; i++) {
    if (i in this) acc = callback(acc, this[i], i, this);
  }
  return acc;
};
```

### `Promise.all`, `allSettled`, `race`, `any`
```js
function promiseAll(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    const results = new Array(items.length);
    let remaining = items.length;
    if (remaining === 0) return resolve(results);

    items.forEach((item, i) => {
      Promise.resolve(item).then(value => {   // Promise.resolve also wraps plain values
        results[i] = value;                   // keep input ORDER, not finish order
        if (--remaining === 0) resolve(results);
      }, reject);                             // the first rejection wins (fail fast)
    });
  });
}

function promiseAllSettled(iterable) {
  return promiseAll(Array.from(iterable, item =>
    Promise.resolve(item).then(
      value => ({ status: 'fulfilled', value }),
      reason => ({ status: 'rejected', reason })
    )
  ));
}

function promiseRace(iterable) {
  return new Promise((resolve, reject) => {
    for (const item of iterable) Promise.resolve(item).then(resolve, reject);
  });
}

function promiseAny(iterable) {
  return new Promise((resolve, reject) => {
    const items = Array.from(iterable);
    const errors = new Array(items.length);
    let remaining = items.length;
    if (remaining === 0) return reject(new AggregateError([], 'All promises were rejected'));
    items.forEach((item, i) => {
      Promise.resolve(item).then(resolve, err => {
        errors[i] = err;
        if (--remaining === 0) reject(new AggregateError(errors, 'All promises were rejected'));
      });
    });
  });
}
```

### A basic Promise
What interviewers check: the three states, settling only once, `then` returning a new promise, callbacks run **asynchronously** (as microtasks), following returned promises (thenables), and errors becoming rejections.

```js
class MyPromise {
  #state = 'pending';
  #value = undefined;
  #callbacks = [];
  #resolved = false; // resolve/reject may only be called once

  constructor(executor) {
    try {
      executor(v => this.#resolve(v), r => this.#reject(r));
    } catch (err) {
      this.#reject(err);
    }
  }

  #resolve(value) {
    if (this.#resolved) return;
    this.#resolved = true;
    this.#adopt(value);
  }

  #reject(reason) {
    if (this.#resolved) return;
    this.#resolved = true;
    this.#settle('rejected', reason);
  }

  // If value is a promise or thenable, follow it; otherwise fulfil with it
  #adopt(value) {
    if (value === this) return this.#settle('rejected', new TypeError('Chaining cycle detected'));
    if (value !== null && (typeof value === 'object' || typeof value === 'function')) {
      let then;
      try { then = value.then; } catch (err) { return this.#settle('rejected', err); }
      if (typeof then === 'function') {
        let called = false;
        try {
          then.call(
            value,
            v => { if (!called) { called = true; this.#adopt(v); } },
            r => { if (!called) { called = true; this.#settle('rejected', r); } }
          );
        } catch (err) {
          if (!called) { called = true; this.#settle('rejected', err); }
        }
        return;
      }
    }
    this.#settle('fulfilled', value);
  }

  #settle(state, value) {
    if (this.#state !== 'pending') return;
    this.#state = state;
    this.#value = value;
    this.#callbacks.forEach(run => run());
    this.#callbacks = [];
  }

  then(onFulfilled, onRejected) {
    return new MyPromise((resolve, reject) => {
      const run = () => {
        queueMicrotask(() => {                       // handlers always run asynchronously
          const fulfilled = this.#state === 'fulfilled';
          const handler = fulfilled ? onFulfilled : onRejected;
          if (typeof handler !== 'function') {       // no handler: pass the value or error through
            return fulfilled ? resolve(this.#value) : reject(this.#value);
          }
          try {
            resolve(handler(this.#value));           // the handler's return value feeds the next promise
          } catch (err) {
            reject(err);                             // a throw becomes a rejection
          }
        });
      };
      if (this.#state === 'pending') this.#callbacks.push(run);
      else run();
    });
  }

  catch(onRejected) { return this.then(undefined, onRejected); }

  finally(onFinally) {
    return this.then(
      value => MyPromise.resolve(onFinally()).then(() => value),
      reason => MyPromise.resolve(onFinally()).then(() => { throw reason; })
    );
  }

  static resolve(value) { return value instanceof MyPromise ? value : new MyPromise(res => res(value)); }
  static reject(reason) { return new MyPromise((_, rej) => rej(reason)); }
}

// Test
new MyPromise(res => setTimeout(() => res(1), 100))
  .then(x => x + 1)
  .then(x => { throw new Error('fail at ' + x); })
  .catch(e => e.message)
  .then(console.log); // "fail at 2"
```

---

## 17. Write from scratch

### Debounce
```js
function debounce(fn, delay) {
  let timer = null;
  function debounced(...args) {
    clearTimeout(timer);                       // every new call resets the timer
    timer = setTimeout(() => {
      timer = null;
      fn.apply(this, args);                    // keep `this` and the latest arguments
    }, delay);
  }
  debounced.cancel = () => { clearTimeout(timer); timer = null; };
  return debounced;
}

// Leading-edge variant: run on the first call, then ignore calls until things are quiet
function debounceLeading(fn, delay) {
  let timer = null;
  return function (...args) {
    if (timer === null) fn.apply(this, args);
    clearTimeout(timer);
    timer = setTimeout(() => { timer = null; }, delay);
  };
}

const onSearch = debounce(q => fetchResults(q), 300);
input.addEventListener('input', e => onSearch(e.target.value));
```

### Throttle
```js
// Simple version: run at most once per interval (leading edge only)
function throttleSimple(fn, interval) {
  let last = 0;
  return function (...args) {
    const now = Date.now();
    if (now - last >= interval) {
      last = now;
      fn.apply(this, args);
    }
  };
}

// Full version: runs immediately AND guarantees a final (trailing) call with the latest arguments
function throttle(fn, interval) {
  let last = 0;
  let timer = null;
  let lastArgs, lastThis;
  return function (...args) {
    const now = Date.now();
    const remaining = interval - (now - last);
    lastArgs = args;
    lastThis = this;
    if (remaining <= 0) {
      clearTimeout(timer);
      timer = null;
      last = now;
      fn.apply(this, args);
    } else if (!timer) {
      timer = setTimeout(() => {
        last = Date.now();
        timer = null;
        fn.apply(lastThis, lastArgs);
      }, remaining);
    }
  };
}
```
**Why the trailing call matters:** without it, the last scroll position might never be processed.

### Deep clone
```js
function deepClone(value, seen = new WeakMap()) {
  if (value === null || typeof value !== 'object') return value; // primitives (functions returned as-is)
  if (seen.has(value)) return seen.get(value);                   // circular references

  if (value instanceof Date) return new Date(value);
  if (value instanceof RegExp) return new RegExp(value.source, value.flags);
  if (value instanceof Map) {
    const copy = new Map();
    seen.set(value, copy);
    value.forEach((v, k) => copy.set(deepClone(k, seen), deepClone(v, seen)));
    return copy;
  }
  if (value instanceof Set) {
    const copy = new Set();
    seen.set(value, copy);
    value.forEach(v => copy.add(deepClone(v, seen)));
    return copy;
  }

  const copy = Array.isArray(value) ? [] : Object.create(Object.getPrototypeOf(value)); // keeps the class prototype
  seen.set(value, copy);
  for (const key of Reflect.ownKeys(value)) {   // includes symbol keys
    copy[key] = deepClone(value[key], seen);
  }
  return copy;
}

const original = { d: new Date(), list: [1, { x: 2 }], m: new Map([['k', { y: 3 }]]) };
original.self = original;
const cloned = deepClone(original);
cloned.self === cloned;          // true: the cycle is preserved
cloned.list[1] !== original.list[1]; // true: really copied
```

### Deep equal
```js
function deepEqual(a, b, seen = new WeakMap()) {
  if (Object.is(a, b)) return true;                              // same reference, or NaN vs NaN
  if (typeof a !== 'object' || typeof b !== 'object' || a === null || b === null) return false;
  if (Object.getPrototypeOf(a) !== Object.getPrototypeOf(b)) return false; // [] vs {}, Date vs object
  if (seen.get(a) === b) return true;                            // already comparing this pair (cycles)
  seen.set(a, b);

  if (a instanceof Date) return a.getTime() === b.getTime();
  if (a instanceof RegExp) return String(a) === String(b);
  if (a instanceof Map) {
    if (a.size !== b.size) return false;
    for (const [k, v] of a) if (!b.has(k) || !deepEqual(v, b.get(k), seen)) return false;
    return true;
  }
  if (a instanceof Set) {
    if (a.size !== b.size) return false;
    for (const v of a) if (!b.has(v)) return false; // compares primitives by value, objects by reference
    return true;
  }

  const keysA = Reflect.ownKeys(a);
  const keysB = Reflect.ownKeys(b);
  if (keysA.length !== keysB.length) return false;
  return keysA.every(k => Object.prototype.hasOwnProperty.call(b, k) && deepEqual(a[k], b[k], seen));
}

deepEqual({ a: [1, { b: 2 }] }, { a: [1, { b: 2 }] }); // true
deepEqual([1, 2], { 0: 1, 1: 2 });                    // false (different prototypes)
```

### Flatten an array
```js
// Recursive, with depth (like Array.prototype.flat)
function flatten(arr, depth = Infinity) {
  if (depth < 1) return arr.slice();
  return arr.reduce(
    (acc, item) => acc.concat(Array.isArray(item) ? flatten(item, depth - 1) : item),
    []
  );
}

// Iterative with a stack: no recursion limit for very deep nesting
function flattenDeep(arr) {
  const stack = [...arr];
  const result = [];
  while (stack.length) {
    const item = stack.pop();
    if (Array.isArray(item)) stack.push(...item);
    else result.push(item);
  }
  return result.reverse();
}

flatten([1, [2, [3, [4]]]]);    // [1, 2, 3, 4]
flatten([1, [2, [3, [4]]]], 1); // [1, 2, [3, [4]]]
```

### Flatten an object
```js
function flattenObject(obj, prefix = '', result = {}) {
  for (const [key, value] of Object.entries(obj)) {
    const path = prefix ? `${prefix}.${key}` : key;
    const isPlainObject = value !== null && typeof value === 'object' && !Array.isArray(value);
    if (isPlainObject && Object.keys(value).length > 0) {
      flattenObject(value, path, result);
    } else {
      result[path] = value;
    }
  }
  return result;
}

flattenObject({ a: 1, b: { c: 2, d: { e: 3 } }, f: [1, 2] });
// { a: 1, 'b.c': 2, 'b.d.e': 3, f: [1, 2] }
// Ask the interviewer whether arrays should become 'f.0', 'f.1'. If so, drop the !Array.isArray check.

// The reverse: unflatten
function unflatten(flat) {
  const result = {};
  for (const [path, value] of Object.entries(flat)) {
    const keys = path.split('.');
    keys.reduce((node, key, i) => (node[key] ??= i === keys.length - 1 ? value : {}), result);
  }
  return result;
}
```

### Curry
```js
function curry(fn) {
  return function curried(...args) {
    if (args.length >= fn.length) return fn.apply(this, args);     // enough arguments: call it
    return (...more) => curried.apply(this, [...args, ...more]);   // otherwise collect more
  };
}

const add3 = curry((a, b, c) => a + b + c);
add3(1)(2)(3);  // 6
add3(1, 2)(3);  // 6
add3(1)(2, 3);  // 6
```
Note: `fn.length` doesn't count default or rest parameters.

### `sum(1)(2)(3)()`: infinite currying
```js
function sum(a) {
  return function next(b) {
    if (b === undefined) return a;  // an empty call ends the chain
    return sum(a + b);
  };
}
sum(1)(2)(3)();    // 6

// Variant without the final (): use valueOf/toString
function sum2(a) {
  const next = b => sum2(a + b);
  next.valueOf = () => a;
  next.toString = () => String(a);
  return next;
}
+sum2(1)(2)(3);    // 6
```

### Compose and pipe
```js
const compose = (...fns) => x => fns.reduceRight((acc, fn) => fn(acc), x); // right to left
const pipe    = (...fns) => x => fns.reduce((acc, fn) => fn(acc), x);      // left to right

const slugify = pipe(s => s.trim(), s => s.toLowerCase(), s => s.replace(/\s+/g, '-'));
slugify('  Hello World ');  // "hello-world"

// Async pipe
const pipeAsync = (...fns) => x => fns.reduce((p, fn) => p.then(fn), Promise.resolve(x));
```

### Event emitter
```js
class EventEmitter {
  #events = new Map(); // event name → array of listeners

  on(event, listener) {
    if (!this.#events.has(event)) this.#events.set(event, []);
    this.#events.get(event).push(listener);
    return () => this.off(event, listener); // an unsubscribe function is handy
  }

  off(event, listener) {
    const list = this.#events.get(event);
    if (!list) return;
    const i = list.findIndex(l => l === listener || l.original === listener);
    if (i !== -1) list.splice(i, 1);
    if (list.length === 0) this.#events.delete(event);
  }

  once(event, listener) {
    const wrapper = (...args) => {
      this.off(event, wrapper);
      listener.apply(this, args);
    };
    wrapper.original = listener; // so off(event, listener) also removes a once-listener
    return this.on(event, wrapper);
  }

  emit(event, ...args) {
    const list = this.#events.get(event);
    if (!list) return false;
    [...list].forEach(l => l.apply(this, args)); // copy, so listeners removed during emit don't break the loop
    return true;
  }
}

const bus = new EventEmitter();
const unsubscribe = bus.on('login', user => console.log('hi', user));
bus.once('login', () => console.log('first login only'));
bus.emit('login', 'K'); // hi K, first login only
bus.emit('login', 'K'); // hi K
unsubscribe();
```

### LRU cache
**Requirement:** `get` and `put` in O(1); when full, remove the **least recently used** entry.

**Version 1, with a Map** (a `Map` remembers insertion order, so the first key is the oldest):
```js
class LRUCache {
  #capacity;
  #map = new Map();
  constructor(capacity) { this.#capacity = capacity; }

  get(key) {
    if (!this.#map.has(key)) return -1;
    const value = this.#map.get(key);
    this.#map.delete(key);       // move to the "most recent" end
    this.#map.set(key, value);
    return value;
  }

  put(key, value) {
    if (this.#map.has(key)) this.#map.delete(key);
    else if (this.#map.size >= this.#capacity) {
      this.#map.delete(this.#map.keys().next().value); // the oldest key
    }
    this.#map.set(key, value);
  }
}
```

**Version 2, with a hash map and a doubly linked list** (when the interviewer says "don't rely on Map order"):
```js
class Node {
  constructor(key, value) { this.key = key; this.value = value; this.prev = this.next = null; }
}

class LRUCacheDLL {
  constructor(capacity) {
    this.capacity = capacity;
    this.map = new Map();
    this.head = new Node(); // dummy: the most recent side
    this.tail = new Node(); // dummy: the least recent side
    this.head.next = this.tail;
    this.tail.prev = this.head;
  }
  #remove(node) { node.prev.next = node.next; node.next.prev = node.prev; }
  #addFront(node) {
    node.next = this.head.next; node.prev = this.head;
    this.head.next.prev = node; this.head.next = node;
  }
  get(key) {
    const node = this.map.get(key);
    if (!node) return -1;
    this.#remove(node); this.#addFront(node);
    return node.value;
  }
  put(key, value) {
    if (this.map.has(key)) {
      const node = this.map.get(key);
      node.value = value;
      this.#remove(node); this.#addFront(node);
      return;
    }
    if (this.map.size >= this.capacity) {
      const lru = this.tail.prev;
      this.#remove(lru);
      this.map.delete(lru.key);
    }
    const node = new Node(key, value);
    this.#addFront(node);
    this.map.set(key, node);
  }
}
```

### Retry with exponential backoff
```js
const sleep = ms => new Promise(resolve => setTimeout(resolve, ms));

async function retry(fn, {
  retries = 3,          // retries AFTER the first attempt
  baseDelay = 300,      // ms
  factor = 2,           // 300, 600, 1200, ...
  maxDelay = 5000,
  shouldRetry = () => true,
} = {}) {
  for (let attempt = 0; ; attempt++) {
    try {
      return await fn(attempt);
    } catch (err) {
      if (attempt >= retries || !shouldRetry(err)) throw err;
      const delay = Math.min(maxDelay, baseDelay * factor ** attempt);
      await sleep(Math.random() * delay); // "full jitter": stops many clients retrying at the same moment
    }
  }
}

// Retry only errors that may go away: network errors, 429, 5xx. Not 400, 401, 404.
const data = await retry(
  async () => {
    const res = await fetch('/api/orders');
    if (!res.ok) throw Object.assign(new Error(`HTTP ${res.status}`), { status: res.status });
    return res.json();
  },
  { shouldRetry: e => !e.status || e.status === 429 || e.status >= 500 }
);
```
**Talking points:**
- **Exponential backoff** spreads the load out.
- **Jitter** avoids the "thundering herd", where every client retries at the same moment.
- **Only retry idempotent operations**, or send an idempotency key.
- **Cap the attempts**, and consider a circuit breaker.

### Promise pool (concurrency limit)
**Task:** run N async tasks with at most `limit` running at once, and keep the results in input order.
```js
async function promisePool(tasks, limit) {
  const results = new Array(tasks.length);
  let nextIndex = 0;

  async function worker() {
    while (nextIndex < tasks.length) {
      const i = nextIndex++;           // safe: JavaScript is single-threaded and nothing awaits in between
      results[i] = await tasks[i]();   // each task is a FUNCTION that returns a promise
    }
  }

  const workers = Array.from({ length: Math.min(limit, tasks.length) }, () => worker());
  await Promise.all(workers);          // rejects on the first failure (like Promise.all)
  return results;
}

// Usage: upload 100 files, 5 at a time
const tasks = files.map(file => () => upload(file));
const uploaded = await promisePool(tasks, 5);
```
**Follow-up questions:**
- **Why must tasks be functions?** A promise starts running the moment it is created. To control when work **starts**, you must pass a function that creates the promise.
- **Collecting all outcomes instead of failing fast:** wrap each task, `results[i] = await tasks[i]().then(v => ({ status: 'fulfilled', value: v }), e => ({ status: 'rejected', reason: e }))`.
- **Real-world uses:** limiting parallel API calls (rate limits), chunked uploads, crawling.

---

## 18. Memory leaks and garbage collection

### How garbage collection works
- JavaScript frees memory automatically. An object is kept while it is **reachable** from a **root**: global variables, the current call stack, and closures that are still in use.
- **Mark and sweep:**
  1. Start from the roots and **mark** every object you can reach by following references.
  2. **Sweep:** free everything that wasn't marked.
  - Circular references are not a problem. Two objects pointing at each other but unreachable from a root are both freed. (The old **reference counting** approach leaked on cycles.)
- **V8 is generational:**
  - Most objects die young, so new objects go to a small **young generation** that is collected often and cheaply (a "scavenge").
  - Survivors are promoted to the **old generation**, which is collected less often with mark-sweep-compact.
  - Much of this work runs incrementally or concurrently, to avoid long pauses.

### Common causes of leaks
1. **Accidental globals:** assigning to an undeclared variable in sloppy mode.
2. **Forgotten timers:** a `setInterval` never cleared keeps its callback and everything it references.
3. **Event listeners never removed**, especially in SPAs where components mount and unmount.
4. **Closures** keeping large objects alive longer than needed.
5. **Detached DOM nodes:** removed from the page but still referenced from JavaScript (an array, a cache, a listener).
6. **Unbounded caches:** a `Map` or object that only grows. Use an LRU limit or a `WeakMap`.
7. **Subscriptions** (WebSocket, observables, an event bus) that are never unsubscribed.
8. **`console.log` of big objects** (DevTools keeps them alive while open).

### React example
```js
useEffect(() => {
  const id = setInterval(poll, 5000);
  window.addEventListener('resize', onResize);
  const controller = new AbortController();
  fetch(url, { signal: controller.signal });
  return () => {                         // the cleanup prevents leaks
    clearInterval(id);
    window.removeEventListener('resize', onResize);
    controller.abort();
  };
}, []);
```

### How to find leaks
- **Chrome DevTools → Memory:**
  1. Take a **heap snapshot**.
  2. Do the action several times.
  3. Take another snapshot and **compare** them. Look for growing counts and "Detached" DOM nodes.
- **Allocation timeline:** shows memory that is allocated and never freed.
- **Performance monitor:** watch the JS heap size and DOM node count over time.
- **Node:** `node --inspect` with Chrome DevTools, heap snapshots, `process.memoryUsage()`, clinic.js.

---

## 19. Proxy and Reflect

### Proxy
It wraps an object and lets you **intercept operations** through "traps": `get`, `set`, `has` (`in`), `deleteProperty`, `ownKeys`, `apply` (function calls), `construct` (`new`), `defineProperty` and more.

### Reflect
A built-in object with methods that match each trap (`Reflect.get`, `Reflect.set` and so on). Inside a trap, use it to perform the **default behaviour correctly**, including passing the right `receiver` for getters.

```js
// Validation
const user = new Proxy({}, {
  set(target, prop, value, receiver) {
    if (prop === 'age' && (!Number.isInteger(value) || value < 0)) {
      throw new TypeError('age must be a positive integer');
    }
    return Reflect.set(target, prop, value, receiver); // the set trap must return true
  },
});
user.age = 30;   // ok
user.age = -1;   // TypeError

// Negative array indices
const arr = new Proxy([1, 2, 3], {
  get(target, prop, receiver) {
    const i = Number(prop);
    if (Number.isInteger(i) && i < 0) return target[target.length + i];
    return Reflect.get(target, prop, receiver);
  },
});
arr[-1]; // 3

// Default values / safe access
const withDefault = (obj, fallback) =>
  new Proxy(obj, { get: (t, p, r) => (p in t ? Reflect.get(t, p, r) : fallback) });
```

**Real uses:**
- Vue 3 reactivity (tracking reads and writes)
- validation and data binding
- logging and profiling
- read-only views of objects
- API clients where `api.users.get()` builds the URL
- mocking in tests

### Tricky questions
- **What if the `set` trap returns `false`?** In strict mode the assignment throws TypeError.
- **Proxying a `Map` or `Date`:** methods like `map.get` fail with "incompatible receiver", because they need the real object's internal slots. Bind the methods to the target in the `get` trap.
- **Performance:** proxies are slower than plain property access, so don't use them in hot loops.
- **`Object.defineProperty` vs Proxy (Vue 2 vs Vue 3):** `defineProperty` can't detect **new** properties or array index changes. A Proxy can.

---

## 20. The browser

### How a page renders (the critical rendering path)
1. **HTML → DOM.** The parser builds the DOM tree.
2. **CSS → CSSOM.** CSS is **render-blocking**: nothing is painted until the CSSOM is ready.
3. **JavaScript:** a plain `<script>` is **parser-blocking**. Parsing stops while it downloads and runs, because it might change the DOM.
4. **Render tree** = DOM + CSSOM, with **visible** nodes only (`display: none` is left out).
5. **Layout (reflow):** works out the size and position of every box.
6. **Paint:** fills in pixels (text, colours, borders, shadows) on layers.
7. **Composite:** the GPU combines the layers into the final image.

**`async` vs `defer` vs `type="module"`:**

| | Download | Runs | Order kept |
|---|---|---|---|
| `<script>` | Blocks parsing | Immediately | Yes |
| `async` | In parallel | As soon as it's downloaded (may interrupt parsing) | **No** |
| `defer` | In parallel | After the HTML is parsed, before `DOMContentLoaded` | Yes |
| `type="module"` | In parallel | Deferred by default | Yes |

Use `defer` for app scripts and `async` for independent scripts such as analytics.

**Speeding up first render:**
- inline the critical CSS and load the rest later
- `defer` your scripts
- `preload` key resources (the hero image, fonts)
- `preconnect` to API and CDN origins
- shrink JavaScript and CSS
- use server-side rendering when the first paint matters

### Reflow vs repaint
- **Reflow (layout):** **geometry** changes: width, height, adding or removing elements, font size, `display`, reading layout values after a change. **Expensive**, and it can spread to parent and child elements. It always leads to a repaint.
- **Repaint:** only **appearance** changes: `color`, `background`, `visibility`, `box-shadow`. Cheaper.
- **Compositing only:** `transform` and `opacity` can skip layout and paint entirely, so animate these.

**Layout thrashing:** alternating reads and writes forces the browser to lay out again on every read.
```js
// Bad: read, write, read, write... a forced reflow every time
items.forEach(el => { el.style.width = el.offsetWidth + 10 + 'px'; });

// Good: all the reads first, then all the writes
const widths = items.map(el => el.offsetWidth);
requestAnimationFrame(() => items.forEach((el, i) => { el.style.width = widths[i] + 10 + 'px'; }));
```
Other fixes:
- change a class instead of many separate styles
- build DOM in a `DocumentFragment` and insert it once
- use `transform` instead of `top`/`left` for animation
- `will-change`, used sparingly

### Web Workers
- Run JavaScript on a **separate thread**, so heavy work doesn't freeze the UI.
- **No access to the DOM** (no `window` or `document`). They talk to the page with `postMessage`. Data is **copied** (structured clone), or **transferred** at zero cost for `ArrayBuffer`s.
- **Uses:** parsing big files (CSV, JSON), image or video processing, encryption, heavy sorting and filtering, syntax highlighting.

```js
// main.js
const worker = new Worker(new URL('./worker.js', import.meta.url), { type: 'module' });
worker.postMessage(bigArray);
worker.onmessage = e => render(e.data);

// worker.js
self.onmessage = e => {
  const result = e.data.sort((a, b) => a - b);
  self.postMessage(result);
};
```

**Other kinds of worker:**
- **Shared Worker:** shared between tabs of the same origin.
- **Service Worker:** a different job. It sits between the page and the network as a proxy, enabling offline caching (PWAs), push notifications and background sync. It runs even when the page is closed.

### Storage

| | Cookies | localStorage | sessionStorage | IndexedDB |
|---|---|---|---|---|
| Size | About 4 KB each | About 5–10 MB | About 5 MB | Large (hundreds of MB or more) |
| Lifetime | Until expiry or the session ends | Until cleared | **Until the tab closes** (one per tab) | Until cleared |
| Sent to the server | **With every request** | No | No | No |
| Readable by JavaScript | Yes, unless `HttpOnly` | Yes | Yes | Yes |
| API | String | Synchronous, strings only | Synchronous, strings only | Asynchronous, structured data |
| Scope | Domain and path | Origin | Origin **and tab** | Origin |

**Where to keep an auth token?**
- `localStorage` can be read by any script, so **one XSS bug steals it**.
- Prefer an **`HttpOnly; Secure; SameSite=Lax/Strict` cookie**. JavaScript can't read it, and `SameSite` together with a CSRF token protects against CSRF.
- Another option: keep the access token **in memory** and the refresh token in an `HttpOnly` cookie.

---

## 21. Web security

### CORS (Cross-Origin Resource Sharing)
- **Same-origin policy:** a page can read responses only from its **own origin**, meaning the same scheme, host and port. `https://app.com` and `https://api.app.com` are **different** origins.
- **CORS** is how a **server allows** other origins to read its responses, using headers:
  - `Access-Control-Allow-Origin: https://app.com` (or `*`)
  - `Access-Control-Allow-Methods`, `Access-Control-Allow-Headers`
  - `Access-Control-Allow-Credentials: true`, which is needed to send cookies. The origin then **can't be `*`**, and the client must set `credentials: 'include'`.
- **Preflight:** for "non-simple" requests, the browser first sends an `OPTIONS` request to ask permission. Non-simple means methods like `PUT`/`DELETE`/`PATCH`, custom headers like `Authorization`, or `Content-Type: application/json`. `Access-Control-Max-Age` caches the answer.

**Key points to say:**
- CORS is **enforced by the browser**. It protects users, not your server: curl and Postman ignore it.
- The request often **reaches the server anyway**. The browser just won't let the page read the response.
- A CORS error is fixed **on the server** (or with a same-origin proxy), not in front-end code.

### XSS (Cross-Site Scripting)
An attacker gets **their script to run on your page**. It can steal tokens, act as the user, or change the page.
- **Stored:** the malicious script is saved in the database (a comment, a profile name) and shown to everyone.
- **Reflected:** the script comes from the URL or request and is echoed back in the response.
- **DOM-based:** front-end code puts unsafe data into the page (`el.innerHTML = location.hash`).

**Prevention:**
- **Escape output.** React escapes `{value}` automatically. The danger zones are `dangerouslySetInnerHTML`, `innerHTML`, `document.write`, `eval` and `new Function`.
- **Sanitize** any HTML you must render (DOMPurify).
- **Check URLs:** block `javascript:` URLs in `href` and `src` coming from users.
- **Content Security Policy** as a second layer of defence.
- **`HttpOnly` cookies**, so stolen script can't read session cookies.
- Validate input on the server too.

### CSRF (Cross-Site Request Forgery)
A malicious site makes the **user's browser send a request** to your site. The browser **attaches the user's cookies automatically**, so the request looks legitimate (for example a hidden form that POSTs to `/transfer`).

**Prevention:**
- **`SameSite` cookies:** `Lax` (the default in modern browsers) or `Strict`. Cross-site POSTs then don't carry the cookie.
- **Anti-CSRF tokens:** a random token in the form or a header that the attacker can't read (the synchronizer token pattern, or the double-submit cookie pattern).
- **Check the `Origin` / `Referer` header** on requests that change data.
- **Never change data on `GET`.**
- **Tokens in an `Authorization` header** are not sent automatically, so they aren't open to CSRF. They are open to XSS if stored in `localStorage`.

**XSS vs CSRF in one line:** XSS runs the attacker's code **inside** your site. CSRF makes your site **trust a request** the user didn't intend.

### Content Security Policy (CSP)
An HTTP response header that tells the browser **which sources are allowed** for scripts, styles, images, frames and connections. Even if an attacker injects a `<script>`, the browser refuses to run it.
```
Content-Security-Policy:
  default-src 'self';
  script-src 'self' 'nonce-r4nd0m';
  style-src 'self';
  img-src 'self' data: https:;
  connect-src 'self' https://api.example.com;
  object-src 'none';
  frame-ancestors 'none';
```
- Use **nonces or hashes** for inline scripts, and avoid `'unsafe-inline'` and `'unsafe-eval'`.
- `frame-ancestors 'none'` blocks **clickjacking** (it replaces `X-Frame-Options`).
- Roll it out with `Content-Security-Policy-Report-Only` first, to see what would break.

### Other things to mention
- HTTPS everywhere, with HSTS.
- **Subresource Integrity** (`integrity="sha384-..."`) on scripts from a CDN.
- Prototype pollution.
- Dependency vulnerabilities (`npm audit`).
- Never put secrets in front-end code.

---

## 22. Performance

### Lazy loading and code splitting
- **Images and iframes:** `<img loading="lazy" width="..." height="...">`. Use an `IntersectionObserver` for custom cases.
- **Code splitting:** `import()` loads code only when needed:
  ```js
  const Chart = React.lazy(() => import('./Chart'));
  // <Suspense fallback={<Spinner/>}><Chart/></Suspense>
  ```
  Split by route first, then by heavy components (charts, editors, maps).
- **Hints:**
  - `preload`: needed for this page, fetch now
  - `prefetch`: probably needed next, fetch when idle
  - `preconnect`: open the connection early

### Tree shaking
The bundler (webpack, Rollup, Vite, esbuild) **removes exports that are never imported**.
- It needs **ES modules**. Static `import`/`export` can be analysed; CommonJS `require` usually can't.
- Mark packages as side-effect free with `"sideEffects": false` in `package.json`.
- Import only what you use: `import debounce from 'lodash-es/debounce'`, not the whole of `lodash`.
- Check the result with a bundle analyser.

### Other common wins
- Minify, and compress with Brotli or gzip.
- Long cache lifetimes for hashed file names (`Cache-Control: max-age=31536000, immutable`). Use a CDN.
- Modern image formats (WebP, AVIF), responsive images (`srcset`, `sizes`), correct dimensions.
- `font-display: swap`, preloading key fonts.
- Virtualize long lists. Debounce and throttle event handlers.
- Avoid layout thrashing (section 20). Move heavy work to Web Workers.
- **React:** avoid unneeded re-renders, memoize where it pays off, split large bundles.

### Core Web Vitals (Google's user-experience metrics)

| Metric | Measures | Good | Typical fixes |
|---|---|---|---|
| **LCP** (Largest Contentful Paint) | When the largest image or text block appears (**loading**) | ≤ 2.5 s | Faster server response (TTFB), CDN, preload the hero image, `fetchpriority="high"`, remove render-blocking CSS and JS, SSR, compressed images |
| **INP** (Interaction to Next Paint, replaced FID in March 2024) | Delay from a click, tap or key press to the next frame (**responsiveness**) | ≤ 200 ms | Break up long tasks (over 50 ms), yield to the main thread (`scheduler.yield()`, `setTimeout`), ship less JavaScript, Web Workers, debounce handlers, avoid heavy re-renders |
| **CLS** (Cumulative Layout Shift) | How much the page jumps around (**visual stability**) | ≤ 0.1 | Set `width`/`height` or `aspect-ratio` on images and video, reserve space for ads and embeds, don't insert content above existing content, `font-display` and preloaded fonts |

Other metrics: **TTFB** (time to first byte), **FCP** (first contentful paint), **TBT** (total blocking time, which tracks INP in lab tests).

**How to measure:**
- **Lab:** Lighthouse, the DevTools Performance panel.
- **Real users (field):** Chrome UX Report, Search Console, the `web-vitals` library sending data to your analytics.

**Sample answer to "The page feels slow, what do you do?":** "Measure first: Lighthouse plus real-user data, to see whether the problem is LCP, INP or CLS. Then:
- **for LCP**, fix the server and the critical path
- **for INP**, find long tasks in the Performance panel
- **for CLS**, reserve space for content

Re-measure after each change."

---

## 23. Mixed bag of tricky output questions

```js
// 1
console.log(typeof null, null instanceof Object);   // "object" false

// 2
console.log(0.1 * 3);                                // 0.30000000000000004

// 3
console.log(Math.max(), Math.min());                 // -Infinity Infinity

// 4
console.log(parseInt(0.0000005));                    // 5   (String(0.0000005) is "5e-7")

// 5
const a = {}, b = { key: 'b' }, c = { key: 'c' };
a[b] = 123;
a[c] = 456;
console.log(a[b]);                                   // 456: both keys become "[object Object]"

// 6
const arr = [1, 2, 3];
arr[10] = 11;
console.log(arr.length);                             // 11 (with holes in between)

// 7
function f() {
  return
  { a: 1 };
}
console.log(f());                                    // undefined: a semicolon is inserted after `return`

// 8
let i = 0;
console.log(i++ + ++i);                              // 2   (0 + 2)

// 9
console.log([..."hello"].reverse().join(''));        // "olleh"

// 10
const x = [1, 2, 3];
delete x[1];
console.log(x, x.length);                            // [1, <1 empty item>, 3] 3

// 11
console.log(('b' + 'a' + +'a' + 'a').toLowerCase()); // "banana"

// 12
console.log([1, 2, 3].map(n => { n * 2; }));         // [undefined, undefined, undefined]: braces with no return

// 13
const obj = { a: 1 };
const copy = obj;
copy.a = 2;
console.log(obj.a);                                  // 2: same reference

// 14
console.log(!!'false', !!'', !![], !!{});            // true false true true

// 15
console.log([] instanceof Object, typeof []);        // true "object"

// 16
for (const k in [7, 8, 9]) console.log(typeof k);    // "string" x3: for...in gives KEYS as strings

// 17
console.log(String(Symbol('a')));                    // "Symbol(a)"  (but 'x' + Symbol('a') throws TypeError)

// 18
setTimeout(() => console.log('t'), 0);
queueMicrotask(() => console.log('m'));
(async () => console.log('a'))();
console.log('s');
// a, s, m, t: the async IIFE body runs synchronously up to its end

// 19
const p = Promise.resolve();
p.then(() => console.log(1));
console.log(2);
p.then(() => console.log(3));
// 2, 1, 3

// 20
console.log(1 + -'1' + '2');                         // "02"  (1 + -1 = 0, then "0" + "2")
```

---

### How to answer well in the interview
1. **Say the rule first**, then show the example ("`this` depends on how the function is called. Here it's a plain call, so...").
2. For output questions, **say out loud** what goes on the call stack, the microtask queue and the macrotask queue.
3. For live coding: clarify the requirements, write the simple version, then improve it (handle `this` and arguments, edge cases, cancellation, errors), and give the **time and space complexity**.
4. **Connect it to real work:** where you used debounce, a promise pool or a CSP header in a real project.
