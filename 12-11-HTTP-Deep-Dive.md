# 12.11 HTTP Deep Dive

## Beyond the Basics

Section 2.1 introduced HTTP. This page covers the details you need for building and debugging real APIs — headers, content negotiation, status codes, caching, and the request lifecycle.

> **Video:** [HTTP Headers Explained](https://www.youtube.com/watch?v=1v7RoeXoqOo) — Hussein Nasser

> **Video:** [HTTP Status Codes Explained](https://www.youtube.com/watch?v=wJa5CTIFj7U) — Web Dev Simplified

---

## The Full Request Lifecycle

```
1. DNS resolution (domain → IP)
2. TCP connection (3-way handshake)
3. TLS handshake (if HTTPS)
4. HTTP request sent
5. Server processes request
6. HTTP response returned
7. Browser renders response
```

---

## Request Headers (What You Send)

```
GET /api/posts?page=2 HTTP/1.1
Host: api.myapp.com
Authorization: Bearer eyJhbGci...
Content-Type: application/json
Accept: application/json
Accept-Language: en-US
User-Agent: Mozilla/5.0 ...
Cache-Control: no-cache
X-Request-ID: uuid-123
```

| Header | Purpose |
|--------|---------|
| `Authorization` | Auth token (Bearer, Basic) |
| `Content-Type` | Format of request body |
| `Accept` | Format you want in response |
| `User-Agent` | Client identification |
| `X-Request-ID` | Request tracing (debugging) |
| `If-None-Match` | ETag for caching |

---

## Response Headers (What You Get Back)

```
HTTP/1.1 200 OK
Content-Type: application/json; charset=utf-8
Cache-Control: public, max-age=3600
ETag: "abc123"
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 87
Set-Cookie: session=xyz; HttpOnly; Secure
Content-Security-Policy: default-src 'self'
```

| Header | Purpose |
|--------|---------|
| `Content-Type` | Format of response body |
| `Cache-Control` | How long to cache |
| `ETag` | Version identifier (caching) |
| `Set-Cookie` | Store cookie in browser |
| `X-RateLimit-*` | Rate limit info |
| `Content-Security-Policy` | Security rules |
| `Access-Control-Allow-Origin` | CORS |

---

## Status Codes (Complete Reference)

### 1xx — Informational
| Code | Meaning |
|------|---------|
| 100 | Continue |
| 101 | Switching Protocols (WebSocket) |

### 2xx — Success
| Code | Meaning | When to use |
|------|---------|------------|
| 200 | OK | GET success, PUT success |
| 201 | Created | POST created a resource |
| 204 | No Content | DELETE success (no body) |

### 3xx — Redirection
| Code | Meaning | When to use |
|------|---------|------------|
| 301 | Moved Permanently | URL changed forever (SEO) |
| 302 | Found (temporary redirect) | Temporary redirect |
| 304 | Not Modified | Cache is still valid (ETag match) |

### 4xx — Client Error
| Code | Meaning | When to use |
|------|---------|------------|
| 400 | Bad Request | Invalid input / validation failed |
| 401 | Unauthorized | Not authenticated (no token) |
| 403 | Forbidden | Authenticated but no permission |
| 404 | Not Found | Resource doesn't exist |
| 405 | Method Not Allowed | Wrong HTTP method |
| 409 | Conflict | Duplicate (email exists) |
| 422 | Unprocessable Entity | Valid format but wrong semantics |
| 429 | Too Many Requests | Rate limited |

### 5xx — Server Error
| Code | Meaning | When to use |
|------|---------|------------|
| 500 | Internal Server Error | Bug in your code |
| 502 | Bad Gateway | Upstream server failed |
| 503 | Service Unavailable | Server overloaded / maintenance |
| 504 | Gateway Timeout | Upstream too slow |

---

## Content Negotiation

Client and server agree on format:

```javascript
// Client says "I want JSON"
fetch("/api/posts", {
  headers: { Accept: "application/json" }
});

// Client says "I'm sending JSON"
fetch("/api/posts", {
  headers: { "Content-Type": "application/json" },
  body: JSON.stringify(data),
});

// Server responds based on Accept header
app.get("/api/posts", (req, res) => {
  if (req.accepts("json")) {
    res.json(posts);
  } else if (req.accepts("xml")) {
    res.type("xml").send(toXML(posts));
  }
});
```

---

## Caching Headers

```
Cache-Control: public, max-age=3600        → Cache for 1 hour (shared caches OK)
Cache-Control: private, max-age=60         → Cache for 60s (browser only)
Cache-Control: no-cache                    → Always revalidate with server
Cache-Control: no-store                    → Never cache (sensitive data)
```

### ETag Flow

```
1. Client: GET /api/posts
2. Server: 200 OK, ETag: "v1"
3. Client: GET /api/posts, If-None-Match: "v1"
4. Server: 304 Not Modified (no body — save bandwidth)
   OR
4. Server: 200 OK, ETag: "v2" (data changed)
```

---

## Debugging with curl

```bash
# See full request/response headers
curl -v https://api.myapp.com/posts

# Send with auth header
curl -H "Authorization: Bearer token123" https://api.myapp.com/profile

# POST with JSON body
curl -X POST https://api.myapp.com/posts \
  -H "Content-Type: application/json" \
  -d '{"title":"Hello","content":"World"}'

# Only show response headers
curl -I https://api.myapp.com/posts

# Follow redirects
curl -L https://short.url/abc
```

---

## Summary

- HTTP is a request/response protocol with headers controlling behavior
- Status codes communicate what happened (learn the common ones)
- `Cache-Control` + `ETag` reduce bandwidth and improve performance
- `Content-Type` and `Accept` negotiate data format
- Use `curl -v` for debugging API issues from the terminal
- Custom headers (`X-Request-ID`) enable distributed tracing

---

**Next:** [13.12 Shell Scripting Basics →](12-12-Shell-Scripting-Basics)
