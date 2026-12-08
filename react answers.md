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
