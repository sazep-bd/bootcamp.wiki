# 2.2 HTML Basics

## What is HTML?

**HTML** (HyperText Markup Language) is the language used to structure content on the web. It tells the browser *what* things are — headings, paragraphs, images, links, lists, etc.

HTML is not a programming language — it's a markup language. You don't write logic with it; you describe structure.

---

## Your First HTML File

Create a new folder for this section:

```bash
cd ~/projects/bootcamp
mkdir -p section-02-html-css
cd section-02-html-css
touch index.html
code .
```

Open `index.html` and type:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My First Page</title>
</head>
<body>
    <h1>Hello, World!</h1>
    <p>This is my first web page.</p>
</body>
</html>
```

### View It

Open the file in your browser:
- **VS Code**: Install the "Live Server" extension, right-click the file → "Open with Live Server"
- **Manual**: Right-click the file in Finder/File Explorer → Open With → Your browser
- **Terminal**: `open index.html` (macOS) or `start index.html` (Windows)

---

## HTML Structure

Every HTML document has this skeleton:

```html
<!DOCTYPE html>          <!-- Tells browser this is HTML5 -->
<html lang="en">         <!-- Root element, language set -->
<head>                   <!-- Metadata (not visible on page) -->
    <meta charset="UTF-8">
    <title>Page Title</title>
</head>
<body>                   <!-- Visible content goes here -->
    <!-- Your content -->
</body>
</html>
```

---

## Tags and Elements

HTML uses **tags** to wrap content:

```html
<tagname>Content goes here</tagname>
```

- **Opening tag**: `<tagname>`
- **Closing tag**: `</tagname>` (note the `/`)
- **Element**: The whole thing (opening tag + content + closing tag)

Some tags are **self-closing** (no content inside):

```html
<img src="photo.jpg" alt="A photo">
<br>
<hr>
<input type="text">
```

---

## Essential HTML Tags

### Headings

```html
<h1>Main Heading (use once per page)</h1>
<h2>Section Heading</h2>
<h3>Sub-section Heading</h3>
<h4>Sub-sub-section</h4>
<h5>Smaller heading</h5>
<h6>Smallest heading</h6>
```

Use headings in order (h1 → h2 → h3). Don't skip levels.

### Paragraphs and Text

```html
<p>This is a paragraph. Browsers add space above and below paragraphs.</p>

<strong>Bold text (important)</strong>
<em>Italic text (emphasis)</em>
<mark>Highlighted text</mark>
<small>Smaller text</small>
<del>Deleted text (strikethrough)</del>
```

### Links

```html
<a href="https://google.com">Go to Google</a>
<a href="about.html">About Page</a>
<a href="#section-id">Jump to section</a>
<a href="https://example.com" target="_blank">Opens in new tab</a>
```

### Images

```html
<img src="photo.jpg" alt="Description of the image" width="400">
```

The `alt` attribute is **required** — it describes the image for screen readers and shows if the image fails to load.

### Lists

**Unordered list (bullets):**
```html
<ul>
    <li>Item one</li>
    <li>Item two</li>
    <li>Item three</li>
</ul>
```

**Ordered list (numbers):**
```html
<ol>
    <li>First step</li>
    <li>Second step</li>
    <li>Third step</li>
</ol>
```

### Divisions and Spans

```html
<div>A block-level container (takes full width)</div>
<span>An inline container (flows with text)</span>
```

---

## Attributes

Tags can have **attributes** that provide extra information:

```html
<tag attribute="value">Content</tag>
```

Common attributes:

| Attribute | Used on | Purpose |
|-----------|---------|---------|
| `id` | Any element | Unique identifier |
| `class` | Any element | Group elements for styling |
| `src` | `img`, `script` | Source file path |
| `href` | `a`, `link` | URL to link to |
| `alt` | `img` | Image description |
| `style` | Any element | Inline CSS (avoid this) |

```html
<p id="intro" class="highlight">Welcome to my page.</p>
<img src="logo.png" alt="Company Logo" class="logo">
<a href="/contact" class="nav-link">Contact Us</a>
```

---

## Semantic HTML

Semantic tags describe their **meaning**, not just their appearance. Use them instead of generic `<div>` elements:

```html
<header>        <!-- Top of page/section -->
<nav>           <!-- Navigation links -->
<main>          <!-- Main content (one per page) -->
<article>       <!-- Self-contained content -->
<section>       <!-- Thematic grouping -->
<aside>         <!-- Sidebar/tangential content -->
<footer>        <!-- Bottom of page/section -->
<figure>        <!-- Image with caption -->
<figcaption>    <!-- Caption for figure -->
<time>          <!-- Date/time -->
```

**Example of a semantic page:**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Blog</title>
</head>
<body>
    <header>
        <h1>My Blog</h1>
        <nav>
            <a href="/">Home</a>
            <a href="/about">About</a>
            <a href="/contact">Contact</a>
        </nav>
    </header>

    <main>
        <article>
            <h2>My First Post</h2>
            <time datetime="2025-01-15">January 15, 2025</time>
            <p>This is the content of my first blog post.</p>
        </article>

        <article>
            <h2>Second Post</h2>
            <time datetime="2025-01-20">January 20, 2025</time>
            <p>Another interesting article.</p>
        </article>
    </main>

    <aside>
        <h3>About Me</h3>
        <p>I'm learning web development!</p>
    </aside>

    <footer>
        <p>&copy; 2025 My Blog. All rights reserved.</p>
    </footer>
</body>
</html>
```

---

## Forms

Forms collect user input:

```html
<form action="/submit" method="POST">
    <label for="name">Name:</label>
    <input type="text" id="name" name="name" required>

    <label for="email">Email:</label>
    <input type="email" id="email" name="email" required>

    <label for="message">Message:</label>
    <textarea id="message" name="message" rows="4"></textarea>

    <label for="role">Role:</label>
    <select id="role" name="role">
        <option value="developer">Developer</option>
        <option value="designer">Designer</option>
        <option value="student">Student</option>
    </select>

    <label>
        <input type="checkbox" name="agree" required>
        I agree to the terms
    </label>

    <button type="submit">Send</button>
</form>
```

### Input Types

| Type | What it does |
|------|-------------|
| `text` | Single-line text |
| `email` | Email (validates format) |
| `password` | Hidden characters |
| `number` | Numeric input |
| `tel` | Phone number |
| `url` | Web address |
| `date` | Date picker |
| `checkbox` | On/off toggle |
| `radio` | Choose one from group |
| `file` | Upload file |
| `submit` | Submit button |

---

## Tables

```html
<table>
    <thead>
        <tr>
            <th>Name</th>
            <th>Age</th>
            <th>City</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Alice</td>
            <td>28</td>
            <td>New York</td>
        </tr>
        <tr>
            <td>Bob</td>
            <td>34</td>
            <td>London</td>
        </tr>
    </tbody>
</table>
```

---

## Comments

```html
<!-- This is a comment. It won't appear on the page. -->
```

Use comments to leave notes for yourself or other developers.

---

## Practice Exercise

Create a file called `about.html` with:

1. Proper HTML5 structure
2. A heading with your name
3. A paragraph about yourself
4. An unordered list of 3 hobbies
5. A link to your favorite website
6. An image (use any image URL from the web)
7. A simple contact form with name, email, and message fields

---

## Common Mistakes

| Mistake | Correct |
|---------|---------|
| Forgetting closing tags | Every opened tag needs `</tag>` |
| Skipping `alt` on images | Always add descriptive `alt` text |
| Using `<br>` for spacing | Use CSS margins/padding instead |
| Nesting tags incorrectly | `<p><strong>text</strong></p>` ✓ |
| Multiple `<h1>` tags | Use only one `<h1>` per page |

---

## Summary

- HTML structures content with tags
- Every page has `<!DOCTYPE>`, `<html>`, `<head>`, and `<body>`
- Use semantic tags to describe meaning
- Attributes provide extra info on tags
- Forms collect user input

---

**Next:** [2.3 CSS Basics →](02-03-CSS-Basics)
