# Module 19: Logging & Monitoring in Next.js — Study & Production Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 + Sentry / Instrumentation + Core Web Vitals
> **Exam Scope Note:** *Marked **not in the theory exam** in `nextjs-syllabus-overview.md`—study this guide for capstone production readiness, health checks, and technical interviews!*

---

## The Big Idea in 30 Seconds

Testing on `localhost:3000` only proves your app works for **1 user (you)** on fast Wi-Fi. Once deployed to real users, how do you know when the database slows down at 2 AM or checkout fails for Safari users?

You need **4 Observability Signals** (like a hospital monitor for your app):

| Signal | Question It Answers | Next.js Example |
| :--- | :--- | :--- |
| **1. Logs** | *What happened?* | Structured JSON log (`event: "product.created"`) |
| **2. Error Monitoring** | *What crashed, where & for whom?* | **Sentry** + `instrumentation.ts` (`register` / `onRequestError`) |
| **3. Performance Metrics** | *How fast/slow is it?* | API latency, DB duration, **Core Web Vitals (LCP, INP, CLS)** |
| **4. Availability / Health** | *Is the app alive & ready?* | `GET /api/health` returning `{ status: "ok" }` |

---

## 1. Structured Logging & Log Levels

| Level | When to Use |
| :--- | :--- |
| **`debug`** | Detailed local troubleshooting info |
| **`info`** | Expected milestones (`product.created`, `order.paid`) |
| **`warn`** | Unusual event that didn't crash the request |
| **`error`** | Failures requiring investigation (DB error, external API timeout) |

```ts
// ✅ Good: Structured JSON log with correlation/request context
console.info({
	event: "product.created",
	productId: "prod_123",
	userId: "user_456",
	requestId: "req_9a8b7c",
	timestamp: new Date().toISOString(),
});

// ❌ NEVER log passwords, session tokens, cookies, API keys, or card numbers!
```

---

## 2. Error Handling vs. Error Monitoring (Interview Classic!)

- **Error Handling** = Protecting the **user experience** when something breaks (e.g., `error.tsx` with `reset()` button or returning HTTP `500` `{ error: "Something went wrong" }` without leaking stack traces).
- **Error Monitoring** = Capturing the **exception, stack trace, release version, browser/device, and breadcrumbs** in tools like **Sentry** so developers fix bugs even when users never report them!

> **Gotcha:** Showing a friendly `error.tsx` screen does **NOT** mean the error was monitored!

---

## 3. Next.js `instrumentation.ts` & Request Correlation IDs

Place `instrumentation.ts` at the root (or inside `src/`):
```ts
// instrumentation.ts
export async function register() {
	// Runs once when the Next.js server instance starts — initialize Sentry / monitoring SDKs here!
}
```
Next.js also exposes `onRequestError` for server request error capture. Attach a unique **Request / Correlation ID** to concurrent requests so you can trace every log line belonging to one failing user request!

---

## 4. Core Web Vitals & Health Checks

### Core Web Vitals (Measured at 75th Percentile)
| Metric | Measures | Good Target |
| :--- | :--- | :--- |
| **LCP** (Largest Contentful Paint) | Loading speed of main content | **≤ 2.5 seconds** |
| **INP** (Interaction to Next Paint) | Input/click responsiveness | **≤ 200 ms** |
| **CLS** (Cumulative Layout Shift) | Unexpected visual page jumping | **≤ 0.1** |

### Health Check Endpoint (`app/api/health/route.ts`)
```ts
export async function GET() {
	return Response.json({ status: "ok" });
}
```
- **Liveness:** Confirms the server process is running.
- **Readiness:** Verifies the app + required dependencies (like DB) are ready for traffic—keep health endpoints fast and inexpensive!

---

## 60-Second Interview Cheat Sheet

- **Structured logs** (`debug`, `info`, `warn`, `error`) + **request IDs**; **NEVER log secrets/tokens/passwords**.
- **`error.tsx`** = UI recovery; **Sentry** = production error monitoring.
- **`instrumentation.ts`** exports `register()` to boot monitoring SDKs at server start.
- **Core Web Vitals:** **LCP ≤ 2.5s** | **INP ≤ 200ms** | **CLS ≤ 0.1**.
- **Health endpoint (`/api/health`):** Uptime/liveness vs dependency readiness.
