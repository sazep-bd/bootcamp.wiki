# 3.5 DOM Manipulation

## What is the DOM?

The **DOM** (Document Object Model) is a tree representation of your HTML that JavaScript can interact with. It lets you select elements, change content, add/remove elements, and respond to user actions.

> **Video:** [JavaScript DOM Manipulation — Full Course](https://www.youtube.com/watch?v=5fb2aPlgoys) — freeCodeCamp (comprehensive hands-on)

> **Video:** [Learn DOM Manipulation In 18 Minutes](https://www.youtube.com/watch?v=y17RuWkWdn8) — Web Dev Simplified (quick overview)

```
Document
└── html
    ├── head
    │   └── title
    └── body
        ├── header
        │   └── h1
        ├── main
        │   ├── p
        │   └── ul
        │       ├── li
        │       ├── li
        │       └── li
        └── footer
```

---

## Selecting Elements

```javascript
// By ID (returns one element)
const title = document.getElementById("main-title");

// By class (returns a collection)
const cards = document.getElementsByClassName("card");

// Query selector (returns first match — CSS selector)
const header = document.querySelector("header");
const firstCard = document.querySelector(".card");
const nav = document.querySelector("#navbar");

// Query selector all (returns all matches)
const allCards = document.querySelectorAll(".card");
const allLinks = document.querySelectorAll("nav a");
```

**Prefer `querySelector` and `querySelectorAll`** — they use CSS selectors you already know.

---

## Reading and Changing Content

```javascript
const title = document.querySelector("h1");

// Read text content
console.log(title.textContent); // "Hello World"

// Change text
title.textContent = "New Title";

// Read/change HTML inside an element
const container = document.querySelector(".content");
console.log(container.innerHTML);
container.innerHTML = "<p>New content</p>";

// Change attributes
const link = document.querySelector("a");
link.href = "https://example.com";
link.setAttribute("target", "_blank");
console.log(link.getAttribute("href"));
```

---

## Changing Styles

```javascript
const box = document.querySelector(".box");

// Inline styles
box.style.backgroundColor = "blue";
box.style.padding = "20px";
box.style.borderRadius = "8px";

// Better: add/remove CSS classes
box.classList.add("active");
box.classList.remove("hidden");
box.classList.toggle("dark-mode");  // Add if missing, remove if present
box.classList.contains("active");   // true/false
```

**Best practice:** Define styles in CSS classes, then use JavaScript to add/remove classes.

---

## Creating and Adding Elements

```javascript
// Create a new element
const newParagraph = document.createElement("p");
newParagraph.textContent = "I was created with JavaScript!";
newParagraph.classList.add("dynamic");

// Add to the page
const container = document.querySelector(".content");
container.appendChild(newParagraph);           // Add at end
container.prepend(newParagraph);               // Add at beginning
container.insertBefore(newParagraph, someRef); // Before a reference

// Remove an element
const oldElement = document.querySelector(".outdated");
oldElement.remove();

// Replace an element
const newEl = document.createElement("div");
oldElement.replaceWith(newEl);
```

---

## Event Handling

Events are things that happen — clicks, key presses, form submissions, etc.

```javascript
const button = document.querySelector("#myButton");

// Add event listener
button.addEventListener("click", () => {
    console.log("Button was clicked!");
});

// With event object
button.addEventListener("click", (event) => {
    console.log(event.target);    // The element that was clicked
    console.log(event.type);      // "click"
});
```

### Common Events

| Event | When it fires |
|-------|--------------|
| `click` | Element is clicked |
| `dblclick` | Double-clicked |
| `mouseover` | Mouse enters element |
| `mouseout` | Mouse leaves element |
| `keydown` | Key is pressed |
| `keyup` | Key is released |
| `input` | Input value changes |
| `change` | Input loses focus after change |
| `submit` | Form is submitted |
| `focus` | Input receives focus |
| `blur` | Input loses focus |
| `scroll` | Page/element is scrolled |
| `load` | Page/resource finishes loading |

### Form Events

```javascript
const form = document.querySelector("form");
const input = document.querySelector("#email");

// Prevent form from reloading the page
form.addEventListener("submit", (event) => {
    event.preventDefault();
    const email = input.value;
    console.log("Submitted:", email);
});

// React to input changes in real-time
input.addEventListener("input", (event) => {
    console.log("Current value:", event.target.value);
});
```

### Keyboard Events

```javascript
document.addEventListener("keydown", (event) => {
    console.log(`Key pressed: ${event.key}`);

    if (event.key === "Escape") {
        closeModal();
    }

    if (event.key === "Enter" && event.ctrlKey) {
        submitForm();
    }
});
```

---

## Event Delegation

Instead of adding listeners to many elements, add one to their parent:

> **Note:** Event delegation relies on **event bubbling** — when you click a child element, the click event "bubbles up" through all parent elements. By listening on the parent, you catch events from all children (even ones added dynamically later). This is a common pattern in React under the hood.

> **Video:** [Event Delegation in JavaScript — Explained](https://www.youtube.com/watch?v=3KJI1WZGDrg) — Codevolution

```javascript
// Bad: listener on every button
document.querySelectorAll(".card-button").forEach(btn => {
    btn.addEventListener("click", handleClick);
});

// Good: one listener on the parent
const cardContainer = document.querySelector(".cards");
cardContainer.addEventListener("click", (event) => {
    // Check if a button was clicked
    if (event.target.matches(".card-button")) {
        const cardId = event.target.dataset.id;
        console.log(`Card ${cardId} clicked`);
    }
});
```

This works because events "bubble up" from child to parent.

---

## Data Attributes

Store custom data on HTML elements:

```html
<button class="delete-btn" data-id="42" data-name="Alice">Delete</button>
```

```javascript
const btn = document.querySelector(".delete-btn");
console.log(btn.dataset.id);   // "42"
console.log(btn.dataset.name); // "Alice"
```

---

## Practical Example: Dynamic List

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Dynamic List</title>
</head>
<body>
    <h1>Shopping List</h1>
    <form id="item-form">
        <input type="text" id="item-input" placeholder="Add item..." required>
        <button type="submit">Add</button>
    </form>
    <ul id="item-list"></ul>

    <script>
        const form = document.querySelector("#item-form");
        const input = document.querySelector("#item-input");
        const list = document.querySelector("#item-list");

        form.addEventListener("submit", (e) => {
            e.preventDefault();

            const li = document.createElement("li");
            li.textContent = input.value;

            const deleteBtn = document.createElement("button");
            deleteBtn.textContent = "X";
            deleteBtn.addEventListener("click", () => li.remove());

            li.appendChild(deleteBtn);
            list.appendChild(li);
            input.value = "";
            input.focus();
        });
    </script>
</body>
</html>
```

---

## Summary

- The DOM is a tree you can manipulate with JavaScript
- `querySelector`/`querySelectorAll` to select elements
- Change content with `textContent`, styles with `classList`
- Create elements with `createElement`, add with `appendChild`
- `addEventListener` responds to user actions
- `event.preventDefault()` stops default browser behavior
- Use event delegation for multiple similar elements
- `data-*` attributes store custom data on elements

---

**Next:** [3.6 Async JavaScript →](03-06-Async-JavaScript)
