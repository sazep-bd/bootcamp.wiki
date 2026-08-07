# 12.20 JavaScript Polyfills

## What is a Polyfill?

A **polyfill** is code that implements a feature on browsers or environments that don't natively support it. Think of it as a compatibility patch — if the browser doesn't have `Array.includes()`, you write the code to add it yourself.

**Analogy:** Imagine you're visiting a country where the power outlets are different. A polyfill is the adapter plug — it lets your device work in an environment that wasn't originally designed for it.

### When You Encounter Polyfills

- **Older browser support** — your app needs to work on IE11 or older Safari versions
- **Node.js version gaps** — a production server runs Node 14 but you use Node 20 features
- **Interview questions** — implementing `map`, `bind`, `Promise` from scratch is a classic frontend interview pattern
- **Understanding library internals** — knowing how things work under the hood makes you a better debugger

> **Video:** [Polyfills in JavaScript](https://www.youtube.com/watch?v=IJoNqRbzBxs) — Akshay Saini (Namaste JavaScript series, extremely popular for interview prep)

> **Video:** [Babel and Polyfills Explained](https://www.youtube.com/watch?v=ahunJjMHRFQ) — Traversy Media

---

## How Polyfills Work

The pattern is always the same:

1. **Check** if the feature already exists
2. **If not**, add your implementation to the prototype or global object

```typescript
// Feature detection pattern
if (!Array.prototype.includes) {
  Array.prototype.includes = function (searchElement: unknown, fromIndex?: number): boolean {
    const start = fromIndex ?? 0;
    for (let i = start; i < this.length; i++) {
      if (this[i] === searchElement) return true;
    }
    return false;
  };
}
```

This is called **feature detection** — you only add the polyfill when the environment actually needs it. This avoids overwriting native (faster) implementations.


---

## Writing Your Own Polyfills (Interview Favorites)

> **Important:** Polyfill questions are EXTREMELY common in frontend interviews. Being able to write `Array.map`, `Promise`, `bind`, `debounce` from scratch is a strong signal to employers. Practice these until you can write them without thinking.

---

### 1. Array.prototype.map

`map` creates a new array by applying a callback to every element.

**Native usage:**

```typescript
const numbers = [1, 2, 3, 4];
const doubled = numbers.map((n) => n * 2);
console.log(doubled); // [2, 4, 6, 8]
```

**Polyfill implementation:**

```typescript
if (!Array.prototype.myMap) {
  Array.prototype.myMap = function <T, U>(
    callback: (value: T, index: number, array: T[]) => U,
    thisArg?: unknown
  ): U[] {
    if (typeof callback !== "function") {
      throw new TypeError(`${callback} is not a function`);
    }

    const result: U[] = [];
    for (let i = 0; i < this.length; i++) {
      // Skip holes in sparse arrays (matches native behavior)
      if (i in this) {
        result[i] = callback.call(thisArg, this[i], i, this);
      }
    }
    return result;
  };
}
```

**Test:**

```typescript
const nums = [1, 2, 3];
const result = nums.myMap((n) => n * 10);
console.log(result); // [10, 20, 30]

// Test with thisArg
const obj = { multiplier: 5 };
const withThis = nums.myMap(function (n) {
  return n * this.multiplier;
}, obj);
console.log(withThis); // [5, 10, 15]

// Test sparse arrays
const sparse = [1, , 3]; // hole at index 1
console.log(sparse.myMap((n) => n * 2)); // [2, empty, 6]
```


---

### 2. Array.prototype.filter

`filter` returns a new array containing only elements that pass a predicate test.

**Native usage:**

```typescript
const numbers = [1, 2, 3, 4, 5, 6];
const evens = numbers.filter((n) => n % 2 === 0);
console.log(evens); // [2, 4, 6]
```

**Polyfill implementation:**

```typescript
if (!Array.prototype.myFilter) {
  Array.prototype.myFilter = function <T>(
    predicate: (value: T, index: number, array: T[]) => boolean,
    thisArg?: unknown
  ): T[] {
    if (typeof predicate !== "function") {
      throw new TypeError(`${predicate} is not a function`);
    }

    const result: T[] = [];
    for (let i = 0; i < this.length; i++) {
      if (i in this) {
        if (predicate.call(thisArg, this[i], i, this)) {
          result.push(this[i]);
        }
      }
    }
    return result;
  };
}
```

**Test:**

```typescript
const words = ["hello", "world", "hi", "hey"];
const short = words.myFilter((w) => w.length <= 3);
console.log(short); // ["hi", "hey"]

const numbers = [0, 1, false, 2, "", 3];
const truthy = numbers.myFilter(Boolean);
console.log(truthy); // [1, 2, 3]
```


---

### 3. Array.prototype.reduce

`reduce` processes an array into a single accumulated value by running a callback on each element.

**Native usage:**

```typescript
const numbers = [1, 2, 3, 4];
const sum = numbers.reduce((acc, curr) => acc + curr, 0);
console.log(sum); // 10

const grouped = ["apple", "banana", "avocado"].reduce((acc, fruit) => {
  const letter = fruit[0];
  acc[letter] = acc[letter] || [];
  acc[letter].push(fruit);
  return acc;
}, {} as Record<string, string[]>);
console.log(grouped); // { a: ["apple", "avocado"], b: ["banana"] }
```

**Polyfill implementation:**

```typescript
if (!Array.prototype.myReduce) {
  Array.prototype.myReduce = function <T, U>(
    callback: (accumulator: U, currentValue: T, index: number, array: T[]) => U,
    initialValue?: U
  ): U {
    if (typeof callback !== "function") {
      throw new TypeError(`${callback} is not a function`);
    }

    const hasInitial = arguments.length >= 2;
    let accumulator: U;
    let startIndex: number;

    if (hasInitial) {
      accumulator = initialValue as U;
      startIndex = 0;
    } else {
      // No initial value — use first element as accumulator
      if (this.length === 0) {
        throw new TypeError("Reduce of empty array with no initial value");
      }
      accumulator = this[0] as unknown as U;
      startIndex = 1;
    }

    for (let i = startIndex; i < this.length; i++) {
      if (i in this) {
        accumulator = callback(accumulator, this[i], i, this);
      }
    }

    return accumulator;
  };
}
```

**Test:**

```typescript
const nums = [1, 2, 3, 4, 5];
console.log(nums.myReduce((acc, n) => acc + n, 0)); // 15
console.log(nums.myReduce((acc, n) => acc * n, 1)); // 120

// Without initial value
console.log([10, 20, 30].myReduce((acc, n) => acc + n)); // 60

// Error case
try {
  [].myReduce((acc, n) => acc + n);
} catch (e) {
  console.log(e.message); // "Reduce of empty array with no initial value"
}
```


---

### 4. Promise (Simplified)

A simplified Promise implementation supporting resolve, reject, then, and catch.

**Native usage:**

```typescript
const promise = new Promise<string>((resolve, reject) => {
  setTimeout(() => resolve("Done!"), 1000);
});

promise
  .then((value) => console.log(value)) // "Done!" after 1s
  .catch((err) => console.error(err));
```

**Polyfill implementation:**

```typescript
class MyPromise<T> {
  private state: "pending" | "fulfilled" | "rejected" = "pending";
  private value: T | undefined;
  private reason: unknown;
  private onFulfilledCallbacks: Array<(value: T) => void> = [];
  private onRejectedCallbacks: Array<(reason: unknown) => void> = [];

  constructor(executor: (resolve: (value: T) => void, reject: (reason: unknown) => void) => void) {
    const resolve = (value: T) => {
      if (this.state !== "pending") return;
      this.state = "fulfilled";
      this.value = value;
      this.onFulfilledCallbacks.forEach((fn) => fn(value));
    };

    const reject = (reason: unknown) => {
      if (this.state !== "pending") return;
      this.state = "rejected";
      this.reason = reason;
      this.onRejectedCallbacks.forEach((fn) => fn(reason));
    };

    try {
      executor(resolve, reject);
    } catch (err) {
      reject(err);
    }
  }

  then<U>(
    onFulfilled?: (value: T) => U | MyPromise<U>,
    onRejected?: (reason: unknown) => U | MyPromise<U>
  ): MyPromise<U> {
    return new MyPromise<U>((resolve, reject) => {
      const handleFulfilled = (value: T) => {
        try {
          if (onFulfilled) {
            const result = onFulfilled(value);
            if (result instanceof MyPromise) {
              result.then(resolve, reject);
            } else {
              resolve(result);
            }
          } else {
            resolve(value as unknown as U);
          }
        } catch (err) {
          reject(err);
        }
      };

      const handleRejected = (reason: unknown) => {
        try {
          if (onRejected) {
            const result = onRejected(reason);
            if (result instanceof MyPromise) {
              result.then(resolve, reject);
            } else {
              resolve(result);
            }
          } else {
            reject(reason);
          }
        } catch (err) {
          reject(err);
        }
      };

      if (this.state === "fulfilled") {
        // Use queueMicrotask to match native async behavior
        queueMicrotask(() => handleFulfilled(this.value as T));
      } else if (this.state === "rejected") {
        queueMicrotask(() => handleRejected(this.reason));
      } else {
        this.onFulfilledCallbacks.push((val) => queueMicrotask(() => handleFulfilled(val)));
        this.onRejectedCallbacks.push((err) => queueMicrotask(() => handleRejected(err)));
      }
    });
  }

  catch<U>(onRejected: (reason: unknown) => U | MyPromise<U>): MyPromise<U> {
    return this.then(undefined, onRejected);
  }

  static resolve<T>(value: T): MyPromise<T> {
    return new MyPromise((resolve) => resolve(value));
  }

  static reject(reason: unknown): MyPromise<never> {
    return new MyPromise((_, reject) => reject(reason));
  }
}
```

**Test:**

```typescript
// Basic resolve
new MyPromise<string>((resolve) => {
  setTimeout(() => resolve("Hello"), 100);
}).then((val) => {
  console.log(val); // "Hello"
});

// Chaining
MyPromise.resolve(1)
  .then((n) => n + 1)
  .then((n) => n * 10)
  .then((n) => console.log(n)); // 20

// Error handling
MyPromise.reject("oops")
  .catch((err) => {
    console.log("Caught:", err); // "Caught: oops"
    return "recovered";
  })
  .then((val) => console.log(val)); // "recovered"
```


---

### 5. Function.prototype.bind

`bind` returns a new function with a fixed `this` value and optionally pre-filled arguments (partial application).

**Native usage:**

```typescript
const user = {
  name: "Alice",
  greet(greeting: string, punctuation: string) {
    return `${greeting}, ${this.name}${punctuation}`;
  },
};

const greetAlice = user.greet.bind(user, "Hello");
console.log(greetAlice("!")); // "Hello, Alice!"
console.log(greetAlice("?")); // "Hello, Alice?"
```

**Polyfill implementation:**

```typescript
if (!Function.prototype.myBind) {
  Function.prototype.myBind = function (thisArg: unknown, ...boundArgs: unknown[]) {
    if (typeof this !== "function") {
      throw new TypeError("Bind must be called on a function");
    }

    const originalFn = this;

    const boundFunction = function (...callArgs: unknown[]) {
      // Handle `new` keyword — when used as constructor, ignore bound this
      const isNewCall = this instanceof boundFunction;
      return originalFn.apply(
        isNewCall ? this : thisArg,
        [...boundArgs, ...callArgs]
      );
    };

    // Maintain prototype chain for `new` to work correctly
    if (originalFn.prototype) {
      boundFunction.prototype = Object.create(originalFn.prototype);
    }

    return boundFunction;
  };
}
```

**Test:**

```typescript
function multiply(a: number, b: number): number {
  return a * b;
}

const double = multiply.myBind(null, 2);
console.log(double(5));  // 10
console.log(double(10)); // 20

// With this context
const logger = {
  prefix: "[LOG]",
  log(message: string) {
    return `${this.prefix} ${message}`;
  },
};

const boundLog = logger.log.myBind(logger);
console.log(boundLog("Hello")); // "[LOG] Hello"

// Proving this is bound correctly even when detached
const detached = logger.log.myBind({ prefix: "[DEBUG]" });
console.log(detached("Test")); // "[DEBUG] Test"
```


---

### 6. Function.prototype.call / apply

`call` invokes a function with a specified `this` and individual arguments.
`apply` does the same but takes arguments as an array.

**Native usage:**

```typescript
function introduce(greeting: string, punctuation: string): string {
  return `${greeting}, I'm ${this.name}${punctuation}`;
}

const person = { name: "Bob" };
console.log(introduce.call(person, "Hi", "!"));    // "Hi, I'm Bob!"
console.log(introduce.apply(person, ["Hey", "."])); // "Hey, I'm Bob."
```

**Polyfill implementation:**

```typescript
if (!Function.prototype.myCall) {
  Function.prototype.myCall = function (thisArg: any, ...args: unknown[]) {
    if (typeof this !== "function") {
      throw new TypeError("myCall must be called on a function");
    }

    // Handle null/undefined → globalThis (matches native behavior)
    const context = thisArg ?? globalThis;

    // Use a unique symbol to avoid property name collisions
    const fnSymbol = Symbol("fn");
    context[fnSymbol] = this;

    const result = context[fnSymbol](...args);
    delete context[fnSymbol];

    return result;
  };
}

if (!Function.prototype.myApply) {
  Function.prototype.myApply = function (thisArg: any, args?: unknown[]) {
    if (typeof this !== "function") {
      throw new TypeError("myApply must be called on a function");
    }

    const context = thisArg ?? globalThis;
    const fnSymbol = Symbol("fn");
    context[fnSymbol] = this;

    const result = args ? context[fnSymbol](...args) : context[fnSymbol]();
    delete context[fnSymbol];

    return result;
  };
}
```

**Test:**

```typescript
function sum(a: number, b: number, c: number): number {
  return a + b + c + (this.base || 0);
}

const ctx = { base: 100 };

console.log(sum.myCall(ctx, 1, 2, 3));      // 106
console.log(sum.myApply(ctx, [1, 2, 3]));   // 106
console.log(sum.myCall(null, 1, 2, 3));     // 6 (no base)
```


---

### 7. Object.assign

`Object.assign` copies all enumerable own properties from source objects into a target object (shallow merge).

**Native usage:**

```typescript
const target = { a: 1, b: 2 };
const source = { b: 3, c: 4 };
const result = Object.assign(target, source);
console.log(result); // { a: 1, b: 3, c: 4 }
console.log(target === result); // true (mutates target)
```

**Polyfill implementation:**

```typescript
function myObjectAssign<T extends object>(target: T, ...sources: object[]): T {
  if (target === null || target === undefined) {
    throw new TypeError("Cannot convert undefined or null to object");
  }

  const to = Object(target) as T;

  for (const source of sources) {
    if (source === null || source === undefined) continue;

    // Copy all own enumerable properties
    for (const key of Object.keys(source)) {
      to[key as keyof T] = (source as any)[key];
    }

    // Also copy enumerable symbol properties
    const symbols = Object.getOwnPropertySymbols(source);
    for (const sym of symbols) {
      const descriptor = Object.getOwnPropertyDescriptor(source, sym);
      if (descriptor?.enumerable) {
        (to as any)[sym] = (source as any)[sym];
      }
    }
  }

  return to;
}
```

**Test:**

```typescript
const a = { x: 1 };
const b = { y: 2 };
const c = { x: 10, z: 3 };

const merged = myObjectAssign({}, a, b, c);
console.log(merged); // { x: 10, y: 2, z: 3 }

// Shallow — nested objects are references, not copies
const nested = myObjectAssign({}, { data: { deep: true } });
console.log(nested.data.deep); // true (same reference)
```


---

### 8. Array.prototype.flat

`flat` creates a new array with all sub-array elements concatenated recursively up to a specified depth.

**Native usage:**

```typescript
const nested = [1, [2, 3], [4, [5, 6]]];
console.log(nested.flat());    // [1, 2, 3, 4, [5, 6]] — depth 1 (default)
console.log(nested.flat(2));   // [1, 2, 3, 4, 5, 6]
console.log(nested.flat(Infinity)); // [1, 2, 3, 4, 5, 6]
```

**Polyfill implementation:**

```typescript
if (!Array.prototype.myFlat) {
  Array.prototype.myFlat = function (depth: number = 1): unknown[] {
    const result: unknown[] = [];

    const flatten = (arr: unknown[], currentDepth: number) => {
      for (let i = 0; i < arr.length; i++) {
        if (!(i in arr)) continue; // Skip holes

        const item = arr[i];
        if (Array.isArray(item) && currentDepth > 0) {
          flatten(item, currentDepth - 1);
        } else {
          result.push(item);
        }
      }
    };

    flatten(this, depth);
    return result;
  };
}
```

**Test:**

```typescript
console.log([1, [2, [3, [4]]]].myFlat());         // [1, 2, [3, [4]]]
console.log([1, [2, [3, [4]]]].myFlat(2));         // [1, 2, 3, [4]]
console.log([1, [2, [3, [4]]]].myFlat(Infinity));  // [1, 2, 3, 4]
console.log([[1], [2], [3]].myFlat());             // [1, 2, 3]

// Handles sparse arrays
console.log([1, , [2, , 3]].myFlat()); // [1, 2, 3] (holes removed)
```


---

### 9. debounce

`debounce` delays invoking a function until a specified time has passed since the last call. Useful for search inputs, window resize handlers, and form validation.

**Native usage (with lodash):**

```typescript
import { debounce } from "lodash";

const search = debounce((query: string) => {
  fetch(`/api/search?q=${query}`);
}, 300);

// Only fires after user stops typing for 300ms
inputElement.addEventListener("input", (e) => search(e.target.value));
```

**Polyfill implementation:**

```typescript
function debounce<T extends (...args: any[]) => any>(
  fn: T,
  delay: number
): (...args: Parameters<T>) => void {
  let timeoutId: ReturnType<typeof setTimeout> | null = null;

  return function (this: unknown, ...args: Parameters<T>) {
    // Clear previous timer — restart the wait
    if (timeoutId !== null) {
      clearTimeout(timeoutId);
    }

    // Set new timer
    timeoutId = setTimeout(() => {
      fn.apply(this, args);
      timeoutId = null;
    }, delay);
  };
}
```

**Test:**

```typescript
let callCount = 0;
const increment = debounce(() => {
  callCount++;
}, 100);

// Rapid calls — only the last one should fire
increment();
increment();
increment();

setTimeout(() => {
  console.log(callCount); // 1 (only fired once after 100ms pause)
}, 200);
```

**With cancel support (bonus):**

```typescript
function debounceWithCancel<T extends (...args: any[]) => any>(
  fn: T,
  delay: number
) {
  let timeoutId: ReturnType<typeof setTimeout> | null = null;

  const debounced = function (this: unknown, ...args: Parameters<T>) {
    if (timeoutId !== null) clearTimeout(timeoutId);
    timeoutId = setTimeout(() => {
      fn.apply(this, args);
      timeoutId = null;
    }, delay);
  };

  debounced.cancel = () => {
    if (timeoutId !== null) {
      clearTimeout(timeoutId);
      timeoutId = null;
    }
  };

  return debounced;
}
```


---

### 10. throttle

`throttle` ensures a function is called at most once per specified interval. Unlike debounce, it guarantees execution at regular intervals during continuous events.

**Native usage (with lodash):**

```typescript
import { throttle } from "lodash";

const handleScroll = throttle(() => {
  console.log("Scroll position:", window.scrollY);
}, 200);

// Fires at most once every 200ms, even during continuous scrolling
window.addEventListener("scroll", handleScroll);
```

**Polyfill implementation:**

```typescript
function throttle<T extends (...args: any[]) => any>(
  fn: T,
  interval: number
): (...args: Parameters<T>) => void {
  let lastCallTime = 0;
  let timeoutId: ReturnType<typeof setTimeout> | null = null;

  return function (this: unknown, ...args: Parameters<T>) {
    const now = Date.now();
    const timeSinceLastCall = now - lastCallTime;

    if (timeSinceLastCall >= interval) {
      // Enough time passed — execute immediately
      lastCallTime = now;
      fn.apply(this, args);
    } else if (timeoutId === null) {
      // Schedule trailing call to catch the last invocation
      timeoutId = setTimeout(() => {
        lastCallTime = Date.now();
        timeoutId = null;
        fn.apply(this, args);
      }, interval - timeSinceLastCall);
    }
  };
}
```

**Test:**

```typescript
let callCount = 0;
const throttled = throttle(() => {
  callCount++;
}, 100);

// Simulate rapid calls over 350ms
const intervalId = setInterval(throttled, 10);

setTimeout(() => {
  clearInterval(intervalId);
  // Should have fired ~3-4 times (not 35 times)
  console.log(`Called ${callCount} times`); // ~3-4
}, 350);
```

**Key difference between debounce and throttle:**

| | Debounce | Throttle |
|---|----------|----------|
| **When it fires** | After a pause in calls | At regular intervals during calls |
| **Use case** | Search input, form validation | Scroll handler, resize handler |
| **Guarantee** | Fires once after activity stops | Fires at consistent intervals |


---

## core-js and Babel

### What is core-js?

`core-js` is the most comprehensive JavaScript polyfill library. It provides polyfills for:
- ECMAScript features (Promise, Symbol, Array methods, Object methods)
- Web platform APIs (URL, URLSearchParams, structuredClone)
- Proposals (Array.groupBy, decorators)

You rarely use it directly — bundlers like Babel pull from it automatically.

### How Babel Uses core-js

Babel doesn't transform new APIs — it only transforms syntax. For example, Babel can transform arrow functions into regular functions, but it can't make `Array.prototype.includes` exist. That's where core-js comes in.

**babel.config.js:**

```javascript
module.exports = {
  presets: [
    [
      "@babel/preset-env",
      {
        useBuiltIns: "usage", // Only import polyfills you actually use
        corejs: 3,            // Use core-js version 3
        targets: "> 0.25%, not dead", // Your browser targets
      },
    ],
  ],
};
```

### useBuiltIns Options

| Option | Behavior |
|--------|----------|
| `"usage"` | Automatically imports only the polyfills your code actually needs (recommended) |
| `"entry"` | You add one `import "core-js"` at entry point; Babel replaces it with specific imports based on targets |
| `false` | No automatic polyfilling — you handle it yourself |

### The "targets" Concept

Your browserslist targets determine which polyfills are needed:

```javascript
// .browserslistrc
last 2 Chrome versions   // Chrome 90+ → almost zero polyfills needed
> 0.5%, last 2 versions  // Broader support → more polyfills
IE 11                    // IE11 → MANY polyfills (Promise, Symbol, Array methods, etc.)
```

**The rule:** the more modern your targets, the fewer polyfills you ship, the smaller your bundle.

### How Vite/Next.js Handle Polyfills

**Vite:** By default, Vite targets modern browsers (native ESM support). It does NOT polyfill anything. If you need legacy browser support, you add `@vitejs/plugin-legacy`:

```typescript
// vite.config.ts
import legacy from "@vitejs/plugin-legacy";

export default {
  plugins: [
    legacy({
      targets: ["defaults", "not IE 11"], // or include IE 11
    }),
  ],
};
```

Under the hood, this plugin:
1. Generates a modern bundle (no polyfills) for modern browsers
2. Generates a legacy bundle (with core-js polyfills) for older browsers
3. Uses `<script type="module">` / `<script nomodule>` to serve the right one

**Next.js:** Automatically polyfills based on your browserslist. It includes polyfills for:
- `fetch` (for older browsers)
- `Object.assign`
- `URL` / `URLSearchParams`
- And more, based on what your code uses

You don't configure anything — it reads your `.browserslistrc` or `package.json` browserslist field.


---

## When You Still Need Polyfills in 2025

### Feature Support Table

| Feature | Chrome 90+ | Safari 15+ | Firefox 90+ | Node 18+ | IE11 |
|---------|:----------:|:----------:|:-----------:|:--------:|:----:|
| Promise | ✅ | ✅ | ✅ | ✅ | ❌ |
| Array.flat/flatMap | ✅ | ✅ | ✅ | ✅ | ❌ |
| Optional chaining (?.) | ✅ | ✅ | ✅ | ✅ | ❌ |
| Nullish coalescing (??) | ✅ | ✅ | ✅ | ✅ | ❌ |
| Array.at() | ✅ | ✅ | ✅ | ✅ | ❌ |
| structuredClone | ✅ | ✅ | ✅ | ✅ (17+) | ❌ |
| Object.groupBy | ✅ (117+) | ✅ (17.4+) | ✅ (119+) | ✅ (21+) | ❌ |
| Array.fromAsync | ✅ (121+) | ✅ (17.4+) | ✅ (121+) | ✅ (22+) | ❌ |
| Iterator helpers | ✅ (122+) | ❌ | ✅ (131+) | ❌ | ❌ |
| Temporal API | ❌ | ❌ | ❌ | ❌ | ❌ |

### Modern Baseline

If you target the **latest 2 versions** of Chrome, Firefox, Safari, and Edge — you need almost zero polyfills. The modern web is very capable.

### Node.js Considerations

Node.js is a different story. Companies often run older LTS versions in production:

- **Node 16** (EOL) — missing `structuredClone`, `Array.at()`, `Object.hasOwn()`
- **Node 18** (maintenance LTS) — missing `Object.groupBy`, `Array.fromAsync`
- **Node 20** (active LTS) — missing `Iterator helpers`, `Temporal`

### React Native / Hermes Engine

React Native's Hermes engine has specific gaps:
- No `Intl` support (needs polyfill or enabling via build flag)
- Limited `Proxy` support
- Some `RegExp` features missing (lookbehind assertions)

If you work in React Native, check the [Hermes compatibility table](https://hermesengine.dev/docs/language-features/).


---

## The Modern Approach

### Don't Manually Polyfill in 2025

In modern development, you almost never write polyfills by hand. Your tools handle it:

| Tool | How It Handles Polyfills |
|------|--------------------------|
| **Vite** | No polyfills by default (targets modern browsers). Add `@vitejs/plugin-legacy` only if you need IE/old Safari support |
| **Next.js** | Automatic polyfilling based on browserslist. Zero config needed |
| **esbuild** | No polyfilling by design — assumes modern targets. Use a separate tool if you need them |
| **Webpack + Babel** | `@babel/preset-env` with `useBuiltIns: "usage"` and `corejs: 3` |
| **SWC** | Similar to Babel — handles syntax transforms, pairs with core-js for API polyfills |

### Vite with Legacy Support (When Needed)

```bash
npm install @vitejs/plugin-legacy -D
```

```typescript
// vite.config.ts
import { defineConfig } from "vite";
import legacy from "@vitejs/plugin-legacy";

export default defineConfig({
  plugins: [
    legacy({
      targets: ["defaults", "IE 11"],
      additionalLegacyPolyfills: ["regenerator-runtime/runtime"],
    }),
  ],
});
```

Result: your bundle grows significantly because it includes a separate legacy build with all the polyfills. This is why you only add it when you genuinely need old browser support.

### Next.js Automatic Polyfilling

Next.js includes these polyfills automatically when your browserslist targets need them:
- `fetch` (via `whatwg-fetch`)
- `Object.assign`
- `URL` and `URLSearchParams`
- `Promise` (for IE11, if you target it)

You don't import anything manually. It just works.

### The Bottom Line

> **You probably don't need to add polyfills manually anymore, BUT you need to understand them for:**
> 1. **Interviews** — writing `map`, `Promise`, `bind` from scratch
> 2. **Debugging** — understanding why your bundle is large or why a feature fails in a specific environment
> 3. **Configuration** — knowing what `useBuiltIns`, `corejs`, and `browserslist` do when you configure Babel/Vite
> 4. **Edge cases** — React Native, embedded webviews, older Node.js versions


---

## Practice Exercises

### Exercise 1: Array.prototype.map Polyfill

Write a complete polyfill for `Array.prototype.map` without using the native `.map()`. Your implementation should:
- Accept a callback and optional `thisArg`
- Handle sparse arrays correctly (skip holes)
- Pass `(element, index, array)` to the callback
- Throw TypeError if callback isn't a function

### Exercise 2: Simplified Promise

Write a `MyPromise` class that supports:
- Constructor with `(resolve, reject)` executor
- `.then()` with chaining (return value becomes next promise's value)
- `.catch()` for error handling
- Async resolution (callbacks registered before resolve should still fire)

### Exercise 3: Debounce and Throttle

Write both `debounce` and `throttle` from scratch. Then write tests that prove:
- Debounce: rapid calls only trigger one execution after the delay
- Throttle: continuous calls execute at most once per interval
- Both preserve `this` context and arguments

### Exercise 4: Function.prototype.bind

Write a `myBind` that:
- Returns a new function with bound `this`
- Supports partial application (pre-filling arguments)
- Works correctly when the bound function is used with `new`

### Exercise 5: Vite Legacy Build Comparison

1. Create a Vite project with `npm create vite@latest`
2. Build it normally — note the bundle size
3. Add `@vitejs/plugin-legacy` targeting IE11
4. Build again — compare the bundle sizes
5. Open the dist folder and look at the generated `<script>` tags — observe `type="module"` vs `nomodule`

---

## Summary

Polyfills bridge the gap between what your code uses and what the runtime supports. In 2025, your build tools handle polyfills automatically — but understanding how they work is essential for interviews, debugging, and making informed configuration decisions.

Key takeaways:
- **Feature detection pattern:** check if it exists before adding it
- **Interview must-knows:** `map`, `filter`, `reduce`, `bind`, `call/apply`, `Promise`, `debounce`, `throttle`
- **Modern tooling:** Babel + core-js, Vite's plugin-legacy, Next.js automatic polyfilling
- **The less you target, the less you polyfill:** modern browsers need almost nothing; IE11 needs everything

---

**Next:** [13.1 TypeScript Project Setup →](13-01-TypeScript-Project-Setup)