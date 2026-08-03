# 13.8 Web Security and Debugging

## The Production Reality

Your app works perfectly in development. You deploy it. Then: blocked scripts, failed requests, broken images, invisible cookies. This page covers the security mechanisms browsers enforce and how to debug them when they bite you.

> **Video:** [Web Security Headers Explained](https://www.youtube.com/watch?v=9Bj5aGo2n_A) — Hussein Nasser

> **Video:** [CORS in 100 Seconds](https://www.youtube.com/watch?v=4KHiSt0oLJ0) — Fireship

---

## Content Security Policy (CSP)

### What is CSP?

CSP is an HTTP header that tells the browser **which resources are allowed to load** on your page. It prevents XSS (Cross-Site Scripting) attacks by blocking unauthorized scripts.

### The Error You'll See

```
Refused to load the script 'https://cdn.analytics.com/tracker.js'
because it violates the following Content Security Policy directive:
"script-src 'self'"
```

### How It Works

The server sends a header:

```
Content-Security-Policy: default-src 'self'; script-src 'self' https://cdn.example.com; style-src 'self' 'unsafe-inline'; img-src *; font-src 'self' https://fonts.gstatic.com
```

This means:
- Scripts: only from your domain + `cdn.example.com`
- Styles: your domain + inline styles allowed
- Images: anywhere
- Fonts: your domain + Google Fonts

### Setting CSP in Express

```javascript
import helmet from "helmet";

app.use(
  helmet.contentSecurityPolicy({
    directives: {
      defaultSrc: ["'self'"],
      scriptSrc: ["'self'", "https://cdn.jsdelivr.net", "'unsafe-inline'"],
      styleSrc: ["'self'", "https://fonts.googleapis.com", "'unsafe-inline'"],
      fontSrc: ["'self'", "https://fonts.gstatic.com"],
      imgSrc: ["'self'", "data:", "https:"],
      connectSrc: ["'self'", "https://api.myapp.com"],
      frameSrc: ["'none'"],  // No iframes allowed
    },
  })
);
```

### Setting CSP in Next.js

**next.config.mjs:**

```javascript
const cspHeader = `
  default-src 'self';
  script-src 'self' 'unsafe-eval' 'unsafe-inline';
  style-src 'self' 'unsafe-inline';
  img-src 'self' blob: data: https:;
  font-src 'self' https://fonts.gstatic.com;
  connect-src 'self' https://api.myapp.com;
  frame-ancestors 'none';
`;

export default {
  async headers() {
    return [
      {
        source: "/(.*)",
        headers: [
          { key: "Content-Security-Policy", value: cspHeader.replace(/\n/g, " ") },
        ],
      },
    ];
  },
};
```

### Debugging CSP

1. Open DevTools → **Console** — CSP violations appear as errors
2. Look at **Network** tab → Response headers → find the `Content-Security-Policy` header
3. Use **Report-Only** mode to test without blocking:
   ```
   Content-Security-Policy-Report-Only: default-src 'self'; report-uri /csp-reports
   ```
4. Use https://csp-evaluator.withgoogle.com/ to validate your policy

### Common CSP Fixes

| Problem | Fix |
|---------|-----|
| Inline scripts blocked | Add `'unsafe-inline'` (less secure) or use nonce |
| Google Fonts blocked | Add `https://fonts.googleapis.com` to `style-src` and `https://fonts.gstatic.com` to `font-src` |
| API calls blocked | Add your API domain to `connect-src` |
| Images from CDN blocked | Add the CDN domain to `img-src` |
| eval() blocked | Add `'unsafe-eval'` (needed by some libraries in dev) |

> **Note:** `'unsafe-inline'` and `'unsafe-eval'` weaken CSP. In production, use **nonces** for inline scripts: `<script nonce="abc123">` with `script-src 'nonce-abc123'`.

---

## CORS (Cross-Origin Resource Sharing)

### The Error

```
Access to fetch at 'https://api.myapp.com/users' from origin
'http://localhost:5173' has been blocked by CORS policy:
No 'Access-Control-Allow-Origin' header is present.
```

### Why It Happens

Browsers block requests from one origin (domain:port) to a different origin unless the server explicitly allows it. This is a security feature.

```
http://localhost:5173 (frontend) → https://api.myapp.com (API)
  Different origin! Browser blocks unless API says it's OK.
```

### The Fix (Server-Side)

```javascript
import cors from "cors";

// Development: allow all
app.use(cors());

// Production: explicit allowlist
app.use(cors({
  origin: ["https://myapp.com", "https://www.myapp.com"],
  methods: ["GET", "POST", "PUT", "DELETE"],
  credentials: true,  // Allow cookies
  allowedHeaders: ["Content-Type", "Authorization"],
}));
```

### Debugging CORS

1. **Network tab** → click the failed request → **Headers** → look for `Access-Control-Allow-Origin`
2. If missing → your server isn't sending CORS headers
3. If `OPTIONS` request fails → preflight request blocked (server must handle OPTIONS)
4. If `credentials: true` but origin is `*` → won't work (must be explicit origin)

### Common Mistakes

| Mistake | Fix |
|---------|-----|
| `Access-Control-Allow-Origin: *` with cookies | Use explicit origin instead of `*` |
| Forgot to handle OPTIONS preflight | cors middleware handles this automatically |
| CORS header on wrong path | Ensure middleware runs before your routes |
| API gateway/proxy stripping headers | Configure proxy to forward CORS headers |

---

## Mixed Content

### The Error

```
Mixed Content: The page at 'https://myapp.com' was loaded over HTTPS,
but requested an insecure resource 'http://api.myapp.com/data'.
This request has been blocked.
```

### Why It Happens

Your site is HTTPS but loads a resource over HTTP. Browsers block this to prevent man-in-the-middle attacks.

### The Fix

- Change all `http://` URLs to `https://`
- Use protocol-relative URLs: `//api.myapp.com` (inherits page protocol)
- Set `upgrade-insecure-requests` in CSP:
  ```
  Content-Security-Policy: upgrade-insecure-requests
  ```
- Check for hardcoded `http://` in environment variables, database records, or CMS content

---

## Cookie Issues

### Common Cookie Problems

**1. Cookie not being set:**
```javascript
// Server
res.cookie("token", jwt, {
  httpOnly: true,     // Not accessible from JavaScript (XSS protection)
  secure: true,       // Only sent over HTTPS (won't work on http://localhost!)
  sameSite: "lax",    // Controls cross-site sending
  maxAge: 7 * 24 * 60 * 60 * 1000, // 7 days
  domain: ".myapp.com",  // Available on all subdomains
});
```

**2. Cookie not sent with requests:**

| Problem | Cause | Fix |
|---------|-------|-----|
| Cookie missing in request | `credentials` not set | Add `credentials: "include"` to fetch |
| Cookie blocked cross-domain | `SameSite=Strict` | Use `SameSite=Lax` or `None` |
| `SameSite=None` without `Secure` | Browser rejects it | Must be HTTPS with `Secure=true` |
| Different domains | `domain` mismatch | Set `domain: ".myapp.com"` for subdomains |

**3. Debugging cookies:**
- DevTools → **Application** tab → **Cookies** → see all cookies and their attributes
- **Network** tab → click request → **Cookies** subtab → shows sent vs received

### Development vs Production

```javascript
const cookieOptions = {
  httpOnly: true,
  secure: process.env.NODE_ENV === "production",  // false in dev (http://localhost)
  sameSite: process.env.NODE_ENV === "production" ? "strict" : "lax",
};
```

---

## Caching Bugs

### Symptoms

- You deploy new code but users see the old version
- CSS changes don't appear
- API returns stale data
- "It works on my machine after hard refresh"

### Cache Layers

```
Browser Cache → CDN Cache (CloudFront) → Server Response
```

### Debugging

1. **Hard refresh:** `Cmd+Shift+R` (Mac) or `Ctrl+Shift+R` (Windows)
2. **Disable cache:** DevTools → Network tab → check "Disable cache"
3. **Check response headers:**
   ```
   Cache-Control: public, max-age=3600    ← cached for 1 hour
   Cache-Control: no-cache                ← revalidate every time
   Cache-Control: no-store                ← never cache
   ```

### Fixing

```javascript
// Static assets: cache forever (filename has hash)
// main.abc123.js → Cache-Control: public, max-age=31536000

// API responses: short cache or no-cache
res.set("Cache-Control", "no-cache, no-store, must-revalidate");

// CloudFront: invalidate after deploy
aws cloudfront create-invalidation --distribution-id E123 --paths "/*"
```

### Service Worker Issues

If you've ever registered a Service Worker (PWA), it intercepts requests:

```javascript
// Nuclear option: unregister all Service Workers
navigator.serviceWorker.getRegistrations().then(registrations => {
  registrations.forEach(r => r.unregister());
});
```

---

## SSL/TLS Issues

### Common Errors

| Error | Cause | Fix |
|-------|-------|-----|
| `ERR_CERT_AUTHORITY_INVALID` | Self-signed cert | Use mkcert for local HTTPS |
| `ERR_CERT_DATE_INVALID` | Certificate expired | Renew (ACM auto-renews) |
| `ERR_SSL_PROTOCOL_ERROR` | Wrong port or mixed config | Check nginx/server config |
| `UNABLE_TO_VERIFY_LEAF_SIGNATURE` | Missing intermediate cert | Include full certificate chain |

### Local HTTPS (for cookie/CSP testing)

```bash
# Install mkcert
brew install mkcert
mkcert -install
mkcert localhost 127.0.0.1

# Use in Express
import https from "https";
import fs from "fs";

https.createServer({
  key: fs.readFileSync("./localhost-key.pem"),
  cert: fs.readFileSync("./localhost.pem"),
}, app).listen(3000);
```

---

## DNS Issues

### Symptoms

- Site works for you but not for others
- "Site can't be reached" for some users
- New domain not resolving

### Debugging

```bash
# Check what DNS resolves to
dig myapp.com
nslookup myapp.com

# Check propagation globally
# Visit: https://www.whatsmydns.net/

# Flush local DNS cache
# macOS:
sudo dscacheutil -flushcache
# Windows:
ipconfig /flushdns
```

### Common Fixes

| Problem | Fix |
|---------|-----|
| DNS not propagated | Wait (up to 48 hours, usually 5-30 min) |
| Wrong record type | Use ALIAS/A for root domain, CNAME for subdomains |
| TTL too high | Lower TTL to 300 before making changes |
| Pointing to old IP | Update the A record |

---

## MIME Type Errors

### The Error

```
Refused to execute script from 'app.js' because its MIME type
('text/html') is not executable.
```

### Why It Happens

The server returns your JavaScript file with the wrong `Content-Type` header (usually because a 404 page is being served as HTML).

### Fixes

- Ensure your server serves `.js` files with `Content-Type: application/javascript`
- Check that file paths in `<script src="...">` are correct
- For SPAs: configure your server to serve `index.html` for all routes (not 404 pages)
- S3/CloudFront: verify object metadata has correct content types

---

## Debugging Checklist

When something breaks in production, check in this order:

1. **Console tab** — JavaScript errors, CSP violations
2. **Network tab** — failed requests (red), status codes, CORS headers
3. **Application tab** — cookies, localStorage, Service Workers
4. **Response headers** — CSP, CORS, Cache-Control, Content-Type
5. **Different browser/incognito** — rules out cache/extensions
6. **curl from terminal** — rules out browser-specific issues:
   ```bash
   curl -I https://myapp.com  # Check response headers
   curl -v https://api.myapp.com/health  # Verbose (shows SSL, headers)
   ```

---

## Summary

| Issue | Where to look | Quick fix |
|-------|--------------|-----------|
| **CSP** | Console errors + response headers | Add domain to the right directive |
| **CORS** | Network tab (blocked requests) | Add origin to cors config |
| **Mixed Content** | Console warnings | Change http:// to https:// |
| **Cookies** | Application tab → Cookies | Check Secure, SameSite, domain |
| **Caching** | Hard refresh first, then check headers | Set Cache-Control or invalidate CDN |
| **SSL** | Browser address bar (padlock) | Renew cert, check chain |
| **DNS** | whatsmydns.net | Wait, flush cache, check records |
| **MIME** | Console + Network (Content-Type) | Fix server config or file paths |

---

**Next:** [14.1 TypeScript Project Setup →](14-01-TypeScript-Project-Setup)
