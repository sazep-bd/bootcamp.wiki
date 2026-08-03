# 3.1 Variables and Data Types

## What is JavaScript?

JavaScript is the programming language of the web. While HTML structures content and CSS styles it, JavaScript makes things *happen* — responding to clicks, fetching data, animating elements, and running logic.

JavaScript is also the language used in Node.js (server-side), React, and Next.js — so mastering it is essential for everything ahead.

> **Video:** [JavaScript Tutorial for Beginners — Full Course in 8 Hours](https://www.youtube.com/watch?v=lI1ae4REbFM) — Bro Code (comprehensive if you want a video companion to this section)

> **Video:** [100+ JavaScript Concepts You Need to Know](https://www.youtube.com/watch?v=lkIFF4maKMU) — Fireship (fast 12-min overview of the whole language)

---

## Setup

Create your workspace:

```bash
cd ~/projects/bootcamp
mkdir -p section-03-javascript
cd section-03-javascript
touch basics.js
code .
```

Run JavaScript files with:

```bash
node basics.js
```

Or use the browser console: Open DevTools (`F12`) → Console tab.

---

## Variables

A variable stores a value so you can use it later. Think of it as a labeled box.

### Declaring Variables

JavaScript has three ways to declare variables:

```javascript
// const - can't be reassigned (use this by default)
const name = "Alice";
const age = 28;

// let - can be reassigned
let score = 0;
score = 10; // This is fine

// var - old way (avoid this)
var oldWay = "don't use this";
```

**Rules:**
- Use `const` by default
- Use `let` only when you need to reassign
- Never use `var` (it has confusing scoping behavior)

### Naming Rules

```javascript
// Valid names
const firstName = "Alice";    // camelCase (standard for JS)
const user_age = 28;          // snake_case (works but not typical in JS)
const MAX_RETRIES = 3;        // UPPER_CASE for constants
const $element = "div";       // Can start with $
const _private = true;        // Can start with _

// Invalid names
// const 2fast = true;        // Can't start with a number
// const my-name = "Alice";   // Can't use hyphens
// const let = "hello";       // Can't use reserved words
```

---

## Data Types

JavaScript has several data types:

### Strings (text)

```javascript
const greeting = "Hello, World!";
const name = 'Alice';
const template = `Hello, ${name}!`; // Template literal (backticks)

// String properties and methods
console.log(greeting.length);        // 13
console.log(greeting.toUpperCase()); // "HELLO, WORLD!"
console.log(greeting.toLowerCase()); // "hello, world!"
console.log(greeting.includes("World")); // true
console.log(greeting.replace("World", "JavaScript")); // "Hello, JavaScript!"
console.log(greeting.slice(0, 5));   // "Hello"
console.log(greeting.split(", "));   // ["Hello", "World!"]
console.log(name.trim());           // Removes whitespace from edges
```

### Template Literals

Use backticks (`` ` ``) for strings with variables or multiple lines:

```javascript
const name = "Alice";
const age = 28;

// Old way (concatenation)
const old = "My name is " + name + " and I am " + age + " years old.";

// New way (template literals) — much cleaner
const modern = `My name is ${name} and I am ${age} years old.`;

// Multi-line
const multiLine = `
  This is line 1.
  This is line 2.
  Name: ${name}
`;
```

### Numbers

```javascript
const integer = 42;
const decimal = 3.14;
const negative = -10;

// Math operations
console.log(10 + 3);   // 13
console.log(10 - 3);   // 7
console.log(10 * 3);   // 30
console.log(10 / 3);   // 3.333...
console.log(10 % 3);   // 1 (remainder/modulo)
console.log(10 ** 2);  // 100 (exponent)

// Useful Math methods
console.log(Math.round(3.7));   // 4
console.log(Math.floor(3.7));   // 3
console.log(Math.ceil(3.2));    // 4
console.log(Math.random());     // Random 0-1
console.log(Math.max(1, 5, 3)); // 5
console.log(Math.min(1, 5, 3)); // 1

// Convert string to number
const str = "42";
const num = Number(str);       // 42
const parsed = parseInt("42px"); // 42
```

### Booleans

```javascript
const isLoggedIn = true;
const hasPermission = false;

// Comparison operators (produce booleans)
console.log(5 > 3);    // true
console.log(5 < 3);    // false
console.log(5 >= 5);   // true
console.log(5 <= 4);   // false
console.log(5 === 5);  // true (strict equality — always use this)
console.log(5 !== 3);  // true (strict inequality)

// IMPORTANT: === vs ==
console.log(5 === "5"); // false (different types)
console.log(5 == "5");  // true (type coercion — AVOID this)
// Always use === and !==
```

### Null and Undefined

```javascript
let result;              // undefined (declared but no value)
const empty = null;      // null (intentionally empty)

console.log(result);     // undefined
console.log(empty);      // null

// Check for null/undefined
console.log(result === undefined); // true
console.log(empty === null);       // true
```

### Typeof

Check what type a value is:

```javascript
console.log(typeof "hello");    // "string"
console.log(typeof 42);         // "number"
console.log(typeof true);       // "boolean"
console.log(typeof undefined);  // "undefined"
console.log(typeof null);       // "object" (this is a known JS bug)
console.log(typeof {});         // "object"
console.log(typeof []);         // "object" (arrays are objects)
```

---

## Type Conversion

```javascript
// To String
String(42);         // "42"
(42).toString();    // "42"

// To Number
Number("42");       // 42
Number("hello");    // NaN (Not a Number)
Number(true);       // 1
Number(false);      // 0

// To Boolean
Boolean(0);         // false
Boolean("");        // false
Boolean(null);      // false
Boolean(undefined); // false
Boolean(NaN);       // false
// Everything else is true:
Boolean("hello");   // true
Boolean(42);        // true
Boolean([]);        // true
Boolean({});        // true
```

---

## Operators

### Arithmetic

```javascript
let x = 10;
x += 5;   // x = x + 5  → 15
x -= 3;   // x = x - 3  → 12
x *= 2;   // x = x * 2  → 24
x /= 4;   // x = x / 4  → 6
x++;       // x = x + 1  → 7
x--;       // x = x - 1  → 6
```

### Logical Operators

```javascript
const a = true;
const b = false;

console.log(a && b);  // false (AND — both must be true)
console.log(a || b);  // true  (OR — at least one true)
console.log(!a);      // false (NOT — flips the value)
```

### Nullish Coalescing (??)

```javascript
const username = null;
const displayName = username ?? "Anonymous"; // "Anonymous"
// Returns right side only if left is null or undefined
```

### Optional Chaining (?.)

```javascript
const user = { name: "Alice", address: null };
console.log(user.address?.city); // undefined (no error!)
// Without ?. this would crash: Cannot read property 'city' of null
```

---

## Console Methods

```javascript
console.log("Regular message");
console.warn("Warning message");    // Yellow
console.error("Error message");     // Red
console.table([{name: "Alice", age: 28}, {name: "Bob", age: 32}]); // Table format
console.time("timer");
// ... code ...
console.timeEnd("timer");           // Shows elapsed time
```

---

## Practice Exercises

Create `exercises.js` and solve these:

```javascript
// 1. Create variables for your first name, last name, and age
// 2. Create a template literal that says "Hi, I'm [name] and I'm [age] years old"
// 3. Check if your age is greater than 18 (store in a boolean)
// 4. Create a variable with the value "  hello world  " and trim the whitespace
// 5. Convert the string "123" to a number and add 7 to it
// 6. What is typeof null? (Try it!)
// 7. Use nullish coalescing to provide a default value for an undefined variable
```

---

## Summary

- Use `const` by default, `let` when you need to reassign
- JavaScript types: string, number, boolean, null, undefined, object
- Template literals (`` ` ``) for strings with variables
- Always use `===` for comparison (never `==`)
- `??` provides defaults for null/undefined
- `?.` safely accesses nested properties

---

**Next:** [3.2 Control Flow →](03-02-Control-Flow)
