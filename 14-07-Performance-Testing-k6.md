# 14.7 Performance Testing with k6

## What is Performance Testing?

Performance testing verifies your application handles expected (and unexpected) traffic without degrading. It answers: "Will this crash when 1000 users hit it at once?"

> **Video:** [k6 Load Testing Tutorial](https://www.youtube.com/watch?v=ukoA01WpOrs) — k6 Official

> **Video:** [Performance Testing for Beginners](https://www.youtube.com/watch?v=MTypVEFmTYg) — TechWorld with Nana

---

## What is k6?

**k6** is a modern, open-source load testing tool by Grafana Labs. Tests are written in JavaScript. It's the industry replacement for JMeter (which is clunky and Java-based).

---

## Install k6

```bash
# macOS
brew install k6

# Windows (via Chocolatey)
choco install k6

# Or download from https://k6.io/docs/get-started/installation/
```

Verify: `k6 version`

---

## Your First Load Test

**tests/performance/load-test.js:**

```javascript
import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
  vus: 10,           // 10 virtual users
  duration: "30s",   // Run for 30 seconds
};

export default function () {
  const response = http.get("https://reqres.in/api/users?page=1");

  check(response, {
    "status is 200": (r) => r.status === 200,
    "response time < 500ms": (r) => r.timings.duration < 500,
    "has users data": (r) => JSON.parse(r.body).data.length > 0,
  });

  sleep(1); // Wait 1 second between requests (simulates real user)
}
```

Run:
```bash
k6 run tests/performance/load-test.js
```

---

## Types of Performance Tests

### Load Test (normal traffic)

```javascript
export const options = {
  stages: [
    { duration: "1m", target: 50 },   // Ramp up to 50 users
    { duration: "3m", target: 50 },   // Hold at 50 users
    { duration: "1m", target: 0 },    // Ramp down to 0
  ],
};
```

### Stress Test (find the breaking point)

```javascript
export const options = {
  stages: [
    { duration: "2m", target: 100 },
    { duration: "2m", target: 200 },
    { duration: "2m", target: 400 },  // Keep increasing
    { duration: "2m", target: 0 },
  ],
};
```

### Spike Test (sudden burst)

```javascript
export const options = {
  stages: [
    { duration: "10s", target: 0 },
    { duration: "10s", target: 500 }, // Sudden spike!
    { duration: "30s", target: 500 },
    { duration: "10s", target: 0 },
  ],
};
```

---

## Thresholds (Pass/Fail Criteria)

```javascript
export const options = {
  vus: 50,
  duration: "2m",
  thresholds: {
    http_req_duration: ["p(95)<500"],     // 95% of requests under 500ms
    http_req_failed: ["rate<0.01"],       // Less than 1% failures
    http_reqs: ["rate>100"],             // At least 100 requests/sec
  },
};
```

If thresholds are breached, k6 exits with code 99 (fails CI).

---

## Testing API Endpoints

```javascript
import http from "k6/http";
import { check, group } from "k6";

const BASE_URL = "https://reqres.in/api";

export default function () {
  group("List Users", () => {
    const res = http.get(`${BASE_URL}/users?page=1`);
    check(res, { "list 200": (r) => r.status === 200 });
  });

  group("Create User", () => {
    const payload = JSON.stringify({ name: "LoadTest User", job: "Tester" });
    const params = { headers: { "Content-Type": "application/json" } };
    const res = http.post(`${BASE_URL}/users`, payload, params);
    check(res, { "create 201": (r) => r.status === 201 });
  });

  group("Get Single User", () => {
    const res = http.get(`${BASE_URL}/users/2`);
    check(res, {
      "get 200": (r) => r.status === 200,
      "has name": (r) => JSON.parse(r.body).data.first_name !== "",
    });
  });
}
```

---

## CI Integration

```yaml
- name: Run performance tests
  run: k6 run tests/performance/load-test.js

# Or with Docker (no install needed)
- name: Run k6
  uses: grafana/k6-action@v0.3.1
  with:
    filename: tests/performance/load-test.js
```

---

## Reading Results

k6 outputs:
```
  scenarios: (100.00%) 1 scenario, 50 max VUs, 2m30s max duration
  http_req_duration...: avg=145ms  min=89ms  med=132ms  max=892ms  p(90)=210ms  p(95)=345ms
  http_req_failed.....: 0.12%  ✓ 5820  ✗ 7
  http_reqs...........: 5827   48.5/s
  iteration_duration..: avg=1.15s
  vus.................: 50     min=50  max=50
```

Key metrics: **p(95)** (95th percentile), **failure rate**, **requests/second**.

---

## Summary

- k6 is the modern replacement for JMeter (JavaScript-based, fast, CLI-native)
- Load test = normal traffic; Stress test = find breaking point; Spike = sudden burst
- Thresholds define pass/fail criteria for CI
- Use `check()` for request-level assertions
- `stages` control virtual user ramp-up patterns
- Integrate in CI to catch performance regressions

---

**Next:** [15.8 Test Data Management →](14-08-Test-Data-Management)
