# Module 13: Authentication & Authorization — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 + Auth.js (NextAuth) + Cookies / JWT
> **Exam Priority:** High (Covers **QB Q.75–Q.79**, **Sample Paper Q.4(a)**, **MCQs #223–#243**)

---

## The Big Idea in 30 Seconds

Think of entering an office building:
1. **Authentication = ID Badge Check at Lobby ("WHO are you?"):** Verifies identity (login with email/password or Google OAuth) → fails with **`401 Unauthorized`** if missing!
2. **Authorization = Keycard Floor Access ("WHAT are you allowed to do?"):** Checks role (`USER` vs `ADMIN`) and resource ownership (can you delete this product or view someone else's order?) → fails with **`403 Forbidden`** if denied!

```text
Request → Authentication (Who?) ─► Fail: 401
                 │ Pass
                 ▼
          Authorization (Allowed? Role + Ownership) ─► Fail: 403
                 │ Pass
                 ▼
          Service / Database Operation
```

---

## 1. Authentication Approaches: Session-Based vs. JWT

| Feature | Session-Based Auth | JWT-Based Auth (`jose` — Header.Payload.Signature) |
| :--- | :--- | :--- |
| **Where state lives** | Server/DB stores session record (hashed token + `expiresAt`) | Self-contained signed token carries claims (`userId`, `exp`) |
| **What browser stores** | Session ID inside an **`HttpOnly` cookie** | Signed JWT in an `HttpOnly` cookie (or `Authorization: Bearer <token>` for mobile/APIs) |
| **Revocation** | Easy—delete session from DB on logout | Harder—token remains valid until expiry unless extra blocklist exists |
| **DB check per request** | Looks up session in DB | Verifies cryptographic signature locally (`jwtVerify`) |

> **Critical Security Rule:** NEVER store browser auth tokens in **`localStorage`**! Any XSS script on the page can steal `localStorage`, whereas **`HttpOnly` cookies** cannot be read by client JavaScript!

---

## 2. Cookies & Secure Cookie Options (Sample Paper / QB Q.76 ⭐!)

A server sends a cookie with `Set-Cookie`; the browser attaches it automatically via the `Cookie` header. In Next.js 16 Server Actions or Route Handlers:

```ts
const cookieStore = await cookies(); // imported from "next/headers" (await in Next.js 15/16!)

cookieStore.set("session", sessionId, {
	httpOnly: true,                                // Blocks browser JS (document.cookie) from reading it (XSS defense)
	secure: process.env.NODE_ENV === "production", // Sent ONLY over HTTPS
	sameSite: "lax",                               // Protects against CSRF attacks on cross-site requests
	path: "/",                                     // Available across entire site
	maxAge: 60 * 60 * 24 * 7,                      // Lifetime in SECONDS (7 days!)
});
```

*(Note: Cookies can be **set or deleted** only in **Server Actions** or **Route Handlers**—not while rendering a Server Component!)*

---

## 3. Auth.js (formerly NextAuth.js)

**Auth.js** handles sign-in, sign-out, sessions, callbacks, and App Router integration using two main provider types:
1. **Credentials Provider:** Email + password login (your app **must** query DB and compare hashed password via `bcrypt`/`bcryptjs`—never store plain-text passwords!).
2. **OAuth Providers:** Sign in with **Google**, **GitHub**, Discord, etc. (external provider verifies identity; keep `AUTH_SECRET`, `AUTH_GOOGLE_ID`, `AUTH_GOOGLE_SECRET` strictly in server env vars!).

**Key Auth.js Files in App Router:**
- `auth.ts` → configures `authOptions` & exports `auth()` (`getServerSession`)
- `app/api/auth/[...nextauth]/route.ts` → exports `{ handler as GET, handler as POST }`
- Client components call `signIn()` / `signOut()` from `"next-auth/react"`.

---

## 4. Defense-in-Depth: Protect EVERY Layer!

Hiding an admin button or protecting `dashboard/layout.tsx` **does NOT protect your Route Handlers or Server Actions**! Every server entry point must verify identity & permissions independently:

```text
1. Proxy (proxy.ts)           → Early redirect for UX (NOT sufficient alone!)
2. Page / Layout (Server)     → const session = await auth(); if (!session?.user) redirect("/login");
3. Route Handler (route.ts)   → if (!session?.user) return 401; if (role !== "ADMIN") return 403;
4. Server Action ("use server") → Check session + RBAC + Resource Ownership (order.userId === session.user.id)!
```

---

## Exam Trap Alerts!

- **Trap 1:** *"Does hiding the Delete button for `USER` role prevent them from deleting a product?"* → **NO!** Always enforce RBAC (`403`) on the server (Route Handler / Server Action)! (MCQ #239!)
- **Trap 2:** *"In what unit is `maxAge` measured?"* → **Seconds** (NOT milliseconds!). (MCQ #229!)
- **Trap 3:** *"What are the 3 parts of a JWT?"* → **Header, Payload, and Signature**. (MCQ #232!)
- **Trap 4:** *"Can a Server Component set or modify cookies during render?"* → **NO!** Only **Server Actions** or **Route Handlers** can set/delete cookies (Server Components can only *read* `await cookies()`). (MCQ #243!)
- **Trap 5:** *"Never trust a `userId` or `role` sent from the client!"* → Always derive `userId` and `role` from the verified server session/JWT!

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q75. ⭐ What is the difference between authentication and authorization? Explain with examples, and explain why authorization must always be checked on the server. `[3]` *(Matches Sample Paper Q.4(a)!)*

**Answer:**
1. **Authentication ("Who is the user?"):** Verifies a user's identity via credentials (email/password), session cookie, JWT, or OAuth ("Sign in with Google"). Missing/invalid identity returns **`401 Unauthorized`**.
   - *Example:* Logging in with email and password so the server confirms you are user `u123`.
2. **Authorization ("What is the user allowed to do?"):** Checks permissions, roles (RBAC: `USER` vs. `ADMIN`), and **resource ownership** after authentication. Denied permission returns **`403 Forbidden`**.
   - *Example:* Checking whether logged-in user `u123` has `role === "ADMIN"` before deleting a product, or owns `order #42` before viewing it.
3. **Why Authorization Must Always Be Checked on the Server:** Hiding UI buttons or protecting layouts only affects the browser UI. Attackers can send direct requests to Route Handlers or Server Actions (or tamper with client state/roles), so every server endpoint must verify `session.user.role` and ownership from trusted server data.

---

### Q76. ⭐ What are cookies, and why are they used to store sessions? Explain the secure cookie options `httpOnly`, `secure`, `sameSite` and `maxAge`, with an example of a session cookie. `[3]`

**Answer:**
1. **What Cookies Are & Why Used for Sessions:** Cookies are small key-value data sent by the server (`Set-Cookie`) and automatically sent back by the browser on subsequent requests (`Cookie` header). Storing a **session ID** (never a password!) in a cookie identifies returning users seamlessly without `localStorage` XSS exposure.
2. **Secure Cookie Options:**
   - **`httpOnly: true`** — Prevents client-side JavaScript (`document.cookie`) from reading the cookie (protects against XSS).
   - **`secure: true`** (in production) — Ensures the cookie is sent only over encrypted **HTTPS** connections.
   - **`sameSite: "lax"`** (or `"strict"`) — Controls cross-site cookie sending to defend against **CSRF** attacks.
   - **`maxAge`** — Sets cookie expiration lifetime in **seconds** (e.g., `60 * 60 * 24 * 7` = 7 days).
3. **Example:**
   ```ts
   const cookieStore = await cookies();
   cookieStore.set("session", session.id, {
   	httpOnly: true,
   	secure: process.env.NODE_ENV === "production",
   	sameSite: "lax",
   	path: "/",
   	maxAge: 60 * 60 * 24 * 7,
   });
   ```

---

### Q77. What is Auth.js (NextAuth)? Explain its main features and the types of providers it supports. `[3]`

**Answer:**
1. **What It Is:** **Auth.js** (formerly **NextAuth.js**) is an authentication library for Next.js that manages complete login/session workflows without building everything manually.
2. **Main Features:** Built-in sign-in & sign-out (`signIn`, `signOut`), session management (JWT or DB sessions via `auth()`), authentication callbacks, App Router integration (`app/api/auth/[...nextauth]/route.ts`), and `proxy.ts` support (`getToken`).
3. **Supported Provider Types:**
   - **Credentials Provider:** Custom email & password authentication (your app verifies input & compares hashed passwords with `bcrypt`).
   - **OAuth Providers:** External identity providers such as **Google**, **GitHub**, and Discord.

---

### Q78. Explain the common authentication approaches used in web applications, such as session-based and token-based (JWT) authentication. `[3]`

**Answer:**
1. **Session-Based Authentication:** After login, the server creates and stores a session record in the database/store and sends only a random **session ID** inside an `HttpOnly` cookie. On later requests, the server looks up that session ID to identify the user and can revoke sessions centrally on logout.
2. **Token-Based (JWT) Authentication:** After login, the server signs a **JSON Web Token** (`Header.Payload.Signature`) with a server secret (`JWT_SECRET`). The client sends the token (via an `HttpOnly` cookie or `Authorization: Bearer <token>` header), and the server verifies its signature and expiry locally without hitting a session DB table—great for APIs and mobile apps.

---

### Q79. How can pages and Server Actions be protected so that only logged-in users can use them? Explain with examples. `[3]`

**Answer:**
Protect both **pages** and **Server Actions** independently on the server (using Auth.js `auth()` or a token/session helper):
1. **Protecting a Page (Server Component):** Redirect unauthenticated visitors to `/login`:
   ```tsx
   // app/dashboard/page.tsx
   import { auth } from "@/auth";
   import { redirect } from "next/navigation";

   export default async function DashboardPage() {
   	const session = await auth();
   	if (!session?.user) redirect("/login");
   	return <h1>Welcome, {session.user.name}</h1>;
   }
   ```
2. **Protecting a Server Action:** Check `auth()` (and role/ownership) before mutating data:
   ```ts
   // app/orders/actions.ts
   "use server";
   import { auth } from "@/auth";

   export async function createOrder() {
   	const session = await auth();
   	if (!session?.user) throw new Error("Unauthorized");
   	// Proceed safely for session.user...
   }
   ```

---

## Rapid-Fire MCQ Arena (Official Bank #223–#243)

223. Cookie option blocking browser JS from reading a cookie? → **(A)** `sameSite` **(B)** `maxAge` **(C)** `secure` **(D)** `httpOnly`
224. Cookie option ensuring cookie is sent only over HTTPS? → **(A)** `sameSite` **(B)** `secure` **(C)** `httpOnly` **(D)** `path`
225. Checking if logged-in user has admin role before deleting a product is: → **(A)** Authorization **(B)** Authentication **(C)** Caching **(D)** Validation
226. What is authentication? → **(A)** Validating forms **(B)** Verifying who the user is **(C)** Encrypting DB **(D)** Deciding permissions
227. What is authorization? → **(A)** Hashing password **(B)** Verifying identity **(C)** Deciding what a user is allowed to do **(D)** New account
228. `sameSite` cookie option mainly defends against: → **(A)** Image theft **(B)** Slow loads **(C)** SQL injection **(D)** CSRF attacks
229. In what unit is `maxAge` set? → **(A)** Seconds **(B)** Minutes **(C)** Milliseconds **(D)** Days
230. In Next.js 15+, how are cookies read in a Server Component? → **(A)** `useCookies` **(B)** `const cookieStore = await cookies()` from `next/headers` **(C)** `localStorage` **(D)** `document.cookie`
231. How should passwords be stored in database? → **(A)** Cookie **(B)** Base64 **(C)** Plain text **(D)** Hashed (e.g., bcrypt)
232. Three parts of a JWT? → **(A)** Req, res, status **(B)** Username, pass, email **(C)** Header, payload, signature **(D)** Key, value, expiry
233. What does JWT stand for? → **(A)** JSON Website Transfer **(B)** Java Web Tool **(C)** JavaScript Web Template **(D)** JSON Web Token
234. Auth.js was previously known as: → **(A)** Passport.js **(B)** NextAuth.js **(C)** Firebase Auth **(D)** Auth0
235. Auth.js provider for email & password login? → **(A)** Credentials **(B)** Google **(C)** Discord **(D)** GitHub
236. "Sign in with Google" is an example of: → **(A)** Credentials **(B)** Basic auth **(C)** OAuth **(D)** API key
237. Where must authorization checks always be done? → **(A)** `localStorage` **(B)** On the server **(C)** CSS **(D)** Browser
238. In session-based auth, what is usually stored in the cookie? → **(A)** A session ID **(B)** Full DB record **(C)** Password **(D)** Credit card
239. Hiding the "Delete" button from normal users in UI is: → **(A)** Required **(B)** Authentication **(C)** Not enough; server must also check user's role **(D)** Enough
240. What is RBAC? → **(A)** Google login **(B)** Password storage **(C)** Caching **(D)** Giving permissions based on user's role (e.g., admin/customer)
241. What happens to session cookie on logout? → **(A)** Deleted **(B)** Converted to JSON **(C)** Made public **(D)** Copied
242. Valid value of `sameSite` option? → **(A)** `"private"` **(B)** `"lax"` **(C)** `"secure"` **(D)** `"open"`
243. Where can cookies be set or changed in App Router? → **(A)** Server Component render **(B)** `generateMetadata` **(C)** Layout render **(D)** Server Actions or Route Handlers

<details>
<summary><strong>Check Answer Key (#223–#243)</strong></summary>

223. **(D)** &nbsp; 224. **(B)** &nbsp; 225. **(A)** &nbsp; 226. **(B)** &nbsp; 227. **(C)** &nbsp; 228. **(D)** &nbsp; 229. **(A)** &nbsp; 230. **(B)** &nbsp; 231. **(D)** &nbsp; 232. **(C)**
233. **(D)** &nbsp; 234. **(B)** &nbsp; 235. **(A)** &nbsp; 236. **(C)** &nbsp; 237. **(B)** &nbsp; 238. **(A)** &nbsp; 239. **(C)** &nbsp; 240. **(D)** &nbsp; 241. **(A)** &nbsp; 242. **(B)**
243. **(D)**

</details>

---

## 60-Second Memory Cheat Sheet

- **Authentication = Who (`401`)** | **Authorization = What allowed (`403` — RBAC + Ownership)** — ALWAYS enforce on the server!
- **Cookie flags:** `httpOnly` (no JS/XSS), `secure` (HTTPS only), `sameSite: "lax"` (CSRF guard), `maxAge` (in **seconds**).
- **Never store tokens in `localStorage`** in browsers; **never store plain-text passwords** (hash with `bcrypt`).
- **JWT = Header + Payload + Signature**. **Auth.js = Credentials + OAuth (`[...nextauth]/route.ts`)**.
