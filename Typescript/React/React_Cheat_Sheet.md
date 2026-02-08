# React Cheat Sheet

## Project Setup

```bash
# Vite (recommended)
npm create vite@latest my-app -- --template react-ts
cd my-app && npm install && npm run dev

# Next.js
npx create-next-app@latest my-app --typescript --app

# Remix
npx create-remix@latest my-app

# CRA (legacy, not recommended)
npx create-react-app my-app --template typescript
```

## Components

### Function Component
```tsx
function Greeting({ name }: { name: string }) {
  return <h1>Hello, {name}!</h1>;
}

// Arrow function
const Greeting = ({ name }: { name: string }) => {
  return <h1>Hello, {name}!</h1>;
};

// With explicit typing
const Greeting: React.FC<{ name: string }> = ({ name }) => {
  return <h1>Hello, {name}!</h1>;
};
```

### Props

```tsx
// Define props interface
interface CardProps {
  title: string;
  subtitle?: string;               // optional
  count: number;
  tags: string[];
  variant: "primary" | "secondary"; // literal union
  onClick: () => void;
  onChange: (value: string) => void;
  children: React.ReactNode;        // accepts anything renderable
  style?: React.CSSProperties;
  className?: string;
  as?: React.ElementType;           // polymorphic component
}

function Card({ title, subtitle, children, ...rest }: CardProps) {
  return (
    <div {...rest}>
      <h2>{title}</h2>
      {subtitle && <h3>{subtitle}</h3>}
      {children}
    </div>
  );
}

// Default props
function Button({ variant = "primary", size = "md" }: ButtonProps) {
  return <button className={`btn-${variant} btn-${size}`} />;
}

// Spread HTML attributes
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  label: string;
}
function Input({ label, ...props }: InputProps) {
  return (
    <label>
      {label}
      <input {...props} />
    </label>
  );
}
```

### Common Prop Types
| Type | Use For |
|---|---|
| `React.ReactNode` | Children — anything renderable (string, JSX, null, arrays) |
| `React.ReactElement` | Only JSX elements (no strings, numbers) |
| `React.CSSProperties` | Inline style objects |
| `React.ChangeEvent<HTMLInputElement>` | Input change events |
| `React.MouseEvent<HTMLButtonElement>` | Click events |
| `React.FormEvent<HTMLFormElement>` | Form submit events |
| `React.KeyboardEvent` | Keyboard events |
| `React.RefObject<HTMLDivElement>` | Ref to DOM element |
| `React.ElementType` | Component or HTML tag string |
| `React.ComponentProps<typeof Comp>` | Infer props from a component |

## JSX Essentials

```tsx
// Expressions in JSX
<p>{user.name}</p>
<p>{isActive ? "Yes" : "No"}</p>
<p>{count > 0 && <span>{count}</span>}</p>

// Lists (always use key)
{items.map(item => (
  <li key={item.id}>{item.name}</li>
))}

// Conditional rendering
{isLoggedIn ? <Dashboard /> : <Login />}
{error && <ErrorMessage error={error} />}
{status === "loading" && <Spinner />}

// Fragment (no extra DOM node)
<>
  <h1>Title</h1>
  <p>Body</p>
</>
// or <React.Fragment key={id}>...</React.Fragment> (when key needed)

// Dynamic tag
const Tag = isHeader ? "h1" : "p";
<Tag>{text}</Tag>

// Dangerously set HTML
<div dangerouslySetInnerHTML={{ __html: htmlString }} />

// Style
<div style={{ color: "red", fontSize: 16, marginTop: "1rem" }} />

// className (not class)
<div className={`card ${isActive ? "active" : ""}`} />
<div className={clsx("card", isActive && "active", size)} />  // with clsx
```

## Hooks

### useState
```tsx
const [count, setCount] = useState(0);
const [user, setUser] = useState<User | null>(null);
const [items, setItems] = useState<string[]>([]);

// Update
setCount(5);                          // direct value
setCount(prev => prev + 1);          // functional update (preferred)

// Objects / arrays (always return new reference)
setUser(prev => ({ ...prev!, name: "Alice" }));
setItems(prev => [...prev, "new item"]);
setItems(prev => prev.filter(item => item !== "remove me"));
setItems(prev => prev.map(item =>
  item.id === id ? { ...item, done: true } : item
));

// Lazy initialization (expensive initial value)
const [data, setData] = useState(() => computeExpensiveDefault());
```

### useEffect
```tsx
// Runs after every render
useEffect(() => {
  document.title = `Count: ${count}`;
});

// Runs once on mount
useEffect(() => {
  fetchData();
}, []);

// Runs when dependencies change
useEffect(() => {
  fetchUser(userId);
}, [userId]);

// Cleanup (runs before re-run and on unmount)
useEffect(() => {
  const handler = (e: KeyboardEvent) => { /* ... */ };
  window.addEventListener("keydown", handler);
  return () => window.removeEventListener("keydown", handler);
}, []);

// Abort fetch on cleanup
useEffect(() => {
  const controller = new AbortController();
  fetch(url, { signal: controller.signal })
    .then(res => res.json())
    .then(setData)
    .catch(err => {
      if (err.name !== "AbortError") setError(err);
    });
  return () => controller.abort();
}, [url]);
```

### useRef
```tsx
// DOM reference
const inputRef = useRef<HTMLInputElement>(null);
inputRef.current?.focus();

<input ref={inputRef} />

// Mutable value (persists across renders, no re-render on change)
const renderCount = useRef(0);
renderCount.current += 1;

const prevValue = useRef(value);
useEffect(() => {
  prevValue.current = value;
}, [value]);

// Callback ref
const [node, setNode] = useState<HTMLDivElement | null>(null);
<div ref={setNode} />  // setNode called with DOM node
```

### useMemo & useCallback
```tsx
// Memoize expensive computation
const sortedItems = useMemo(() => {
  return items.toSorted((a, b) => a.name.localeCompare(b.name));
}, [items]);

// Memoize object/array to stabilize reference
const filters = useMemo(() => ({ status, role }), [status, role]);

// Memoize callback to prevent child re-renders
const handleClick = useCallback((id: string) => {
  setSelected(id);
}, []);

// useCallback is shorthand for:
// useMemo(() => (id: string) => setSelected(id), [])
```

### useReducer
```tsx
interface State {
  count: number;
  error: string | null;
}

type Action =
  | { type: "increment" }
  | { type: "decrement" }
  | { type: "reset"; payload: number }
  | { type: "error"; payload: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "increment": return { ...state, count: state.count + 1 };
    case "decrement": return { ...state, count: state.count - 1 };
    case "reset":     return { ...state, count: action.payload, error: null };
    case "error":     return { ...state, error: action.payload };
    default:          return state;
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0, error: null });

dispatch({ type: "increment" });
dispatch({ type: "reset", payload: 0 });
```

### useContext
```tsx
// 1. Create context
interface ThemeContext {
  theme: "light" | "dark";
  toggle: () => void;
}
const ThemeCtx = createContext<ThemeContext | null>(null);

// 2. Provider
function ThemeProvider({ children }: { children: React.ReactNode }) {
  const [theme, setTheme] = useState<"light" | "dark">("light");
  const toggle = useCallback(() => {
    setTheme(prev => (prev === "light" ? "dark" : "light"));
  }, []);

  return (
    <ThemeCtx.Provider value={{ theme, toggle }}>
      {children}
    </ThemeCtx.Provider>
  );
}

// 3. Custom hook (recommended)
function useTheme() {
  const ctx = useContext(ThemeCtx);
  if (!ctx) throw new Error("useTheme must be used within ThemeProvider");
  return ctx;
}

// 4. Consume
function Header() {
  const { theme, toggle } = useTheme();
  return <button onClick={toggle}>Current: {theme}</button>;
}
```

### useId
```tsx
function FormField({ label }: { label: string }) {
  const id = useId();
  return (
    <>
      <label htmlFor={id}>{label}</label>
      <input id={id} />
    </>
  );
}
```

### useDeferredValue & useTransition
```tsx
// Defer a value (keep showing old result while computing new)
const deferredQuery = useDeferredValue(query);
const results = useMemo(() => search(deferredQuery), [deferredQuery]);

// Transition (mark state update as non-urgent)
const [isPending, startTransition] = useTransition();

function handleSearch(value: string) {
  startTransition(() => {
    setSearchResults(heavyFilter(value));
  });
}
return isPending ? <Spinner /> : <Results data={searchResults} />;
```

### useImperativeHandle
```tsx
// Expose custom methods to parent via ref
interface InputHandle {
  focus: () => void;
  reset: () => void;
}

const FancyInput = forwardRef<InputHandle, InputProps>((props, ref) => {
  const inputRef = useRef<HTMLInputElement>(null);

  useImperativeHandle(ref, () => ({
    focus: () => inputRef.current?.focus(),
    reset: () => { if (inputRef.current) inputRef.current.value = ""; },
  }));

  return <input ref={inputRef} {...props} />;
});

// Parent
const ref = useRef<InputHandle>(null);
ref.current?.focus();
```

### useSyncExternalStore
```tsx
// Subscribe to external store (e.g., browser APIs)
const isOnline = useSyncExternalStore(
  (callback) => {
    window.addEventListener("online", callback);
    window.addEventListener("offline", callback);
    return () => {
      window.removeEventListener("online", callback);
      window.removeEventListener("offline", callback);
    };
  },
  () => navigator.onLine,         // client snapshot
  () => true,                     // server snapshot (SSR)
);
```

### React 19 Hooks

```tsx
// useActionState — form actions with pending state
const [state, formAction, isPending] = useActionState(
  async (prevState: State, formData: FormData) => {
    const result = await submitForm(formData);
    return result;
  },
  initialState,
);
<form action={formAction}>...</form>

// useFormStatus — access parent form status
function SubmitButton() {
  const { pending } = useFormStatus();
  return <button disabled={pending}>{pending ? "Saving..." : "Save"}</button>;
}

// useOptimistic — optimistic UI updates
const [optimisticItems, addOptimistic] = useOptimistic(
  items,
  (current, newItem: Item) => [...current, { ...newItem, pending: true }],
);

// use() — read promises and context
function UserProfile({ userPromise }: { userPromise: Promise<User> }) {
  const user = use(userPromise);  // suspends until resolved
  return <p>{user.name}</p>;
}
```

## Hooks Rules

1. Only call hooks at the **top level** — never inside loops, conditions, or nested functions
2. Only call hooks from **React function components** or **custom hooks**
3. Custom hooks must start with `use`
4. Hook call order must be **consistent** across renders

## Custom Hooks

```tsx
// useLocalStorage
function useLocalStorage<T>(key: string, initialValue: T) {
  const [value, setValue] = useState<T>(() => {
    const stored = localStorage.getItem(key);
    return stored ? JSON.parse(stored) : initialValue;
  });

  useEffect(() => {
    localStorage.setItem(key, JSON.stringify(value));
  }, [key, value]);

  return [value, setValue] as const;
}

// useDebounce
function useDebounce<T>(value: T, delay: number): T {
  const [debounced, setDebounced] = useState(value);
  useEffect(() => {
    const timer = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(timer);
  }, [value, delay]);
  return debounced;
}

// useFetch
function useFetch<T>(url: string) {
  const [data, setData] = useState<T | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<Error | null>(null);

  useEffect(() => {
    const controller = new AbortController();
    setLoading(true);
    fetch(url, { signal: controller.signal })
      .then(res => {
        if (!res.ok) throw new Error(`HTTP ${res.status}`);
        return res.json();
      })
      .then(setData)
      .catch(err => {
        if (err.name !== "AbortError") setError(err);
      })
      .finally(() => setLoading(false));
    return () => controller.abort();
  }, [url]);

  return { data, loading, error };
}

// useMediaQuery
function useMediaQuery(query: string): boolean {
  const [matches, setMatches] = useState(
    () => window.matchMedia(query).matches
  );
  useEffect(() => {
    const mq = window.matchMedia(query);
    const handler = (e: MediaQueryListEvent) => setMatches(e.matches);
    mq.addEventListener("change", handler);
    return () => mq.removeEventListener("change", handler);
  }, [query]);
  return matches;
}

// useClickOutside
function useClickOutside(ref: React.RefObject<HTMLElement>, handler: () => void) {
  useEffect(() => {
    const listener = (e: MouseEvent) => {
      if (!ref.current || ref.current.contains(e.target as Node)) return;
      handler();
    };
    document.addEventListener("mousedown", listener);
    return () => document.removeEventListener("mousedown", listener);
  }, [ref, handler]);
}

// useIntersectionObserver
function useIntersectionObserver(
  ref: React.RefObject<HTMLElement>,
  options?: IntersectionObserverInit,
) {
  const [isVisible, setIsVisible] = useState(false);
  useEffect(() => {
    if (!ref.current) return;
    const observer = new IntersectionObserver(
      ([entry]) => setIsVisible(entry.isIntersecting),
      options,
    );
    observer.observe(ref.current);
    return () => observer.disconnect();
  }, [ref, options]);
  return isVisible;
}
```

## Performance Optimization

### React.memo
```tsx
// Prevent re-renders when props haven't changed
const ExpensiveList = React.memo(function ExpensiveList({ items }: Props) {
  return items.map(item => <Item key={item.id} {...item} />);
});

// Custom comparison
const Chart = React.memo(ChartComponent, (prevProps, nextProps) => {
  return prevProps.data.length === nextProps.data.length;
});
```

### Lazy Loading & Code Splitting
```tsx
const HeavyComponent = lazy(() => import("./HeavyComponent"));

function App() {
  return (
    <Suspense fallback={<Spinner />}>
      <HeavyComponent />
    </Suspense>
  );
}

// Named export lazy loading
const MyComponent = lazy(() =>
  import("./components").then(mod => ({ default: mod.MyComponent }))
);
```

### Virtualization (for long lists)
```tsx
// react-window or @tanstack/react-virtual
import { FixedSizeList } from "react-window";

<FixedSizeList height={600} width={400} itemSize={50} itemCount={10000}>
  {({ index, style }) => (
    <div style={style}>{items[index].name}</div>
  )}
</FixedSizeList>
```

### Key Performance Rules
- Lift state up only as far as needed
- Avoid creating objects/arrays inline in JSX props
- Use `useMemo` / `useCallback` for expensive computations and stable references passed to memoized children
- Use `key` to force component remounts when needed
- Split context providers to avoid unnecessary re-renders
- Measure first with React DevTools Profiler before optimizing

## Event Handling

```tsx
// Click
<button onClick={() => handleClick(id)}>Click</button>
<button onClick={(e: React.MouseEvent) => e.stopPropagation()}>Click</button>

// Form submit
<form onSubmit={(e: React.FormEvent) => {
  e.preventDefault();
  handleSubmit();
}}>

// Input change
<input
  value={value}
  onChange={(e: React.ChangeEvent<HTMLInputElement>) => setValue(e.target.value)}
/>

// Keyboard
<input onKeyDown={(e: React.KeyboardEvent) => {
  if (e.key === "Enter") submit();
}} />

// Focus / Blur
<input onFocus={handleFocus} onBlur={handleBlur} />

// Drag
<div
  draggable
  onDragStart={handleDragStart}
  onDragOver={(e) => e.preventDefault()}
  onDrop={handleDrop}
/>
```

## Forms

### Controlled Components
```tsx
function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");

  const handleSubmit = (e: React.FormEvent) => {
    e.preventDefault();
    login({ email, password });
  };

  return (
    <form onSubmit={handleSubmit}>
      <input value={email} onChange={e => setEmail(e.target.value)} />
      <input type="password" value={password} onChange={e => setPassword(e.target.value)} />
      <button type="submit">Login</button>
    </form>
  );
}
```

### Uncontrolled with FormData
```tsx
function ContactForm() {
  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
    const formData = new FormData(e.currentTarget);
    const data = Object.fromEntries(formData);
    console.log(data);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" defaultValue="" />
      <input name="email" defaultValue="" />
      <button type="submit">Send</button>
    </form>
  );
}
```

### React 19 Form Actions
```tsx
function AddTodoForm() {
  const [state, formAction, isPending] = useActionState(
    async (prev: Todo[], formData: FormData) => {
      const todo = await createTodo(formData.get("title") as string);
      return [...prev, todo];
    },
    [],
  );

  return (
    <form action={formAction}>
      <input name="title" required />
      <button disabled={isPending}>
        {isPending ? "Adding..." : "Add Todo"}
      </button>
    </form>
  );
}
```

### Form Libraries
- **React Hook Form** — performant, minimal re-renders, `useForm()` API
- **Formik** — declarative, `<Formik>` + `<Field>` components
- **Zod + React Hook Form** — schema validation with type inference

## Error Boundaries

```tsx
// Class-based (no hook equivalent yet)
class ErrorBoundary extends React.Component<
  { children: React.ReactNode; fallback: React.ReactNode },
  { hasError: boolean; error: Error | null }
> {
  state = { hasError: false, error: null };

  static getDerivedStateFromError(error: Error) {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, info: React.ErrorInfo) {
    console.error("Error boundary caught:", error, info);
  }

  render() {
    if (this.state.hasError) return this.props.fallback;
    return this.props.children;
  }
}

// Usage
<ErrorBoundary fallback={<p>Something went wrong.</p>}>
  <App />
</ErrorBoundary>

// react-error-boundary library (recommended)
import { ErrorBoundary } from "react-error-boundary";

<ErrorBoundary
  fallbackRender={({ error, resetErrorBoundary }) => (
    <div>
      <p>Error: {error.message}</p>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  )}
  onReset={() => setQuery("")}
>
  <SearchResults query={query} />
</ErrorBoundary>
```

## Portals

```tsx
import { createPortal } from "react-dom";

function Modal({ children, isOpen }: { children: React.ReactNode; isOpen: boolean }) {
  if (!isOpen) return null;
  return createPortal(
    <div className="modal-overlay">
      <div className="modal-content">{children}</div>
    </div>,
    document.getElementById("modal-root")!
  );
}
```

## Suspense & Data Fetching

```tsx
// Suspense boundary
<Suspense fallback={<Spinner />}>
  <UserProfile userId={1} />
</Suspense>

// Nested suspense
<Suspense fallback={<PageSkeleton />}>
  <Header />
  <Suspense fallback={<ContentSkeleton />}>
    <MainContent />
  </Suspense>
</Suspense>

// With TanStack Query (recommended data fetching)
import { useQuery, useSuspenseQuery } from "@tanstack/react-query";

function UserProfile({ userId }: { userId: number }) {
  const { data, isLoading, error } = useQuery({
    queryKey: ["user", userId],
    queryFn: () => fetchUser(userId),
  });

  if (isLoading) return <Spinner />;
  if (error) return <ErrorDisplay error={error} />;
  return <p>{data.name}</p>;
}
```

## Common Patterns

### Compound Components
```tsx
function Tabs({ children }: { children: React.ReactNode }) {
  const [activeIndex, setActiveIndex] = useState(0);
  return (
    <TabsContext.Provider value={{ activeIndex, setActiveIndex }}>
      {children}
    </TabsContext.Provider>
  );
}

Tabs.List = function TabList({ children }: { children: React.ReactNode }) {
  return <div role="tablist">{children}</div>;
};

Tabs.Panel = function TabPanel({ index, children }: { index: number; children: React.ReactNode }) {
  const { activeIndex } = useTabsContext();
  return activeIndex === index ? <div>{children}</div> : null;
};

// Usage
<Tabs>
  <Tabs.List>
    <Tabs.Tab index={0}>Tab 1</Tabs.Tab>
    <Tabs.Tab index={1}>Tab 2</Tabs.Tab>
  </Tabs.List>
  <Tabs.Panel index={0}>Content 1</Tabs.Panel>
  <Tabs.Panel index={1}>Content 2</Tabs.Panel>
</Tabs>
```

### Render Props
```tsx
interface MouseTrackerProps {
  render: (position: { x: number; y: number }) => React.ReactNode;
}

function MouseTracker({ render }: MouseTrackerProps) {
  const [pos, setPos] = useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={e => setPos({ x: e.clientX, y: e.clientY })}>
      {render(pos)}
    </div>
  );
}

<MouseTracker render={({ x, y }) => <p>Mouse: {x}, {y}</p>} />
```

### HOC (Higher-Order Component)
```tsx
function withAuth<P extends object>(Component: React.ComponentType<P>) {
  return function AuthenticatedComponent(props: P) {
    const { user } = useAuth();
    if (!user) return <Navigate to="/login" />;
    return <Component {...props} />;
  };
}

const ProtectedDashboard = withAuth(Dashboard);
```

### Polymorphic Component
```tsx
type PolymorphicProps<E extends React.ElementType> = {
  as?: E;
  children: React.ReactNode;
} & Omit<React.ComponentPropsWithoutRef<E>, "as" | "children">;

function Box<E extends React.ElementType = "div">({
  as,
  children,
  ...props
}: PolymorphicProps<E>) {
  const Tag = as || "div";
  return <Tag {...props}>{children}</Tag>;
}

<Box as="section" id="main">Content</Box>
<Box as="a" href="/about">Link</Box>
```

## Styling Approaches

| Approach | Example |
|---|---|
| CSS Modules | `import styles from "./Button.module.css"` → `className={styles.button}` |
| Tailwind CSS | `className="flex items-center gap-2 p-4 bg-blue-500"` |
| CSS-in-JS (styled-components) | `` const Button = styled.button`color: red;` `` |
| Inline styles | `style={{ color: "red", fontSize: 16 }}` |
| clsx / classnames | `className={clsx("btn", isActive && "active", size)}` |
| Vanilla Extract | Zero-runtime CSS-in-TS |
| Panda CSS | Build-time CSS-in-JS |

## Routing (React Router v6+)

```tsx
import { BrowserRouter, Routes, Route, Link, useParams, useNavigate, Outlet } from "react-router-dom";

function App() {
  return (
    <BrowserRouter>
      <nav>
        <Link to="/">Home</Link>
        <Link to="/about">About</Link>
      </nav>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
        <Route path="/users" element={<UsersLayout />}>
          <Route index element={<UsersList />} />
          <Route path=":userId" element={<UserDetail />} />
        </Route>
        <Route path="*" element={<NotFound />} />
      </Routes>
    </BrowserRouter>
  );
}

// Nested layout
function UsersLayout() {
  return (
    <div>
      <h1>Users</h1>
      <Outlet />     {/* child route renders here */}
    </div>
  );
}

// Params & navigation
function UserDetail() {
  const { userId } = useParams<{ userId: string }>();
  const navigate = useNavigate();
  return (
    <div>
      <p>User: {userId}</p>
      <button onClick={() => navigate("/users")}>Back</button>
    </div>
  );
}

// Protected route
function ProtectedRoute({ children }: { children: React.ReactNode }) {
  const { user } = useAuth();
  if (!user) return <Navigate to="/login" replace />;
  return children;
}
```

## State Management

### When to Use What

| Scope | Solution |
|---|---|
| Local / component | `useState`, `useReducer` |
| Shared between siblings | Lift state to parent |
| Cross-cutting (theme, auth) | Context + `useReducer` |
| Complex client state | Zustand, Jotai, Redux Toolkit |
| Server/async state | TanStack Query, SWR |
| URL state | React Router search params |
| Form state | React Hook Form |

### Zustand (Minimal Store)
```tsx
import { create } from "zustand";

interface CounterStore {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
}

const useCounter = create<CounterStore>((set) => ({
  count: 0,
  increment: () => set((s) => ({ count: s.count + 1 })),
  decrement: () => set((s) => ({ count: s.count - 1 })),
  reset: () => set({ count: 0 }),
}));

function Counter() {
  const { count, increment } = useCounter();
  return <button onClick={increment}>{count}</button>;
}
```

### TanStack Query (Server State)
```tsx
import { QueryClient, QueryClientProvider, useQuery, useMutation, useQueryClient } from "@tanstack/react-query";

const queryClient = new QueryClient();

function App() {
  return (
    <QueryClientProvider client={queryClient}>
      <TodoList />
    </QueryClientProvider>
  );
}

function TodoList() {
  const { data, isLoading, error } = useQuery({
    queryKey: ["todos"],
    queryFn: fetchTodos,
    staleTime: 5 * 60 * 1000,     // 5 minutes
  });

  const queryClient = useQueryClient();

  const mutation = useMutation({
    mutationFn: createTodo,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ["todos"] });
    },
  });

  if (isLoading) return <Spinner />;
  if (error) return <Error error={error} />;
  return (
    <ul>
      {data.map(todo => <li key={todo.id}>{todo.title}</li>)}
    </ul>
  );
}
```

## Testing

```tsx
// Vitest + React Testing Library (recommended)
import { render, screen, fireEvent, waitFor } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import { describe, it, expect, vi } from "vitest";

describe("Counter", () => {
  it("increments on click", async () => {
    const user = userEvent.setup();
    render(<Counter />);

    expect(screen.getByText("Count: 0")).toBeInTheDocument();
    await user.click(screen.getByRole("button", { name: /increment/i }));
    expect(screen.getByText("Count: 1")).toBeInTheDocument();
  });

  it("calls onSubmit with form data", async () => {
    const handleSubmit = vi.fn();
    const user = userEvent.setup();
    render(<LoginForm onSubmit={handleSubmit} />);

    await user.type(screen.getByLabelText(/email/i), "test@example.com");
    await user.type(screen.getByLabelText(/password/i), "secret");
    await user.click(screen.getByRole("button", { name: /submit/i }));

    expect(handleSubmit).toHaveBeenCalledWith({
      email: "test@example.com",
      password: "secret",
    });
  });

  it("fetches and displays data", async () => {
    render(<UserProfile userId={1} />);
    expect(screen.getByText(/loading/i)).toBeInTheDocument();
    await waitFor(() => {
      expect(screen.getByText("Alice")).toBeInTheDocument();
    });
  });
});
```

### Testing Query Selectors (Priority Order)
1. `getByRole` — accessible roles (button, heading, textbox)
2. `getByLabelText` — form fields
3. `getByPlaceholderText` — inputs
4. `getByText` — visible text
5. `getByTestId` — last resort (`data-testid`)

## Accessibility (a11y) Essentials

```tsx
// Semantic HTML
<button> not <div onClick>
<nav>, <main>, <aside>, <header>, <footer>
<h1>–<h6> in proper hierarchy

// ARIA attributes
<button aria-label="Close dialog">×</button>
<div role="alert">{error}</div>
<input aria-describedby="help-text" />
<p id="help-text">Must be at least 8 characters</p>
<div aria-live="polite">{statusMessage}</div>
<button aria-expanded={isOpen} aria-controls="menu">Menu</button>

// Keyboard navigation
onKeyDown — handle Enter, Escape, Arrow keys
tabIndex={0}   — focusable
tabIndex={-1}  — programmatically focusable only

// Focus management
const ref = useRef<HTMLElement>(null);
useEffect(() => { ref.current?.focus(); }, [isOpen]);

// Skip link
<a href="#main-content" className="sr-only focus:not-sr-only">
  Skip to content
</a>
```

## Project Structure (Feature-Based)

```
src/
├── app/                    # App root, providers, router
│   ├── App.tsx
│   ├── providers.tsx
│   └── router.tsx
├── features/               # Feature modules
│   ├── auth/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── api.ts
│   │   ├── types.ts
│   │   └── index.ts        # public API
│   └── todos/
│       ├── components/
│       ├── hooks/
│       ├── api.ts
│       └── index.ts
├── shared/                 # Shared/reusable
│   ├── components/         # Button, Modal, etc.
│   ├── hooks/
│   ├── utils/
│   └── types/
├── assets/
└── main.tsx
```

## Quick Reference: Common Gotchas

| Gotcha | Explanation |
|---|---|
| State updates are async | Don't read state right after `setState` — use functional updates |
| Stale closures | Effects/callbacks capture stale values — add correct dependencies |
| Object/array as deps | `useEffect` uses `===` — memoize with `useMemo` or destructure |
| Infinite effect loops | Creating new objects/arrays in effect deps triggers re-runs |
| `key` resets state | Changing `key` remounts the component — use intentionally |
| Missing `key` on lists | React can't track items — always use stable, unique keys (not index) |
| `useEffect` for data | Consider TanStack Query or `use()` instead of manual fetch in effects |
| `&&` short-circuit | `{0 && <Component />}` renders `0` — use `{count > 0 && ...}` |
| Event handler in render | `onClick={handleClick(id)}` calls immediately — use `onClick={() => handleClick(id)}` |
| `ref.current` in effects | May be null — always null-check before use |

---

*Applies to React 18/19 with TypeScript. Some features are version-specific as noted.*
