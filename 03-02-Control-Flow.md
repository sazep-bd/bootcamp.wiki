# 3.2 Control Flow

## What is Control Flow?

Control flow is how you tell your program to make decisions and repeat actions. Without it, code runs top to bottom in a straight line. With control flow, it can branch, loop, and respond to conditions.

> **Video:** [JavaScript If/Else, Loops, and Switch — Full Tutorial](https://www.youtube.com/watch?v=IsG4Xd6LlsM) — Bro Code

---

## If/Else Statements

Make decisions based on conditions:

```javascript
const age = 20;

if (age >= 18) {
    console.log("You are an adult");
} else {
    console.log("You are a minor");
}
```

### Multiple Conditions (else if)

```javascript
const score = 75;

if (score >= 90) {
    console.log("Grade: A");
} else if (score >= 80) {
    console.log("Grade: B");
} else if (score >= 70) {
    console.log("Grade: C");
} else if (score >= 60) {
    console.log("Grade: D");
} else {
    console.log("Grade: F");
}
```

### Combining Conditions

```javascript
const age = 25;
const hasLicense = true;

// AND (&&) — both must be true
if (age >= 18 && hasLicense) {
    console.log("You can drive");
}

// OR (||) — at least one must be true
const isWeekend = true;
const isHoliday = false;

if (isWeekend || isHoliday) {
    console.log("No work today!");
}

// NOT (!) — flip the condition
const isLoggedIn = false;

if (!isLoggedIn) {
    console.log("Please log in");
}
```

---

## Ternary Operator

A shorthand for simple if/else:

```javascript
// Syntax: condition ? valueIfTrue : valueIfFalse

const age = 20;
const status = age >= 18 ? "adult" : "minor";
console.log(status); // "adult"

// Useful for setting values
const greeting = isLoggedIn ? `Welcome, ${username}` : "Please log in";

// Can be used in template literals
console.log(`You are ${age >= 18 ? "an adult" : "a minor"}`);
```

Don't nest ternaries — use if/else for complex logic.

---

## Switch Statements

When you have many possible values for one variable:

```javascript
const day = "Monday";

switch (day) {
    case "Monday":
    case "Tuesday":
    case "Wednesday":
    case "Thursday":
    case "Friday":
        console.log("Weekday — time to work");
        break;
    case "Saturday":
    case "Sunday":
        console.log("Weekend — time to relax");
        break;
    default:
        console.log("Invalid day");
}
```

**Important:** Always include `break` after each case, or execution "falls through" to the next case.

---

## For Loops

Repeat code a specific number of times:

```javascript
// Basic for loop
for (let i = 0; i < 5; i++) {
    console.log(`Iteration ${i}`);
}
// Output: 0, 1, 2, 3, 4

// Counting down
for (let i = 10; i > 0; i--) {
    console.log(i);
}
// Output: 10, 9, 8, ... 1

// Looping through an array
const fruits = ["apple", "banana", "cherry"];

for (let i = 0; i < fruits.length; i++) {
    console.log(fruits[i]);
}
```

### For...of (modern — preferred for arrays)

```javascript
const colors = ["red", "green", "blue"];

for (const color of colors) {
    console.log(color);
}
// red, green, blue
```

### For...in (for objects)

```javascript
const person = { name: "Alice", age: 28, city: "NYC" };

for (const key in person) {
    console.log(`${key}: ${person[key]}`);
}
// name: Alice
// age: 28
// city: NYC
```

---

## While Loops

Repeat while a condition is true:

```javascript
let count = 0;

while (count < 5) {
    console.log(`Count: ${count}`);
    count++;
}
// 0, 1, 2, 3, 4
```

### Do...While

Runs at least once, then checks the condition:

```javascript
let input;
do {
    input = "valid"; // In real code, this would be user input
    console.log("Processing input...");
} while (input !== "valid");
```

---

## Loop Control

### Break — Exit the loop entirely

```javascript
for (let i = 0; i < 100; i++) {
    if (i === 5) {
        break; // Stop at 5
    }
    console.log(i);
}
// 0, 1, 2, 3, 4
```

### Continue — Skip to the next iteration

```javascript
for (let i = 0; i < 10; i++) {
    if (i % 2 === 0) {
        continue; // Skip even numbers
    }
    console.log(i);
}
// 1, 3, 5, 7, 9
```

---

## Truthy and Falsy

JavaScript treats some values as `false` in conditions:

**Falsy values** (act like `false`):
```javascript
false
0
"" (empty string)
null
undefined
NaN
```

**Everything else is truthy** (acts like `true`):
```javascript
true
42 (any non-zero number)
"hello" (any non-empty string)
[] (empty array)
{} (empty object)
```

This means you can write:

```javascript
const username = "";

if (username) {
    console.log(`Hello, ${username}`);
} else {
    console.log("No username provided");
}
// "No username provided" because "" is falsy
```

---

## Error Handling (try/catch)

Handle errors gracefully instead of crashing:

```javascript
try {
    // Code that might fail
    const data = JSON.parse("invalid json");
} catch (error) {
    // Handle the error
    console.error("Failed to parse JSON:", error.message);
} finally {
    // Always runs (optional)
    console.log("Done attempting to parse");
}
```

### Throwing Errors

```javascript
function divide(a, b) {
    if (b === 0) {
        throw new Error("Cannot divide by zero");
    }
    return a / b;
}

try {
    const result = divide(10, 0);
} catch (error) {
    console.error(error.message); // "Cannot divide by zero"
}
```

---

## Practice Exercises

```javascript
// 1. FizzBuzz: Print 1-100. For multiples of 3 print "Fizz",
//    multiples of 5 print "Buzz", multiples of both print "FizzBuzz"

// 2. Write a function that takes a score (0-100) and returns a letter grade

// 3. Loop through the numbers 1-50 and print only the even ones

// 4. Use a while loop to find the first number greater than 1000
//    that is divisible by both 7 and 13

// 5. Create a try/catch that handles a TypeError
```

---

## Summary

- `if/else` for conditional logic
- Ternary (`? :`) for simple one-line conditions
- `switch` for many possible values
- `for` and `for...of` to repeat over arrays
- `while` to repeat while a condition holds
- `break` exits a loop, `continue` skips an iteration
- Falsy values: `false`, `0`, `""`, `null`, `undefined`, `NaN`
- `try/catch` handles errors without crashing

---

**Next:** [3.3 Functions →](03-03-Functions)
