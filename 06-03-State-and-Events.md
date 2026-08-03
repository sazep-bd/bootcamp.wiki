# 6.3 State and Events

## What is State?

**State** is data that changes over time. When state changes, React re-renders the component to reflect the new data.

Props = data passed in (read-only)
State = data managed internally (changeable)

> **Video:** [useState in React — Complete Guide](https://www.youtube.com/watch?v=O6P86uwfdR0) — Web Dev Simplified

> **Note:** React's "re-rendering" is what makes it powerful. When state changes, React compares the old and new UI (Virtual DOM diffing), calculates the minimum DOM changes needed, and applies them efficiently. You never manually update the DOM — you just update state and React handles the rest.

---

## useState Hook

```jsx
import { useState } from "react";

function Counter() {
  const [count, setCount] = useState(0);
  //     ↑ value  ↑ setter     ↑ initial value

  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
      <button onClick={() => setCount(count - 1)}>Decrement</button>
      <button onClick={() => setCount(0)}>Reset</button>
    </div>
  );
}
```

### Rules of useState

```jsx
// ✓ Correct: call at top level
function MyComponent() {
  const [name, setName] = useState("");
  const [age, setAge] = useState(0);

  // ✗ Wrong: don't call inside conditions or loops
  // if (something) { const [x, setX] = useState(0); }
}
```

### Updating State Based on Previous State

```jsx
// ✗ May be stale if called multiple times rapidly
setCount(count + 1);

// ✓ Always correct — uses latest state
setCount(prev => prev + 1);
```

---

## Event Handling

```jsx
function EventExamples() {
  const handleClick = () => {
    console.log("Clicked!");
  };

  const handleChange = (e) => {
    console.log("Input value:", e.target.value);
  };

  const handleSubmit = (e) => {
    e.preventDefault(); // Prevent page reload
    console.log("Form submitted!");
  };

  return (
    <div>
      <button onClick={handleClick}>Click Me</button>
      <input onChange={handleChange} />
      <form onSubmit={handleSubmit}>
        <button type="submit">Submit</button>
      </form>
    </div>
  );
}
```

**Note:** React events are camelCase (`onClick`, not `onclick`).

---

## Forms with State

### Controlled Components

The React way — state drives the input value:

```jsx
import { useState } from "react";

function LoginForm() {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    setError("");

    if (!email || !password) {
      setError("All fields are required");
      return;
    }

    console.log("Logging in with:", { email, password });
    // Call API here
  };

  return (
    <form onSubmit={handleSubmit}>
      {error && <p className="error">{error}</p>}

      <label htmlFor="email">Email</label>
      <input
        id="email"
        type="email"
        value={email}
        onChange={(e) => setEmail(e.target.value)}
        placeholder="you@example.com"
      />

      <label htmlFor="password">Password</label>
      <input
        id="password"
        type="password"
        value={password}
        onChange={(e) => setPassword(e.target.value)}
        placeholder="Your password"
      />

      <button type="submit">Log In</button>
    </form>
  );
}
```

### Managing Multiple Fields

```jsx
function RegistrationForm() {
  const [formData, setFormData] = useState({
    name: "",
    email: "",
    password: "",
  });

  const handleChange = (e) => {
    const { name, value } = e.target;
    setFormData(prev => ({ ...prev, [name]: value }));
  };

  const handleSubmit = (e) => {
    e.preventDefault();
    console.log("Form data:", formData);
  };

  return (
    <form onSubmit={handleSubmit}>
      <input name="name" value={formData.name} onChange={handleChange} placeholder="Name" />
      <input name="email" value={formData.email} onChange={handleChange} placeholder="Email" />
      <input name="password" type="password" value={formData.password} onChange={handleChange} placeholder="Password" />
      <button type="submit">Register</button>
    </form>
  );
}
```

---

## State with Objects and Arrays

### Objects

```jsx
const [user, setUser] = useState({ name: "Alice", age: 28 });

// ✗ Wrong: mutating state directly
// user.name = "Bob";

// ✓ Correct: create a new object
setUser({ ...user, name: "Bob" });
setUser(prev => ({ ...prev, age: prev.age + 1 }));
```

### Arrays

```jsx
const [items, setItems] = useState(["Apple", "Banana"]);

// Add item
setItems([...items, "Cherry"]);

// Remove item
setItems(items.filter(item => item !== "Banana"));

// Update item
setItems(items.map(item => item === "Apple" ? "Avocado" : item));
```

### Array of Objects (Common Pattern)

```jsx
const [todos, setTodos] = useState([
  { id: 1, text: "Learn React", done: false },
  { id: 2, text: "Build a project", done: false },
]);

// Toggle a todo
const toggleTodo = (id) => {
  setTodos(prev =>
    prev.map(todo =>
      todo.id === id ? { ...todo, done: !todo.done } : todo
    )
  );
};

// Delete a todo
const deleteTodo = (id) => {
  setTodos(prev => prev.filter(todo => todo.id !== id));
};

// Add a todo
const addTodo = (text) => {
  setTodos(prev => [...prev, { id: Date.now(), text, done: false }]);
};
```

---

## Lifting State Up

When two components need to share state, move it to their common parent:

```jsx
function App() {
  const [searchTerm, setSearchTerm] = useState("");

  return (
    <div>
      <SearchBar value={searchTerm} onChange={setSearchTerm} />
      <SearchResults query={searchTerm} />
    </div>
  );
}

function SearchBar({ value, onChange }) {
  return (
    <input
      value={value}
      onChange={(e) => onChange(e.target.value)}
      placeholder="Search..."
    />
  );
}

function SearchResults({ query }) {
  // Filter results based on query
  return <p>Showing results for: {query}</p>;
}
```

---

## Practice: Toggle Component

```jsx
import { useState } from "react";

function ToggleTheme() {
  const [isDark, setIsDark] = useState(false);

  return (
    <div style={{
      background: isDark ? "#1a1a1a" : "#ffffff",
      color: isDark ? "#ffffff" : "#1a1a1a",
      padding: "2rem",
      minHeight: "100vh",
    }}>
      <h1>{isDark ? "Dark" : "Light"} Mode</h1>
      <button onClick={() => setIsDark(prev => !prev)}>
        Toggle Theme
      </button>
    </div>
  );
}
```

---

## Summary

- `useState` manages state that triggers re-renders
- Call `useState` at the top level of components only
- Use setter functions (never mutate state directly)
- Use spread (`...`) to update objects and arrays immutably
- Controlled inputs: React state drives the input value
- Lift state up to share between sibling components

---

**Next:** [6.4 Effects and Data Fetching →](06-04-Effects-and-Data-Fetching)
