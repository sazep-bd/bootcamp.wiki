# 3.4 Arrays and Objects

## Arrays

An array is an ordered list of values. Arrays are zero-indexed (first item is at position 0).

```javascript
const fruits = ["apple", "banana", "cherry"];
console.log(fruits[0]); // "apple"
console.log(fruits[1]); // "banana"
console.log(fruits.length); // 3
```

### Creating Arrays

```javascript
const empty = [];
const numbers = [1, 2, 3, 4, 5];
const mixed = ["hello", 42, true, null];
const nested = [[1, 2], [3, 4], [5, 6]];
```

### Modifying Arrays

```javascript
const fruits = ["apple", "banana", "cherry"];

// Add to end
fruits.push("date");       // ["apple", "banana", "cherry", "date"]

// Remove from end
fruits.pop();              // ["apple", "banana", "cherry"]

// Add to beginning
fruits.unshift("avocado"); // ["avocado", "apple", "banana", "cherry"]

// Remove from beginning
fruits.shift();            // ["apple", "banana", "cherry"]

// Remove/insert at position
fruits.splice(1, 1);              // Remove 1 item at index 1
fruits.splice(1, 0, "blueberry"); // Insert at index 1

// Find index
const index = fruits.indexOf("cherry"); // 2
```

### Array Methods (non-mutating)

These return new arrays without changing the original:

```javascript
const numbers = [1, 2, 3, 4, 5];

// map — transform each item
const doubled = numbers.map(n => n * 2);
// [2, 4, 6, 8, 10]

// filter — keep items that pass a test
const evens = numbers.filter(n => n % 2 === 0);
// [2, 4]

// find — first item that passes
const found = numbers.find(n => n > 3);
// 4

// findIndex — index of first item that passes
const idx = numbers.findIndex(n => n > 3);
// 3

// includes — does it contain this value?
const has3 = numbers.includes(3); // true

// some — does at least one pass?
const hasEven = numbers.some(n => n % 2 === 0); // true

// every — do all pass?
const allPositive = numbers.every(n => n > 0); // true

// reduce — accumulate into single value
const sum = numbers.reduce((acc, n) => acc + n, 0);
// 15

// slice — extract portion (start, end)
const middle = numbers.slice(1, 4); // [2, 3, 4]

// sort (careful: mutates the original!)
const sorted = [...numbers].sort((a, b) => a - b); // ascending
const desc = [...numbers].sort((a, b) => b - a);   // descending

// flat — flatten nested arrays
const nested = [[1, 2], [3, 4], [5]];
const flat = nested.flat(); // [1, 2, 3, 4, 5]
```

### Spread Operator

```javascript
const arr1 = [1, 2, 3];
const arr2 = [4, 5, 6];

// Combine arrays
const combined = [...arr1, ...arr2]; // [1, 2, 3, 4, 5, 6]

// Copy an array
const copy = [...arr1]; // [1, 2, 3]

// Add items while copying
const withExtra = [...arr1, 7, 8]; // [1, 2, 3, 7, 8]
```

---

## Objects

Objects store data as key-value pairs:

```javascript
const person = {
    name: "Alice",
    age: 28,
    city: "New York",
    isStudent: false,
};

// Access properties
console.log(person.name);     // "Alice" (dot notation)
console.log(person["age"]);   // 28 (bracket notation)

// Modify properties
person.age = 29;
person.email = "alice@example.com"; // Add new property

// Delete property
delete person.isStudent;

// Check if property exists
console.log("name" in person); // true
```

### Object Methods

```javascript
const person = { name: "Alice", age: 28, city: "NYC" };

// Get keys, values, entries
Object.keys(person);    // ["name", "age", "city"]
Object.values(person);  // ["Alice", 28, "NYC"]
Object.entries(person); // [["name","Alice"], ["age",28], ["city","NYC"]]

// Loop through
for (const [key, value] of Object.entries(person)) {
    console.log(`${key}: ${value}`);
}
```

### Spread with Objects

```javascript
const defaults = { theme: "light", lang: "en", fontSize: 14 };
const userPrefs = { theme: "dark", fontSize: 16 };

// Merge (later values override earlier ones)
const settings = { ...defaults, ...userPrefs };
// { theme: "dark", lang: "en", fontSize: 16 }

// Copy with modifications
const updated = { ...person, age: 30 };
```

---

## Destructuring

Extract values from arrays/objects into variables:

> **Note:** Destructuring is used *everywhere* in modern JavaScript and React. It's the syntax behind `const { name, age } = props`, `const [state, setState] = useState()`, and function parameter extraction. Master this — you'll use it in every file.

> **Video:** [Destructuring in JavaScript - ES6 Tutorial](https://www.youtube.com/watch?v=UgEaJBz3bjY) — Programming with Mosh

### Array Destructuring

```javascript
const colors = ["red", "green", "blue"];

const [first, second, third] = colors;
console.log(first);  // "red"
console.log(second); // "green"

// Skip items
const [, , last] = colors;
console.log(last); // "blue"

// With rest
const [head, ...rest] = colors;
console.log(head); // "red"
console.log(rest); // ["green", "blue"]
```

### Object Destructuring

```javascript
const person = { name: "Alice", age: 28, city: "NYC" };

const { name, age, city } = person;
console.log(name); // "Alice"
console.log(age);  // 28

// Rename variables
const { name: fullName, age: years } = person;
console.log(fullName); // "Alice"

// Default values
const { name, country = "Unknown" } = person;
console.log(country); // "Unknown"

// Nested destructuring
const user = {
    id: 1,
    profile: { firstName: "Alice", lastName: "Smith" },
};

const { profile: { firstName, lastName } } = user;
console.log(firstName); // "Alice"
```

### In Function Parameters

```javascript
// Instead of accessing properties inside the function:
const greetUser = ({ name, age }) => {
    return `Hi ${name}, you are ${age} years old`;
};

greetUser({ name: "Alice", age: 28 });
```

---

## JSON

JSON (JavaScript Object Notation) is how data is sent between servers and browsers:

```javascript
const person = { name: "Alice", age: 28 };

// Object → JSON string
const json = JSON.stringify(person);
console.log(json); // '{"name":"Alice","age":28}'

// JSON string → Object
const parsed = JSON.parse(json);
console.log(parsed.name); // "Alice"

// Pretty print
const pretty = JSON.stringify(person, null, 2);
```

---

## Practice Exercises

```javascript
// 1. Create an array of 5 numbers. Use map to create a new array
//    where each number is squared.

// 2. Create an array of objects (people with name and age).
//    Filter to only people over 25, then map to just their names.

// 3. Use reduce to find the longest word in:
//    ["apple", "banana", "strawberry", "kiwi"]

// 4. Create a person object. Use destructuring to extract
//    name and age into separate variables.

// 5. Merge two objects: defaults and user preferences.
//    User preferences should override defaults.
```

---

## Summary

- Arrays: ordered lists, zero-indexed
- Use `map`, `filter`, `reduce`, `find` (not manual loops) when possible
- Spread (`...`) copies/merges arrays and objects
- Objects: key-value pairs for structured data
- Destructuring extracts values concisely
- JSON serializes objects for storage/transmission

---

**Next:** [3.5 DOM Manipulation →](03-05-DOM-Manipulation)
