# 2.4 Responsive Design

## What is Responsive Design?

Responsive design means your website looks good on all screen sizes — phones, tablets, laptops, and desktops.

Instead of building separate mobile and desktop sites, you build one site that adapts.

> **Video:** [Flexbox in 100 Seconds](https://www.youtube.com/watch?v=K74l26pE4YA) — Fireship

> **Video:** [CSS Grid in 100 Seconds](https://www.youtube.com/watch?v=uuOXPWCh-6o) — Fireship

> **Video:** [Learn Flexbox in 15 Minutes](https://www.youtube.com/watch?v=fYq5PXgSsbE) — Web Dev Simplified

---

## The Viewport Meta Tag

This tag (already in our HTML template) tells mobile browsers to use the device width:

```html
<meta name="viewport" content="width=device-width, initial-scale=1.0">
```

Without this, mobile browsers zoom out to show the full desktop site (tiny text!).

---

## Flexbox

Flexbox is a layout system for arranging items in a row or column.

### Basic Concept

```css
.container {
    display: flex;
}
```

This makes all direct children flex items that sit in a row by default.

### Flex Direction

```css
.row {
    display: flex;
    flex-direction: row;     /* Default: items in a row */
}

.column {
    display: flex;
    flex-direction: column;  /* Items stacked vertically */
}
```

### Justify Content (Main Axis)

Controls horizontal alignment (in a row):

```css
.container {
    display: flex;
    justify-content: flex-start;    /* Left aligned (default) */
    justify-content: center;        /* Centered */
    justify-content: flex-end;      /* Right aligned */
    justify-content: space-between; /* Spread out, no edge space */
    justify-content: space-around;  /* Spread out, with edge space */
    justify-content: space-evenly;  /* Equal space everywhere */
}
```

### Align Items (Cross Axis)

Controls vertical alignment (in a row):

```css
.container {
    display: flex;
    align-items: stretch;     /* Fill container height (default) */
    align-items: flex-start;  /* Top aligned */
    align-items: center;      /* Vertically centered */
    align-items: flex-end;    /* Bottom aligned */
}
```

### Flex Wrap

Allow items to wrap to the next line:

```css
.container {
    display: flex;
    flex-wrap: wrap;
}
```

### Gap

Space between flex items:

```css
.container {
    display: flex;
    gap: 20px;      /* Space between all items */
}
```

### Flex Items Properties

```css
.item {
    flex: 1;           /* Grow to fill available space equally */
    flex: 2;           /* Take twice as much space as flex: 1 items */
    flex-shrink: 0;    /* Don't shrink below natural size */
    align-self: center; /* Override align-items for this item */
}
```

### Common Flexbox Patterns

**Center anything:**
```css
.center-everything {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
```

**Navigation bar:**
```css
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 1rem 2rem;
}
```

**Card row:**
```css
.cards {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.card {
    flex: 1 1 300px; /* Grow, shrink, minimum 300px */
}
```

---

## CSS Grid

Grid is for two-dimensional layouts (rows AND columns).

### Basic Grid

```css
.grid {
    display: grid;
    grid-template-columns: 1fr 1fr 1fr; /* 3 equal columns */
    gap: 20px;
}
```

### Column Sizes

```css
.grid {
    display: grid;
    grid-template-columns: 200px 1fr 200px;  /* Fixed + flexible + fixed */
    grid-template-columns: repeat(3, 1fr);     /* 3 equal columns */
    grid-template-columns: repeat(auto-fit, minmax(300px, 1fr)); /* Responsive! */
}
```

### Grid Areas (named layout)

```css
.layout {
    display: grid;
    grid-template-areas:
        "header header header"
        "sidebar main main"
        "footer footer footer";
    grid-template-columns: 250px 1fr 1fr;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
}

.header  { grid-area: header; }
.sidebar { grid-area: sidebar; }
.main    { grid-area: main; }
.footer  { grid-area: footer; }
```

### Common Grid Patterns

**Responsive card grid (no media queries needed!):**
```css
.auto-grid {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
    gap: 24px;
}
```

**Holy grail layout:**
```css
.page {
    display: grid;
    grid-template-columns: 250px 1fr;
    grid-template-rows: auto 1fr auto;
    min-height: 100vh;
}
```

---

## When to Use Flexbox vs Grid

| Use Flexbox when... | Use Grid when... |
|--------------------|-----------------|
| Layout is one-dimensional (row OR column) | Layout is two-dimensional (rows AND columns) |
| Content size should determine layout | Layout should determine content placement |
| Aligning items within a container | Building page-level layouts |
| Navigation bars, card rows | Dashboard layouts, full page structure |

**Pro tip:** You'll often use both together — Grid for the page layout, Flexbox inside each section.

---

## Media Queries

Media queries let you apply different CSS based on screen size:

```css
/* Default styles (mobile first) */
.container {
    padding: 16px;
}

/* Tablet and up (768px+) */
@media (min-width: 768px) {
    .container {
        padding: 32px;
    }
}

/* Desktop and up (1024px+) */
@media (min-width: 1024px) {
    .container {
        max-width: 1200px;
        margin: 0 auto;
        padding: 48px;
    }
}
```

### Common Breakpoints

| Breakpoint | Target |
|-----------|--------|
| 480px | Large phones |
| 768px | Tablets |
| 1024px | Small desktops |
| 1280px | Large desktops |

### Mobile-First Approach

Start with mobile styles (smallest screen), then add complexity for larger screens:

```css
/* Mobile: single column */
.cards {
    display: flex;
    flex-direction: column;
    gap: 16px;
}

/* Tablet: 2 columns */
@media (min-width: 768px) {
    .cards {
        flex-direction: row;
        flex-wrap: wrap;
    }
    .card {
        flex: 1 1 calc(50% - 16px);
    }
}

/* Desktop: 3 columns */
@media (min-width: 1024px) {
    .card {
        flex: 1 1 calc(33.33% - 16px);
    }
}
```

---

## Responsive Typography

Scale font sizes for different screens:

```css
html {
    font-size: 16px;
}

h1 {
    font-size: 1.75rem; /* 28px on mobile */
}

@media (min-width: 768px) {
    h1 {
        font-size: 2.5rem; /* 40px on tablet+ */
    }
}

/* Modern approach: clamp() */
h1 {
    font-size: clamp(1.75rem, 4vw, 3rem);
    /* min: 28px, scales with viewport, max: 48px */
}
```

---

## Responsive Images

```css
img {
    max-width: 100%;  /* Never overflow container */
    height: auto;     /* Maintain aspect ratio */
    display: block;
}
```

For background images:
```css
.hero {
    background-image: url('hero.jpg');
    background-size: cover;
    background-position: center;
}
```

---

## Practice Exercise

Build a responsive layout with:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Responsive Practice</title>
    <link rel="stylesheet" href="responsive.css">
</head>
<body>
    <header class="navbar">
        <div class="logo">MyBrand</div>
        <nav class="nav-links">
            <a href="#">Home</a>
            <a href="#">Services</a>
            <a href="#">About</a>
            <a href="#">Contact</a>
        </nav>
    </header>

    <main>
        <section class="hero">
            <h1>Build Amazing Websites</h1>
            <p>Learn responsive design with Flexbox and Grid</p>
        </section>

        <section class="features">
            <div class="feature-card">
                <h3>Fast</h3>
                <p>Lightning fast performance</p>
            </div>
            <div class="feature-card">
                <h3>Responsive</h3>
                <p>Looks great everywhere</p>
            </div>
            <div class="feature-card">
                <h3>Modern</h3>
                <p>Built with latest tech</p>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2025 MyBrand</p>
    </footer>
</body>
</html>
```

**Challenge:** Write CSS that makes this:
- Mobile: Cards stack vertically, nav links stack
- Tablet (768px+): Cards in 2 columns
- Desktop (1024px+): Cards in 3 columns, nav links in a row

---

## Summary

- Responsive design = one site that adapts to all screen sizes
- **Flexbox** for one-dimensional layouts (row or column)
- **Grid** for two-dimensional layouts (rows and columns)
- **Media queries** apply styles at specific screen widths
- **Mobile-first** — start small, add complexity for larger screens
- Use `clamp()` for fluid typography
- Use `repeat(auto-fit, minmax())` for grids that auto-respond

---

**Next:** [2.5 Project: Portfolio Page →](02-05-Project-Portfolio-Page)
