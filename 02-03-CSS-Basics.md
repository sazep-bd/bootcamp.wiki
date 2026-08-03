# 2.3 CSS Basics

## What is CSS?

**CSS** (Cascading Style Sheets) controls how HTML elements *look* — colors, fonts, spacing, layout, animations, and more.

If HTML is the skeleton, CSS is the skin, clothes, and accessories.

---

## Three Ways to Add CSS

### 1. Inline (avoid)

```html
<p style="color: red; font-size: 18px;">Red text</p>
```

Bad practice — hard to maintain.

### 2. Internal (okay for learning)

```html
<head>
    <style>
        p {
            color: red;
            font-size: 18px;
        }
    </style>
</head>
```

### 3. External (best practice)

Create a separate `.css` file:

```html
<!-- In your HTML file -->
<head>
    <link rel="stylesheet" href="styles.css">
</head>
```

```css
/* In styles.css */
p {
    color: red;
    font-size: 18px;
}
```

**Always use external stylesheets** in real projects.

---

## CSS Syntax

```css
selector {
    property: value;
    property: value;
}
```

**Example:**
```css
h1 {
    color: navy;
    font-size: 36px;
    text-align: center;
}
```

---

## Selectors

Selectors tell CSS *which* elements to style.

### Element Selector

Targets all elements of that type:

```css
p {
    color: gray;
}

h2 {
    font-size: 24px;
}
```

### Class Selector

Targets elements with a specific class (reusable):

```html
<p class="highlight">Important text</p>
<p class="highlight">Also important</p>
```

```css
.highlight {
    background-color: yellow;
    font-weight: bold;
}
```

### ID Selector

Targets one unique element:

```html
<div id="hero">Welcome section</div>
```

```css
#hero {
    background-color: navy;
    color: white;
    padding: 40px;
}
```

### Combining Selectors

```css
/* Multiple elements, same style */
h1, h2, h3 {
    font-family: sans-serif;
}

/* Element with specific class */
p.intro {
    font-size: 20px;
}

/* Element inside another element (descendant) */
nav a {
    text-decoration: none;
}

/* Direct child */
ul > li {
    margin-bottom: 10px;
}
```

### Pseudo-classes

Style elements in specific states:

```css
a:hover {
    color: red;
}

button:active {
    transform: scale(0.95);
}

input:focus {
    border-color: blue;
    outline: none;
}

li:first-child {
    font-weight: bold;
}

tr:nth-child(even) {
    background-color: #f2f2f2;
}
```

---

## The Box Model

**Every HTML element is a box.** The box model defines the space around elements:

```
┌─────────────────────────────────────┐
│              MARGIN                  │  ← Space outside the border
│  ┌───────────────────────────────┐  │
│  │           BORDER              │  │  ← The border itself
│  │  ┌─────────────────────────┐  │  │
│  │  │        PADDING          │  │  │  ← Space inside the border
│  │  │  ┌───────────────────┐  │  │  │
│  │  │  │     CONTENT       │  │  │  │  ← Your text, images, etc.
│  │  │  └───────────────────┘  │  │  │
│  │  └─────────────────────────┘  │  │
│  └───────────────────────────────┘  │
└─────────────────────────────────────┘
```

```css
.box {
    width: 300px;            /* Content width */
    padding: 20px;           /* Space inside */
    border: 2px solid black; /* Border */
    margin: 10px;            /* Space outside */
}
```

### Box-sizing

By default, `width` only sets the content width. Padding and border are *added* on top, making the total box wider. Fix this with:

```css
* {
    box-sizing: border-box;  /* Width includes padding + border */
}
```

**Always add this at the top of your CSS.** It makes sizing predictable.

---

## Common Properties

### Colors

```css
.element {
    color: red;                    /* Named color */
    color: #ff0000;                /* Hex */
    color: rgb(255, 0, 0);         /* RGB */
    color: rgba(255, 0, 0, 0.5);   /* RGB with transparency */
    color: hsl(0, 100%, 50%);      /* HSL */
    background-color: #f0f0f0;
}
```

### Typography

```css
.text {
    font-family: 'Segoe UI', Arial, sans-serif;
    font-size: 16px;
    font-weight: bold;        /* 100-900 or normal/bold */
    line-height: 1.6;         /* Spacing between lines */
    text-align: center;       /* left, right, center, justify */
    text-decoration: none;    /* underline, line-through, none */
    text-transform: uppercase; /* lowercase, capitalize */
    letter-spacing: 1px;
}
```

### Spacing

```css
.element {
    margin: 20px;              /* All sides */
    margin: 10px 20px;         /* Top/bottom, left/right */
    margin: 10px 20px 30px 40px; /* Top, right, bottom, left */
    margin-top: 10px;          /* Individual side */
    margin-bottom: 0;

    padding: 20px;
    padding-left: 10px;
}
```

### Borders

```css
.element {
    border: 1px solid #ccc;
    border-radius: 8px;        /* Rounded corners */
    border-bottom: 2px solid navy;
}
```

### Sizing

```css
.element {
    width: 100%;               /* Percentage of parent */
    max-width: 800px;          /* Won't exceed this */
    min-width: 300px;          /* Won't go below this */
    height: auto;              /* Based on content */
}
```

---

## Display Property

Controls how elements behave in the layout:

```css
.block {
    display: block;    /* Takes full width, stacks vertically */
}

.inline {
    display: inline;   /* Flows with text, width/height ignored */
}

.inline-block {
    display: inline-block; /* Inline but respects width/height */
}

.hidden {
    display: none;     /* Completely removed from layout */
}
```

---

## Units

| Unit | Type | Usage |
|------|------|-------|
| `px` | Absolute | Fixed size |
| `%` | Relative | Percentage of parent |
| `em` | Relative | Relative to parent font size |
| `rem` | Relative | Relative to root (html) font size |
| `vw` | Relative | Percentage of viewport width |
| `vh` | Relative | Percentage of viewport height |

**Best practice:**
- Use `rem` for font sizes
- Use `px` for borders, small spacing
- Use `%` or `vw/vh` for responsive layouts

---

## CSS Reset / Normalize

Browsers add default styles (margins on body, bullet points on lists, etc.). Start clean:

```css
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    font-size: 16px;
    line-height: 1.6;
    color: #333;
}

img {
    max-width: 100%;
    display: block;
}

a {
    text-decoration: none;
    color: inherit;
}

ul {
    list-style: none;
}
```

---

## Practice Exercise

Create `index.html` and `styles.css`:

**index.html:**
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>CSS Practice</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header>
        <h1>My Website</h1>
        <nav>
            <a href="#">Home</a>
            <a href="#">About</a>
            <a href="#">Contact</a>
        </nav>
    </header>

    <main>
        <section class="hero">
            <h2>Welcome!</h2>
            <p>This is my CSS practice page.</p>
        </section>

        <section class="cards">
            <div class="card">
                <h3>Card 1</h3>
                <p>Some content here.</p>
            </div>
            <div class="card">
                <h3>Card 2</h3>
                <p>Some content here.</p>
            </div>
            <div class="card">
                <h3>Card 3</h3>
                <p>Some content here.</p>
            </div>
        </section>
    </main>
</body>
</html>
```

**Challenge:** Write CSS to style this page with:
- A colored header with white text
- Navigation links that change color on hover
- A hero section with centered text and padding
- Cards with borders, padding, and rounded corners

---

## Summary

- CSS controls appearance — colors, fonts, spacing, layout
- Use external stylesheets (`<link>` tag)
- Selectors target elements (element, .class, #id)
- The box model: content → padding → border → margin
- Always use `box-sizing: border-box`
- Use `rem` for fonts, `px` for small values, `%` for responsive widths

---

**Next:** [2.4 Responsive Design →](02-04-Responsive-Design)
