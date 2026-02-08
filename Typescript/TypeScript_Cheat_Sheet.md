# TypeScript Cheat Sheet

## Setup & Configuration

```bash
# Install
npm install -g typescript

# Initialize project
tsc --init                    # creates tsconfig.json

# Compile
tsc file.ts                   # single file
tsc                           # entire project (uses tsconfig.json)
tsc --watch                   # watch mode

# Run directly (no compile step)
npx ts-node file.ts           # using ts-node
npx tsx file.ts               # using tsx (faster)
```

### Essential tsconfig.json Options
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "esModuleInterop": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,
    "sourceMap": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true,
    "resolveJsonModule": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true
  },
  "include": ["src/**/*"],
  "exclude": ["node_modules", "dist"]
}
```

## Basic Types

```typescript
// Primitives
let name: string = "Alice";
let age: number = 30;
let active: boolean = true;
let big: bigint = 100n;
let sym: symbol = Symbol("id");

// Special types
let anything: any = "no type checking";
let unknown: unknown = "safe any — must narrow before use";
let nothing: void = undefined;       // for functions returning nothing
let nope: never;                     // function that never returns
let empty: undefined = undefined;
let nil: null = null;

// Arrays
let nums: number[] = [1, 2, 3];
let strs: Array<string> = ["a", "b"];     // generic syntax
let mixed: (string | number)[] = [1, "a"];

// Tuple
let pair: [string, number] = ["age", 30];
let named: [name: string, age: number] = ["Alice", 30];  // labeled
let rest: [string, ...number[]] = ["sum", 1, 2, 3];      // rest elements

// Readonly
let ro: readonly number[] = [1, 2, 3];
let rot: Readonly<[string, number]> = ["a", 1];

// Enum
enum Direction { Up, Down, Left, Right }       // numeric (0,1,2,3)
enum Color { Red = "RED", Blue = "BLUE" }      // string enum
const enum Status { Active, Inactive }         // inlined at compile time

// Literal types
let method: "GET" | "POST" | "PUT" | "DELETE";
let dice: 1 | 2 | 3 | 4 | 5 | 6;

// Type assertion
let value = someValue as string;
let value2 = <string>someValue;          // JSX-incompatible
let value3 = someValue!;                 // non-null assertion

// Satisfies (TS 5.0+) — validate type without widening
const config = {
  width: 100,
  color: "red",
} satisfies Record<string, string | number>;
```

## Type Aliases & Interfaces

### Type Alias
```typescript
type ID = string | number;
type Point = { x: number; y: number };
type Callback = (data: string) => void;
type Pair<T> = [T, T];
type StringOrArray = string | string[];

// Intersection
type Employee = Person & { employeeId: number };
```

### Interface
```typescript
interface User {
  id: number;
  name: string;
  email?: string;              // optional
  readonly createdAt: Date;    // readonly
}

// Extend
interface Admin extends User {
  permissions: string[];
}

// Multiple extend
interface SuperAdmin extends Admin, Auditable {
  level: number;
}

// Index signature
interface StringMap {
  [key: string]: string;
}

// Call signature
interface Formatter {
  (input: string): string;
}

// Declaration merging (interfaces only)
interface Window {
  myCustomProp: string;        // merges with existing Window
}
```

### Type vs Interface

| Feature | `type` | `interface` |
|---|---|---|
| Primitives, unions, tuples | ✅ | ❌ |
| Intersection / Union | ✅ `&` `\|` | ❌ (extend only) |
| Extend / Inherit | `&` intersection | `extends` keyword |
| Declaration merging | ❌ | ✅ |
| Implements (classes) | ✅ | ✅ |
| Computed properties | ✅ | ❌ |
| General recommendation | Complex / composed types | Object shapes, APIs |

## Functions

```typescript
// Basic
function add(a: number, b: number): number {
  return a + b;
}

// Arrow
const multiply = (a: number, b: number): number => a * b;

// Optional & default parameters
function greet(name: string, greeting?: string): string {
  return `${greeting ?? "Hello"}, ${name}!`;
}
function greet2(name: string, greeting: string = "Hello"): string {
  return `${greeting}, ${name}!`;
}

// Rest parameters
function sum(...nums: number[]): number {
  return nums.reduce((a, b) => a + b, 0);
}

// Function type
type MathFn = (a: number, b: number) => number;
const divide: MathFn = (a, b) => a / b;

// Overloads
function parse(input: string): number;
function parse(input: number): string;
function parse(input: string | number): string | number {
  return typeof input === "string" ? Number(input) : String(input);
}

// Void vs never
function log(msg: string): void { console.log(msg); }
function fail(msg: string): never { throw new Error(msg); }

// this parameter
function onClick(this: HTMLButtonElement, e: Event) {
  this.disabled = true;
}

// Destructured parameters
function createUser({ name, age }: { name: string; age: number }) {
  return { name, age, id: Math.random() };
}
```

## Generics

```typescript
// Generic function
function identity<T>(value: T): T {
  return value;
}
identity<string>("hello");
identity(42);                  // inferred as number

// Multiple type params
function pair<T, U>(a: T, b: U): [T, U] {
  return [a, b];
}

// Generic interface
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
}

// Generic type alias
type Result<T, E = Error> = { ok: true; value: T } | { ok: false; error: E };

// Generic class
class Stack<T> {
  private items: T[] = [];
  push(item: T): void { this.items.push(item); }
  pop(): T | undefined { return this.items.pop(); }
}

// Generic constraints
function getLength<T extends { length: number }>(item: T): number {
  return item.length;
}

// keyof constraint
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

// Default type parameter
interface Container<T = string> {
  value: T;
}
```

## Utility Types

| Utility | Description | Example |
|---|---|---|
| `Partial<T>` | All properties optional | `Partial<User>` |
| `Required<T>` | All properties required | `Required<User>` |
| `Readonly<T>` | All properties readonly | `Readonly<User>` |
| `Pick<T, K>` | Select specific properties | `Pick<User, "id" \| "name">` |
| `Omit<T, K>` | Remove specific properties | `Omit<User, "password">` |
| `Record<K, V>` | Object type with key → value | `Record<string, number>` |
| `Exclude<U, T>` | Remove types from union | `Exclude<"a"\|"b"\|"c", "a">` → `"b"\|"c"` |
| `Extract<U, T>` | Keep matching types from union | `Extract<string\|number, string>` → `string` |
| `NonNullable<T>` | Remove null & undefined | `NonNullable<string \| null>` → `string` |
| `ReturnType<F>` | Return type of function | `ReturnType<typeof fn>` |
| `Parameters<F>` | Parameter types as tuple | `Parameters<typeof fn>` |
| `Awaited<T>` | Unwrap Promise type | `Awaited<Promise<string>>` → `string` |
| `InstanceType<C>` | Instance type of class | `InstanceType<typeof MyClass>` |
| `ConstructorParameters<C>` | Constructor param types | `ConstructorParameters<typeof MyClass>` |
| `ThisParameterType<F>` | Type of `this` param | |
| `NoInfer<T>` | Prevent type inference (5.4+) | |

### Composing Utility Types
```typescript
type UserUpdate = Partial<Pick<User, "name" | "email">>;
type PublicUser = Readonly<Omit<User, "password">>;
type CreateUser = Required<Pick<User, "name" | "email">> & Partial<Omit<User, "name" | "email">>;
```

## Type Narrowing

```typescript
// typeof
if (typeof value === "string") { /* string here */ }

// instanceof
if (error instanceof TypeError) { /* TypeError here */ }

// in operator
if ("email" in user) { /* has email property */ }

// Truthiness
if (value) { /* non-null, non-undefined, non-empty */ }

// Equality
if (value === null) { /* null here */ }
if (value != null) { /* not null or undefined */ }

// Discriminated unions
type Shape =
  | { kind: "circle"; radius: number }
  | { kind: "square"; side: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case "circle": return Math.PI * shape.radius ** 2;
    case "square": return shape.side ** 2;
  }
}

// Type predicate (custom type guard)
function isString(value: unknown): value is string {
  return typeof value === "string";
}

// Assertion function
function assertDefined<T>(val: T | null | undefined): asserts val is T {
  if (val == null) throw new Error("Value is null/undefined");
}
```

## Classes

```typescript
class Animal {
  // Properties
  public name: string;
  private _age: number;
  protected species: string;
  readonly id: number;
  static count: number = 0;

  // Constructor
  constructor(name: string, age: number) {
    this.name = name;
    this._age = age;
    this.species = "Unknown";
    this.id = ++Animal.count;
  }

  // Shorthand constructor (auto-assign)
  // constructor(public name: string, private _age: number) {}

  // Getter / Setter
  get age(): number { return this._age; }
  set age(val: number) {
    if (val < 0) throw new Error("Invalid age");
    this._age = val;
  }

  // Method
  speak(): string {
    return `${this.name} makes a sound`;
  }

  // Static method
  static getCount(): number {
    return Animal.count;
  }
}

// Inheritance
class Dog extends Animal {
  constructor(name: string, age: number, public breed: string) {
    super(name, age);
    this.species = "Dog";
  }

  override speak(): string {
    return `${this.name} barks`;
  }
}

// Abstract class
abstract class Shape {
  abstract area(): number;
  describe(): string {
    return `Shape with area ${this.area()}`;
  }
}

// Implements interface
interface Serializable {
  serialize(): string;
}

class User implements Serializable {
  constructor(public name: string) {}
  serialize(): string {
    return JSON.stringify(this);
  }
}
```

### Access Modifiers

| Modifier | Class | Subclass | Outside |
|---|---|---|---|
| `public` (default) | ✅ | ✅ | ✅ |
| `protected` | ✅ | ✅ | ❌ |
| `private` | ✅ | ❌ | ❌ |
| `#field` (ES private) | ✅ | ❌ | ❌ (truly private) |

## Advanced Types

### Mapped Types
```typescript
type Optional<T> = { [K in keyof T]?: T[K] };
type ReadonlyAll<T> = { readonly [K in keyof T]: T[K] };
type Mutable<T> = { -readonly [K in keyof T]: T[K] };         // remove readonly
type Concrete<T> = { [K in keyof T]-?: T[K] };                // remove optional

// With remapping (4.1+)
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};
```

### Conditional Types
```typescript
type IsString<T> = T extends string ? true : false;
type Flatten<T> = T extends Array<infer U> ? U : T;
type UnwrapPromise<T> = T extends Promise<infer U> ? UnwrapPromise<U> : T;

// Distributive conditional types
type ToArray<T> = T extends any ? T[] : never;
// ToArray<string | number> → string[] | number[]
```

### Template Literal Types
```typescript
type EventName = `on${Capitalize<string>}`;       // "onClick", "onHover", etc.
type HttpMethod = "GET" | "POST" | "PUT" | "DELETE";
type Endpoint = `/${string}`;
type Route = `${HttpMethod} ${Endpoint}`;          // "GET /users", etc.

// Built-in string manipulation types
type U = Uppercase<"hello">;       // "HELLO"
type L = Lowercase<"HELLO">;       // "hello"
type C = Capitalize<"hello">;      // "Hello"
type N = Uncapitalize<"Hello">;    // "hello"
```

### Indexed Access Types
```typescript
type NameType = User["name"];                       // string
type IdOrName = User["id" | "name"];                // number | string
type ArrayElement = string[][number];               // string
```

### Infer Keyword
```typescript
type ReturnOf<T> = T extends (...args: any[]) => infer R ? R : never;
type FirstArg<T> = T extends (first: infer A, ...rest: any[]) => any ? A : never;
type ElementOf<T> = T extends (infer E)[] ? E : T;
type PromiseValue<T> = T extends Promise<infer V> ? V : T;
```

## Modules

```typescript
// Named exports
export const PI = 3.14;
export function add(a: number, b: number) { return a + b; }
export interface Config { debug: boolean; }
export type ID = string | number;

// Default export
export default class App { /* ... */ }

// Named imports
import { add, PI, type Config } from "./math";

// Default import
import App from "./App";

// Rename
import { add as sum } from "./math";

// Namespace import
import * as MathUtils from "./math";

// Re-export
export { add } from "./math";
export { default as App } from "./App";
export * from "./utils";

// Type-only imports (erased at runtime)
import type { Config } from "./config";
export type { Config };

// Dynamic import
const module = await import("./heavy-module");
```

## Async / Await

```typescript
// Async function
async function fetchUser(id: number): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) throw new Error("Failed to fetch");
  return response.json();
}

// Promise types
type AsyncResult = Promise<string>;
function delayed(): Promise<void> {
  return new Promise(resolve => setTimeout(resolve, 1000));
}

// Concurrent execution
const [user, posts] = await Promise.all([
  fetchUser(1),
  fetchPosts(1),
]);

// Promise.allSettled
const results = await Promise.allSettled([task1(), task2()]);
results.forEach(r => {
  if (r.status === "fulfilled") console.log(r.value);
  else console.log(r.reason);
});

// Async iteration
async function* generate(): AsyncGenerator<number> {
  yield 1;
  yield 2;
}
for await (const val of generate()) { /* ... */ }
```

## Error Handling

```typescript
// Try / catch (error is unknown)
try {
  riskyOperation();
} catch (error) {
  if (error instanceof Error) {
    console.error(error.message);
    console.error(error.stack);
  }
}

// Custom error class
class AppError extends Error {
  constructor(
    message: string,
    public code: number,
    public context?: Record<string, unknown>
  ) {
    super(message);
    this.name = "AppError";
  }
}

// Result pattern (no exceptions)
type Result<T, E = Error> =
  | { success: true; data: T }
  | { success: false; error: E };

function safeParse(json: string): Result<unknown> {
  try {
    return { success: true, data: JSON.parse(json) };
  } catch (e) {
    return { success: false, error: e as Error };
  }
}
```

## Decorators (5.0+ Stage 3)

```typescript
// Class decorator
function sealed(constructor: Function) {
  Object.seal(constructor);
  Object.seal(constructor.prototype);
}

// Method decorator
function log(_target: any, key: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    console.log(`Calling ${key} with`, args);
    return original.apply(this, args);
  };
}

@sealed
class Example {
  @log
  greet(name: string) {
    return `Hello, ${name}`;
  }
}
```

## Declaration Files (.d.ts)

```typescript
// Declare global variable
declare const API_URL: string;

// Declare module (for untyped npm packages)
declare module "untyped-lib" {
  export function doSomething(input: string): number;
  export default function main(): void;
}

// Ambient module (CSS, images, etc.)
declare module "*.css" {
  const styles: Record<string, string>;
  export default styles;
}
declare module "*.png" {
  const src: string;
  export default src;
}

// Augment existing module
declare module "express" {
  interface Request {
    user?: { id: string; role: string };
  }
}

// Global augmentation
declare global {
  interface Window {
    analytics: Analytics;
  }
}
```

## Common Patterns

### Type-safe Event Emitter
```typescript
type EventMap = {
  click: { x: number; y: number };
  change: { value: string };
};

function on<K extends keyof EventMap>(event: K, handler: (data: EventMap[K]) => void) {
  /* ... */
}
on("click", (data) => console.log(data.x));  // data is { x, y }
```

### Builder Pattern
```typescript
class QueryBuilder<T> {
  private filters: string[] = [];
  where(condition: string): this {
    this.filters.push(condition);
    return this;
  }
  build(): string {
    return `SELECT * WHERE ${this.filters.join(" AND ")}`;
  }
}
```

### Branded / Nominal Types
```typescript
type USD = number & { __brand: "USD" };
type EUR = number & { __brand: "EUR" };

function usd(amount: number): USD { return amount as USD; }
function eur(amount: number): EUR { return amount as EUR; }

function addUSD(a: USD, b: USD): USD { return (a + b) as USD; }
// addUSD(usd(10), eur(20)); // ❌ Type error!
```

### Exhaustive Check
```typescript
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${value}`);
}

switch (shape.kind) {
  case "circle": return /* ... */;
  case "square": return /* ... */;
  default: return assertNever(shape); // compile error if case is missed
}
```

### Readonly Deep
```typescript
type DeepReadonly<T> = {
  readonly [K in keyof T]: T[K] extends object ? DeepReadonly<T[K]> : T[K];
};
```

### Strict Object.keys
```typescript
function typedKeys<T extends object>(obj: T): (keyof T)[] {
  return Object.keys(obj) as (keyof T)[];
}
```

### Zod-style Validation (type inference)
```typescript
import { z } from "zod";

const UserSchema = z.object({
  name: z.string(),
  age: z.number().min(0),
  email: z.string().email().optional(),
});

type User = z.infer<typeof UserSchema>;  // auto-inferred type
const user = UserSchema.parse(rawData);  // runtime validated
```

## Useful Compiler Flags

| Flag | Description |
|---|---|
| `strict` | Enables all strict checks |
| `noImplicitAny` | Error on implicit `any` |
| `strictNullChecks` | `null`/`undefined` not assignable to other types |
| `strictFunctionTypes` | Strict function parameter checking |
| `noUncheckedIndexedAccess` | Indexed access adds `undefined` |
| `exactOptionalPropertyTypes` | Distinguish `undefined` from missing |
| `noImplicitReturns` | Error on missing return statements |
| `noFallthroughCasesInSwitch` | Error on fallthrough switch cases |
| `noUnusedLocals` | Error on unused variables |
| `noUnusedParameters` | Error on unused parameters |
| `isolatedModules` | Ensure compatibility with single-file transpilers |
| `verbatimModuleSyntax` | Enforce explicit `type` imports (5.0+) |

## Quick Reference: Common Gotchas

| Gotcha | Explanation |
|---|---|
| `{}` is not empty object | `{}` accepts anything except `null`/`undefined`. Use `Record<string, never>` for truly empty. |
| `object` vs `Object` | Use lowercase `object`. `Object` includes primitives. |
| `any` vs `unknown` | Prefer `unknown` — forces narrowing before use. |
| Enums at runtime | Enums generate JS code. Use `as const` objects for zero-cost alternative. |
| `readonly` is shallow | Only prevents reassignment, not mutation of nested objects. |
| Array `.filter()` | Doesn't narrow type — use type predicate: `.filter((x): x is T => ...)` |
| Optional vs `undefined` | `{ x?: number }` allows missing key; `{ x: number \| undefined }` requires key. |
| Type assertions aren't safe | `as` bypasses checking. Prefer narrowing or `satisfies`. |
| `satisfies` vs `as` | `satisfies` validates without widening; `as` overrides type. |
| Index signatures | `obj[key]` returns `T`, not `T \| undefined` unless `noUncheckedIndexedAccess` is on. |

---

*Applies to TypeScript 5.x. Some features require specific versions as noted.*
