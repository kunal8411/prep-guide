# React: Interview Answers (Basic to Advanced)

Each topic has an explanation, an **"In plain words"** version for the hard parts, code, and **tricky questions with answers** at the end. Examples use React 18/19 with function components and TypeScript where types help.

---

## Contents

**Basics**
1. JSX, the virtual DOM and reconciliation
2. Keys, and why the index as a key causes bugs
3. Props vs state, controlled vs uncontrolled inputs, lifting state up, composition vs inheritance

**Hooks**
4. `useState`: batching, functional updates, stale closures
5. `useEffect`: dependencies, cleanup, race conditions, StrictMode, "You might not need an effect"
6. `useRef`, `useContext`, `useReducer`, `useLayoutEffect` vs `useEffect`, `useId`
7. `useMemo` and `useCallback`: when they help and when they're overhead
8. Custom hooks (`useDebounce`, `useThrottle`, `useFetch`, `useLocalStorage`, `usePrevious`) and the rules of hooks

**Advanced**
9. Re-renders, `React.memo`, Context and splitting contexts
10. Code splitting (`lazy`, `Suspense`), error boundaries, portals
11. Fiber, concurrent rendering, `useTransition`, `useDeferredValue`, automatic batching
12. React 19: Actions, `useActionState`, `useOptimistic`, `use()`, ref as a prop, the React Compiler, Server Components
13. SSR vs SSG vs CSR, hydration (Next.js basics)
14. State management: Redux Toolkit vs Zustand vs Context vs React Query
15. Long lists (virtualization), forms (react-hook-form), accessibility, testing with React Testing Library
16. Micro-frontends and folder structure for large apps

**Machine coding**
17. Full working solutions: autocomplete, infinite scroll, pagination, data table, modal, tabs, accordion, star rating, OTP input, progress bar, file explorer, nested comments, Kanban board, multi-step form
18. Mixed bag of tricky questions ("how many renders?", "what logs?")
19. Quick-revision cheat sheet

**More topics (commonly asked, not in the guide's list)**
20. Class components and lifecycle methods (and how they map to hooks)
21. Reusable component patterns: HOCs, render props, compound components, controlled props
22. Events in React: synthetic events, delegation, passive listeners
23. Routing with React Router: nested routes, loaders, protected routes
24. Security and authentication: XSS, token storage, CSRF
25. Performance end to end: Web Vitals, bundles, tree shaking, memory leaks
26. Redux Toolkit in depth: slices, middleware, thunks, selectors, RTK Query
27. TypeScript with React, styling, StrictMode, `useSyncExternalStore`, WebSockets, i18n
28. Senior-level scenario questions (6+ years)
29. Module Federation in depth: how it works, step-by-step setup, shared versions, deployment, tricky questions

---

# BASICS

## 1. JSX, the virtual DOM and reconciliation

### JSX
JSX is syntax sugar. The compiler (Babel, TypeScript, SWC) turns it into function calls that build plain objects.

```tsx
const el = <button className="primary" onClick={save}>Save</button>;

// With the modern "automatic runtime" (React 17+), this compiles to:
import { jsx as _jsx } from 'react/jsx-runtime';
const el = _jsx('button', { className: 'primary', onClick: save, children: 'Save' });

// The result is just an object (a "React element"):
// { type: 'button', props: { className: 'primary', onClick: save, children: 'Save' }, key: null, ... }
```

Rules that follow from "JSX is a function call":
- You must return **one root** (use a Fragment `<>...</>` to avoid an extra div), because a function returns one value.
- `{ }` holds **expressions**, not statements. So no `if` inside JSX; use `&&`, the ternary, or compute before `return`.
- Attribute names are JS names: `className`, `htmlFor`, `onClick`, `style={{ fontSize: 12 }}` (an object).
- A lowercase tag (`<div>`) is a DOM element; a capitalised one (`<Card>`) is a component. `<card>` would render an unknown HTML tag.
- JSX escapes strings, so `{userInput}` can't inject HTML. Only `dangerouslySetInnerHTML` can.

### The virtual DOM
The "virtual DOM" is the tree of those element objects that your components return. React keeps the previous tree, builds a new one when state changes, compares them, and applies only the differences to the real DOM.

Why bother? Touching the real DOM is slow (layout, paint), and writing `el.innerHTML = ...` by hand for every change is error-prone. With React you describe **what** the UI should look like for a given state, and React works out **how** to change the page.

> **In plain words:** you hand React a new drawing of the screen every time something changes. React lays it over the old drawing, finds what's different, and only repaints those bits on the real wall.

Myth to avoid in interviews: "the virtual DOM is faster than the DOM". It isn't faster than precise hand-written DOM updates. It's a **good-enough default** that lets you write declarative code without thinking about updates.

### Reconciliation (the diffing algorithm)
Comparing two arbitrary trees perfectly is O(n³). React uses two assumptions to make it **O(n)**:

Since React 16, React replaced the old Stack Reconciler with the Fiber Reconciler.

The old Stack Reconciler walked through your component tree recursively using JavaScript's call stack. Once it started rendering a big tree, it couldn't stop until the entire tree was finished—freezing user inputs and causing lag. Fiber fixed this by breaking rendering into small, pausable units of work (called "fibers") arranged as a linked list instead of a rigid call stack.

React maintains two trees at the same time (a technique called Double Buffering):
1. current tree: Represents what is currently on the screen.
2. workInProgress (WIP) tree: A draft tree React builds in memory during an update.


When **beginWork** and **completeWork** finish building the draft tree, React simply flips a single root pointer (root.current = finishedWork) during the Commit phase. Instantly, the draft tree becomes the live tree, and the old tree with stale values is discarded (or recycled for the next render).

** How to Explain This in an Interview (60-Second Script)
**
Before React 16, React used a recursive Stack Reconciler that blocked the main thread until the entire tree finished rendering. React Fiber solved this by turning every component into a plain JavaScript object—a Fiber node—connected as a linked list using child, sibling, and return pointers. Because it's a linked list instead of a call stack, React can pause, resume, or abort work based on priority lanes.
Fiber works in two phases:
1. First is the Render Phase, which is asynchronous and interruptible. React builds a workInProgress tree in memory using double buffering. It walks down the tree with beginWork to diff components and create child fibers, and walks back up with completeWork to prepare DOM nodes in memory and collect side-effect flags (like updates or deletions).
2. Second is the Commit Phase, which is synchronous and fast. React takes all the collected flags, applies the DOM updates in one batch, and flips the current root pointer to point to the workInProgress tree—replacing the old UI cleanly without tearing.

##How React Prioritizes High vs. Low Priority Work

1. How React Distinguishes High vs. Low Priority

React automatically tags every update with a priority level ("Lane") based on how the update was triggered:
• High Priority (Automatic): Direct user actions that need instant visual feedback—like typing in an input box, clicking a button, or scrolling.
• Normal Priority (Automatic): Background events like API fetch responses or setTimeout callbacks.
• Low Priority (You Tell React): Heavy UI updates that you explicitly wrap in useTransition or useDeferredValue—like filtering or rendering a massive 5,000-row list.
(In short: You don't mark high priority—React does that automatically for user actions. You only mark low priority using useTransition so React knows it is safe to delay or pause that work.)


2. How React Handles Them (The 5ms Rule)

• High-priority tasks run immediately: When you click or type, React finishes and shows that update on the screen right away without stopping.
• Low-priority tasks run in 5ms chunks: React works on heavy useTransition tasks in tiny ~5-millisecond slices in memory. After every 5ms, React pauses and checks: "Did the user click or type anything?"
	• If Yes: React throws away the unfinished low-priority draft, immediately completes and displays the high-priority click or typing on the UI, and then restarts the low-priority work from scratch.
	• If No: React continues working on the next 5ms chunk until all the low-priority work is 100% done, and then shows it on the screen.



3. Why This Beats the Old Stack Reconciler

• Old Stack Reconciler: Used a rigid call stack where once a render started, it couldn't stop until the entire tree was finished—freezing user clicks and typing until the slow work ended.
• New Fiber Reconciler: Breaks work into small, pausable units so urgent user actions can cut in line, keeping the app fast and responsive at all times



To guarantee the UI always looks complete and consistent, React follows a strict rule: a render is "all or nothing."


1. **Different type means a different tree.** If an element changes type (`<div>` → `<span>`, or `<ProfileA>` → `<ProfileB>`), React throws away the old subtree (unmounts it, **losing its state**) and builds the new one from scratch.
2. **Keys identify children across renders.** In a list, React matches old and new children by `key`, so it can tell "this item moved" from "this item changed".

What React does at each node:
- **Same DOM type** (`<div className="a">` → `<div className="b">`): keep the DOM node, update only changed attributes, then recurse into the children.
- **Same component type**: keep the component instance and its state, call it again with new props, then diff what it returns.
- **Different type**: unmount the old (cleanup effects run, state is gone), mount the new.

```tsx
// State is lost when the wrapper type flips:
{isAdmin ? <div><Counter /></div> : <section><Counter /></section>}
// div -> section is a different type, so Counter unmounts and remounts with count 0.

// State is kept: same position, same type
{isAdmin ? <Counter label="admin" /> : <Counter label="user" />}
// Same component at the same spot, so React keeps its state (sometimes surprising!).
```

**State lives at a position in the tree, not in the component function.** React stores state against "the Counter at this spot under this parent". Same type at the same spot keeps the state. To force a fresh instance, change its `key`:

```tsx
<ProfileForm key={userId} userId={userId} />  // switching users resets the form completely
```

> **In plain words:** reconciliation is like comparing two versions of a seating chart. If the same person (type) sits in the same seat, React just updates their name tag (props). If a different person sits there, the old one leaves with all their belongings (state). Keys are name badges that let React notice "Ana didn't leave, she just moved three seats down".

### Render phase vs commit phase
- **Render phase:** React calls your components and diffs the result. It must be **pure** (no side effects), because React may call it more than once, pause it, or throw it away (concurrent rendering, StrictMode).
- **Commit phase:** React applies DOM changes, then runs `useLayoutEffect` (synchronously, before paint), then the browser paints, then `useEffect` runs.

"Rendering" in React means **calling your component**, not updating the DOM. A component can render and produce no DOM change at all.

### Tricky questions

**Q1. Is JSX required for React?**
No. `React.createElement('h1', null, 'Hi')` (or `jsx()`) works. JSX is just nicer to read.

**Q2. Why can't you write `if` inside JSX?**
JSX braces take an expression, because each prop and child becomes a function argument. `if` is a statement. Use `cond && <X/>`, `cond ? <A/> : <B/>`, or an early `return`.

**Q3. What renders here?**
```tsx
const count = 0;
return <div>{count && <p>You have messages</p>}</div>;
```
**A literal `0`.** `0 && x` evaluates to `0`, and React renders numbers. Use `count > 0 && ...` or `!!count && ...`. (`false`, `null`, `undefined` and `true` render nothing; `0` and `NaN` do render.)

**Q4. Does a re-render always update the DOM?**
No. Re-render means the component function ran. React only touches the DOM where the new output differs from the old.

**Q5. You render `<Child />` inside `{show ? <A><Child/></A> : <B><Child/></B>}`. Toggling `show` resets `Child`'s state. Why?**
`A` and `B` are different types, so the whole subtree under them is unmounted and remounted. Keep the same wrapper type, or lift `Child`'s state up.

**Q6. Why must components be pure?**
React may render a component twice (StrictMode in development), render it and throw the result away (an interrupted concurrent render), or render it in a different order. Side effects in render (API calls, mutating outer variables, setting state unconditionally) would then run an unpredictable number of times. Side effects belong in event handlers or effects.

**Q7. Defining a component inside another component: what goes wrong?**
```tsx
function Parent() {
  const Input = () => <input />;   // new function every render
  return <Input />;
}
```
Each render creates a **new component type** (a new function), so React sees a different type at the same spot, unmounts the old `<input>` and mounts a new one. The input loses focus and its value on every keystroke. Define components at module level.

---

## 2. Keys, and why the index as a key causes bugs

### What keys do
When React reconciles a list of children, it needs to know which old child corresponds to which new child. The `key` is that identity. With keys, React can:
- keep the DOM node and **state** of an item that moved
- insert or remove only the item that was added or deleted

Without keys (or with unstable keys), React matches children **by position**.

### Why `index` as key breaks
Index keys say "item 0 is whatever is at position 0". When you insert at the top, remove from the middle, sort or filter, the items shift positions but keep their keys. React then thinks each item **changed** rather than moved, and the **state or uncontrolled DOM value of item 0 is given to the new item 0**.

```tsx
function TodoList() {
  const [todos, setTodos] = useState([{ id: 'a', text: 'Buy milk' }, { id: 'b', text: 'Walk dog' }]);

  const addTop = () => setTodos([{ id: crypto.randomUUID(), text: 'New' }, ...todos]);

  return (
    <>
      <button onClick={addTop}>Add on top</button>
      {todos.map((t, i) => (
        <div key={i}>              {/* BUG */}
          {t.text} <input placeholder="note" />
        </div>
      ))}
    </>
  );
}
```
Type "urgent" in the note next to "Buy milk", then click **Add on top**. The text "urgent" now sits next to "New". The `<input>` with key `0` kept its DOM value, but key `0` now belongs to "New". With `key={t.id}` the note follows "Buy milk".

The same bug hits component state (`<TodoItem key={i} />` with its own `useState`), focus, animations, and checkboxes.

> **In plain words:** using the index as a key is like naming hotel guests by room number. When everyone shifts one room down, the luggage (state) stays in the room and ends up with the wrong guest.

### When is index OK?
All three are true: the list is **static** (never reordered, filtered, or inserted into in the middle), items have **no state** or uncontrolled inputs, and there is **no stable id**. Appending only at the end is also safe.

### Good keys
- A database id or other stable unique id from the data.
- `crypto.randomUUID()` assigned **once when the item is created** and stored with it.
- **Never** `key={Math.random()}` or `key={uuid()}` inside render: a new key every render makes React unmount and remount every item every time (slow, and state and focus are lost).

Keys only need to be unique **among siblings**, not globally. They aren't passed as props (`props.key` is `undefined`); pass `id` separately if the child needs it.

### Using `key` to reset state on purpose
```tsx
<Editor key={documentId} doc={doc} />
```
When `documentId` changes, React sees a different key, throws away the old `Editor` and mounts a fresh one. This is the clean way to "reset all state when a prop changes", instead of an effect that sets state.

### Tricky questions

**Q1. Do keys improve performance?**
Correct keys let React move DOM nodes instead of rebuilding them, which helps with reorders. But the main reason is **correctness** (state goes with the right item).

**Q2. What happens with duplicate keys?**
React warns. Two children with the same key confuse matching: one may be dropped or duplicated during updates, and state can jump between them.

**Q3. Can I read `props.key` inside the child?**
No, `key` (like `ref` before React 19) is consumed by React. Pass the value under another name.

**Q4. Is `key` only for lists?**
No. Any element can have a key. Changing it forces a remount, which is the standard way to reset a component.

**Q5. Fragments in a list need a key: how?**
`<>` can't take a key. Use `<React.Fragment key={item.id}>...</React.Fragment>` (or `<Fragment key=...>`).

**Q6. Why is `key={Math.random()}` worse than index?**
Index is wrong only when items move. A random key is wrong **every render**: every item remounts, effects re-run, inputs lose focus while you type.

---

## 3. Props vs state, controlled vs uncontrolled inputs, lifting state up, composition vs inheritance

### Props vs state

| | Props | State |
|---|---|---|
| Who owns it | The parent | The component itself |
| Can the component change it? | No (read-only) | Yes, through the setter |
| Changing it causes | The parent to re-render, which re-renders the child | This component (and its children) to re-render |
| Analogy | Function arguments | Variables the function remembers between calls |

Rules:
- **Never mutate props.** Data flows one way: down through props, up through callbacks.
- **Don't copy props into state** unless you deliberately want only the initial value (name it `initialX`). Otherwise the state goes stale when the prop changes.
- **Don't store what you can compute.** If `fullName` comes from `first` and `last`, compute it during render. Redundant state goes out of sync.

```tsx
// Bad: duplicated state that must be kept in sync
const [items, setItems] = useState<Item[]>([]);
const [count, setCount] = useState(0);   // always items.length... until someone forgets

// Good: derive it
const count = items.length;
```

### Controlled vs uncontrolled inputs
- **Controlled:** React state is the source of truth. `value` comes from state, `onChange` updates it.
- **Uncontrolled:** the DOM keeps the value. You read it with a ref or from `FormData` on submit. Use `defaultValue`, not `value`.

```tsx
// Controlled
function Controlled() {
  const [email, setEmail] = useState('');
  return <input value={email} onChange={e => setEmail(e.target.value.trim())} />;
}

// Uncontrolled
function Uncontrolled() {
  const ref = useRef<HTMLInputElement>(null);
  const submit = (e: React.FormEvent) => {
    e.preventDefault();
    console.log(ref.current!.value);
  };
  return <form onSubmit={submit}><input ref={ref} defaultValue="hi" /><button>Send</button></form>;
}
```

| Use controlled when | Use uncontrolled when |
|---|---|
| You validate or format while typing | You only need the value on submit |
| Other UI depends on the value (enable a button, filter a list) | Performance with very large forms (react-hook-form is uncontrolled under the hood) |
| You need to reset or set the value from code | `<input type="file">` (always uncontrolled: its value is read-only) |

Gotchas:
- `value` without `onChange` makes the field **read-only** (React warns).
- Switching from `value={undefined}` to `value="x"` gives the warning "a component is changing an uncontrolled input to be controlled". Initialise with `''`, never `undefined`.

### Lifting state up
When two siblings need the same data, move the state to their **closest common parent** and pass it down as props, with callbacks to change it.

```tsx
function TemperatureConverter() {
  const [celsius, setCelsius] = useState(0);   // single source of truth
  return (
    <>
      <CelsiusInput value={celsius} onChange={setCelsius} />
      <FahrenheitInput value={celsius * 9 / 5 + 32} onChange={f => setCelsius((f - 32) * 5 / 9)} />
    </>
  );
}
```

> **In plain words:** if two kids keep fighting over a toy, the parent holds the toy and hands it out. Then there is only one toy and no arguing about which copy is real.

When lifting goes too far (props passed through 5 layers: "prop drilling"), the options are composition (pass elements as `children`), Context, or a store.

### Composition vs inheritance
React recommends composition. You almost never write `class Button extends BaseButton`. Instead:

```tsx
// 1. children: the "slot"
function Card({ title, children }: { title: string; children: React.ReactNode }) {
  return <section className="card"><h2>{title}</h2>{children}</section>;
}
<Card title="Profile"><Avatar /><Bio /></Card>

// 2. Named slots as props
function Layout({ sidebar, content }: { sidebar: React.ReactNode; content: React.ReactNode }) {
  return <div className="grid"><aside>{sidebar}</aside><main>{content}</main></div>;
}

// 3. Specialisation: a specific component wraps a general one
const DangerButton = (p: ButtonProps) => <Button {...p} variant="danger" />;

// 4. Render props / function as child (less common now, hooks replaced most uses)
<DataLoader url="/api/users">{(users) => <UserList users={users} />}</DataLoader>
```

Composition also **fixes prop drilling** without Context: instead of passing `user` through `Layout` to `Header`, the top-level component builds `<Header user={user}/>` and passes the element down as a prop. `Layout` never needs to know about `user`.

### Tricky questions

**Q1. A child receives `count` as a prop and does `props.count++`. What happens?**
In development props are frozen, so it throws in strict mode JS (or silently fails). Even if it worked, the parent wouldn't know and the next render would overwrite it. Ask the parent to change it through a callback.

**Q2. Why is this a bug?**
```tsx
function Price({ amount }: { amount: number }) {
  const [value, setValue] = useState(amount);
  return <span>{value}</span>;
}
```
`useState(amount)` uses the prop only on the **first** render. When the parent sends a new `amount`, `value` stays old. Use the prop directly, or reset with `key={amount}` if you really need local editable state.

**Q3. Controlled input lags or cursor jumps to the end. Why?**
Usually because the value is set asynchronously (after an `await`), or transformed in a way that changes length, or the component remounts on every keystroke (component defined inside another, or a changing key). Update state synchronously in `onChange`.

**Q4. How do you reset a form after submit?**
Controlled: set state back to initial values. Uncontrolled: `formRef.current.reset()`. Or change the form component's `key`.

**Q5. When do you choose Context over lifting state?**
When many components at different depths need the same, rarely changing value (theme, current user, locale). For two siblings, lifting is simpler. For data changing very often, Context can cause wide re-renders (section 9).

**Q6. What's wrong with `<input value={name} />` with no `onChange`?**
It becomes read-only: the user types and nothing happens, because React re-sets the value from state on each render. Add `onChange`, or use `defaultValue` for uncontrolled, or `readOnly` if intended.

---

# HOOKS

## 4. `useState`: batching, functional updates, stale closures

### How it works
```tsx
const [count, setCount] = useState(0);
```
- React stores state **outside** your function, in a list of "hook slots" attached to the component's fiber (section 11). On each render, `useState` returns the current value from its slot. That is why hooks must always be called in the same order (section 8).
- Calling `setCount(5)` does **not** change `count` in the running code. It **schedules** a re-render. In the next render, `useState` returns 5.
- If the new value is the same as the old (`Object.is`), React skips the re-render (it may still call the component once, then bail out).

> **In plain words:** each render is a photo. `count` inside that render is a value printed on the photo, not a live variable. `setCount` asks React to take a new photo with a different number; it can't change the photo you're holding.

### State is a snapshot
```tsx
function Counter() {
  const [count, setCount] = useState(0);
  const click = () => {
    setCount(count + 1);
    setCount(count + 1);
    setCount(count + 1);
    console.log(count);   // 0: this render's snapshot
  };
  return <button onClick={click}>{count}</button>;   // shows 1 after the click, not 3
}
```
All three calls say "set to 0 + 1".

### Functional updates
Pass a function to compute from the **latest queued** value:
```tsx
setCount(c => c + 1);
setCount(c => c + 1);
setCount(c => c + 1);   // 3 after the click
```
React queues the updaters and runs them in order during the next render: 0 → 1 → 2 → 3.

Mixing: `setCount(count + 5); setCount(c => c + 1);` gives `count + 6`. `setCount(c => c + 1); setCount(42);` gives `42`.

**Rule:** if the new state depends on the old state, use the function form. It also lets you leave `count` out of effect and callback dependencies.

### Batching
React groups several state updates into **one re-render**.
- **React 17:** batched only inside React event handlers. Updates in `setTimeout`, promises or native listeners caused one render each.
- **React 18+ (automatic batching):** batched everywhere: timeouts, promises, native events.

```tsx
const handle = async () => {
  const data = await fetchUser();
  setUser(data);
  setLoading(false);    // React 18+: one render for both. React 17: two renders.
};
```
To force a synchronous render (rarely needed, for example to measure the DOM right after an update): `flushSync(() => setX(1));` from `react-dom`.

### Objects and arrays: never mutate
React compares by reference (`Object.is`). Mutating and passing the same object means "nothing changed", so no re-render.
```tsx
// Wrong
user.name = 'Bob'; setUser(user);           // same reference, no re-render
todos.push(newTodo); setTodos(todos);        // same reference

// Right
setUser({ ...user, name: 'Bob' });
setUser(u => ({ ...u, address: { ...u.address, city: 'Pune' } }));  // nested: copy each level
setTodos(t => [...t, newTodo]);                         // add
setTodos(t => t.filter(x => x.id !== id));              // remove
setTodos(t => t.map(x => x.id === id ? { ...x, done: !x.done } : x));  // update
setTodos(t => t.toSorted(byDate));                      // sort (not t.sort(): it mutates)
```
For deeply nested state, use Immer (`useImmer`, or Redux Toolkit, which uses Immer).

### Lazy initial state
```tsx
const [data, setData] = useState(() => JSON.parse(localStorage.getItem('data') ?? '[]'));
```
Passing the **function** runs it only on the first render. `useState(expensive())` runs `expensive()` on every render and throws the result away.

### Stale closures (the classic hooks bug)
A closure captures the variables of the render it was created in. If a function created in an old render runs later, it sees **old state**.

```tsx
function Timer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setCount(count + 1);   // `count` is always 0 here: the effect ran once, in render 1
    }, 1000);
    return () => clearInterval(id);
  }, []);                     // empty deps: the closure is never refreshed

  return <p>{count}</p>;     // goes 0 → 1 and stays 1 forever
}
```
Fixes:
1. **Functional update:** `setCount(c => c + 1)`. It doesn't need to read `count` at all. Best fix here.
2. **Put it in the dependency array:** `[count]`. Works, but tears down and recreates the interval every second.
3. **A ref holding the latest value** (when you need to *read* the value, for example to log it):
```tsx
const countRef = useRef(count);
useEffect(() => { countRef.current = count; });   // keep it fresh after each commit
useEffect(() => {
  const id = setInterval(() => console.log(countRef.current), 1000);
  return () => clearInterval(id);
}, []);
```

A second classic:
```tsx
function Chat() {
  const [msg, setMsg] = useState('');
  const send = () => {
    setTimeout(() => alert(`Sent: ${msg}`), 3000);
  };
  // Type "hi", click Send, then type "bye" within 3 s. The alert says "hi".
}
```
That's actually the **desired** snapshot behaviour: the alert shows what was sent. Class components reading `this.state` would show "bye", which was a real bug class components had.

> **In plain words:** a stale closure is a letter written with yesterday's news. When it's opened later, it still says yesterday's news. Either write "go check the noticeboard" (a ref), or write an instruction instead of a value ("add one to whatever it is now": the updater function).

### Tricky questions

**Q1. What does the button show after one click?**
```tsx
const [n, setN] = useState(0);
<button onClick={() => { setN(n + 1); setN(n + 1); setN(n => n + 1); }}>{n}</button>
```
**2.** Queue: "set 1", "set 1", "add 1", so 0 → 1 → 1 → 2.

**Q2. What logs?**
```tsx
const [n, setN] = useState(0);
const click = () => { setN(5); console.log(n); };
```
**0.** The setter doesn't change the local variable.

**Q3. Setting state to the same value: does it re-render?**
`Object.is(old, new)` is true, so React bails out. It might call the component once more before bailing out, but children don't re-render and effects don't run. With objects, `{...same}` is a new reference and **does** re-render.

**Q4. Can you call `setState` during render?**
Only for the narrow "adjust state when a prop changed" pattern, guarded by a condition (`if (prevItems !== items) { setPrevItems(items); setSelection(null); }`). Unconditionally it causes "Too many re-renders". Usually you don't need it: derive the value instead.

**Q5. Why does `onClick={setCount(count + 1)}` crash?**
It **calls** `setCount` during render, which triggers a render, which calls it again: an infinite loop. Pass a function: `onClick={() => setCount(count + 1)}`.

**Q6. How many renders does this cause in React 18?**
```tsx
setTimeout(() => { setA(1); setB(2); setC(3); }, 0);
```
**One** (automatic batching). In React 17: three.

**Q7. Is `setState` async?**
Not "async" like a promise: there's nothing to `await`. It **schedules** an update that is processed later in a batch. `await setState()` does nothing useful.

**Q8. One object in state, or several `useState` calls?**
Group values that always change together (`{x, y}` of a position). Keep independent values separate. One big object means every update must spread the rest. For complex related state with rules, use `useReducer`.

---

## 5. `useEffect`: dependencies, cleanup, race conditions, StrictMode, "You might not need an effect"

### What it's for
`useEffect` **synchronises your component with something outside React**: a network request, a subscription, a timer, a DOM API, a third-party widget, `document.title`, analytics.

```tsx
useEffect(() => {
  // runs after the commit, once the browser has painted
  const handler = () => setWidth(window.innerWidth);
  window.addEventListener('resize', handler);
  return () => window.removeEventListener('resize', handler);   // cleanup
}, []);   // dependencies
```

### The dependency array
| Form | Runs |
|---|---|
| `useEffect(fn)` | After **every** render |
| `useEffect(fn, [])` | After the first render (mount) only; cleanup on unmount |
| `useEffect(fn, [a, b])` | After mount, and whenever `a` or `b` changed (`Object.is`) since the last render |

**The dependency array is not a "when should this run" choice. It must list every reactive value the effect reads**: props, state, and anything computed from them in the component body. The ESLint rule `react-hooks/exhaustive-deps` checks this. Leaving one out causes stale closures.

If a dependency changes too often:
- **Object or function created during render** (new each time): move it inside the effect, or outside the component, or memoise it (`useMemo`/`useCallback`).
- **You need the latest value but don't want to re-run:** read it from a ref, or (React 19.2+) use `useEffectEvent`.
- **You set state from old state:** use the updater form so the state isn't a dependency.

```tsx
// Bug: options is a new object each render → effect runs every render → endless fetching
const options = { userId, includePosts: true };
useEffect(() => { fetchData(options).then(setData); }, [options]);

// Fix: depend on primitives, build the object inside
useEffect(() => {
  const options = { userId, includePosts: true };
  fetchData(options).then(setData);
}, [userId]);
```

### Cleanup
The function you return runs:
1. **Before the effect runs again** (with the old values), and
2. **When the component unmounts.**

Order on a dependency change: render → commit → **cleanup (old values)** → **effect (new values)**.

Clean up whatever you set up: remove listeners, clear timers, unsubscribe sockets, abort fetches, destroy widgets.

### Race conditions in data fetching
```tsx
// Buggy
useEffect(() => {
  fetch(`/api/users/${id}`).then(r => r.json()).then(setUser);
}, [id]);
```
Click user 1, then quickly user 2. If request 1 is slower, it finishes **last** and overwrites user 2 with user 1's data. The URL says id=2 but the page shows user 1.

**Fix 1: an "ignore" flag**
```tsx
useEffect(() => {
  let ignore = false;
  fetch(`/api/users/${id}`)
    .then(r => r.json())
    .then(data => { if (!ignore) setUser(data); });
  return () => { ignore = true; };    // the old effect's response is thrown away
}, [id]);
```

**Fix 2: AbortController** (also cancels the network request itself)
```tsx
useEffect(() => {
  const controller = new AbortController();
  setLoading(true);
  setError(null);

  (async () => {
    try {
      const res = await fetch(`/api/users/${id}`, { signal: controller.signal });
      if (!res.ok) throw new Error(`HTTP ${res.status}`);
      setUser(await res.json());
    } catch (err) {
      if ((err as Error).name !== 'AbortError') setError(err as Error);   // an abort is not an error
    } finally {
      if (!controller.signal.aborted) setLoading(false);
    }
  })();

  return () => controller.abort();
}, [id]);
```
The effect function itself can't be `async`: it must return a cleanup function or nothing, not a promise. Define an async function inside and call it.

> **In plain words:** you ask two waiters for two dishes, one after the other. The first waiter is slow and arrives last, and you end up eating the wrong dish. The ignore flag is "I changed my order, throw away the first dish when it arrives". AbortController is "call the kitchen and cancel the first dish".

In real apps use **React Query / SWR** (or a framework loader). They handle races, caching, deduplication and retries for you.

### Why StrictMode runs effects twice
In **development** with `<StrictMode>`, React 18+ mounts each component, **unmounts it, and mounts it again**: effect → cleanup → effect. It does this to surface missing cleanups. React may unmount and later restore components while keeping their state (for example with `<Activity>`), so every effect must survive being run, cleaned up and run again. This does **not** happen in production.

If the double run breaks something (two subscriptions, two `POST` requests), your cleanup is missing, or the code shouldn't be in an effect at all. Don't hide it with a `useRef(false)` guard; fix the cleanup. A "buy" or "submit" request must never live in an effect: it belongs in the event handler.

StrictMode also renders components twice (to catch impure render code) and calls reducers and state initialisers twice.

### "You might not need an effect"
Effects are an escape hatch for syncing with **external** systems. Many effects in real code are unnecessary: they cause extra renders, flashes of wrong values, and bugs.

**1. Derived data: compute it during render**
```tsx
// Bad: an extra render and one frame with a stale fullName
const [fullName, setFullName] = useState('');
useEffect(() => setFullName(`${first} ${last}`), [first, last]);

// Good
const fullName = `${first} ${last}`;
// Expensive? const visible = useMemo(() => filterTodos(todos, tab), [todos, tab]);
```

**2. Responding to a user event: do it in the handler**
```tsx
// Bad: fires when `submitted` flips, hard to follow, and fires again on remount
useEffect(() => { if (submitted) post('/api/order', order); }, [submitted]);

// Good: the event caused it, so the handler does it
const handleSubmit = () => post('/api/order', order);
```
Rule of thumb: ask **"why does this code run?"** Because the component appeared on screen → effect. Because the user did something → event handler.

**3. Resetting all state when a prop changes: use a key**
```tsx
// Bad
useEffect(() => { setComment(''); }, [userId]);
// Good
<Profile key={userId} userId={userId} />
```

**4. Adjusting some state when a prop changes: store an id and derive**
```tsx
// Bad: selection reset in an effect
useEffect(() => setSelection(null), [items]);
// Better: store the selected id and derive the item
const [selectedId, setSelectedId] = useState<string | null>(null);
const selection = items.find(i => i.id === selectedId) ?? null;
```

**5. Chains of effects** (an effect sets A, which triggers an effect that sets B, ...): compute all the next state in the event handler instead.

**6. Notifying a parent of a change**
```tsx
// Bad
useEffect(() => { onChange(isOn); }, [isOn]);
// Good: update both in the same event
const toggle = () => { const next = !isOn; setIsOn(next); onChange(next); };
// Or make the component fully controlled by the parent.
```

**7. Subscribing to an external store: `useSyncExternalStore`**
```tsx
function subscribe(cb: () => void) {
  window.addEventListener('online', cb);
  window.addEventListener('offline', cb);
  return () => { window.removeEventListener('online', cb); window.removeEventListener('offline', cb); };
}
const isOnline = useSyncExternalStore(subscribe, () => navigator.onLine, () => true /* server snapshot */);
```

**8. Initialising the app once** (not once per component mount): put it at module level, or guard with a module variable `let didInit = false`.

Effects you **do** need: fetching (without a library), subscriptions, timers, manual DOM work, syncing non-React widgets (maps, charts), and page-view analytics.

### Tricky questions

**Q1. What's the order of logs on mount, then when `id` changes from 1 to 2?**
```tsx
useEffect(() => {
  console.log('effect', id);
  return () => console.log('cleanup', id);
}, [id]);
```
Mount: `effect 1`. On change: `cleanup 1`, `effect 2`. The cleanup sees the **old** id from its own closure. In StrictMode dev on mount: `effect 1`, `cleanup 1`, `effect 1`.

**Q2. Why is this an infinite loop?**
```tsx
const [data, setData] = useState([]);
useEffect(() => { fetch('/x').then(r => r.json()).then(setData); });
```
No dependency array means it runs after every render, sets state, renders, and runs again. `[data]` loops too, because each fetch returns a new array. Use `[]` (or the real inputs).

**Q3. `useEffect(async () => {...})`: what's wrong?**
An async function returns a promise. React expects a cleanup function or `undefined`. It warns, and your cleanup can never run.

**Q4. Does `useEffect` run before or after paint?**
Usually after the browser paints. `useLayoutEffect` runs before paint. (If the update came from a discrete event like a click, React may flush the effect before paint, but don't rely on it.)

**Q5. Empty array, but the effect uses a prop: what happens?**
The effect sees the prop from the first render forever (a stale closure). The lint rule warns. Add it to the deps, or if you truly want only the initial value, say so explicitly (`const initial = useRef(prop)`).

**Q6. A function in the dependencies makes the effect re-run every render. Fixes?**
Move the function inside the effect; or define it outside the component if it uses no props or state; or wrap it in `useCallback` in the parent. If you only need its latest version without re-running, use `useEffectEvent` (React 19.2) or a ref.

**Q7. How do you run an effect only on updates, not on mount?**
```tsx
const mounted = useRef(false);
useEffect(() => {
  if (!mounted.current) { mounted.current = true; return; }
  // runs on updates only
}, [value]);
```
But first ask whether it should be an event handler instead.

**Q8. Fetching in `useEffect` vs React Query: what does the library add?**
A cache shared across components, deduplication of identical requests, background refetch on window focus or reconnect, retries, stale-while-revalidate, pagination and infinite queries, mutations with cache invalidation, optimistic updates, cancellation and devtools. Plain effects give you none of that, and they create request waterfalls.

---

## 6. `useRef`, `useContext`, `useReducer`, `useLayoutEffect` vs `useEffect`, `useId`

### `useRef`
```tsx
const ref = useRef(initialValue);   // { current: initialValue }, the same object on every render
```
Two uses:

**1. Access a DOM node**
```tsx
function SearchBox() {
  const inputRef = useRef<HTMLInputElement>(null);
  return (
    <>
      <input ref={inputRef} />
      <button onClick={() => inputRef.current?.focus()}>Focus</button>
    </>
  );
}
```
React sets `ref.current` to the node after commit and back to `null` on unmount.

**2. Keep a mutable value that survives renders but doesn't cause one**: timer ids, the previous value, a "latest callback", an AbortController, a render counter.
```tsx
const timerId = useRef<number | null>(null);
const start = () => { timerId.current = window.setInterval(tick, 1000); };
const stop  = () => { if (timerId.current) clearInterval(timerId.current); };
```

| | `useState` | `useRef` |
|---|---|---|
| Changing it re-renders | Yes | **No** |
| Value in the current render | A snapshot | Live (the latest value, always) |
| Use for | What's shown on screen | Data the UI doesn't show; DOM nodes |

Rules:
- **Don't read or write `ref.current` during render** (except lazy one-time init: `if (ref.current === null) ref.current = new Thing()`). Render must be pure, and a ref change won't show on screen anyway.
- Read and write refs in event handlers and effects.

**Callback refs** run a function when the node attaches or detaches, which is handy for measuring, or for refs on items in a list:
```tsx
const measure = useCallback((node: HTMLDivElement | null) => {
  if (node) setHeight(node.getBoundingClientRect().height);
}, []);
<div ref={measure}>...</div>
// React 19: a callback ref may return a cleanup function, like an effect.
```

**Exposing a ref from your component**: in React 19, `ref` is a normal prop for function components. Before 19 you needed `forwardRef`. To expose a limited API instead of the raw node, use `useImperativeHandle`:
```tsx
function VideoPlayer({ ref, src }: { ref?: React.Ref<{ play(): void; pause(): void }>; src: string }) {
  const videoRef = useRef<HTMLVideoElement>(null);
  useImperativeHandle(ref, () => ({
    play: () => videoRef.current?.play(),
    pause: () => videoRef.current?.pause(),
  }), []);
  return <video ref={videoRef} src={src} />;
}
```

### `useContext`
Context passes a value deep into the tree without passing props through every level.

```tsx
type Theme = 'light' | 'dark';
const ThemeContext = createContext<{ theme: Theme; toggle: () => void } | null>(null);

export function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<Theme>('light');
  const value = useMemo(() => ({ theme, toggle: () => setTheme(t => (t === 'light' ? 'dark' : 'light')) }), [theme]);
  return <ThemeContext.Provider value={value}>{children}</ThemeContext.Provider>;
  // React 19: <ThemeContext value={value}> works without .Provider
}

export function useTheme() {
  const ctx = useContext(ThemeContext);
  if (!ctx) throw new Error('useTheme must be used inside ThemeProvider');
  return ctx;
}
```
- A component reading a context re-renders **whenever the provider's `value` changes** (by `Object.is`), even if it uses only part of the value, and even if a parent in between is wrapped in `React.memo`.
- **Memoise the value object**, otherwise every render of the provider's parent creates a new object and re-renders every consumer.
- Without a provider above, `useContext` returns the default from `createContext(default)`.
- Context is a **transport**, not a state manager. It's great for things that change rarely: theme, locale, the current user, feature flags, a dependency like an API client. See section 9 for splitting contexts.

### `useReducer`
State updates as **events** handled by a pure function. Good when:
- the next state depends on the previous state in non-trivial ways,
- several values change together (a form, a wizard, a fetch with `loading`/`error`/`data`),
- you want the update logic testable outside the component.

```tsx
type State = { status: 'idle' | 'loading' | 'success' | 'error'; data: User[]; error?: string };
type Action =
  | { type: 'fetch' }
  | { type: 'resolved'; data: User[] }
  | { type: 'rejected'; error: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'fetch':    return { ...state, status: 'loading', error: undefined };
    case 'resolved': return { status: 'success', data: action.data };
    case 'rejected': return { ...state, status: 'error', error: action.error };
    default: {
      const _exhaustive: never = action;   // TS error if an action type is not handled
      return state;
    }
  }
}

function Users() {
  const [state, dispatch] = useReducer(reducer, { status: 'idle', data: [] });
  // dispatch({ type: 'fetch' }) ...
}
```
- `dispatch` has a **stable identity**, so you can pass it down (or put it in Context) without causing re-renders. A common pattern is one context for state and one for `dispatch`.
- The reducer must be pure: no fetching, no mutating `state`. In StrictMode it is called twice.
- Using a status enum instead of several booleans (`isLoading`, `isError`) makes impossible states impossible ("loading and error at the same time").

`useState` vs `useReducer`: `useState` for independent simple values; `useReducer` when updates follow rules or come in many kinds. In fact `useState` is implemented as a `useReducer` with a built-in reducer.

### `useLayoutEffect` vs `useEffect`

| | `useEffect` | `useLayoutEffect` |
|---|---|---|
| When it runs | After the browser **paints** | After DOM changes, **before paint** (synchronous) |
| Blocks painting? | No | Yes |
| Use for | Almost everything | Measuring layout and immediately adjusting it (tooltips, popovers, scroll position, avoiding a flicker) |
| On the server | Doesn't run | Doesn't run (warns in older versions) |

```tsx
function Tooltip({ targetRect, children }: Props) {
  const ref = useRef<HTMLDivElement>(null);
  const [height, setHeight] = useState(0);

  useLayoutEffect(() => {
    setHeight(ref.current!.getBoundingClientRect().height);   // measured before the user sees anything
  }, []);

  const top = targetRect.top - height < 0 ? targetRect.bottom : targetRect.top - height;  // flip below if no room
  return <div ref={ref} style={{ position: 'absolute', top }}>{children}</div>;
}
```
With `useEffect`, the user would see one frame of the tooltip in the wrong place, then a jump: a flicker. `useLayoutEffect` re-renders synchronously before the paint, so only the final position is shown.

> **In plain words:** `useEffect` is rearranging the furniture after guests have walked in. `useLayoutEffect` is rearranging it with the door shut; guests wait a little but never see the mess.

Order in one commit: DOM mutations → `useLayoutEffect` cleanups and effects → browser paints → `useEffect` cleanups and effects. (`useInsertionEffect` runs even earlier, before layout effects; it's for CSS-in-JS libraries to inject styles.)

### `useId`
Generates a unique id that is **the same on the server and the client**, for accessibility attributes.
```tsx
function Field({ label }: { label: string }) {
  const id = useId();   // like ":r1:" or "«r1»"
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <input id={id} aria-describedby={`${id}-hint`} />
      <p id={`${id}-hint`}>We never share this.</p>
    </>
  );
}
```
Why not `Math.random()` or a global counter? They produce different values on the server and the client, causing **hydration mismatches**, and two copies of the component on one page would collide with a hard-coded id. `useId` is based on the component's position in the tree, so it's stable and unique. **Not for list keys** (keys must come from your data).

### Tricky questions

**Q1. Changing `ref.current` doesn't update the screen. Why?**
Refs don't trigger renders. If the UI must show the value, it belongs in state.

**Q2. `ref.current` is `null` inside the component body. Why?**
During the first render the DOM node doesn't exist yet. It's set during commit. Read it in an effect or event handler.

**Q3. Can you put a ref in a dependency array?**
You can, but it's pointless: the ref object is always the same, and changes to `.current` don't trigger anything. That's why the lint rule doesn't ask for refs.

**Q4. When does a context consumer re-render?**
When the nearest provider's `value` changes by reference. `React.memo` on an intermediate component doesn't stop it. Fixes: memoise the value, split contexts, or use a store with selectors.

**Q5. Why is `dispatch` safe to leave out of dependency arrays?**
React guarantees it's stable for the component's lifetime (same for `setState` functions). The lint rule knows this.

**Q6. When would `useLayoutEffect` hurt performance?**
It blocks the paint. Heavy work there delays every frame of that update. Use it only for measure-then-adjust work.

**Q7. Is `useReducer` the same as Redux?**
Same idea (actions + pure reducer), but local to one component, no middleware, no devtools, no global store. Combined with Context it covers small apps; Redux Toolkit adds selectors, middleware, devtools and RTK Query.

---

## 7. `useMemo` and `useCallback`: when they help and when they're overhead

### What they do
```tsx
const sorted = useMemo(() => sortBig(list), [list]);          // caches a VALUE
const onSelect = useCallback((id: string) => select(id), [select]);  // caches a FUNCTION
// useCallback(fn, deps) is exactly useMemo(() => fn, deps)
```
On each render, React compares the deps with the previous ones (`Object.is`). If they are equal it returns the cached value or function; otherwise it recomputes.

### When they help
1. **Expensive computations** that would run on every render: sorting or filtering thousands of rows, heavy maths, building a big derived structure. Measure first: if it takes under about 1 ms, skip it. (`console.time` or the React Profiler.)
2. **Keeping a reference stable for a memoised child**:
```tsx
const Row = React.memo(function Row({ item, onSelect }: RowProps) { /* ... */ });

function List({ items }: { items: Item[] }) {
  const [selected, setSelected] = useState<string | null>(null);
  const onSelect = useCallback((id: string) => setSelected(id), []);  // same function each render
  return items.map(i => <Row key={i.id} item={i} onSelect={onSelect} />);
}
```
Without `useCallback`, `onSelect` is a new function every render, so `React.memo` sees a changed prop and re-renders every row anyway.
3. **Stable dependencies for effects**: an object or function used in an effect's dependency array.
4. **Context provider values** (section 6).

### When they're just overhead
- Wrapping cheap calculations (`a + b`, `items.length`, a small `.filter`).
- `useCallback` on handlers passed to **plain DOM elements** (`<button onClick=...>`): DOM elements don't care about identity.
- `useCallback` for a child that **isn't** wrapped in `React.memo`: it re-renders anyway when the parent does.
- Deps that change every render anyway (memoising on an object prop that is new each time).

Costs: extra memory, the comparison of deps on every render, more code to read, and the risk of wrong deps producing stale values.

> **In plain words:** `useMemo` is writing an answer on a sticky note so you don't redo a long sum. Worth it for long division, silly for "2 + 2". `useCallback` is about keeping the *same* sticky note rather than a fresh copy, which matters only if someone (a memoised child) checks whether the note is the same.

### The React Compiler changes this
The React Compiler (stable since late 2025) auto-memoises components and values at build time. In a codebase using it, you mostly stop writing `useMemo`, `useCallback` and `React.memo` by hand. In interviews, mention it, but still be able to explain manual memoisation.

### Often better than memoising: restructure
- **Move state down:** if only a small part of the tree uses the state, move the state into that part, so the expensive sibling doesn't re-render.
- **Lift content up (children as props):** components passed as `children` are created by the parent, so they don't re-render when the wrapper's state changes.
```tsx
// The slow tree re-renders on every mouse move:
function App() {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return <div onMouseMove={e => setPos({ x: e.clientX, y: e.clientY })}><Cursor pos={pos} /><SlowTree /></div>;
}

// Better: the state lives in a wrapper, SlowTree is passed in as children
function MouseTracker({ children }: { children: React.ReactNode }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return <div onMouseMove={e => setPos({ x: e.clientX, y: e.clientY })}><Cursor pos={pos} />{children}</div>;
}
function App() { return <MouseTracker><SlowTree /></MouseTracker>; }
// The <SlowTree/> element was created by App, which didn't re-render, so it's the same element: React skips it.
```

### Tricky questions

**Q1. Does `useMemo` guarantee the value is never recomputed?**
No. React may throw the cache away (for example in the future for offscreen components). Treat it as a performance hint, never for correctness. If you need a value that must persist, use `useRef` or state.

**Q2. `React.memo` child still re-renders. Why?**
A prop changes identity every render: an inline object `style={{...}}`, an inline array, an inline function, or `children` (JSX is a new object each time). Or it consumes a context that changed. Or its own state changed.

**Q3. `useCallback` with empty deps uses a state value. Bug?**
Yes, a stale closure: the function always sees the first render's value. Use the updater form, add the value to deps, or read from a ref.

**Q4. Is `useMemo(() => <Child a={a}/>, [a])` valid?**
Yes. Memoising an element means React sees the same element and skips re-rendering it, like `React.memo` without wrapping the component. Rarely needed.

**Q5. Should you wrap every function in `useCallback`?**
No. Only when a memoised child or an effect/hook dependency needs a stable reference.

---

## 8. Custom hooks and the rules of hooks

### The rules of hooks
1. **Only call hooks at the top level**: not inside conditions, loops, nested functions or after an early `return`.
2. **Only call hooks from React functions**: components or other custom hooks (names starting with `use`).

**Why?** React has no names for your hooks. It remembers them **by call order**: "first hook call = slot 1, second = slot 2...". On every render the order must be identical so each `useState` finds its own slot.

```tsx
function Form({ showAge }: { showAge: boolean }) {
  const [name, setName] = useState('');          // slot 1
  if (showAge) {
    const [age, setAge] = useState(0);           // slot 2 only sometimes!
  }
  const [email, setEmail] = useState('');        // slot 2 or 3
}
```
When `showAge` flips from true to false, `email`'s `useState` becomes the 2nd call and reads **age's slot**. State gets mixed up, and React throws "Rendered fewer hooks than expected".

> **In plain words:** React keeps your hook values in numbered lockers and hands them out in the order you ask. If you skip a locker one day, everyone after you gets the wrong locker.

Exception: the React 19 `use()` API **may** be called conditionally (it's not a hook in the slot sense).

### What custom hooks are
A function starting with `use` that calls other hooks. It shares **logic**, not state: each component calling it gets its own state.

### `useDebounce`
```tsx
import { useEffect, useState } from 'react';

export function useDebounce<T>(value: T, delay = 300): T {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);       // a new value cancels the previous timer
  }, [value, delay]);

  return debounced;
}

// Usage
const [query, setQuery] = useState('');
const debouncedQuery = useDebounce(query, 400);
useEffect(() => { if (debouncedQuery) search(debouncedQuery); }, [debouncedQuery]);
```

A debounced **callback** version (useful for handlers):
```tsx
export function useDebouncedCallback<A extends unknown[]>(fn: (...args: A) => void, delay = 300) {
  const fnRef = useRef(fn);
  useEffect(() => { fnRef.current = fn; });                 // always call the latest fn
  const timer = useRef<ReturnType<typeof setTimeout>>();

  useEffect(() => () => clearTimeout(timer.current), []);   // clear on unmount

  return useCallback((...args: A) => {
    clearTimeout(timer.current);
    timer.current = setTimeout(() => fnRef.current(...args), delay);
  }, [delay]);
}
```

### `useThrottle`
```tsx
export function useThrottle<T>(value: T, interval = 300): T {
  const [throttled, setThrottled] = useState(value);
  const lastRun = useRef(Date.now());

  useEffect(() => {
    const elapsed = Date.now() - lastRun.current;
    if (elapsed >= interval) {
      lastRun.current = Date.now();
      setThrottled(value);                     // leading: update right away
      return;
    }
    const id = setTimeout(() => {              // trailing: make sure the last value lands
      lastRun.current = Date.now();
      setThrottled(value);
    }, interval - elapsed);
    return () => clearTimeout(id);
  }, [value, interval]);

  return throttled;
}
```
Debounce: wait until the input stops (search box). Throttle: at most once per interval while it keeps happening (scroll position, resize, mouse move).

### `useFetch`
```tsx
type FetchState<T> = { data: T | null; error: Error | null; loading: boolean };

export function useFetch<T>(url: string | null, options?: RequestInit) {
  const [state, setState] = useState<FetchState<T>>({ data: null, error: null, loading: !!url });
  const [reloadKey, setReloadKey] = useState(0);

  // Keep options out of the deps (often an inline object); read the latest via a ref.
  const optionsRef = useRef(options);
  useEffect(() => { optionsRef.current = options; });

  useEffect(() => {
    if (!url) return;
    const controller = new AbortController();
    setState(s => ({ ...s, loading: true, error: null }));

    fetch(url, { ...optionsRef.current, signal: controller.signal })
      .then(async res => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return (await res.json()) as T;
      })
      .then(data => setState({ data, error: null, loading: false }))
      .catch((error: Error) => {
        if (error.name === 'AbortError') return;          // url changed or unmounted
        setState(s => ({ ...s, error, loading: false }));
      });

    return () => controller.abort();                      // fixes the race condition
  }, [url, reloadKey]);

  const refetch = useCallback(() => setReloadKey(k => k + 1), []);
  return { ...state, refetch };
}

// Usage
const { data: users, loading, error, refetch } = useFetch<User[]>(`/api/users?page=${page}`);
```
Talk points: abort on change (race condition), `null` url to skip, `refetch`, keeps the previous data while loading. Production answer: React Query.

### `useLocalStorage`
```tsx
export function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    if (typeof window === 'undefined') return initialValue;   // SSR safe
    try {
      const raw = window.localStorage.getItem(key);
      return raw !== null ? (JSON.parse(raw) as T) : initialValue;
    } catch {
      return initialValue;                                     // bad JSON or blocked storage
    }
  });

  useEffect(() => {
    try {
      window.localStorage.setItem(key, JSON.stringify(value));
    } catch {
      /* quota exceeded or private mode: ignore */
    }
  }, [key, value]);

  // Sync across tabs: the 'storage' event fires in OTHER tabs when this key changes
  useEffect(() => {
    const onStorage = (e: StorageEvent) => {
      if (e.key === key && e.newValue !== null) setValue(JSON.parse(e.newValue) as T);
    };
    window.addEventListener('storage', onStorage);
    return () => window.removeEventListener('storage', onStorage);
  }, [key]);

  return [value, setValue] as const;   // `as const` gives a tuple type, like useState
}

// Usage
const [theme, setTheme] = useLocalStorage<'light' | 'dark'>('theme', 'light');
```

### `usePrevious`
```tsx
export function usePrevious<T>(value: T): T | undefined {
  const ref = useRef<T>();
  useEffect(() => {
    ref.current = value;      // runs after render, so during render ref still holds the old value
  }, [value]);
  return ref.current;
}

// Usage
const prevCount = usePrevious(count);   // render 1: undefined; then always the previous render's count
```
(The React docs suggest an alternative that stores the previous value in state and compares during render, which avoids reading a ref during render; both are accepted in interviews.)

### Other custom hooks worth knowing how to write
```tsx
// useToggle
export function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn(o => !o), []);
  return [on, toggle] as const;
}

// useOnClickOutside
export function useOnClickOutside(ref: React.RefObject<HTMLElement | null>, handler: (e: Event) => void) {
  useEffect(() => {
    const listener = (e: Event) => {
      if (!ref.current || ref.current.contains(e.target as Node)) return;
      handler(e);
    };
    document.addEventListener('mousedown', listener);
    document.addEventListener('touchstart', listener);
    return () => {
      document.removeEventListener('mousedown', listener);
      document.removeEventListener('touchstart', listener);
    };
  }, [ref, handler]);
}

// useInterval (Dan Abramov's pattern: always calls the latest callback)
export function useInterval(callback: () => void, delay: number | null) {
  const saved = useRef(callback);
  useEffect(() => { saved.current = callback; });
  useEffect(() => {
    if (delay === null) return;            // pause with null
    const id = setInterval(() => saved.current(), delay);
    return () => clearInterval(id);
  }, [delay]);
}

// useMediaQuery
export function useMediaQuery(query: string) {
  return useSyncExternalStore(
    cb => { const m = window.matchMedia(query); m.addEventListener('change', cb); return () => m.removeEventListener('change', cb); },
    () => window.matchMedia(query).matches,
    () => false
  );
}
```

### Testing a custom hook
```tsx
import { renderHook, act } from '@testing-library/react';

test('useToggle flips', () => {
  const { result } = renderHook(() => useToggle());
  act(() => result.current[1]());
  expect(result.current[0]).toBe(true);
});

test('useDebounce waits', () => {
  jest.useFakeTimers();
  const { result, rerender } = renderHook(({ v }) => useDebounce(v, 500), { initialProps: { v: 'a' } });
  rerender({ v: 'ab' });
  expect(result.current).toBe('a');
  act(() => { jest.advanceTimersByTime(500); });
  expect(result.current).toBe('ab');
});
```

### Tricky questions

**Q1. Do two components using the same custom hook share state?**
No. Each call has its own state. To share state, lift it up, use Context, or use an external store.

**Q2. Why must custom hooks start with `use`?**
So the linter (and the React Compiler) can recognise them and enforce the rules of hooks inside them and at their call sites.

**Q3. Can you call a hook inside `useEffect` or an event handler?**
No. Hooks are called during render, at the top level.

**Q4. How do you "conditionally" use a hook?**
Call it unconditionally and pass a flag (`useFetch(enabled ? url : null)`), or render a separate component conditionally that uses the hook.

**Q5. Why does `usePrevious` return the previous value and not the current one?**
The ref is updated in an effect, which runs **after** the render has returned. So during render it still holds the value from the last commit.

**Q6. Early `return` before a hook: why does React crash?**
```tsx
if (!user) return null;
const [x, setX] = useState(0);
```
When `user` arrives, the number of hooks changes between renders ("Rendered more hooks than during the previous render"). Put all hooks before any early return.

---

# ADVANCED

## 9. Re-renders, `React.memo`, Context and splitting contexts

### What triggers a re-render
A component re-renders when:
1. **Its state changes** (`setState` with a different value).
2. **Its parent re-renders.** By default, **all children re-render**, whether or not their props changed. This is the one people forget.
3. **A context it reads changes.**
4. (A hook it uses changes state: that's just case 1.)

**Props changing does not by itself cause a re-render.** The parent re-rendering does. Props only matter when the child is memoised.

> **In plain words:** when a manager (parent) calls a meeting, the whole team (children) shows up, even people with nothing new to hear. `React.memo` is a team member saying "only call me if my agenda item changed".

### `React.memo`
```tsx
const UserCard = React.memo(function UserCard({ user, onSelect }: Props) {
  return <div onClick={() => onSelect(user.id)}>{user.name}</div>;
});
```
- Skips re-rendering when **every prop is shallowly equal** (`Object.is` per prop) to last time.
- It does not stop re-renders from the component's own state or from contexts it reads.
- Custom comparison: `React.memo(Comp, (prev, next) => prev.user.id === next.user.id)` (return `true` to **skip**). Be careful, you can easily cause stale UI.

**Memo breakers** (new reference each render):
```tsx
<UserCard user={user} style={{ margin: 4 }} />        // new object
<UserCard user={user} tags={['a']} />                 // new array
<UserCard user={user} onSelect={() => select(id)} />  // new function
<UserCard user={user}><Badge /></UserCard>            // children = new element each time
```
Fix with `useMemo`/`useCallback`, constants defined outside the component, or by passing primitives.

### Context re-renders every consumer
Every component calling `useContext(Ctx)` re-renders when the provider's `value` changes, even if it only uses one field.

```tsx
// One big context: changing `cart` re-renders components that only read `user`
const AppContext = createContext({ user, cart, theme, setCart });
```

**Fix 1: split contexts by how often they change and who reads them**
```tsx
<UserContext value={user}>
  <ThemeContext value={theme}>
    <CartContext value={cart}>{children}</CartContext>
  </ThemeContext>
</UserContext>
```

**Fix 2: separate state from actions.** Actions (`dispatch`, setters) never change, so components that only change data don't re-render when data changes.
```tsx
const TodosStateContext = createContext<Todo[]>([]);
const TodosDispatchContext = createContext<React.Dispatch<Action>>(() => {});

function TodosProvider({ children }: { children: React.ReactNode }) {
  const [todos, dispatch] = useReducer(todosReducer, []);
  return (
    <TodosDispatchContext.Provider value={dispatch}>
      <TodosStateContext.Provider value={todos}>{children}</TodosStateContext.Provider>
    </TodosDispatchContext.Provider>
  );
}
// <AddTodoButton> reads only dispatch, so it never re-renders when the list changes.
```

**Fix 3: memoise the provider value** (`useMemo`) so the parent's unrelated re-renders don't create a new value.

**Fix 4: use a store with selectors** (Zustand, Redux, Jotai, or `useSyncExternalStore`): components subscribe to a **slice** and re-render only when that slice changes.
```tsx
const count = useStore(s => s.cart.items.length);   // re-renders only when the count changes
```

### How to find unnecessary re-renders
- **React DevTools Profiler:** record, see each commit, which components rendered, how long, and "why did this render?" (enable in settings).
- "Highlight updates when components render" in DevTools.
- `why-did-you-render` library.
- Don't fix re-renders that aren't slow. Re-rendering is usually cheap; DOM work is what costs.

### Tricky questions

**Q1. Parent state changes; child has no props. Does the child re-render?**
**Yes**, unless it's wrapped in `React.memo` (or passed as `children` from higher up).

**Q2. A memoised child gets `onClick={handleClick}` where `handleClick` is defined in the parent body. Does memo help?**
No, it's a new function every render. Wrap it in `useCallback`.

**Q3. Does `React.memo` compare deeply?**
No, shallow per prop. A new array with the same contents counts as changed.

**Q4. Why would `{children}` not re-render when the wrapper's state changes?**
The `children` elements were created by the wrapper's parent. When only the wrapper re-renders, the `children` prop is the same element object, so React skips it.

**Q5. A context value is `{ user, setUser }` created inline in the provider. What's the cost?**
A new object every time the provider's component renders, so every consumer re-renders even if `user` didn't change. Memoise it.

**Q6. Is it bad that a component re-renders often?**
Not by itself. It's bad when it's slow (visible lag) or causes effects to fire. Measure before optimising.

---

## 10. Code splitting (`lazy`, `Suspense`), error boundaries, portals

### Code splitting
By default, a bundler puts everything into one JS file. Users download code for pages they may never visit. Code splitting loads parts on demand.

```tsx
import { lazy, Suspense } from 'react';

const AdminPanel = lazy(() => import('./AdminPanel'));     // separate chunk, loaded on first render
const Reports = lazy(() => import('./Reports'));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <Routes>
        <Route path="/admin" element={<AdminPanel />} />
        <Route path="/reports" element={<Reports />} />
      </Routes>
    </Suspense>
  );
}
```
- `lazy` needs a **default export** (or `import('./X').then(m => ({ default: m.X }))`).
- Call `lazy` at **module level**, not inside a component (otherwise a new lazy component every render: state reset, refetching).
- The nearest `<Suspense>` above shows its `fallback` while the chunk loads.
- **Where to split:** routes first (biggest win), then heavy components shown later (charts, editors, modals, maps).
- **Preload** on hover or intent: `const load = () => import('./Reports');` call `load()` on `onMouseEnter` so the click feels instant.

### Suspense more generally
`<Suspense>` shows a fallback while anything inside it is "suspended": a lazy component, data from a Suspense-enabled library (React Query's `useSuspenseQuery`, Relay, Next.js), or a promise read with `use()` in React 19.
- Nest boundaries to control what shows a spinner and what stays visible.
- With `startTransition`, React keeps showing the old content instead of switching back to the fallback.

### Error boundaries
An error thrown **during rendering** (or in lifecycle methods/constructors) of any child unmounts the whole app unless an error boundary catches it. Error boundaries must still be **class components** (no hook equivalent yet), or use the `react-error-boundary` library.

```tsx
class ErrorBoundary extends React.Component<
  { fallback: React.ReactNode; children: React.ReactNode },
  { hasError: boolean }
> {
  state = { hasError: false };

  static getDerivedStateFromError() {
    return { hasError: true };               // render the fallback next
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    logToService(error, info.componentStack); // Sentry, etc.
  }

  render() {
    return this.state.hasError ? this.props.fallback : this.props.children;
  }
}

<ErrorBoundary fallback={<p>Chart failed to load.</p>}>
  <RevenueChart />
</ErrorBoundary>
```

Error boundaries do **not** catch:
- errors in **event handlers** (use try/catch there; they don't break rendering),
- **async** code (`setTimeout`, promise callbacks) unless you rethrow into render (e.g. `setState(() => { throw err; })`),
- server-side rendering errors,
- errors in the boundary itself.

With `react-error-boundary` you get `resetKeys`, `onReset`, and `useErrorBoundary().showBoundary(err)` to push async errors into the boundary.

**Granularity:** one at the root (a "something went wrong" page), plus one per independent widget so a broken chart doesn't take down the page. React 19 also adds `onCaughtError`/`onUncaughtError` options on `createRoot` for logging.

### Portals
Render children into a different DOM node, outside the parent's DOM hierarchy, while keeping them in the same **React** tree.

```tsx
import { createPortal } from 'react-dom';

function Modal({ children }: { children: React.ReactNode }) {
  return createPortal(<div className="modal">{children}</div>, document.body);
}
```
Why: modals, tooltips, dropdowns and toasts get clipped by `overflow: hidden` or trapped under `z-index` stacking contexts of their parents. Rendering into `document.body` escapes that.

Important behaviour:
- **Events bubble through the React tree, not the DOM tree.** A click inside the portal reaches `onClick` handlers on the React parent, even though in the DOM the portal is elsewhere.
- **Context works** through portals (they're in the same React tree).

### Tricky questions

**Q1. An `onClick` handler throws. Will the error boundary show its fallback?**
No. Event handler errors aren't caught by boundaries. Catch them in the handler and set error state, or call `showBoundary`.

**Q2. Why can't error boundaries be function components?**
They rely on `getDerivedStateFromError` and `componentDidCatch`, which have no hook equivalent yet.

**Q3. Where should `lazy()` be called and why?**
At module top level. Inside a component, each render creates a new component type, so React remounts it and loads again.

**Q4. A click inside a portal-rendered modal triggers the `onClick` of a div wrapping the `<Modal>` in JSX. Why?**
React events propagate along the React component tree. Use `e.stopPropagation()` inside the modal if needed.

**Q5. What does the user see while a lazy route loads during navigation?**
The nearest Suspense fallback, unless the navigation is wrapped in `startTransition` (as most routers do), in which case the old page stays on screen until the new one is ready.

---

## 11. Fiber, concurrent rendering, `useTransition`, `useDeferredValue`, automatic batching

### Fiber
**Fiber** is React's internal reconciliation engine since React 16. Before it, React rendered the whole tree **recursively and synchronously**: once an update started, it couldn't stop until done. A big update would block the main thread, so typing and animations froze.

Fiber turns rendering into **units of work**. Each component instance has a **fiber**: a plain object with its type, props, state (the hook list), and pointers to its `child`, `sibling` and `return` (parent). React walks this linked structure with a loop instead of recursion, so it can:
- **pause** work and give the browser a chance to handle input or paint,
- **resume** later,
- **assign priorities** (a keystroke is more urgent than rendering a search result list),
- **abandon** work that became outdated.

React keeps **two trees**: the `current` tree (what's on screen) and the `work-in-progress` tree being built. When rendering completes, React **commits** by swapping them (double buffering). The commit itself is synchronous and can't be interrupted, so the user never sees a half-updated UI.

> **In plain words:** the old React was a cook who, once started on a 50-dish order, couldn't answer the door until every dish was done. Fiber gives the cook a to-do list on index cards: do a few cards, check if someone's at the door (user input), answer it, then continue. If the order changes, throw away the unfinished cards. Guests only see the table when every dish is ready to serve.

### Concurrent rendering (React 18+)
Concurrency means React can prepare **several versions of the UI at once** and interrupt a render. It's not multi-threading: still one JS thread. It's enabled by `createRoot` but only kicks in for updates you mark as **non-urgent** (transitions) or features built on them (Suspense, `useDeferredValue`).

- **Urgent updates:** typing, clicking, pressing. Must feel instant.
- **Transition updates:** rendering the result of that input (filtering a big list, switching tabs, navigating). Can wait a few ms, can be interrupted by the next keystroke.

> **In plain words:** concurrent rendering is a chef who can drop the cake they're decorating to quickly hand you a glass of water, then go back to the cake. Or bin the cake entirely if you changed your order.

### `useTransition`
```tsx
function SearchPage({ allItems }: { allItems: Item[] }) {
  const [query, setQuery] = useState('');
  const [results, setResults] = useState(allItems);
  const [isPending, startTransition] = useTransition();

  const onChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    const q = e.target.value;
    setQuery(q);                                    // urgent: the input updates right away
    startTransition(() => {
      setResults(allItems.filter(i => i.name.includes(q)));   // non-urgent, interruptible
    });
  };

  return (
    <>
      <input value={query} onChange={onChange} />
      {isPending && <small>Updating…</small>}
      <ResultsList items={results} style={{ opacity: isPending ? 0.6 : 1 }} />
    </>
  );
}
```
- `startTransition` marks the state updates inside as low priority. If the user types again, React throws away the half-done render and starts with the new value.
- `isPending` lets you show a subtle hint instead of a spinner.
- Don't put **controlled input** updates inside a transition: the input would lag.
- With Suspense, a transition keeps the **old UI** visible instead of showing a fallback (used for tab switches and navigation).
- React 19: the function can be **async** (an "Action"), and `isPending` stays true until it finishes.

### `useDeferredValue`
Same idea, when you don't control the state update (for example, the value comes in as a prop):
```tsx
function Results({ query }: { query: string }) {
  const deferredQuery = useDeferredValue(query);   // lags behind during fast typing
  const isStale = query !== deferredQuery;
  const list = useMemo(() => bigFilter(deferredQuery), [deferredQuery]);
  return <div style={{ opacity: isStale ? 0.5 : 1 }}><List items={list} /></div>;
}
```
React first re-renders with the **old** deferred value (cheap, because the memoised list is reused), then renders the new value in the background. **The expensive child must be memoised** (`useMemo` or `React.memo`), or deferring achieves nothing.

| | `useTransition` | `useDeferredValue` |
|---|---|---|
| Wraps | The state **update** | A **value** |
| Use when | You own the setter | You receive the value as a prop or from a hook |
| Gives you | `isPending` | Compare `value !== deferred` for a stale hint |

**Debounce vs transition:** a debounce waits a fixed time even on a fast machine and always delays. A transition starts immediately and only yields when there's real work and new input. For network requests you still debounce (to avoid sending one per key); for expensive rendering, transitions are better.

### Automatic batching (React 18)
Covered in section 4: React 18 batches all updates in one task (timeouts, promises, native events) into one render, not just those in React event handlers. Opt out with `flushSync`. Requires `createRoot` (the legacy `ReactDOM.render` keeps the old behaviour).

### Tricky questions

**Q1. Is concurrent React multi-threaded?**
No. It's one thread doing work in small chunks and yielding to the browser between them (time slicing, about 5 ms chunks).

**Q2. Why can't the commit phase be interrupted?**
It changes the real DOM. Stopping halfway would show an inconsistent UI. Only the render phase (pure calculations) is interruptible.

**Q3. Why must render functions be pure for concurrent rendering to work?**
React may start rendering a component, throw the result away and render it again. Side effects in render would run multiple times or for UI that never appears.

**Q4. `useTransition` on a fetch: does it make the request faster?**
No. It changes **priority and what the user sees while waiting** (old UI plus `isPending` instead of a fallback). The network time is the same.

**Q5. What's "tearing", and how does `useSyncExternalStore` prevent it?**
In a concurrent render, an external store could change mid-render, so one part of the UI shows the old value and another the new. `useSyncExternalStore` forces a synchronous re-render if the store changes during a concurrent render, so all components see the same snapshot.

**Q6. Name the priority lanes React uses.**
Roughly: sync (discrete input like click and keypress), continuous input (scroll, mouse move), default, transition, idle and offscreen. Internally they're bitmask "lanes".

---

## 12. React 19

React 19 (stable December 2024; 19.1 and 19.2 in 2025) focuses on **async work, forms, and less boilerplate**.

### Actions
A function passed to a transition can be **async**. React calls these "Actions". During the action, `isPending` is true; errors go to the nearest error boundary; state updates after `await` are applied together when the action finishes.

```tsx
function UpdateName() {
  const [name, setName] = useState('');
  const [error, setError] = useState<string | null>(null);
  const [isPending, startTransition] = useTransition();

  const handleSubmit = () => {
    startTransition(async () => {
      const err = await updateName(name);
      if (err) { setError(err); return; }
      redirect('/profile');
    });
  };

  return (
    <>
      <input value={name} onChange={e => setName(e.target.value)} />
      <button onClick={handleSubmit} disabled={isPending}>Update</button>
      {error && <p>{error}</p>}
    </>
  );
}
```

**Form actions:** `<form action={fn}>` accepts a function. React calls it with the `FormData`, runs it as a transition, and **resets uncontrolled fields** after success.
```tsx
<form action={async (formData) => { await saveUser(formData.get('name') as string); }}>
  <input name="name" />
  <SubmitButton />
</form>
```

### `useFormStatus`
Reads the status of the **parent** `<form>`, without prop drilling. Must be in a component rendered inside the form.
```tsx
import { useFormStatus } from 'react-dom';

function SubmitButton() {
  const { pending } = useFormStatus();
  return <button type="submit" disabled={pending}>{pending ? 'Saving…' : 'Save'}</button>;
}
```

### `useActionState`
Combines an action, its result state and the pending flag.
```tsx
const [state, formAction, isPending] = useActionState(
  async (prevState: { error?: string; ok?: boolean }, formData: FormData) => {
    const email = formData.get('email') as string;
    if (!email.includes('@')) return { error: 'Invalid email' };
    await subscribe(email);
    return { ok: true };
  },
  {}                                   // initial state
);

return (
  <form action={formAction}>
    <input name="email" />
    <button disabled={isPending}>Subscribe</button>
    {state.error && <p role="alert">{state.error}</p>}
    {state.ok && <p>Thanks!</p>}
  </form>
);
```
(It was called `useFormState` in the canary versions.) Works with Server Actions too, and with progressive enhancement (the form can submit before JS loads).

### `useOptimistic`
Show the expected result immediately, and roll back automatically if the action fails.
```tsx
function Messages({ messages, send }: { messages: Msg[]; send: (text: string) => Promise<void> }) {
  const [optimistic, addOptimistic] = useOptimistic(
    messages,
    (current: Msg[], text: string) => [...current, { id: 'temp', text, sending: true }]
  );

  const action = async (formData: FormData) => {
    const text = formData.get('text') as string;
    addOptimistic(text);      // shows instantly
    await send(text);         // when it finishes, `messages` (the real state) takes over
  };

  return (
    <>
      {optimistic.map(m => <p key={m.id}>{m.text}{m.sending && ' (sending…)'}</p>)}
      <form action={action}><input name="text" /></form>
    </>
  );
}
```
The optimistic value lives only while the action is pending. When it ends, React shows the real `messages`; if `send` failed and the real state didn't change, the optimistic item simply disappears.

### `use()`
Reads a **promise** or a **context** during render.
```tsx
function Comments({ commentsPromise }: { commentsPromise: Promise<Comment[]> }) {
  const comments = use(commentsPromise);     // suspends until resolved; throws to the error boundary on reject
  return comments.map(c => <p key={c.id}>{c.text}</p>);
}

<Suspense fallback={<Spinner />}>
  <Comments commentsPromise={fetchComments(postId)} />
</Suspense>
```
- Unlike hooks, `use` **can be called conditionally** and in loops.
- `use(SomeContext)` works like `useContext` but can sit after an early return.
- Don't create the promise inside the same client component's render (a new promise every render means it suspends forever). Create it in a Server Component, a loader, or cache it.

### `ref` as a normal prop
```tsx
// React 19: no forwardRef needed
function TextInput({ ref, ...props }: React.ComponentProps<'input'>) {
  return <input ref={ref} {...props} />;
}
```
`forwardRef` still works but will be deprecated. Callback refs can return a **cleanup function**.

### Other React 19 changes
- `<Context value={...}>` as the provider (no `.Provider`).
- **Document metadata:** render `<title>`, `<meta>` and `<link>` anywhere; React hoists them into `<head>`.
- **Stylesheets and scripts:** `<link rel="stylesheet" precedence="default">` is deduplicated and ordered; async scripts deduplicated.
- **Resource preloading APIs:** `preload`, `preinit`, `prefetchDNS`, `preconnect` from `react-dom`.
- Better hydration error messages (one diff instead of many warnings); tolerates third-party extensions injecting tags.
- Custom elements (Web Components) fully supported.
- Removed: `propTypes` and `defaultProps` for function components (use default parameters), string refs, legacy context, `ReactDOM.render` and `hydrate` (use `createRoot`/`hydrateRoot`).
- **19.2:** `<Activity mode="hidden">` (keep a hidden subtree's state, like an offscreen tab), `useEffectEvent` (a stable function that reads the latest props and state, for use in effects), `cacheSignal`, and partial pre-rendering in React DOM.

### The React Compiler
A build-time Babel/SWC plugin (v1.0 stable since October 2025) that analyses components and **automatically memoises** them: values, callbacks and JSX. It's like adding `useMemo`/`useCallback`/`React.memo` everywhere they help, without the code.
- It relies on your code following the **rules of React** (pure render, no mutating props or state, rules of hooks). Code that breaks them is skipped. The ESLint plugin reports violations.
- Doesn't change how React works at runtime; it's an optimiser.
- Effect: fewer manual memos, fewer re-render bugs from unstable references.

### Server Components (RSC)
**React Server Components** run **only on the server** (at build time or per request). Their code is never sent to the browser. They render to a special serialised format (the RSC payload) that the client uses to build the UI, mixing in **Client Components** where interactivity is needed.

```tsx
// app/products/page.tsx (a Server Component by default in Next.js App Router)
import { db } from '@/lib/db';
import AddToCart from './AddToCart';

export default async function ProductsPage() {
  const products = await db.product.findMany();     // direct DB access, no API route needed
  return (
    <ul>
      {products.map(p => (
        <li key={p.id}>
          {p.name} <AddToCart productId={p.id} />    {/* interactive island */}
        </li>
      ))}
    </ul>
  );
}

// AddToCart.tsx
'use client';                                        // marks a Client Component boundary
import { useState } from 'react';
export default function AddToCart({ productId }: { productId: string }) {
  const [added, setAdded] = useState(false);
  return <button onClick={() => setAdded(true)}>{added ? 'Added' : 'Add to cart'}</button>;
}
```

| | Server Component | Client Component |
|---|---|---|
| Runs on | Server only | Server (for SSR) **and** browser |
| Can be `async` and `await` data | Yes | No (use `use()` or a library) |
| Hooks (`useState`, `useEffect`), event handlers, browser APIs | **No** | Yes |
| Access to DB, file system, secrets | Yes | No |
| Code in the JS bundle | **No** (zero bundle size) | Yes |

Rules:
- `'use client'` marks the **boundary**: that file and everything it imports become client code.
- A Server Component can render a Client Component and pass it **serialisable** props (no functions, except Server Actions).
- A Client Component **can't import** a Server Component, but it can receive one as `children`.
- **Server Actions / Server Functions:** `'use server'` functions that the client can call (often as a form `action`); React sends a POST to the server for you.

**Server Components vs SSR:** SSR renders client components to HTML on the server for a fast first paint, then **hydrates** them (all their code ships). RSC components never hydrate and ship no JS. They are complementary: Next.js uses both.

> **In plain words:** Server Components are like a restaurant kitchen: they cook the dish (fetch data, render) and send out the plate, but the recipe (code) never leaves the kitchen. Client Components are the salt shaker on your table: you need it in your hands to interact with the food.

### Tricky questions

**Q1. Can a Server Component use `useState`?**
No. No state, no effects, no event handlers, since it doesn't run in the browser. Move that part to a `'use client'` component.

**Q2. Is `'use server'` the way to mark Server Components?**
No. Server Components are the default (in frameworks that support RSC). `'use server'` marks **Server Functions** (actions) callable from the client. `'use client'` marks client boundaries.

**Q3. What's the difference between `useActionState` and `useFormStatus`?**
`useActionState` owns the action and returns its result state and pending flag. `useFormStatus` is read-only, used by children of a `<form>` to know whether that form is submitting.

**Q4. Why can `use()` be called inside an `if` but `useContext` can't?**
`use` doesn't store anything in the hook slot list; it reads a promise (tracked separately) or a context. So its position doesn't matter.

**Q5. Does the React Compiler make `useMemo` illegal?**
No. Existing memos keep working; the compiler just makes most of them unnecessary.

**Q6. What happens to `useOptimistic` state if the action throws?**
The action ends, the optimistic layer is dropped, and the UI shows the real state again (so the item disappears). The error goes to the error boundary unless you catch it.

---

## 13. SSR vs SSG vs CSR, hydration (Next.js basics)

### The rendering strategies

| | **CSR** (client-side rendering) | **SSR** (server-side rendering) | **SSG** (static site generation) | **ISR** (incremental static regeneration) |
|---|---|---|---|---|
| HTML built | In the browser, by JS | On the server, **per request** | At **build time** | At build time, then rebuilt in the background after N seconds or on demand |
| First paint | Slow (blank page until JS loads and runs) | Fast | Fastest (served from a CDN) | Fastest |
| Data freshness | Live | Live per request | As old as the last build | Fresh within the revalidate window |
| Server cost | None (static files) | Highest | None | Low |
| SEO | Weaker (crawlers must run JS) | Good | Good | Good |
| Good for | Dashboards behind login, internal tools (SBFE-style apps) | Personalised pages, search results, prices | Docs, blogs, marketing | E-commerce product pages, news |

**Streaming SSR** (React 18+): the server sends HTML in pieces. The shell goes first; parts wrapped in `<Suspense>` stream in as their data arrives, each with a fallback until then. Users see something quickly even if one part is slow.

### Hydration
SSR sends **HTML** so the user sees content quickly, but it isn't interactive: no event handlers are attached. **Hydration** is React running in the browser, rendering the same components, and **attaching** to the existing DOM (wiring up handlers and state) instead of creating it again.

```tsx
// Browser entry for an SSR app
import { hydrateRoot } from 'react-dom/client';
hydrateRoot(document.getElementById('root')!, <App />);
// vs a CSR app: createRoot(el).render(<App />)
```

> **In plain words:** SSR delivers a printed photo of the page: you can look at it right away, but tapping a button does nothing. Hydration is React walking in, matching every button in the photo to a real wire, and plugging them in. Until it's done, the page looks alive but isn't.

**Hydration mismatch:** the HTML React renders in the browser must match the server HTML. If it doesn't, React warns and (in 18+) may re-render that part on the client, losing the benefit. Common causes:
- `Date.now()`, `new Date().toLocaleString()`, `Math.random()` during render (different on server and client),
- `typeof window !== 'undefined'` branches that render different markup,
- reading `localStorage` during render,
- invalid HTML nesting (`<div>` inside `<p>`, `<a>` inside `<a>`), which the browser's parser "fixes",
- browser extensions injecting markup.

Fixes: render the client-only bit after mount (`useEffect` sets `mounted = true`, then render), `useSyncExternalStore` with a server snapshot, `suppressHydrationWarning` for one element (timestamps), `useId` for ids, or load the component client-only (`dynamic(() => import(...), { ssr: false })` in Next.js).

**Selective hydration** (React 18): with Suspense boundaries, React hydrates parts independently and **prioritises the part the user interacts with**.

**Cost of hydration:** all the component code still ships and runs. That's why "islands" (Astro) and Server Components (no hydration for server-only parts) exist. TTI (time to interactive) can lag behind FCP (first contentful paint).

### Next.js basics (App Router)
- **File-based routing:** `app/products/[id]/page.tsx` → `/products/123`. `layout.tsx` wraps child routes and keeps its state across navigation. `loading.tsx` = Suspense fallback; `error.tsx` = error boundary; `not-found.tsx`.
- **Components are Server Components by default**; add `'use client'` for interactivity.
- **Data fetching:** `await` in Server Components. Rendering mode follows from how you fetch:
  - static (SSG) by default when nothing dynamic is used,
  - `export const revalidate = 60` or `fetch(url, { next: { revalidate: 60 } })` → ISR,
  - using `cookies()`, `headers()`, or `cache: 'no-store'` → dynamic (SSR).
  - Next.js 15+/16 make caching more explicit (`'use cache'`, `cacheLife`).
- **Server Actions** for mutations (`'use server'`), then `revalidatePath`/`revalidateTag` to refresh data.
- **Route handlers** (`app/api/x/route.ts`) for REST endpoints.
- **Middleware** (edge) for auth redirects, rewrites, i18n.
- **Pages Router** (older): `getServerSideProps` (SSR), `getStaticProps` + `getStaticPaths` (SSG), `revalidate` (ISR).
- Built-ins: `next/image` (resizing, lazy load, modern formats), `next/font`, `next/link` (prefetches routes in view), metadata API.

### Tricky questions

**Q1. SSR page looks loaded but buttons don't respond for a few seconds. Why?**
The HTML arrived, but the JS hasn't finished downloading or hydrating. Reduce the JS (code splitting, Server Components), use selective hydration with Suspense, defer non-critical scripts.

**Q2. Why does `<p>{new Date().toLocaleTimeString()}</p>` warn in SSR?**
The server and client produce different strings (time passed, different time zones). Render it after mount, or use `suppressHydrationWarning` on that element.

**Q3. When would you choose CSR today?**
Apps behind a login where SEO doesn't matter and users stay a long time (admin panels, dashboards like SBFE's), or apps hosted as static files without a Node server.

**Q4. SSR vs Server Components in one sentence?**
SSR is about **when and where HTML is produced** for the first load (client components still hydrate); Server Components are about **which components never ship to the client at all**.

**Q5. What's TTFB, FCP, TTI and how does each strategy affect them?**
TTFB (time to first byte): SSG best, SSR worst (server work per request). FCP (first content): SSR/SSG good, CSR bad. TTI (interactive): depends on JS size; SSR can have good FCP but late TTI.

---

## 14. State management: Redux Toolkit vs Zustand vs Context vs React Query

### First, classify your state
| Kind | Examples | Where it belongs |
|---|---|---|
| **Local UI state** | Is the dropdown open, input text | `useState` in the component |
| **Shared client state** | Theme, sidebar collapsed, cart, wizard progress, auth user | Lifted state, Context, Zustand, Redux |
| **Server state** (a cache of data owned by the backend) | Users list, orders, products | **React Query / SWR / RTK Query** |
| **URL state** | Filters, page number, selected tab | The URL (search params): shareable, survives refresh |
| **Form state** | Field values, errors, touched | react-hook-form, or local state |

**Key point: server state is a cache, not app state.** It can go stale, needs refetching, deduplication, retries, invalidation after mutations, pagination. Putting API data in Redux means hand-writing all of that (loading flags, error flags, "is it stale?"). Since React Query and RTK Query exist, most apps have very little true global client state left.

### React Query (TanStack Query)
```tsx
const queryClient = new QueryClient();
<QueryClientProvider client={queryClient}><App /></QueryClientProvider>

function Users({ page }: { page: number }) {
  const { data, isPending, isError, error, isFetching } = useQuery({
    queryKey: ['users', page],                           // cache key: changes refetch
    queryFn: ({ signal }) => fetch(`/api/users?page=${page}`, { signal }).then(r => r.json()),
    staleTime: 30_000,                                   // fresh for 30 s, no refetch
    placeholderData: keepPreviousData,                   // keep old page visible while loading
  });
  // ...
}

function useAddUser() {
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (u: NewUser) => fetch('/api/users', { method: 'POST', body: JSON.stringify(u) }),
    onSuccess: () => qc.invalidateQueries({ queryKey: ['users'] }),   // refetch lists
  });
}
```
Concepts to name: query keys, `staleTime` vs `gcTime` (formerly `cacheTime`), background refetch on focus/reconnect, deduplication, retries with backoff, `invalidateQueries`, optimistic updates with `onMutate` + rollback in `onError`, `useInfiniteQuery`, prefetching, Suspense mode.

### Context (+ `useReducer`)
- Built in, no dependency.
- Fine for **low-frequency** global values (theme, user, locale, feature flags).
- No selectors: every consumer re-renders on any change. Becomes painful for frequently changing state shared by many components.
- No devtools or middleware.

### Zustand
```tsx
import { create } from 'zustand';

type CartState = {
  items: CartItem[];
  add: (item: CartItem) => void;
  remove: (id: string) => void;
};

export const useCart = create<CartState>()(set => ({
  items: [],
  add: item => set(s => ({ items: [...s.items, item] })),
  remove: id => set(s => ({ items: s.items.filter(i => i.id !== id) })),
}));

// Components subscribe to a slice and re-render only when it changes
const count = useCart(s => s.items.length);
const add = useCart(s => s.add);
```
- Tiny (~1 KB), no provider, no boilerplate, hooks-first, selectors built in.
- Middleware for persist (localStorage), devtools, immer.
- Can be used outside React (`useCart.getState()`).
- Less structure; large teams must agree on conventions.

### Redux Toolkit (RTK)
```tsx
const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [] as CartItem[] },
  reducers: {
    added(state, action: PayloadAction<CartItem>) { state.items.push(action.payload); },  // Immer: "mutating" is safe
    removed(state, action: PayloadAction<string>) { state.items = state.items.filter(i => i.id !== action.payload); },
  },
});

export const store = configureStore({ reducer: { cart: cartSlice.reducer } });
export type RootState = ReturnType<typeof store.getState>;

// In components
const count = useSelector((s: RootState) => s.cart.items.length);
const dispatch = useDispatch();
dispatch(cartSlice.actions.added(item));
```
- Strong conventions, great **devtools** (time travel, action log), middleware (thunks, listeners), very predictable data flow; good for large teams and complex client logic.
- **RTK Query** adds a React-Query-like server cache inside Redux.
- More concepts and code than Zustand. Old "Redux boilerplate" complaints are mostly about pre-RTK Redux.

### Comparison

| | Context | Zustand | Redux Toolkit | React Query |
|---|---|---|---|---|
| Purpose | Pass values down | Client state store | Client state store (+ RTK Query for server) | **Server state cache** |
| Re-render control | None (all consumers) | Selectors | Selectors | Per query |
| Boilerplate | Low | Very low | Medium | Low |
| Devtools | No | Yes (middleware) | Excellent | Yes |
| Best for | Theme, user, DI | Small-medium shared state | Large apps, complex flows, big teams | Any API data |

**A strong interview answer:** "I'd use React Query for anything from the API, URL params for filters and pagination, local state by default, Context for rarely changing globals, and Zustand (or Redux Toolkit in a large team that wants structure and devtools) only for the remaining shared client state."

Others to name: **Jotai** and **Recoil** (atomic state: many small atoms, components subscribe to the ones they use), **MobX** (observables, mutable style), **XState** (state machines, for complex flows like wizards and checkout).

### Tricky questions

**Q1. Why not keep API data in Redux?**
You'd re-implement caching, deduplication, staleness, refetching, retries and loading/error flags for every endpoint. React Query or RTK Query does it out of the box, and keeps Redux for true client state.

**Q2. Does Zustand need a Provider?**
No. The store is a module-level hook. (For SSR with per-request stores, people create stores in a context.)

**Q3. Can Context replace Redux?**
For low-frequency data, yes. For frequently updated state used by many components, Context lacks selectors, so it re-renders too much, and you lose devtools and middleware.

**Q4. Why does Redux require immutable updates, yet RTK lets you write `state.items.push()`?**
RTK uses Immer, which records your "mutations" on a draft and produces a new immutable object.

**Q5. `staleTime` vs `gcTime` in React Query?**
`staleTime`: how long data counts as fresh (no refetch on mount/focus). `gcTime`: how long **unused** data stays in the cache before being garbage-collected (default 5 minutes).

---

## 15. Long lists (virtualization), forms (react-hook-form), accessibility, testing with React Testing Library

### Long lists: virtualization
Rendering 10,000 rows creates 10,000+ DOM nodes: slow first render, slow scrolling, lots of memory. **Virtualization (windowing)** renders only the rows visible in the viewport (plus a few extra), and positions them inside a container that has the full height, so the scrollbar looks right.

```tsx
import { useVirtualizer } from '@tanstack/react-virtual';

function BigList({ rows }: { rows: Row[] }) {
  const parentRef = useRef<HTMLDivElement>(null);
  const virtualizer = useVirtualizer({
    count: rows.length,
    getScrollElement: () => parentRef.current,
    estimateSize: () => 36,      // row height guess (can measure dynamically)
    overscan: 5,                 // extra rows above/below for smooth scrolling
  });

  return (
    <div ref={parentRef} style={{ height: 500, overflow: 'auto' }}>
      <div style={{ height: virtualizer.getTotalSize(), position: 'relative' }}>
        {virtualizer.getVirtualItems().map(v => (
          <div key={v.key}
               style={{ position: 'absolute', top: 0, left: 0, width: '100%', transform: `translateY(${v.start}px)` }}>
            {rows[v.index].name}
          </div>
        ))}
      </div>
    </div>
  );
}
```

How it works by hand (fixed row height):
```tsx
const rowHeight = 36, viewport = 500;
const [scrollTop, setScrollTop] = useState(0);
const start = Math.floor(scrollTop / rowHeight);
const end = Math.min(rows.length, start + Math.ceil(viewport / rowHeight) + 1);
// render rows.slice(start, end), each at top = index * rowHeight, inside a div of height rows.length * rowHeight
```
Libraries: **TanStack Virtual**, **react-window**, react-virtuoso (variable heights made easy). Trade-offs: Ctrl+F can't find rows that aren't rendered, accessibility needs `aria-rowcount`/`aria-rowindex`, variable heights need measuring. Alternatives: pagination, infinite scroll (still grows the DOM unless also virtualized), CSS `content-visibility: auto`.

### Forms: react-hook-form
Why: controlled forms with `useState` re-render the whole form on every keystroke and need lots of code for errors, touched state and validation. **react-hook-form (RHF)** registers **uncontrolled** inputs via refs, so typing doesn't re-render the form, and it handles validation, errors, dirty/touched state and submission.

```tsx
import { useForm } from 'react-hook-form';
import { z } from 'zod';
import { zodResolver } from '@hookform/resolvers/zod';

const schema = z.object({
  email: z.string().email('Enter a valid email'),
  age: z.coerce.number().min(18, 'Must be 18+'),
  password: z.string().min(8),
  confirm: z.string(),
}).refine(d => d.password === d.confirm, { message: 'Passwords must match', path: ['confirm'] });

type FormValues = z.infer<typeof schema>;   // the type comes from the schema

function SignupForm() {
  const { register, handleSubmit, formState: { errors, isSubmitting }, reset } =
    useForm<FormValues>({ resolver: zodResolver(schema), mode: 'onBlur' });

  const onSubmit = async (data: FormValues) => { await api.signup(data); reset(); };

  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <label htmlFor="email">Email</label>
      <input id="email" {...register('email')} aria-invalid={!!errors.email} aria-describedby="email-err" />
      {errors.email && <p id="email-err" role="alert">{errors.email.message}</p>}

      <input type="number" {...register('age')} />
      {errors.age && <p role="alert">{errors.age.message}</p>}

      <input type="password" {...register('password')} />
      <input type="password" {...register('confirm')} />
      {errors.confirm && <p role="alert">{errors.confirm.message}</p>}

      <button disabled={isSubmitting}>Sign up</button>
    </form>
  );
}
```
Also know: `Controller` for controlled third-party inputs (date pickers, selects), `useFieldArray` for dynamic rows, `watch` (subscribes and re-renders) vs `getValues` (no re-render), `mode` (`onSubmit`, `onBlur`, `onChange`), sharing the zod schema with the backend. Alternatives: Formik (controlled, slower for big forms), React 19 form actions for simple forms.

### Accessibility (a11y)
What interviewers want to hear:
- **Semantic HTML first:** `<button>` (not `<div onClick>`), `<a href>` for navigation, `<nav>`, `<main>`, `<header>`, headings in order, `<ul>/<li>`, `<table>` for tabular data. A `<div onClick>` isn't focusable, has no role, and doesn't respond to Enter/Space.
- **Labels:** every input has a `<label htmlFor>` (or `aria-label`). Placeholder isn't a label. Use `useId` for ids.
- **Keyboard:** everything reachable with Tab, visible focus styles (`:focus-visible`), logical tab order, no `tabIndex` > 0. Modals trap focus and return it on close; Esc closes.
- **ARIA only when HTML can't express it:** `aria-expanded`, `aria-controls`, `aria-selected`, `role="tablist"`, `aria-live="polite"` for toasts and async results, `aria-invalid` + `aria-describedby` for errors, `aria-busy`. "No ARIA is better than bad ARIA."
- **Images:** meaningful `alt`; `alt=""` for decorative.
- **Colour:** contrast ratio at least 4.5:1 for text (WCAG AA); never colour alone to convey meaning (add an icon or text).
- **Route changes in SPAs:** move focus to the new page's heading or announce it.
- **Tools:** eslint-plugin-jsx-a11y, axe DevTools, Lighthouse, jest-axe, screen readers (NVDA, VoiceOver). Standard: WCAG 2.2 AA.

### Testing with React Testing Library (RTL)
Philosophy: **test behaviour the way a user experiences it**, not implementation details (no checking state or calling component methods). "The more your tests resemble the way your software is used, the more confidence they give you."

Query priority: `getByRole` (with `name`) > `getByLabelText` > `getByPlaceholderText` > `getByText` > `getByDisplayValue` > `getByAltText`/`getByTitle` > `getByTestId` (last resort).

| Variant | Not found | Found many | Async? | Use for |
|---|---|---|---|---|
| `getBy` | Throws | Throws | No | Elements that should be there |
| `queryBy` | Returns `null` | Throws | No | Asserting something is **absent** |
| `findBy` | Rejects (after waiting) | Throws | **Yes** (returns a promise) | Elements that **appear later** |
| `*AllBy` | | Returns array | | Lists |

```tsx
import { render, screen, waitFor } from '@testing-library/react';
import userEvent from '@testing-library/user-event';

test('searches and shows results', async () => {
  const user = userEvent.setup();
  jest.spyOn(global, 'fetch').mockResolvedValue({
    ok: true, json: async () => [{ id: 1, name: 'Alice' }],
  } as Response);

  render(<UserSearch />);

  await user.type(screen.getByRole('textbox', { name: /search users/i }), 'Al');
  await user.click(screen.getByRole('button', { name: /search/i }));

  expect(await screen.findByText('Alice')).toBeInTheDocument();     // waits for async render
  expect(screen.queryByText(/no results/i)).not.toBeInTheDocument();
  expect(fetch).toHaveBeenCalledWith(expect.stringContaining('q=Al'), expect.anything());
});
```
Good practices:
- `userEvent` over `fireEvent` (simulates real typing: focus, keydown, input, keyup).
- Mock the network at the boundary with **MSW** (Mock Service Worker) rather than mocking `fetch` per test.
- Wrap with providers through a custom `render` (QueryClient, Router, Theme).
- `act()` warnings mean a state update happened outside what the test waited for: await the `findBy` or `waitFor` for the final UI.
- `renderHook` for custom hooks; `jest.useFakeTimers()` for debounce.
- Testing pyramid: many unit/component tests (Jest/Vitest + RTL), fewer integration, a few E2E (Playwright/Cypress).

### Tricky questions

**Q1. `getBy` vs `queryBy` vs `findBy`?**
`getBy` throws if missing (use for things that must be there). `queryBy` returns `null` (use for "not present"). `findBy` is async and waits (use for things that appear after a fetch or timer).

**Q2. Why not test component state directly?**
It's an implementation detail. Refactoring from `useState` to `useReducer` would break tests though the behaviour is the same. Test what the user sees and does.

**Q3. Why does react-hook-form perform better than controlled forms?**
Inputs are uncontrolled; values live in the DOM and refs. Typing doesn't re-render the form component, only components subscribed to specific fields (via `watch`/`useWatch`) re-render.

**Q4. Virtualized list: the user can't Ctrl+F an off-screen row. Options?**
Provide a search/filter box, use pagination for that page, or render all rows with `content-visibility: auto` (browser skips rendering work for off-screen content but keeps it in the DOM).

**Q5. Why is `<div onClick>` an accessibility bug?**
It's not focusable, not announced as a button, and doesn't activate on Enter/Space. Use `<button>`; if you must use a div, add `role="button"`, `tabIndex={0}` and key handlers (which is why you just use `<button>`).

---

## 16. Micro-frontends and folder structure for large apps

### Micro-frontends
Splitting a large frontend into **independently built and deployed apps**, each owned by a team, composed into one experience. Microservices for the UI.

**Ways to compose:**
| Approach | How | Notes |
|---|---|---|
| **Module Federation** (Webpack 5, Rspack, Vite plugin) | A host app loads remote bundles at runtime and **shares** dependencies like React | Most common; runtime integration, shared singletons |
| **Build-time packages** | Each part is an npm package the shell imports | Simple, but deploying one part means redeploying the shell |
| **iframes** | Each app in a frame | Strong isolation; bad for UX, routing, accessibility, performance |
| **Web Components** | Each app exposes a custom element | Framework-agnostic |
| **Server/edge composition** | Server stitches HTML fragments (ESI, Podium) | Good for content sites |
| **single-spa** | Framework that mounts/unmounts apps by route | Mix frameworks |

```js
// webpack.config.js of the host (Module Federation)
new ModuleFederationPlugin({
  name: 'shell',
  remotes: { orders: 'orders@https://cdn.example.com/orders/remoteEntry.js' },
  shared: { react: { singleton: true, requiredVersion: '^19.0.0' }, 'react-dom': { singleton: true } },
});
// In the shell: const OrdersApp = lazy(() => import('orders/App'));
```
For the full step-by-step setup, how it works inside, and tricky questions, see **section 29**.

**When to use:** many teams (say 5+) on one product who keep blocking each other's releases; clear domain boundaries (checkout, search, account); different release cadences; migrating gradually from a legacy framework (strangler fig).

**When not to:** small teams, one product area, or when the real problem is a messy codebase (a well-structured monorepo fixes that more cheaply).

**Challenges to mention:**
- **Shared dependencies:** two copies of React break hooks ("Invalid hook call"); use singletons.
- **Consistent UI:** a shared design system package, versioned.
- **Communication between apps:** props from the shell, custom DOM events, a small shared event bus, the URL. Avoid shared global stores (they re-couple the apps).
- **Routing:** the shell owns top-level routes; each app owns its sub-routes.
- **Performance:** duplicate code, more requests; budget the bundle.
- **CSS isolation:** CSS modules, prefixes, Shadow DOM.
- **Testing and versioning contracts** between host and remotes; fallbacks when a remote fails to load (error boundary).

> **In plain words:** a micro-frontend site is a food court. Each stall (team) cooks and changes its menu on its own schedule, but they share the seating, the trays and the signage (shell, design system). It works when stalls don't need to share a kitchen.

### Folder structure for large apps
**Group by feature (domain), not by file type.** `components/`, `hooks/`, `utils/` at the top level doesn't scale: a change to "orders" touches ten folders.

```
src/
  app/                    # app shell: providers, router, store setup, global styles
    providers.tsx
    router.tsx
  features/               # one folder per business feature
    orders/
      api/                # queries and mutations (React Query hooks), API types
        useOrders.ts
      components/         # components used only by this feature
        OrderTable.tsx
        OrderTable.test.tsx
      hooks/
      model/              # types, zod schemas, state (slice or store), pure logic
      utils/
      index.ts            # public API of the feature: only export what others may use
    auth/
    onboarding/
  shared/                 # reused across features, no business logic
    ui/                   # design system: Button, Modal, Table, Input
    hooks/                # useDebounce, useMediaQuery
    lib/                  # api client, date helpers, logger
    types/
  pages/ or routes/       # thin route components that compose features
  assets/
```
Rules that make it work:
- **Features don't import each other's internals**; only through the feature's `index.ts`. Enforce with ESLint (`import/no-restricted-paths`, or the **Feature-Sliced Design** layer rules).
- **Dependencies point one way:** `app → pages → features → shared`. `shared` never imports from `features`.
- **Co-locate** tests, styles and stories next to the component.
- Absolute imports with path aliases (`@/features/orders`).
- In a monorepo (Nx, Turborepo, pnpm workspaces), shared UI and utilities become packages: `packages/ui`, `packages/config`, `apps/web`, `apps/admin`.

The SBFE project is a practical example: `Scripts/Components` (shared UI: Table, Modal, Wizards), `Scripts/Pages` (per-page entry points), `Scripts/Hooks`, `Scripts/Models`, with the onboarding feature grouping its steps, mappers, utils and tests together under `Components/Onboarding/`.

### Tricky questions

**Q1. Two micro-frontends each bundle React. What breaks?**
Hooks fail ("Invalid hook call") when a component from one copy uses hooks inside a tree rendered by another copy, and contexts don't cross copies. Mark React as a shared singleton.

**Q2. How do micro-frontends talk to each other?**
Prefer loose coupling: URL/query params, props from the shell, custom browser events (`window.dispatchEvent(new CustomEvent('cart:add', { detail }))`), or a tiny pub/sub. Avoid sharing a Redux store across them.

**Q3. Monorepo vs micro-frontends?**
A monorepo is about **code organisation** (one repo, shared tooling, atomic changes). Micro-frontends are about **runtime and deployment independence**. You can have micro-frontends in a monorepo.

**Q4. Feature folders vs type folders: argue it.**
Feature folders keep everything for one change in one place, make ownership clear, and let you delete a feature by deleting a folder. Type folders are fine for tiny apps but spread every change across the tree.

---

# MACHINE CODING

## 17. Full working solutions

How to run a 60–90 minute machine-coding round:
1. **Clarify** (2–5 min): requirements, edge cases, what "done" means, styling expectations, whether to use libraries.
2. **Plan the state and components out loud**: what's state, what's derived, which component owns it.
3. **Get a working version first**, then handle edge cases (empty, loading, error), keyboard and accessibility, then polish.
4. **Talk while you code**; mention what you'd add with more time (tests, virtualization, caching).

All components below are self-contained React + TypeScript. Styling is minimal (inline or class names) so the logic is easy to read.

---

### 17.1 Autocomplete with debounce and caching

Requirements: fetch suggestions as the user types, debounced; cache results per query; ignore out-of-order responses; keyboard navigation (↑ ↓ Enter Esc); highlight the match; accessible combobox.

```tsx
import { useEffect, useId, useRef, useState } from 'react';

type Suggestion = { id: string; label: string };

// Module-level cache shared by all instances (could also be a Map in a ref, or React Query)
const cache = new Map<string, Suggestion[]>();

async function fetchSuggestions(q: string, signal: AbortSignal): Promise<Suggestion[]> {
  const res = await fetch(`/api/search?q=${encodeURIComponent(q)}`, { signal });
  if (!res.ok) throw new Error(`HTTP ${res.status}`);
  return res.json();
}

function useDebounce<T>(value: T, delay: number) {
  const [d, setD] = useState(value);
  useEffect(() => {
    const id = setTimeout(() => setD(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);
  return d;
}

function Highlight({ text, query }: { text: string; query: string }) {
  const i = text.toLowerCase().indexOf(query.toLowerCase());
  if (!query || i === -1) return <>{text}</>;
  return <>{text.slice(0, i)}<mark>{text.slice(i, i + query.length)}</mark>{text.slice(i + query.length)}</>;
}

export function Autocomplete({ onSelect }: { onSelect: (s: Suggestion) => void }) {
  const [query, setQuery] = useState('');
  const [items, setItems] = useState<Suggestion[]>([]);
  const [open, setOpen] = useState(false);
  const [active, setActive] = useState(-1);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);
  const debounced = useDebounce(query.trim(), 300);
  const listId = useId();

  useEffect(() => {
    if (debounced.length < 2) { setItems([]); return; }

    const cached = cache.get(debounced);
    if (cached) { setItems(cached); setActive(-1); return; }   // cache hit: no request

    const controller = new AbortController();                  // cancels stale requests
    setLoading(true);
    setError(null);
    fetchSuggestions(debounced, controller.signal)
      .then(data => {
        cache.set(debounced, data);
        setItems(data);
        setActive(-1);
      })
      .catch(e => { if (e.name !== 'AbortError') setError('Could not load suggestions'); })
      .finally(() => { if (!controller.signal.aborted) setLoading(false); });

    return () => controller.abort();
  }, [debounced]);

  const choose = (s: Suggestion) => {
    setQuery(s.label);
    setOpen(false);
    onSelect(s);
  };

  const onKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (!open && e.key === 'ArrowDown') { setOpen(true); return; }
    switch (e.key) {
      case 'ArrowDown': e.preventDefault(); setActive(a => Math.min(a + 1, items.length - 1)); break;
      case 'ArrowUp':   e.preventDefault(); setActive(a => Math.max(a - 1, 0)); break;
      case 'Enter':     if (active >= 0 && items[active]) { e.preventDefault(); choose(items[active]); } break;
      case 'Escape':    setOpen(false); break;
    }
  };

  const showList = open && debounced.length >= 2;

  return (
    <div style={{ position: 'relative', width: 320 }}>
      <input
        role="combobox"
        aria-expanded={showList}
        aria-controls={listId}
        aria-autocomplete="list"
        aria-activedescendant={active >= 0 ? `${listId}-${active}` : undefined}
        value={query}
        placeholder="Search…"
        onChange={e => { setQuery(e.target.value); setOpen(true); }}
        onKeyDown={onKeyDown}
        onFocus={() => setOpen(true)}
        onBlur={() => setTimeout(() => setOpen(false), 100)}   // let a click on an option land first
      />
      {showList && (
        <ul id={listId} role="listbox" style={{ position: 'absolute', width: '100%', margin: 0, padding: 0, listStyle: 'none', border: '1px solid #ccc', background: '#fff' }}>
          {loading && <li>Loading…</li>}
          {error && <li role="alert">{error}</li>}
          {!loading && !error && items.length === 0 && <li>No results</li>}
          {items.map((s, i) => (
            <li
              key={s.id}
              id={`${listId}-${i}`}
              role="option"
              aria-selected={i === active}
              onMouseDown={e => e.preventDefault()}      // keep focus on the input
              onClick={() => choose(s)}
              onMouseEnter={() => setActive(i)}
              style={{ padding: 6, background: i === active ? '#eef' : undefined, cursor: 'pointer' }}
            >
              <Highlight text={s.label} query={debounced} />
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}
```
Talk points: the debounce cuts requests; the cache makes backspacing instant; `AbortController` prevents an old slow response from replacing a newer one; the minimum length avoids searching for "a"; production would add a cache size limit (LRU) and TTL, or use React Query with `queryKey: ['search', q]` and `staleTime`.

---

### 17.2 Infinite scroll (IntersectionObserver)

Load the next page when a sentinel element at the bottom becomes visible.

```tsx
import { useCallback, useEffect, useRef, useState } from 'react';

type Post = { id: number; title: string };
const PAGE_SIZE = 20;

async function fetchPosts(page: number): Promise<Post[]> {
  const res = await fetch(`/api/posts?page=${page}&limit=${PAGE_SIZE}`);
  if (!res.ok) throw new Error('Failed');
  return res.json();
}

export function InfiniteFeed() {
  const [posts, setPosts] = useState<Post[]>([]);
  const [page, setPage] = useState(1);
  const [hasMore, setHasMore] = useState(true);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(false);
  const loadingRef = useRef(false);          // sync guard: state updates aren't immediate
  const sentinelRef = useRef<HTMLDivElement>(null);

  const loadMore = useCallback(async () => {
    if (loadingRef.current || !hasMore) return;
    loadingRef.current = true;
    setLoading(true);
    setError(false);
    try {
      const next = await fetchPosts(page);
      setPosts(p => [...p, ...next]);
      setPage(p => p + 1);
      if (next.length < PAGE_SIZE) setHasMore(false);
    } catch {
      setError(true);
    } finally {
      loadingRef.current = false;
      setLoading(false);
    }
  }, [page, hasMore]);

  useEffect(() => {
    const el = sentinelRef.current;
    if (!el) return;
    const observer = new IntersectionObserver(
      entries => { if (entries[0].isIntersecting) loadMore(); },
      { rootMargin: '200px' }               // start loading 200px before the bottom
    );
    observer.observe(el);
    return () => observer.disconnect();     // re-created when loadMore changes
  }, [loadMore]);

  return (
    <div>
      {posts.map(p => <article key={p.id} style={{ padding: 16, borderBottom: '1px solid #eee' }}>{p.title}</article>)}
      {loading && <p>Loading…</p>}
      {error && <button onClick={loadMore}>Retry</button>}
      {!hasMore && <p>You're all caught up.</p>}
      {hasMore && !error && <div ref={sentinelRef} style={{ height: 1 }} />}
    </div>
  );
}
```
Talk points: why IntersectionObserver beats a scroll listener (no work on every scroll event, no layout reads); the ref guard against double loading (the observer can fire twice before `loading` state updates); cursor-based pagination on the API (`?after=lastId`) so new posts don't cause duplicates; for very long feeds, combine with virtualization; keep a "Load more" button for accessibility and for users who want to reach the footer.

---

### 17.3 Pagination

Client-side version (data already loaded) with page numbers and ellipses; the server-side version just passes `page` to the API.

```tsx
import { useMemo, useState } from 'react';

function getPageNumbers(current: number, total: number, siblings = 1): (number | '…')[] {
  const totalShown = siblings * 2 + 5;                    // first, last, current, 2 siblings, 2 ellipses
  if (total <= totalShown) return Array.from({ length: total }, (_, i) => i + 1);

  const left = Math.max(current - siblings, 1);
  const right = Math.min(current + siblings, total);
  const showLeftDots = left > 2;
  const showRightDots = right < total - 1;

  if (!showLeftDots && showRightDots) {
    const count = 3 + 2 * siblings;
    return [...Array.from({ length: count }, (_, i) => i + 1), '…', total];
  }
  if (showLeftDots && !showRightDots) {
    const count = 3 + 2 * siblings;
    return [1, '…', ...Array.from({ length: count }, (_, i) => total - count + i + 1)];
  }
  return [1, '…', ...Array.from({ length: right - left + 1 }, (_, i) => left + i), '…', total];
}

type PaginationProps = { page: number; totalPages: number; onChange: (p: number) => void };

export function Pagination({ page, totalPages, onChange }: PaginationProps) {
  if (totalPages <= 1) return null;
  const pages = getPageNumbers(page, totalPages);
  return (
    <nav aria-label="Pagination" style={{ display: 'flex', gap: 4 }}>
      <button onClick={() => onChange(page - 1)} disabled={page === 1} aria-label="Previous page">‹</button>
      {pages.map((p, i) =>
        p === '…' ? (
          <span key={`dots-${i}`} aria-hidden>…</span>
        ) : (
          <button
            key={p}
            onClick={() => onChange(p)}
            aria-current={p === page ? 'page' : undefined}
            style={{ fontWeight: p === page ? 'bold' : undefined }}
          >
            {p}
          </button>
        )
      )}
      <button onClick={() => onChange(page + 1)} disabled={page === totalPages} aria-label="Next page">›</button>
    </nav>
  );
}

// Usage with client-side data
export function UserList({ users }: { users: { id: string; name: string }[] }) {
  const [page, setPage] = useState(1);
  const pageSize = 10;
  const totalPages = Math.ceil(users.length / pageSize);
  const visible = useMemo(() => users.slice((page - 1) * pageSize, page * pageSize), [users, page]);

  return (
    <>
      <ul>{visible.map(u => <li key={u.id}>{u.name}</li>)}</ul>
      <Pagination page={page} totalPages={totalPages} onChange={setPage} />
    </>
  );
}
```
Talk points: put `page` in the URL (`?page=3`) so it's shareable and survives refresh; reset to page 1 when filters change; server-side pagination: offset vs cursor (keyset) and why cursor is better for large or changing data; keep the previous page visible while the next loads (`keepPreviousData`).

---

### 17.4 Data table with sort and filter

```tsx
import { useMemo, useState } from 'react';

type Column<T> = {
  key: keyof T;
  header: string;
  sortable?: boolean;
  render?: (row: T) => React.ReactNode;
};
type SortState<T> = { key: keyof T; dir: 'asc' | 'desc' } | null;

export function DataTable<T extends { id: string | number }>({ rows, columns }: { rows: T[]; columns: Column<T>[] }) {
  const [sort, setSort] = useState<SortState<T>>(null);
  const [filter, setFilter] = useState('');

  const filtered = useMemo(() => {
    const q = filter.trim().toLowerCase();
    if (!q) return rows;
    return rows.filter(r => columns.some(c => String(r[c.key] ?? '').toLowerCase().includes(q)));
  }, [rows, columns, filter]);

  const sorted = useMemo(() => {
    if (!sort) return filtered;
    const { key, dir } = sort;
    return [...filtered].sort((a, b) => {                 // copy: never sort props in place
      const av = a[key], bv = b[key];
      if (av == null) return 1;                            // nulls last
      if (bv == null) return -1;
      const cmp = typeof av === 'number' && typeof bv === 'number'
        ? av - bv
        : String(av).localeCompare(String(bv), undefined, { numeric: true, sensitivity: 'base' });
      return dir === 'asc' ? cmp : -cmp;
    });
  }, [filtered, sort]);

  const toggleSort = (key: keyof T) =>
    setSort(s => (!s || s.key !== key ? { key, dir: 'asc' } : s.dir === 'asc' ? { key, dir: 'desc' } : null));  // asc → desc → none

  return (
    <div>
      <input placeholder="Filter…" value={filter} onChange={e => setFilter(e.target.value)} aria-label="Filter rows" />
      <table>
        <thead>
          <tr>
            {columns.map(c => {
              const dir = sort?.key === c.key ? sort.dir : null;
              return (
                <th key={String(c.key)} aria-sort={dir === 'asc' ? 'ascending' : dir === 'desc' ? 'descending' : 'none'}>
                  {c.sortable ? (
                    <button onClick={() => toggleSort(c.key)}>
                      {c.header} {dir === 'asc' ? '▲' : dir === 'desc' ? '▼' : '↕'}
                    </button>
                  ) : c.header}
                </th>
              );
            })}
          </tr>
        </thead>
        <tbody>
          {sorted.length === 0 ? (
            <tr><td colSpan={columns.length}>No matching rows</td></tr>
          ) : (
            sorted.map(r => (
              <tr key={r.id}>
                {columns.map(c => <td key={String(c.key)}>{c.render ? c.render(r) : String(r[c.key] ?? '')}</td>)}
              </tr>
            ))
          )}
        </tbody>
      </table>
      <small>{sorted.length} of {rows.length} rows</small>
    </div>
  );
}

// Usage
type Emp = { id: number; name: string; dept: string; salary: number };
<DataTable<Emp>
  rows={employees}
  columns={[
    { key: 'name', header: 'Name', sortable: true },
    { key: 'dept', header: 'Department', sortable: true },
    { key: 'salary', header: 'Salary', sortable: true, render: e => e.salary.toLocaleString() },
  ]}
/>
```
Talk points: generic component typed by row; sorting a **copy**; derived data with `useMemo` (never stored in state); debounce the filter input or use `useDeferredValue` for large data; for huge data, sort/filter/paginate on the server; add column filters, selection with checkboxes, pagination and virtualization; TanStack Table for production.

---

### 17.5 Modal (portal, focus trap, Esc)

```tsx
import { useEffect, useId, useRef } from 'react';
import { createPortal } from 'react-dom';

type ModalProps = { open: boolean; onClose: () => void; title: string; children: React.ReactNode };

const FOCUSABLE = 'a[href], button:not([disabled]), textarea, input, select, [tabindex]:not([tabindex="-1"])';

export function Modal({ open, onClose, title, children }: ModalProps) {
  const dialogRef = useRef<HTMLDivElement>(null);
  const titleId = useId();

  useEffect(() => {
    if (!open) return;
    const previouslyFocused = document.activeElement as HTMLElement | null;
    const dialog = dialogRef.current!;
    const first = dialog.querySelector<HTMLElement>(FOCUSABLE);
    (first ?? dialog).focus();                         // move focus into the modal

    const onKeyDown = (e: KeyboardEvent) => {
      if (e.key === 'Escape') { e.stopPropagation(); onClose(); return; }
      if (e.key !== 'Tab') return;
      const nodes = Array.from(dialog.querySelectorAll<HTMLElement>(FOCUSABLE));
      if (nodes.length === 0) { e.preventDefault(); return; }
      const firstEl = nodes[0], lastEl = nodes[nodes.length - 1];
      if (e.shiftKey && document.activeElement === firstEl) { e.preventDefault(); lastEl.focus(); }   // wrap backwards
      else if (!e.shiftKey && document.activeElement === lastEl) { e.preventDefault(); firstEl.focus(); } // wrap forwards
    };

    document.addEventListener('keydown', onKeyDown);
    const prevOverflow = document.body.style.overflow;
    document.body.style.overflow = 'hidden';            // lock background scroll

    return () => {
      document.removeEventListener('keydown', onKeyDown);
      document.body.style.overflow = prevOverflow;
      previouslyFocused?.focus();                       // give focus back to the trigger
    };
  }, [open, onClose]);

  if (!open) return null;

  return createPortal(
    <div
      onMouseDown={e => { if (e.target === e.currentTarget) onClose(); }}   // click on the backdrop closes
      style={{ position: 'fixed', inset: 0, background: 'rgba(0,0,0,.5)', display: 'grid', placeItems: 'center' }}
    >
      <div
        ref={dialogRef}
        role="dialog"
        aria-modal="true"
        aria-labelledby={titleId}
        tabIndex={-1}
        style={{ background: '#fff', padding: 24, borderRadius: 8, minWidth: 320 }}
      >
        <h2 id={titleId}>{title}</h2>
        {children}
        <button onClick={onClose} aria-label="Close">×</button>
      </div>
    </div>,
    document.body
  );
}

// Usage
function Demo() {
  const [open, setOpen] = useState(false);
  const close = useCallback(() => setOpen(false), []);   // stable, so the effect doesn't re-run
  return (
    <>
      <button onClick={() => setOpen(true)}>Delete account</button>
      <Modal open={open} onClose={close} title="Are you sure?">
        <p>This cannot be undone.</p>
        <button onClick={close}>Cancel</button>
        <button onClick={() => { deleteAccount(); close(); }}>Delete</button>
      </Modal>
    </>
  );
}
```
Talk points: portal escapes `overflow`/`z-index`; `role="dialog"` + `aria-modal` + `aria-labelledby`; focus moves in, is trapped, and returns to the trigger; Esc and backdrop close; scroll lock; `mousedown` on the backdrop (so dragging a text selection out of the dialog doesn't close it). Modern alternative: the native `<dialog>` element with `showModal()` gives focus trapping, Esc and the backdrop for free, and the `inert` attribute on the rest of the page.

---

### 17.6 Tabs

```tsx
import { useId, useRef, useState } from 'react';

type Tab = { id: string; label: string; content: React.ReactNode; disabled?: boolean };

export function Tabs({ tabs, defaultId }: { tabs: Tab[]; defaultId?: string }) {
  const [activeId, setActiveId] = useState(defaultId ?? tabs[0]?.id);
  const baseId = useId();
  const tabRefs = useRef<(HTMLButtonElement | null)[]>([]);

  const enabled = tabs.filter(t => !t.disabled);

  const onKeyDown = (e: React.KeyboardEvent, index: number) => {
    const current = enabled.findIndex(t => t.id === tabs[index].id);
    let next = -1;
    if (e.key === 'ArrowRight') next = (current + 1) % enabled.length;
    if (e.key === 'ArrowLeft') next = (current - 1 + enabled.length) % enabled.length;
    if (e.key === 'Home') next = 0;
    if (e.key === 'End') next = enabled.length - 1;
    if (next === -1) return;
    e.preventDefault();
    const target = enabled[next];
    setActiveId(target.id);
    tabRefs.current[tabs.indexOf(target)]?.focus();
  };

  return (
    <div>
      <div role="tablist" aria-label="Sections" style={{ display: 'flex', gap: 4 }}>
        {tabs.map((t, i) => {
          const selected = t.id === activeId;
          return (
            <button
              key={t.id}
              ref={el => { tabRefs.current[i] = el; }}
              role="tab"
              id={`${baseId}-tab-${t.id}`}
              aria-selected={selected}
              aria-controls={`${baseId}-panel-${t.id}`}
              tabIndex={selected ? 0 : -1}                 // roving tabindex: only the active tab is in the Tab order
              disabled={t.disabled}
              onClick={() => setActiveId(t.id)}
              onKeyDown={e => onKeyDown(e, i)}
              style={{ borderBottom: selected ? '2px solid blue' : '2px solid transparent' }}
            >
              {t.label}
            </button>
          );
        })}
      </div>
      {tabs.map(t => (
        <div
          key={t.id}
          role="tabpanel"
          id={`${baseId}-panel-${t.id}`}
          aria-labelledby={`${baseId}-tab-${t.id}`}
          hidden={t.id !== activeId}                       // keep panels mounted (state kept); or render only the active one
          tabIndex={0}
        >
          {t.content}
        </div>
      ))}
    </div>
  );
}
```
Talk points: WAI-ARIA tabs pattern (roles, `aria-selected`, arrow keys, roving tabindex); trade-off of keeping hidden panels mounted (keeps their state, costs memory) vs rendering only the active one (lazy, loses state); sync the active tab to the URL; a compound-component API (`<Tabs><Tabs.List><Tabs.Tab/></Tabs.List><Tabs.Panel/></Tabs>`) built with Context is a common follow-up.

---

### 17.7 Accordion

```tsx
import { useId, useState } from 'react';

type Item = { id: string; title: string; content: React.ReactNode };

export function Accordion({ items, allowMultiple = false }: { items: Item[]; allowMultiple?: boolean }) {
  const [openIds, setOpenIds] = useState<Set<string>>(new Set());
  const baseId = useId();

  const toggle = (id: string) =>
    setOpenIds(prev => {
      const next = new Set(allowMultiple ? prev : []);   // single mode: close the others
      if (prev.has(id)) next.delete(id); else next.add(id);
      return next;                                        // a new Set, so React sees a change
    });

  return (
    <div>
      {items.map(item => {
        const open = openIds.has(item.id);
        const headerId = `${baseId}-h-${item.id}`;
        const panelId = `${baseId}-p-${item.id}`;
        return (
          <div key={item.id} style={{ borderBottom: '1px solid #ddd' }}>
            <h3 style={{ margin: 0 }}>
              <button
                id={headerId}
                aria-expanded={open}
                aria-controls={panelId}
                onClick={() => toggle(item.id)}
                style={{ width: '100%', textAlign: 'left', padding: 12 }}
              >
                {item.title} <span aria-hidden>{open ? '−' : '+'}</span>
              </button>
            </h3>
            <div id={panelId} role="region" aria-labelledby={headerId} hidden={!open} style={{ padding: 12 }}>
              {item.content}
            </div>
          </div>
        );
      })}
    </div>
  );
}
```
Talk points: a `Set` in state must be **replaced**, not mutated; single vs multiple open; headings wrap buttons for screen readers; animate height with CSS `grid-template-rows: 0fr → 1fr` or `<details>/<summary>` for a no-JS version.

---

### 17.8 Star rating

```tsx
import { useState } from 'react';

type StarRatingProps = { value: number; onChange?: (v: number) => void; max?: number; readOnly?: boolean };

export function StarRating({ value, onChange, max = 5, readOnly = false }: StarRatingProps) {
  const [hover, setHover] = useState<number | null>(null);
  const display = hover ?? value;

  const onKeyDown = (e: React.KeyboardEvent) => {
    if (readOnly || !onChange) return;
    if (e.key === 'ArrowRight' || e.key === 'ArrowUp') { e.preventDefault(); onChange(Math.min(max, value + 1)); }
    if (e.key === 'ArrowLeft' || e.key === 'ArrowDown') { e.preventDefault(); onChange(Math.max(1, value - 1)); }
  };

  return (
    <div
      role="slider"
      aria-label="Rating"
      aria-valuemin={0}
      aria-valuemax={max}
      aria-valuenow={value}
      aria-valuetext={`${value} out of ${max} stars`}
      aria-readonly={readOnly}
      tabIndex={readOnly ? -1 : 0}
      onKeyDown={onKeyDown}
      onMouseLeave={() => setHover(null)}
      style={{ display: 'inline-flex', fontSize: 28, cursor: readOnly ? 'default' : 'pointer' }}
    >
      {Array.from({ length: max }, (_, i) => {
        const star = i + 1;
        return (
          <span
            key={star}
            onMouseEnter={() => !readOnly && setHover(star)}
            onClick={() => !readOnly && onChange?.(star === value ? 0 : star)}   // click the same star again to clear
            style={{ color: star <= display ? '#f5a623' : '#ccc' }}
            aria-hidden
          >
            ★
          </span>
        );
      })}
    </div>
  );
}

// Usage
const [rating, setRating] = useState(3);
<StarRating value={rating} onChange={setRating} />
```
Talk points: controlled component (value from the parent); hover preview kept separate from the committed value; keyboard support; follow-ups: half stars (compare the mouse X with the star's middle using `getBoundingClientRect`), or a radio-group implementation (`<input type="radio">` per star) which is accessible by default.

---

### 17.9 OTP input

Requirements: N boxes, one digit each, auto-advance, Backspace goes back, arrow keys move, paste fills all boxes, call `onComplete` when full.

```tsx
import { useRef, useState } from 'react';

type OtpProps = { length?: number; onComplete: (code: string) => void };

export function OtpInput({ length = 6, onComplete }: OtpProps) {
  const [values, setValues] = useState<string[]>(() => Array(length).fill(''));
  const inputs = useRef<(HTMLInputElement | null)[]>([]);

  const focus = (i: number) => inputs.current[Math.max(0, Math.min(length - 1, i))]?.focus();

  const update = (next: string[]) => {
    setValues(next);
    if (next.every(v => v !== '')) onComplete(next.join(''));
  };

  const handleChange = (i: number, raw: string) => {
    const digit = raw.replace(/\D/g, '').slice(-1);    // keep only the last typed digit
    if (!digit) return;
    const next = [...values];
    next[i] = digit;
    update(next);
    if (i < length - 1) focus(i + 1);
  };

  const handleKeyDown = (i: number, e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === 'Backspace') {
      e.preventDefault();
      const next = [...values];
      if (next[i]) { next[i] = ''; setValues(next); }   // clear this box
      else if (i > 0) { next[i - 1] = ''; setValues(next); focus(i - 1); }   // or go back and clear
    }
    if (e.key === 'ArrowLeft') { e.preventDefault(); focus(i - 1); }
    if (e.key === 'ArrowRight') { e.preventDefault(); focus(i + 1); }
  };

  const handlePaste = (e: React.ClipboardEvent<HTMLInputElement>) => {
    e.preventDefault();
    const digits = e.clipboardData.getData('text').replace(/\D/g, '').slice(0, length).split('');
    if (digits.length === 0) return;
    const next = Array(length).fill('').map((_, i) => digits[i] ?? '');
    update(next);
    focus(digits.length);                               // focus the next empty box (or the last)
  };

  return (
    <div style={{ display: 'flex', gap: 8 }} role="group" aria-label="One-time code">
      {values.map((v, i) => (
        <input
          key={i}                                       // fixed-length list that never reorders: index key is fine
          ref={el => { inputs.current[i] = el; }}
          value={v}
          inputMode="numeric"
          autoComplete={i === 0 ? 'one-time-code' : 'off'}   // lets iOS/Android autofill from SMS
          maxLength={1}
          aria-label={`Digit ${i + 1}`}
          onChange={e => handleChange(i, e.target.value)}
          onKeyDown={e => handleKeyDown(i, e)}
          onPaste={handlePaste}
          onFocus={e => e.target.select()}
          style={{ width: 40, height: 48, textAlign: 'center', fontSize: 24 }}
        />
      ))}
    </div>
  );
}
```
Talk points: refs array for focus control; paste handling; `inputMode="numeric"` for the mobile keypad; `autocomplete="one-time-code"`; why the index key is acceptable here (static, never reordered); alternative: a single hidden input with visual boxes (simpler autofill and paste).

---

### 17.10 Progress bar

Two versions: a controlled bar, and one that animates from 0 to 100 over a duration (a common prompt: "render N progress bars that fill one after another / with a concurrency limit").

```tsx
import { useEffect, useState } from 'react';

export function ProgressBar({ value, max = 100, label }: { value: number; max?: number; label?: string }) {
  const pct = Math.min(100, Math.max(0, (value / max) * 100));
  return (
    <div
      role="progressbar"
      aria-valuemin={0}
      aria-valuemax={max}
      aria-valuenow={Math.round(value)}
      aria-label={label ?? 'Progress'}
      style={{ background: '#eee', height: 20, borderRadius: 10, overflow: 'hidden', width: 300 }}
    >
      <div
        style={{
          height: '100%',
          background: pct === 100 ? 'green' : 'steelblue',
          transform: `translateX(${pct - 100}%)`,      // transform animates on the GPU, no layout per frame
          transition: 'transform 200ms linear',
        }}
      />
    </div>
  );
}

// Self-filling bar: goes 0 → 100 in `duration` ms, then calls onDone
export function AutoProgress({ duration = 2000, onDone }: { duration?: number; onDone?: () => void }) {
  const [value, setValue] = useState(0);

  useEffect(() => {
    let frame: number;
    const start = performance.now();
    const tick = (now: number) => {
      const pct = Math.min(100, ((now - start) / duration) * 100);
      setValue(pct);
      if (pct < 100) frame = requestAnimationFrame(tick);
      else onDone?.();
    };
    frame = requestAnimationFrame(tick);
    return () => cancelAnimationFrame(frame);
  }, [duration]);   // onDone deliberately left out: we only want one run per bar

  return <ProgressBar value={value} />;
}

// Follow-up: "Add bar" button; at most 3 bars fill at the same time, the rest wait
export function ProgressQueue({ limit = 3 }: { limit?: number }) {
  const [bars, setBars] = useState<{ id: number; done: boolean }[]>([]);

  const runningIds = bars.filter(b => !b.done).slice(0, limit).map(b => b.id);   // the first `limit` unfinished bars run

  return (
    <div>
      <button onClick={() => setBars(b => [...b, { id: Date.now() + Math.random(), done: false }])}>Add bar</button>
      {bars.map(b =>
        b.done ? <ProgressBar key={b.id} value={100} />
        : runningIds.includes(b.id)
          ? <AutoProgress key={b.id} onDone={() => setBars(bs => bs.map(x => (x.id === b.id ? { ...x, done: true } : x)))} />
          : <ProgressBar key={b.id} value={0} />
      )}
    </div>
  );
}
```
Talk points: `role="progressbar"` with aria values; animating `transform` instead of `width` (no reflow); `requestAnimationFrame` for smooth animation tied to the display; clamping values; the queue follow-up is the "promise pool" idea from JS applied to UI.

---

### 17.11 File-explorer tree

Requirements: nested folders and files, expand and collapse, add a file or folder inside a folder, rename, delete. The classic trap is updating a deeply nested tree immutably; the clean answer is recursion for both rendering and updating.

```tsx
import { useState } from 'react';

type Node = { id: string; name: string; isFolder: boolean; children?: Node[] };

const initialTree: Node = {
  id: 'root', name: 'root', isFolder: true, children: [
    { id: '1', name: 'src', isFolder: true, children: [
      { id: '2', name: 'App.tsx', isFolder: false },
      { id: '3', name: 'components', isFolder: true, children: [{ id: '4', name: 'Button.tsx', isFolder: false }] },
    ] },
    { id: '5', name: 'package.json', isFolder: false },
  ],
};

// Pure, recursive, immutable helpers: easy to unit-test on their own
function insertNode(tree: Node, parentId: string, node: Node): Node {
  if (tree.id === parentId && tree.isFolder) {
    const children = [...(tree.children ?? []), node];
    children.sort((a, b) => Number(b.isFolder) - Number(a.isFolder) || a.name.localeCompare(b.name)); // folders first
    return { ...tree, children };
  }
  if (!tree.children) return tree;
  return { ...tree, children: tree.children.map(c => insertNode(c, parentId, node)) };
}

function deleteNode(tree: Node, id: string): Node {
  if (!tree.children) return tree;
  return { ...tree, children: tree.children.filter(c => c.id !== id).map(c => deleteNode(c, id)) };
}

function renameNode(tree: Node, id: string, name: string): Node {
  if (tree.id === id) return { ...tree, name };
  if (!tree.children) return tree;
  return { ...tree, children: tree.children.map(c => renameNode(c, id, name)) };
}

type TreeActions = {
  onAdd: (parentId: string, isFolder: boolean, name: string) => void;
  onDelete: (id: string) => void;
  onRename: (id: string, name: string) => void;
};

function TreeNode({ node, depth, actions }: { node: Node; depth: number; actions: TreeActions }) {
  const [expanded, setExpanded] = useState(depth === 0);
  const [adding, setAdding] = useState<null | 'file' | 'folder'>(null);
  const [editing, setEditing] = useState(false);

  const submitAdd = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === 'Escape') setAdding(null);
    if (e.key === 'Enter' && e.currentTarget.value.trim()) {
      actions.onAdd(node.id, adding === 'folder', e.currentTarget.value.trim());
      setAdding(null);
    }
  };

  return (
    <div>
      <div style={{ paddingLeft: depth * 16, display: 'flex', gap: 6, alignItems: 'center' }}>
        {node.isFolder ? (
          <button onClick={() => setExpanded(x => !x)} aria-expanded={expanded} aria-label={`Toggle ${node.name}`}>
            {expanded ? '📂' : '📁'}
          </button>
        ) : <span>📄</span>}

        {editing ? (
          <input
            autoFocus
            defaultValue={node.name}
            onBlur={e => { actions.onRename(node.id, e.target.value.trim() || node.name); setEditing(false); }}
            onKeyDown={e => { if (e.key === 'Enter') e.currentTarget.blur(); if (e.key === 'Escape') setEditing(false); }}
          />
        ) : (
          <span onDoubleClick={() => setEditing(true)}>{node.name}</span>
        )}

        {node.isFolder && (
          <>
            <button onClick={() => { setExpanded(true); setAdding('file'); }} title="New file">+📄</button>
            <button onClick={() => { setExpanded(true); setAdding('folder'); }} title="New folder">+📁</button>
          </>
        )}
        {depth > 0 && <button onClick={() => actions.onDelete(node.id)} title="Delete">🗑</button>}
      </div>

      {node.isFolder && expanded && (
        <div>
          {adding && (
            <div style={{ paddingLeft: (depth + 1) * 16 }}>
              {adding === 'folder' ? '📁' : '📄'}{' '}
              <input autoFocus placeholder={`New ${adding} name`} onKeyDown={submitAdd} onBlur={() => setAdding(null)} />
            </div>
          )}
          {node.children?.map(child => (
            <TreeNode key={child.id} node={child} depth={depth + 1} actions={actions} />   // recursion
          ))}
        </div>
      )}
    </div>
  );
}

export function FileExplorer() {
  const [tree, setTree] = useState<Node>(initialTree);

  const actions: TreeActions = {
    onAdd: (parentId, isFolder, name) =>
      setTree(t => insertNode(t, parentId, { id: crypto.randomUUID(), name, isFolder, children: isFolder ? [] : undefined })),
    onDelete: id => setTree(t => deleteNode(t, id)),
    onRename: (id, name) => setTree(t => renameNode(t, id, name)),
  };

  return <div role="tree"><TreeNode node={tree} depth={0} actions={actions} /></div>;
}
```
Talk points: the recursive component; pure recursive update helpers that copy only the path to the changed node (structural sharing); expand state kept per node locally (or in a `Set<string>` at the top if it must survive collapse/re-render or be controlled); alternative data shape: a **normalised map** (`{ [id]: { name, parentId, childIds } }`), which makes updates O(1) instead of walking the tree, the same idea Redux recommends; prevent duplicate names in a folder; virtualize for huge trees; keyboard navigation per the ARIA tree pattern.

---

### 17.12 Nested comments

Requirements: comments with replies to any depth, reply, edit, delete, collapse a thread. Normalised state makes deep updates trivial.

```tsx
import { useMemo, useState } from 'react';

type Comment = { id: string; parentId: string | null; author: string; text: string; createdAt: number };

const seed: Comment[] = [
  { id: 'c1', parentId: null, author: 'Ana', text: 'Great article!', createdAt: 1 },
  { id: 'c2', parentId: 'c1', author: 'Raj', text: 'Agreed.', createdAt: 2 },
  { id: 'c3', parentId: 'c2', author: 'Ana', text: 'Thanks Raj', createdAt: 3 },
  { id: 'c4', parentId: null, author: 'Lee', text: 'One question…', createdAt: 4 },
];

function ReplyBox({ onSubmit, onCancel, initial = '' }: { onSubmit: (t: string) => void; onCancel?: () => void; initial?: string }) {
  const [text, setText] = useState(initial);
  return (
    <form onSubmit={e => { e.preventDefault(); if (text.trim()) { onSubmit(text.trim()); setText(''); } }}>
      <textarea value={text} onChange={e => setText(e.target.value)} rows={2} aria-label="Comment text" />
      <button type="submit" disabled={!text.trim()}>Post</button>
      {onCancel && <button type="button" onClick={onCancel}>Cancel</button>}
    </form>
  );
}

type ItemProps = {
  comment: Comment;
  childrenOf: Map<string | null, Comment[]>;
  depth: number;
  onReply: (parentId: string, text: string) => void;
  onEdit: (id: string, text: string) => void;
  onDelete: (id: string) => void;
};

function CommentItem({ comment, childrenOf, depth, onReply, onEdit, onDelete }: ItemProps) {
  const [replying, setReplying] = useState(false);
  const [editing, setEditing] = useState(false);
  const [collapsed, setCollapsed] = useState(false);
  const replies = childrenOf.get(comment.id) ?? [];

  return (
    <li style={{ marginLeft: depth > 0 ? 20 : 0, borderLeft: depth > 0 ? '2px solid #eee' : undefined, paddingLeft: 8, listStyle: 'none' }}>
      <strong>{comment.author}</strong>
      {editing ? (
        <ReplyBox initial={comment.text} onSubmit={t => { onEdit(comment.id, t); setEditing(false); }} onCancel={() => setEditing(false)} />
      ) : (
        <p>{comment.text}</p>
      )}
      <div style={{ display: 'flex', gap: 8, fontSize: 13 }}>
        <button onClick={() => setReplying(r => !r)}>Reply</button>
        <button onClick={() => setEditing(true)}>Edit</button>
        <button onClick={() => onDelete(comment.id)}>Delete</button>
        {replies.length > 0 && (
          <button onClick={() => setCollapsed(c => !c)} aria-expanded={!collapsed}>
            {collapsed ? `Show ${replies.length} replies` : 'Hide replies'}
          </button>
        )}
      </div>
      {replying && <ReplyBox onSubmit={t => { onReply(comment.id, t); setReplying(false); }} onCancel={() => setReplying(false)} />}
      {!collapsed && replies.length > 0 && (
        <ul style={{ padding: 0 }}>
          {replies.map(r => (
            <CommentItem key={r.id} comment={r} childrenOf={childrenOf} depth={depth + 1}
                         onReply={onReply} onEdit={onEdit} onDelete={onDelete} />
          ))}
        </ul>
      )}
    </li>
  );
}

export function CommentThread() {
  const [comments, setComments] = useState<Comment[]>(seed);

  // Build parentId → children once per change: O(n), instead of filtering at every level (O(n²))
  const childrenOf = useMemo(() => {
    const map = new Map<string | null, Comment[]>();
    for (const c of comments) {
      const list = map.get(c.parentId) ?? [];
      list.push(c);
      map.set(c.parentId, list);
    }
    for (const list of map.values()) list.sort((a, b) => a.createdAt - b.createdAt);
    return map;
  }, [comments]);

  const add = (parentId: string | null, text: string) =>
    setComments(cs => [...cs, { id: crypto.randomUUID(), parentId, author: 'You', text, createdAt: Date.now() }]);

  const edit = (id: string, text: string) => setComments(cs => cs.map(c => (c.id === id ? { ...c, text } : c)));

  // Delete a comment and all its descendants
  const remove = (id: string) =>
    setComments(cs => {
      const toDelete = new Set([id]);
      let grew = true;
      while (grew) {
        grew = false;
        for (const c of cs) if (c.parentId && toDelete.has(c.parentId) && !toDelete.has(c.id)) { toDelete.add(c.id); grew = true; }
      }
      return cs.filter(c => !toDelete.has(c.id));
    });

  return (
    <section>
      <ReplyBox onSubmit={t => add(null, t)} />
      <ul style={{ padding: 0 }}>
        {(childrenOf.get(null) ?? []).map(c => (
          <CommentItem key={c.id} comment={c} childrenOf={childrenOf} depth={0} onReply={add} onEdit={edit} onDelete={remove} />
        ))}
      </ul>
    </section>
  );
}
```
Talk points: **flat list with `parentId`** (how a database stores it) vs nested JSON; building the children map in O(n); recursive rendering; deleting descendants vs soft delete ("[deleted]" keeps the replies, which Reddit does); limit visual depth ("Continue this thread →"); load replies lazily per thread for big threads; optimistic posting.

---

### 17.13 Kanban board with HTML5 drag and drop

Requirements: columns (To do, In progress, Done), drag cards between columns and reorder within a column, add a card.

```tsx
import { useState } from 'react';

type Card = { id: string; title: string };
type ColumnId = 'todo' | 'doing' | 'done';
type Board = Record<ColumnId, Card[]>;

const COLUMNS: { id: ColumnId; title: string }[] = [
  { id: 'todo', title: 'To do' },
  { id: 'doing', title: 'In progress' },
  { id: 'done', title: 'Done' },
];

type DragInfo = { cardId: string; from: ColumnId };

export function Kanban() {
  const [board, setBoard] = useState<Board>({
    todo: [{ id: 'a', title: 'Design schema' }, { id: 'b', title: 'Write API' }],
    doing: [{ id: 'c', title: 'Build UI' }],
    done: [],
  });
  const [drag, setDrag] = useState<DragInfo | null>(null);
  const [over, setOver] = useState<{ col: ColumnId; index: number } | null>(null);

  const moveCard = (cardId: string, from: ColumnId, to: ColumnId, toIndex: number) => {
    setBoard(b => {
      const source = [...b[from]];
      const fromIndex = source.findIndex(c => c.id === cardId);
      if (fromIndex === -1) return b;
      const [card] = source.splice(fromIndex, 1);
      const target = from === to ? source : [...b[to]];
      // Moving down in the same column: removing the card shifted the later indexes by one
      const index = from === to && fromIndex < toIndex ? toIndex - 1 : toIndex;
      target.splice(Math.min(index, target.length), 0, card);
      return { ...b, [from]: source, [to]: target };
    });
  };

  const onDragStart = (e: React.DragEvent, cardId: string, from: ColumnId) => {
    e.dataTransfer.effectAllowed = 'move';
    e.dataTransfer.setData('text/plain', cardId);   // required by Firefox to start a drag
    setDrag({ cardId, from });
  };

  // Work out the drop index from the mouse position relative to each card's middle
  const onDragOverColumn = (e: React.DragEvent<HTMLDivElement>, col: ColumnId) => {
    e.preventDefault();                              // REQUIRED: otherwise dropping isn't allowed
    const cards = Array.from(e.currentTarget.querySelectorAll<HTMLElement>('[data-card]'));
    let index = cards.length;
    for (let i = 0; i < cards.length; i++) {
      const r = cards[i].getBoundingClientRect();
      if (e.clientY < r.top + r.height / 2) { index = i; break; }
    }
    if (!over || over.col !== col || over.index !== index) setOver({ col, index });
  };

  const onDrop = (e: React.DragEvent, col: ColumnId) => {
    e.preventDefault();
    if (drag && over) moveCard(drag.cardId, drag.from, col, over.index);
    setDrag(null);
    setOver(null);
  };

  const addCard = (col: ColumnId) => {
    const title = prompt('Card title?')?.trim();
    if (title) setBoard(b => ({ ...b, [col]: [...b[col], { id: crypto.randomUUID(), title }] }));
  };

  return (
    <div style={{ display: 'flex', gap: 16, alignItems: 'flex-start' }}>
      {COLUMNS.map(col => (
        <div
          key={col.id}
          onDragOver={e => onDragOverColumn(e, col.id)}
          onDrop={e => onDrop(e, col.id)}
          onDragLeave={e => { if (!e.currentTarget.contains(e.relatedTarget as Node)) setOver(null); }}
          style={{ width: 240, minHeight: 300, background: over?.col === col.id ? '#eef4ff' : '#f4f5f7', padding: 8, borderRadius: 6 }}
        >
          <h3>{col.title} ({board[col.id].length})</h3>
          {board[col.id].map((card, i) => (
            <div key={card.id}>
              {over?.col === col.id && over.index === i && <div style={{ height: 4, background: 'royalblue' }} />}
              <div
                data-card
                draggable
                onDragStart={e => onDragStart(e, card.id, col.id)}
                onDragEnd={() => { setDrag(null); setOver(null); }}
                style={{ background: '#fff', padding: 8, margin: '4px 0', borderRadius: 4, cursor: 'grab',
                         opacity: drag?.cardId === card.id ? 0.4 : 1, boxShadow: '0 1px 2px rgba(0,0,0,.2)' }}
              >
                {card.title}
              </div>
            </div>
          ))}
          {over?.col === col.id && over.index === board[col.id].length && <div style={{ height: 4, background: 'royalblue' }} />}
          <button onClick={() => addCard(col.id)}>+ Add card</button>
        </div>
      ))}
    </div>
  );
}
```
Talk points: the HTML5 DnD events (`dragstart`, `dragover` with `preventDefault`, `drop`, `dragend`); computing the insertion index from the pointer; the same-column index adjustment; immutable moves; HTML5 DnD doesn't work on touch devices and isn't keyboard accessible, so production uses **dnd-kit** (pointer, touch and keyboard sensors, screen-reader announcements); persist the order (a `position` field, often fractional indexing like 1.5 between 1 and 2 to avoid renumbering); optimistic update with rollback on server failure.

---

### 17.14 Multi-step form wizard

Requirements: steps (Account → Profile → Review), per-step validation, Back/Next keeps data, can't skip ahead, final submit.

```tsx
import { useState } from 'react';

type FormData = { email: string; password: string; name: string; country: string; newsletter: boolean };
type Errors = Partial<Record<keyof FormData, string>>;

const initial: FormData = { email: '', password: '', name: '', country: '', newsletter: false };

type StepDef = {
  title: string;
  fields: (keyof FormData)[];
  validate: (d: FormData) => Errors;
};

const STEPS: StepDef[] = [
  {
    title: 'Account',
    fields: ['email', 'password'],
    validate: d => ({
      ...(!/^\S+@\S+\.\S+$/.test(d.email) ? { email: 'Enter a valid email' } : {}),
      ...(d.password.length < 8 ? { password: 'At least 8 characters' } : {}),
    }),
  },
  {
    title: 'Profile',
    fields: ['name', 'country'],
    validate: d => ({
      ...(!d.name.trim() ? { name: 'Name is required' } : {}),
      ...(!d.country ? { country: 'Choose a country' } : {}),
    }),
  },
  { title: 'Review', fields: [], validate: () => ({}) },
];

function Field({ label, error, children }: { label: string; error?: string; children: React.ReactElement }) {
  return (
    <label style={{ display: 'block', marginBottom: 12 }}>
      {label}
      {children}
      {error && <span role="alert" style={{ color: 'crimson', display: 'block' }}>{error}</span>}
    </label>
  );
}

export function SignupWizard({ onSubmit }: { onSubmit: (d: FormData) => Promise<void> }) {
  const [step, setStep] = useState(0);
  const [data, setData] = useState<FormData>(initial);       // ONE object for all steps: survives Back/Next
  const [errors, setErrors] = useState<Errors>({});
  const [submitting, setSubmitting] = useState(false);
  const [done, setDone] = useState(false);

  const set = <K extends keyof FormData>(key: K, value: FormData[K]) => {
    setData(d => ({ ...d, [key]: value }));
    setErrors(e => ({ ...e, [key]: undefined }));            // clear the error as the user fixes it
  };

  const isLast = step === STEPS.length - 1;

  const next = async () => {
    const stepErrors = STEPS[step].validate(data);
    if (Object.keys(stepErrors).length) { setErrors(stepErrors); return; }   // block until valid
    if (!isLast) { setStep(s => s + 1); return; }
    setSubmitting(true);
    try {
      await onSubmit(data);
      setDone(true);
    } finally {
      setSubmitting(false);
    }
  };

  if (done) return <p>Account created. Welcome, {data.name}!</p>;

  return (
    <div style={{ maxWidth: 420 }}>
      {/* Stepper: completed steps are clickable, future ones aren't */}
      <ol style={{ display: 'flex', gap: 12, listStyle: 'none', padding: 0 }}>
        {STEPS.map((s, i) => (
          <li key={s.title}>
            <button
              type="button"
              disabled={i > step}
              aria-current={i === step ? 'step' : undefined}
              onClick={() => setStep(i)}
              style={{ fontWeight: i === step ? 'bold' : undefined }}
            >
              {i < step ? '✓' : i + 1}. {s.title}
            </button>
          </li>
        ))}
      </ol>

      <form onSubmit={e => { e.preventDefault(); next(); }} noValidate>
        {step === 0 && (
          <>
            <Field label="Email" error={errors.email}>
              <input type="email" value={data.email} onChange={e => set('email', e.target.value)} autoFocus />
            </Field>
            <Field label="Password" error={errors.password}>
              <input type="password" value={data.password} onChange={e => set('password', e.target.value)} />
            </Field>
          </>
        )}

        {step === 1 && (
          <>
            <Field label="Full name" error={errors.name}>
              <input value={data.name} onChange={e => set('name', e.target.value)} autoFocus />
            </Field>
            <Field label="Country" error={errors.country}>
              <select value={data.country} onChange={e => set('country', e.target.value)}>
                <option value="">Select…</option>
                <option value="IN">India</option>
                <option value="US">United States</option>
              </select>
            </Field>
            <label>
              <input type="checkbox" checked={data.newsletter} onChange={e => set('newsletter', e.target.checked)} /> Send me the newsletter
            </label>
          </>
        )}

        {step === 2 && (
          <dl>
            <dt>Email</dt><dd>{data.email}</dd>
            <dt>Name</dt><dd>{data.name}</dd>
            <dt>Country</dt><dd>{data.country}</dd>
            <dt>Newsletter</dt><dd>{data.newsletter ? 'Yes' : 'No'}</dd>
          </dl>
        )}

        <div style={{ display: 'flex', gap: 8, marginTop: 16 }}>
          {step > 0 && <button type="button" onClick={() => setStep(s => s - 1)}>Back</button>}
          <button type="submit" disabled={submitting}>
            {isLast ? (submitting ? 'Creating…' : 'Create account') : 'Next'}
          </button>
        </div>
      </form>
    </div>
  );
}
```
Talk points: one data object lifted above all steps (so Back and Next keep values); a config array of steps drives the UI and validation (adding a step is one entry); validation per step before moving on; Enter submits the current step; "can't skip ahead" in the stepper; follow-ups: persist progress (localStorage or server, as the SBFE onboarding wizard does with `PUT sessions/{id}/step`), put the step in the URL so Back/refresh work, a `useReducer` or state machine (XState) for branching steps, react-hook-form with one zod schema per step, and warn on leaving with unsaved changes (`beforeunload`).

---

## 18. Mixed bag of tricky questions

Assume React 18/19 with `createRoot`, production mode (no StrictMode double calls) unless a question says otherwise.

**1. How many times does "render" log after one click?**
```tsx
function App() {
  const [a, setA] = useState(0);
  const [b, setB] = useState(0);
  console.log('render');
  return <button onClick={() => { setA(1); setB(1); }}>go</button>;
}
```
**Once** after the click (plus once on mount). Both updates are batched into one render.

**2. And now?**
```tsx
<button onClick={() => { setA(1); setTimeout(() => setB(1)); }}>go</button>
```
**Twice.** The timeout runs in a later task, so it's a separate batch.

**3. What logs on mount (no StrictMode)?**
```tsx
function App() {
  console.log('render');
  useLayoutEffect(() => console.log('layout'));
  useEffect(() => console.log('effect'));
  return null;
}
```
`render`, `layout`, `effect`.

**4. Parent and child effects: what order?**
```tsx
function Child() { useEffect(() => console.log('child effect')); return null; }
function Parent() { useEffect(() => console.log('parent effect')); console.log('parent render'); return <Child />; }
```
`parent render`, `child effect`, `parent effect`. Rendering goes top-down; **effects run bottom-up** (children first), because a parent's effect may rely on its children being mounted.

**5. Same in StrictMode (development)?**
`parent render` (logged twice, the second dimmed in DevTools), then `child effect`, `parent effect`, then the simulated unmount (cleanups, none here), then `child effect`, `parent effect` again.

**6. What does the screen show after clicking three times quickly?**
```tsx
const [n, setN] = useState(0);
const click = () => setTimeout(() => setN(n + 1), 1000);
```
**1.** All three timeouts captured `n = 0` (each click happened before any update). Use `setN(x => x + 1)` to get 3.

**7. Does `Child` re-render when `Parent`'s state changes?**
```tsx
const Child = React.memo(({ config }: { config: { theme: string } }) => <p>{config.theme}</p>);
function Parent() {
  const [n, setN] = useState(0);
  return <><button onClick={() => setN(n + 1)}>{n}</button><Child config={{ theme: 'dark' }} /></>;
}
```
**Yes, every time.** `{ theme: 'dark' }` is a new object each render, which breaks `memo`. Hoist the object outside the component or `useMemo` it.

**8. What's wrong?**
```tsx
useEffect(() => {
  const id = setInterval(() => setSeconds(seconds + 1), 1000);
  return () => clearInterval(id);
}, [seconds]);
```
It works but recreates the interval every second (and drifts). `setSeconds(s => s + 1)` with `[]` is cleaner.

**9. What renders?**
```tsx
const items: string[] = [];
return <ul>{items.length && items.map(i => <li key={i}>{i}</li>)}</ul>;
```
**`0`** inside the `<ul>`. Use `items.length > 0 &&`.

**10. Why does typing in this input lose focus after each character?**
```tsx
function Form() {
  const [v, setV] = useState('');
  const Input = () => <input value={v} onChange={e => setV(e.target.value)} />;
  return <Input />;
}
```
`Input` is a new component type on every render, so React unmounts the old input and mounts a new one. Move it outside `Form` or inline the JSX.

**11. Click the button: what does `alert` show if you type "b" within 2 seconds after typing "a" and clicking?**
```tsx
const [text, setText] = useState('');
const show = () => setTimeout(() => alert(text), 2000);
```
**"a"**: the value from the render where the click happened (snapshot).

**12. What is `ref.current` logged as?**
```tsx
function App() {
  const ref = useRef<HTMLDivElement>(null);
  console.log(ref.current);
  useEffect(() => console.log(ref.current), []);
  return <div ref={ref} />;
}
```
First render: `null` (render), then `<div>` (effect, after commit).

**13. Will this component re-render when the button is clicked?**
```tsx
const [user, setUser] = useState({ name: 'A' });
const rename = () => { user.name = 'B'; setUser(user); };
```
**No.** Same object reference, so `Object.is` says nothing changed. (And the mutation may show up unexpectedly later, when something else re-renders.)

**14. What's the count after the click?**
```tsx
const [count, setCount] = useState(0);
const click = () => {
  setCount(c => c + 1);
  setCount(count + 10);
  setCount(c => c * 2);
};
```
**20.** Queue from 0: `+1` → 1, "set 10" → 10, `×2` → 20.

**15. Two sibling components each call `useCounter()`. One increments. Does the other change?**
No. Custom hooks share logic, not state.

**16. A component under a Context provider is wrapped in `React.memo` and its props don't change. The context value changes. Does it re-render?**
If it **reads** the context (`useContext`), yes; `memo` doesn't block context updates. If it doesn't read it, no.

**17. What happens here?**
```tsx
function Profile({ userId }: { userId: string }) {
  if (!userId) return <p>No user</p>;
  const [data, setData] = useState(null);
  // ...
}
```
A rules-of-hooks violation. When `userId` goes from `''` to `'5'`, the hook count changes, and React throws "Rendered more hooks than during the previous render". Move hooks above the early return.

**18. Which runs first: the cleanup of the old effect or the render of the new value?**
The **render** comes first (render → commit DOM changes → cleanup with old values → effect with new values).

**19. `key` changes from `1` to `2` on a component with state. What happens to its effects?**
The old instance unmounts (all its cleanups run), a new instance mounts with fresh state (all effects run as on first mount).

**20. Why might `useEffect(() => { document.title = title; })` with no dependency array be fine?**
It's cheap and idempotent, so running after every render costs nothing meaningful. Dependency arrays are an optimisation; correctness comes from the effect only reading current values. (Adding `[title]` is still the tidy answer.)

---

## 19. Quick-revision cheat sheet

**Rendering**
- Render = calling your component. Commit = applying DOM changes. Render must be pure.
- Re-render triggers: own state, parent re-render, context change. Props changing alone doesn't, the parent's render does.
- Reconciliation: different type → remount (state lost); same type → update; lists matched by `key`.
- State belongs to a **position in the tree**. Change `key` to reset it.
- Never define components inside components.

**Keys**
- Stable ids from data. Index only for static lists. Never random in render.

**useState**
- State is a snapshot per render; setters schedule a re-render.
- Functional updates when the new value depends on the old.
- Batching everywhere since React 18 (`flushSync` to opt out).
- Never mutate; copy objects and arrays (`toSorted`, spread, `map`, `filter`).
- Lazy init: `useState(() => expensive())`.

**useEffect**
- For syncing with external systems only.
- Dependencies = every reactive value read inside. Don't lie to the linter.
- Cleanup runs before the next effect and on unmount.
- Race conditions: ignore flag or AbortController (or React Query).
- StrictMode dev: mount → unmount → mount. Fix cleanups, not the double call.
- Not needed for: derived data, event responses, resetting state (use `key`), notifying parents.
- Order: render → DOM → layout effects → paint → effects. Effects run child first.

**Other hooks**
- `useRef`: mutable box, no re-render; DOM access. Don't read or write in render.
- `useContext`: re-renders all consumers when value changes; memoise the value; split contexts.
- `useReducer`: event-style updates; `dispatch` is stable.
- `useLayoutEffect`: measure and adjust before paint (tooltips, avoid flicker).
- `useId`: SSR-safe ids for accessibility, not keys.
- `useMemo`/`useCallback`: for expensive work, memoised children, stable deps. Not by default. The React Compiler automates them.
- `useTransition`/`useDeferredValue`: mark rendering as non-urgent; interruptible.
- `useSyncExternalStore`: subscribe to external stores without tearing.

**Rules of hooks**
- Top level only, React functions only. Order is how React matches hooks to state. `use()` is the exception.

**Performance**
- Measure with the Profiler first.
- Move state down, lift content up (children), split contexts, `React.memo` + stable props, virtualize long lists, code split routes, debounce input, transitions for heavy renders.

**Advanced**
- `lazy` at module level + `<Suspense>`. Preload on hover.
- Error boundaries: class components; don't catch event handler or async errors.
- Portals: escape overflow/z-index; events bubble through the React tree.
- Fiber: units of work, interruptible render, double-buffered trees, lanes for priority.
- Concurrent = interruptible, single thread, time slicing.

**React 19**
- Actions (async transitions), `<form action>`, `useActionState`, `useFormStatus`, `useOptimistic`, `use()` (promise/context, conditional OK), ref as a prop, `<Context value>`, metadata in components, React Compiler, Server Components (`'use client'`, `'use server'`), 19.2: `<Activity>`, `useEffectEvent`.

**Rendering strategies**
- CSR (dashboards), SSR (dynamic + SEO), SSG (static), ISR (static + refresh), streaming SSR with Suspense.
- Hydration attaches React to server HTML; mismatches come from time, random, `window` checks, invalid nesting.
- RSC: no JS shipped, no hooks, can `await` data; SSR still hydrates client components.

**State management**
- Server state → React Query/SWR/RTK Query. URL state → search params. Local → `useState`. Rare globals → Context. Shared client state → Zustand or Redux Toolkit.

**Forms, a11y, testing**
- react-hook-form (uncontrolled, fast) + zod schema.
- Semantic HTML, labels, keyboard, focus management, ARIA only when needed, contrast.
- RTL: query by role; `getBy`/`queryBy`/`findBy`; `userEvent`; MSW for network; test behaviour, not state.

**Architecture**
- Feature folders, public `index.ts` per feature, one-way dependencies (`app → pages → features → shared`).
- Micro-frontends only for many teams with clear domains; Module Federation with React as a shared singleton.

**Machine-coding checklist**
- Clarify → state plan → working version → loading/empty/error → keyboard and ARIA → edge cases → mention tests and scale (cache, virtualization, server-side paging).


---

# MORE TOPICS (commonly asked, not in the guide's list)

## 20. Class components and lifecycle methods

New code uses function components, but interviewers still ask about classes because a lot of production code is old, and error boundaries are still classes.

### A class component
```tsx
type Props = { userId: string };
type State = { user: User | null; loading: boolean };

class UserCard extends React.Component<Props, State> {
  state: State = { user: null, loading: true };

  componentDidMount() {
    this.load();                                  // runs once, after the first render is on screen
  }

  componentDidUpdate(prevProps: Props) {
    if (prevProps.userId !== this.props.userId) { // you must compare yourself
      this.load();
    }
  }

  componentWillUnmount() {
    this.controller?.abort();                     // cleanup
  }

  controller?: AbortController;

  async load() {
    this.controller?.abort();
    this.controller = new AbortController();
    this.setState({ loading: true });
    const user = await fetchUser(this.props.userId, this.controller.signal);
    this.setState({ user, loading: false });
  }

  render() {
    const { user, loading } = this.state;
    return loading ? <Spinner /> : <h2>{user?.name}</h2>;
  }
}
```

**In plain words:** a class keeps state on `this.state`, changes it with `this.setState`, and reacts to "mounted", "updated" and "about to be removed" through special method names.

### The lifecycle, in order

**Mounting** (first time on screen)
1. `constructor(props)`: set initial state, bind methods.
2. `static getDerivedStateFromProps(props, state)`: rare; returns state changes based on props.
3. `render()`: must be pure; returns JSX.
4. React updates the DOM.
5. `componentDidMount()`: the DOM exists. Fetch data, add subscriptions, measure the DOM.

**Updating** (new props, `setState`, or `forceUpdate`)
1. `static getDerivedStateFromProps`
2. `shouldComponentUpdate(nextProps, nextState)`: return `false` to skip the render.
3. `render()`
4. `getSnapshotBeforeUpdate(prevProps, prevState)`: read the DOM **just before** it changes (for example, the scroll position). Whatever it returns is passed to `componentDidUpdate`.
5. React updates the DOM.
6. `componentDidUpdate(prevProps, prevState, snapshot)`

**Unmounting**
- `componentWillUnmount()`: clean up timers, subscriptions and requests.

**Errors**
- `static getDerivedStateFromError(error)` and `componentDidCatch(error, info)`. See error boundaries in section 10.

**Deprecated:** `componentWillMount`, `componentWillReceiveProps` and `componentWillUpdate` are now `UNSAFE_*`. They ran during the render phase, which concurrent rendering can run more than once, so side effects in them caused bugs.

### Mapping lifecycles to hooks

| Class | Hooks |
|---|---|
| `constructor` / initial `state` | `useState(initial)` or `useState(() => expensive())` |
| `componentDidMount` | `useEffect(() => {...}, [])` |
| `componentDidUpdate` (when X changes) | `useEffect(() => {...}, [x])` |
| `componentWillUnmount` | the cleanup function returned from `useEffect` |
| `shouldComponentUpdate` | `React.memo(Component, areEqual)` |
| `PureComponent` | `React.memo(Component)` |
| `getDerivedStateFromProps` | compute during render, or reset with a `key` |
| `getSnapshotBeforeUpdate` | no hook; closest is `useLayoutEffect` with a ref |
| `componentDidCatch` | no hook; still needs a class (or `react-error-boundary`) |
| `this.forceUpdate()` | `const [, force] = useReducer(x => x + 1, 0)` |
| instance fields (`this.timer`) | `useRef` |

**Not an exact match:** `useEffect(..., [])` is not the same as `componentDidMount`. It runs **after the browser paints**, while `componentDidMount` runs before paint. `useLayoutEffect` is the closer match. Also, in development StrictMode runs the effect twice.

### `PureComponent` and `shouldComponentUpdate`
`PureComponent` implements `shouldComponentUpdate` with a **shallow** comparison of props and state. If you mutate an array and call `setState` with the same reference, a `PureComponent` will not re-render. This is the same trap as `React.memo` with mutated props.

### `setState` in classes
- It **merges** the object into state (`useState` replaces).
- It is batched. Use the updater form when the new value depends on the old one: `this.setState(prev => ({ count: prev.count + 1 }))`.
- The second argument is a callback that runs after the update: `this.setState({ open: true }, () => this.input.focus())`.

### Binding `this`
```tsx
class Button extends React.Component {
  handleClick() { console.log(this); }     // `this` is undefined when called as onClick={this.handleClick}
  handleClick2 = () => { console.log(this); }; // class field arrow: `this` is always the instance
  render() { return <button onClick={this.handleClick2}>Go</button>; }
}
```
Methods lose `this` when passed as callbacks. Fix it by binding in the constructor (`this.handleClick = this.handleClick.bind(this)`) or by using class-field arrow functions.

### Tricky questions

**Q1. Why did hooks replace classes?**
- **Reusing logic:** sharing stateful logic needed HOCs or render props, which nest wrappers ("wrapper hell"). Custom hooks share logic without extra components.
- **Related code stays together:** in a class, one feature (a subscription) is split across `componentDidMount`, `componentDidUpdate` and `componentWillUnmount`. With hooks it sits in one effect.
- **`this` confusion and binding.**
- **Better for compilers and minifiers.**

**Q2. When would you still write a class today?**
For an error boundary, unless you use `react-error-boundary`. Otherwise, only when maintaining existing class code.

**Q3. `getDerivedStateFromProps` is used to copy a prop into state. What's wrong, and what should you do instead?**
State copied from props goes stale or gets overwritten unexpectedly. Either use the prop directly (computed during render), make the component fully controlled, or reset its state with a `key` when the identity changes (`<Form key={userId} />`).

**Q4. What does `getSnapshotBeforeUpdate` solve?**
Reading DOM values just before an update, such as keeping the scroll position in a chat list while new messages are inserted above.

---

## 21. Reusable component patterns: HOCs, render props, compound components, controlled props

### Higher-order components (HOC)
A function that takes a component and returns a new component with extra behaviour.

```tsx
function withAuth<P extends object>(Component: React.ComponentType<P>) {
  return function WithAuth(props: P) {
    const { user } = useAuth();
    if (!user) return <Navigate to="/login" replace />;
    return <Component {...props} />;
  };
}

const ProtectedDashboard = withAuth(Dashboard);
```

**Used for:** cross-cutting concerns in older code: `connect()` in old Redux, `withRouter` in React Router v5, `withStyles`.

**Problems:**
- Wrapper hell: many layers in DevTools.
- Prop name collisions: two HOCs both inject `data`.
- It's not obvious where a prop comes from.
- Static methods and refs aren't forwarded automatically.
- Creating an HOC **inside render** gives a new component type every render, so the child remounts and loses state.

**Today:** a custom hook (`useAuth()`) is usually simpler. HOCs still fit when you need to wrap the **rendered output** (for example, add an error boundary or a layout around a component).

### Render props
A component takes a function and calls it to decide what to render.

```tsx
function MouseTracker({ children }: { children: (pos: { x: number; y: number }) => React.ReactNode }) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return <div onMouseMove={e => setPos({ x: e.clientX, y: e.clientY })}>{children(pos)}</div>;
}

<MouseTracker>{({ x, y }) => <p>Mouse at {x}, {y}</p>}</MouseTracker>
```

**Today:** a hook (`useMousePosition()`) replaces most render props. Render props are still useful when the **component** owns some DOM and the caller decides what goes inside, as in virtualized lists (`rowRenderer`), `<Formik>` or Downshift.

### Compound components
A parent and its children share state implicitly through context, so the caller composes them freely. Think of `<select>` and `<option>`.

```tsx
type TabsContextValue = { active: string; setActive: (id: string) => void };
const TabsContext = createContext<TabsContextValue | null>(null);

function useTabs() {
  const ctx = useContext(TabsContext);
  if (!ctx) throw new Error('Tabs.* must be used inside <Tabs>');
  return ctx;
}

function Tabs({ defaultTab, children }: { defaultTab: string; children: React.ReactNode }) {
  const [active, setActive] = useState(defaultTab);
  return <TabsContext.Provider value={{ active, setActive }}>{children}</TabsContext.Provider>;
}

function Tab({ id, children }: { id: string; children: React.ReactNode }) {
  const { active, setActive } = useTabs();
  return (
    <button role="tab" aria-selected={active === id} onClick={() => setActive(id)}>
      {children}
    </button>
  );
}

function Panel({ id, children }: { id: string; children: React.ReactNode }) {
  const { active } = useTabs();
  return active === id ? <div role="tabpanel">{children}</div> : null;
}

Tabs.Tab = Tab;
Tabs.Panel = Panel;

// Usage: the caller controls layout and order
<Tabs defaultTab="profile">
  <div className="tab-list">
    <Tabs.Tab id="profile">Profile</Tabs.Tab>
    <Tabs.Tab id="billing">Billing</Tabs.Tab>
  </div>
  <Tabs.Panel id="profile"><Profile /></Tabs.Panel>
  <Tabs.Panel id="billing"><Billing /></Tabs.Panel>
</Tabs>
```

**In plain words:** instead of one big `<Tabs items={[...]} />` component with 20 props, you give the caller small pieces that talk to each other through context. Libraries like Radix UI, Headless UI and Reach UI are built this way.

### Controlled and uncontrolled props (the "controllable" pattern)
Good reusable components work both ways, like `<input>`: pass `value` and `onChange` to control them, or `defaultValue` to let them manage themselves.

```tsx
function useControllable<T>(value: T | undefined, defaultValue: T, onChange?: (v: T) => void) {
  const [inner, setInner] = useState(defaultValue);
  const isControlled = value !== undefined;
  const current = isControlled ? value : inner;
  const set = (next: T) => {
    if (!isControlled) setInner(next);
    onChange?.(next);
  };
  return [current, set] as const;
}

function Toggle({ on, defaultOn = false, onChange }: { on?: boolean; defaultOn?: boolean; onChange?: (on: boolean) => void }) {
  const [isOn, setOn] = useControllable(on, defaultOn, onChange);
  return <button aria-pressed={isOn} onClick={() => setOn(!isOn)}>{isOn ? 'On' : 'Off'}</button>;
}
```

### The "state reducer" pattern
Let the caller change how internal state transitions happen by passing a reducer. For example, a `useToggle({ reducer })` where the caller can stop the toggle from turning off. Downshift popularised it. It's an advanced answer to "how do you make a component customizable without adding a prop for every case?".

### Polymorphic `as` prop
```tsx
type ButtonProps<C extends React.ElementType> = { as?: C } & React.ComponentPropsWithoutRef<C>;

function Button<C extends React.ElementType = 'button'>({ as, ...rest }: ButtonProps<C>) {
  const Component = as ?? 'button';
  return <Component className="btn" {...rest} />;
}

<Button as="a" href="/docs">Docs</Button>   // renders <a>, typed with anchor props
```

### Slots with props
Pass elements as named props when a component has several places to fill: `<Card header={<Title />} footer={<Actions />}>body</Card>`. It's simpler than compound components when the layout is fixed.

### Tricky questions

**Q1. HOC vs render props vs hooks: which do you choose today?**
Hooks for sharing **logic**. Compound components or slots for sharing **structure**. HOCs only to wrap output (layout, boundary), and render props when the component owns the DOM and the caller fills it in.

**Q2. Why must you not create an HOC inside a component's render?**
`withX(Comp)` returns a new component type each render. React sees a different type, so it unmounts and remounts the subtree, which loses state and focus. Create HOCs at module level.

**Q3. How do compound components share state without props?**
Through a context created by the parent. The children read it with `useContext`. A guard hook throws a clear error if a child is used outside the parent.

**Q4. Your component logs a warning: "A component is changing an uncontrolled input to be controlled". Why?**
`value` started as `undefined` (uncontrolled) and later became a string (controlled). Initialise with `''`, or decide once whether the component is controlled.

---

## 22. Events in React: synthetic events and delegation

### Synthetic events
React wraps the browser's native event in a **SyntheticEvent** with the same interface (`target`, `currentTarget`, `preventDefault()`, `stopPropagation()`). It smooths out browser differences. The native event is available as `e.nativeEvent`.

### Event delegation
React does **not** attach a listener to every button. It attaches one listener per event type to the **root container** (the element you pass to `createRoot`) and dispatches to your handlers by walking the React tree.

- **Before React 17:** listeners were on `document`.
- **React 17 and later:** listeners are on the root container. This lets several React versions run on one page, and makes `e.stopPropagation()` in React work with native listeners on `document`.

**In plain words:** React listens once at the top, then figures out which component's `onClick` should run, which is cheaper than thousands of listeners.

### Event pooling (removed)
Before React 17, the event object was reused after the handler finished, so reading `e.target` inside a `setTimeout` gave `null` unless you called `e.persist()`. **React 17 removed pooling.** `e.persist()` now does nothing.

### Differences from native DOM events
| Topic | React | Native |
|---|---|---|
| Naming | `onClick` (camelCase), a function | `onclick="..."`, a string |
| Prevent default | must call `e.preventDefault()` | `return false` also works in inline handlers |
| `onChange` on inputs | fires on **every keystroke** (like the native `input` event) | `change` fires on blur |
| Focus | `onFocus`/`onBlur` **bubble** (React uses `focusin`/`focusout`) | `focus`/`blur` don't bubble |
| Scroll | `onScroll` doesn't bubble (React 17+) | doesn't bubble |
| Capture phase | `onClickCapture` | `addEventListener(type, fn, true)` |

### Passive listeners
React registers `touchstart`, `touchmove` and `wheel` as **passive**, so `e.preventDefault()` inside `onWheel` does nothing (and logs a warning). To block scrolling, add a native listener yourself:

```tsx
useEffect(() => {
  const el = ref.current!;
  const onWheel = (e: WheelEvent) => e.preventDefault();
  el.addEventListener('wheel', onWheel, { passive: false });
  return () => el.removeEventListener('wheel', onWheel);
}, []);
```

### Passing arguments
```tsx
{items.map(item => (
  <button key={item.id} onClick={() => remove(item.id)}>Delete</button>
))}
```
An inline arrow is fine. It's only worth avoiding when the child is memoised and you've measured a problem; then use `useCallback` with a `data-id` attribute or a memoised child that takes `id` as a prop.

### Tricky questions

**Q1. You call `e.stopPropagation()` in a React `onClick`. Does a native `document.addEventListener('click', ...)` still fire?**
In React 17+, no: React's listener is on the root container, which is below `document`, so stopping propagation there stops it reaching `document`. In React 16 it still fired, because React's own listener was on `document`.

**Q2. Why does `e.preventDefault()` in `onWheel` not stop the page scrolling?**
React registers wheel listeners as passive. Use a native listener with `{ passive: false }`.

**Q3. Why does `onChange` fire on every keystroke in React but only on blur in plain HTML?**
React's `onChange` is mapped to the native `input` event, so controlled inputs can update state on every change.

**Q4. `onClick={handleClick()}` vs `onClick={handleClick}`?**
The first **calls** the function during render and passes its return value as the handler. It runs on every render and, if it sets state, causes an infinite loop. Pass the function itself.

---

## 23. Routing with React Router

React has no router built in. React Router is the most common choice (v6, and v7, which merged with Remix). TanStack Router is a typed alternative, and Next.js has file-based routing.

### Basic setup (data router, v6.4+ and v7)
```tsx
import { createBrowserRouter, RouterProvider, Outlet, Link, NavLink } from 'react-router-dom';

const router = createBrowserRouter([
  {
    path: '/',
    element: <Layout />,
    errorElement: <ErrorPage />,
    children: [
      { index: true, element: <Home /> },
      { path: 'users', element: <Users /> },
      { path: 'users/:userId', element: <UserDetail />, loader: userLoader },
      { path: 'reports', lazy: () => import('./routes/reports') },   // code-split route
      { path: '*', element: <NotFound /> }
    ]
  }
]);

function Layout() {
  return (
    <>
      <nav>
        <NavLink to="/" end>Home</NavLink>
        <NavLink to="/users">Users</NavLink>
      </nav>
      <Outlet />            {/* the matched child route renders here */}
    </>
  );
}

createRoot(document.getElementById('root')!).render(<RouterProvider router={router} />);
```

**In plain words:** the URL is matched against a tree of routes. Parent routes render a layout, and `<Outlet />` is the hole where the matched child appears.

### The hooks you'll be asked about
```tsx
const { userId } = useParams();                       // /users/:userId
const [searchParams, setSearchParams] = useSearchParams();
const page = Number(searchParams.get('page') ?? 1);   // ?page=2
const navigate = useNavigate();                       // navigate('/users'), navigate(-1)
const location = useLocation();                       // pathname, search, state
const user = useLoaderData() as User;                 // data from the route's loader
```

**Put filters, sort and pagination in the URL** (search params). The view can then be shared, bookmarked, and survives refresh and Back.

### Loaders and actions
A **loader** fetches data before the route renders, so data loads in parallel with the code and there's no fetch waterfall in `useEffect`. An **action** handles a `<Form method="post">` submission; after it, loaders run again so the page shows fresh data.

```tsx
export async function userLoader({ params }: LoaderFunctionArgs) {
  const res = await fetch(`/api/users/${params.userId}`);
  if (res.status === 404) throw new Response('Not found', { status: 404 }); // goes to errorElement
  return res.json();
}
```

### Protected routes
```tsx
function RequireAuth() {
  const { user, loading } = useAuth();
  const location = useLocation();

  if (loading) return <Spinner />;
  if (!user) return <Navigate to="/login" replace state={{ from: location }} />;
  return <Outlet />;
}

// In the route tree
{ element: <RequireAuth />, children: [{ path: 'settings', element: <Settings /> }] }

// After login, go back where the user wanted to go
const from = (location.state as { from?: Location })?.from?.pathname ?? '/';
navigate(from, { replace: true });
```

**Important:** this only hides pages. The **API must check permissions** on every request, because anyone can change the JavaScript in their browser. Role checks work the same way (`<RequireRole role="admin" />`).

### `BrowserRouter` vs `HashRouter`
- `BrowserRouter` uses clean URLs (`/users/1`) through the History API. The server must return `index.html` for every path (a "fallback" or "rewrite" rule), or a refresh on `/users/1` gives a 404.
- `HashRouter` uses `/#/users/1`. It needs no server setup, but the URLs are uglier and worse for SEO.

### Tricky questions

**Q1. A refresh on `/dashboard` gives a 404 in production but works locally. Why?**
The dev server falls back to `index.html`; the production server (Nginx, S3, IIS) doesn't. Add a rewrite to `index.html` for unknown paths.

**Q2. `<Link>` vs `<a href>`?**
`<a>` reloads the whole page and loses all state. `<Link>` changes the URL with the History API and React renders the new route without a reload.

**Q3. Why use `replace` when redirecting to login?**
So the protected URL isn't left in history; otherwise pressing Back after login takes the user to a page that immediately redirects again.

**Q4. Where do you keep the current page number of a table: state or URL?**
The URL (`?page=3`). It survives refresh, can be shared, and Back works. Component state is lost on navigation.

**Q5. `useNavigate` inside an effect to redirect vs `<Navigate />`?**
Render `<Navigate />` (or redirect in a loader) when the redirect depends on render data; it avoids a flash of the wrong page. Use `navigate()` in event handlers, for example after a form submit.

---

## 24. Security and authentication in a React app

### XSS (cross-site scripting)
An attacker gets their script to run in your page, for example through a comment containing `<script>`. Then it can read tokens and act as the user.

**What React protects:** text in JSX is escaped. `<p>{comment}</p>` shows `<script>` as text.

**Where React does not protect you:**
1. **`dangerouslySetInnerHTML`**: inserts raw HTML. Sanitize it first:
   ```tsx
   import DOMPurify from 'dompurify';
   <div dangerouslySetInnerHTML={{ __html: DOMPurify.sanitize(html) }} />
   ```
2. **`javascript:` URLs**: `<a href={userUrl}>` with `javascript:alert(1)` runs code when clicked. React 19 blocks `javascript:` URLs, and older versions warn. Still validate: allow only `http:`, `https:` and `mailto:`.
3. **Direct DOM access**: `ref.current.innerHTML = ...`, `eval`, `new Function`.
4. **Server-rendered state**: putting `JSON.stringify(data)` inside a `<script>` tag lets `</script>` in the data break out. Escape `<` as `<`.
5. **Third-party scripts and dependencies**: an npm package or a tag manager script runs with full access to your page.

### Where to store the auth token
| Option | XSS risk | CSRF risk | Notes |
|---|---|---|---|
| `localStorage` | **High**: any injected script can read it | None | Simple; common in tutorials |
| Memory (a variable or React state) | Lower: gone on refresh | None | Pair with a refresh token in a cookie |
| **`HttpOnly` cookie** | JavaScript can't read it | Needs protection | `Secure`, `SameSite=Lax` or `Strict`; the usual recommendation |

**Common answer:** keep a short-lived access token in memory and a refresh token in an `HttpOnly`, `Secure`, `SameSite` cookie. Or use a backend-for-frontend (BFF) that keeps the tokens on the server and gives the browser only a session cookie, which is how Razor Pages with OpenID Connect work.

### CSRF (cross-site request forgery)
If auth is in a cookie, another site can make the browser send a request that carries it. Defences: `SameSite=Lax`/`Strict` cookies, an anti-forgery token in a header, and checking the `Origin` header on the server.

### Other points
- **Environment variables are not secret** in a frontend. Anything in `import.meta.env.VITE_*` or `process.env.REACT_APP_*` ends up in the bundle that anyone can download. Keep keys on the server.
- **Content Security Policy (CSP):** a response header listing where scripts may come from. It stops most injected scripts even when there's a bug.
- **Authorization lives on the server.** Hiding a button in React is user experience, not security.
- **Clickjacking:** `X-Frame-Options: DENY` or CSP `frame-ancestors`.
- **Dependencies:** `npm audit`, Dependabot, lock files, and fewer packages.
- **Open redirects:** validate `?returnUrl=` so it can't send users to another site after login.

### Tricky questions

**Q1. Is React safe from XSS by default?**
For text in JSX, yes. Not for `dangerouslySetInnerHTML`, user-controlled URLs, direct DOM writes, or third-party scripts.

**Q2. Why not just store the JWT in `localStorage`?**
Any XSS bug, including one in a dependency, can read it and send it away. An `HttpOnly` cookie can't be read by JavaScript.

**Q3. We hide the Admin menu from non-admins. Is that enough?**
No. A user can call the API directly. The server must check the role on every request.

**Q4. A teammate put an API key in a `.env` file used by Vite. Is it safe?**
No. Variables exposed to the client are inlined into the JavaScript bundle. Move the call to the server.

---

## 25. Performance end to end: Web Vitals, bundles, memory leaks

Sections 7, 9, 11 and 15 cover rendering performance. This section covers loading and the whole page.

### Core Web Vitals (Google's user-experience metrics)
| Metric | Measures | Good |
|---|---|---|
| **LCP** (Largest Contentful Paint) | when the main content appears | ≤ 2.5 s |
| **INP** (Interaction to Next Paint) | how quickly the page responds to clicks and typing (replaced FID in 2024) | ≤ 200 ms |
| **CLS** (Cumulative Layout Shift) | how much things jump around | ≤ 0.1 |

**Improving them in React:**
- **LCP:** server render or prerender the main content, preload the hero image, smaller bundles, avoid a fetch waterfall (loaders, parallel requests).
- **INP:** keep event handlers short, move heavy renders into `startTransition`, virtualize long lists, debounce, move heavy work into a Web Worker.
- **CLS:** give images and ads a fixed size (`width`/`height` or `aspect-ratio`), use skeletons with the final size, don't insert banners above content.

Measure in the field with the `web-vitals` library, and in the lab with Lighthouse and the Chrome Performance panel.

### Bundle size
- **Analyse:** `rollup-plugin-visualizer` (Vite), `webpack-bundle-analyzer`, or `source-map-explorer`.
- **Code split** by route, plus heavy widgets such as charts, editors and maps (`lazy`).
- **Tree shaking** removes exports you don't import. It needs ES modules (`import`/`export`) and packages without side effects (`"sideEffects": false`). Import only what you need: `import debounce from 'lodash-es/debounce'`, not the whole of lodash.
- **Replace heavy libraries:** moment.js with `date-fns` or `Intl`.
- **Compression and caching:** gzip or Brotli, hashed file names (`app.3f9a.js`) with long cache headers, and a CDN.

### Images and fonts
`loading="lazy"` for images below the fold, modern formats (WebP, AVIF), `srcset` for sizes, `font-display: swap`, and preloading the main font.

### Memory leaks in React
Common causes:
- `setInterval`, `setTimeout`, subscriptions or `addEventListener` without cleanup in `useEffect`.
- WebSocket connections never closed.
- Global caches or arrays that only grow (for example, an unbounded memo cache keyed by search text).
- Closures holding large objects in long-lived listeners.
- Detached DOM nodes kept in refs or variables.

**Finding them:** Chrome DevTools → Memory → take a heap snapshot, do the action several times, take another, compare. Look for "Detached" DOM trees and counts that keep growing.

**Note:** React 18 removed the warning "Can't perform a React state update on an unmounted component", because it was mostly a false alarm. Cleanup is still needed for real subscriptions.

### React-specific checks
- React DevTools Profiler: "why did this render?" and commit times.
- Turn on "Highlight updates when components render".
- Production build only: development mode is much slower and isn't a fair measure.

### Tricky questions

**Q1. The app is slow. Where do you start?**
Measure first. Is it loading (network, bundle, LCP) or interaction (INP, renders)? Use Lighthouse and the Network panel for loading, and the React Profiler and the Performance panel for interaction. Fix the biggest cause, then measure again.

**Q2. You added `React.memo` everywhere and nothing got faster. Why?**
The props change each render (new objects or functions), so the comparison fails and adds cost. Or the slowness was never rendering: it was the network, a big bundle, or one expensive calculation.

**Q3. What breaks tree shaking?**
CommonJS (`require`), barrel files that import modules with side effects, packages without `"sideEffects": false`, and dynamic property access on a namespace import.

**Q4. A list of 10,000 rows lags when typing in the filter box. Fixes?**
Virtualize the list, `useDeferredValue` for the filter text (or `startTransition`), memoise rows, and filter on the server if the data is large.

---

## 26. Redux Toolkit in depth

Section 14 compares state libraries. This section answers the Redux internals questions.

### The core idea
- One **store** holds the state tree.
- Components **dispatch actions** (`{ type: 'cart/added', payload: item }`).
- **Reducers** are pure functions: `(state, action) => newState`.
- Components **select** the slice they need and re-render only when it changes.

**In plain words:** all changes go through one door (dispatch), and one place decides how state changes (reducers), so you can log, replay and debug every change.

### A slice
```ts
import { createSlice, PayloadAction, configureStore } from '@reduxjs/toolkit';

type CartItem = { id: string; name: string; qty: number };
type CartState = { items: CartItem[] };

const cartSlice = createSlice({
  name: 'cart',
  initialState: { items: [] } as CartState,
  reducers: {
    added(state, action: PayloadAction<CartItem>) {
      const existing = state.items.find(i => i.id === action.payload.id);
      if (existing) existing.qty += action.payload.qty;   // looks like mutation; Immer makes it immutable
      else state.items.push(action.payload);
    },
    removed(state, action: PayloadAction<string>) {
      state.items = state.items.filter(i => i.id !== action.payload);
    }
  }
});

export const { added, removed } = cartSlice.actions;

export const store = configureStore({ reducer: { cart: cartSlice.reducer } });
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

`configureStore` sets up Redux DevTools, the thunk middleware, and development checks that catch mutation and non-serializable values.

### Typed hooks
```ts
import { useDispatch, useSelector } from 'react-redux';
export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

### Middleware
Middleware sits between `dispatch` and the reducer. It can log, call APIs, or stop an action.

```ts
const logger: Middleware = store => next => action => {
  console.log('dispatching', action);
  const result = next(action);          // pass it on
  console.log('next state', store.getState());
  return result;
};
```
Common middleware: **thunk** (async logic, built into RTK), **listener middleware** (react to actions, RTK's lighter alternative to sagas), redux-saga (generators) and redux-observable (RxJS).

### Async with `createAsyncThunk`
```ts
export const fetchOrders = createAsyncThunk('orders/fetch', async (userId: string, { signal }) => {
  const res = await fetch(`/api/orders?user=${userId}`, { signal });
  return (await res.json()) as Order[];
});

// In the slice
extraReducers: builder => {
  builder
    .addCase(fetchOrders.pending, state => { state.status = 'loading'; })
    .addCase(fetchOrders.fulfilled, (state, action) => { state.status = 'idle'; state.list = action.payload; })
    .addCase(fetchOrders.rejected, (state, action) => { state.status = 'failed'; state.error = action.error.message; });
}
```

### Selectors and memoisation
`useSelector` re-runs on every dispatch and re-renders the component when the result changes by **reference** (`===`).

```ts
// Bad: returns a new array every time, so the component re-renders on every dispatch
const done = useAppSelector(s => s.todos.filter(t => t.done));

// Good: memoised with createSelector (Reselect); recalculates only when todos change
const selectTodos = (s: RootState) => s.todos;
export const selectDone = createSelector([selectTodos], todos => todos.filter(t => t.done));
const done = useAppSelector(selectDone);
```

### Normalised state
Store collections by id instead of nested arrays, so updates are cheap and there's one copy of each item:
```ts
{ users: { ids: ['u1', 'u2'], entities: { u1: {...}, u2: {...} } } }
```
`createEntityAdapter` gives you this shape plus ready-made reducers (`addOne`, `upsertMany`, `removeOne`) and selectors.

### RTK Query
For server data, RTK Query does what React Query does (caching, de-duplication, refetching, loading flags) inside Redux:
```ts
export const api = createApi({
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  tagTypes: ['Order'],
  endpoints: build => ({
    getOrders: build.query<Order[], void>({ query: () => 'orders', providesTags: ['Order'] }),
    addOrder: build.mutation<Order, NewOrder>({
      query: body => ({ url: 'orders', method: 'POST', body }),
      invalidatesTags: ['Order']          // refetches getOrders after adding
    })
  })
});
export const { useGetOrdersQuery, useAddOrderMutation } = api;
```

### Tricky questions

**Q1. Reducers in RTK look like they mutate state. Isn't that wrong?**
RTK uses Immer. You write changes to a "draft", and Immer produces a new immutable object with structural sharing. Either mutate the draft **or** return a new value, never both.

**Q2. Why must reducers be pure?**
So the same state and action always give the same result. Time-travel debugging, replay, tests and server rendering depend on it. Side effects (API calls, random ids, dates) go in thunks, middleware or `prepare` callbacks.

**Q3. Why must state be serializable?**
DevTools, persistence (redux-persist) and time travel need to copy and compare it. Don't store Promises, class instances, functions or DOM nodes.

**Q4. A component using `useSelector(s => ({ a: s.a, b: s.b }))` re-renders on every action. Why, and how do you fix it?**
The selector returns a new object each time, so `===` fails. Select each value separately, use `shallowEqual` as the second argument, or a memoised selector.

**Q5. Context vs Redux: why not just use Context for everything?**
Context re-renders every consumer when its value changes, with no selectors. Redux (and Zustand) let each component subscribe to just the piece it needs, and add DevTools, middleware and a clear pattern for many developers.

---

## 27. TypeScript with React, styling, and odds and ends

### Typing components
```tsx
type ButtonProps = {
  variant?: 'primary' | 'secondary';
  children: React.ReactNode;                     // anything renderable
} & React.ComponentPropsWithoutRef<'button'>;    // all native button props (onClick, disabled, type...)

export function Button({ variant = 'primary', children, ...rest }: ButtonProps) {
  return <button className={`btn btn-${variant}`} {...rest}>{children}</button>;
}
```

**Common types:**
- `React.ReactNode`: anything renderable (string, number, element, array, `null`). Use it for `children`.
- `React.ReactElement`: a single element only.
- `React.ChangeEvent<HTMLInputElement>`, `React.FormEvent<HTMLFormElement>`, `React.MouseEvent<HTMLButtonElement>`, `React.KeyboardEvent`.
- `React.ComponentProps<typeof MyComponent>`: reuse another component's props.
- `React.CSSProperties` for `style`.
- `useRef<HTMLInputElement>(null)` for DOM refs.

**`React.FC`:** since React 18's types, it no longer adds `children` automatically. Many teams just type the props parameter directly, as above.

### Generic components
```tsx
type ListProps<T> = { items: T[]; getKey: (item: T) => string; render: (item: T) => React.ReactNode };

function List<T>({ items, getKey, render }: ListProps<T>) {
  return <ul>{items.map(item => <li key={getKey(item)}>{render(item)}</li>)}</ul>;
}

<List items={users} getKey={u => u.id} render={u => u.name} />   // T is inferred as User
```
In a `.tsx` file, a generic **arrow** function needs a comma: `const List = <T,>(props: ListProps<T>) => ...`, so the parser doesn't read `<T>` as JSX.

### Discriminated unions for props
```tsx
type Props =
  | { status: 'loading' }
  | { status: 'error'; error: string }
  | { status: 'success'; data: User[] };

function View(props: Props) {
  if (props.status === 'error') return <p>{props.error}</p>;   // TypeScript knows `error` exists here
  ...
}
```
This makes impossible states impossible: you can't have `data` and `error` at the same time.

### PropTypes and defaultProps
PropTypes were runtime checks from before TypeScript was common. **React 19 removed `propTypes` checks and `defaultProps` for function components.** Use TypeScript for types and default parameter values (`{ size = 'md' }`) for defaults.

### Styling approaches
| Approach | Pros | Cons |
|---|---|---|
| Plain CSS / BEM | no tooling | global names clash |
| **CSS Modules** (`Button.module.css`) | class names scoped per file, no runtime | dynamic styles need class switching |
| **Tailwind CSS** | fast to build, consistent design tokens, tiny final CSS | long class strings; team must agree on it |
| Runtime CSS-in-JS (styled-components, Emotion) | styles from props, co-located | runtime cost; awkward with Server Components and streaming |
| Zero-runtime CSS-in-JS (vanilla-extract, Linaria, Panda) | typed, no runtime | build setup |

**Current trend:** Tailwind or CSS Modules, because runtime CSS-in-JS doesn't fit Server Components well.

### `<StrictMode>`
A development-only wrapper that finds bugs early:
- renders components twice to catch impure rendering;
- runs effects as mount → unmount → mount to catch missing cleanup;
- (React 19) runs ref callbacks twice as well;
- warns about deprecated APIs.

It does nothing in production builds.

### Fragments
`<>...</>` groups children without an extra DOM element. Use `<Fragment key={id}>` when you need a key, for example in a list that renders several rows per item.

### `useDebugValue`
Shows a label for a custom hook in React DevTools: `useDebugValue(isOnline ? 'Online' : 'Offline')`. Useful in shared libraries.

### `useSyncExternalStore`
The hook for subscribing to data that lives **outside** React (a store, the browser), so concurrent rendering doesn't show two different values in one frame ("tearing"):
```tsx
function useOnlineStatus() {
  return useSyncExternalStore(
    callback => {
      window.addEventListener('online', callback);
      window.addEventListener('offline', callback);
      return () => {
        window.removeEventListener('online', callback);
        window.removeEventListener('offline', callback);
      };
    },
    () => navigator.onLine,   // client value
    () => true                // server value
  );
}
```
Zustand and Redux use it internally.

### Real-time data (WebSocket)
```tsx
function useLivePrices(symbols: string[]) {
  const [prices, setPrices] = useState<Record<string, number>>({});
  const key = symbols.join(',');

  useEffect(() => {
    const ws = new WebSocket(`wss://example.com/prices?s=${key}`);
    ws.onmessage = e => {
      const { symbol, price } = JSON.parse(e.data);
      setPrices(prev => ({ ...prev, [symbol]: price }));    // functional update: no stale state
    };
    return () => ws.close();                                // close on unmount or when symbols change
  }, [key]);                                                // a string key, so a new array each render doesn't reconnect

  return prices;
}
```
For very frequent messages, collect updates and apply them once per animation frame, or keep them in a ref and render on a timer. Many apps also put socket data into the React Query cache (`queryClient.setQueryData`).

### Internationalisation (i18n)
Use `react-i18next` or FormatJS (`react-intl`). Keep text in translation files, use `Intl.NumberFormat` and `Intl.DateTimeFormat` for numbers, currency and dates, handle plurals through the library, and support right-to-left languages with `dir="rtl"` and logical CSS (`margin-inline-start`).

### Tricky questions

**Q1. `ReactNode` vs `ReactElement` vs `JSX.Element`?**
`ReactNode` is anything React can render, including strings and `null`; use it for `children`. `ReactElement` and `JSX.Element` are a single element object, the result of a JSX expression.

**Q2. Why does `const Comp = <T>(props: P<T>) => ...` fail in a `.tsx` file?**
`<T>` looks like a JSX tag. Write `<T,>` or `<T extends unknown>`.

**Q3. Why is my effect running twice in development?**
StrictMode mounts, unmounts and mounts again to check your cleanup. It doesn't happen in production. Fix the cleanup rather than removing StrictMode.

**Q4. Why did teams move away from styled-components?**
Runtime cost (styles are generated in the browser during render) and poor support for Server Components and streaming SSR. Tailwind, CSS Modules and zero-runtime libraries avoid both.

---

## 28. Senior-level scenario questions (6+ years)

Interviewers for senior roles ask open questions. A good answer gives the steps, the trade-offs and a real example. Use these as models and replace the examples with your own projects.

**Q1. How would you structure a new large React app?**
- **Stack:** Vite or Next.js (Next.js if SEO or server rendering matters), TypeScript strict mode, ESLint and Prettier.
- **Data:** React Query for server state, URL for filters, Zustand or Redux Toolkit only for shared client state.
- **Code:** feature folders with a public `index.ts`, a shared UI library (or a headless library like Radix plus Tailwind), and a generated API client from OpenAPI.
- **Quality:** tests with Vitest or Jest plus React Testing Library, Playwright for the main journeys, CI with type-check, lint, test and a bundle-size budget, and error tracking with Sentry.
- **Explain why** for each choice; the reasoning matters more than the list.

**Q2. A page became slow after a release. Walk me through it.**
Reproduce it in a production build → Performance panel and React Profiler → find whether it's network, bundle or rendering → look at what changed in the release (a new context provider at the top? a dependency? a missing key?) → fix → add a guard (a performance test, a bundle budget, or a lint rule).

**Q3. How do you handle API errors and loading states consistently?**
- **One wrapper** around fetch (or the generated client) that turns errors into typed results.
- **React Query** for retries and caching.
- **Error boundaries per area** for unexpected errors.
- **Toasts** for action failures, and inline messages for form errors.
- **Skeletons** instead of spinners where the layout is known.
- **Shared components** for empty and error states.
- **Never show raw server errors to the user.**

**Q4. How do you migrate a big class-component or legacy Redux codebase?**
Don't rewrite everything at once. Write new code with hooks. Convert a component when you touch it for other work, starting with the leaves. Move server data from Redux to React Query feature by feature. Keep tests around the behaviour, so the refactor is safe. Track progress with lint rules (for example, forbid new class components).

**Q5. How do you make a component library that many teams use?**
- **Building blocks:** accessible primitives (Radix or React Aria) and design tokens.
- **API:** compound components and controlled/uncontrolled props.
- **Docs and tests:** Storybook for documentation and visual tests, plus semantic versioning with a changelog.
- **Size:** tree-shakeable exports.
- **Deprecations:** a codemod or a clear deprecation period.

**Q6. Tell me about a hard bug you fixed.**
Use STAR (Situation, Task, Action, Result). Good React examples:
- a race condition where an old fetch overwrote new data (fixed with `AbortController`);
- a stale closure in an interval;
- a hydration mismatch from dates;
- a memory leak from a missing cleanup;
- a list losing input focus because of index keys.

Say how you found it, how you fixed it, and what you added so it can't come back.

**Q7. How do you decide whether something belongs in the frontend or the backend?**
The backend owns security, permissions, validation that matters, calculations that must be consistent, and anything with secrets. The frontend owns presentation, instant feedback and validation for user experience (repeated on the server). When in doubt about trust, it goes on the server.

**Q8. How do you review a React pull request?**
Things to check:
- **Correctness:** keys, effect dependencies and cleanup, race conditions.
- **State:** it lives in the right place, and derived values aren't stored as state.
- **Accessibility:** roles, labels, keyboard use.
- **Errors:** loading and error states are handled.
- **Tests:** they cover behaviour, not internals.
- **Performance:** only where it matters.
- **Naming and readability.**

Keep the comments specific and kind, and separate "must fix" from "nice to have".

---

## 29. Module Federation in depth (step by step)

Section 16 introduced micro-frontends. This section explains Module Federation fully: what it is, how it works inside, how to set it up step by step, the problems you'll meet in production, and the tricky questions interviewers ask.

### 29.1 What Module Federation is

Module Federation lets one JavaScript application **load code from another application at runtime**, as if it were a normal `import`, while both apps are built and deployed **separately**.

It arrived in **Webpack 5** (2020). It's now also built into **Rspack**, has a Vite plugin (`@module-federation/vite`), and has a newer version, **Module Federation 2.0** (`@module-federation/enhanced`), which adds a manifest file, type sharing, a runtime API and plugins.

**In plain words:** normally all your code is put into one bundle at build time. With Module Federation, the Orders team builds and deploys their part on their own server. Your shell app, already running in the user's browser, downloads the Orders code at that moment and renders it. If the Orders team deploys a fix, users get it on the next page load, without the shell being rebuilt.

**What problem it solves:** before it, you could share code only through npm packages (every change means publishing a version and redeploying every app that uses it) or iframes (isolated but clumsy). Module Federation gives **independent deployment** like iframes, with **one page, one React tree and shared libraries** like a normal app.

### 29.2 The vocabulary

| Term | Meaning |
|---|---|
| **Host** (or shell, consumer) | The app that loads code from others. Usually owns the layout, top-level routing and login. |
| **Remote** (or producer) | An app that **exposes** modules for others to load. |
| **`exposes`** | The list of modules a remote makes public, such as `'./OrdersApp': './src/OrdersApp'`. |
| **`remotes`** | The list of remotes a host knows about, with where to find them. |
| **`remoteEntry.js`** | A small file each remote builds. It's the remote's "menu": it lists what's exposed and how to load each chunk. It doesn't contain the components themselves. |
| **Container** | The object `remoteEntry.js` creates. It has two methods: `init(shareScope)` and `get(moduleName)`. |
| **`shared`** | Libraries that apps should share instead of each downloading their own copy (React, React DOM, the router, the design system). |
| **Share scope** | A runtime registry where every app lists the shared library versions it can provide. Apps pick a version from it. |
| **Bidirectional** | An app can be a host and a remote at the same time. |

### 29.3 How it works at runtime

When the shell runs `import('orders/OrdersApp')`, this happens:

1. **The shell starts** and creates the **share scope**. It registers the shared libraries it brought: "I have react 19.1.0 and react-dom 19.1.0".
2. **The shell downloads `remoteEntry.js`** from the Orders app's URL. This is small: just the menu and the loading code.
3. **It calls `container.init(shareScope)`.** The Orders container adds its own versions to the share scope ("I have react 19.0.0"), and from now on reads shared libraries from that scope.
4. **Version negotiation:** for each shared library, the runtime picks a version that satisfies what each app asked for (`requiredVersion`). Usually the **highest compatible** version wins, so both apps use one copy.
5. **It calls `container.get('./OrdersApp')`.** This downloads the chunks for that module (the Orders component code, but **not** React, which is shared) and returns a factory function.
6. **The factory runs** and returns the module. `import()` resolves, `React.lazy` gets the component, and it renders inside the shell's React tree.

```
Browser
  shell (main.js)
    │ 1. create share scope { react: 19.1.0 (shell) }
    │ 2. GET https://orders.example.com/remoteEntry.js
    │ 3. orders.init(shareScope)  → scope now { react: 19.1.0 (shell), 19.0.0 (orders) }
    │ 4. negotiate → everybody uses react 19.1.0 (singleton)
    │ 5. orders.get('./OrdersApp') → GET orders chunk (component code only)
    │ 6. factory() → module → <OrdersApp /> renders in the shell's tree
```

**In plain words:** the remote entry is a waiter with a menu. The shell asks the waiter what's available, agrees on which shared plates (React) everybody uses, then orders a dish (the component). Only the dish is cooked and sent; the plates are already on the table.

### 29.4 Step by step: a host and a remote with Webpack 5

Goal: a **shell** app (port 3000) that shows an **Orders** page built and deployed separately (port 3001).

#### Step 1: Create two separate apps
```
shell/   (host)    package.json, webpack.config.js, src/
orders/  (remote)  package.json, webpack.config.js, src/
```
Each has its own `package.json`, its own build and its own deployment. They can live in one monorepo or two repositories.

#### Step 2: Write the component the remote will expose
```tsx
// orders/src/OrdersApp.tsx
import { useState } from 'react';

export type OrdersAppProps = { userId: string; onOrderSelected?: (orderId: string) => void };

export default function OrdersApp({ userId, onOrderSelected }: OrdersAppProps) {
  const [filter, setFilter] = useState('');
  return (
    <section>
      <h2>Orders for {userId}</h2>
      <input value={filter} onChange={e => setFilter(e.target.value)} placeholder="Filter" />
      <button onClick={() => onOrderSelected?.('A-1001')}>Open A-1001</button>
    </section>
  );
}
```
Keep the **props small and stable**. They are the contract between two teams.

#### Step 3: Configure the remote
```js
// orders/webpack.config.js
const { ModuleFederationPlugin } = require('webpack').container;
const deps = require('./package.json').dependencies;

module.exports = {
  entry: './src/index.ts',
  mode: 'production',
  output: {
    publicPath: 'auto',              // chunks load from wherever remoteEntry.js was loaded from
    uniqueName: 'orders'             // avoids clashes with other apps' runtime globals
  },
  resolve: { extensions: ['.tsx', '.ts', '.js'] },
  module: { rules: [{ test: /\.tsx?$/, use: 'babel-loader', exclude: /node_modules/ }] },
  plugins: [
    new ModuleFederationPlugin({
      name: 'orders',                  // the container's global name; must be a valid JS identifier
      filename: 'remoteEntry.js',      // the menu file the host downloads
      exposes: {
        './OrdersApp': './src/OrdersApp',          // import('orders/OrdersApp')
        './OrderBadge': './src/components/OrderBadge'
      },
      shared: {
        react: { singleton: true, requiredVersion: deps.react },
        'react-dom': { singleton: true, requiredVersion: deps['react-dom'] }
      }
    })
  ],
  devServer: {
    port: 3001,
    headers: { 'Access-Control-Allow-Origin': '*' },  // the host runs on another origin
    historyApiFallback: true
  }
};
```

#### Step 4: Add the async bootstrap in **both** apps
```ts
// src/index.ts  (the entry: only this line)
import('./bootstrap');
```
```tsx
// src/bootstrap.tsx  (the real start-up code)
import { createRoot } from 'react-dom/client';
import App from './App';
createRoot(document.getElementById('root')!).render(<App />);
```

**Why:** shared libraries are chosen **at runtime**, after negotiation. If your entry file imports React directly, Webpack needs React before negotiation has happened, and you get **"Shared module is not available for eager consumption"**. The dynamic `import('./bootstrap')` creates an async boundary: Webpack first loads the remote entries and agrees on versions, then runs your app.

The other fix is `eager: true` on the shared library, which bundles it into the entry file. It works, but each app then ships its own copy up front, which loses most of the benefit. Prefer the bootstrap file.

The remote also needs the bootstrap file so it can run **standalone** (a team develops and tests Orders on port 3001 without the shell).

#### Step 5: Configure the host
```js
// shell/webpack.config.js
const { ModuleFederationPlugin } = require('webpack').container;
const deps = require('./package.json').dependencies;

module.exports = {
  // ...entry, output.publicPath: 'auto', loaders as above
  plugins: [
    new ModuleFederationPlugin({
      name: 'shell',
      remotes: {
        // alias:    'containerName@URL of remoteEntry.js'
        orders: 'orders@http://localhost:3001/remoteEntry.js'
      },
      shared: {
        react: { singleton: true, requiredVersion: deps.react },
        'react-dom': { singleton: true, requiredVersion: deps['react-dom'] },
        'react-router-dom': { singleton: true, requiredVersion: deps['react-router-dom'] }
      }
    })
  ],
  devServer: { port: 3000, historyApiFallback: true }
};
```

#### Step 6: Use the remote in the host, with a fallback
```tsx
// shell/src/App.tsx
import { lazy, Suspense } from 'react';
import { ErrorBoundary } from 'react-error-boundary';

const OrdersApp = lazy(() => import('orders/OrdersApp'));   // at module level, never inside a component

export default function App() {
  const user = useCurrentUser();
  return (
    <Layout>
      <ErrorBoundary fallback={<p>Orders is unavailable right now. Please try again later.</p>}>
        <Suspense fallback={<Spinner label="Loading orders" />}>
          <OrdersApp userId={user.id} onOrderSelected={id => navigate(`/orders/${id}`)} />
        </Suspense>
      </ErrorBoundary>
    </Layout>
  );
}
```
- **`Suspense`** shows a loading state while `remoteEntry.js` and the chunk download.
- **`ErrorBoundary`** is essential: if the Orders server is down or its new deployment is broken, only that area fails and the rest of the shell keeps working.

#### Step 7: Give TypeScript the remote's types
TypeScript doesn't know what `orders/OrdersApp` is. You have three options:

1. **Declare it by hand** (simple, but it can drift):
   ```ts
   // shell/src/remotes.d.ts
   declare module 'orders/OrdersApp' {
     import type { ComponentType } from 'react';
     const OrdersApp: ComponentType<{ userId: string; onOrderSelected?: (orderId: string) => void }>;
     export default OrdersApp;
   }
   ```
2. **Share a types package:** the Orders team publishes `@acme/orders-contract` with the props types, and both apps depend on it.
3. **Let Module Federation 2.0 do it:** `@module-federation/enhanced` generates the remote's types at build time and downloads them into the host (`@mf-types`), so the host type-checks against what was actually deployed.

#### Step 8: Run both apps
Start the remote (port 3001), then the host (port 3000). Open `http://localhost:3000`. In the Network tab you'll see `remoteEntry.js` from port 3001, then the Orders chunk, and **no second copy of React**.

#### Step 9: Deploy
- **Each app has its own pipeline.** Orders builds and uploads to, for example, `https://cdn.example.com/orders/`.
- **The URL must differ per environment.** Don't hard-code `localhost`. Use an environment variable at build time, or better, load it at runtime (Step 10), so one host build works in dev, UAT and production.
- **Caching:**
  - Chunks have content hashes (`123.a8f3c.js`), so cache them for a year (`immutable`).
  - **`remoteEntry.js` (or `mf-manifest.json`) must not be cached for long** (`Cache-Control: no-cache`), because the file name stays the same and it points to the newest chunks. If a CDN caches it for a day, users keep the old version.
- **CORS:** the remote's server must allow the host's origin, because the host downloads scripts from another domain.
- **Rollback:** point the host back to the previous version's entry, for example `https://cdn.example.com/orders/v42/remoteEntry.js`. Keep old versions on the CDN for a while so users with an open tab don't get 404s on old chunks.

#### Step 10: Load remotes dynamically at runtime
Hard-coding remote URLs at build time ties the host build to one environment. The better way is to decide at runtime, for example from a JSON file the host downloads on start-up.

**With Module Federation 2.0 (`@module-federation/enhanced/runtime`):**
```ts
import { init, loadRemote } from '@module-federation/enhanced/runtime';

const config = await fetch('/mf-config.json').then(r => r.json());
// { "orders": "https://cdn.example.com/orders/v43/mf-manifest.json" }

init({
  name: 'shell',
  remotes: [{ name: 'orders', entry: config.orders }]
});

const OrdersApp = lazy(() => loadRemote<{ default: React.ComponentType<OrdersAppProps> }>('orders/OrdersApp')
  .then(m => m!));
```
The exact function names depend on the package version (newer versions also offer `createInstance` and `registerRemotes`), so check the version you use.

**The classic Webpack 5 way, without extra packages** (good for showing you understand the internals):
```ts
declare const __webpack_init_sharing__: (scope: string) => Promise<void>;
declare const __webpack_share_scopes__: { default: unknown };

function loadScript(url: string) {
  return new Promise<void>((resolve, reject) => {
    const script = document.createElement('script');
    script.src = url;
    script.onload = () => resolve();
    script.onerror = () => reject(new Error(`Failed to load ${url}`));
    document.head.appendChild(script);
  });
}

export async function loadRemoteModule<T>(url: string, scope: string, module: string): Promise<T> {
  await __webpack_init_sharing__('default');            // 1. fill the share scope with the host's libraries
  await loadScript(url);                                 // 2. download remoteEntry.js → defines window[scope]
  const container = (window as any)[scope];
  await container.init(__webpack_share_scopes__.default); // 3. give the remote the share scope
  const factory = await container.get(module);           // 4. download the module's chunks
  return factory();                                      // 5. run it and return the module
}

// Usage
const OrdersApp = lazy(() =>
  loadRemoteModule<{ default: React.ComponentType<OrdersAppProps> }>(config.orders, 'orders', './OrdersApp')
);
```
These five lines are exactly the runtime steps from 29.3.

### 29.5 The `shared` options explained

```js
shared: {
  react: {
    singleton: true,          // only ONE copy may exist on the page
    requiredVersion: '^19.0.0', // the range this app works with
    strictVersion: false,     // true: throw (or use own fallback) if the loaded version is outside the range
    eager: false,             // true: bundle into the entry file, no async loading (avoid)
    version: '19.1.0',        // the version this app provides (read from package.json by default)
    shareScope: 'default'     // which registry to use; rarely changed
  }
}
```

**How a version is chosen:**
- **Non-singleton** (for example, `lodash`): each app gets the highest version in the share scope that satisfies **its own** `requiredVersion`. If none does, it uses its own bundled copy. Two copies can exist; that's fine for pure libraries.
- **Singleton** (React, React DOM, the router, styled-components, a state store): only one copy ever loads, usually the highest version provided. If it doesn't satisfy an app's `requiredVersion`, you get a **console warning** and that app uses it anyway. With `strictVersion: true` the load fails instead.

**What should be a singleton:** anything that keeps **module-level state** or relies on identity:
- **React and React DOM:** hooks use one internal dispatcher, and two copies give "Invalid hook call".
- **Router:** two copies mean two separate contexts, so the remote can't see the host's routes.
- **Context-based libraries:** React Query, Redux, styled-components or Emotion theme, i18n.
- **Your design-system package:** if it uses context, for example for the theme.

**What not to share:** small utilities that are cheap to duplicate, and libraries that only one app uses. Every shared library is one more version to coordinate between teams.

### 29.6 Exposing components vs exposing a mount function

**Option A: expose React components** (as above). It's simple and gives one React tree, so context and events work. But **all apps must agree on the React version**, because they share one copy.

**Option B: expose a framework-agnostic `mount` function.**
```tsx
// orders/src/mount.tsx (exposed as './mount')
import { createRoot } from 'react-dom/client';
import OrdersApp, { OrdersAppProps } from './OrdersApp';

export function mount(el: HTMLElement, props: OrdersAppProps) {
  const root = createRoot(el);
  root.render(<OrdersApp {...props} />);
  return {
    update: (next: OrdersAppProps) => root.render(<OrdersApp {...next} />),
    unmount: () => root.unmount()
  };
}
```
```tsx
// shell: a small wrapper component
function RemoteOrders(props: OrdersAppProps) {
  const ref = useRef<HTMLDivElement>(null);
  const handle = useRef<ReturnType<typeof mount> | null>(null);

  useEffect(() => {
    let cancelled = false;
    import('orders/mount').then(({ mount }) => {
      if (!cancelled && ref.current) handle.current = mount(ref.current, props);
    });
    return () => { cancelled = true; handle.current?.unmount(); handle.current = null; };
  }, []);                                                     // mount once

  useEffect(() => { handle.current?.update(props); }, [props]); // pass new props

  return <div ref={ref} />;
}
```

**Trade-offs:**
| | Components | `mount` function |
|---|---|---|
| React version | must match (shared singleton) | each app can use its own (React 18 inside a React 19 shell, or even Vue) |
| Context from the host (theme, auth, router) | works directly | doesn't cross; pass values as props |
| Bundle size | one React | possibly two Reacts |
| Gradual migration | harder | easy: mount old and new apps side by side |

**Rule of thumb:** expose components when the teams can agree on versions. Expose `mount` when they can't, or when migrating from another framework.

### 29.7 Communication, routing, state and styles

**Communication between host and remotes** (from the loosest to the tightest coupling):
1. **Props and callbacks:** `<OrdersApp userId onOrderSelected />`. The clearest contract; prefer it.
2. **The URL:** `/orders?status=open`. Survives refresh and works across apps.
3. **Browser events:**
   ```ts
   window.dispatchEvent(new CustomEvent('cart:item-added', { detail: { sku: 'X1', qty: 1 } }));
   window.addEventListener('cart:item-added', handler);   // remove it in the effect cleanup
   ```
4. **A small, typed event bus** in a shared package.
5. **A shared global store:** avoid it. It couples every app to the same store shape, and changing it means coordinating every team, which is what micro-frontends were meant to avoid.

**Routing:**
- **The host owns top-level routes:** `/orders/*` goes to the Orders remote.
- **The remote owns everything under its prefix,** using nested routes with the **shared** router singleton. It must not create a second `BrowserRouter`: two routers fight over the URL.
- **If the remote can't share the router** (`mount` style, different versions), give it a `basename` and let it tell the host to navigate through a callback, or use a memory router inside it.

**Authentication:** the host handles login. Pass the user (or a function that returns a fresh token) as a prop or through a shared auth package. Remotes should never ask the user to log in again.

**Styles:**
- **Scope the remote's CSS:** CSS Modules, or a class prefix (Tailwind `prefix: 'ord-'`), so it can't restyle the host.
- **Share design tokens** (colours, spacing) through a shared package or CSS variables set by the host.
- **Shadow DOM** gives full isolation, but makes portals, modals and global styles harder.
- **Watch for global CSS** from a remote (a `body { }` rule, an unscoped CSS reset). It's a common source of "the host looks broken only on the Orders page".

### 29.8 Performance

- **Don't load all remotes at start-up.** Load each one with `lazy` when its route is visited.
- **Preload on intent:** when the user hovers over the Orders link, start `import('orders/OrdersApp')`.
- **Watch for waterfalls:** host → `remoteEntry.js` → chunk → that chunk's API call. Preload the remote entry with `<link rel="preload">`, or let MF 2.0's manifest preload chunks.
- **Check that sharing works:** open the Network tab and make sure React downloads once. If it downloads twice, look for a mismatched version range or a missing `shared` entry.
- **Bundle budget per remote.** Ten teams each adding "just one" chart library adds up quickly.

### 29.9 Errors, testing and versioning

**When a remote fails:**
- An `ErrorBoundary` around every remote, with a helpful message and a Retry button.
- Retry the load once. MF 2.0 has a runtime plugin hook (`errorLoadRemote`) to return a fallback module.
- Log the failure with the remote's name and version (Sentry tags) so the owning team is alerted.

**Testing:**
- **Unit tests in the host:** mock the remote module. In Jest:
  ```js
  // jest.config.js
  moduleNameMapper: { '^orders/(.*)$': '<rootDir>/test/mocks/orders.tsx' }
  ```
- **Unit tests in the remote:** it's a normal React app; test it standalone.
- **Contract tests:** check that the exposed modules and their props still match what the host expects (the shared types package, or MF 2.0's type check in CI).
- **End-to-end tests** (Playwright) on an integration environment where the latest versions of all apps run together.

**Versioning and compatibility:**
- **The props are a public API.** Add new props as optional; never rename or remove one without a deprecation period.
- **Pinned vs latest remote URLs:**
  - Pointing at the latest URL means fixes reach users with no host deploy, but a breaking change also does.
  - Pointing at a versioned URL (`/orders/v43/`) is safer, but the host needs a config change to upgrade.
  - Many teams use a runtime config file per environment, managed like a deployment.
- **Shared library upgrades** (React 18 → 19) need coordination: either all apps upgrade together, or remotes switch to the `mount` style for the transition.

**Security:**
- **A remote has full access to the host page:** cookies the page can read, the DOM, and user input. Only load remotes your organisation controls, over HTTPS.
- **Content Security Policy:** add the remotes' domains to `script-src`.
- **Integrity checks:** subresource integrity (SRI) hashes are hard to use when `remoteEntry.js` changes on every deploy. MF 2.0 manifests and signed deployments are the usual answer.

### 29.10 Tools and frameworks today

| Tool | Module Federation support |
|---|---|
| **Webpack 5** | Built in (`ModuleFederationPlugin`). The original. |
| **Rspack / Rsbuild** | Built in and much faster to build. MF 2.0 is developed alongside it. |
| **`@module-federation/enhanced` (MF 2.0)** | Adds a manifest (`mf-manifest.json`), type sharing, a runtime API (load remotes dynamically), runtime plugins and Chrome DevTools. Works with Webpack and Rspack. |
| **Vite** | Through `@module-federation/vite` (or the older `@originjs/vite-plugin-federation`). Vite uses native ES modules, so check that the remotes and the host use compatible plugins. |
| **Next.js** | `@module-federation/nextjs-mf` supports the Pages Router; the App Router and Server Components aren't supported. Check the current status before choosing it. |
| **single-spa** | A different approach: it mounts and unmounts whole apps by route. It can use Module Federation to load them. |

### 29.11 When to choose Module Federation (and when not)

**Choose it when:**
- several teams (often 5 or more) work on one product and keep blocking each other's releases;
- domains are clear (checkout, search, account, reports);
- teams need to deploy on their own schedule;
- you're migrating from an old app piece by piece (the "strangler fig" pattern).

**Avoid it when:**
- one or two teams own the whole app;
- the real problem is messy code (fix the folder structure, or use a monorepo with Nx or Turborepo);
- you need strong security isolation (use iframes);
- SEO and server rendering are central (it's much harder with remotes).

**In plain words:** Module Federation solves an **organisation** problem (teams blocking each other), not a code problem. It adds complexity in versioning, testing, performance and debugging, so the team problem has to be bigger than that cost.

### 29.12 Tricky questions

**Q1. What exactly is in `remoteEntry.js`?**
It isn't the remote's components. It's a small file that creates the **container**: a list of the exposed modules, which chunks each needs, the shared libraries it can provide, and the `init` and `get` functions. The components are in separate chunks downloaded when `get` is called.

**Q2. You get "Shared module is not available for eager consumption". Why, and how do you fix it?**
The entry file imports a shared library (React) synchronously, before the runtime has agreed on versions. Move the start-up code into `bootstrap.tsx` and make the entry `import('./bootstrap')`. Setting `eager: true` also works, but it bundles the library into the entry and defeats sharing.

**Q3. The remote's components crash with "Invalid hook call" inside the host. What happened?**
Two copies of React are running: the remote's hooks use its own copy while the host renders with another. React isn't configured as `shared` with `singleton: true` in **both** apps, or a version range mismatch made one app fall back to its own copy. Check the Network tab: React should download once.

**Q4. Host has React 19.1, remote was built with React 19.0, both `singleton: true` with `^19.0.0`. Which runs?**
One copy, normally the highest compatible version: 19.1 (provided by the host). Both ranges accept it, so there's no warning.

**Q5. Same, but the remote requires `^18.2.0`. What happens?**
Still one copy, because it's a singleton: 19.1. The remote's range isn't satisfied, so you get a console warning, and the remote runs on React 19, which may break it. With `strictVersion: true` the load fails instead. The real fix is to upgrade the remote, or expose a `mount` function so it can run its own React.

**Q6. The Orders team deployed a fix, but users still see the old version for hours. Why?**
`remoteEntry.js` (or the manifest) was cached by the browser or the CDN. Its name doesn't change between deployments, so it must be served with `Cache-Control: no-cache` (chunks with hashes can be cached for a long time).

**Q7. After a remote deploys, some users with the page already open get "ChunkLoadError". Why, and how do you handle it?**
Their already-loaded `remoteEntry.js` points to old chunk files that the new deployment deleted. Keep old chunks on the CDN for a while after deploying, and handle `ChunkLoadError` in the error boundary by offering a reload.

**Q8. How do the host and a remote share the logged-in user?**
The host handles login and passes the user (or a `getToken()` function) to the remote as props, or through a shared auth package used as a singleton. The remote must not handle login itself.

**Q9. The remote uses React Router and navigation inside it breaks the host's routes. What's wrong?**
The remote probably created its own `BrowserRouter`, so two routers control one URL. The remote should render only nested `<Routes>` under the host's router (with `react-router-dom` shared as a singleton), or, if isolated, use a `basename` and call back into the host to navigate.

**Q10. How do you test the host without running every remote?**
Map remote imports to local mocks (Jest `moduleNameMapper`), test each remote standalone, use contract tests for the exposed props, and run a small number of end-to-end tests with real remotes in an integration environment.

**Q11. Why put a URL config file in front of the remotes instead of hard-coding them?**
One host build can then run in every environment, a team can roll back their remote by changing one line, and you can do canary releases (send 10% of users to the new remote URL). A hard-coded URL means rebuilding the host for each change.

**Q12. Can a remote also be a host?**
Yes: that's bidirectional federation. Orders can expose `OrdersApp` and also consume `shared-ui/Button` from a design-system remote. Avoid cycles (A needs B needs A), because they make loading order and versioning hard to reason about.

**Q13. Module Federation vs an npm package for a shared design system: which is better?**
- **An npm package:** versioned and reviewed; each app chooses when to upgrade; type-checked at build time. It's the safer default for a design system.
- **Federation:** everyone gets updates at once, without redeploying. Good for fast-moving features owned by another team, risky for basic components that everybody depends on, because one bad deploy breaks every app.

**Q14. Module Federation vs iframes?**
- **Iframes:** total isolation (CSS, JavaScript, crashes, security), but each is a separate page. Sizing, routing, modals, accessibility and performance (each loads its own React) are all harder.
- **Module Federation:** one page and one React tree with shared libraries, but no isolation: a remote can break the host's styles or crash its tree without an error boundary.

Choose iframes for untrusted or third-party content, and federation for your own teams.

**Q15. What happens if `remoteEntry.js` fails to load?**
The `import()` promise rejects. With `React.lazy`, the error is thrown during render, so the nearest error boundary catches it and shows the fallback. Without a boundary, the whole host app unmounts. Always wrap every remote in an error boundary.

**Q16. How would you explain Module Federation in one minute?**
"It lets separately built and deployed apps load each other's code in the browser at runtime. Each remote publishes a small `remoteEntry.js` describing what it exposes. The host downloads it when needed, the apps agree on one copy of shared libraries such as React, and the remote's component renders inside the host like a normal lazy-loaded component. It gives teams independent deployments while users see one app. The costs are version coordination, caching, error handling and testing across apps, so it's worth it when many teams work on one product."
