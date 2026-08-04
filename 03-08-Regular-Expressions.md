# 3.8 Regular Expressions (Regex)

## What are Regular Expressions?

A **regular expression** (regex) is a pattern that matches text. It's a mini-language for finding, validating, and extracting patterns in strings.

**Where you'll use regex:**
- Input validation (email, phone, password strength)
- Zod schemas (`z.string().regex(...)`)
- Playwright test matchers (`toHaveURL(/.*dashboard/)`)
- ESLint rules and config matchers
- Search and replace in code editors
- Route patterns in Express
- Log parsing and filtering
- grep/ripgrep in the terminal

> **Video:** [Regular Expressions (Regex) in 100 Seconds](https://www.youtube.com/watch?v=sXQxhojSdZM) — Fireship

> **Video:** [Learn Regular Expressions in 20 Minutes](https://www.youtube.com/watch?v=rhzKDrUiJVk) — Web Dev Simplified

> **Practice tool:** https://regex101.com — live regex tester with explanations (use this while learning!)

---

## Basic Syntax

```javascript
// Two ways to create a regex
const pattern1 = /hello/;              // Literal (most common)
const pattern2 = new RegExp("hello");  // Constructor (dynamic patterns)

// Test if pattern matches
/hello/.test("hello world");  // true
/hello/.test("hi there");     // false
```

---

## Character Classes

| Pattern | Matches | Example |
|---------|---------|---------|
| `.` | Any character (except newline) | `h.t` → "hat", "hot", "h2t" |
| `\d` | Any digit (0-9) | `\d\d` → "42", "09" |
| `\D` | Any non-digit | `\D` → "a", "!" |
| `\w` | Word character (a-z, A-Z, 0-9, _) | `\w+` → "hello_123" |
| `\W` | Non-word character | `\W` → " ", "!" |
| `\s` | Whitespace (space, tab, newline) | `\s` → " ", "\t" |
| `\S` | Non-whitespace | `\S+` → "hello" |
| `[abc]` | Any of a, b, or c | `[aeiou]` → vowels |
| `[^abc]` | NOT a, b, or c | `[^0-9]` → non-digits |
| `[a-z]` | Range: a through z | `[A-Za-z]` → any letter |

---

## Quantifiers

| Pattern | Meaning | Example |
|---------|---------|---------|
| `*` | 0 or more | `\d*` → "", "5", "123" |
| `+` | 1 or more | `\d+` → "5", "123" (not "") |
| `?` | 0 or 1 (optional) | `colou?r` → "color", "colour" |
| `{3}` | Exactly 3 | `\d{3}` → "123" |
| `{2,5}` | Between 2 and 5 | `\d{2,5}` → "12", "12345" |
| `{3,}` | 3 or more | `\w{3,}` → "abc", "hello" |

---

## Anchors and Boundaries

| Pattern | Meaning | Example |
|---------|---------|---------|
| `^` | Start of string | `^Hello` → matches "Hello world" |
| `$` | End of string | `world$` → matches "Hello world" |
| `\b` | Word boundary | `\bcat\b` → "cat" not "catch" |

```javascript
/^hello$/.test("hello");       // true (exact match)
/^hello$/.test("hello world"); // false (extra text)
/^hello/.test("hello world");  // true (starts with)
```

---

## Groups and Alternation

```javascript
// Groups (capture parts of the match)
const match = "2025-01-15".match(/(\d{4})-(\d{2})-(\d{2})/);
// match[0] = "2025-01-15" (full match)
// match[1] = "2025" (year)
// match[2] = "01" (month)
// match[3] = "15" (day)

// Named groups (more readable)
const match = "2025-01-15".match(/(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/);
// match.groups.year = "2025"
// match.groups.month = "01"
// match.groups.day = "15"

// Alternation (OR)
/cat|dog/.test("I have a cat");  // true
/cat|dog/.test("I have a dog");  // true

// Non-capturing group (grouping without capturing)
/(?:http|https):\/\//  // Matches http:// or https://
```

---

## Flags

| Flag | Meaning | Example |
|------|---------|---------|
| `g` | Global (find all matches, not just first) | `/\d+/g` |
| `i` | Case-insensitive | `/hello/i` matches "Hello" |
| `m` | Multiline (^ and $ match line starts/ends) | `/^start/m` |

```javascript
"Hello hello HELLO".match(/hello/gi);  // ["Hello", "hello", "HELLO"]
```

---

## JavaScript String Methods with Regex

```javascript
const text = "My phone is 123-456-7890 or 098-765-4321";

// test — does it match? (boolean)
/\d{3}-\d{3}-\d{4}/.test(text);  // true

// match — find matches
text.match(/\d{3}-\d{3}-\d{4}/g);  // ["123-456-7890", "098-765-4321"]

// replace — substitute matches
text.replace(/\d{3}-\d{3}-\d{4}/g, "[REDACTED]");
// "My phone is [REDACTED] or [REDACTED]"

// split — split by pattern
"one, two,  three".split(/,\s*/);  // ["one", "two", "three"]

// search — find index of first match
text.search(/\d{3}/);  // 12

// replaceAll — with pattern (ES2021)
"aabbcc".replaceAll(/[a-b]/g, "x");  // "xxxxcc"
```

---

## Real-World Patterns

### Email Validation (basic)

```javascript
const emailRegex = /^[a-zA-Z0-9._%+-]+@[a-zA-Z0-9.-]+\.[a-zA-Z]{2,}$/;

emailRegex.test("alice@example.com");  // true
emailRegex.test("invalid@");           // false
emailRegex.test("no-at-sign.com");     // false
```

### Password Strength

```javascript
// At least 8 chars, 1 uppercase, 1 lowercase, 1 number
const strongPassword = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$/;

strongPassword.test("Passw0rd");    // true
strongPassword.test("password");     // false (no uppercase, no digit)
strongPassword.test("SHORT1A");      // false (less than 8)
```

### Phone Number (US)

```javascript
const phone = /^\(?\d{3}\)?[-.\s]?\d{3}[-.\s]?\d{4}$/;

phone.test("123-456-7890");    // true
phone.test("(123) 456-7890");  // true
phone.test("1234567890");      // true
```

### URL

```javascript
const url = /^https?:\/\/[\w.-]+\.[a-z]{2,}(\/\S*)?$/i;

url.test("https://example.com");           // true
url.test("http://sub.domain.co.uk/path");  // true
url.test("not a url");                     // false
```

### Slug (URL-friendly string)

```javascript
const slug = /^[a-z0-9]+(-[a-z0-9]+)*$/;

slug.test("hello-world");     // true
slug.test("my-blog-post");    // true
slug.test("Hello World");     // false
slug.test("invalid--slug");   // false
```

---

## Regex in the Tools You'll Use

### Zod Validation

```javascript
import { z } from "zod";

const schema = z.object({
  username: z.string().regex(/^[a-zA-Z0-9_]{3,20}$/, "Invalid username"),
  phone: z.string().regex(/^\d{3}-\d{3}-\d{4}$/, "Format: 123-456-7890"),
});
```

### Playwright Matchers

```javascript
await expect(page).toHaveURL(/.*\/dashboard/);
await expect(page.getByText(/welcome/i)).toBeVisible();
await expect(page).toHaveTitle(/My App.*/);
```

### Express Route Patterns

```javascript
// Match numeric IDs only
app.get("/users/:id(\\d+)", handler);
```

### ESLint / Config Matchers

```json
{
  "files": ["**/*.{ts,tsx}"],
  "ignores": ["**/dist/**", "**/*.test.*"]
}
```

### VS Code Search (Ctrl+H with regex enabled)

```
Find:    console\.log\(.*\)
Replace: (empty — removes all console.logs)
```

---

## Lookahead and Lookbehind (Advanced)

```javascript
// Lookahead: match X only if followed by Y
/\d+(?= dollars)/.exec("100 dollars");  // "100" (number before "dollars")

// Negative lookahead: match X only if NOT followed by Y
/\d+(?! dollars)/.exec("100 euros");    // "100"

// Lookbehind: match X only if preceded by Y
/(?<=\$)\d+/.exec("$100");             // "100" (number after "$")

// Negative lookbehind: match X only if NOT preceded by Y
/(?<!\$)\d+/.exec("€100");             // "100"
```

---

## Practice Exercises

Test these at https://regex101.com:

1. Write a regex that matches a hex color code: `#fff`, `#a3b2c1`
2. Write a regex that extracts the domain from an email: `user@domain.com` → `domain.com`
3. Write a regex that validates a date in `DD/MM/YYYY` format
4. Write a regex that finds all words starting with a capital letter in a sentence
5. Write a regex that matches an IP address (basic): `192.168.1.1`
6. Use `replace` to convert `firstName lastName` to `lastName, firstName`

---

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Forgetting to escape `.` | `\.` matches literal dot (`.` matches any char) |
| Forgetting to escape `\` in strings | Use `/regex/` literals, not `new RegExp("\\d")` |
| Greedy matching catches too much | Use `*?` or `+?` for lazy (minimal) match |
| No anchors = partial matches | Add `^...$` for full-string validation |
| Overly complex regex | Break into multiple simpler checks |

> **Note:** There's a famous quote: "Some people, when confronted with a problem, think 'I know, I'll use regular expressions.' Now they have two problems." — Use regex for pattern matching, but don't try to parse HTML, JSON, or nested structures with it. Use proper parsers for those.

---

## Summary

- Regex matches patterns in text (validation, search, extraction)
- Character classes: `\d` (digit), `\w` (word), `\s` (space), `.` (any)
- Quantifiers: `+` (1+), `*` (0+), `?` (optional), `{n}` (exact)
- Anchors: `^` (start), `$` (end), `\b` (word boundary)
- Groups `()` capture sub-matches; `(?:)` groups without capturing
- Flags: `g` (global), `i` (case-insensitive)
- Use https://regex101.com for testing and learning
- Used in: Zod, Playwright, ESLint, Express, VS Code, CLI tools

---

**Next:** [3.9 Project: Interactive Todo App →](03-07-Project-Interactive-Todo-App)
