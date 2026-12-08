# Node.js: Interview Answers (Basic to Advanced)

Each topic has an explanation, an **"In plain words"** version for the hard parts, code, and **tricky questions with answers** at the end. Everything assumes Node 20 or 22 (LTS) unless stated otherwise. Code uses CommonJS or ESM as noted. Both work the same way unless the section says otherwise.

---

## Contents

**Basics**
1. Single-threaded but non-blocking, and the role of libuv
2. CommonJS vs ESM, `require` caching, npm scripts, `package-lock.json`

**Intermediate**
3. The event loop in Node: phases, `nextTick` vs promises vs `setImmediate` vs `setTimeout`, output puzzles
4. The libuv thread pool
5. What blocks the event loop, how to find it, how to fix it
6. Streams and backpressure (the 5 GB file question)
7. Buffers and `EventEmitter`
8. Express: middleware order, error handling, async errors, router structure

**Advanced**
9. `worker_threads` vs `cluster` vs `child_process`, using every CPU core
10. Memory leaks: heap snapshots, `--inspect`, clinic.js
11. Graceful shutdown, `unhandledRejection` and `uncaughtException`
12. Auth: JWT access and refresh tokens, where to store them, sessions vs JWT, OAuth2/OIDC
13. Security: helmet, rate limiting, input validation, injection, CORS
14. Background work: BullMQ and RabbitMQ consumers, idempotent jobs, retries
15. Real-time: WebSockets (Socket.IO) vs SSE, and scaling them
16. Logging (pino), observability, configuration and secrets
17. Mixed bag of tricky questions
18. Quick-revision cheat sheet

---

# BASICS

## 1. Single-threaded but non-blocking, and the role of libuv

### What "single-threaded" means
Your JavaScript runs on **one thread**, the main thread. Only one line of your JS code runs at any moment. There is one call stack, one heap for your objects, and no two JS functions ever run at the same time inside one Node process (worker threads aside, see section 9).

### What "non-blocking" means
When your code asks for something slow (read a file, query a database, call an API), Node **does not wait** for it. It hands the job to the operating system or to a helper thread, registers a callback, and moves on to the next piece of JS. When the slow job is finished, the callback is queued, and the **event loop** runs it once the call stack is empty.

So Node is single-threaded **for your JavaScript**, but the process as a whole uses several threads:

```
            Your JavaScript (one thread: V8 call stack + heap)
                               │
                               ▼
     ┌──────────────── Node.js bindings (C++) ────────────────┐
     │                                                        │
     ▼                                                        ▼
  libuv event loop                                  libuv thread pool (4 threads by default)
  - uses the OS's async I/O:                        - for work the OS can't do asynchronously:
    epoll (Linux), kqueue (macOS),                    file system, dns.lookup, crypto (pbkdf2,
    IOCP (Windows)                                    scrypt, randomBytes), zlib
  - network sockets, timers, signals,
    child process events
```

### The pieces
| Piece | Job |
|---|---|
| **V8** | Google's JS engine. Compiles and runs your JS, manages the heap and garbage collection. Knows nothing about files or the network. |
| **libuv** | A C library that gives Node its **event loop**, its **thread pool**, and a single cross-platform API over the operating system's async I/O (epoll, kqueue, IOCP). |
| **Node bindings / core modules** | `fs`, `net`, `http`, `crypto`, ... The JS API you call, wired through C++ to libuv and V8. |

### In plain words
Think of a restaurant with **one waiter** (the JS thread). The waiter takes your order and passes it to the **kitchen** (the OS and the thread pool). The waiter does not stand at the kitchen door waiting for your food. They go and take other tables' orders. When a dish is ready, the kitchen rings a bell (the callback is queued), and the waiter brings it out the next time their hands are free (the event loop picks it up when the call stack is empty).

- One waiter can serve **many** tables, as long as each table only needs quick attention. That's why Node handles thousands of concurrent connections with little memory.
- If one table asks the waiter to **personally** peel 10,000 potatoes (a CPU-heavy loop in JS), every other table waits. That's "blocking the event loop", and it's Node's main weakness.

### Why this design?
- **Threads cost memory** (around 1 MB of stack each in many runtimes) and context switching. A thread per connection doesn't scale to 50,000 idle WebSocket connections. One event loop does.
- **No locks** in your code: since only one piece of JS runs at a time, you never get two functions changing the same object at once.
- **Good fit:** I/O-heavy work such as APIs, gateways, real-time apps, proxies, BFFs (backend for frontend).
- **Bad fit:** CPU-heavy work such as image processing, video encoding, big calculations, unless you move it to worker threads or another service.

### Is Node "concurrent" or "parallel"?
- **Concurrent:** yes. Many requests are in progress at once; their I/O overlaps.
- **Parallel:** your JS is not (one thread), but the I/O and thread-pool work truly run in parallel. With `worker_threads` or `cluster` your JS can run in parallel too.

### Tricky questions

**Q1. "If Node is single-threaded, how can it read 4 files at the same time?"**
The file reads aren't done by the JS thread. `fs` work runs on libuv's thread pool (4 threads by default), so 4 reads really run in parallel. The JS thread only starts them and later runs their callbacks.

**Q2. Is network I/O done by the thread pool?**
**No.** Sockets use the OS's own async mechanisms (epoll, kqueue, IOCP). A single thread can watch thousands of sockets. The thread pool is used only for work the OS can't do asynchronously in a portable way: file system calls, `dns.lookup`, some `crypto` and `zlib`.

**Q3. How many threads does a "hello world" Node process actually have?**
More than one, around 7 or more: the main thread, V8's background threads (garbage collection, compilation), and libuv's thread pool once something uses it. You can see them with `top -H` or Task Manager. "Single-threaded" only describes where your JavaScript runs.

**Q4. What happens to other requests while one request runs `while (Date.now() < end) {}` for 5 seconds?**
They all wait. Their sockets accept data (the OS buffers it), but no JS callback can run until the loop ends. Health checks fail, latency spikes for every user. That's the classic "blocking the event loop" problem.

**Q5. Why is Node good for an API gateway but bad for resizing images?**
A gateway mostly waits on the network: lots of concurrency, little CPU, which suits the event loop. Resizing images is pure CPU work. On the main thread it blocks everyone. Use `sharp` (which does the work in native threads), worker threads, or a separate service.

**Q6. Is `async` code always non-blocking?**
**No.** `async` only means the function returns a promise. The synchronous parts inside it still run on the main thread. `async function f() { heavyLoop(); }` blocks just as much as the plain version.

---

## 2. CommonJS vs ESM, `require` caching, npm scripts, `package-lock.json`

### The two module systems

| | CommonJS (CJS) | ES Modules (ESM) |
|---|---|---|
| Syntax | `const x = require('x')`, `module.exports = ...` | `import x from 'x'`, `export default ...` |
| When it loads | **At run time, synchronously.** `require` is a normal function call. | **Statically.** Imports are found and linked before any code runs. |
| Can be conditional? | Yes: `if (a) require('x')` | Static `import` must be top-level. Use `await import('x')` for conditional or lazy loading. |
| What you get | A **copy** of `module.exports` at the time of the call (for primitives, a snapshot) | **Live bindings**: if the exporting module changes a variable, importers see the new value |
| Top-level `await` | No | Yes |
| `this` at top level | `module.exports` | `undefined` |
| `__dirname`, `__filename` | Available | Not available. Use `import.meta.dirname` / `import.meta.filename` (Node 20.11+) or `fileURLToPath(import.meta.url)` |
| File extension in imports | Optional (`require('./util')`) | **Required** for relative files (`import './util.js'`) |
| Strict mode | Only with `'use strict'` | Always |
| Tree shaking | Hard (dynamic) | Easy (static), which is why bundlers prefer it |

### How Node decides which one a file is
- `.mjs` is always ESM. `.cjs` is always CJS.
- `.js` follows the nearest `package.json`: `"type": "module"` means ESM, `"type": "commonjs"` (or no field) means CJS.

### Interop
- **ESM importing CJS:** works. `import pkg from './old.cjs'` gives you `module.exports` as the default export. Named imports work only when Node can detect them statically.
- **CJS requiring ESM:** historically impossible (you had to use `await import()`). Since **Node 22.12 and 20.19**, `require()` of an ES module works without a flag, **as long as the module has no top-level `await`**.

### How `require` works, step by step
1. **Resolve** the path: core module (`fs`)? Relative file (`./x`, try `.js`, `.json`, `.node`, then `./x/index.js`)? Otherwise walk up the `node_modules` folders.
2. **Check the cache** (`require.cache`, keyed by the resolved absolute path). If it's there, return its `exports` straight away.
3. **Wrap** the file's code in a function and run it:
   ```js
   (function (exports, require, module, __filename, __dirname) {
     // your module code
   });
   ```
   That wrapper is why `require`, `module` and `__dirname` look like globals but aren't, and why variables in a module are private to it.
4. **Cache** the module and return `module.exports`.

### `require` caching
Because of step 2, a module's top-level code runs **once per process**, no matter how many files require it. Every caller gets the **same object**.

```js
// counter.js
let count = 0;
module.exports = { inc: () => ++count };

// a.js
const c = require('./counter'); c.inc();
// b.js
const c = require('./counter'); console.log(c.inc()); // 2: same instance as in a.js
```

That's why a module that exports `new DbPool()` acts as a **singleton**. Caveats:
- The cache key is the **resolved path**. Two copies of the same package in different `node_modules` folders are two different singletons (a classic bug with two versions of a library).
- You can delete from the cache (`delete require.cache[require.resolve('./x')]`) to force a reload. It's useful in tests, but rarely a good idea in production.
- ESM has its own cache (the module map) and you **can't** clear it.

### Circular dependencies
```js
// a.js
exports.loaded = false;
const b = require('./b');
console.log('in a, b.loaded =', b.loaded);
exports.loaded = true;

// b.js
const a = require('./a');
console.log('in b, a.loaded =', a.loaded);
exports.loaded = true;

// node a.js prints:
// in b, a.loaded = false   <- b got a's *unfinished* exports
// in a, b.loaded = true
```
In CJS, a cycle gives you a **partially filled** `exports` object. If `a.js` had used `module.exports = {...}` *after* requiring `b`, then `b` would hold the old, empty object forever. In ESM, cycles work through live bindings, but touching a binding before it's initialised throws a `ReferenceError` (the TDZ).

### npm scripts
```json
{
  "scripts": {
    "prebuild": "rimraf dist",
    "build": "tsc -p .",
    "postbuild": "node scripts/copy-assets.js",
    "start": "node dist/server.js",
    "dev": "node --watch --env-file=.env src/server.js",
    "test": "node --test"
  }
}
```
- `npm run build` runs `prebuild`, then `build`, then `postbuild` automatically.
- Scripts run with `node_modules/.bin` on the `PATH`, so you can call `tsc` or `jest` without `npx`.
- `npm start` and `npm test` don't need `run`.
- Arguments go after `--`: `npm test -- --watch`.
- `npx some-cli` runs a package's binary, downloading it temporarily if it isn't installed.
- In Docker, run `node server.js` directly in `CMD`, not `npm start`. npm adds an extra process and doesn't pass signals like `SIGTERM` on reliably (see section 11).

### Semantic versioning and `package-lock.json`
- Version `MAJOR.MINOR.PATCH`. A breaking change bumps MAJOR, a new feature MINOR, a fix PATCH.
- `"^1.4.2"` allows `>=1.4.2 <2.0.0` (any minor or patch). `"~1.4.2"` allows `>=1.4.2 <1.5.0` (patches only). `"1.4.2"` is exact.
- `package.json` holds **ranges**. `package-lock.json` holds the **exact** version, download URL and integrity hash of every package in the whole tree, including dependencies of dependencies.
- **Commit the lock file** for apps, so every machine and CI build installs exactly the same tree.

| | `npm install` | `npm ci` |
|---|---|---|
| Uses the lock file | Yes, but may **update** it if `package.json` changed | Yes, **exactly**. Fails if the lock and `package.json` disagree |
| Deletes `node_modules` first | No | Yes |
| Use it | On your machine when adding packages | **In CI and Docker builds**: reproducible and faster |

- `dependencies` ship to production. `devDependencies` are for building and testing (`npm ci --omit=dev` leaves them out).
- `peerDependencies`: "I need this package, but the app must provide it", as with a React component library that needs `react`.

### Tricky questions

**Q1. Two files `require('./config')`. How many times does `config.js` run?**
**Once.** The second call returns the cached `module.exports`. If it runs twice, the paths resolved differently, for example a case difference on a case-insensitive file system, or two copies in different `node_modules` folders.

**Q2. What's the difference between `exports.x = 1` and `exports = { x: 1 }`?**
`exports` is just a variable that starts out pointing at `module.exports`. `exports.x = 1` adds a property to that shared object, so it works. `exports = {...}` only points the local variable somewhere else; `module.exports` is still the old empty object, so nothing is exported. Use `module.exports = {...}` to replace the whole export.

**Q3. Live bindings: what prints?**
```js
// counter.mjs
export let count = 0;
export function inc() { count++; }

// main.mjs
import { count, inc } from './counter.mjs';
inc();
console.log(count); // 1: an ESM import is a live view of the exporter's variable
```
With CJS, `const { count, inc } = require('./counter')` would print **0**, because destructuring copied the number at require time.

**Q4. Why does `import x from './util'` fail in Node ESM when it works in webpack or TypeScript?**
Node's ESM loader does **no extension guessing and no `index.js` lookup**. You must write `./util.js`. Bundlers and TypeScript's older module resolution add that guessing themselves.

**Q5. Can you `require` JSON? Can you `import` it?**
`require('./data.json')` works and the result is cached. In ESM you need an import attribute: `import data from './data.json' with { type: 'json' };`.

**Q6. `npm install` changed `package-lock.json` in CI. What's wrong?**
CI should use `npm ci`, which never writes the lock file and fails if it doesn't match `package.json`. A lock file changing in CI means someone edited `package.json` without committing the updated lock.

**Q7. A dependency is listed as `^2.3.0`. Production broke after a fresh build even though no one changed code. How?**
Without a committed lock file (or with `npm install` instead of `npm ci`), a fresh install picked up a newer `2.x` release, which had a bug. Fix: commit the lock file, use `npm ci`, and update dependencies on purpose (Renovate or Dependabot pull requests that run the tests).

---

# INTERMEDIATE

## 3. The event loop in Node

### The phases
Each turn of the loop (a "tick") goes through these phases **in order**. Each phase has a queue of callbacks.

```
   ┌───────────────────────────────┐
┌─>│            timers             │  setTimeout / setInterval callbacks whose time is up
│  └──────────────┬────────────────┘
│  ┌──────────────┴────────────────┐
│  │       pending callbacks       │  a few system I/O callbacks deferred from the last turn
│  └──────────────┬────────────────┘  (for example some TCP errors)
│  ┌──────────────┴────────────────┐
│  │         idle, prepare         │  internal use only
│  └──────────────┬────────────────┘
│  ┌──────────────┴────────────────┐
│  │             poll              │  ← most I/O callbacks run here (fs, network).
│  │                               │    If nothing else is pending, the loop WAITS here
│  └──────────────┬────────────────┘    for new I/O, up to the next timer's due time.
│  ┌──────────────┴────────────────┐
│  │             check             │  setImmediate callbacks
│  └──────────────┬────────────────┘
│  ┌──────────────┴────────────────┐
└──┤        close callbacks        │  'close' events, e.g. socket.on('close')
   └───────────────────────────────┘

   Between EVERY single callback above (Node 11+):
     1. drain the process.nextTick queue (completely)
     2. drain the promise microtask queue (completely)
     (repeat 1 and 2 until both are empty)
```

The loop keeps going while there is something to wait for: active timers, open sockets or servers, pending file operations. When nothing is left, the process exits. That's why a script with only `console.log` ends at once, while one with `http.createServer().listen()` keeps running.

### In plain words
Imagine a **security guard doing rounds** of a building, always visiting rooms in the same order:
1. **Timers room:** "Is any alarm clock due? Ring it."
2. **Poll room (the mailroom):** "Any letters (finished I/O)? Hand them out. If there's nothing to do anywhere, wait here for mail until the next alarm clock is due."
3. **Check room:** "Anyone who said *call me right after the mailroom* (`setImmediate`)? Call them."
4. **Close room:** "Anyone hanging up? Say goodbye."

And there are two **VIP lines** that cut in after every single job the guard finishes: first the `process.nextTick` line, then the promise line. The guard empties both VIP lines completely before doing the next normal job.

### The queues, from highest to lowest priority
| Queue | Filled by | When it runs |
|---|---|---|
| 1. **nextTick queue** | `process.nextTick(fn)` | As soon as the current operation finishes, before anything else |
| 2. **Microtask queue** | `Promise.then/catch/finally`, code after `await`, `queueMicrotask(fn)` | Right after the nextTick queue is empty |
| 3. **Timers phase** | `setTimeout`, `setInterval` | In the timers phase, once their delay has passed |
| 4. **Poll phase** | I/O callbacks (`fs.readFile`, sockets) | In the poll phase |
| 5. **Check phase** | `setImmediate(fn)` | Right after the poll phase |
| 6. **Close phase** | `'close'` handlers | End of the turn |

### `process.nextTick` vs `setImmediate` vs `setTimeout(fn, 0)` vs promises
- **`process.nextTick(fn)`**: "Run `fn` right after the current operation, before promises and before the loop continues." The names are confusing: `nextTick` actually runs **sooner** than `setImmediate`.
- **Promise callbacks / `queueMicrotask`**: right after the nextTick queue.
- **`setTimeout(fn, 0)`**: the delay becomes **1 ms** (anything below 1 is treated as 1). It runs in the next timers phase once 1 ms has passed.
- **`setImmediate(fn)`**: runs in the check phase of the current or next loop turn, right after poll.

**Why does `nextTick` exist?** Mostly so that APIs can call a callback asynchronously but **before** any I/O happens. The classic use is emitting an event from a constructor after the caller has had a chance to attach listeners:
```js
class Conn extends EventEmitter {
  constructor() {
    super();
    process.nextTick(() => this.emit('ready')); // emitted after `new Conn()` returns
  }
}
const c = new Conn();
c.on('ready', () => console.log('ready')); // still catches it
```

**Danger:** a `nextTick` that schedules another `nextTick` recursively **starves the loop**: I/O never runs, because the nextTick queue never empties. A recursive `setImmediate` doesn't have this problem, since new immediates wait for the next turn.

### `setTimeout(0)` vs `setImmediate` in the main script: why the order is random
In the main module, the order of these two is **not guaranteed**:
```js
setTimeout(() => console.log('timeout'), 0);
setImmediate(() => console.log('immediate'));
```
When the loop starts, it enters the timers phase. If 1 ms has already passed since the timeout was set (it depends on how busy the machine is), `timeout` runs first. If not, the loop moves on to poll, then check, and `immediate` runs first.

**Inside an I/O callback, `setImmediate` always wins**, because the callback runs in the poll phase, and check comes right after poll, before the loop gets back round to timers.

### Output puzzles

**P1. The basic mix (CommonJS file)**
```js
console.log('1 start');
setTimeout(() => console.log('2 timeout'), 0);
setImmediate(() => console.log('3 immediate'));
Promise.resolve().then(() => console.log('4 promise'));
process.nextTick(() => console.log('5 nextTick'));
console.log('6 end');
```
**Output:**
```
1 start
6 end
5 nextTick
4 promise
2 timeout      <- these two can swap
3 immediate    <-
```
**Why:**
1. Synchronous code runs first: `1 start`, `6 end`.
2. The script is done, so the nextTick queue drains: `5 nextTick`.
3. Then the microtask queue: `4 promise`.
4. The event loop starts. `timeout` vs `immediate` depends on whether 1 ms has passed (see above).

**P2. Inside an I/O callback**
```js
const fs = require('fs');
fs.readFile(__filename, () => {
  setTimeout(() => console.log('timeout'), 0);
  setImmediate(() => console.log('immediate'));
  process.nextTick(() => console.log('nextTick'));
});
```
**Output:** `nextTick`, `immediate`, `timeout`. **Always.**
**Why:** the `readFile` callback runs in the **poll** phase. When it ends, the nextTick queue drains (`nextTick`). The loop then moves to **check** (`immediate`), and only on the next turn reaches **timers** (`timeout`).

**P3. nextTick inside nextTick, and inside a promise**
```js
process.nextTick(() => {
  console.log('t1');
  process.nextTick(() => console.log('t2'));
});
Promise.resolve().then(() => {
  console.log('p1');
  process.nextTick(() => console.log('t3'));
});
Promise.resolve().then(() => console.log('p2'));
```
**Output:** `t1`, `t2`, `p1`, `p2`, `t3`.
**Why:**
1. The nextTick queue drains **completely, including ticks added while draining**: `t1`, then `t2`.
2. The microtask queue drains completely: `p1` (which queues `t3`), then `p2`. A nextTick added from inside a promise doesn't interrupt the promise queue.
3. Node checks the nextTick queue again: `t3`.

**P4. Microtasks run between timers (Node 11+)**
```js
setTimeout(() => {
  console.log('timeout 1');
  Promise.resolve().then(() => console.log('promise 1'));
}, 0);
setTimeout(() => {
  console.log('timeout 2');
  process.nextTick(() => console.log('nextTick 2'));
}, 0);
```
**Output (Node 11 and later):** `timeout 1`, `promise 1`, `timeout 2`, `nextTick 2`.
**Why:** since Node 11, the nextTick and microtask queues drain after **each** timer callback, not after the whole timers phase. This matches browsers. (Node 10 and older printed `timeout 1`, `timeout 2`, `nextTick 2`, `promise 1`. Mentioning that change scores points.)

**P5. `async`/`await` mixed in**
```js
async function a() {
  console.log('a1');
  await b();
  console.log('a2');
}
async function b() {
  console.log('b');
}
console.log('start');
setTimeout(() => console.log('timeout'), 0);
a();
process.nextTick(() => console.log('tick'));
console.log('end');
```
**Output:** `start`, `a1`, `b`, `end`, `tick`, `a2`, `timeout`.
**Why:**
1. `a()` runs synchronously until the first `await`: `a1`, then `b()` runs synchronously too: `b`.
2. `await` pauses `a`. The rest of `a` (`a2`) becomes a **microtask**.
3. `end` prints, then the nextTick queue (`tick`), then microtasks (`a2`), then the event loop (`timeout`).

**P6. Promise chains interleave**
```js
Promise.resolve().then(() => console.log(1)).then(() => console.log(2));
Promise.resolve().then(() => console.log(3)).then(() => console.log(4));
```
**Output:** `1 3 2 4`.
**Why:** only the first `.then` of each chain is queued at the start. When `1` runs, it queues `2` at the **end** of the microtask queue, behind `3`.

**P7. setImmediate and nextTick between immediates**
```js
setImmediate(() => {
  console.log('immediate 1');
  process.nextTick(() => console.log('tick inside immediate 1'));
});
setImmediate(() => console.log('immediate 2'));
```
**Output:** `immediate 1`, `tick inside immediate 1`, `immediate 2`.
**Why:** the nextTick queue drains after each `setImmediate` callback (Node 11+), before the next immediate.

**P8. Timers are a minimum, not a promise**
```js
const start = Date.now();
setTimeout(() => console.log('fired after', Date.now() - start, 'ms'), 10);
while (Date.now() - start < 200) {} // block for 200 ms
```
**Output:** `fired after 200 ms` (or a little more), **not 10**.
**Why:** a timer only says "not before 10 ms". The callback can't run while the main thread is busy. This is the simplest way to show what blocking the event loop does.

**P9. `nextTick` vs `queueMicrotask`**
```js
queueMicrotask(() => console.log('microtask'));
process.nextTick(() => console.log('nextTick'));
```
**Output (CommonJS):** `nextTick`, `microtask`. The nextTick queue drains first, whatever order the calls were made in.

**P10. The ESM twist**
Same code as P9, saved as `test.mjs` (or in a `"type": "module"` package):
```js
queueMicrotask(() => console.log('microtask'));
process.nextTick(() => console.log('nextTick'));
```
**Output (ESM):** `microtask`, `nextTick`.
**Why:** an ES module's top-level code itself runs inside a promise job (module evaluation is asynchronous). Microtasks queued during it run as part of that same microtask checkpoint, **before** Node gets a chance to drain the nextTick queue. Few candidates know this. It's a good reason not to rely on the order between `nextTick` and promises at all.

**P11. Starving the loop**
```js
let n = 0;
function spin() { if (++n < 1e7) process.nextTick(spin); }
spin();
setTimeout(() => console.log('timeout'), 0);
fs.readFile(__filename, () => console.log('file read'));
```
Neither `timeout` nor `file read` runs until all 10 million ticks are done, because the nextTick queue must be empty before the loop moves on. With `setImmediate(spin)` instead, the loop runs a full turn between calls, so timers and I/O get their turn.

### Tricky questions

**Q1. Which runs first: `process.nextTick` or `setImmediate`?**
`process.nextTick`, almost always. It runs before the loop moves to the next phase. `setImmediate` waits for the check phase. The names are the wrong way round, and the Node docs admit it.

**Q2. When would you use `setImmediate` over `process.nextTick`?**
When you want to **give I/O a chance** first, for example when splitting a long job into chunks (section 5). `nextTick` is for "after this function, before anything else": emitting events after a constructor, or making a callback consistently async. The Node docs recommend `setImmediate` in most cases, because it's easier to reason about and can't starve the loop.

**Q3. Is the browser's event loop the same as Node's?**
The idea is the same (a call stack, then microtasks, then a macrotask), but:
- the browser has no phases like poll and check, but it does have rendering steps (`requestAnimationFrame`, layout, paint)
- the browser has no `process.nextTick` or `setImmediate`
- Node runs microtasks between each callback since Node 11, just as browsers do between tasks

**Q4. Why can `setTimeout(fn, 0)` and `setImmediate(fn)` swap order between runs?**
`setTimeout(0)` really means 1 ms. Whether 1 ms has passed by the time the loop first checks timers depends on how long process start-up took. Inside an I/O callback the order is fixed: immediate first.

**Q5. What does "the event loop is waiting in the poll phase" mean for CPU usage?**
When there's no work, libuv blocks in `epoll_wait` (or the OS equivalent) with a timeout until the next timer. The process uses **0% CPU** while it waits. It is not a busy loop.

**Q6. A promise callback throws. In which phase does the error surface?**
In none of the loop phases: it rejects the promise returned by `.then`. If nothing handles that rejection, Node fires `unhandledRejection` once the microtask queue is drained, and by default (Node 15+) the process **crashes** (section 11).

**Q7. Does `await` always take at least one microtask, even on a value that isn't a promise?**
Yes. `await 5` still pauses the function and resumes it in a later microtask. So `await` on a plain value isn't free: it lets other queued microtasks run first.

---

## 4. The libuv thread pool

### What it is
A fixed set of background threads that libuv keeps for work the operating system can't do asynchronously in a portable way. The JS thread hands a job to the pool, keeps running, and later gets the result as a callback.

- **Default size: 4 threads.**
- Change it with the environment variable **`UV_THREADPOOL_SIZE`** (maximum 1024). It must be set **before the pool is first used**, which in practice means before the process starts: `UV_THREADPOOL_SIZE=16 node server.js`. Setting `process.env.UV_THREADPOOL_SIZE` at the very top of your entry file usually works too, but setting it outside the process is the safe way.
- **One pool per process**, shared by everything in it.

### What uses the pool, and what doesn't
| Uses the thread pool | Does **not** use it |
|---|---|
| **File system:** almost all async `fs` calls (`readFile`, `writeFile`, `stat`, ...) | **Network I/O:** TCP, UDP, HTTP, database drivers (they talk over sockets) |
| **DNS:** `dns.lookup()` (and so `http.get('http://example.com')`, which uses it by default) | `dns.resolve*()`: does DNS queries over the network itself (c-ares) |
| **Crypto:** `pbkdf2`, `scrypt`, `randomBytes`, `randomFill`, `generateKeyPair` (async versions) | Timers, `setImmediate`, `process.nextTick` |
| **zlib:** async compress and decompress (`gzip`, `deflate`) | Your own JavaScript (that always runs on the main thread) |
| Some native add-ons that choose to use it | Child process events, signals |

### In plain words
The thread pool is a **back office with 4 clerks**. The waiter (JS thread) drops paperwork in their tray: "read this file", "hash this password", "zip this". If 4 clerks are busy and you drop in a 5th job, it **queues** until a clerk is free. Customers waiting only on the phone (network calls) never need the clerks, because the phone system (the OS) handles that itself.

### Why it matters: a demonstration
```js
const crypto = require('crypto');
const start = Date.now();

for (let i = 1; i <= 6; i++) {
  crypto.pbkdf2('password', 'salt', 100_000, 64, 'sha512', () => {
    console.log(`hash ${i}: ${Date.now() - start} ms`);
  });
}
```
With the default 4 threads on a machine with at least 4 cores:
```
hash 1: ~250 ms
hash 2: ~250 ms
hash 3: ~255 ms
hash 4: ~260 ms   <- the first 4 run in parallel
hash 5: ~500 ms
hash 6: ~505 ms   <- the last 2 had to wait for a free thread
```
With `UV_THREADPOOL_SIZE=6`, all six finish at around the same time (if you have 6 cores).

### Real-world problems the pool causes
1. **Slow file system or DNS blocks everything else in the pool.** If 4 slow `dns.lookup` calls are stuck (a slow DNS server), every `fs.readFile` and `bcrypt` hash waits behind them. Symptoms: random latency spikes in unrelated code.
2. **Password hashing under load.** `bcrypt`/`argon2`/`scrypt` on login are deliberately slow. Fifty logins at once queue behind 4 threads, and file reads queue with them.
3. **Fixes:**
   - Raise `UV_THREADPOOL_SIZE` to about the number of cores or a bit more, when the work is CPU-bound in the pool (crypto, zlib). For file I/O, more threads can help even beyond the core count, since the threads mostly wait.
   - Use `dns.resolve` or a caching resolver instead of `dns.lookup` for heavy outbound traffic, or keep connections alive (`keepAlive` agents) so you look up names less often.
   - Move heavy crypto to its own service or to worker threads.

### Thread pool vs worker threads
They're different things:
- **Thread pool:** C++ threads that run **libuv's built-in jobs** (fs, crypto, zlib). You can't send your own JS function to them.
- **`worker_threads`:** run **your own JavaScript** in parallel, each with its own V8 instance and event loop (section 9).

### Tricky questions

**Q1. Does increasing `UV_THREADPOOL_SIZE` make HTTP requests faster?**
**No.** Network I/O doesn't use the pool. It only helps work that does: fs, `dns.lookup`, crypto, zlib.

**Q2. Why can a slow DNS server make `fs.readFile` slow?**
`dns.lookup` (used by default by `http`, `net` and most database drivers when they connect by host name) runs on the same 4 threads as `fs`. Slow lookups hold the threads, so file operations queue.

**Q3. Are `fs.readFileSync` and `crypto.pbkdf2Sync` on the thread pool?**
**No.** The `*Sync` versions run **on the main thread** and block the event loop until they finish. Only the async versions use the pool.

**Q4. Does the thread pool size need to match the CPU core count?**
Roughly, for CPU-bound pool work (crypto, zlib): more threads than cores just adds context switching. For I/O-bound pool work (fs on a network drive), more threads than cores can help because most of them are waiting.

**Q5. Is `bcrypt` (the npm package) on the thread pool?**
The native `bcrypt` package runs its hashing on the libuv thread pool (async API). `bcryptjs` is pure JavaScript, so it runs **on the main thread** and blocks the loop while it hashes. A common hidden performance problem.

---

## 5. What blocks the event loop, and how to find and fix it

### What "blocking" means
Any **synchronous** work on the main thread that takes long enough for other callbacks to wait noticeably. As a rule of thumb, a single callback should take **well under 10 ms**; anything over about 50–100 ms is visible to users as latency for **every** request in that process, not just the one doing the work.

### Common causes
| Cause | Example | Why it blocks |
|---|---|---|
| **Sync APIs** | `fs.readFileSync`, `crypto.pbkdf2Sync`, `zlib.gzipSync`, `child_process.execSync` | Do all the work on the main thread |
| **Big JSON** | `JSON.parse` of a 50 MB body, `JSON.stringify` of a huge object | Both are synchronous and O(size) |
| **CPU-heavy loops** | Building reports in memory, nested loops over 100k items, sorting millions of items | Pure JS work |
| **Catastrophic regex (ReDoS)** | `/^(a+)+$/.test('aaaaaaaaaaaaaaaaaaaaaaaaaaaaaa!')` | Backtracking explodes exponentially; one request can freeze the process for minutes |
| **Large synchronous transforms** | Parsing a big CSV or XML string in one go | Same as big JSON |
| **Pure-JS crypto or compression** | `bcryptjs`, image processing in JS | Runs on the main thread |

### How to find it
1. **Measure event loop delay** (do this in production):
   ```js
   const { monitorEventLoopDelay } = require('perf_hooks');
   const h = monitorEventLoopDelay({ resolution: 20 });
   h.enable();
   setInterval(() => {
     console.log({
       p50: h.percentile(50) / 1e6, // nanoseconds -> ms
       p99: h.percentile(99) / 1e6,
       max: h.max / 1e6
     });
     h.reset();
   }, 10_000);
   ```
   A p99 above roughly 50–100 ms means something is blocking. Export it as a metric and alert on it. `prom-client`'s default metrics include it.
2. **Profile the CPU:**
   - `node --cpu-prof server.js` writes a `.cpuprofile` file. Open it in Chrome DevTools (Performance tab) to get a flame graph.
   - `node --inspect server.js`, then open `chrome://inspect` and record a profile while you send load.
   - `clinic flame` / `clinic doctor` (clinic.js) or `0x` produce flame graphs automatically. Wide boxes at the top of the flame graph are the functions eating CPU.
3. **Find blocking sync calls:** `node --trace-sync-io server.js` prints a warning with a stack trace every time a sync API is used after the first turn of the loop.
4. **Symptoms in production:** latency rising for all endpoints at once, health checks timing out, CPU at 100% on one core while the others idle.

### How to fix it
1. **Use the async version** of every API (`fs.promises.readFile`, `crypto.pbkdf2`, `zlib.gzip`). Sync APIs are fine only at start-up (reading config before `listen`).
2. **Stream instead of loading everything** (section 6): stream big files, parse big JSON with a streaming parser (`stream-json`), and send big responses as streams.
3. **Split the work into chunks** and give the loop a turn between them:
   ```js
   async function processInChunks(items, fn, chunkSize = 1000) {
     for (let i = 0; i < items.length; i += chunkSize) {
       items.slice(i, i + chunkSize).forEach(fn);
       await new Promise(setImmediate); // let I/O and other requests run
     }
   }
   ```
   The whole job takes about as long, but other requests stay responsive. Use `setImmediate`, not `process.nextTick`: `nextTick` would not let I/O in.
4. **Move CPU work to worker threads** (section 9), ideally through a pool such as `piscina`.
5. **Move it out of the request entirely:** put the job on a queue (BullMQ, RabbitMQ), let a separate worker process run it, and tell the client when it's done (polling, a webhook, or a WebSocket).
6. **Guard against ReDoS:** avoid nested quantifiers like `(a+)+`, limit input length before matching, and use safe-regex linting or the `re2` package (linear-time regex).
7. **Limit payload size:** `express.json({ limit: '1mb' })`, so nobody can send a 500 MB JSON body for you to parse.

### Tricky questions

**Q1. Your API's p99 latency jumps from 50 ms to 2 s, for every endpoint, every few minutes. CPU is fine on average. Where do you look?**
Something periodically blocks the loop, for example a cron job in the same process that builds a big report, a huge `JSON.stringify` for logging, or a large cache rebuild. Check the event loop delay metric for spikes at the same times, then take a CPU profile during a spike. The fix is to move that job off the main thread or out of the process.

**Q2. Is `await`ing in a `for` loop over 1 million items "non-blocking"?**
Only if each `await` actually waits on something asynchronous. `await` on a resolved value hands control back only to the **microtask** queue, so I/O and timers still can't run until the whole loop ends. To let I/O in, yield with `setImmediate` (a macrotask).

**Q3. Why is `JSON.parse` a problem when it's "built in and fast"?**
It's fast per byte, but synchronous and O(n). Parsing 100 MB can take about a second, during which nothing else runs. For big payloads, limit the body size, stream-parse, or do it in a worker.

**Q4. A health check endpoint returns instantly in tests but times out in production under load. Why?**
The health check needs the event loop like any other request. If the loop is blocked or badly lagging, the health check waits too, the orchestrator decides the instance is dead, and it restarts it, often making the overload worse. Track event loop delay, and keep liveness checks separate from readiness checks.

**Q5. Is reading a 1 KB config file with `readFileSync` at start-up a problem?**
No. Before the server starts listening, nothing else is waiting. Blocking calls only hurt once you're serving traffic.

---

## 6. Streams and backpressure

### What streams are
A stream processes data **piece by piece (in chunks)** instead of loading all of it into memory first. Memory use stays flat (a few chunks at a time) however big the data is, and work starts as soon as the first chunk arrives.

### The four types
| Type | What it does | Examples |
|---|---|---|
| **Readable** | A source you read from | `fs.createReadStream`, an HTTP **request** on the server, `process.stdin`, a database cursor |
| **Writable** | A destination you write to | `fs.createWriteStream`, an HTTP **response** on the server, `process.stdout` |
| **Duplex** | Readable and writable, **independent** sides | A TCP socket (what you write goes to the other side, what you read came from it) |
| **Transform** | A duplex where the output is **computed from the input** | `zlib.createGzip()`, `crypto.createCipheriv`, a CSV parser |

### Key ideas
- **Chunks** are `Buffer`s by default, or any JS value in **object mode** (`{ objectMode: true }`).
- **`highWaterMark`:** how much a stream buffers internally before it signals "I'm full". Defaults: 64 KiB for `fs` read streams; 16 KiB for other byte streams before Node 22 and 64 KiB from Node 22; 16 objects in object mode. It's a threshold, not a hard limit.
- **Readable modes:**
  - **Flowing:** data is pushed to you through `'data'` events (also when you `pipe()` or use `for await`).
  - **Paused:** you pull with `read()`.
- **Events:** readable has `'data'`, `'end'`, `'error'`, `'close'`; writable has `'drain'`, `'finish'`, `'error'`, `'close'`.

### In plain words: backpressure
You're filling a bucket (the writable) from a fire hose (the readable), and the bucket drains through a small hole at the bottom (the disk or network is slower than the source). If you keep the hose wide open, the bucket overflows. In Node terms, data piles up in memory until the process crashes.

**Backpressure** is the writable saying "**stop, I'm full**" and later "**OK, I've drained, go again**". The hose has to listen.

In code:
- `writable.write(chunk)` returns **`false`** when the internal buffer is past `highWaterMark`. That means "stop writing".
- The writable emits **`'drain'`** when it has room again. That means "you can continue".
- `pipe()` and `pipeline()` do this for you. If you call `write()` yourself in a loop, **you** must respect it.

### Backpressure done by hand
```js
const fs = require('fs');
const { once } = require('events');

async function writeMillionLines(path) {
  const out = fs.createWriteStream(path);
  for (let i = 0; i < 1_000_000; i++) {
    const ok = out.write(`line ${i}\n`);
    if (!ok) {
      // buffer is full: wait until the disk catches up
      await once(out, 'drain');
    }
  }
  out.end();                 // no more data
  await once(out, 'finish'); // everything flushed to the OS
}
```
**Without the `if (!ok)` check**, the loop would queue all one million strings in memory in a few milliseconds, because `write()` never blocks. With huge data that becomes an out-of-memory crash. This is the single most common streams mistake.

### `pipe()` vs `pipeline()`
```js
// pipe(): handles backpressure, but NOT errors or cleanup
src.pipe(gzip).pipe(dest);
// If src fails, dest is never closed (leaked file handle), and the error
// isn't passed along: each stream needs its own 'error' handler.

// pipeline(): handles backpressure, errors AND cleanup. Always prefer it.
const { pipeline } = require('stream/promises');
await pipeline(src, gzip, dest); // any error rejects, and every stream is destroyed
```

### The classic question: "Process a 5 GB file without running out of memory"

**The wrong way:**
```js
const data = await fs.promises.readFile('huge.log'); // tries to load all 5 GB into memory
// Fails with ERR_FS_FILE_TOO_LARGE (readFile refuses files over 2 GB) or runs out of memory.
```

**The right way: compress a 5 GB file with streams**
```js
const fs = require('fs');
const zlib = require('zlib');
const { pipeline } = require('stream/promises');

async function gzipFile(src, dest) {
  await pipeline(
    fs.createReadStream(src, { highWaterMark: 1024 * 1024 }), // read 1 MB chunks
    zlib.createGzip(),
    fs.createWriteStream(dest)
  );
  console.log('done');
}
gzipFile('huge.log', 'huge.log.gz').catch(console.error);
```
Memory stays at a few MB the whole time: one chunk being read, one being compressed, one being written. If the disk is slow, `pipeline` pauses reading automatically.

**Processing it line by line** (count errors in a 5 GB log):
```js
const fs = require('fs');
const readline = require('readline');

async function countErrors(path) {
  const rl = readline.createInterface({
    input: fs.createReadStream(path),
    crlfDelay: Infinity // treat \r\n as one line break
  });
  let errors = 0;
  for await (const line of rl) {
    if (line.includes('ERROR')) errors++;
  }
  return errors;
}
```

### A custom Transform: a CSV line parser
The tricky part interviewers look for: **a chunk boundary can fall in the middle of a line** (and even in the middle of a multi-byte UTF-8 character). You have to keep the leftover piece and join it to the next chunk.

```js
const { Transform } = require('stream');
const { StringDecoder } = require('string_decoder');

class CsvParser extends Transform {
  constructor() {
    // input: bytes; output: objects
    super({ readableObjectMode: true });
    this.decoder = new StringDecoder('utf8'); // handles characters split across chunks
    this.leftover = '';
    this.headers = null;
  }

  _transform(chunk, _encoding, callback) {
    const text = this.leftover + this.decoder.write(chunk);
    const lines = text.split(/\r?\n/);
    this.leftover = lines.pop(); // the last piece may be an incomplete line
    for (const line of lines) this.handleLine(line);
    callback(); // ready for the next chunk
  }

  _flush(callback) {
    // called once, after the last chunk: handle what's left
    const rest = this.leftover + this.decoder.end();
    if (rest) this.handleLine(rest);
    callback();
  }

  handleLine(line) {
    if (!line.trim()) return;
    const cells = line.split(','); // simple: no quoted commas. Use csv-parse for real files.
    if (!this.headers) {
      this.headers = cells;
      return;
    }
    const row = Object.fromEntries(this.headers.map((h, i) => [h, cells[i]]));
    this.push(row);
  }
}

// Usage: stream a big CSV, keep only rows with amount > 1000, write JSON lines
const fs = require('fs');
const { pipeline } = require('stream/promises');

async function main() {
  await pipeline(
    fs.createReadStream('payments.csv'),
    new CsvParser(),
    async function* (rows) {
      // an async generator works as a transform step in pipeline()
      for await (const row of rows) {
        if (Number(row.amount) > 1000) yield JSON.stringify(row) + '\n';
      }
    },
    fs.createWriteStream('big-payments.jsonl')
  );
}
main().catch(console.error);
```
Points to say out loud:
- `_transform` must call `callback()` exactly once per chunk, or pass an error: `callback(err)`.
- `_flush` handles the last line, which has no newline after it.
- `StringDecoder` stops a multi-byte character (an emoji, an accented letter) from being cut in half between chunks. Calling `chunk.toString()` on each chunk can produce `�` characters.
- Async generators inside `pipeline` are the modern, readable way to write simple transforms.
- Backpressure still works: when the writer is slow, the generator isn't pulled, the parser's buffer fills, and reading from the file pauses.

### Streaming an upload to S3 without saving it to disk
The client uploads a big file. You stream it from the request straight to S3, so the server never holds the whole file in memory or on disk.

```js
const express = require('express');
const busboy = require('busboy');
const { S3Client } = require('@aws-sdk/client-s3');
const { Upload } = require('@aws-sdk/lib-storage');

const s3 = new S3Client({ region: 'us-east-1' });
const app = express();

app.post('/upload', (req, res, next) => {
  const bb = busboy({ headers: req.headers, limits: { fileSize: 10 * 1024 ** 3, files: 1 } });

  bb.on('file', async (_field, fileStream, info) => {
    try {
      const upload = new Upload({
        client: s3,
        params: {
          Bucket: 'my-bucket',
          Key: `uploads/${Date.now()}-${info.filename}`,
          Body: fileStream,          // the request stream itself
          ContentType: info.mimeType
        },
        partSize: 10 * 1024 * 1024,  // 10 MB multipart pieces
        queueSize: 4                 // at most 4 parts uploading at once => about 40 MB of memory
      });
      upload.on('httpUploadProgress', p => console.log('uploaded', p.loaded));
      const result = await upload.done();
      res.status(201).json({ key: result.Key });
    } catch (err) {
      next(err);
    }
  });

  bb.on('error', next);
  req.pipe(bb); // busboy parses multipart/form-data as it arrives
});
```
- `Upload` uses S3 **multipart upload**: it fills one part at a time and uploads parts in parallel. Backpressure works end to end: if S3 is slow, it stops reading the stream, which stops reading the socket, and TCP slows down the client.
- In real code, sanitise `info.filename` (or don't use it in the key at all) so nobody can write odd keys.
- **The even better design** for big files: the server only creates a **presigned URL** (or presigned multipart URLs), and the browser uploads **directly to S3**. The file never passes through your servers at all. Mention it in system-design rounds.

### Other stream tools worth knowing
- `Readable.from(iterable)`: turns an array or generator into a stream.
- `for await (const chunk of readable)`: the easiest way to consume a stream, and it respects backpressure.
- `finished(stream)` (from `stream/promises`): resolves when a stream is done, rejects if it failed.
- `readable.destroy(err)`: stops a stream and frees its resources.
- HTTP: `res` is a writable, so `pipeline(fs.createReadStream(file), res)` serves a big file with flat memory.

### Tricky questions

**Q1. What does `write()` returning `false` mean? Is the data lost?**
No. The chunk **was accepted** and buffered. `false` is a request to stop writing until `'drain'`. If you ignore it, nothing is lost, but memory keeps growing.

**Q2. Why prefer `pipeline` over `pipe`?**
`pipe` doesn't forward errors or clean up. If one stream fails, the others stay open (leaked file descriptors, sockets that hang). `pipeline` destroys every stream on error and gives you one place to handle it.

**Q3. You process uploaded CSVs with `stream.on('data', async row => { await db.insert(row) })`. Memory explodes on big files. Why?**
`'data'` handlers don't wait for your `async` function. The stream keeps emitting as fast as it can read, starting thousands of inserts at once. Use `for await (const row of stream)` (which waits for each iteration), or a Transform that only calls `callback()` after the insert finishes, and insert in batches.

**Q4. What's the difference between `'finish'` and `'close'` on a writable file stream?**
`'finish'` fires once `end()` was called and all data was flushed to the underlying system. `'close'` fires after the file descriptor itself is closed. `pipeline` waits for the streams to be fully done for you.

**Q5. What is object mode?**
A stream whose chunks are any JS values instead of Buffers or strings. `highWaterMark` then counts **objects** (default 16), not bytes. Database cursors and parsers that output rows use it.

**Q6. Duplex vs Transform?**
In a Duplex the two sides are independent (a socket: what you read is not derived from what you wrote). In a Transform, the output is computed from the input (gzip). Every Transform is a Duplex, not the other way round.

**Q7. How do you stream a large database result as JSON to an HTTP client?**
Read from a cursor or stream (`pg-query-stream`, Mongo's `find().stream()`, `mssql` with `stream: true`), turn each row into JSON in a Transform, and `pipeline` it to `res`. Either write `[`, the rows joined by commas, and `]`, or use NDJSON (one object per line), which is simpler. Memory stays flat, and the client starts getting data at once.

**Q8. Why not just `readFile` a 5 GB file if the server has 16 GB of RAM?**
- `fs.readFile` refuses files over 2 GB (`ERR_FS_FILE_TOO_LARGE`), and a single `Buffer` has a size limit anyway.
- Even if it worked, a few concurrent requests would use all the memory.
- Nothing can start until the last byte arrives.
- Streams avoid all three problems.

---

## 7. Buffers and `EventEmitter`

### Buffers
A `Buffer` is a **fixed-size chunk of raw bytes**. JavaScript strings are text (UTF-16), but files, sockets and crypto deal in bytes, so Node needs a byte type. `Buffer` is a subclass of `Uint8Array`. Its memory is allocated **outside the V8 heap** (it shows up as "external" or "arrayBuffers" in `process.memoryUsage()`), so big buffers don't count against `--max-old-space-size` in the same way.

```js
const a = Buffer.from('héllo', 'utf8');  // from a string
console.log(a);            // <Buffer 68 c3 a9 6c 6c 6f>  (é takes 2 bytes)
console.log(a.length);     // 6 (bytes), while 'héllo'.length is 5 (characters)
console.log(a.toString('base64')); // aMOpbGxv
console.log(a.toString('hex'));    // 68c3a96c6c6f

const b = Buffer.alloc(10);        // 10 zero-filled bytes: safe
const c = Buffer.allocUnsafe(10);  // 10 bytes NOT cleared: faster, may hold old memory contents
const d = Buffer.concat([a, b]);   // join buffers (copies)
```

| | `Buffer.alloc(n)` | `Buffer.allocUnsafe(n)` |
|---|---|---|
| Contents | All zeros | Whatever was in that memory before |
| Speed | Slower (has to clear the memory) | Faster |
| Risk | None | Can **leak old data** (passwords, other users' data) if you send it before filling it completely |

**`subarray`/`slice` share memory:**
```js
const buf = Buffer.from('abcdef');
const part = buf.subarray(0, 3); // a VIEW, not a copy (buf.slice does the same, and is deprecated)
part[0] = 0x7a;                  // 'z'
console.log(buf.toString());     // 'zbcdef': the original changed too
```
And a memory trap: holding a tiny `subarray` of a huge buffer keeps the **whole** huge buffer in memory. Copy it (`Buffer.from(part)`) if you keep it for long.

**Encodings:** `utf8` (default), `utf16le`, `latin1`, `base64`, `base64url`, `hex`, `ascii`.

**Multi-byte characters across chunks:** when text arrives in chunks, one character can be split between two chunks. `chunk.toString()` on each piece then gives `�`. Use `StringDecoder` or `readable.setEncoding('utf8')`, which keep the incomplete bytes until the rest arrives (see the CSV parser in section 6).

### EventEmitter
The base class behind most of Node: streams, HTTP servers, sockets and `process` are all event emitters.

```js
const EventEmitter = require('events');

class Order extends EventEmitter {}
const order = new Order();

order.on('paid', (id, amount) => console.log('email receipt', id, amount));
order.once('paid', id => console.log('first payment only', id));
order.prependListener('paid', () => console.log('runs first'));

order.emit('paid', 42, 99.5);
// runs first
// email receipt 42 99.5
// first payment only 42

order.emit('paid', 43, 10);
// runs first
// email receipt 43 10        ('once' listener is gone)

order.off('paid', handler);   // remove one listener (needs the same function reference)
order.removeAllListeners('paid');
```

Key facts:
1. **`emit` is synchronous.** It calls every listener, in the order they were added, **before** `emit` returns. Nothing about it is asynchronous. If a listener does heavy work, `emit` blocks.
2. **The `'error'` event is special.** If you `emit('error', err)` and **no** `'error'` listener exists, Node **throws** the error, which usually crashes the process. Always attach an `'error'` handler to streams, sockets and your own emitters.
3. **Listener leak warning:** adding more than **10** listeners for the same event prints `MaxListenersExceededWarning: Possible EventEmitter memory leak detected`. It's a warning, not an error, and is usually a real leak: someone adds a listener on every request and never removes it. Raise the limit with `setMaxListeners(n)` only when you truly need more.
4. **Await one event:** `const [value] = await once(emitter, 'ready');` (from `events`). It rejects if `'error'` fires first.
5. **Async iteration:** `for await (const [msg] of on(emitter, 'message')) { ... }`.
6. **Async listeners:** `emitter.on('x', async () => { throw new Error() })` produces an **unhandled rejection**, because `emit` ignores the returned promise. `new EventEmitter({ captureRejections: true })` sends such rejections to the `'error'` event instead.

### In plain words
An EventEmitter is a **noticeboard with a bell**. Listeners write their names under a topic ("tell me when *paid* happens"). When someone rings the bell for *paid*, everyone on that list is told, one after another, right then. If the bell is "error" and nobody signed up for it, the building's fire alarm goes off (the process crashes).

### Tricky questions

**Q1. What prints?**
```js
const e = new EventEmitter();
e.on('x', () => console.log('listener'));
console.log('before');
e.emit('x');
console.log('after');
```
**`before`, `listener`, `after`.** `emit` calls listeners synchronously.

**Q2. What happens with `emitter.emit('error', new Error('boom'))` and no listener?**
The error is **thrown** at the `emit` call. If nothing catches it, it becomes an `uncaughtException` and the process crashes.

**Q3. Why does `'héllo'.length` differ from `Buffer.byteLength('héllo')`?**
`.length` counts UTF-16 code units (5). `Buffer.byteLength` counts UTF-8 bytes (6, since `é` is 2 bytes). Use the byte length for things like `Content-Length` headers.

**Q4. Why is `Buffer.allocUnsafe` a security risk?**
It reuses memory without clearing it, so it may contain earlier data from the process (tokens, other users' responses). If the code sends the buffer before overwriting every byte, that data leaks. Use `alloc` unless you fill the buffer completely right away.

**Q5. You see `MaxListenersExceededWarning` in production logs. What do you do?**
Find out who adds listeners repeatedly (the warning includes the event name; run with `--trace-warnings` for the stack). Typical cause: `socket.on('close', ...)` or `process.on(...)` inside a request handler. Use `once`, remove listeners when done, or attach them once at start-up.

---

## 8. Express: middleware order, error handling, async errors, router structure

### What middleware is
A function `(req, res, next)` that sits in the request pipeline. Each one can:
- read or change `req` and `res` (parse the body, add `req.user`)
- **end the request** by sending a response (`res.json(...)`)
- **pass control on** with `next()`
- **report an error** with `next(err)`, which skips straight to the error-handling middleware

Express runs middleware and routes **in the order you register them**, top to bottom. That order is the whole point of most Express interview questions.

### In plain words
Middleware is an **airport security line**. Each desk checks one thing: ID (auth), luggage size (body limit), boarding pass (route match). Each desk either waves you through to the next one (`next()`), sends you home (`res.status(401).send()`), or sends you to the **problems office** (`next(err)` → error handler), skipping every desk in between. The order of the desks matters: checking boarding passes before ID means people without ID reach the gate.

### A typical, correct order
```js
const express = require('express');
const helmet = require('helmet');
const cors = require('cors');
const pinoHttp = require('pino-http');

const app = express();

// 1. Things every request needs, cheapest first
app.disable('x-powered-by');
app.set('trust proxy', 1);                 // behind one load balancer: req.ip is the client's IP
app.use(helmet());                         // security headers
app.use(cors({ origin: ['https://app.example.com'], credentials: true }));
app.use(pinoHttp());                       // request logging (adds req.log)
app.use(express.json({ limit: '1mb' }));   // parse JSON bodies, with a size limit

// 2. Public routes (no auth needed)
app.get('/health', (req, res) => res.send('ok'));
app.use('/api/auth', authRouter);

// 3. Auth for everything after this line
app.use('/api', requireAuth);

// 4. Protected routes
app.use('/api/users', usersRouter);
app.use('/api/orders', ordersRouter);

// 5. 404: no route matched
app.use((req, res) => res.status(404).json({ error: 'Not found' }));

// 6. Error handler LAST, with exactly 4 arguments
app.use(errorHandler);
```

Rules to say:
- A middleware registered **after** a route doesn't run for that route if the route sends a response.
- The **error handler must have 4 parameters** `(err, req, res, next)`. Express tells error handlers apart from normal middleware by `fn.length === 4`. Leave one out and it's treated as normal middleware and never gets errors.
- The **404 handler** goes after all routes, and the error handler after that.
- Calling `next()` **after** sending a response causes "Cannot set headers after they are sent to the client" if a later handler also responds.

### Async errors: the classic trap (Express 4)
```js
// Express 4: an error thrown inside an async handler is NOT caught
app.get('/users/:id', async (req, res) => {
  const user = await db.findUser(req.params.id); // rejects
  res.json(user);
});
// Express 4 calls the handler and ignores the returned promise. The rejection is unhandled:
// the request hangs until it times out, and on Node 15+ the process may crash.
```

**Fix 1: an async wrapper** (Express 4)
```js
const asyncHandler = fn => (req, res, next) =>
  Promise.resolve(fn(req, res, next)).catch(next); // forward any rejection to the error handler

app.get('/users/:id', asyncHandler(async (req, res) => {
  const user = await usersService.get(req.params.id);
  res.json(user);
}));
```
`express-async-errors` patches Express to do the same everywhere.

**Fix 2: Express 5** (stable since late 2024): if a handler or middleware returns a **rejected promise**, Express calls `next(err)` for you. No wrapper needed. Express 5 also changes path syntax (for example `/*splat` instead of `*`) and removes some old APIs, which is worth mentioning if asked about upgrading.

### A central error handler with custom error classes
```js
// errors.js
class AppError extends Error {
  constructor(message, status = 500, code = 'INTERNAL') {
    super(message);
    this.status = status;
    this.code = code;
    this.expose = status < 500; // only show messages for client errors
  }
}
class NotFoundError extends AppError {
  constructor(what = 'Resource') { super(`${what} not found`, 404, 'NOT_FOUND'); }
}
class ValidationError extends AppError {
  constructor(details) { super('Invalid input', 400, 'VALIDATION'); this.details = details; }
}
module.exports = { AppError, NotFoundError, ValidationError };

// errorHandler.js
function errorHandler(err, req, res, next) {
  if (res.headersSent) return next(err); // response already started: let Express close the connection

  const status = err.status || 500;
  if (status >= 500) req.log.error({ err }, 'unhandled error'); // full details in the logs only
  else req.log.warn({ err: err.message, code: err.code }, 'client error');

  res.status(status).json({
    error: {
      code: err.code || 'INTERNAL',
      message: err.expose ? err.message : 'Something went wrong', // never leak stack traces or SQL
      details: err.details,
      requestId: req.id
    }
  });
}
module.exports = errorHandler;
```

### Router structure for a real app
```
src/
  app.js                 // builds the express app: middleware, routers, error handler
  server.js              // starts listening, graceful shutdown (section 11)
  config/index.js        // reads and validates env vars once (section 16)
  routes/
    users.routes.js      // URL + middleware -> controller
  controllers/
    users.controller.js  // HTTP only: read req, call service, send res
  services/
    users.service.js     // business rules, no req/res, easy to unit test
  repositories/
    users.repo.js        // database queries only
  middleware/
    auth.js, validate.js, rateLimit.js, errorHandler.js
  errors/
  utils/
```
```js
// routes/users.routes.js
const router = require('express').Router();
const ctrl = require('../controllers/users.controller');
const { requireRole } = require('../middleware/auth');
const validate = require('../middleware/validate');
const { createUserSchema } = require('../schemas/users');

router.get('/', ctrl.list);
router.get('/:id', ctrl.get);
router.post('/', requireRole('admin'), validate(createUserSchema), ctrl.create);
module.exports = router;

// controllers/users.controller.js
const service = require('../services/users.service');
exports.get = async (req, res) => {
  res.json(await service.getById(req.params.id)); // service throws NotFoundError if missing
};
```
Why the layers: controllers stay thin, services hold logic you can test without HTTP, and repositories can change (SQL to Mongo) without touching the rest. Separating `app.js` from `server.js` lets tests (with `supertest`) use the app without opening a port.

### Validation middleware with zod
```js
const validate = schema => (req, res, next) => {
  const result = schema.safeParse(req.body);
  if (!result.success) return next(new ValidationError(result.error.flatten()));
  req.body = result.data; // the parsed, typed, stripped data
  next();
};
```

### Tricky questions

**Q1. Your error handler never runs. Why?**
Usual causes: it has 3 parameters instead of 4; it's registered **before** the routes; the error was thrown in an async handler in Express 4 without a wrapper; or the error happened in a callback (`setTimeout`, an event) outside Express's call chain, so it has to be passed to `next(err)` by hand.

**Q2. What does `next('route')` do?**
It skips the remaining handlers **of the current route** and goes to the next matching route. `next('router')` leaves the current router entirely. Rarely used, but it shows you know the internals.

**Q3. "Cannot set headers after they are sent to the client". What causes it?**
Two responses for one request: for example `res.json()` followed by `next()` into another handler that also responds, or a missing `return` before `res.status(400).send()` inside an `if`. Always `return res...` when you respond early.

**Q4. Where does `app.use(express.json())` need to be relative to routes?**
Before them. Routes registered earlier don't get a parsed body, and `req.body` is `undefined`.

**Q5. `app.use('/api', fn)` vs `app.get('/api', fn)`?**
`app.use` matches the path **and everything under it** (`/api/users`), for every HTTP method, and strips the prefix from `req.url` inside it. `app.get` matches only GET requests to exactly `/api`.

**Q6. Why put `requireAuth` with `app.use('/api', requireAuth)` instead of adding it to every route?**
Secure by default: any new route added after that line is protected automatically. Adding auth route by route means someone eventually forgets it. Public routes are registered before that line on purpose.

**Q7. Why is `trust proxy` important behind a load balancer?**
Without it, `req.ip` is the load balancer's IP, so rate limiting by IP puts every user in one bucket and logs show the wrong IP. With `trust proxy` set to the number of proxies, Express reads `X-Forwarded-For` correctly. Setting it to `true` (trust everything) lets clients fake their IP with that header.

---

# ADVANCED

## 9. `worker_threads` vs `cluster` vs `child_process`

### The three options

| | `worker_threads` | `cluster` | `child_process` |
|---|---|---|---|
| What you get | **Threads** in the same process | Several **copies of your server process** | A **separate program** (any language) |
| Memory | Separate V8 heap per worker, but can **share memory** (`SharedArrayBuffer`) and transfer `ArrayBuffer`s without copying | Fully separate processes | Fully separate |
| Communication | `postMessage` (structured clone), `MessageChannel`, shared memory with `Atomics` | IPC messages to the primary process | stdin/stdout/stderr pipes, or IPC with `fork()` |
| Start-up cost | Low (a few ms, around 10 MB) | High (a whole Node process) | High |
| Crash isolation | A crashing worker emits `'error'`; the main thread survives. Running out of memory in one can still affect the process | Full: one process dies, others keep serving | Full |
| Best for | **CPU-heavy JS** inside one service: image work, parsing, hashing, report building | **Using every CPU core for an HTTP server** | **Running other programs**: ffmpeg, ImageMagick, Python scripts, git |

### In plain words
- **Worker threads:** hiring **extra cooks in the same kitchen**. They share the building and can pass dishes across the counter quickly, each cooks independently, and the head waiter keeps serving customers.
- **Cluster:** opening **several identical restaurants** behind one front door, where a host sends each new customer to one of them. If one restaurant burns down, the others keep serving.
- **Child process:** **calling a specialist outside company** (a plumber, a different program entirely) and waiting for the result.

### worker_threads: a CPU job without blocking the server
```js
// hash-worker.js
const { parentPort } = require('worker_threads');
const crypto = require('crypto');

parentPort.on('message', ({ id, data }) => {
  let h = data;
  for (let i = 0; i < 1_000_000; i++) h = crypto.createHash('sha256').update(h).digest('hex');
  parentPort.postMessage({ id, result: h });
});

// main.js, the raw way: one long-lived worker, matching replies to requests by id
const { Worker } = require('worker_threads');
const worker = new Worker('./hash-worker.js');
const pending = new Map();
let nextId = 0;
worker.on('message', ({ id, result }) => { pending.get(id)(result); pending.delete(id); });
worker.on('error', err => console.error('worker crashed', err)); // without this, the error is thrown in the main thread
const hashInWorker = data =>
  new Promise(resolve => { const id = nextId++; pending.set(id, resolve); worker.postMessage({ id, data }); });

// In practice: a reusable pool through piscina
const Piscina = require('piscina');
const path = require('path');
const pool = new Piscina({ filename: path.resolve(__dirname, 'heavy-task.js') }); // default size: based on CPU count

app.get('/report', async (req, res) => {
  const result = await pool.run({ month: req.query.month }); // runs in a worker; the main thread stays free
  res.json(result);
});

// heavy-task.js (piscina style: export a function)
module.exports = ({ month }) => buildBigReport(month);
```
Notes:
- **Don't create a new `Worker` per request.** Start-up costs time and memory. Use a pool (piscina, or your own).
- Data sent with `postMessage` is **copied** (structured clone). For large binary data, **transfer** it: `postMessage(buf, [buf.buffer])` moves the memory without copying, and the sender can't use it any more.
- `SharedArrayBuffer` plus `Atomics` gives true shared memory, which is rarely needed in web apps.
- Workers are for **CPU** work. For I/O work they add nothing, since the event loop already does I/O concurrently.

### cluster: one process per core
```js
const cluster = require('cluster');
const os = require('os');

if (cluster.isPrimary) {
  const n = os.availableParallelism(); // Node 18.14+; else os.cpus().length
  for (let i = 0; i < n; i++) cluster.fork();

  cluster.on('exit', (worker, code) => {
    console.log(`worker ${worker.process.pid} died (${code}), starting a new one`);
    cluster.fork(); // self-healing
  });
} else {
  require('./server'); // each worker runs the full HTTP server on the SAME port
}
```
- The **primary** process accepts connections and hands them to the workers **round-robin** (the default everywhere except Windows), or the OS distributes them.
- Workers **share nothing**. In-memory sessions, caches and rate-limit counters are per worker. That's why they belong in Redis.
- **PM2** does the same without code: `pm2 start server.js -i max`, plus restarts, zero-downtime reload (`pm2 reload`), and logs.

### How to use every CPU core: the 3 ways
1. **cluster / PM2** on a single VM.
2. **Containers scaled sideways** (the modern default): run **one Node process per container**, with about 1 CPU each, and let Kubernetes, ECS or Docker Swarm run N replicas behind a load balancer. The orchestrator handles restarts, health checks and scaling. Running `cluster` *inside* a Kubernetes pod is usually redundant.
3. **worker_threads** for CPU-heavy parts within one process.

### child_process: the four functions
| Function | Shell? | Output | Use it for |
|---|---|---|---|
| `spawn(cmd, args)` | No (by default) | **Streams** (stdout and stderr) | Long-running commands or big output: `ffmpeg` |
| `exec(cmdString)` | **Yes** | Buffered (default max 1 MB), given to a callback | Short commands with small output. **Dangerous with user input** (shell injection) |
| `execFile(file, args)` | No | Buffered | Safer `exec`: arguments are passed as an array, not parsed by a shell |
| `fork(modulePath)` | No | IPC channel (`process.send`/`'message'`) | Another **Node** script with a message channel |

```js
const { spawn, execFile } = require('child_process');

// spawn: stream big output
const ff = spawn('ffmpeg', ['-i', 'in.mp4', '-vf', 'scale=640:-1', 'out.mp4']);
ff.stderr.on('data', d => process.stdout.write(d)); // ffmpeg writes progress to stderr
ff.on('close', code => console.log('exit', code));

// DANGER: exec with user input
exec(`convert ${req.query.file} out.png`); // file = "x.png; rm -rf /" runs the second command!
// SAFE: no shell, arguments as an array
execFile('convert', [req.query.file, 'out.png'], (err) => { /* ... */ });
```

### Tricky questions

**Q1. You have an 8-core machine and a CPU-bound Node API. What do you do?**
Run 8 copies, each using one core: with cluster/PM2 on a single VM, or (preferably) as 8 container replicas behind a load balancer. If only a few endpoints are CPU-heavy, move just that work into a worker-thread pool, or onto a queue with separate workers, so ordinary requests stay fast.

**Q2. Do worker threads share variables with the main thread?**
No. Each worker has its own heap and globals. They share data only through messages (copied or transferred) or a `SharedArrayBuffer`.

**Q3. Users get logged out randomly after you switched to cluster mode. Why?**
Sessions were stored in memory. Each worker has its own memory, so a request served by a different worker doesn't find the session. Put sessions in Redis (or use stateless tokens). The same goes for in-memory caches and rate limits.

**Q4. Would worker threads speed up an API that mostly waits on the database?**
No. The waiting is already concurrent on the event loop. Workers only help with CPU-bound JS work.

**Q5. `exec` vs `execFile`?**
`exec` runs a string through a shell (`/bin/sh -c`), so shell characters such as `;`, `&&`, `|` and `$(...)` are interpreted. Passing user input to it allows command injection. `execFile` and `spawn` (without `shell: true`) run the program directly with an argument array, so input can't become a new command.

**Q6. A worker thread throws. What happens to the main thread?**
The `Worker` object emits `'error'`, and then `'exit'`. The main thread keeps running if you handle that event. Without an `'error'` listener, the error is thrown in the main thread.

---

## 10. Memory leaks: heap snapshots, `--inspect`, clinic.js

### How memory works in Node (short version)
- V8 stores your objects in the **heap**. The garbage collector (GC) frees objects that nothing can reach any more (**mark and sweep**: start from the roots, such as globals, the stack and active closures, mark everything reachable, and free the rest).
- The heap has a **young generation** (new objects, collected often and cheaply by a "scavenger") and an **old generation** (objects that survived a few collections, collected less often, with bigger pauses).
- **A leak in a garbage-collected language** means: objects you no longer need are **still reachable** from something long-lived, so the GC isn't allowed to free them.
- The old-generation limit depends on the Node version and the memory available (often 2–4 GB on 64-bit). Change it with `--max-old-space-size=4096` (in MB). In containers, newer Node versions size the heap from the container's memory limit; set it explicitly to about 75% of the container limit to be safe.

### In plain words
The GC is a **cleaner who throws away anything nobody is holding on to**. A leak is when your code keeps holding things "just in case" (a cache that's never cleared, a listener that's never removed), so the cleaner can't throw them away and the room slowly fills up until the process dies.

### Common causes of leaks in Node
| Cause | Example | Fix |
|---|---|---|
| **Unbounded caches** | `const cache = {}; cache[req.url] = data;` with no limit | Use an LRU with a maximum size and TTL (`lru-cache`), or Redis |
| **Global arrays or maps that only grow** | Pushing every request into `const requests = []` for "debugging" | Don't. Or cap the size |
| **Event listeners added per request** | `process.on('exit', ...)` or `emitter.on(...)` inside a handler, never removed | Add them once, use `once`, or remove them |
| **Timers never cleared** | `setInterval` per connection, with no `clearInterval` on close | Clear them in the cleanup path |
| **Closures holding big objects** | A callback stored for later that captures a huge `req` or buffer | Capture only what you need |
| **Promises that never settle** | Each request awaits something that never resolves; everything they reference stays | Use timeouts (`AbortSignal.timeout(ms)`) |
| **Small slices of big buffers** | Keeping a `subarray` of a large buffer | `Buffer.from(slice)` to copy |
| **Per-user maps with no cleanup** | WebSocket connections stored in a `Map` and not deleted on disconnect | Delete on `'close'` |

### How to find a leak, step by step
1. **Confirm it's a leak:** memory (RSS and `heapUsed`) keeps growing under steady load and never comes back down after the GC runs, ending in `FATAL ERROR: ... JavaScript heap out of memory` or the container being killed (OOMKilled). A sawtooth pattern that returns to the same base level is normal.
2. **Reproduce it** locally or in staging with a load tool (`autocannon`, `k6`) hitting the suspect endpoints.
3. **Take heap snapshots** and **compare** them:
   - Start with `node --inspect server.js` and open `chrome://inspect` → Memory → Heap snapshot.
   - Take snapshot 1, send load for a while, take snapshot 2, send more load, take snapshot 3.
   - Use the **Comparison** view between snapshots: look for object types whose **count keeps going up** (for example 50,000 new `Socket` objects or closures from `routes/report.js`).
   - Open one of them and read the **Retainers** panel: the chain of references that keeps it alive, all the way up to a root (for example `global → cache → Map → entry`). That chain tells you which code to fix.
   - In production, without attaching a debugger: `node --heapsnapshot-signal=SIGUSR2 server.js`, then `kill -USR2 <pid>` writes a snapshot to disk. Or call `v8.writeHeapSnapshot()`. Taking a snapshot **pauses the process** and needs about as much extra memory as the heap, so take the instance out of the load balancer first.
4. **Other tools:**
   - **clinic.js:** `clinic doctor -- node server.js` checks for common problems (event loop delay, memory growth, I/O issues) and suggests which tool to use next. `clinic heapprofiler` shows which functions allocate the memory that stays.
   - `process.memoryUsage()` logged or exported as metrics (`rss`, `heapTotal`, `heapUsed`, `external`, `arrayBuffers`).
   - `--trace-gc` prints every garbage collection, which shows the old generation growing.
   - The Allocation instrumentation on timeline in DevTools shows which allocations survive.

### Tricky questions

**Q1. `heapUsed` is stable, but the container's RSS keeps growing until it's killed. Where's the leak?**
Outside the JS heap: Buffers (`external`/`arrayBuffers`), native add-ons, too many open sockets, or memory fragmentation in native code. Check `process.memoryUsage().external` and `arrayBuffers`, and native modules (image libraries, database drivers).

**Q2. Is `const cache = new Map()` at module level a leak?**
Only if it grows without limit. A module-level `Map` lives as long as the process, so anything in it is never collected. Give it a maximum size and TTL, or use `WeakMap` when the keys are objects whose lifetime should decide the entry's.

**Q3. Will `WeakMap` fix a cache keyed by URL strings?**
No. `WeakMap` keys must be objects (or non-registered symbols); strings aren't allowed. For string keys you need an LRU with a size limit.

**Q4. Why does raising `--max-old-space-size` not fix a leak?**
It only delays the crash. A true leak grows until it hits any limit. It can also make GC pauses longer, because there's more heap to scan.

**Q5. Memory rises fast during a traffic spike, then falls slowly. Is that a leak?**
Probably not. V8 grows the heap under load and gives memory back gradually. A leak is memory that **never** returns to its base level once the load is gone.

---

## 11. Graceful shutdown, `unhandledRejection` and `uncaughtException`

### Why graceful shutdown matters
During every deploy, scale-down or node restart, the orchestrator stops your process. If the process just dies:
- requests in flight fail with 502s or reset connections
- jobs being processed are left half done
- database transactions are rolled back halfway through a business operation
- buffered logs and metrics are lost

A **graceful shutdown** means: stop taking new work, finish the work in progress (within a time limit), close resources cleanly, then exit.

### In plain words
A shop closing for the night: **lock the front door** (stop accepting new connections), **serve the customers already inside** (finish in-flight requests), **turn off the machines** (close the database and Redis), **go home** (exit). And if a customer is still dawdling 30 seconds later, you show them out anyway (force exit after a timeout).

### The signals
- **`SIGTERM`**: "please shut down". Sent by Kubernetes, Docker (`docker stop`), ECS, systemd and PM2. You can catch it.
- **`SIGINT`**: Ctrl+C in a terminal. You can catch it.
- **`SIGKILL`**: immediate kill. **Can't be caught.** Kubernetes sends it after `terminationGracePeriodSeconds` (default **30 s**) if the process is still alive. Docker sends it after 10 s by default.

### The code
```js
// server.js
const http = require('http');
const app = require('./app');
const db = require('./db');
const redis = require('./redis');
const { queueWorker } = require('./jobs');

const server = http.createServer(app);
server.keepAliveTimeout = 65_000; // longer than the load balancer's idle timeout (60 s on AWS ALB)
server.listen(process.env.PORT || 3000);

let shuttingDown = false;

// readiness probe: tells the load balancer to stop sending traffic while shutting down
app.get('/ready', (req, res) => res.status(shuttingDown ? 503 : 200).send());

async function shutdown(signal) {
  if (shuttingDown) return;
  shuttingDown = true;
  console.log(`${signal} received, shutting down`);

  // safety net: force exit if cleanup hangs (keep it under the orchestrator's grace period)
  const forceExit = setTimeout(() => {
    console.error('could not finish in time, forcing exit');
    process.exit(1);
  }, 25_000);
  forceExit.unref(); // this timer alone must not keep the process alive

  try {
    // 1. stop accepting new connections; the callback runs once existing ones are done
    const closed = new Promise(resolve => server.close(resolve));
    // keep-alive connections that are idle would hold server.close() open; close them now
    server.closeIdleConnections(); // Node 18.2+

    // 2. stop taking new jobs, let the current ones finish
    await queueWorker.close();

    // 3. wait for in-flight HTTP requests to finish
    await closed;

    // 4. close resources last, since requests in progress still need them
    await db.end();
    await redis.quit();

    console.log('clean shutdown');
    process.exit(0);
  } catch (err) {
    console.error('error during shutdown', err);
    process.exit(1);
  }
}

process.on('SIGTERM', () => shutdown('SIGTERM'));
process.on('SIGINT', () => shutdown('SIGINT'));
```

### The Kubernetes detail that trips people up
When a pod is deleted, Kubernetes sends `SIGTERM` **and at the same time** starts removing the pod from the Service's endpoints. Removal takes a moment to reach every node and load balancer, so a few new requests can still arrive **after** `SIGTERM`. Two common fixes:
- add a `preStop` hook that sleeps 5–10 seconds, so the pod stops receiving traffic before `SIGTERM` arrives, or
- in code, wait a few seconds after `SIGTERM` (failing readiness) before calling `server.close()`.

### The Docker PID 1 detail
- In a container, your process is often **PID 1**. Linux gives PID 1 no default signal handling, so if you don't handle `SIGTERM` yourself, nothing happens until `SIGKILL` 10 seconds later.
- `CMD npm start` makes **npm** PID 1, and it doesn't pass signals on reliably. `CMD ["node", "server.js"]` (exec form) is better.
- Shell form (`CMD node server.js`) runs it under `/bin/sh`, which doesn't forward signals.
- Use `docker run --init` (or `tini`) so a tiny init process handles signals and reaps zombie processes.

### `unhandledRejection` and `uncaughtException`
| | `uncaughtException` | `unhandledRejection` |
|---|---|---|
| When | A **synchronous** error (or one thrown in a callback) reaches the top with no `try/catch` | A **promise rejects** and no `.catch`/`try-await` handles it by the end of the microtask turn |
| Default behaviour | Prints the stack and **exits with code 1** | Since **Node 15**: the same as an uncaught exception, so it **crashes** (`--unhandled-rejections=throw` is the default). Before 15 it only printed a warning |

**What to do in these handlers:** log the error with full details, flush logs, try a graceful shutdown, and **exit**. Do **not** keep running.
```js
process.on('uncaughtException', (err, origin) => {
  logger.fatal({ err, origin }, 'uncaught exception');
  shutdown('uncaughtException'); // try to close cleanly, then exit(1)
});

process.on('unhandledRejection', (reason) => {
  logger.fatal({ reason }, 'unhandled rejection');
  shutdown('unhandledRejection');
});
```
**Why not keep running after an uncaught exception?** The error happened somewhere unexpected, so the process may be in a broken state: a lock not released, a transaction half done, a connection pool missing connections, a shared object half updated. The Node docs say plainly that it's not safe to resume. Crash, and let the orchestrator (Kubernetes, PM2) start a fresh process. That's why you always run **more than one instance**.

### Tricky questions

**Q1. Why does `server.close()` sometimes take forever?**
It waits for **all** connections to end, and HTTP keep-alive connections stay open while idle. Call `server.closeIdleConnections()` (and `server.closeAllConnections()` as a last resort at the timeout), or send `Connection: close` on responses once shutting down.

**Q2. What happens to an `async` function that throws inside a `setTimeout` callback with nobody awaiting it?**
The returned promise rejects with no handler, so `unhandledRejection` fires, and on Node 15+ the process crashes.

**Q3. Why `forceExit.unref()`?**
An active timer keeps the event loop (and the process) alive. `unref()` says "don't keep the process alive just for this timer". If cleanup finishes and nothing else is pending, the process can exit without waiting for the timeout.

**Q4. Should you catch `uncaughtException` and keep serving traffic to avoid downtime?**
No. The process state can't be trusted. Log, exit, and let the supervisor restart it. Avoid downtime with **several replicas** and a load balancer, not by keeping a broken process alive.

**Q5. Your pods return 502s during every deploy, even though you handle SIGTERM. Why?**
The load balancer still sends requests for a few seconds after SIGTERM (endpoint removal isn't instant), or the Node keep-alive timeout is shorter than the load balancer's idle timeout, so Node closes connections the load balancer still thinks are open. Fix: a `preStop` sleep, failing readiness first, and `keepAliveTimeout` above the load balancer's idle timeout.

---

## 12. Auth: JWT access and refresh tokens, sessions vs JWT, OAuth2/OIDC

### What a JWT is
A **JSON Web Token** is three base64url parts joined by dots: `header.payload.signature`.
```
header:    { "alg": "RS256", "typ": "JWT", "kid": "key-2026-01" }
payload:   { "sub": "user_123", "role": "admin", "iat": 1765000000, "exp": 1765000900,
             "iss": "https://auth.example.com", "aud": "orders-api" }
signature: RS256(base64url(header) + "." + base64url(payload), privateKey)
```
- The payload is **encoded, not encrypted**. Anyone can read it (paste one into jwt.io). **Never put secrets or personal data in it.**
- The **signature** proves the token was issued by someone with the key and hasn't been changed.
- **HS256:** one shared secret both signs and verifies. Every service that verifies tokens can also create them.
- **RS256/ES256:** the private key signs (only the auth server has it), the public key verifies. Services fetch public keys from a **JWKS** endpoint (`/.well-known/jwks.json`). Preferred with several services.
- Always verify: the signature, **`exp`**, `iss`, `aud`, and the **algorithm** (pin it, so `alg: none` or algorithm-switching attacks fail).

### Why two tokens: access and refresh
| | Access token | Refresh token |
|---|---|---|
| Lifetime | Short: **5–15 minutes** | Long: days or weeks |
| Sent with | Every API call (`Authorization: Bearer ...`) | **Only** to the refresh endpoint |
| Format | Usually a JWT (verified without a database lookup) | Usually an **opaque random string** stored (hashed) in the database, so it can be revoked |
| If stolen | Useful only until it expires | Dangerous, so it's rotated and revoked on reuse |

**The JWT revocation problem:** a JWT is valid until it expires, and the server doesn't look anything up. You can't "log someone out" of a JWT you've issued. Short access-token lifetimes limit the damage; refresh tokens stored in the database give you a place to revoke. For instant revocation you need a deny-list (in Redis, keyed by the token's `jti`), which brings back a lookup on every request.

### In plain words
The **access token** is a **day pass** for a theme park: any ride checks it quickly without phoning the office, but it expires tonight. The **refresh token** is your **membership card**, which you only show at the front office to get a new day pass. The office keeps a list of membership cards, so if one is stolen, it can cancel it. With **rotation**, every time you get a new day pass you also get a new membership card and the old card stops working. If anyone ever shows an old card, the office knows a card was copied and cancels the whole family of cards.

### Where to store tokens in the browser
| Place | XSS risk (malicious script on your page) | CSRF risk (another site makes the browser send requests) | Verdict |
|---|---|---|---|
| `localStorage` / `sessionStorage` | **Script can read and steal the token** | None (not sent automatically) | Avoid for long-lived tokens |
| JS memory (a variable) | Script on the page can still use it while the page is open, but it's gone on reload and harder to steal | None | **Good for the access token** |
| **`httpOnly; Secure; SameSite` cookie** | Script **can't read** it | Mitigated by `SameSite=Lax/Strict`, plus a CSRF token if needed | **Best for the refresh token** (and for session ids) |

**The usual recommendation:** keep the access token **in memory**, and the refresh token in an **`httpOnly`, `Secure`, `SameSite=Strict` cookie** scoped to the refresh path (`Path=/api/auth/refresh`). On page reload, the app calls `/refresh` to get a new access token. Even better for browser apps: the **BFF pattern**, where a backend-for-frontend holds the tokens on the server and the browser only has a session cookie.

### The full flow with rotation and reuse detection
```js
const jwt = require('jsonwebtoken');
const crypto = require('crypto');

const ACCESS_TTL = '10m';
const REFRESH_TTL_MS = 7 * 24 * 3600 * 1000;
const sha256 = s => crypto.createHash('sha256').update(s).digest('hex');

function signAccess(user) {
  return jwt.sign({ sub: user.id, role: user.role }, privateKey, {
    algorithm: 'RS256', expiresIn: ACCESS_TTL, issuer: 'auth.example.com', audience: 'api'
  });
}

async function issueRefresh(userId, familyId = crypto.randomUUID()) {
  const token = crypto.randomBytes(32).toString('base64url'); // opaque, unguessable
  await db.refreshTokens.insert({
    tokenHash: sha256(token),      // store only the hash, like a password
    userId, familyId,              // the "family" is every token from one login
    expiresAt: new Date(Date.now() + REFRESH_TTL_MS),
    usedAt: null, revoked: false
  });
  return token;
}

function setRefreshCookie(res, token) {
  res.cookie('rt', token, {
    httpOnly: true, secure: true, sameSite: 'strict',
    path: '/api/auth/refresh', maxAge: REFRESH_TTL_MS
  });
}

// POST /api/auth/login
async function login(req, res) {
  const user = await users.verifyPassword(req.body.email, req.body.password); // bcrypt/argon2 compare
  if (!user) return res.status(401).json({ error: 'Invalid credentials' });  // same message either way
  setRefreshCookie(res, await issueRefresh(user.id));
  res.json({ accessToken: signAccess(user) });
}

// POST /api/auth/refresh
async function refresh(req, res) {
  const token = req.cookies.rt;
  if (!token) return res.sendStatus(401);
  const row = await db.refreshTokens.findByHash(sha256(token));

  if (!row || row.revoked || row.expiresAt < new Date()) return res.sendStatus(401);

  if (row.usedAt) {
    // REUSE DETECTED: this token was already exchanged once, so someone copied it.
    // Kill the whole family: both the attacker and the real user must log in again.
    await db.refreshTokens.revokeFamily(row.familyId);
    return res.sendStatus(401);
  }

  // Rotation: mark this one used (atomically, so two parallel refreshes can't both win)
  const updated = await db.refreshTokens.markUsedIfUnused(row.id); // UPDATE ... WHERE usedAt IS NULL
  if (!updated) return res.sendStatus(401);

  const user = await users.get(row.userId);
  setRefreshCookie(res, await issueRefresh(user.id, row.familyId));
  res.json({ accessToken: signAccess(user) });
}

// POST /api/auth/logout
async function logout(req, res) {
  const row = req.cookies.rt && await db.refreshTokens.findByHash(sha256(req.cookies.rt));
  if (row) await db.refreshTokens.revokeFamily(row.familyId);
  res.clearCookie('rt', { path: '/api/auth/refresh' });
  res.sendStatus(204);
}

// middleware for every protected route
function requireAuth(req, res, next) {
  const [scheme, token] = (req.headers.authorization || '').split(' ');
  if (scheme !== 'Bearer' || !token) return res.sendStatus(401);
  try {
    req.user = jwt.verify(token, publicKey, {
      algorithms: ['RS256'], issuer: 'auth.example.com', audience: 'api' // pin the algorithm
    });
    next();
  } catch {
    res.sendStatus(401); // the client then calls /refresh and retries once
  }
}

const requireRole = role => (req, res, next) =>
  req.user?.role === role ? next() : res.sendStatus(403);
```
- **401 vs 403:** 401 means "we don't know who you are" (missing or invalid token). 403 means "we know who you are, and you're not allowed".
- **Real-world race:** two browser tabs refresh at the same moment with the same token. One wins, and the other looks like reuse and logs the user out. Fixes: a short grace period in which the just-used token still returns the new one, or make the front end refresh through a single shared promise (only one refresh at a time).

### Sessions vs JWT
| | Server sessions (session id in a cookie) | Stateless JWT |
|---|---|---|
| Where the state lives | Server (Redis or a database) | In the token itself |
| Each request | One lookup (session store) | Only a signature check |
| Logout and revocation | **Instant**: delete the session | Hard: wait for expiry or keep a deny-list |
| Scaling | Needs a shared store (Redis), which is easy | No shared store needed |
| Size per request | A small cookie | A bigger header (a few hundred bytes to several KB) |
| Best for | A traditional web app on one domain | APIs used by many services, mobile apps, third parties |

**An honest senior answer:** for a single web app, **sessions in Redis** are simpler and safer (instant logout, nothing sensitive in the browser). JWTs shine when **many services** need to verify identity without calling a central store, or when you use an identity provider. Many systems combine them: short JWTs for service-to-service calls, sessions or refresh tokens for the browser.

### OAuth2 and OIDC
- **OAuth 2.0** is about **authorisation**: letting an app access an API **on behalf of a user** without the user's password ("let this app read my Google Calendar"). It produces **access tokens**.
- **OpenID Connect (OIDC)** is a layer on top of OAuth2 for **authentication** (logging in). It adds an **ID token** (a JWT describing the user: `sub`, `email`, `name`), a `/userinfo` endpoint, and standard discovery (`/.well-known/openid-configuration`). "Sign in with Google" and Auth0 logins are OIDC.

**The flows to know:**
| Flow | For | Notes |
|---|---|---|
| **Authorization Code + PKCE** | Web apps, SPAs, mobile apps: anything with a user | **The default today.** PKCE protects the code exchange (the app sends a hash of a random secret first, and the secret itself when exchanging the code) |
| **Client Credentials** | Service to service, no user | The service authenticates with its own id and secret, or with a certificate |
| **Device Code** | TVs and command-line tools | The user approves on another device |
| Implicit, Password (ROPC) | Nothing | **Deprecated** in OAuth 2.1. Don't use |

**Authorization Code + PKCE, step by step:**
1. The app creates a random `code_verifier` and its SHA-256 hash, the `code_challenge`.
2. The app redirects the user to the identity provider's `/authorize` with `client_id`, `redirect_uri`, `scope=openid profile email`, `state` (against CSRF), and the `code_challenge`.
3. The user logs in at the identity provider (password, MFA). The app never sees the password.
4. The identity provider redirects back to `redirect_uri?code=...&state=...`.
5. The app (ideally its backend) sends the `code` plus the `code_verifier` to `/token`. The provider checks that the verifier hashes to the challenge from step 2.
6. It returns an **access token**, an **ID token** and, optionally, a **refresh token**.

### Tricky questions

**Q1. Is a JWT encrypted?**
No, it's **signed**. The payload is base64url, which anyone can decode. Encrypted tokens exist (JWE), but they're rare. Don't put secrets or personal data in a JWT.

**Q2. How do you log a user out "everywhere" when you use JWTs?**
Revoke all their refresh tokens (so no new access tokens), and either accept that current access tokens live until they expire (5–15 minutes), or check a per-user "tokens issued before X are invalid" timestamp, or a `jti` deny-list in Redis, on each request.

**Q3. Why store a hash of the refresh token instead of the token itself?**
The same reason as passwords: if the database leaks, the attacker can't use the hashes as tokens. A fast hash like SHA-256 is fine here, because the token is long and random (unlike a password).

**Q4. What's the `alg: none` attack?**
An attacker changes the header to `"alg": "none"`, removes the signature, and changes the payload. A library that trusts the header's algorithm accepts it. A related attack switches RS256 to HS256 and signs with the public key as the HMAC secret. Defence: always pass the allowed `algorithms` list when verifying.

**Q5. Is `SameSite=Strict` on the refresh cookie enough against CSRF?**
For the refresh endpoint, mostly yes: the browser won't send the cookie on requests started from other sites. `Lax` still sends it on top-level GET navigations, so state-changing endpoints should never be GETs. For extra safety on cookie-authenticated, state-changing endpoints, add a CSRF token or check the `Origin` header.

**Q6. OAuth vs OIDC in one sentence each?**
OAuth2: "this app may do X with your data" (an access token for an API). OIDC: "this is who the user is" (an ID token for the app).

**Q7. Should the access token's audience be checked?**
Yes. A token issued for service A should be rejected by service B. Otherwise a token leaked from one low-security service works against all of them.

---

## 13. Security: helmet, rate limiting, input validation, injection, CORS

### helmet
Sets HTTP security headers in one line: `app.use(helmet())`. The important ones:
| Header | Protects against |
|---|---|
| `Content-Security-Policy` | XSS: limits where scripts, styles and images may come from |
| `Strict-Transport-Security` | Downgrade to HTTP: the browser uses HTTPS only for this domain |
| `X-Content-Type-Options: nosniff` | The browser guessing a different content type (running an upload as a script) |
| `X-Frame-Options` / CSP `frame-ancestors` | Clickjacking: your page framed inside another site |
| `Referrer-Policy` | Leaking full URLs (with tokens or ids) to other sites |
| Removes `X-Powered-By` | Advertising "Express" to attackers |

### Rate limiting
**Why:** protects login from brute force, the API from scraping and abuse, and your servers and wallet from floods.

**The common algorithms** (more depth in the HLD file):
| Algorithm | Idea | Trade-off |
|---|---|---|
| Fixed window | Count requests per key per minute; reset each minute | Simple. Allows a double burst at the window edge (100 at 12:00:59, 100 at 12:01:00) |
| Sliding window log | Keep a timestamp for each request, count those in the last 60 s | Exact, but memory per request |
| Sliding window counter | Weighted mix of this window and the previous one | Good accuracy, little memory |
| **Token bucket** | A bucket holds up to N tokens, refilled at R per second; each request takes one | Allows short bursts, smooth average. The most common choice |
| Leaky bucket | Requests queue and leave at a fixed rate | Smooth output, adds waiting |

**With a library** (good for most apps):
```js
const { rateLimit } = require('express-rate-limit');
const { RedisStore } = require('rate-limit-redis');

app.use('/api/auth/login', rateLimit({
  windowMs: 15 * 60 * 1000,
  limit: 10,                                      // 10 attempts per 15 minutes per key
  keyGenerator: req => `${req.ip}:${req.body?.email ?? ''}`,
  standardHeaders: 'draft-7',                     // RateLimit-* headers
  legacyHeaders: false,
  store: new RedisStore({ sendCommand: (...args) => redis.sendCommand(args) }) // shared by every instance
}));
```

**Writing your own** (interviewers ask for this). A fixed window in Redis, shared by all instances:
```js
function rateLimiter({ limit, windowSec, keyFn = req => req.ip }) {
  return async (req, res, next) => {
    const window = Math.floor(Date.now() / 1000 / windowSec);
    const key = `rl:${keyFn(req)}:${window}`;
    try {
      const count = await redis.incr(key);                     // atomic, so instances don't race
      if (count === 1) await redis.expire(key, windowSec + 1); // first hit sets the expiry
      res.set('RateLimit-Limit', String(limit));
      res.set('RateLimit-Remaining', String(Math.max(0, limit - count)));
      if (count > limit) {
        res.set('Retry-After', String(windowSec - (Math.floor(Date.now() / 1000) % windowSec)));
        return res.status(429).json({ error: 'Too many requests' });
      }
      next();
    } catch (err) {
      next(); // "fail open": if Redis is down, don't take the whole API down with it
    }
  };
}

app.use('/api', rateLimiter({ limit: 100, windowSec: 60 }));
```

A **token bucket in memory** (one instance, for example inside a worker):
```js
class TokenBucket {
  constructor(capacity, refillPerSec) {
    this.capacity = capacity;
    this.refillPerSec = refillPerSec;
    this.buckets = new Map(); // key -> { tokens, last }
  }
  take(key) {
    const now = Date.now();
    const b = this.buckets.get(key) ?? { tokens: this.capacity, last: now };
    // add the tokens earned since the last request, up to capacity
    b.tokens = Math.min(this.capacity, b.tokens + ((now - b.last) / 1000) * this.refillPerSec);
    b.last = now;
    const allowed = b.tokens >= 1;
    if (allowed) b.tokens -= 1;
    this.buckets.set(key, b);
    return allowed;
  }
}
const bucket = new TokenBucket(20, 5); // bursts of 20, 5 per second on average
app.use((req, res, next) => (bucket.take(req.ip) ? next() : res.sendStatus(429)));
```
(In a real system, remove idle keys from the map, or it grows forever. In a cluster, do the token-bucket maths in a Redis Lua script so it's atomic across instances.)

**Points to mention:**
- In-memory limits are per process. With 4 instances, a "100 per minute" in-memory limit is really 400. Use Redis.
- Choose the key carefully: per IP (many users can share one office IP), per user id, per API key, or per IP and account for login.
- Usually there's also a limit at the edge (API gateway, Nginx, Cloudflare, AWS WAF), which is cheaper than doing it in Node.
- Return **429** with `Retry-After`.

### Input validation
- **Validate everything that comes in** (body, query, params, headers) at the edge, with a schema: zod, joi, ajv (JSON Schema), or class-validator.
- **Allow-list, don't deny-list:** define what's valid and reject everything else, including unknown fields (`z.object({...}).strict()`), which also stops **mass assignment** (`{ "role": "admin" }` sneaked into a profile update).
- Limit sizes: body size, string lengths, array lengths, numbers of files.
- Validation errors return 400 with a safe message.

```js
const { z } = require('zod');
const createOrder = z.object({
  productId: z.string().uuid(),
  quantity: z.number().int().min(1).max(100),
  note: z.string().max(500).optional()
}).strict();
```

### Injection
**SQL injection:**
```js
// VULNERABLE: user input becomes part of the SQL text
db.query(`SELECT * FROM users WHERE email = '${req.body.email}'`);
// email = "' OR '1'='1" returns every user; "'; DROP TABLE users; --" is worse

// SAFE: parameterised query. Input is sent separately and is never parsed as SQL
db.query('SELECT * FROM users WHERE email = $1', [req.body.email]);
```
ORMs (Prisma, Sequelize, TypeORM, Knex) parameterise for you, **except** in their raw-query functions when you build strings yourself. Things you **can't** parameterise (column names for `ORDER BY`, table names) must come from an allow-list.

**NoSQL injection (MongoDB):**
```js
// Login handler
const user = await User.findOne({ email: req.body.email, password: req.body.password });

// Attacker sends JSON: { "email": "admin@site.com", "password": { "$ne": null } }
// The query becomes "password is not null", which matches. Logged in as admin, no password.
```
Fixes:
- validate types (`z.string()` rejects the object)
- cast to string, `String(req.body.password)`
- Mongoose's `sanitizeFilter: true` (or `mongoose.set('sanitizeFilter', true)`), or `express-mongo-sanitize`, which strip `$` operators from user input
- never compare passwords in the query; fetch by email, then `bcrypt.compare`
- avoid `$where` and `$function` with user input (they run JavaScript)

**Other injection-type attacks in Node:**
- **Command injection:** `exec` with user input (section 9). Use `execFile`/`spawn` with argument arrays.
- **Path traversal:** `fs.readFile(path.join('uploads', req.query.name))` with `name=../../etc/passwd`. Fix: `path.resolve` the result and check that it still starts with the uploads folder, or map ids to files instead of using names.
- **Prototype pollution:** merging user JSON into objects with an unsafe deep-merge: `{"__proto__": {"isAdmin": true}}` can add `isAdmin` to **every** object. Fix: up-to-date libraries, schema validation, `Object.create(null)` for maps, or `Map`.
- **ReDoS** (section 5) and **SSRF** (the server fetching a user-supplied URL, which can reach internal addresses such as the cloud metadata service at `169.254.169.254`). Fix SSRF with an allow-list of hosts and by blocking private IP ranges.

### CORS
- **What it is:** a browser rule. By default a page on `https://app.com` can't **read** responses from `https://api.com` (a different origin) with `fetch`. The **server** opts in with `Access-Control-Allow-*` headers.
- **It doesn't protect your server.** `curl` and other servers ignore CORS. It protects **users**: another website can't read responses from your API using the user's cookies.
- **Preflight:** for "non-simple" requests (methods other than GET/POST/HEAD, a JSON `Content-Type`, custom headers like `Authorization`), the browser first sends `OPTIONS`, and the real request goes out only if the response allows it.
```js
const allowed = new Set(['https://app.example.com', 'https://admin.example.com']);
app.use(cors({
  origin: (origin, cb) => cb(null, !origin || allowed.has(origin)), // !origin: curl, server to server
  credentials: true,          // allow cookies; then the origin can NOT be '*'
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  maxAge: 600                 // browsers cache the preflight for 10 minutes
}));
```
- **Mistake to mention:** reflecting whatever `Origin` arrives together with `credentials: true`. That lets **any** site make authenticated requests and read the answers. Always use an allow-list.

### Other must-haves
- Keep dependencies up to date: `npm audit`, Dependabot or Renovate, Snyk. Pin versions with the lock file and review new packages (supply-chain attacks).
- Hash passwords with **bcrypt**, **argon2id** or **scrypt**, never with SHA-256 alone.
- HTTPS everywhere. Secrets not in code (section 16).
- Don't leak details in errors (the error handler in section 8).
- Run the container as a non-root user.

### Tricky questions

**Q1. Does CORS stop an attacker from calling your API?**
No. It's enforced by browsers only. An attacker with `curl` ignores it. Use authentication, authorisation and rate limits to protect the API.

**Q2. Why can't you use `Access-Control-Allow-Origin: *` with cookies?**
Browsers reject that combination. With `credentials: true`, the server must name the exact origin, so it can't accidentally share users' authenticated responses with every site.

**Q3. Your rate limiter allows 100 per minute, but logs show 400 per minute getting through. Why?**
The limiter keeps its counters in memory, and there are 4 instances (or cluster workers), each with its own counter. Move the counters to Redis. Also check `trust proxy`, or every request may appear to come from the load balancer's IP.

**Q4. Is an ORM enough to prevent SQL injection?**
Mostly, for normal queries. Not for raw queries built with string concatenation, and not for dynamic identifiers (sort columns, table names). Those need allow-lists.

**Q5. What's mass assignment?**
Passing the request body straight into a create or update (`User.update(req.body)`). An attacker adds fields they shouldn't control (`role`, `isVerified`, `balance`). Fix: pick allowed fields explicitly, or use a strict schema.

**Q6. What does `helmet` not do?**
Validation, authentication, rate limiting, or protecting against injection. It only sets response headers.

---
