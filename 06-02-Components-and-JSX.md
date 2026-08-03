# 6.2 Components and JSX

## What are Components?

Components are the building blocks of React apps. Each component is a function that returns JSX (UI).

Think of components like LEGO bricks — small, self-contained pieces you combine to build complex interfaces.

> **Video:** [React Components Explained](https://www.youtube.com/watch?v=Y2hgEGPzTZY) — Programming with Mosh

> **Video:** [Props and Components — Full React Tutorial](https://www.youtube.com/watch?v=PHaECbrKgs0) — Codevolution

---

## Function Components

```jsx
// A simple component
function Greeting() {
  return <h1>Hello, World!</h1>;
}

// Arrow function (equally valid)
const Greeting = () => {
  return <h1>Hello, World!</h1>;
};

// Using the component
function App() {
  return (
    <div>
      <Greeting />
      <Greeting />
    </div>
  );
}
```

**Rules:**
- Component names must start with a capital letter (`Greeting`, not `greeting`)
- Must return JSX (or `null`)
- One component per file (convention)

---

## Props

Props (properties) are how you pass data to components — like function arguments:

```jsx
// Component accepts props
function UserCard({ name, email, role }) {
  return (
    <div className="user-card">
      <h3>{name}</h3>
      <p>{email}</p>
      <span className="badge">{role}</span>
    </div>
  );
}

// Parent passes props
function App() {
  return (
    <div>
      <UserCard name="Alice" email="alice@example.com" role="Admin" />
      <UserCard name="Bob" email="bob@example.com" role="User" />
    </div>
  );
}
```

### Props are Read-Only

Never modify props inside a component:

```jsx
// BAD — never do this
function Broken({ count }) {
  count = count + 1; // ✗ Don't mutate props!
  return <p>{count}</p>;
}
```

### Default Props

```jsx
function Button({ label = "Click me", variant = "primary" }) {
  return <button className={`btn btn-${variant}`}>{label}</button>;
}

// <Button /> → "Click me" with primary style
// <Button label="Submit" variant="danger" /> → "Submit" with danger style
```

### Children Prop

Content between component tags becomes `children`:

```jsx
function Card({ title, children }) {
  return (
    <div className="card">
      <h3 className="card-title">{title}</h3>
      <div className="card-body">{children}</div>
    </div>
  );
}

// Usage
function App() {
  return (
    <Card title="Welcome">
      <p>This is the card content.</p>
      <button>Click me</button>
    </Card>
  );
}
```

---

## Composition

Build complex UIs by combining simple components:

```jsx
function Header() {
  return (
    <header className="header">
      <Logo />
      <Nav />
      <UserMenu />
    </header>
  );
}

function Logo() {
  return <a href="/" className="logo">MyBlog</a>;
}

function Nav() {
  return (
    <nav>
      <a href="/">Home</a>
      <a href="/posts">Posts</a>
      <a href="/about">About</a>
    </nav>
  );
}

function UserMenu() {
  return <button>Login</button>;
}
```

---

## Rendering Lists

Use `.map()` to render arrays of data:

```jsx
function PostList({ posts }) {
  return (
    <ul className="post-list">
      {posts.map(post => (
        <li key={post.id}>
          <h3>{post.title}</h3>
          <p>{post.excerpt}</p>
        </li>
      ))}
    </ul>
  );
}

// Usage
const posts = [
  { id: 1, title: "First Post", excerpt: "Hello world" },
  { id: 2, title: "Second Post", excerpt: "More content" },
  { id: 3, title: "Third Post", excerpt: "Even more" },
];

<PostList posts={posts} />
```

**Important:** Always provide a unique `key` prop when rendering lists. Use the item's `id`, not the array index.

---

## Conditional Rendering

```jsx
function Dashboard({ user, notifications }) {
  return (
    <div>
      {/* && — render if true */}
      {user && <p>Welcome, {user.name}!</p>}

      {/* Ternary — either/or */}
      {user ? <LogoutButton /> : <LoginButton />}

      {/* Early return pattern */}
      {notifications.length === 0 && <p>No notifications</p>}

      {/* Multiple conditions */}
      {notifications.length > 0 && (
        <div className="badge">{notifications.length}</div>
      )}
    </div>
  );
}
```

### Early Return (Guard Pattern)

```jsx
function UserProfile({ user }) {
  if (!user) {
    return <p>Loading...</p>;
  }

  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
}
```

---

## Passing Functions as Props

Components can receive functions (for callbacks):

```jsx
function Button({ onClick, children }) {
  return (
    <button onClick={onClick} className="btn">
      {children}
    </button>
  );
}

function App() {
  const handleClick = () => {
    alert("Button clicked!");
  };

  return <Button onClick={handleClick}>Click Me</Button>;
}
```

---

## Component Organization Example

**src/components/PostCard.jsx:**

```jsx
function PostCard({ post, onReadMore }) {
  return (
    <article className="post-card">
      <h3 className="post-card-title">{post.title}</h3>
      <p className="post-card-meta">
        By {post.author.name} • {new Date(post.createdAt).toLocaleDateString()}
      </p>
      <p className="post-card-excerpt">
        {post.content.slice(0, 150)}...
      </p>
      <button onClick={() => onReadMore(post.id)}>Read More</button>
    </article>
  );
}

export default PostCard;
```

---

## Summary

- Components are functions that return JSX
- Props pass data down from parent to child
- Use `.map()` with `key` to render lists
- Conditional rendering with `&&`, ternary, or early return
- `children` prop captures content between tags
- Keep components small and focused — compose larger UIs from small pieces

---

**Next:** [6.3 State and Events →](06-03-State-and-Events)
