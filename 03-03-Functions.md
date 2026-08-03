# 3.3 Functions

## What are Functions?

A function is a reusable block of code that performs a specific task. Instead of writing the same logic over and over, you write it once in a function and call it whenever you need it.

**Analogy:** A function is like a recipe. You define it once, and you can cook that dish anytime by following the recipe.

> **Video:** [JavaScript Functions Crash Course](https://www.youtube.com/watch?v=N8ap4k_1QEQ) — Web Dev Simplified

> **Video:** [Arrow Functions vs Regular Functions](https://www.youtube.com/watch?v=h33Srr5J9nY) — Web Dev Simplified

---

## Declaring Functions

### Function Declaration

```javascript
function greet(name) {
    return `Hello, ${name}!`;
}

console.log(greet("Alice")); // "Hello, Alice!"
console.log(greet("Bob"));   // "Hello, Bob!"
```

### Function Expression

```javascript
const greet = function(name) {
    return `Hello, ${name}!`;
};

console.log(greet("Alice"));
```

### Arrow Functions (modern — preferred)

```javascript
// Full syntax
const greet = (name) => {
    return `Hello, ${name}!`;
};

// Short syntax (single expression — implicit return)
const greet = (name) => `Hello, ${name}!`;

// One parameter — parentheses optional
const double = n => n * 2;

// No parameters — empty parentheses required
const sayHi = () => "Hi!";

// Multiple parameters
const add = (a, b) => a + b;
```

**When to use which:**
- Arrow functions are the standard for most cases
- Use function declarations for top-level, named functions (they get "hoisted")
- Never use `var` + function expressions

---

## Parameters and Arguments

```javascript
// Parameters are the placeholders in the definition
function add(a, b) {  // a and b are parameters
    return a + b;
}

// Arguments are the actual values you pass
add(3, 5);  // 3 and 5 are arguments
```

### Default Parameters

```javascript
const greet = (name = "World") => `Hello, ${name}!`;

console.log(greet("Alice")); // "Hello, Alice!"
console.log(greet());         // "Hello, World!"
```

### Rest Parameters (variable number of args)

```javascript
const sum = (...numbers) => {
    return numbers.reduce((total, n) => total + n, 0);
};

console.log(sum(1, 2, 3));       // 6
console.log(sum(1, 2, 3, 4, 5)); // 15
```

---

## Return Values

Functions can return a value. If no `return` is specified, the function returns `undefined`.

```javascript
// Returns a value
const multiply = (a, b) => a * b;
const result = multiply(3, 4); // 12

// Returns early (guard clause)
const divide = (a, b) => {
    if (b === 0) {
        return "Cannot divide by zero";
    }
    return a / b;
};

// Returns nothing (side effect only)
const logMessage = (msg) => {
    console.log(msg);
    // implicitly returns undefined
};
```

---

## Scope

Scope determines where variables are accessible:

```javascript
// Global scope
const globalVar = "I'm everywhere";

function example() {
    // Function scope
    const localVar = "I'm only in this function";
    console.log(globalVar); // ✓ Can access global
    console.log(localVar);  // ✓ Can access local
}

console.log(globalVar); // ✓ Can access global
// console.log(localVar); // ✗ ERROR: not defined
```

### Block Scope

`const` and `let` are block-scoped (confined to `{}`):

```javascript
if (true) {
    const blockVar = "I'm in this block only";
    let anotherBlock = "Me too";
}
// console.log(blockVar); // ✗ ERROR: not defined
```

---

## Higher-Order Functions

Functions that take other functions as arguments or return functions:

```javascript
// Taking a function as argument
const numbers = [1, 2, 3, 4, 5];

const doubled = numbers.map(n => n * 2);       // [2, 4, 6, 8, 10]
const evens = numbers.filter(n => n % 2 === 0); // [2, 4]
const total = numbers.reduce((sum, n) => sum + n, 0); // 15

// Returning a function
const createGreeter = (greeting) => {
    return (name) => `${greeting}, ${name}!`;
};

const sayHello = createGreeter("Hello");
const sayHi = createGreeter("Hi");

console.log(sayHello("Alice")); // "Hello, Alice!"
console.log(sayHi("Bob"));     // "Hi, Bob!"
```

---

## Callback Functions

A function passed to another function to be called later:

```javascript
// setTimeout — call a function after a delay
setTimeout(() => {
    console.log("This runs after 2 seconds");
}, 2000);

// Array methods use callbacks
const names = ["Alice", "Bob", "Charlie"];

names.forEach((name, index) => {
    console.log(`${index + 1}. ${name}`);
});
// 1. Alice
// 2. Bob
// 3. Charlie
```

---

## Closures

A function that remembers variables from its outer scope:

> **Note:** Closures are one of the most asked-about concepts in JavaScript interviews. The key insight is that inner functions retain access to variables from their parent function's scope, even after the parent function has finished executing.

> **Video:** [Closures Explained in 100 Seconds](https://www.youtube.com/watch?v=vKJpN5FAeF4) — Fireship

```javascript
const createCounter = () => {
    let count = 0; // This variable is "closed over"

    return {
        increment: () => ++count,
        decrement: () => --count,
        getCount: () => count,
    };
};

const counter = createCounter();
console.log(counter.increment()); // 1
console.log(counter.increment()); // 2
console.log(counter.decrement()); // 1
console.log(counter.getCount());  // 1
```

Closures are powerful — they let you create private state.

---

## Common Array Methods (using functions)

These all use callback functions:

```javascript
const people = [
    { name: "Alice", age: 28 },
    { name: "Bob", age: 22 },
    { name: "Charlie", age: 35 },
    { name: "Diana", age: 19 },
];

// map — transform each item
const names = people.map(person => person.name);
// ["Alice", "Bob", "Charlie", "Diana"]

// filter — keep items that pass a test
const adults = people.filter(person => person.age >= 21);
// [{ name: "Alice", age: 28 }, { name: "Bob", age: 22 }, { name: "Charlie", age: 35 }]

// find — get the first item that passes
const found = people.find(person => person.name === "Bob");
// { name: "Bob", age: 22 }

// some — does at least one item pass?
const hasMinors = people.some(person => person.age < 18);
// false

// every — do all items pass?
const allAdults = people.every(person => person.age >= 18);
// true

// sort — arrange items
const sorted = [...people].sort((a, b) => a.age - b.age);
// Sorted by age ascending
```

---

## Pure Functions

A pure function:
1. Always returns the same output for the same input
2. Has no side effects (doesn't modify anything outside itself)

```javascript
// Pure ✓
const add = (a, b) => a + b;
const formatName = (first, last) => `${first} ${last}`;

// Impure ✗ (modifies external state)
let total = 0;
const addToTotal = (n) => {
    total += n; // Side effect!
    return total;
};
```

Prefer pure functions — they're predictable and easier to test.

---

## Practice Exercises

```javascript
// 1. Write a function that takes a temperature in Celsius
//    and returns Fahrenheit: (C * 9/5) + 32

// 2. Write a function that takes an array of numbers
//    and returns only the ones greater than 10

// 3. Write a function that takes a string and returns
//    it reversed ("hello" → "olleh")

// 4. Write a createMultiplier function that takes a number
//    and returns a function that multiplies by that number
//    const triple = createMultiplier(3);
//    triple(5) → 15

// 5. Use reduce to count how many times each letter appears
//    in a string: "hello" → { h: 1, e: 1, l: 2, o: 1 }
```

---

## Summary

- Functions are reusable blocks of code
- Arrow functions (`=>`) are the modern standard
- Default parameters provide fallback values
- Scope controls where variables are accessible
- Higher-order functions take/return other functions
- Closures remember their outer scope
- `map`, `filter`, `reduce`, `find` are essential array methods
- Prefer pure functions

---

**Next:** [3.4 Arrays and Objects →](03-04-Arrays-and-Objects)
