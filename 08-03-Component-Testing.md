# 8.3 Component Testing

## What is Component Testing?

Component testing verifies that React components render correctly and respond to user interactions. We test from the **user's perspective** — what they see and do.

---

## Setup

```bash
npm install -D @testing-library/react @testing-library/jest-dom @testing-library/user-event jsdom
```

**vitest.config.js:**

```javascript
import { defineConfig } from "vitest/config";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  test: {
    globals: true,
    environment: "jsdom",
    setupFiles: "./src/test/setup.js",
  },
});
```

**src/test/setup.js:**

```javascript
import "@testing-library/jest-dom";
```

---

## Testing Philosophy

React Testing Library encourages testing **behavior, not implementation**:

```javascript
// ✗ Bad: testing implementation details
expect(component.state.count).toBe(5);

// ✓ Good: testing what the user sees
expect(screen.getByText("Count: 5")).toBeInTheDocument();
```

---

## Basic Component Test

**src/components/Greeting.jsx:**

```jsx
export default function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
```

**src/components/Greeting.test.jsx:**

```javascript
import { render, screen } from "@testing-library/react";
import Greeting from "./Greeting";

test("renders greeting with name", () => {
  render(<Greeting name="Alice" />);
  expect(screen.getByText("Hello, Alice!")).toBeInTheDocument();
});

test("renders with different name", () => {
  render(<Greeting name="Bob" />);
  expect(screen.getByRole("heading")).toHaveTextContent("Hello, Bob!");
});
```

---

## Querying Elements

React Testing Library provides queries ordered by priority:

```javascript
// 1. Accessible roles (best — how assistive tech sees it)
screen.getByRole("button", { name: "Submit" });
screen.getByRole("heading", { level: 1 });
screen.getByRole("textbox", { name: "Email" });

// 2. Label text (forms)
screen.getByLabelText("Email");

// 3. Placeholder text
screen.getByPlaceholderText("Search...");

// 4. Text content
screen.getByText("Welcome!");
screen.getByText(/welcome/i); // Regex for case-insensitive

// 5. Display value (current input value)
screen.getByDisplayValue("alice@example.com");

// 6. Test ID (last resort)
screen.getByTestId("custom-element");
```

### Query variants

| | Single | Multiple |
|---|---|---|
| **Throws if not found** | `getBy...` | `getAllBy...` |
| **Returns null if not found** | `queryBy...` | `queryAllBy...` |
| **Waits for element** | `findBy...` | `findAllBy...` |

```javascript
// Element must exist
screen.getByText("Hello"); // Throws if not found

// Element might not exist
screen.queryByText("Error"); // Returns null if not found

// Element will appear async
await screen.findByText("Loaded!"); // Waits up to 1s
```

---

## Testing User Interactions

```javascript
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import Counter from "./Counter";

test("increments count on button click", async () => {
  const user = userEvent.setup();
  render(<Counter />);

  expect(screen.getByText("Count: 0")).toBeInTheDocument();

  await user.click(screen.getByRole("button", { name: "Increment" }));

  expect(screen.getByText("Count: 1")).toBeInTheDocument();
});
```

### Common user actions

```javascript
const user = userEvent.setup();

await user.click(element);
await user.dblClick(element);
await user.type(input, "hello");
await user.clear(input);
await user.selectOptions(select, "option1");
await user.keyboard("{Enter}");
await user.tab();
```

---

## Testing Forms

**src/components/LoginForm.test.jsx:**

```javascript
import { render, screen } from "@testing-library/react";
import userEvent from "@testing-library/user-event";
import LoginForm from "./LoginForm";

describe("LoginForm", () => {
  test("submits with email and password", async () => {
    const user = userEvent.setup();
    const mockSubmit = vi.fn();
    render(<LoginForm onSubmit={mockSubmit} />);

    await user.type(screen.getByLabelText("Email"), "alice@example.com");
    await user.type(screen.getByLabelText("Password"), "password123");
    await user.click(screen.getByRole("button", { name: "Login" }));

    expect(mockSubmit).toHaveBeenCalledWith({
      email: "alice@example.com",
      password: "password123",
    });
  });

  test("shows error for empty fields", async () => {
    const user = userEvent.setup();
    render(<LoginForm onSubmit={vi.fn()} />);

    await user.click(screen.getByRole("button", { name: "Login" }));

    expect(screen.getByText("Email is required")).toBeInTheDocument();
  });

  test("disables button while submitting", async () => {
    const user = userEvent.setup();
    const slowSubmit = () => new Promise(r => setTimeout(r, 1000));
    render(<LoginForm onSubmit={slowSubmit} />);

    await user.type(screen.getByLabelText("Email"), "a@b.com");
    await user.type(screen.getByLabelText("Password"), "pass123");
    await user.click(screen.getByRole("button", { name: "Login" }));

    expect(screen.getByRole("button")).toBeDisabled();
  });
});
```

---

## Testing Async Components

```javascript
import { render, screen, waitFor } from "@testing-library/react";
import PostList from "./PostList";

// Mock fetch
global.fetch = vi.fn();

test("displays posts after loading", async () => {
  fetch.mockResolvedValueOnce({
    ok: true,
    json: async () => ({ data: [{ id: 1, title: "Test Post" }] }),
  });

  render(<PostList />);

  // Shows loading state
  expect(screen.getByText("Loading...")).toBeInTheDocument();

  // Waits for data
  await screen.findByText("Test Post");
  expect(screen.queryByText("Loading...")).not.toBeInTheDocument();
});

test("displays error on failure", async () => {
  fetch.mockRejectedValueOnce(new Error("Network error"));

  render(<PostList />);

  await screen.findByText(/error/i);
});
```

---

## Summary

- Test from the user's perspective (what they see and click)
- Use `getByRole` as the primary query (most accessible)
- `userEvent` simulates real user interactions
- `findBy` for async elements that appear later
- Mock API calls with `vi.fn()` and `mockResolvedValueOnce`
- Test happy path, error states, and loading states

---

**Next:** [8.4 API Testing with Supertest →](08-04-API-Testing-with-Supertest)
