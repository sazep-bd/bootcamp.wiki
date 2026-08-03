# 14.4 TypeScript with React

## Why TypeScript + React?

TypeScript catches prop errors, ensures correct hook usage, and provides autocomplete for your entire component API — before you even run the app.

> **Video:** [React TypeScript Tutorial for Beginners](https://www.youtube.com/watch?v=FJDVKeh7RJI) — Codevolution

> **Video:** [React + TypeScript — The Best Patterns](https://www.youtube.com/watch?v=TPACABQTHvM) — Jack Herrington

---

## Typing Props

```tsx
// Basic props
interface ButtonProps {
  label: string;
  variant?: "primary" | "secondary" | "danger";
  disabled?: boolean;
  onClick: () => void;
}

function Button({ label, variant = "primary", disabled, onClick }: ButtonProps) {
  return (
    <button onClick={onClick} disabled={disabled} className={`btn-${variant}`}>
      {label}
    </button>
  );
}

// Usage — TS catches errors immediately
<Button label="Submit" onClick={() => {}} />          // ✓
<Button label={42} onClick={() => {}} />              // ✗ label must be string
<Button label="Go" variant="orange" onClick={() => {}} /> // ✗ invalid variant
<Button label="Go" />                                  // ✗ onClick is required
```

---

## Children Prop

```tsx
// Accepts any React content
interface CardProps {
  title: string;
  children: React.ReactNode;
}

function Card({ title, children }: CardProps) {
  return (
    <div className="card">
      <h3>{title}</h3>
      <div>{children}</div>
    </div>
  );
}

// Only accepts a render function
interface ListProps<T> {
  items: T[];
  renderItem: (item: T) => React.ReactNode;
}

function List<T>({ items, renderItem }: ListProps<T>) {
  return <ul>{items.map(renderItem)}</ul>;
}

<List items={users} renderItem={(user) => <li key={user.id}>{user.name}</li>} />
```

---

## Typing Hooks

### useState

```tsx
// Inferred type
const [count, setCount] = useState(0); // number

// Explicit type (when initial is null or complex)
const [user, setUser] = useState<User | null>(null);
const [posts, setPosts] = useState<Post[]>([]);

// Union state
type ModalState = { open: false } | { open: true; content: string };
const [modal, setModal] = useState<ModalState>({ open: false });
```

### useRef

```tsx
// DOM element ref
const inputRef = useRef<HTMLInputElement>(null);

// Mutable value ref
const timerRef = useRef<number | null>(null);

// Usage
<input ref={inputRef} />
inputRef.current?.focus();
```

### useReducer

```tsx
type State = {
  count: number;
  error: string | null;
};

type Action =
  | { type: "increment" }
  | { type: "decrement" }
  | { type: "set"; payload: number }
  | { type: "error"; message: string };

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case "increment":
      return { ...state, count: state.count + 1 };
    case "decrement":
      return { ...state, count: state.count - 1 };
    case "set":
      return { ...state, count: action.payload };
    case "error":
      return { ...state, error: action.message };
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0, error: null });
dispatch({ type: "increment" });       // ✓
dispatch({ type: "set", payload: 5 }); // ✓
dispatch({ type: "set" });             // ✗ Error: missing payload
```

---

## Event Handlers

```tsx
function Form() {
  const handleChange = (e: React.ChangeEvent<HTMLInputElement>) => {
    console.log(e.target.value);
  };

  const handleSubmit = (e: React.FormEvent<HTMLFormElement>) => {
    e.preventDefault();
  };

  const handleClick = (e: React.MouseEvent<HTMLButtonElement>) => {
    console.log(e.clientX, e.clientY);
  };

  const handleKeyDown = (e: React.KeyboardEvent<HTMLInputElement>) => {
    if (e.key === "Enter") { /* ... */ }
  };

  return (
    <form onSubmit={handleSubmit}>
      <input onChange={handleChange} onKeyDown={handleKeyDown} />
      <button onClick={handleClick}>Submit</button>
    </form>
  );
}
```

### Common Event Types

| Event | Type |
|-------|------|
| Input change | `React.ChangeEvent<HTMLInputElement>` |
| Select change | `React.ChangeEvent<HTMLSelectElement>` |
| Form submit | `React.FormEvent<HTMLFormElement>` |
| Button click | `React.MouseEvent<HTMLButtonElement>` |
| Key press | `React.KeyboardEvent<HTMLInputElement>` |
| Focus/blur | `React.FocusEvent<HTMLInputElement>` |

---

## Generic Components

```tsx
// Generic select component
interface SelectProps<T> {
  options: T[];
  value: T;
  onChange: (value: T) => void;
  getLabel: (option: T) => string;
  getValue: (option: T) => string;
}

function Select<T>({ options, value, onChange, getLabel, getValue }: SelectProps<T>) {
  return (
    <select
      value={getValue(value)}
      onChange={(e) => {
        const selected = options.find(o => getValue(o) === e.target.value);
        if (selected) onChange(selected);
      }}
    >
      {options.map(option => (
        <option key={getValue(option)} value={getValue(option)}>
          {getLabel(option)}
        </option>
      ))}
    </select>
  );
}

// Usage — fully typed
<Select
  options={users}
  value={selectedUser}
  onChange={setSelectedUser}
  getLabel={(u) => u.name}
  getValue={(u) => String(u.id)}
/>
```

---

## Typing Context

```tsx
interface AuthContextType {
  user: User | null;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  isLoading: boolean;
}

const AuthContext = createContext<AuthContextType | null>(null);

// Custom hook with type safety
function useAuth(): AuthContextType {
  const context = useContext(AuthContext);
  if (!context) {
    throw new Error("useAuth must be used within AuthProvider");
  }
  return context;
}

// Provider
function AuthProvider({ children }: { children: React.ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  const login = async (email: string, password: string) => { /* ... */ };
  const logout = () => { /* ... */ };

  return (
    <AuthContext.Provider value={{ user, login, logout, isLoading }}>
      {children}
    </AuthContext.Provider>
  );
}
```

---

## Extending HTML Element Props

```tsx
// Button that extends native button props
interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement> {
  variant?: "primary" | "secondary";
  isLoading?: boolean;
}

function Button({ variant = "primary", isLoading, children, ...props }: ButtonProps) {
  return (
    <button className={`btn-${variant}`} disabled={isLoading} {...props}>
      {isLoading ? "Loading..." : children}
    </button>
  );
}

// Inherits all native button props (onClick, disabled, type, etc.)
<Button variant="primary" type="submit" onClick={handleClick}>Submit</Button>
```

---

## Summary

- Type props with interfaces — TS catches wrong props at compile time
- `React.ReactNode` for children that accept any content
- Generic components (`<T>`) for reusable, type-safe UI
- Type events: `React.ChangeEvent<HTMLInputElement>`, `React.FormEvent`, etc.
- Extend `React.HTMLAttributes` to wrap native elements
- Use discriminated unions for complex component state

---

**Next:** [14.5 TypeScript with Express →](14-05-TypeScript-with-Express)
