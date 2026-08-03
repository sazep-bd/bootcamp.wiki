# 2.1 How the Web Works

## The Big Picture

When you type a URL into your browser and press Enter, a lot happens behind the scenes. Understanding this process helps you build better websites.

> **Video:** [How the Internet Works in 5 Minutes](https://www.youtube.com/watch?v=7_LPdttKXPc) — Aaron

> **Video:** [HTTP Crash Course & Exploration](https://www.youtube.com/watch?v=iYM2zFP3Zn0) — Traversy Media

---

## The Client-Server Model

The web works on a simple conversation between two computers:

```
┌──────────┐         Request          ┌──────────┐
│          │  ───────────────────────► │          │
│  Client  │                           │  Server  │
│ (Browser)│  ◄─────────────────────── │          │
│          │         Response          │          │
└──────────┘                           └──────────┘
```

- **Client** — Your browser (Chrome, Firefox, Safari). It asks for things.
- **Server** — A computer somewhere in the world that stores websites. It responds.

**Analogy:** Think of a restaurant. You (client) order food from the menu. The kitchen (server) prepares it and sends it to your table.

---

## What Happens When You Visit a Website

Let's say you type `https://www.example.com` in your browser:

### Step 1: DNS Lookup

Your browser doesn't know where `example.com` lives. It asks a DNS (Domain Name System) server to translate the domain name into an IP address (like a phone number for computers).

```
example.com  →  DNS  →  93.184.216.34
```

### Step 2: TCP Connection

Your browser connects to the server at that IP address using TCP (a reliable communication protocol).

### Step 3: HTTP Request

Your browser sends an HTTP request:

```
GET / HTTP/1.1
Host: www.example.com
```

This says: "Give me the homepage of example.com"

### Step 4: Server Responds

The server sends back an HTTP response:

```
HTTP/1.1 200 OK
Content-Type: text/html

<!DOCTYPE html>
<html>
  <head><title>Example</title></head>
  <body><h1>Hello World</h1></body>
</html>
```

### Step 5: Browser Renders the Page

The browser reads the HTML, applies CSS (styling), runs JavaScript (interactivity), and displays the page.

---

## HTTP Basics

**HTTP** (HyperText Transfer Protocol) is the language browsers and servers use to communicate.

### HTTP Methods

| Method | Purpose | Example |
|--------|---------|---------|
| GET | Retrieve data | Load a webpage |
| POST | Send data | Submit a form |
| PUT | Update data | Edit a profile |
| DELETE | Remove data | Delete an account |

### HTTP Status Codes

Servers respond with a number indicating what happened:

| Code | Meaning | When you see it |
|------|---------|-----------------|
| 200 | OK | Everything worked |
| 301 | Moved Permanently | Page moved to new URL |
| 404 | Not Found | Page doesn't exist |
| 500 | Server Error | Something broke on the server |

---

## The Three Languages of the Web

Every webpage is made of three things:

| Language | Role | Analogy |
|----------|------|---------|
| **HTML** | Structure and content | The skeleton/bones |
| **CSS** | Style and appearance | The skin and clothes |
| **JavaScript** | Behavior and interactivity | The muscles and brain |

```
┌─────────────────────────────────────┐
│           Web Page                    │
│                                      │
│  ┌─────────┐  ┌─────┐  ┌────────┐  │
│  │  HTML   │  │ CSS │  │   JS   │  │
│  │Structure│  │Style│  │Behavior│  │
│  └─────────┘  └─────┘  └────────┘  │
└─────────────────────────────────────┘
```

In this section, we focus on **HTML** and **CSS**. JavaScript comes in Section 3.

---

## URLs Explained

A URL (Uniform Resource Locator) has parts:

```
https://www.example.com:443/blog/post?id=42#comments
└─┬──┘ └──────┬──────┘└┬┘ └───┬───┘ └─┬──┘ └──┬───┘
protocol    domain    port   path    query  fragment
```

| Part | Purpose |
|------|---------|
| Protocol | `https` (secure) or `http` |
| Domain | The website name |
| Port | Usually hidden (443 for HTTPS, 80 for HTTP) |
| Path | Which page you want |
| Query | Extra data (filters, IDs) |
| Fragment | Section on the page to jump to |

---

## Developer Tools

Every modern browser has built-in developer tools. This is your window into how websites work.

**Open DevTools:**
- Chrome/Edge: `F12` or `Ctrl + Shift + I` (Windows) / `Cmd + Option + I` (Mac)
- Firefox: `F12`
- Safari: Enable in Preferences → Advanced → "Show Develop menu", then `Cmd + Option + I`

### Key Tabs

| Tab | What it shows |
|-----|---------------|
| Elements | The HTML structure and CSS styles |
| Console | JavaScript output and errors |
| Network | All requests the page makes |
| Sources | The actual code files |

### Try It Now

1. Open any website (like https://example.com)
2. Open DevTools (`F12`)
3. Click the "Elements" tab
4. Hover over HTML elements — they'll highlight on the page
5. Click the "Network" tab and refresh the page — watch all the requests

---

## Static vs Dynamic Websites

**Static website** — The HTML files are pre-built. The server just sends them as-is.
- Example: A personal blog built with plain HTML files
- Fast, simple, cheap to host

**Dynamic website** — The server builds the HTML on demand, often pulling data from a database.
- Example: Facebook, Amazon, Twitter
- More complex, requires backend programming

We'll start with static (HTML/CSS) and progress to dynamic later.

---

## Practice

1. Open DevTools on any website
2. Go to the Network tab
3. Refresh the page
4. Look at the first request — notice the status code (200), method (GET), and type (document)
5. Click on it to see the full request and response

---

## Summary

- The web is a conversation between clients (browsers) and servers
- Browsers send HTTP requests, servers send responses
- HTML = structure, CSS = style, JavaScript = behavior
- URLs tell the browser where to find things
- DevTools let you inspect and understand any website

---

**Next:** [2.2 HTML Basics →](02-02-HTML-Basics)
