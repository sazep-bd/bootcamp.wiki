# 6.2b Atomic Design

## What is Atomic Design?

**Atomic Design** is a methodology for organizing UI components into a hierarchy — from the smallest building blocks to full page layouts. Created by Brad Frost, it's widely used in professional design systems.

Think of it like chemistry: atoms combine into molecules, molecules combine into organisms, and organisms form full pages.

> **Video:** [Atomic Design — How to Structure Your React Project](https://www.youtube.com/watch?v=Yi-A20x2dcA) — Codú

> **Video:** [Atomic Design Methodology](https://www.youtube.com/watch?v=W3A33dmp17E) — Brad Frost (the creator explains it)

---

## The Five Levels

```
┌────────────────────────────────────────────────────┐
│  Pages         Full screens with real data          │
│  ┌──────────────────────────────────────────────┐  │
│  │ Templates   Page layouts (structure only)     │  │
│  │  ┌────────────────────────────────────────┐  │  │
│  │  │ Organisms  Groups of molecules         │  │  │
│  │  │  ┌──────────────────────────────────┐  │  │  │
│  │  │  │ Molecules  Groups of atoms       │  │  │  │
│  │  │  │  ┌────────────────────────────┐  │  │  │  │
│  │  │  │  │ Atoms   Basic UI elements  │  │  │  │  │
│  │  │  │  └────────────────────────────┘  │  │  │  │
│  │  │  └──────────────────────────────────┘  │  │  │
│  │  └────────────────────────────────────────┘  │  │
│  └──────────────────────────────────────────────┘  │
└────────────────────────────────────────────────────┘
```

---

## Level 1: Atoms

The smallest, indivisible UI elements. They can't be broken down further.

**Examples:** Button, Input, Label, Icon, Avatar, Badge, Spinner

```jsx
// src/components/atoms/Button.jsx
function Button({ children, variant = "primary", size = "md", ...props }) {
  const variants = {
    primary: "bg-blue-600 hover:bg-blue-700 text-white",
    secondary: "bg-gray-200 hover:bg-gray-300 text-gray-800",
    danger: "bg-red-600 hover:bg-red-700 text-white",
    ghost: "bg-transparent hover:bg-gray-100 text-gray-700",
  };

  const sizes = {
    sm: "px-3 py-1.5 text-sm",
    md: "px-4 py-2 text-base",
    lg: "px-6 py-3 text-lg",
  };

  return (
    <button
      className={`rounded-lg font-medium transition ${variants[variant]} ${sizes[size]}`}
      {...props}
    >
      {children}
    </button>
  );
}

export default Button;
```

```jsx
// src/components/atoms/Input.jsx
function Input({ label, error, id, ...props }) {
  return (
    <div className="space-y-1">
      {label && (
        <label htmlFor={id} className="block text-sm font-medium text-gray-700">
          {label}
        </label>
      )}
      <input
        id={id}
        className={`w-full px-3 py-2 border rounded-lg outline-none transition
          ${error ? "border-red-500" : "border-gray-300 focus:border-blue-500"}`}
        {...props}
      />
      {error && <p className="text-red-500 text-sm">{error}</p>}
    </div>
  );
}

export default Input;
```

```jsx
// src/components/atoms/Avatar.jsx
function Avatar({ src, name, size = "md" }) {
  const sizes = { sm: "w-8 h-8", md: "w-10 h-10", lg: "w-14 h-14" };

  if (!src) {
    return (
      <div className={`${sizes[size]} rounded-full bg-blue-100 flex items-center justify-center`}>
        <span className="text-blue-600 font-medium">{name?.charAt(0)}</span>
      </div>
    );
  }

  return <img src={src} alt={name} className={`${sizes[size]} rounded-full object-cover`} />;
}

export default Avatar;
```

---

## Level 2: Molecules

Atoms combined to form a functional unit.

**Examples:** SearchBar (input + button), FormField (label + input + error), UserBadge (avatar + name)

```jsx
// src/components/molecules/SearchBar.jsx
import Input from "../atoms/Input";
import Button from "../atoms/Button";

function SearchBar({ onSearch }) {
  const [query, setQuery] = useState("");

  const handleSubmit = (e) => {
    e.preventDefault();
    onSearch(query);
  };

  return (
    <form onSubmit={handleSubmit} className="flex gap-2">
      <Input
        value={query}
        onChange={(e) => setQuery(e.target.value)}
        placeholder="Search..."
      />
      <Button type="submit">Search</Button>
    </form>
  );
}

export default SearchBar;
```

```jsx
// src/components/molecules/UserInfo.jsx
import Avatar from "../atoms/Avatar";

function UserInfo({ user }) {
  return (
    <div className="flex items-center gap-3">
      <Avatar src={user.avatar} name={user.name} />
      <div>
        <p className="font-medium text-gray-900">{user.name}</p>
        <p className="text-sm text-gray-500">{user.role}</p>
      </div>
    </div>
  );
}

export default UserInfo;
```

---

## Level 3: Organisms

Complex UI sections made of molecules and atoms working together.

**Examples:** Header (logo + nav + user menu), PostCard (image + title + meta + actions), CommentSection

```jsx
// src/components/organisms/Header.jsx
import Button from "../atoms/Button";
import SearchBar from "../molecules/SearchBar";
import UserInfo from "../molecules/UserInfo";

function Header({ user, onSearch, onLogout }) {
  return (
    <header className="bg-white border-b px-6 py-3 flex items-center justify-between">
      <div className="flex items-center gap-6">
        <a href="/" className="text-xl font-bold text-blue-600">MyApp</a>
        <nav className="hidden md:flex gap-4">
          <a href="/posts" className="text-gray-600 hover:text-gray-900">Posts</a>
          <a href="/about" className="text-gray-600 hover:text-gray-900">About</a>
        </nav>
      </div>

      <SearchBar onSearch={onSearch} />

      <div className="flex items-center gap-4">
        {user ? (
          <>
            <UserInfo user={user} />
            <Button variant="ghost" onClick={onLogout}>Logout</Button>
          </>
        ) : (
          <Button onClick={() => window.location.href = "/login"}>Login</Button>
        )}
      </div>
    </header>
  );
}

export default Header;
```

```jsx
// src/components/organisms/PostCard.jsx
import Avatar from "../atoms/Avatar";
import Button from "../atoms/Button";

function PostCard({ post, onReadMore }) {
  return (
    <article className="bg-white rounded-xl border p-6 hover:shadow-md transition">
      <div className="flex items-center gap-3 mb-4">
        <Avatar name={post.author.name} size="sm" />
        <div>
          <p className="text-sm font-medium">{post.author.name}</p>
          <time className="text-xs text-gray-500">
            {new Date(post.createdAt).toLocaleDateString()}
          </time>
        </div>
      </div>
      <h3 className="text-lg font-semibold mb-2">{post.title}</h3>
      <p className="text-gray-600 mb-4">{post.excerpt}</p>
      <Button variant="ghost" onClick={() => onReadMore(post.id)}>
        Read more →
      </Button>
    </article>
  );
}

export default PostCard;
```

---

## Level 4: Templates

Page-level layout components that define the structure without real data.

```jsx
// src/components/templates/BlogTemplate.jsx
function BlogTemplate({ header, sidebar, content, footer }) {
  return (
    <div className="min-h-screen flex flex-col">
      {header}
      <div className="flex-1 flex max-w-7xl mx-auto w-full">
        <main className="flex-1 p-8">{content}</main>
        {sidebar && <aside className="w-72 p-8 border-l">{sidebar}</aside>}
      </div>
      {footer}
    </div>
  );
}

export default BlogTemplate;
```

---

## Level 5: Pages

Templates filled with real data — the actual screens users see.

```jsx
// src/pages/PostsPage.jsx
import BlogTemplate from "../components/templates/BlogTemplate";
import Header from "../components/organisms/Header";
import PostCard from "../components/organisms/PostCard";

function PostsPage() {
  const [posts, setPosts] = useState([]);
  // ... fetch posts

  return (
    <BlogTemplate
      header={<Header user={currentUser} onSearch={handleSearch} />}
      content={
        <div className="space-y-6">
          <h1 className="text-3xl font-bold">Blog Posts</h1>
          <div className="grid gap-6 md:grid-cols-2">
            {posts.map(post => (
              <PostCard key={post.id} post={post} onReadMore={handleReadMore} />
            ))}
          </div>
        </div>
      }
    />
  );
}
```

---

## Folder Structure

```
src/
├── components/
│   ├── atoms/
│   │   ├── Button.jsx
│   │   ├── Input.jsx
│   │   ├── Avatar.jsx
│   │   ├── Badge.jsx
│   │   ├── Spinner.jsx
│   │   └── Icon.jsx
│   ├── molecules/
│   │   ├── SearchBar.jsx
│   │   ├── FormField.jsx
│   │   ├── UserInfo.jsx
│   │   ├── NavLink.jsx
│   │   └── Pagination.jsx
│   ├── organisms/
│   │   ├── Header.jsx
│   │   ├── Footer.jsx
│   │   ├── PostCard.jsx
│   │   ├── CommentSection.jsx
│   │   └── LoginForm.jsx
│   └── templates/
│       ├── BlogTemplate.jsx
│       ├── DashboardTemplate.jsx
│       └── AuthTemplate.jsx
├── pages/
│   ├── HomePage.jsx
│   ├── PostsPage.jsx
│   └── LoginPage.jsx
```

---

## When to Use Atomic Design

| Team / Project | Recommendation |
|----------------|---------------|
| Solo / small project | Optional — flat `components/` is fine |
| Design system team | Strongly recommended |
| Medium+ team (3+ devs) | Recommended — clear boundaries |
| Component library | Essential |

> **Note:** You don't have to follow Atomic Design rigidly. Many teams use a simplified version: `ui/` (atoms), `components/` (molecules + organisms), `layouts/` (templates). The key principle is thinking in layers of composition.

---

## Practical Rule of Thumb

Not sure which level something belongs to? Ask:

1. **Is it a single HTML element with styling?** → Atom
2. **Does it combine 2-3 atoms into a reusable unit?** → Molecule
3. **Is it a distinct section of the page?** → Organism
4. **Does it define page layout structure?** → Template
5. **Does it wire data into a template?** → Page

---

## Summary

- Atomic Design organizes components into 5 levels: atoms → molecules → organisms → templates → pages
- Each level builds on the previous (composition)
- Atoms are reusable across the entire app
- Organisms are self-contained sections
- This creates maintainable, scalable codebases
- Industry standard for design systems (Material UI, Chakra, Shopify Polaris all follow this)

---

**Next:** [6.3 State and Events →](06-03-State-and-Events)
