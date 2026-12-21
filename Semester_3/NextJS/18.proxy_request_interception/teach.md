# Module 18: Proxy & Request Interception — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + TypeScript
> **Exam Priority:** Critical (Covers **QB Q.96–Q.100**, **Sample Paper Q.1 #12 & Q.5(b)**, **MCQs #311–#328**)

---

## The Big Idea in 30 Seconds

Think of **`proxy.ts`** (called **`middleware.ts`** before Next.js 16!) as the **reception desk at the front door** of your Next.js app:
Every incoming request passes through `proxy.ts` **before** reaching your pages or Route Handlers!

```text
Browser Request → proxy.ts (Inspect cookies/URL/headers)
                      │
                      ├── NextResponse.next()      → Continue normally (can set custom headers!)
                      ├── NextResponse.redirect()  → Send browser to new URL (address bar CHANGES)
                      └── NextResponse.rewrite()   → Serve another route internally (address bar STAYS SAME!)
```

**Placement & Cardinal Rule:**
- Create **ONE** `proxy.ts` file per project in the **project root (or `src/`), right next to `app/`**!
- Export **`export function proxy(request: NextRequest)`** and **`export const config = { matcher: [...] }`**.

---

## 1. Redirect vs. Rewrite (Guaranteed 3-Mark Comparison!)

| Feature | `NextResponse.redirect(...)` | `NextResponse.rewrite(...)` |
| :--- | :--- | :--- |
| **What happens?** | Sends HTTP redirect instructing browser to visit new URL | Maps internally to a different destination route |
| **Browser Address Bar** | **Changes** to the new URL (e.g., `/login` or `/products`) | **Stays unchanged** (keeps `/catalog` or `/en/about`) |
| **Extra browser request?** | Yes (browser requests new URL) | No (Next.js renders destination directly) |
| **Common Use Case** | Redirecting guests to `/login`, `/old-products → /products` | **Localization, A/B testing**, clean URL aliasing |

```ts
// Redirect example:
return NextResponse.redirect(new URL("/login", request.url));

// Rewrite example:
return NextResponse.rewrite(new URL("/products", request.url));

// Continue + set custom response header:
const res = NextResponse.next();
res.headers.set("x-custom-header", "value");
return res;
```

---

## 2. `matcher` Config + Lightweight Auth Redirect (Sample Paper Q.1 #12 & Q.5(b)!)

Without `matcher`, `proxy.ts` runs on **every single route and static asset**! Use `matcher` to limit execution strictly to the paths that need it:

```ts
// src/proxy.ts (or root proxy.ts alongside app/)
import { NextRequest, NextResponse } from "next/server";

export function proxy(request: NextRequest) {
	const session = request.cookies.get("session"); // Read cookie in proxy!

	if (!session) {
		return NextResponse.redirect(new URL("/login", request.url));
	}

	return NextResponse.next();
}

export const config = {
	// Matches /dashboard, /dashboard/settings, /admin, /admin/orders, etc.
	matcher: ["/dashboard/:path*", "/admin/:path*"],
};
```

---

## 3. Proxy vs. Route Handler + Why Keep Proxy Lightweight!

| Aspect | `proxy.ts` | Route Handler (`route.ts`) |
| :--- | :--- | :--- |
| **When it runs** | **Before** request reaches page or Route Handler | At the destination endpoint to handle the request |
| **What it does** | Inspects headers/cookies/URL; continues, redirects, or rewrites | Executes API logic, talks to DB, returns JSON/Response |
| **Replaces APIs?** | **No** | Defines HTTP APIs (`GET`, `POST`, `PATCH`, `DELETE`) |

### Keep `proxy.ts` Lightweight!
Because `proxy.ts` runs before every matched request, slow operations inside it delay **every page load**:
- **DO in Proxy:** Lightweight cookie/header checks, redirects, rewrites, locale routing.
- **DO NOT do in Proxy:** Heavy database queries, payment processing, complex business workflows, or treating it as your *only* security boundary (always re-verify auth/authorization inside Server Actions and Route Handlers!).
- *(For fixed static redirects that don't depend on cookies/headers, configure `redirects` in `next.config.ts` instead of `proxy.ts`!)*

---

## Exam Trap Alerts!

- **Trap 1:** *"In Next.js 16, what is the file and exported function named?"* → File: **`proxy.ts`** | Function: **`proxy`** (formerly `middleware.ts` / `middleware` before Next.js 16!). (MCQs #311, #313, #322!)
- **Trap 2:** *"How many `proxy.ts` files can one Next.js project have?"* → **One!** Placed beside `app/` (root or `src/`). (MCQs #314, #323!)
- **Trap 3:** *"If `proxy.ts` protects `/dashboard/:path*`, are my Server Actions and APIs automatically secure?"* → **NO!** Cookie presence in `proxy.ts` is only an early routing check—every Server Action & Route Handler must still validate the session and role on the server! (MCQ #325!)
- **Trap 4:** *"How do you read a cookie inside `proxy.ts`?"* → **`request.cookies.get("session")`** (NOT `document.cookie` or `localStorage`). (MCQ #319!)

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q96. ⭐ What is the difference between a redirect and a rewrite in `proxy.ts`? Explain with an example of each. `[3]`

**Answer:**
1. **Redirect (`NextResponse.redirect()`):** Tells the browser to navigate to a new URL, so the **browser address bar changes** and the browser makes a new request to that URL.
   ```ts
   if (request.nextUrl.pathname === "/old-products") {
   	return NextResponse.redirect(new URL("/products", request.url)); // URL changes to /products
   }
   ```
2. **Rewrite (`NextResponse.rewrite()`):** Internally maps the request to another route while keeping the **original URL unchanged in the browser address bar** (great for localization or A/B testing).
   ```ts
   if (request.nextUrl.pathname === "/catalog") {
   	return NextResponse.rewrite(new URL("/products", request.url)); // Shows /products, URL stays /catalog
   }
   ```

---

### Q97. ⭐ Explain how `proxy.ts` can redirect users who are not logged in to the login page, with an example. Why should a proxy be kept lightweight? `[3]` *(Matches Sample Paper Q.5(b)!)*

**Answer:**
1. **Auth Redirect Example (`proxy.ts`):** Read the session cookie using `request.cookies.get("session")` and return `NextResponse.redirect(...)` if missing:
   ```ts
   import { NextRequest, NextResponse } from "next/server";

   export function proxy(request: NextRequest) {
   	const session = request.cookies.get("session");
   	if (request.nextUrl.pathname.startsWith("/dashboard") && !session) {
   		return NextResponse.redirect(new URL("/login", request.url));
   	}
   	return NextResponse.next();
   }
   ```
2. **Why Proxy Must Be Kept Lightweight:** `proxy.ts` runs **before every matched request**, so slow database lookups, heavy computation, or payment logic inside Proxy would delay every matching page load. Moreover, Proxy is only an early routing guard—sensitive Server Actions and Route Handlers must still verify auth/authorization independently.

---

### Q98. ⭐ What is the `matcher` config in `proxy.ts`? Explain with examples of paths to include and paths to exclude. `[3]`

**Answer:**
1. **Definition:** Exporting `config = { matcher: [...] }` from `proxy.ts` restricts Proxy so it executes **only** on matching URL patterns instead of running on every route and static asset.
2. **Examples (Including Paths & Syntax):**
   ```ts
   export const config = {
   	// Include /dashboard and all nested subpaths (/dashboard/settings), plus /admin/*
   	matcher: ["/dashboard/:path*", "/admin/:path*"],
   };
   ```
   - **Paths Included:** `/dashboard`, `/dashboard/settings`, `/admin/orders`.
   - **Paths Excluded (Not Listed, or Excluded via Negative Lookahead Regex):** Public routes like `/`, `/products`, `/login`, or static files like `/_next/static` and `/favicon.ico` (e.g., `matcher: ["/((?!_next/static|_next/image|favicon.ico|login).*)"]`) are skipped so Proxy adds zero overhead there.

---

### Q99. What is the difference between `proxy.ts` and a Route Handler? When should each one be used? `[3]`

**Answer:**
| Aspect | `proxy.ts` | Route Handler (`app/api/.../route.ts`) |
| :--- | :--- | :--- |
| **Execution Timing** | Runs **before** the request reaches a page or Route Handler | Runs **at** the endpoint to serve the request |
| **Main Responsibility** | Inspect URL/cookies/headers; continue (`next`), `redirect`, or `rewrite` | Execute API business logic, access DB, return JSON/HTTP status |
| **When to Use** | Early auth redirects, locale/A-B rewrites, adding headers across many routes | REST APIs (`GET`, `POST`, `PATCH`, `DELETE`), mobile backends, webhooks |

---

### Q100. What is `proxy.ts` in Next.js 16? Explain why it is used, the difference between a proxy and a Route Handler, redirect vs rewrite, and the `matcher` config, with examples. `[6]`

**Answer:**
**1. What Is `proxy.ts` in Next.js 16?**
In Next.js 16, `proxy.ts` (formerly `middleware.ts`) is a single project-level file placed alongside `app/` (at root or inside `src/`) exporting a `proxy(request)` function that intercepts incoming HTTP requests **before** they reach pages or Route Handlers.

**2. Why It Is Used:**
Applies lightweight request-level rules across many routes in one place—such as early login redirects, redirecting logged-in users away from `/login`, adding custom headers (`res.headers.set(...)`), or locale/A-B rewrites—without duplicating logic in every page.

**3. Proxy vs. Route Handler:**
- **Proxy** intercepts requests *before* routing to continue (`NextResponse.next()`), redirect, or rewrite, and must stay fast/lightweight (no DB queries or payment workflows).
- **Route Handlers** (`route.ts`) implement full HTTP API endpoints (`GET`, `POST`, `DELETE`) returning JSON/responses.

**4. Redirect vs. Rewrite + `matcher` Config Example:**
```ts
// src/proxy.ts
import { NextRequest, NextResponse } from "next/server";

export function proxy(request: NextRequest) {
	const { pathname } = request.nextUrl;
	const session = request.cookies.get("session");

	// REDIRECT: changes browser URL to /login if cookie missing
	if (pathname.startsWith("/dashboard") && !session) {
		return NextResponse.redirect(new URL("/login", request.url));
	}

	// REWRITE: serves /products internally while keeping browser URL as /catalog
	if (pathname === "/catalog") {
		return NextResponse.rewrite(new URL("/products", request.url));
	}

	return NextResponse.next();
}

// MATCHER: runs only on /dashboard/* and /catalog
export const config = {
	matcher: ["/dashboard/:path*", "/catalog"],
};
```
*(Remember: `proxy.ts` is an early routing guard, never a replacement for server-side auth/authorization in Server Actions and Route Handlers!)*

---

## Rapid-Fire MCQ Arena (Official Bank #311–#328 + Sample Paper)

311. In Next.js 16, file intercepting requests before reaching a route? → **(A)** `interceptor.ts` **(B)** `middleware.ts` **(C)** `guard.ts` **(D)** `proxy.ts`
312. *(Also Sample Paper Q.1 #12)* Config option limiting `proxy.ts` to specific paths? → **(A)** `matcher` **(B)** `routes` **(C)** `include` **(D)** `paths`
313. Name of function exported from `proxy.ts` in Next.js 16? → **(A)** `proxy` **(B)** `middleware` **(C)** `intercept` **(D)** `handler`
314. Where is `proxy.ts` placed? → **(A)** Every route **(B)** Project root (or `src/`), same level as `app/` **(C)** `app/api/` **(D)** `public/`
315. Function letting request continue without changes? → **(A)** `pass()` **(B)** `continue()` **(C)** `skip()` **(D)** `NextResponse.next()`
316. How to redirect user to `/login` from `proxy.ts`? → **(A)** `router.push` **(B)** `window.location` **(C)** `NextResponse.redirect(new URL("/login", request.url))` **(D)** `redirect`
317. What happens in a rewrite? → **(A)** Browser URL stays same but different content is shown **(B)** URL changes **(C)** Blocked **(D)** Cached forever
318. What happens in a redirect? → **(A)** Deleted **(B)** URL stays same **(C)** Server restarts **(D)** Browser sent to new URL & address bar changes
319. How is a cookie read inside `proxy.ts`? → **(A)** `localStorage` **(B)** `request.cookies.get("session")` **(C)** `document.cookie` **(D)** `await cookies()`
320. When does `proxy.ts` run? → **(A)** Browser only **(B)** Build time **(C)** Before a request reaches the matched route **(D)** After render
321. Why should `proxy.ts` be kept lightweight? → **(A)** Runs on every matched request, so slow code delays every page **(B)** No imports **(C)** Once **(D)** 10 lines
322. What was `proxy.ts` called before Next.js 16? → **(A)** `gateway.ts` **(B)** `middleware.ts` **(C)** `server.ts` **(D)** `intercept.ts`
323. How many `proxy.ts` files can a Next.js project have? → **(A)** Unlimited **(B)** One per route **(C)** One **(D)** One per layout
324. Common use case of `proxy.ts`? → **(A)** Images **(B)** DB **(C)** HTML **(D)** Redirecting unauthenticated users to login page
325. Why still check auth in Server Actions even if `proxy.ts` protects route? → **(A)** Browser **(B)** Never runs **(C)** No cookies **(D)** Proxy is only first check; every mutation must verify on server
326. Which paths does `"/dashboard/:path*"` match? → **(A)** Only `/dashboard` **(B)** `/dashboard` and all paths nested under it **(C)** All routes **(D)** `/dashboard/path`
327. Add custom header to response in `proxy.ts`? → **(A)** `const res = NextResponse.next(); res.headers.set("x-name", "value")` **(B)** `setHeader` **(C)** `request.headers = {}` **(D)** `document`
328. Common use of a rewrite in `proxy.ts`? → **(A)** Logout **(B)** DB table **(C)** Showing localized or A/B test version without changing URL **(D)** Images

<details>
<summary><strong>Check Answer Key (#311–#328)</strong></summary>

311. **(D)** &nbsp; 312. **(A)** &nbsp; 313. **(A)** &nbsp; 314. **(B)** &nbsp; 315. **(D)** &nbsp; 316. **(C)** &nbsp; 317. **(A)** &nbsp; 318. **(D)** &nbsp; 319. **(B)** &nbsp; 320. **(C)**
321. **(A)** &nbsp; 322. **(B)** &nbsp; 323. **(C)** &nbsp; 324. **(D)** &nbsp; 325. **(D)** &nbsp; 326. **(B)** &nbsp; 327. **(A)** &nbsp; 328. **(C)**

</details>

---

## 60-Second Memory Cheat Sheet

- **Next.js 16:** **`proxy.ts`** (formerly `middleware.ts`), ONE file next to `app/`, exports **`proxy`**.
- **`NextResponse.next()`** = continue | **`NextResponse.redirect()`** = URL changes | **`NextResponse.rewrite()`** = URL stays same!
- **`matcher: ["/dashboard/:path*"]`** targets `/dashboard` + all nested paths.
- Keep it **lightweight** (no DB calls) + **always** re-check auth inside Server Actions & Route Handlers!
