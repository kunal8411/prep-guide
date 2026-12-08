# TypeScript: Interview Answers (Basic to Advanced)

Each topic has an explanation, an **"In plain words"** version for the harder ideas, code with the result or compiler error in comments, and **tricky questions with answers** at the end. Examples assume TypeScript 5.x with `"strict": true` unless stated otherwise.

> **One idea to keep in mind the whole way through:** TypeScript types exist **only at compile time**. The compiler checks them and then **erases** them. The JavaScript that runs has no types, no interfaces and no generics. Many "tricky" questions are really about this one fact.

---

## Contents

**Basics**
1. `type` vs `interface`, union vs intersection, literal types
2. `any` vs `unknown` vs `never` vs `void`
3. Enums vs string-literal unions vs `as const`
4. Optional and readonly properties, access modifiers, abstract classes

**Intermediate**
5. Narrowing: `typeof`, `in`, `instanceof`, discriminated unions, type guards, assertion functions
6. Generics: constraints, defaults, generic functions, classes and components
7. `keyof`, `typeof` (type-level), indexed access types
8. Utility types
9. `satisfies` vs type annotations, function overloads

**Advanced**
10. Mapped types
11. Conditional types and `infer`
12. Template literal types
13. Build your own utility types (live-coding)
14. Structural typing, excess property checks, variance
15. `tsconfig` strict flags, `.d.ts` files, typing third-party libraries
16. Typing React
17. Compile-time vs runtime safety: validating with zod
18. Mixed bag of tricky questions
19. Quick-revision cheat sheet

---

# BASICS

## 1. `type` vs `interface`, union vs intersection, literal types

### What each one is
- **`interface`** describes the shape of an **object** (or a class, or a function signature). It can be extended with `extends` and **re-opened** (declaration merging).
- **`type`** (a *type alias*) gives a name to **any** type: an object shape, but also a union, an intersection, a tuple, a primitive, a function, a mapped or conditional type.

```ts
interface User {
  id: number;
  name: string;
}

type UserT = {
  id: number;
  name: string;
};

// Only `type` can do these:
type Id = number | string;                  // union
type Pair = [number, number];               // tuple
type Status = 'active' | 'blocked';         // literal union
type Getter<T> = () => T;                   // function type
type ReadonlyUser = Readonly<User>;         // result of a utility / mapped type
```

### The differences that matter

| | `interface` | `type` |
|---|---|---|
| Object shapes | Yes | Yes |
| Unions, tuples, primitives, mapped and conditional types | No | Yes |
| Extending | `interface B extends A {}` | `type B = A & { ... }` |
| **Declaration merging** (declare twice, they combine) | **Yes** | No: "Duplicate identifier" |
| Error messages | Shows the interface name | Sometimes expands the whole shape |
| Conflicting members when extending | **Error at the `extends`** | Intersection silently gives `never` for that property |
| `implements` in a class | Yes | Yes, if it's an object type (not a union) |
| Performance in big codebases | Slightly better (cached by name) | Large intersections can be slower to check |

### Declaration merging
Two `interface` declarations with the same name in the same scope **merge** into one. This is how libraries let you add fields to their types (for example `Window`, or Express's `Request`).

```ts
interface Box { width: number; }
interface Box { height: number; }

const b: Box = { width: 1, height: 2 };     // OK: Box has both

type Box2 = { width: number };
type Box2 = { height: number };              // Error: Duplicate identifier 'Box2'.
```

Real-world use: **module augmentation**.
```ts
// types/express.d.ts
import 'express';
declare module 'express-serve-static-core' {
  interface Request {
    user?: { id: string; roles: string[] };
  }
}
// Now req.user is typed everywhere.

declare global {
  interface Window {
    SBFE: Record<string, (...args: unknown[]) => void>;
  }
}
```

### Extending: `extends` vs `&`
```ts
interface Animal { name: string; }
interface Dog extends Animal { bark(): void; }

type AnimalT = { name: string };
type DogT = AnimalT & { bark(): void };
```

The difference appears when members **conflict**:
```ts
interface A { x: string; }
interface B extends A { x: number; }
// Error: Interface 'B' incorrectly extends interface 'A'.
//   Types of property 'x' are incompatible.

type C = { x: string } & { x: number };
// No error here! C['x'] is string & number, which is `never`.
const c: C = { x: 1 };  // Error only now: Type 'number' is not assignable to type 'never'.
```
`extends` fails early and clearly; `&` fails late and confusingly.

### Which should I use?
A common, defensible rule:
- **`interface`** for object shapes that are public (props, API models, things others may extend or augment).
- **`type`** for unions, tuples, function types, and anything computed (mapped, conditional, utility types).

Saying "either works for plain objects, I pick one and stay consistent, and I need `type` for unions" is a good interview answer.

### Union (`|`) vs intersection (`&`)
- **Union `A | B`**: the value is **either** an A **or** a B. You may only use what **both** have in common, until you narrow.
- **Intersection `A & B`**: the value is **both** an A **and** a B. It has **all** the members of both.

```ts
type Cat = { meow(): void; name: string };
type Dog = { bark(): void; name: string };

function pet(a: Cat | Dog) {
  a.name;      // OK: both have name
  a.meow();    // Error: Property 'meow' does not exist on type 'Dog'.
}

type CatDog = Cat & Dog;
const cd: CatDog = { name: 'x', meow() {}, bark() {} }; // must have everything
```

> **In plain words:** think of types as **sets of values**. `string` is the set of all strings. A **union** is the *bigger* set (values in A *or* B), so you know *less* about any one value. An **intersection** is the *smaller* set (values in A *and* B), so you know *more*. That is why the names feel backwards: `Cat | Dog` has *fewer* usable properties, and `Cat & Dog` has *more*.

Intersections of primitives that can't overlap are `never`:
```ts
type X = string & number;   // never: no value is both
```

### Literal types
A literal type is a type with **exactly one value**: `'GET'`, `42`, `true`.
```ts
let method: 'GET' | 'POST' = 'GET';
method = 'PUT';   // Error: Type '"PUT"' is not assignable to type '"GET" | "POST"'.
```

**Widening:** `let` widens literals, `const` keeps them.
```ts
const a = 'hello';   // type: "hello"
let b = 'hello';     // type: string   (it can be reassigned, so TS widens)

const obj = { method: 'GET' };   // { method: string }: object properties are mutable, so they widen
const obj2 = { method: 'GET' } as const; // { readonly method: "GET" }
```

This causes a classic error:
```ts
function request(url: string, method: 'GET' | 'POST') {}
const opts = { url: '/api', method: 'GET' };
request(opts.url, opts.method);
// Error: Argument of type 'string' is not assignable to parameter of type '"GET" | "POST"'.
// Fixes: `as const`, annotate `const opts: { url: string; method: 'GET' | 'POST' }`, or use `satisfies`.
```

### Tricky questions

**Q1. Can a class `implements` a `type`?**
Yes, as long as the type is an object type (or an intersection of object types). It cannot implement a **union** type: "A class can only implement an object type or intersection of object types with statically known members."

**Q2. Can an interface extend a type alias?**
Yes, if the alias is an object type: `type A = { x: number }; interface B extends A { y: number }` works. It can't extend a union.

**Q3. What is the type of `C`?**
```ts
type C = { a: string } & { a: number };
```
`{ a: never }`. Not an error at the declaration; you just can never create a value of it. (If both were *discriminant* literal properties, like `{ kind: 'a' } & { kind: 'b' }`, TypeScript reduces the whole thing to `never`.)

**Q4. Why does `interface` merging matter for libraries?**
Libraries ship types you can't edit. Merging lets you **add** properties (to `Window`, `Request`, `ProcessEnv`, a theme type) from your own code without forking the library.

**Q5. `type A = string | number; type B = string & number;` What are A and B?**
A accepts strings or numbers. B is `never`.

**Q6. What does `keyof (A | B)` give vs `keyof (A & B)`?**
`keyof (A | B)` = keys common to **both** (`keyof A & keyof B`). `keyof (A & B)` = keys of **either** (`keyof A | keyof B`). The flip again comes from the set view: a union knows less, so fewer keys are safe.

**Q7. Is there any runtime difference between `type` and `interface`?**
No. Both are erased completely. Neither exists in the emitted JavaScript.

---

## 2. `any` vs `unknown` vs `never` vs `void`

| Type | Meaning | Can assign *anything to it*? | Can assign *it to anything*? | Can use it (call, access props)? |
|---|---|---|---|---|
| `any` | "Turn off type checking" | Yes | **Yes** | **Yes, no checks** |
| `unknown` | "Some value, I don't know what yet" | Yes | Only to `unknown` / `any` | **No, narrow first** |
| `never` | "This can't happen / no value" | **Nothing** (except `never`) | **Yes** (to every type) | n/a |
| `void` | "Return value isn't meant to be used" | `undefined` (and `any`) | Only to `void`/`unknown`/`any` | No |

### `any`: the escape hatch
`any` switches the checker off for that value, **and it spreads**: whatever you get out of an `any` is also `any`.
```ts
let x: any = 'hello';
x.foo.bar();        // compiles, crashes at runtime
const n: number = x; // compiles: any is assignable to everything
```
Sources of hidden `any`: `JSON.parse` (returns `any`), untyped libraries, `catch (e)` in older configs, missing annotations when `noImplicitAny` is off.

### `unknown`: the safe "any"
You can put anything into `unknown`, but you can't **do** anything with it until you prove what it is.
```ts
let v: unknown = JSON.parse('{"a":1}');
v.a;                 // Error: 'v' is of type 'unknown'.
if (typeof v === 'object' && v !== null && 'a' in v) {
  console.log(v.a);  // OK after narrowing (TS 4.9+ narrows `in` on unknown objects)
}
```
**Rule of thumb:** use `unknown` for anything that comes from outside (API responses, `JSON.parse`, `catch` variables, `postMessage`) and narrow or validate it (see section 17).

With `useUnknownInCatchVariables` (part of `strict`), `catch (e)` gives `e: unknown`:
```ts
try { risky(); }
catch (e) {
  console.log(e.message);                         // Error: 'e' is of type 'unknown'.
  if (e instanceof Error) console.log(e.message); // OK
}
```
Why? Because JavaScript can `throw` anything: `throw 'oops'`, `throw 42`.

### `never`: the empty type
`never` has **no values**. It shows up in three places:
1. **Functions that never return** (throw or loop forever).
2. **Impossible branches** after narrowing has ruled everything out.
3. **Results of type operations** that produce nothing (`string & number`, `Exclude<'a', 'a'>`).

```ts
function fail(msg: string): never {
  throw new Error(msg);
}

function infinite(): never {
  while (true) {}
}
```

**Exhaustiveness checking (very commonly asked):**
```ts
type Shape =
  | { kind: 'circle'; r: number }
  | { kind: 'square'; side: number };

function area(s: Shape): number {
  switch (s.kind) {
    case 'circle': return Math.PI * s.r ** 2;
    case 'square': return s.side ** 2;
    default: {
      const _exhaustive: never = s;   // s is `never` here: all cases handled
      return _exhaustive;
    }
  }
}

// Later someone adds { kind: 'triangle'; ... } to Shape.
// Now in `default`, s is the triangle, and the line errors:
// Type '{ kind: "triangle"; ... }' is not assignable to type 'never'.
// The compiler points you to every switch you forgot to update.
```

> **In plain words:** `never` is the empty set. Because the empty set fits inside every set, `never` is assignable to every type. Because nothing fits inside the empty set, nothing (except `never`) is assignable to `never`. That is exactly why the exhaustiveness trick works: if a case is left over, it isn't "nothing", so assigning it to `never` fails.

In unions, `never` disappears: `string | never` is just `string`. This is what makes `Exclude` work (section 11).

### `void`: "don't use the result"
```ts
function log(msg: string): void {
  console.log(msg);
}
```
- A function typed `(): void` may still **return a value** when it is a *callback type*, and the caller is told to ignore it. This is on purpose, so you can write `arr.forEach(x => list.push(x))` even though `push` returns a number.
```ts
type Cb = () => void;
const f: Cb = () => 42;        // OK: contextual void return allows any value
const r = f();                 // r: void, you can't use it as a number

function g(): void {
  return 42;                   // Error: Type 'number' is not assignable to type 'void'.
}
```
- `void` vs `undefined`: a function returning `undefined` must `return undefined` (or, since TS 5.1, may have no return). `void` says "the result isn't meaningful".

### Tricky questions

**Q1. `unknown` vs `any`: which one would you use for an API response and why?**
`unknown`, because it forces you to check or validate before use. `any` lets a typo like `res.data.usr.name` compile and crash in production.

**Q2. What is `keyof any`?**
`string | number | symbol` (the types that can be object keys). This is the constraint you'll see as `PropertyKey`.

**Q3. What is `keyof unknown` and `keyof never`?**
`keyof unknown` is `never` (you know nothing, so no keys are safe). `keyof never` is `string | number | symbol` (the empty set "has" every key, vacuously).

**Q4. Why does this compile?**
```ts
const fn: () => void = () => 'hello';
```
Function types returning `void` accept functions returning anything. It's a deliberate substitutability rule so callbacks are easy to pass.

**Q5. What's the type of `x`?**
```ts
function f(v: string | number) {
  if (typeof v === 'string') {}
  else if (typeof v === 'number') {}
  else { const x = v; }
}
```
`never`. Both members were ruled out.

**Q6. Is `null` assignable to `void`?**
Under `strictNullChecks`, **no**. Only `undefined` is. Without strict null checks, both are.

**Q7. When would a function's return type be inferred as `never`?**
For a **function expression or arrow function** whose body always throws, TS infers `never`. For a **function declaration** it infers `void` (for backwards compatibility), so annotate `: never` explicitly when you need it, for example for an `assertNever` helper.

---

## 3. Enums vs string-literal unions vs `as const`

### Numeric enums
```ts
enum Direction { Up, Down, Left, Right }   // 0, 1, 2, 3
Direction.Up;          // 0
Direction[0];          // "Up": numeric enums get a REVERSE mapping
```
The emitted JavaScript is a real object:
```js
var Direction;
(function (Direction) {
  Direction[Direction["Up"] = 0] = "Up";
  Direction[Direction["Down"] = 1] = "Down";
  // ...
})(Direction || (Direction = {}));
```

**Numeric enum gotcha:** before TS 5.0 any number was assignable to a numeric enum. Since 5.0, literal values that aren't members are errors, but a plain `number` variable is still accepted:
```ts
enum E { A = 1, B = 2 }
let e: E = 99;          // TS 5.0+: Error, 99 isn't a member
const n: number = 99;
e = n;                  // still allowed: numbers flow into numeric enums
```

### String enums
```ts
enum Status { Active = 'ACTIVE', Blocked = 'BLOCKED' }
let s: Status = Status.Active;
s = 'ACTIVE';           // Error: Type '"ACTIVE"' is not assignable to type 'Status'.
```
String enums are **nominal**: you must use `Status.Active`, the raw string isn't accepted. No reverse mapping.

### `const enum`
```ts
const enum Color { Red = 'RED', Blue = 'BLUE' }
const c = Color.Red;    // emitted as: const c = "RED" /* Color.Red */;
```
Inlined at compile time, no object emitted. **Problems:** doesn't work with `isolatedModules` (Babel, esbuild, SWC, Vite compile one file at a time and can't inline values from another file), and is a trap in published `.d.ts` files. Most teams avoid it.

### String-literal unions
```ts
type Status = 'active' | 'blocked';
function setStatus(s: Status) {}
setStatus('active');     // OK, plain strings work
setStatus('deleted');    // Error
```
- Zero runtime code.
- Plays nicely with JSON from APIs (plain strings).
- But you have **no runtime list** of the values to loop over or validate against.

### `as const` objects: the best of both
```ts
const STATUS = {
  Active: 'active',
  Blocked: 'blocked',
} as const;

type Status = (typeof STATUS)[keyof typeof STATUS];   // 'active' | 'blocked'

STATUS.Active;                     // usable at runtime like an enum
Object.values(STATUS);             // ['active', 'blocked'] for dropdowns / validation
setStatus('active');               // plain strings still accepted
```
Also for arrays:
```ts
const ROLES = ['admin', 'editor', 'viewer'] as const;
type Role = (typeof ROLES)[number];          // 'admin' | 'editor' | 'viewer'
const isRole = (x: string): x is Role => (ROLES as readonly string[]).includes(x);
```

### What `as const` does exactly
1. Literals don't widen (`'a'` stays `'a'`, not `string`).
2. Object properties become `readonly`.
3. Arrays become `readonly` **tuples** (`readonly ['admin', 'editor', 'viewer']`).

### Comparison

| | `enum` | `const enum` | Literal union | `as const` object |
|---|---|---|---|---|
| Runtime object | Yes | No (inlined) | No | Yes |
| Accepts raw string | No (string enum) | No | Yes | Yes |
| Iterate values | Yes (careful with numeric reverse map) | No | No | Yes |
| Works with `isolatedModules` / Babel | Yes | **No** | Yes | Yes |
| Tree-shakeable | Poorly (IIFE) | Yes | Yes | Yes |
| Erasable syntax only (Node's type stripping, `erasableSyntaxOnly`) | **No** | **No** | Yes | Yes |

**Recommended answer:** "I prefer literal unions, or an `as const` object when I also need the values at runtime. I use enums only where the codebase already does. `const enum` I avoid because of `isolatedModules`." Note that Node 22+ can run `.ts` files by *stripping* types, which can't handle enums (they generate code). That's a modern reason enums are falling out of favour.

### Tricky questions

**Q1. What does `Direction[Direction.Up]` return for a numeric enum?**
`'Up'`, through the reverse mapping.

**Q2. What does `Object.keys(Direction)` return for `enum Direction { Up, Down }`?**
`['0', '1', 'Up', 'Down']`. Both the forward and reverse keys. A common bug when building dropdowns from numeric enums. String enums don't have this problem.

**Q3. Why can't I pass `'ACTIVE'` to a param of type `Status` (string enum)?**
String enum members are nominal (opaque). Only `Status.Active` is accepted. Use a literal union if you want raw strings.

**Q4. How do you get a union of an enum's values as a type?**
For a string enum: `` `${Status}` `` gives `'ACTIVE' | 'BLOCKED'`. For any enum, `keyof typeof Status` gives the **key** names (`'Active' | 'Blocked'`).

**Q5. What's the difference between `typeof STATUS` and `keyof typeof STATUS`?**
`typeof STATUS` is the object's type `{ readonly Active: 'active'; readonly Blocked: 'blocked' }`. `keyof typeof STATUS` is `'Active' | 'Blocked'`. To get the **values**, index: `(typeof STATUS)[keyof typeof STATUS]`.

**Q6. Can you use `as const` on a value computed at runtime?**
No. `as const` only applies to literal expressions (`'x'`, `{...}`, `[...]`). `getValue() as const` is an error.

---

## 4. Optional and readonly properties, access modifiers, abstract classes

### Optional properties `?`
```ts
interface Options {
  timeout?: number;        // number | undefined, and the key may be missing
}
const o: Options = {};     // OK
o.timeout.toFixed();       // Error: 'o.timeout' is possibly 'undefined'.
o.timeout?.toFixed();      // OK
```
**`timeout?: number` vs `timeout: number | undefined`:**
- `?`: the key can be **absent**.
- `| undefined`: the key must be **present**, but may hold `undefined`.
```ts
interface A { x?: number }
interface B { x: number | undefined }
const a: A = {};           // OK
const b: B = {};           // Error: Property 'x' is missing.
```
With `exactOptionalPropertyTypes: true`, `x?: number` also stops you from *explicitly* writing `{ x: undefined }`.

Optional parameters: `function f(a: string, b?: number)`. Optional params must come after required ones. Default values make a param optional too: `function f(a = 1)`.

### `readonly`
```ts
interface Point { readonly x: number; readonly y: number }
const p: Point = { x: 1, y: 2 };
p.x = 5;                   // Error: Cannot assign to 'x' because it is a read-only property.

const arr: readonly number[] = [1, 2, 3];   // or ReadonlyArray<number>
arr.push(4);               // Error: Property 'push' does not exist on type 'readonly number[]'.
```
- `readonly` is **compile-time only** and **shallow**: `readonly user: { name: string }` lets you change `user.name`. For deep, see `DeepReadonly` in section 13. For runtime, use `Object.freeze`.
- `readonly` vs `const`: `const` is for **variables**, `readonly` is for **properties**.
- **Readonly is not a strong guarantee:** a readonly object is assignable to a mutable type of the same shape.
```ts
const ro: Readonly<{ x: number }> = { x: 1 };
const mut: { x: number } = ro;   // allowed!
mut.x = 2;                       // mutates ro
```
(Readonly *arrays* are stricter: `readonly number[]` is **not** assignable to `number[]`.)

### Access modifiers

| Modifier | Accessible from | Notes |
|---|---|---|
| `public` (default) | Anywhere | |
| `protected` | The class and its subclasses | |
| `private` | Only the class | **Compile-time only**: still visible at runtime, and `obj['secret']` bypasses it |
| `#field` (JS private) | Only the class | **Real runtime privacy** (ES2022) |
| `readonly` | Can be set in the declaration or constructor only | |

```ts
class Account {
  public owner: string;
  protected balance = 0;
  private pin: string;
  #token = 'abc';                      // truly private at runtime
  readonly id: number;

  constructor(owner: string, pin: string, id: number) {
    this.owner = owner;
    this.pin = pin;
    this.id = id;
  }
}

const acc = new Account('A', '1234', 1);
acc.pin;           // Error: Property 'pin' is private.
acc['pin'];        // Compiles! Bracket access escapes `private` (TS allows it on purpose)
acc.#token;        // Error: Property '#token' is not accessible outside class 'Account'
                   //        because it has a private identifier. (Also a runtime SyntaxError in JS.)
```

**Parameter properties** (shorthand):
```ts
class User {
  constructor(public name: string, private readonly id: number) {}
}
// Same as declaring `name` and `id` fields and assigning them in the constructor.
```
(Parameter properties generate code, so they are not allowed under `erasableSyntaxOnly`.)

**`private` vs `#private`:**
- `private`: erased, so it exists on the JS object and shows in `JSON.stringify` and `Object.keys`. Two classes with a same-named `private` member are **not** compatible (private members make classes nominal).
- `#private`: enforced by the JS engine, invisible to `Object.keys`/`JSON.stringify`, can't be reached even with tricks, and each class's `#x` is a different name.

### Abstract classes
An abstract class **cannot be instantiated**. It can have both implemented methods and `abstract` ones that subclasses **must** implement.
```ts
abstract class Shape {
  constructor(public name: string) {}
  abstract area(): number;            // no body
  describe() {                        // shared implementation
    return `${this.name} has area ${this.area().toFixed(2)}`;
  }
}

class Circle extends Shape {
  constructor(private r: number) { super('circle'); }
  area() { return Math.PI * this.r ** 2; }
}

new Shape('x');                 // Error: Cannot create an instance of an abstract class.
new Circle(2).describe();       // "circle has area 12.57"

class Bad extends Shape {}      // Error: Non-abstract class 'Bad' does not implement inherited abstract member 'area'.
```

### Abstract class vs interface

| | Interface | Abstract class |
|---|---|---|
| Implementation code | None | Can share methods and fields |
| Constructor | No | Yes |
| Runtime presence | Erased | A real JS class |
| A class can use | `implements` many | `extends` only one |
| Access modifiers | Everything is public | `protected`, `private` allowed |
| `instanceof` check | Impossible | Possible |

Use an **interface** for a contract; use an **abstract class** when subclasses should share code (Template Method pattern: `describe()` above calls the abstract `area()`).

### Tricky questions

**Q1. Is `private` truly private?**
No. It's only checked by the compiler. At runtime the property is a normal property; `(obj as any).pin` or `obj['pin']` reads it. Use `#pin` for real privacy.

**Q2. Can you make a constructor `private`? Why would you?**
Yes. It stops `new` from outside the class. Used for **singletons** and **static factory methods** (`User.create(...)` that validates first).

**Q3. Does `readonly` on an array prevent `arr[0] = 5`?**
Yes, for `readonly number[]` the index signature is readonly too: "Index signature in type 'readonly number[]' only permits reading."

**Q4. What does `implements` actually check?**
Only that the class's **instance side** matches the interface. It does **not** change the class's types or infer parameter types for methods. Static members and the constructor are not checked by `implements`.

**Q5. Can an abstract class have a constructor?**
Yes. Subclasses call it with `super(...)`. You just can't call `new` on the abstract class itself.

**Q6. How do you type "a class constructor" as a parameter?**
`new (...args: any[]) => T`, or for abstract classes `abstract new (...args: any[]) => T`.
```ts
function create<T>(Ctor: new () => T): T { return new Ctor(); }
```

---

# INTERMEDIATE

## 5. Narrowing

**Narrowing** is how TypeScript turns a wide type (a union, `unknown`) into a more specific one inside a block, by following your runtime checks. The compiler does **control-flow analysis**: it reads your `if`s, `return`s, `switch`es and `throw`s and tracks what the variable can be at each line.

> **In plain words:** a union is a closed box that might hold a cat or a dog. You can only do what both can do (have a name). Narrowing is opening the box and looking: "it barks, so it's a dog". After that check, TypeScript lets you treat it as a dog.

### `typeof` (for primitives)
```ts
function pad(v: string | number) {
  if (typeof v === 'string') return v.padStart(5);   // v: string
  return v.toFixed(2);                               // v: number
}
```
`typeof` can return `"string" | "number" | "bigint" | "boolean" | "symbol" | "undefined" | "object" | "function"`. Watch out: **`typeof null === 'object'`**, so:
```ts
function f(x: string[] | null) {
  if (typeof x === 'object') {
    x.length;   // Error: 'x' is possibly 'null'.  TS knows typeof null is "object"
  }
  if (x) x.length;   // truthiness narrowing removes null
}
```

### Truthiness and equality
```ts
function len(s?: string | null) {
  if (!s) return 0;     // removes undefined, null AND '' (empty string)
  return s.length;      // s: string
}

function same(a: string | number, b: string | boolean) {
  if (a === b) {
    a; b;               // both: string (the only type they share)
  }
}

function g(x: string | null | undefined) {
  if (x != null) x;     // `!= null` removes BOTH null and undefined
}
```
Truthiness bug: `if (count)` treats `0` as "no value". Use `count !== undefined` or `count != null` for numbers.

### `in` (does the object have this key?)
```ts
type Fish = { swim(): void };
type Bird = { fly(): void };

function move(a: Fish | Bird) {
  if ('swim' in a) a.swim();   // a: Fish
  else a.fly();                // a: Bird
}
```

### `instanceof` (for classes)
```ts
function toDate(v: Date | string) {
  if (v instanceof Date) return v;   // v: Date
  return new Date(v);                // v: string
}
```
Works only for things that exist at runtime (classes, constructor functions), **never for interfaces or types**, because those are erased.

### Discriminated (tagged) unions: the most important pattern
Give every member of the union a common property with a **literal type** (the *discriminant*, often `kind`, `type` or `status`). Checking it narrows the whole object.

```ts
type ApiState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: string };

function render(s: ApiState<string[]>) {
  switch (s.status) {
    case 'idle':    return 'Nothing yet';
    case 'loading': return 'Loading...';
    case 'success': return s.data.join(', ');   // s.data is available ONLY here
    case 'error':   return `Failed: ${s.error}`;
  }
}
```
Why it's better than optional fields:
```ts
// Bad: allows impossible states
type State = { loading: boolean; data?: string[]; error?: string };
// { loading: true, data: [...], error: 'x' } type-checks but makes no sense.
```
"**Make impossible states unrepresentable**" is a phrase interviewers love. Redux actions, reducer events and API results are all discriminated unions.

**Destructured discriminants still narrow** (TS 4.6+) when they are `const` and come from a parameter that isn't reassigned:
```ts
type Action = { type: 'add'; payload: number } | { type: 'reset' };

function reduce(action: Action) {
  const { type } = action;
  if (type === 'add') action.payload;   // OK: TS links the destructured `type` back to `action`
}

function reduce2({ type, payload }: Action) {}
// Error: Property 'payload' does not exist on type 'Action' (it's not on the 'reset' member).
```

### Custom type guards: `x is Foo`
When the check is too complex for TS to understand, write a function that returns a **type predicate**:
```ts
interface User { id: number; name: string }

function isUser(v: unknown): v is User {
  return (
    typeof v === 'object' && v !== null &&
    'id' in v && typeof v.id === 'number' &&
    'name' in v && typeof v.name === 'string'
  );
}

const data: unknown = await res.json();
if (isUser(data)) {
  data.name;      // data: User
}
```
**Danger:** TS **trusts** your predicate. If the body is wrong (`return true`), you've lied to the compiler and nothing will warn you. That's why schema libraries (zod) are preferred for external data.

Filtering arrays:
```ts
const xs = [1, null, 2, undefined, 3];
const a = xs.filter(x => x != null);
// TS 5.5+: a is number[]  (inferred type predicates)
// Before 5.5: (number | null | undefined)[], and you needed:
const b = xs.filter((x): x is number => x != null);
```

### Assertion functions: `asserts x is Foo`
Instead of returning a boolean, they **throw** if the check fails, and narrow the variable **for the rest of the scope**.
```ts
function assertIsDefined<T>(v: T, msg?: string): asserts v is NonNullable<T> {
  if (v == null) throw new Error(msg ?? 'Value is null or undefined');
}

function assert(cond: unknown, msg?: string): asserts cond {
  if (!cond) throw new Error(msg);
}

const el = document.getElementById('root');   // HTMLElement | null
assertIsDefined(el);
el.innerHTML = '';                            // el: HTMLElement from here on

const x: string | number = get();
assert(typeof x === 'string');
x.toUpperCase();                              // x: string
```
Rule: an assertion function must be called through an **explicitly typed** reference (a function declaration, or a `const` with an annotated type). Otherwise you get "Assertions require every name in the call target to be declared with an explicit type annotation."

### When narrowing is lost
```ts
function f(obj: { v: string | null }) {
  if (obj.v !== null) {
    doSomething();          // could have changed obj.v...
    obj.v.length;           // ...yet TS still says string. It doesn't reset narrowing on calls (a deliberate trade-off).
  }
}

function g(v: string | null) {
  if (v !== null) {
    setTimeout(() => v.length);   // OK in TS 5.4+ because v is never reassigned after this point.
  }
  let w: string | null = get();
  if (w !== null) {
    setTimeout(() => w.length);   // Error if w is reassigned later in the function:
  }                               // the callback may run after that reassignment.
  w = null;
}
```
Fix: copy to a `const` first (`const v = obj.v; if (v) ...`).

### Tricky questions

**Q1. Why doesn't `instanceof` work with an interface?**
Interfaces don't exist at runtime; `instanceof` needs a constructor function with a `prototype`. Use a discriminant property, `in`, or a type guard.

**Q2. What's the difference between `v is User` and `asserts v is User`?**
`v is User` returns boolean; the narrowing applies **inside the `if`**. `asserts v is User` returns nothing and throws on failure; the narrowing applies **to all code after the call**.

**Q3. What's wrong with this guard?**
```ts
function isString(x: unknown): x is string { return typeof x === 'number'; }
```
It compiles. TS does not verify that the body matches the predicate. Every caller will now treat numbers as strings. Guards are trusted, not checked.

**Q4. Why does `if (typeof x === 'object')` not remove `null`?**
Because `typeof null` is `"object"` in JavaScript, and TS models that faithfully.

**Q5. How does a discriminated union narrow if the discriminant is `boolean`?**
It works: `{ ok: true; value: T } | { ok: false; error: E }`, then `if (res.ok)` narrows. `true` and `false` are literal types.

**Q6. Does `switch (true)` narrow?**
Yes, since TS 5.3: `switch (true) { case typeof x === 'string': ... }` narrows in each case.

**Q7. What does `Array.isArray` narrow `unknown` to?**
`any[]`. Be careful: you're back in `any` territory. Narrow the elements too, or cast to `unknown[]`.

---

## 6. Generics

Generics let you write code that works with **many types** while still keeping the link between input and output types.

> **In plain words:** a generic is a function with a **blank to fill in**, like a form with "____". `identity<T>` says "whatever type you give me, I'll give the *same* type back". Without generics you'd have to pick either one specific type (not reusable) or `any` (loses all type info). Generics are "type parameters": parameters, but for types.

### The problem generics solve
```ts
function firstAny(arr: any[]): any { return arr[0]; }
const a = firstAny([1, 2, 3]);       // any: we lost the info that it's a number

function first<T>(arr: T[]): T | undefined { return arr[0]; }
const b = first([1, 2, 3]);          // number | undefined
const c = first(['a', 'b']);         // string | undefined
const d = first<boolean>([true]);    // explicit type argument (rarely needed)
```
TS **infers** `T` from the arguments. You almost never pass it by hand.

### Constraints: `T extends ...`
"T can be anything, **as long as** it has X."
```ts
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}
longest('abc', 'de');        // OK: string has length, returns string
longest([1, 2], [3]);        // OK: number[]
longest(10, 20);             // Error: Argument of type 'number' is not assignable to parameter of type '{ length: number; }'.
```

Very common: constraining a key to the object's keys.
```ts
function getProp<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}
const user = { id: 1, name: 'Ann' };
getProp(user, 'name');      // string
getProp(user, 'id');        // number
getProp(user, 'email');     // Error: Argument of type '"email"' is not assignable to parameter of type '"id" | "name"'.
```

### Defaults
```ts
interface ApiResponse<T = unknown, E = string> {
  data?: T;
  error?: E;
}
const r1: ApiResponse = {};                 // T = unknown, E = string
const r2: ApiResponse<User> = {};           // E still defaults to string
```

### Generic interfaces, types and classes
```ts
type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };

class Stack<T> {
  private items: T[] = [];
  push(x: T) { this.items.push(x); }
  pop(): T | undefined { return this.items.pop(); }
  peek(): T | undefined { return this.items[this.items.length - 1]; }
}
const s = new Stack<number>();
s.push(1);
s.push('a');                 // Error: Argument of type 'string' is not assignable to parameter of type 'number'.

class Repository<T extends { id: number }> {
  private rows = new Map<number, T>();
  save(row: T) { this.rows.set(row.id, row); }
  find(id: number) { return this.rows.get(id); }
}
```
Static members **can't** use the class's type parameter (`static x: T` is an error), because statics belong to the class, not to an instance with a particular `T`.

### Multiple type parameters and how they relate
```ts
function map<T, U>(arr: T[], fn: (x: T) => U): U[] {
  return arr.map(fn);
}
const lens = map(['a', 'bb'], s => s.length);  // T = string, U = number, result number[]
```

### `const` type parameters (TS 5.0)
```ts
function routes<T extends readonly string[]>(r: T) { return r; }
routes(['home', 'about']);          // string[]

function routes2<const T extends readonly string[]>(r: T) { return r; }
routes2(['home', 'about']);         // readonly ["home", "about"], as if the caller wrote `as const`
```

### `NoInfer` (TS 5.4)
Stops TS from using a parameter as an inference site:
```ts
function createLight<C extends string>(colors: C[], defaultColor: NoInfer<C>) {}
createLight(['red', 'green'], 'blue');   // Error: '"blue"' isn't '"red" | "green"'
// Without NoInfer, C would be inferred as 'red' | 'green' | 'blue' and there'd be no error.
```

### Generic React components
(Full detail in section 16.)
```tsx
type ListProps<T> = { items: T[]; render: (item: T) => React.ReactNode };

function List<T>({ items, render }: ListProps<T>) {
  return <ul>{items.map((it, i) => <li key={i}>{render(it)}</li>)}</ul>;
}

<List items={[{ id: 1, name: 'A' }]} render={u => u.name} />   // u is inferred
```
In a `.tsx` file an arrow generic needs a trailing comma or constraint: `const List = <T,>(props: ListProps<T>) => ...`, because `<T>` alone looks like a JSX tag.

### Good generic hygiene
- **A type parameter should appear at least twice** (linking input to output, or two inputs). If it appears once, you don't need it: `function f<T>(x: T): void` is just `function f(x: unknown): void`.
- Prefer constraints to casts.
- Don't over-generify: readability matters.

### Tricky questions

**Q1. What's the difference between `function f(x: any): any` and `function f<T>(x: T): T`?**
`any` throws away the type; the generic **preserves** it. `f<T>('a')` returns `"a"` (or `string`); the `any` version returns `any`.

**Q2. Why does this fail?**
```ts
function make<T>(): T { return {}; }
```
"Type '{}' is not assignable to type 'T'." `T` could be `number` or anything; the function can't produce a value of an arbitrary type it knows nothing about.

**Q3. Why does this fail?**
```ts
function withA<T extends { a: number }>(): T { return { a: 1 }; }
```
`T` might be a **subtype** with more required properties, such as `{ a: number; b: string }`. The error says it exactly: "'{ a: number; }' is assignable to the constraint of type 'T', but 'T' could be instantiated with a different subtype of constraint '{ a: number; }'." A constraint is a **lower bound** on what T has, not what T is.

**Q4. What does `<T extends keyof any>` mean?**
`T` must be a valid key type: `string | number | symbol` (same as the built-in `PropertyKey`).

**Q5. How do you constrain a generic to "not null or undefined"?**
`T extends {}`. In TS, `{}` means "any value except `null` and `undefined`", **not** "empty object". (Use `Record<string, never>` for a truly empty object.)

**Q6. Why can't a static member use the class's `T`?**
There is one static side per class, shared by all instances, each of which may have a different `T`.

**Q7. Can a default depend on another type parameter?**
Yes, defaults can refer to earlier parameters: `type Paged<T, K extends keyof T = keyof T> = ...`.

---

## 7. `keyof`, `typeof` (type-level), indexed access types

These three are the building blocks for almost every advanced type.

### `keyof T`: union of the keys
```ts
interface User { id: number; name: string; email?: string }
type UserKey = keyof User;           // "id" | "name" | "email"

type Dict = { [key: string]: number };
type DK = keyof Dict;                // string | number  (obj[1] means obj["1"] in JS)

type Arr = keyof string[];           // number | "length" | "push" | "pop" | ... (all array members)
```

### Type-level `typeof`: get the type of a **value**
```ts
const config = { port: 8080, host: 'localhost', debug: false };
type Config = typeof config;         // { port: number; host: string; debug: boolean }

function createUser(name: string, age: number) { return { name, age, createdAt: new Date() }; }
type CreateUser = typeof createUser; // (name: string, age: number) => { name: string; age: number; createdAt: Date }
type NewUser = ReturnType<typeof createUser>;
```
Don't confuse it with JS `typeof` (runtime, returns a string). Which one you get depends on position: in a type position it's the TS operator; in an expression it's the JS one.

Type-level `typeof` only works on **identifiers** and property paths: `typeof createUser()` is not allowed (you can't call in a type). Use `ReturnType<typeof createUser>`.

### Indexed access: `T['key']`
```ts
type UserId = User['id'];                    // number
type IdOrName = User['id' | 'name'];         // number | string
type AllValues = User[keyof User];           // number | string | undefined

type Roles = ['admin', 'user'];
type First = Roles[0];                       // 'admin'
type AnyRole = Roles[number];                // 'admin' | 'user'

const users = [{ id: 1, tags: ['a'] }];
type U = (typeof users)[number];             // { id: number; tags: string[] }
type Tag = (typeof users)[number]['tags'][number];   // string

type Res = { data: { items: { sku: string; qty: number }[] } };
type Item = Res['data']['items'][number];   // { sku: string; qty: number }
```
You **must** use bracket syntax: `User.id` in a type is an error ("Cannot access 'User.id' because 'User' is a type, but not a namespace. Did you mean to retrieve the type of the property 'id' in 'User' with 'User["id"]'?").

### Putting them together
```ts
const ROUTES = { home: '/', users: '/users', settings: '/settings' } as const;

type RouteName = keyof typeof ROUTES;                 // 'home' | 'users' | 'settings'
type RoutePath = (typeof ROUTES)[RouteName];          // '/' | '/users' | '/settings'

function go(name: RouteName) { location.href = ROUTES[name]; }
```

### Tricky questions

**Q1. Why is `keyof { [k: string]: any }` `string | number` and not `string`?**
In JS, `obj[1]` is the same as `obj['1']`; numeric keys are converted to strings. So a string index signature also accepts numbers. (With the `keyofStringsOnly` flag, long removed, it used to be just `string`.)

**Q2. `keyof typeof obj` vs `(typeof obj)[keyof typeof obj]`?**
The first is the **keys**. The second is the **values**.

**Q3. Why does `type T = typeof myFunc()` fail?**
`typeof` in a type accepts only an identifier or property path, not an expression. Use `ReturnType<typeof myFunc>`.

**Q4. How do you get the element type of an array type `A`?**
`A[number]`. For a tuple `[string, number]`, `A[number]` is `string | number`.

**Q5. What does `keyof` give for a union of objects?**
Only the **common** keys (see section 1, Q6).

---

## 8. Utility types

Built-in generic types for transforming other types. Know what each does, and be ready to **implement** them (section 13).

| Utility | What it does | Implementation (simplified) |
|---|---|---|
| `Partial<T>` | All properties optional | `{ [K in keyof T]?: T[K] }` |
| `Required<T>` | All properties required | `{ [K in keyof T]-?: T[K] }` |
| `Readonly<T>` | All properties readonly | `{ readonly [K in keyof T]: T[K] }` |
| `Pick<T, K>` | Keep only keys K | `{ [P in K]: T[P] }` with `K extends keyof T` |
| `Omit<T, K>` | Remove keys K | `Pick<T, Exclude<keyof T, K>>` with `K extends keyof any` |
| `Record<K, V>` | Object with keys K and values V | `{ [P in K]: V }` |
| `Exclude<U, X>` | Remove members of union U assignable to X | `U extends X ? never : U` |
| `Extract<U, X>` | Keep members of union U assignable to X | `U extends X ? U : never` |
| `NonNullable<T>` | Remove `null` and `undefined` | `T & {}` |
| `ReturnType<F>` | Return type of a function type | `F extends (...a: any) => infer R ? R : any` |
| `Parameters<F>` | Parameter types as a tuple | `F extends (...a: infer P) => any ? P : never` |
| `ConstructorParameters<C>` | Constructor params as a tuple | uses `abstract new (...a: infer P) => any` |
| `InstanceType<C>` | Type created by `new C()` | `C extends abstract new (...a: any) => infer R ? R : any` |
| `Awaited<T>` | Recursively unwraps promises and thenables | see section 13 |
| `ThisParameterType`, `OmitThisParameter` | Work with `this:` parameters | |
| `Uppercase`, `Lowercase`, `Capitalize`, `Uncapitalize` | String literal manipulation | compiler intrinsics |
| `NoInfer<T>` | Block inference from this position | intrinsic (TS 5.4) |

### Examples you can talk through
```ts
interface User { id: number; name: string; email: string; password: string; createdAt: Date }

type UserPatch   = Partial<Omit<User, 'id' | 'createdAt'>>;   // body of a PATCH request
type PublicUser  = Omit<User, 'password'>;                     // safe to send to the client
type UserPreview = Pick<User, 'id' | 'name'>;
type NewUser     = Omit<User, 'id' | 'createdAt'>;             // body of a POST request

type Role = 'admin' | 'editor' | 'viewer';
const permissions: Record<Role, string[]> = {
  admin: ['*'],
  editor: ['read', 'write'],
  viewer: ['read'],
};   // forgetting a role is a compile error: great for exhaustive lookup tables

type UiEvent = 'click' | 'scroll' | 'keydown' | 'keyup';
type KeyEvent = Extract<UiEvent, `key${string}`>;   // 'keydown' | 'keyup'
type NonKey   = Exclude<UiEvent, `key${string}`>;   // 'click' | 'scroll'

async function fetchUser(id: number) { return { id, name: 'A' }; }
type Fetched = Awaited<ReturnType<typeof fetchUser>>;   // { id: number; name: string }
type Args    = Parameters<typeof fetchUser>;            // [id: number]
```

### `Omit` is not strict (common gotcha)
```ts
type A = Omit<User, 'pasword'>;   // typo! No error: Omit's K is `keyof any`, not `keyof T`.
```
`Pick` **is** strict (`K extends keyof T`). Write a strict version if you want it:
```ts
type StrictOmit<T, K extends keyof T> = Omit<T, K>;
```

### `Omit` on a union flattens it (another gotcha)
```ts
type Shape = { kind: 'c'; r: number; id: string } | { kind: 's'; side: number; id: string };
type NoId = Omit<Shape, 'id'>;   // { kind: 'c' | 's' }: r and side are GONE
```
Because `keyof (A | B)` is only the common keys. Fix with a **distributive** version (section 11 explains why this works):
```ts
type DistributiveOmit<T, K extends PropertyKey> = T extends any ? Omit<T, K> : never;
type NoId2 = DistributiveOmit<Shape, 'id'>;   // { kind: 'c'; r: number } | { kind: 's'; side: number }
```

### `Record<string, T>` vs an index signature
They are the same: `Record<string, number>` is `{ [key: string]: number }`. Reading `obj['missing']` gives `number`, not `number | undefined`, unless `noUncheckedIndexedAccess` is on (section 15).

### Tricky questions

**Q1. Is `Partial` deep?**
No, it's one level. `Partial<{ a: { b: number } }>` makes `a` optional, but `a.b` is still required. Write `DeepPartial` (section 13).

**Q2. Difference between `Exclude` and `Omit`?**
`Exclude` works on **unions** (removes members). `Omit` works on **object types** (removes properties). `Omit` uses `Exclude` on `keyof T` internally.

**Q3. `Record<'a' | 'b', number>` vs `{ [k: string]: number }`?**
The first requires **exactly** the keys `a` and `b`. The second allows any string key and requires none.

**Q4. What's `NonNullable<string | null | undefined>`?**
`string`. It's implemented today as `T & {}`.

**Q5. How do you get the resolved value type of an async function?**
`Awaited<ReturnType<typeof fn>>`.

**Q6. Why type a timer as `ReturnType<typeof setTimeout>`?**
In Node it's `NodeJS.Timeout`, in the browser it's `number`. `ReturnType<typeof setTimeout>` works in both environments.

---

## 9. `satisfies` vs type annotations, function overloads

### The problem with annotations
An annotation **replaces** the inferred type with the annotated one. You get checking, but **lose precision**.
```ts
type Colors = Record<'red' | 'green', string | [number, number, number]>;

const c1: Colors = { red: '#f00', green: [0, 255, 0] };
c1.red.toUpperCase();
// Error: Property 'toUpperCase' does not exist on type 'string | [number, number, number]'.
// TS forgot that red was a string; it only knows the annotated type.
```

### `satisfies` (TS 4.9): check without widening
```ts
const c2 = { red: '#f00', green: [0, 255, 0] } satisfies Colors;
c2.red.toUpperCase();     // OK: red is still `string`
c2.green.map(n => n);     // OK: green is still a tuple

const c3 = { red: '#f00', blue: '#00f' } satisfies Colors;
// Error: Object literal may only specify known properties, and 'blue' does not exist in type 'Colors'.
```

> **In plain words:** an annotation is putting a value into a labeled box: from then on, people only see the label. `satisfies` is a **checklist**: TS checks the value against the rules, but the value keeps its own exact shape.

### Comparison

| | `const x: T = v` | `const x = v satisfies T` | `const x = v as T` |
|---|---|---|---|
| Checks v against T | Yes | Yes | Barely (only that the types overlap) |
| Type of x | `T` | The inferred type of `v` | `T` |
| Excess-property check | Yes | Yes | No |
| Safe? | Yes | Yes | **No, it's a cast** |

### Typical uses of `satisfies`
```ts
// 1. Config objects: catch typos but keep literal keys for autocomplete
const routes = {
  home: { path: '/', auth: false },
  admin: { path: '/admin', auth: true },
} satisfies Record<string, { path: string; auth: boolean }>;
routes.admin;            // known key, autocomplete works
routes.nope;             // Error: Property 'nope' does not exist

// 2. With as const: exact literals AND validation
const STATUS = { active: 'A', blocked: 'B' } as const satisfies Record<string, string>;

// 3. Exhaustive maps
type Kind = 'a' | 'b';
const labels = { a: 'Alpha', b: 'Beta' } satisfies Record<Kind, string>;   // leaving out 'b' would error
```

### `as` (type assertions)
`as` tells the compiler "trust me". It only refuses when the types are completely unrelated:
```ts
const n = 'hello' as number;
// Error: Conversion of type 'string' to type 'number' may be a mistake because neither type sufficiently overlaps with the other.
const n2 = 'hello' as unknown as number;   // compiles (double assertion): a lie
const el = document.getElementById('x') as HTMLInputElement;  // common, acceptable when you know the DOM
```
The non-null assertion `!` (`el!.value`) says "this isn't null". Also a lie if you're wrong.

### Function overloads
Overloads describe a function that **returns different types depending on its arguments**, when a union or generic can't express the link.

```ts
// Overload signatures (what callers see)
function parse(input: string): object;
function parse(input: string, asArray: true): object[];
function parse(input: Buffer): object;
// Implementation signature (NOT visible to callers; must be compatible with all overloads)
function parse(input: string | Buffer, asArray?: boolean): object | object[] {
  const text = typeof input === 'string' ? input : input.toString();
  const v = JSON.parse(text);
  return asArray ? [v] : v;
}

parse('{}');           // object
parse('{}', true);     // object[]
parse(42);             // Error: No overload matches this call.
```

Classic example: `createElement`.
```ts
function createEl(tag: 'a'): HTMLAnchorElement;
function createEl(tag: 'canvas'): HTMLCanvasElement;
function createEl(tag: string): HTMLElement;
function createEl(tag: string): HTMLElement { return document.createElement(tag); }

createEl('a').href;          // HTMLAnchorElement
```

Rules:
1. Callers see **only the overload signatures**, never the implementation signature.
2. Overloads are tried **top to bottom**; the first match wins, so put **specific ones first**.
3. The implementation must accept every overload's parameters and return something compatible.
4. The implementation body is **not checked per overload**: you can return the wrong type for a given overload and TS won't catch it.

**Prefer simpler alternatives when they work:**
```ts
// Union params with the same return type: no overload needed
function len(x: string | any[]) { return x.length; }

// Return type follows the input: a generic does it
function wrap<T>(x: T): T[] { return [x]; }
```
Overloads in object types and interfaces:
```ts
interface Fetcher {
  (url: string): Promise<Response>;
  (url: string, opts: { json: true }): Promise<unknown>;
}
```

### Tricky questions

**Q1. Why does this call fail?**
```ts
declare const x: string | Buffer;
parse(x);   // Error: No overload matches this call.
```
The implementation signature is hidden, and no **single** overload accepts `string | Buffer`. Add an overload `function parse(input: string | Buffer): object;`.

**Q2. `satisfies` vs `as const`?**
`as const` freezes literals and makes things readonly; it **doesn't check** anything. `satisfies` **checks** against a type. Use both together for "exact and validated".

**Q3. When is `as` acceptable?**
When you genuinely know more than the compiler: DOM element types, tests building partial mocks, after validation the compiler can't follow. Never on external data without validating it first.

**Q4. Does `satisfies` change runtime behaviour?**
No. Like all type syntax, it's erased.

**Q5. What's the type of `x`?**
```ts
const x = [1, 'a'] satisfies [number, string];
```
`[number, string]`. `satisfies` gives the literal **contextual typing** from the target, so the array is inferred as a tuple. Without `satisfies` it would be `(string | number)[]`.

**Q6. Can arrow functions have overloads?**
Not with the `function f(): A; function f(): B;` syntax. Type the variable with an overloaded call-signature type instead (`const f: Fetcher = ...`), usually with a cast in the implementation.

---

# ADVANCED

## 10. Mapped types

A mapped type builds a new object type by **looping over keys** and producing a property for each one.

> **In plain words:** it's `Array.map`, but for the properties of a type. "For each key K in this list of keys, make a property K with this type." `Partial`, `Readonly`, `Pick` and `Record` are all just mapped types.

### Syntax
```ts
type MyMapped<T> = {
  [K in keyof T]: T[K];      // K loops over the keys; T[K] is the original value type
};
```
- `K in <union>`: the loop. The union can be `keyof T` or any union of keys (`'a' | 'b'`).
- The right-hand side can be any type that uses `K`.

```ts
type Flags<T> = { [K in keyof T]: boolean };
type Features = { darkMode: () => void; beta: () => void };
type FeatureFlags = Flags<Features>;   // { darkMode: boolean; beta: boolean }

type Nullable<T> = { [K in keyof T]: T[K] | null };
```

### Modifiers: add (`+`) or remove (`-`) `readonly` and `?`
```ts
type Mutable<T>  = { -readonly [K in keyof T]: T[K] };   // remove readonly
type Required2<T> = { [K in keyof T]-?: T[K] };          // remove optional (and the `| undefined` it added)
type Optional<T>  = { [K in keyof T]+?: T[K] };          // `+?` is the same as `?`

type Frozen = { readonly a: number; b?: string };
type Thawed = Mutable<Frozen>;      // { a: number; b?: string }
```

### Homomorphic mapped types keep modifiers
A mapped type over `keyof T` ("homomorphic") **copies** `readonly` and `?` from the original:
```ts
type Copy<T> = { [K in keyof T]: T[K] };
type X = Copy<{ readonly a: number; b?: string }>;   // { readonly a: number; b?: string }
```
They also **keep arrays and tuples as arrays and tuples**, and distribute over unions:
```ts
type Strs<T> = { [K in keyof T]: string };
type R = Strs<[number, boolean]>;   // [string, string], not an object with "0", "1", "length"...
```

### Key remapping with `as` (TS 4.1)
Rename keys, or **filter them out** by mapping to `never`.
```ts
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
type P = Getters<{ name: string; age: number }>;
// { getName: () => string; getAge: () => number }

// Filter: keep only properties whose value is a function
type MethodsOnly<T> = {
  [K in keyof T as T[K] extends (...args: any[]) => any ? K : never]: T[K];
};

// Remove a key (this is a nicer Omit)
type RemoveKind<T> = { [K in keyof T as Exclude<K, 'kind'>]: T[K] };
```
Why `string & K`? `keyof T` can include `number` and `symbol` keys, and `Capitalize` only accepts strings. Intersecting with `string` keeps just the string keys.

### Mapping over a union that isn't `keyof`
```ts
type EventHandlers<E extends string> = { [K in E as `on${Capitalize<K>}`]: () => void };
type H = EventHandlers<'click' | 'hover'>;   // { onClick: () => void; onHover: () => void }
```

### Real-world example: a form state from a model
```ts
interface SignupForm { email: string; password: string; age: number }

type FieldState<T> = { value: T; error?: string; touched: boolean };
type FormState<T> = { [K in keyof T]: FieldState<T[K]> };

const s: FormState<SignupForm> = {
  email:    { value: '', touched: false },
  password: { value: '', touched: false },
  age:      { value: 0,  touched: false },
};
```

### Tricky questions

**Q1. What's the difference between `{ [K in keyof T]: ... }` and `{ [key: string]: ... }`?**
The first is a **mapped type**: a fixed set of known keys from `T`. The second is an **index signature**: any string key is allowed. Mapped types can only be written in a `type` alias, not in an `interface`.

**Q2. How do you remove `readonly` from all properties?**
`{ -readonly [K in keyof T]: T[K] }`.

**Q3. What does `Required<{ a?: number | undefined }>` give?**
`{ a: number }`. The `-?` modifier also strips the `undefined` that came with optionality. (With `exactOptionalPropertyTypes` on, an explicitly written `| undefined` is kept.)

**Q4. How do you keep only the keys whose values are strings?**
```ts
type StringKeys<T> = { [K in keyof T]: T[K] extends string ? K : never }[keyof T];
type OnlyStrings<T> = Pick<T, StringKeys<T>>;
```
The `{...}[keyof T]` trick turns "an object of keys or `never`" into a union, and `never` drops out.

**Q5. Why does my mapped type over an array give weird keys like `length` and `push`?**
That happens when the mapping is **not homomorphic** (for example `[K in keyof T as K]`, or a type that hides `keyof T`). Plain `[K in keyof T]` over an array type parameter produces an array.

---

## 11. Conditional types and `infer`

### Conditional types
```ts
T extends U ? X : Y
```
"If `T` is assignable to `U`, the type is `X`, otherwise `Y`." It's a ternary for types.

```ts
type IsString<T> = T extends string ? true : false;
type A = IsString<'hi'>;    // true
type B = IsString<42>;      // false

type ElementType<T> = T extends any[] ? T[number] : T;
type C = ElementType<string[]>;   // string
type D = ElementType<number>;     // number
```

> **In plain words:** a conditional type is an `if` statement the compiler runs on types. "Is this a string? Then give me `true`, else `false`." `extends` here means "fits inside" (is assignable to), not class inheritance.

### Distributive conditional types (asked a lot)
When the checked type is a **naked type parameter** and you pass a **union**, the conditional is applied to **each member separately**, and the results are joined back into a union.

```ts
type ToArray<T> = T extends any ? T[] : never;
type R = ToArray<string | number>;
// distributes: ToArray<string> | ToArray<number>  =  string[] | number[]
// NOT (string | number)[]
```
That's exactly how `Exclude` works:
```ts
type MyExclude<T, U> = T extends U ? never : T;
type E = MyExclude<'a' | 'b' | 'c', 'a'>;
// 'a' extends 'a' ? never : 'a'  -> never
// 'b' extends 'a' ? never : 'b'  -> 'b'
// 'c' extends 'a' ? never : 'c'  -> 'c'
// result: never | 'b' | 'c' = 'b' | 'c'
```

> **In plain words:** distribution is like `union.map(member => condition(member))`. Each union member goes through the `if` on its own.

**Turning distribution off:** wrap both sides in a one-element tuple, so the checked type is no longer "naked".
```ts
type ToArrayNonDist<T> = [T] extends [any] ? T[] : never;
type R2 = ToArrayNonDist<string | number>;   // (string | number)[]
```

**`never` is the empty union**, so distributing over it gives `never` without even running the check:
```ts
type IsNeverWrong<T> = T extends never ? true : false;
type X = IsNeverWrong<never>;    // never   (not true!)

type IsNever<T> = [T] extends [never] ? true : false;
type Y = IsNever<never>;         // true
```

### `infer`: pull a type out of another type
Inside the `extends` clause, `infer X` declares a type variable that TS fills in by **pattern matching**.

> **In plain words:** `infer` is a placeholder in a pattern, like a regex capture group. "Does this look like `Promise<something>`? If yes, call that something `U` and give it to me."

```ts
type UnwrapPromise<T> = T extends Promise<infer U> ? U : T;
type A = UnwrapPromise<Promise<string>>;   // string
type B = UnwrapPromise<number>;            // number

type MyReturnType<F> = F extends (...args: any[]) => infer R ? R : never;
type C = MyReturnType<() => boolean>;      // boolean

type FirstArg<F> = F extends (first: infer A, ...rest: any[]) => any ? A : never;
type D = FirstArg<(id: number, name: string) => void>;   // number

type ElementOf<T> = T extends (infer E)[] ? E : never;
type E2 = ElementOf<string[]>;             // string

type Head<T> = T extends [infer H, ...any[]] ? H : never;
type F = Head<[1, 2, 3]>;                  // 1

type PropType<T> = T extends { props: infer P } ? P : never;
```

**`infer ... extends` (TS 4.7)** adds a constraint to what's captured:
```ts
type FirstString<T> = T extends [infer S extends string, ...unknown[]] ? S : never;
type G = FirstString<['a', 1]>;   // 'a'
type H = FirstString<[1, 'a']>;   // never

type ToNumber<S> = S extends `${infer N extends number}` ? N : never;
type I = ToNumber<'42'>;          // 42 (a number literal type)
```

**Inferring from overloaded functions** uses the **last** overload:
```ts
declare function f(x: string): string;
declare function f(x: number): number;
type R = ReturnType<typeof f>;    // number
```

### Recursive conditional types
Conditional types can refer to themselves (TS 4.1+), which lets you walk nested structures:
```ts
type DeepUnwrap<T> = T extends Promise<infer U> ? DeepUnwrap<U> : T;
type J = DeepUnwrap<Promise<Promise<number>>>;   // number
```
TS limits recursion depth (around 50 levels for non-tail-recursive types, about 1000 for tail-recursive ones since TS 4.5) and reports "Type instantiation is excessively deep and possibly infinite" if you go past it.

### Tricky questions

**Q1. What's `Exclude<string | number | boolean, number | boolean>`?**
`string`.

**Q2. Why does `IsString<string | number>` give `boolean`?**
`IsString<T> = T extends string ? true : false` distributes: `true | false`, which is `boolean`. Wrap in a tuple to avoid it.

**Q3. When does distribution happen?**
Only when the type being checked is a **bare type parameter** (`T extends ...`), and only when a union is substituted for it. `T[] extends ...`, `[T] extends ...` or `keyof T extends ...` don't distribute.

**Q4. Can you use `infer` outside a conditional type?**
No. `infer` is only allowed in the `extends` clause of a conditional type.

**Q5. What's the result?**
```ts
type T1 = (string | number) extends string ? 'yes' : 'no';
```
`'no'`. There's no type **parameter** here, so no distribution: the whole union is checked at once, and `string | number` isn't assignable to `string`.

**Q6. Write a type that tells whether two types are exactly equal.**
```ts
type Equals<X, Y> =
  (<T>() => T extends X ? 1 : 2) extends (<T>() => T extends Y ? 1 : 2) ? true : false;
```
This "deferred conditional" trick is what type-challenge test suites use. A simple `X extends Y ? Y extends X ? true : false : false` gets `any` and unions wrong.

---

## 12. Template literal types

The same backtick syntax as JS template strings, but for **string literal types**.

```ts
type Lang = 'en' | 'fr';
type Section = 'home' | 'about';
type Key = `${Lang}_${Section}`;
// 'en_home' | 'en_about' | 'fr_home' | 'fr_about'   (every combination)
```
Unions in the slots produce the **cross product**. Watch the size: three unions of 10 members each gives 1,000 members, and TS caps unions at 100,000.

### Intrinsic string helpers
```ts
type A = Uppercase<'hello'>;       // 'HELLO'
type B = Lowercase<'HELLO'>;       // 'hello'
type C = Capitalize<'click'>;      // 'Click'
type D = Uncapitalize<'Click'>;    // 'click'
```

### Patterns with `string`, `number` placeholders
```ts
type CssPx = `${number}px`;
const w: CssPx = '10px';           // OK
const h: CssPx = '10em';           // Error

type ApiPath = `/api/${string}`;
type HexColor = `#${string}`;
```

### Parsing strings with `infer`
```ts
type Trim<S extends string> =
  S extends ` ${infer R}` ? Trim<R> :
  S extends `${infer L} ` ? Trim<L> : S;
type T = Trim<'  hi  '>;           // 'hi'

type Split<S extends string, D extends string> =
  S extends `${infer Head}${D}${infer Tail}` ? [Head, ...Split<Tail, D>] : [S];
type P = Split<'a,b,c', ','>;      // ['a', 'b', 'c']
```

### The classic: typed route params
```ts
type RouteParams<Path extends string> =
  Path extends `${string}:${infer Param}/${infer Rest}`
    ? { [K in Param | keyof RouteParams<Rest>]: string }
    : Path extends `${string}:${infer Param}`
      ? { [K in Param]: string }
      : {};

type R = RouteParams<'/users/:userId/posts/:postId'>;
// { userId: string; postId: string }

function navigate<P extends string>(path: P, params: RouteParams<P>) {}
navigate('/users/:id', { id: '42' });        // OK
navigate('/users/:id', { userId: '42' });    // Error: 'userId' does not exist... 'id' is missing
```
This is how typed routers (React Router's types, Express's `req.params` types) work.

### Event names from an object
```ts
type Watch<T> = {
  on<K extends string & keyof T>(event: `${K}Changed`, cb: (newValue: T[K]) => void): void;
};
declare function makeWatched<T>(obj: T): T & Watch<T>;

const person = makeWatched({ name: 'A', age: 30 });
person.on('ageChanged', v => v.toFixed());     // v: number
person.on('nameChanged', v => v.toUpperCase()); // v: string
person.on('emailChanged', () => {});           // Error
```

### Tricky questions

**Q1. What's `` `${'a' | 'b'}-${'x' | 'y'}` ``?**
`'a-x' | 'a-y' | 'b-x' | 'b-y'`.

**Q2. Is `'abc'` assignable to `` `${string}` ``?**
Yes. `` `${string}` `` accepts any string; `` `a${string}` `` accepts any string starting with `a`.

**Q3. Is `` `${number}` `` the same as `string`?**
No. `'42'`, `'1e3'` and `'-0.5'` match; `'abc'` doesn't.

**Q4. When matching `` `${infer A}${infer B}` `` against `'hello'`, what are A and B?**
`A = 'h'`, `B = 'ello'`. A leading `infer` followed directly by another `infer` captures **one character**; the last one takes the rest. That's how you iterate over a string's characters at the type level.

---

## 13. Build your own utility types (live-coding)

Interviewers ask you to write these to see if you understand mapped types, conditional types and `infer`. For each one: the code, then how to explain it step by step.

### `MyPick<T, K>`
```ts
type MyPick<T, K extends keyof T> = {
  [P in K]: T[P];
};

interface Todo { title: string; description: string; done: boolean }
type Preview = MyPick<Todo, 'title' | 'done'>;   // { title: string; done: boolean }
type Bad = MyPick<Todo, 'nope'>;                 // Error: '"nope"' does not satisfy the constraint 'keyof Todo'
```
**Explain:** "`K extends keyof T` makes sure we only pick keys that exist. Then a mapped type loops over just those keys and copies each value type with `T[P]`."

### `MyOmit<T, K>`
```ts
// Version 1: using Exclude
type MyOmit<T, K extends keyof any> = MyPick<T, Exclude<keyof T, K>>;
// (MyPick needs K extends keyof T; Exclude<keyof T, K> always is, so this compiles.)

// Version 2: with key remapping, no helpers
type MyOmit2<T, K extends keyof any> = {
  [P in keyof T as P extends K ? never : P]: T[P];
};

type NoDesc = MyOmit2<Todo, 'description'>;   // { title: string; done: boolean }
```
**Explain:** "Omit is 'Pick the keys that are not in K'. `Exclude<keyof T, K>` gives those keys. In the second version, I loop over all keys and remap the unwanted ones to `never`, which removes them." Mention that version 2 keeps `readonly`/`?` modifiers (homomorphic) and that the built-in `Omit` uses `K extends keyof any`, so typos aren't caught.

### `MyPartial`, `MyRequired`, `MyReadonly`, `Mutable`
```ts
type MyPartial<T>  = { [K in keyof T]?: T[K] };
type MyRequired<T> = { [K in keyof T]-?: T[K] };
type MyReadonly<T> = { readonly [K in keyof T]: T[K] };
type Mutable<T>    = { -readonly [K in keyof T]: T[K] };
```

### `MyRecord<K, V>`
```ts
type MyRecord<K extends keyof any, V> = { [P in K]: V };
```

### `MyExclude`, `MyExtract`, `MyNonNullable`
```ts
type MyExclude<T, U> = T extends U ? never : T;    // relies on distribution
type MyExtract<T, U> = T extends U ? T : never;
type MyNonNullable<T> = T extends null | undefined ? never : T;   // older built-in; today it's T & {}
```

### `DeepPartial<T>`
```ts
type DeepPartial<T> =
  T extends (...args: any[]) => any ? T :                  // leave functions alone
  T extends object ? { [K in keyof T]?: DeepPartial<T[K]> } :   // recurse into objects and arrays
  T;                                                        // primitives stay as they are

interface Config {
  server: { host: string; port: number };
  features: { beta: boolean; flags: string[] };
}
const patch: DeepPartial<Config> = { server: { port: 8080 } };   // OK, everything else optional
```
**Explain step by step:**
1. "If it's a function, return it unchanged; mapping over a function's keys would destroy its call signature."
2. "If it's an object (this includes arrays), map over its keys, make each optional, and **recurse** into the value."
3. "Otherwise it's a primitive: return it."
4. "Arrays work because a homomorphic mapped type over an array produces an array; so `string[]` becomes `(string | undefined)[]`."

Edge cases to mention: `Date`, `Map` and `Set` are objects too; a production version adds `T extends Date | Map<any, any> | Set<any> ? T : ...` first.

### `DeepReadonly<T>`
```ts
type DeepReadonly<T> =
  T extends (...args: any[]) => any ? T :
  T extends object ? { readonly [K in keyof T]: DeepReadonly<T[K]> } :
  T;

const cfg: DeepReadonly<Config> = {
  server: { host: 'x', port: 1 },
  features: { beta: true, flags: ['a'] },
};
cfg.server.port = 2;              // Error: Cannot assign to 'port' because it is a read-only property.
cfg.features.flags.push('b');     // Error: Property 'push' does not exist on type 'readonly string[]'.
```
**Explain:** "Same recursion as `DeepPartial`, but adding `readonly` instead of `?`. For arrays, the homomorphic mapped type makes `readonly string[]`, so `push` disappears."

### `MyReturnType<F>` and `MyParameters<F>`
```ts
type MyReturnType<F extends (...args: any) => any> =
  F extends (...args: any) => infer R ? R : never;

type MyParameters<F extends (...args: any) => any> =
  F extends (...args: infer P) => any ? P : never;

const fn = (v: boolean, n: number) => (v ? 1 : 'a');
type R = MyReturnType<typeof fn>;   // 1 | "a"
type P = MyParameters<typeof fn>;   // [v: boolean, n: number]
```
**Explain:** "I match the function against the pattern '(anything) => something', and `infer R` captures the 'something'. Remember `typeof fn`: `MyReturnType<fn>` is an error because `fn` is a value, not a type."

### `UnwrapPromise<T>` / `MyAwaited<T>`
```ts
// Interview-level version
type UnwrapPromise<T> = T extends Promise<infer U> ? UnwrapPromise<U> : T;
type A = UnwrapPromise<Promise<Promise<string>>>;   // string

// Closer to the built-in Awaited: handles any "thenable", not only Promise
type MyAwaited<T> =
  T extends null | undefined ? T :
  T extends object & { then(onfulfilled: infer F, ...args: infer _): any }
    ? F extends (value: infer V, ...args: infer _) => any
      ? MyAwaited<V>
      : never
    : T;

type B = MyAwaited<PromiseLike<number>>;          // number
type C = MyAwaited<{ then(cb: (v: Date) => void): void }>;   // Date
```
**Explain:** "`await` works on anything with a `then` method, not just `Promise`. So I check for a `then` method, infer the type of its first callback, infer that callback's first parameter (the resolved value), and recurse, because a promise can resolve to another promise."

### `TupleToUnion<T>`
```ts
type TupleToUnion<T extends readonly unknown[]> = T[number];
type U = TupleToUnion<['a', 'b', 1]>;   // 'a' | 'b' | 1

// Same idea with infer:
type TupleToUnion2<T> = T extends (infer E)[] ? E : never;
```
**Explain:** "Indexing a tuple with `number` gives the union of all element types."

### `First<T>`, `Last<T>`, `Length<T>`, `Pop<T>`
```ts
type First<T extends readonly unknown[]> = T extends readonly [infer H, ...unknown[]] ? H : never;
type Last<T extends readonly unknown[]>  = T extends readonly [...unknown[], infer L] ? L : never;
type Length<T extends readonly unknown[]> = T['length'];
type Pop<T extends readonly unknown[]>   = T extends readonly [...infer Rest, unknown] ? Rest : [];

type L1 = Last<[1, 2, 3]>;      // 3
type F1 = First<[]>;            // never
type N  = Length<['a', 'b']>;   // 2  (tuples have a literal length; arrays have `number`)
type P1 = Pop<[1, 2, 3]>;       // [1, 2]
```
**Explain `Last`:** "Variadic tuple types let me write a pattern with the rest first: 'anything, then one last element I'll call L'."

### `Flatten<T>` (nested tuple to flat tuple)
```ts
type Flatten<T extends readonly unknown[]> =
  T extends readonly [infer Head, ...infer Tail]
    ? Head extends readonly unknown[]
      ? [...Flatten<Head>, ...Flatten<Tail>]
      : [Head, ...Flatten<Tail>]
    : [];

type F = Flatten<[1, [2, [3, 4]], 5]>;   // [1, 2, 3, 4, 5]

// Flattening an array TYPE to its innermost element:
type DeepElement<T> = T extends readonly (infer E)[] ? DeepElement<E> : T;
type G = DeepElement<number[][][]>;      // number
```
**Explain:** "Take the first element. If it's itself a tuple, flatten it and spread it in; otherwise keep it. Then recurse on the rest. The base case is the empty tuple." It's the same algorithm as the JS `flatten`, written in types.

### `PathKeys<T>` (dot paths, like `'user.address.city'`)
```ts
type PathKeys<T> = T extends object
  ? {
      [K in keyof T & (string | number)]:
        T[K] extends Date | ((...a: any[]) => any) ? `${K}` :
        T[K] extends object ? `${K}` | `${K}.${PathKeys<T[K]>}` :
        `${K}`;
    }[keyof T & (string | number)]
  : never;

// And the value at a path:
type PathValue<T, P extends string> =
  P extends `${infer K}.${infer Rest}`
    ? K extends keyof T ? PathValue<T[K], Rest> : never
    : P extends keyof T ? T[P] : never;

interface Person {
  name: string;
  address: { city: string; geo: { lat: number; lng: number } };
  createdAt: Date;
}
type Paths = PathKeys<Person>;
// 'name' | 'address' | 'address.city' | 'address.geo' | 'address.geo.lat' | 'address.geo.lng' | 'createdAt'

declare function get<T, P extends PathKeys<T>>(obj: T, path: P): PathValue<T, P & string>;
declare const p: Person;
get(p, 'address.geo.lat');    // number
get(p, 'address.zip');        // Error: not a valid path
```
**Explain step by step:**
1. "For each key K, if the value is a nested object, produce K itself **and** `K.` followed by every path inside it (recursion). Otherwise just K."
2. "Wrapping in `{ ... }[keyof T]` turns the object of unions into one union."
3. "I stop at `Date` and functions, because they're objects but you don't want `createdAt.getTime` as a path."
4. "`PathValue` splits the path at the first dot with template-literal `infer` and walks down one level per recursion."

This is how libraries like react-hook-form type `register('address.city')`.

### Bonus: `UnionToIntersection<U>` (for senior candidates)
```ts
type UnionToIntersection<U> =
  (U extends any ? (x: U) => void : never) extends (x: infer I) => void ? I : never;

type X = UnionToIntersection<{ a: 1 } | { b: 2 }>;   // { a: 1 } & { b: 2 }
```
**Explain:** "First, distribution turns each member into a function taking that member: `((x: A) => void) | ((x: B) => void)`. Then I infer the parameter from that union of functions. Parameters are in a **contravariant** position, and when TS infers from several contravariant candidates it **intersects** them. So I get `A & B`."

### Bonus: `IsAny<T>`, `IsNever<T>`
```ts
type IsNever<T> = [T] extends [never] ? true : false;
type IsAny<T> = 0 extends 1 & T ? true : false;
// If T is any, 1 & any is any, and 0 fits in any. For every other T, 1 & T is 1 or never, and 0 fits in neither.
```

### Tricky questions

**Q1. Why do we check for functions first in `DeepPartial`?**
Functions are objects, so without the check, the mapped type would try to map over the function's properties and return an object type that's no longer callable.

**Q2. Why does `MyReturnType` need `F extends (...args: any) => any` in the constraint?**
It isn't strictly needed for the conditional to work, but it gives a clear error at the call site (`MyReturnType<string>` errors) instead of silently returning `never`.

**Q3. What does `UnwrapPromise<Promise<string> | number>` give?**
`string | number`. Distribution applies the unwrapping to each member.

**Q4. How do you test a type in an interview without a test framework?**
```ts
type Expect<T extends true> = T;
type cases = [
  Expect<Equals<MyPick<Todo, 'title'>, { title: string }>>,
  Expect<Equals<Last<[1, 2]>, 2>>,
];
```
If any line is wrong, it's a compile error.

---
