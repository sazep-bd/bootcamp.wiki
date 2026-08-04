# 13.9 Date and Time Handling

## Why Dates Are Hard

Dates are one of the most error-prone areas in programming — timezones, daylight saving, formatting, parsing, and comparison all have edge cases that bite.

> **Video:** [The Problem with Time & Timezones](https://www.youtube.com/watch?v=-5wpm-gesOY) — Computerphile

> **Video:** [Day.js — The Lightweight Date Library](https://www.youtube.com/watch?v=NlMz2H_FgJc) — James Q Quick

---

## The Built-in Date Object

```javascript
const now = new Date();
console.log(now.toISOString());   // "2025-08-03T10:30:00.000Z"
console.log(now.getFullYear());   // 2025
console.log(now.getMonth());      // 7 (0-indexed! January = 0)
console.log(now.getTime());       // 1722680400000 (milliseconds since epoch)

// Parse a date
const date = new Date("2025-03-15T09:00:00Z");

// Danger: month is 0-indexed
new Date(2025, 2, 15);  // March 15 (2 = March!)
```

> **Note:** JavaScript's built-in `Date` is notoriously bad. Month is 0-indexed, there's no timezone support, formatting is inconsistent across browsers, and mutation is easy. Use a library.

---

## dayjs (Recommended Library)

```bash
npm install dayjs
```

```javascript
import dayjs from "dayjs";
import utc from "dayjs/plugin/utc";
import timezone from "dayjs/plugin/timezone";
import relativeTime from "dayjs/plugin/relativeTime";

dayjs.extend(utc);
dayjs.extend(timezone);
dayjs.extend(relativeTime);

// Current time
dayjs().format("YYYY-MM-DD HH:mm:ss");  // "2025-08-03 10:30:00"

// Parse
dayjs("2025-03-15");

// Format
dayjs().format("MMM D, YYYY");     // "Aug 3, 2025"
dayjs().format("h:mm A");          // "10:30 AM"

// Manipulate
dayjs().add(7, "day").format();
dayjs().subtract(1, "month").format();
dayjs().startOf("week").format();

// Compare
dayjs("2025-01-01").isBefore(dayjs());  // true
dayjs("2025-01-01").isAfter(dayjs());   // false
dayjs().diff(dayjs("2025-01-01"), "day"); // days between

// Relative time
dayjs("2025-08-01").fromNow();  // "2 days ago"
dayjs().add(3, "hour").fromNow(); // "in 3 hours"

// Timezones
dayjs().tz("America/New_York").format("HH:mm z");
dayjs().tz("Asia/Tokyo").format("HH:mm z");
```

---

## ISO 8601 (The Standard)

Always store and transmit dates in ISO 8601 format:

```
2025-08-03T10:30:00.000Z

YYYY-MM-DDTHH:mm:ss.sssZ
│    │  │  │  │  │   │ └── Z = UTC (Zulu time)
│    │  │  │  │  │   └──── Milliseconds
│    │  │  │  │  └──────── Seconds
│    │  │  │  └─────────── Minutes
│    │  │  └────────────── Hours
│    │  └───────────────── Day
│    └──────────────────── Month
└───────────────────────── Year
```

**Rules:**
- Store in UTC (Z suffix) in databases and APIs
- Convert to local timezone only in the UI
- Use `toISOString()` when sending to APIs

---

## Common Patterns

```javascript
// Database: store as ISO string
const createdAt = new Date().toISOString();

// API response: send ISO, let frontend format
res.json({ createdAt: post.createdAt }); // "2025-08-03T10:30:00.000Z"

// Frontend: format for display
dayjs(post.createdAt).format("MMM D, YYYY"); // "Aug 3, 2025"
dayjs(post.createdAt).fromNow();             // "2 hours ago"

// Comparison
const isExpired = dayjs(token.expiresAt).isBefore(dayjs());
const isRecent = dayjs().diff(dayjs(post.createdAt), "hour") < 24;
```

---

## Summary

- Use `dayjs` (lightweight) or `date-fns` (tree-shakeable) — not raw `Date`
- Store/transmit in ISO 8601 UTC (`"2025-08-03T10:30:00.000Z"`)
- Convert to local timezone only in the UI layer
- Use `.fromNow()` for relative times ("2 hours ago")
- Month is 0-indexed in native `Date` — another reason to use a library

---

**Next:** [13.10 Debugging Techniques →](13-10-Debugging-Techniques)
