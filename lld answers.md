# LLD (Low-Level Design): Interview Answers (Basic to Advanced)

Every topic has an explanation, an **"In plain words"** version for the harder ideas, TypeScript code, and **tricky questions with answers**. The code is TypeScript (it runs on Node 20+ with `ts-node` or `tsx`). Where C# or Java does something differently (locks, interfaces, `sealed`), there is a short note, since many LLD interviewers expect Java or C# vocabulary.

How to read this file:
- **Sections 1 to 5:** the foundations (OOP, SOLID, UML). Interviewers use these to warm up, and they judge your design with them later.
- **Sections 6 to 9:** the design patterns, plus the concurrency toolkit every LLD answer needs.
- **Sections 10 to 28:** full worked problems, each with:
  1. requirements and clarifying questions
  2. entities
  3. a class diagram
  4. the patterns used
  5. code
  6. concurrency
  7. follow-ups
- **Section 29:** how to run the round, and a one-page cheat sheet.

---

## Contents

**Foundations**
1. The four OOP pillars
2. Composition over inheritance; interfaces vs abstract classes
3. SOLID (with a bad → good example for each)
4. DRY, KISS, YAGNI
5. UML class diagrams: association, aggregation, composition, and the rest

**Design patterns**
6. Creational: Singleton, Factory Method, Abstract Factory, Builder
7. Structural: Adapter, Decorator, Facade, Proxy, Composite
8. Behavioural: Strategy, Observer, State, Command, Chain of Responsibility, Template Method, Iterator
9. The concurrency toolkit for LLD (locks, mutex in Node, optimistic locking, idempotency)

**Practice problems**
10. Parking lot
11. Elevator system
12. Vending machine
13. ATM
14. Library management
15. BookMyShow (movie ticket booking)
16. Splitwise (with debt simplification)
17. Hotel booking
18. Food delivery (Swiggy / Zomato)
19. Tic-tac-toe
20. Snake and ladder
21. Chess
22. LRU cache
23. Rate limiter
24. Logger (chain of responsibility)
25. Notification service (observer + strategy)
26. Pub/sub system
27. In-memory key-value store with TTL
28. Task scheduler

**Wrap-up**
29. How to run the LLD round, and a cheat sheet

---

# FOUNDATIONS

## 1. The four OOP pillars

| Pillar | One line | Why it matters in design |
|---|---|---|
| **Encapsulation** | Keep data and the code that changes it together, and hide the internals | Rules (invariants) can't be broken from outside |
| **Abstraction** | Show *what* something does, hide *how* | Callers depend on a simple contract, not on details |
| **Inheritance** | A class reuses and extends another class | Code reuse and "is-a" relationships, but it couples tightly |
| **Polymorphism** | One interface, many implementations; the right one runs at runtime | Add new behaviour without changing callers (Open/Closed) |

> **In plain words:**
> - **Encapsulation** is a car's engine under the bonnet: you can't reach in and change the fuel mix, you can only use the pedal.
> - **Abstraction** is the pedal itself: "press to go faster". You don't need to know whether the engine is petrol or electric.
> - **Inheritance** is "an electric car is a car": it gets everything a car has, then adds a battery.
> - **Polymorphism** is the same pedal working in every car, each doing the right thing for its own engine.

### Encapsulation
Encapsulation is more than making fields private. It means **the object protects its own invariants**: the rules that must always be true.

```ts
// BAD: anyone can put the account into an invalid state
class BadAccount {
  balance = 0;
}
const a = new BadAccount();
a.balance = -500; // nothing stops this

// GOOD: the only way to change the balance enforces the rules
class Account {
  #balance = 0; // truly private at runtime (ES private field)

  get balance(): number { return this.#balance; }

  deposit(amount: number): void {
    if (amount <= 0) throw new Error('Deposit must be positive');
    this.#balance += amount;
  }

  withdraw(amount: number): void {
    if (amount <= 0) throw new Error('Withdrawal must be positive');
    if (amount > this.#balance) throw new Error('Insufficient funds');
    this.#balance -= amount;
  }
}
```

TypeScript `private` vs `#private`:
- `private` is checked **only at compile time**. At runtime the field is an ordinary property, and `(obj as any).balance` can read it.
- `#field` is private **at runtime** too.
- In C#, `private` is enforced by the runtime (reflection can still get around it).

### Abstraction
```ts
interface PaymentGateway {
  charge(amountInPaise: number, token: string): Promise<string>; // returns a transaction id
}
// The checkout code only knows "PaymentGateway". It doesn't know about Stripe's HTTP API, retries, or signatures.
```
Abstraction is about **the contract**. Encapsulation is about **hiding and protecting the state**. They often appear together, but they aren't the same thing. An interface is abstraction with no encapsulation at all, since it has no state.

### Inheritance
```ts
abstract class Vehicle {
  constructor(public readonly plate: string) {}
  abstract wheels(): number;
  describe(): string { return `${this.plate} has ${this.wheels()} wheels`; }
}
class Car extends Vehicle { wheels() { return 4; } }
class Bike extends Vehicle { wheels() { return 2; } }
```
Use inheritance only when the subclass truly **is a** kind of the parent **and** can be used anywhere the parent is expected (Liskov, section 3).

### Polymorphism
There are three kinds you can name in an interview:
1. **Subtype (runtime) polymorphism:** a `Vehicle` variable holds a `Car` or a `Bike`, and `wheels()` calls the right one. This is "dynamic dispatch".
2. **Parametric polymorphism:** generics, such as `Array<T>` or `Repository<T>`.
3. **Ad-hoc polymorphism:** overloading. In TypeScript that means overload signatures. In C# and Java it means methods with the same name and different parameters.

```ts
const vehicles: Vehicle[] = [new Car('MH12'), new Bike('MH14')];
vehicles.forEach(v => console.log(v.describe())); // each calls its own wheels()
```

### Tricky questions

**Q1. Is a class with all private fields plus getters and setters for every field "encapsulated"?**
No, not really. If every field has a public setter with no checks, the object can still be put into any state, so you've only added ceremony. Encapsulation means exposing **behaviour** (`withdraw`, `ship`, `cancel`) that keeps invariants, not raw setters. This is the "anemic domain model" anti-pattern.

**Q2. Abstraction vs encapsulation: which is which?**
- **Abstraction** is design-level: deciding what to expose (the interface).
- **Encapsulation** is implementation-level: hiding and protecting the state behind that interface.

Example: `List` is an abstraction. `ArrayList` keeping its internal array private is encapsulation.

**Q3. Overloading vs overriding?**

| | Overloading | Overriding |
|---|---|---|
| Methods involved | Same name, different parameters, in the same class | A subclass replaces a parent method with the same signature |
| Decided | At compile time (static) | At runtime (dynamic) |

TypeScript has only overload *signatures*, with one implementation body. It has real overriding, and the `override` keyword with `noImplicitOverride` catches typos.

**Q4. Can you have polymorphism without inheritance?**
Yes. With interfaces (structural typing in TypeScript: any object with the right shape fits), with generics, and with duck typing in JavaScript. In TypeScript a class doesn't even need `implements` to satisfy an interface; the shape is enough.

**Q5. Why does TypeScript let me pass an object that never "implements" the interface?**
TypeScript uses **structural typing**: if the shape matches, it fits. C# and Java use **nominal typing**: the class must declare `implements` or `: IFoo`.

---

## 2. Composition over inheritance; interfaces vs abstract classes

### Composition over inheritance
**Inheritance** is "is-a": `Dog extends Animal`. **Composition** is "has-a": `Car has an Engine`.

Prefer composition because inheritance:
- **Couples tightly:** a change in the parent can break every child (the "fragile base class" problem).
- **Is fixed at compile time:** you can't swap a parent at runtime, but you can swap a composed part.
- **Explodes:** you need a class for every combination. `FlyingSwimmingDuck`, `FlyingQuackingDuck`, and so on.
- **Exposes everything:** the child gets the whole parent API, even methods that make no sense for it.

> **In plain words:** inheritance is like being born into a family: you get everything, good and bad, and you can't change it. Composition is like hiring a team: you choose exactly the skills you need and can replace a member any time.

**The classic example: the duck problem**
```ts
// BAD: inheritance explosion
class Duck { fly() { console.log('flying'); } quack() { console.log('quack'); } }
class RubberDuck extends Duck {
  fly() { throw new Error('Rubber ducks cannot fly'); } // breaks Liskov!
}

// GOOD: compose behaviours
interface FlyBehaviour { fly(): void; }
interface QuackBehaviour { quack(): void; }

class FlyWithWings implements FlyBehaviour { fly() { console.log('flying'); } }
class NoFly implements FlyBehaviour { fly() { /* do nothing */ } }
class Quack implements QuackBehaviour { quack() { console.log('quack'); } }
class Squeak implements QuackBehaviour { quack() { console.log('squeak'); } }

class Duck2 {
  constructor(private flyer: FlyBehaviour, private quacker: QuackBehaviour) {}
  performFly() { this.flyer.fly(); }
  performQuack() { this.quacker.quack(); }
  setFlyBehaviour(f: FlyBehaviour) { this.flyer = f; } // can change at runtime
}

const mallard = new Duck2(new FlyWithWings(), new Quack());
const rubber = new Duck2(new NoFly(), new Squeak());
```
This is the **Strategy pattern** (section 8). Composition over inheritance and Strategy are the same idea.

**When inheritance is still right:**
- a true "is-a" where every parent behaviour makes sense for the child
- a framework hands you a base class to extend, such as `ControllerBase` in ASP.NET or `Error` in JavaScript
- Template Method (section 8), where the parent fixes the algorithm and children fill in steps

Keep hierarchies shallow, at most 2 or 3 levels.

### Interfaces vs abstract classes

| | Interface | Abstract class |
|---|---|---|
| State (fields) | No (in TypeScript a property declaration is only a shape) | Yes |
| Implementation | No in TypeScript. Since C# 8 and Java 8, default methods are allowed | Yes, concrete and abstract methods |
| Constructor | No | Yes |
| Multiple | A class can implement many | A class can extend only one |
| Runtime existence (TypeScript) | **None:** erased at compile time, so `instanceof` can't check it | Exists as a JavaScript class |
| Meaning | "Can do" (a capability or contract) | "Is a" (a shared base with shared code) |

Use an **interface** when:
- unrelated classes share a capability (`Comparable`, `Serializable`, `PaymentGateway`)
- you want something you can mock in tests
- you need multiple "inheritance" of type

Use an **abstract class** when:
- closely related classes share real code or state
- you want Template Method: the parent controls the order of steps

Very often you use **both**: an interface for the contract, plus an abstract base class that implements the common parts.

```ts
interface Notifier { send(to: string, msg: string): Promise<void>; }

abstract class BaseNotifier implements Notifier {
  async send(to: string, msg: string) {
    this.validate(to);
    await this.deliver(to, this.format(msg)); // the template
  }
  protected format(msg: string) { return msg.trim(); }      // a default that can be overridden
  protected abstract validate(to: string): void;
  protected abstract deliver(to: string, msg: string): Promise<void>;
}

class SmsNotifier extends BaseNotifier {
  protected validate(to: string) { if (!/^\+\d{10,15}$/.test(to)) throw new Error('bad phone'); }
  protected async deliver(to: string, msg: string) { /* call the SMS provider */ }
}
```

> **C# note:**
> - C# 8 added **default interface methods**, so the line between interfaces and abstract classes is thinner there.
> - Interfaces still can't hold instance fields.
> - `abstract` methods must be overridden; `virtual` methods may be.

### Tricky questions

**Q1. If interfaces can now have default methods (Java 8, C# 8), why do we still need abstract classes?**
Abstract classes can still do three things interfaces can't:
- hold **instance state** (fields)
- have **constructors**
- have **non-public members** for subclasses (`protected`)

Default methods were added mainly so an interface can grow without breaking existing implementations.

**Q2. "Composition over inheritance" means never use inheritance?**
No. It means **default** to composition and use inheritance only for true, stable "is-a" relationships with real shared behaviour.

**Q3. Why can't I use `instanceof` with a TypeScript interface?**
Interfaces are erased at compile time, so nothing exists at runtime to check against. Use a **type guard**, for example `function isFoo(x): x is Foo { return 'bar' in x; }`, or a discriminant field (`kind: 'foo'`).

**Q4. What is the "diamond problem", and how do languages handle it?**
Suppose class D inherits from both B and C, which both inherit from A and override the same method. Which version does D get?
- **C# and Java** avoid it by allowing a single base class and many interfaces. With conflicting default methods, the class must override and choose.
- **C++** has virtual inheritance.
- **TypeScript** uses single `extends` plus mixins.

**Q5. What is a mixin?**
A function that takes a class and returns a subclass with extra behaviour. It's a way to compose behaviour into classes.
```ts
type Ctor<T = {}> = new (...args: any[]) => T;
function Timestamped<TBase extends Ctor>(Base: TBase) {
  return class extends Base { createdAt = new Date(); };
}
class User { constructor(public name: string) {} }
const TUser = Timestamped(User);
new TUser('a').createdAt;
```

---

## 3. SOLID

SOLID is five principles that keep a design **easy to change**. Interviewers almost always ask for "an example of each", so here are bad → good examples.

### S: Single Responsibility Principle (SRP)
> A class should have **one reason to change**. In other words, it should answer to one actor or stakeholder.

> **In plain words:** a chef cooks, a waiter serves, a cashier bills. If the chef also did the billing, then a change in tax rules would mean retraining the chef.

```ts
// BAD: three reasons to change (business rules, the database, the email format)
class InvoiceService {
  calculateTotal(items: { price: number; qty: number }[]) { return items.reduce((s, i) => s + i.price * i.qty, 0); }
  saveToDb(invoice: object) { /* SQL here */ }
  emailInvoice(invoice: object, to: string) { /* SMTP + HTML template here */ }
}

// GOOD: each class has one job
class InvoiceCalculator {
  total(items: { price: number; qty: number }[]) { return items.reduce((s, i) => s + i.price * i.qty, 0); }
}
class InvoiceRepository {
  save(invoice: object) { /* SQL */ }
}
class InvoiceMailer {
  send(invoice: object, to: string) { /* email */ }
}
// A thin coordinating service (an "application service") uses all three.
```
**What counts as "one responsibility"?** It isn't "one method". Group things that **change together for the same reason**. A `UserRepository` with `getById`, `save` and `delete` is still one responsibility: persisting users.

### O: Open/Closed Principle (OCP)
> Software should be **open for extension, closed for modification**. You add new behaviour by adding new code, not by editing tested code.

```ts
// BAD: every new shape means editing this function (and risking breaking it)
type Shape = { kind: 'circle'; r: number } | { kind: 'square'; side: number };
function area(s: Shape): number {
  if (s.kind === 'circle') return Math.PI * s.r ** 2;
  if (s.kind === 'square') return s.side ** 2;
  throw new Error('unknown');
}

// GOOD: a new shape is a new class; area() callers never change
interface Shape2 { area(): number; }
class Circle implements Shape2 { constructor(private r: number) {} area() { return Math.PI * this.r ** 2; } }
class Square implements Shape2 { constructor(private s: number) {} area() { return this.s ** 2; } }
class Triangle implements Shape2 { constructor(private b: number, private h: number) {} area() { return 0.5 * this.b * this.h; } }
const total = (shapes: Shape2[]) => shapes.reduce((sum, s) => sum + s.area(), 0);
```
A more realistic example is discounts or pricing rules: add a `FestivalDiscount` class instead of adding another `if` in `PriceCalculator`.

> **Nuance worth saying:** a discriminated union plus `switch` with an exhaustive `never` check is a valid TypeScript style too. It is "closed" for new *operations* and needs editing for new *types*. Class polymorphism is the reverse. This is the **expression problem**. Choose based on what changes more often: new types or new operations.

### L: Liskov Substitution Principle (LSP)
> If S is a subtype of T, you must be able to use S anywhere T is used **without breaking correctness**. A subclass must not strengthen the preconditions, weaken the postconditions, or throw "not supported".

> **In plain words:** if you order "a car" and get a toy car, it *is* a kind of car, but you can't drive it to work. It fails the substitution test.

**The classic: Rectangle and Square**
```ts
class Rectangle {
  constructor(protected w: number, protected h: number) {}
  setWidth(w: number) { this.w = w; }
  setHeight(h: number) { this.h = h; }
  area() { return this.w * this.h; }
}
class Square extends Rectangle {
  setWidth(w: number) { this.w = w; this.h = w; } // surprise!
  setHeight(h: number) { this.w = h; this.h = h; }
}

function resize(r: Rectangle) {
  r.setWidth(5);
  r.setHeight(4);
  console.assert(r.area() === 20); // fails for Square (area is 16)
}
```
**The fix:** don't make Square extend Rectangle. Use a common `Shape` interface, or immutable shapes (with no setters, the problem goes away).

**More LSP smells:**
- an override that throws `NotImplementedException` or "not supported"
- `if (x instanceof SpecialSubclass)` checks in the calling code
- a subclass that ignores a parent method (an empty override)

```ts
// BAD
class Bird { fly() {} }
class Penguin extends Bird { fly() { throw new Error("can't fly"); } }

// GOOD: model the real capabilities
interface Bird2 { eat(): void; }
interface FlyingBird extends Bird2 { fly(): void; }
class Sparrow implements FlyingBird { eat() {} fly() {} }
class Penguin2 implements Bird2 { eat() {} }
```

### I: Interface Segregation Principle (ISP)
> Clients should not be forced to depend on methods they don't use. Many small, focused interfaces are better than one fat one.

```ts
// BAD: a basic printer must "implement" fax and scan
interface Machine { print(d: string): void; scan(d: string): void; fax(d: string): void; }
class BasicPrinter implements Machine {
  print(d: string) {}
  scan(d: string) { throw new Error('not supported'); } // also an LSP violation
  fax(d: string) { throw new Error('not supported'); }
}

// GOOD
interface Printer { print(d: string): void; }
interface Scanner { scan(d: string): void; }
interface Fax { fax(d: string): void; }
class BasicPrinter2 implements Printer { print(d: string) {} }
class OfficeMachine implements Printer, Scanner, Fax { print() {} scan() {} fax() {} }
```
**A real-world version:** a repository interface with 30 methods, where each consumer uses only 2. Split it into `IReadOnlyRepository` and `IWritableRepository`. Another one: in React, don't pass a huge "god" object prop when the component needs only two fields.

### D: Dependency Inversion Principle (DIP)
> High-level modules should not depend on low-level modules. **Both should depend on abstractions.** And the abstractions should not depend on details.

> **In plain words:** a lamp has a plug that fits a standard wall socket. The lamp doesn't care whether the power comes from coal, solar or a generator. The socket (the interface) is the agreement in the middle.

```ts
// BAD: OrderService is welded to MySQL and to a specific email library
class MySqlOrderRepo { save(o: object) {} }
class SmtpMailer { send(to: string, body: string) {} }
class OrderServiceBad {
  private repo = new MySqlOrderRepo(); // hard-coded "new"
  private mailer = new SmtpMailer();
  place(o: object) { this.repo.save(o); this.mailer.send('x', 'placed'); }
}

// GOOD: depend on interfaces, receive them through the constructor (dependency injection)
interface OrderRepo { save(o: object): Promise<void>; }
interface Mailer { send(to: string, body: string): Promise<void>; }

class OrderService {
  constructor(private repo: OrderRepo, private mailer: Mailer) {}
  async place(o: object) {
    await this.repo.save(o);
    await this.mailer.send('x', 'placed');
  }
}
// Production: new OrderService(new SqlOrderRepo(), new SendGridMailer())
// Tests:      new OrderService(new InMemoryOrderRepo(), new FakeMailer())
```

**DIP vs DI vs IoC (a favourite question):**
- **Dependency Inversion Principle:** the *principle*. Depend on abstractions.
- **Dependency Injection:** a *technique*. Pass the dependencies in, through the constructor or a setter, rather than creating them inside.
- **Inversion of Control:** the broader *idea*. A framework or container calls your code and creates your objects. A DI container (ASP.NET Core `IServiceCollection`, NestJS, InversifyJS) is one form of IoC.

> **ASP.NET Core:**
> - Register with `services.AddScoped<IOrderRepo, SqlOrderRepo>()`, then receive it in the constructor.
> - The three lifetimes:
>   - **Transient:** a new instance every time.
>   - **Scoped:** one per HTTP request.
>   - **Singleton:** one for the whole app.
> - Trap: injecting a scoped service into a singleton ("captive dependency"). It lives as long as the singleton, for example a `DbContext` shared across requests, and ASP.NET throws on this in Development.

### Tricky questions

**Q1. Doesn't OCP mean we should never edit a class?**
No. Fix bugs, and refactor when the requirements truly change. OCP is about **expected variation points**: where you *know* new variants will come (payment methods, discount types, notification channels), design so that adding one is a new class. Don't add extension points everywhere "just in case"; that breaks YAGNI.

**Q2. Show an LSP violation in the .NET or Java standard library.**
- **Java:** `Collections.unmodifiableList(...)` returns a `List` whose `add()` throws `UnsupportedOperationException`.
- **.NET:** arrays implement `IList<T>`, but `Add` throws `NotSupportedException`.

Both are well-known LSP compromises.

**Q3. Is SRP the same as "a class should do one thing"?**
Not exactly. Robert Martin's wording is "one reason to change", meaning one actor who would ask for changes. A class can have several methods (things it does) as long as they change for the same reason.

**Q4. Which SOLID principle do microservices relate to?**
SRP at a larger scale: one service per business capability. DIP shows up too, since services depend on contracts (APIs and events), not on each other's internals.

**Q5. How does DIP help testing?**
Because the dependencies are interfaces passed in, tests can pass fakes or mocks. Without DIP, you need monkey-patching or a real database.

**Q6. ISP vs SRP?**
- **SRP** is about the *implementer*: a class should have one reason to change.
- **ISP** is about the *client*: a consumer should see only what it needs.

A class can implement several small interfaces (ISP) and still have one responsibility.

---

## 4. DRY, KISS, YAGNI

| Principle | Meaning | Common misuse |
|---|---|---|
| **DRY**: Don't Repeat Yourself | Every piece of **knowledge** (a business rule) has one authoritative place | Merging code that only *looks* the same but changes for different reasons |
| **KISS**: Keep It Simple | Choose the simplest design that works | "Simple" isn't "easy to write now"; it's easy to read and change later |
| **YAGNI**: You Aren't Gonna Need It | Don't build features or extension points until they're needed | Used as an excuse to skip obvious, cheap design (validation, interfaces at real boundaries) |

### DRY is about knowledge, not text
```ts
// Two functions that look the same but encode DIFFERENT rules:
const isAdultForVoting = (age: number) => age >= 18;
const isAdultForInsurance = (age: number) => age >= 18;
// If you "DRY" them into isAdult(), the day insurance changes to 21, you break voting.
```
> **Rule of three:** duplication is cheaper than the wrong abstraction. Wait until you see the pattern three times, and confirm the copies change for the same reason.

The **real** DRY violations look like these:
- the GST rate hard-coded in 6 files
- validation rules written separately in the frontend and the backend, with no shared schema (zod shared between both, or generated from OpenAPI)

### KISS
- Prefer a plain function to a class hierarchy when there's one behaviour.
- Prefer a `Map` over a custom tree when you don't need ordering.
- In LLD interviews, **don't add 8 patterns** to a tic-tac-toe game. Interviewers penalise over-engineering as much as under-engineering.

### YAGNI
- Don't add "multi-currency support" because "we might go global".
- **But** some things are cheap now and very costly later: an interface at an external boundary (payment gateway, email), ids that aren't auto-increment integers if you'll ever shard. Saying this nuance out loud shows seniority.

### Tricky questions

**Q1. DRY vs loose coupling: when do they conflict?**
Sharing one library between microservices removes duplication, but it couples their release cycles. Across service boundaries, some duplication (each service has its own DTOs) is often better than coupling.

**Q2. How do YAGNI and OCP fit together?**
OCP says design for extension; YAGNI says don't build what you don't need. The answer: add an extension point only where variation is **known or very likely** (the requirements say "multiple payment methods"). Otherwise keep it simple and refactor when the second case arrives.

**Q3. What is "WET" code?**
"Write Everything Twice" or "We Enjoy Typing": the opposite of DRY. Some teams use **AHA**, "Avoid Hasty Abstractions" (Kent C. Dodds): prefer duplication over the wrong abstraction.

---

## 5. UML class diagrams: the relationships

You won't draw perfect UML in an interview, but you must use the right **words** and **arrows**. Here they are from weakest to strongest coupling:

| Relationship | Meaning | Lifetime | UML arrow | Example |
|---|---|---|---|---|
| **Dependency** | "uses" temporarily (a parameter or local variable) | Unrelated | `- - - >` dashed arrow | `OrderService` uses `PdfGenerator` in one method |
| **Association** | "knows about", holds a reference | Independent | `———>` solid line or arrow | `Teacher` — `Student` |
| **Aggregation** | "has-a", a whole-part where the **part can live alone** | Independent | `◇———` hollow diamond on the whole | `Department ◇— Professor` (a professor exists without the department) |
| **Composition** | "owns", a whole-part where the **part dies with the whole** | Dependent | `◆———` filled diamond on the whole | `House ◆— Room`, `Order ◆— OrderLine` |
| **Inheritance (generalisation)** | "is-a" | — | `———▷` solid line, hollow triangle | `Car ——▷ Vehicle` |
| **Realisation (implementation)** | "implements" | — | `- - -▷` dashed line, hollow triangle | `SqlRepo - - ▷ IRepo` |

> **In plain words:**
> - **Aggregation:** a team has players. If the team breaks up, the players still exist and join other teams.
> - **Composition:** a human body has a heart. Without the body, that heart isn't a separate living thing in the model.

**In code:**
```ts
// Composition: Order creates and owns its lines; nobody else holds them
class OrderLine { constructor(public sku: string, public qty: number) {} }
class Order {
  private lines: OrderLine[] = [];
  addLine(sku: string, qty: number) { this.lines.push(new OrderLine(sku, qty)); } // created inside
}

// Aggregation: Department receives existing Professors; they outlive it
class Professor { constructor(public name: string) {} }
class Department {
  constructor(private members: Professor[]) {} // passed in from outside
}
```

**Multiplicity** goes on the line ends: `1`, `0..1`, `*` (many), `1..*`.

**ASCII class diagram style used in this file:**
```
┌─────────────────────┐          ┌──────────────────┐
│      ParkingLot     │ 1     *  │   ParkingFloor   │
│─────────────────────│◆────────>│──────────────────│
│ - floors: Floor[]   │          │ - spots: Spot[]  │
│─────────────────────│          │──────────────────│
│ + park(v): Ticket   │          │ + findSpot(type) │
└─────────────────────┘          └──────────────────┘
          △
          │ (inheritance)
```
In plain-text diagrams below:
- `◆──` means composition and `◇──` means aggregation.
- `──▷` means extends and `- -▷` means implements.
- `──>` means association and `- ->` means dependency.

**Visibility:** `+` public, `-` private, `#` protected, `~` package or internal.

### Tricky questions

**Q1. Aggregation vs composition: how do I decide?**
Ask three questions:
1. Can the part exist on its own?
2. Can it be shared by several wholes?
3. Who creates and deletes it?

If the whole creates it, the whole deletes it, and it isn't shared, that's **composition**. Practical database clue: with composition, deleting the parent cascades to the children (`ON DELETE CASCADE`). With aggregation it doesn't.

**Q2. Association vs dependency?**
- **Association:** a lasting reference, usually a field.
- **Dependency:** temporary use, a parameter or a local variable inside a method.

**Q3. Do I need UML in a 60-minute LLD round?**
A light version. Show the classes with their key fields and methods, plus the relationships and multiplicity. Spend most of the time on the code and the reasoning, not on perfect notation.

---
