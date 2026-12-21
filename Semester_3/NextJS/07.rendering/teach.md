# Module 07: Rendering in Next.js — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + React 19 + TypeScript
> **Exam Priority:** Critical (Covers **QB Q.36–Q.44**, **Sample Paper Q.3(c)**, **MCQs #113–#134**)

---

## The Big Idea in 30 Seconds

Think of rendering like **how a restaurant serves food**:
- **SSG (Static Site Generation — Pre-cooked buffet):** Cooked once at **build time**, served instantly to 10,000 customers at lightning speed (`/about`, `/pricing`).
- **ISR (Incremental Static Regeneration — Smart buffet refreshed on timer):** Served from the pre-cooked tray, then quietly swapped for a fresh batch every `N` seconds or when an admin updates something (`/products`, `/blog`).
- **SSR / Dynamic Rendering (Made-to-order chef):** Cooked fresh on the server **for every single request** because it depends on who walked in (`/account`, `/orders`, `/dashboard`).
- **CSR (Client-Side Rendering — DIY meal kit):** Server sends basic ingredients + JS; **your browser** cooks and fetches the live UI (`/chat`, live interactive analytics).

```text
Rendering in Next.js
├── Static Rendering (built ahead of time & reused)
│   ├── SSG  → Build once, serve from CDN
│   └── ISR  → Build once + background revalidation (a form of Static Rendering!)
├── Dynamic Rendering (request-time on server)
│   └── SSR  → Fresh HTML generated per request
└── CSR (Client-Side Rendering)
    └── Browser JS fetches data & renders interactive UI
```

---

## 1. Static Rendering vs. Dynamic Rendering (How Next.js Decides!)

By default in App Router, Next.js chooses **Static Rendering** (`○` in `next build` output) unless you opt into **Dynamic Rendering** (`ƒ` in `next build` output).

### What Automatically Triggers Dynamic Rendering (`ƒ`)?
Next.js switches a route from Static to Dynamic the moment it uses **request-specific APIs or uncached fetches**:
1. **`cookies()`** or **`headers()`** (from `next/headers`)
2. **`searchParams`** prop on a page (`?category=phones`)
3. **`cache: "no-store"`** inside `fetch()`
4. **`connection()`**
5. **`export const dynamic = "force-dynamic";`** (explicit override)

*(Opposite override: `export const dynamic = "force-static";` forces static rendering.)*

### Pro Trick: Validate Rendering with `Date.now()`
Render `Date.now()` on a page, run `npm run build && npm run start`, and hit browser refresh:
- **`/demo/csr`:** Time updates in the browser after hydration (`useEffect`).
- **`/demo/ssr`:** Timestamp changes on **every refresh**.
- **`/demo/ssg`:** Timestamp stays **frozen** until the next `npm run build`.
- **`/demo/isr`:** Timestamp stays frozen until `revalidate` seconds pass (the *first* visitor after expiry still gets the stale page while a new one regenerates in the background!).

---

## 2. Pre-Rendering Dynamic Routes (`generateStaticParams`)

Wait—can `/products/[id]` still be statically generated (SSG) even though `[id]` is a dynamic URL segment? **YES!** Export `generateStaticParams()` to tell Next.js which IDs to pre-render at build time:

```tsx
// app/products/[id]/page.tsx
export async function generateStaticParams() {
	return [{ id: "1" }, { id: "2" }, { id: "3" }];
}

export const dynamicParams = false; // Optional: return 404 for any ID not listed above!

export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
	const { id } = await params;
	return <h1>Product {id}</h1>;
}
```

---

## 3. ISR Two Ways + On-Demand

```text
1. Route-level time ISR:   export const revalidate = 60;
2. Fetch-level time ISR:   fetch(url, { next: { revalidate: 60 } })
3. On-demand ISR:          revalidatePath("/products")  OR  revalidateTag("products", "max")
```

> **Wait—How does ISR work when the timer expires?**
> Suppose `revalidate = 60`. At second 65, Visitor A arrives. Next.js **immediately serves the old cached page** (fast!) while regenerating the fresh page **in the background**. Visitor B gets the brand-new page!

---

## 4. CSR vs. SSR vs. SSG vs. ISR — Master Comparison

| Strategy | Where It Renders | When HTML Is Built | SEO | Speed | Best Use Cases |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CSR** | Browser (JS) | After JS downloads in browser | **Weakest** | Depends on JS + API | Chat apps, live analytics, highly interactive browser tools |
| **SSR (Dynamic)** | Server | On **every request** | Strong | Server work per hit | `/dashboard`, `/orders`, `/account`, personalized feeds |
| **SSG (Static)** | Server / Build | **Once at build time** | Strong | **Fastest** (CDN) | `/about`, `/pricing`, `/docs`, static blog posts |
| **ISR** | Build + Server | Build + periodic/on-demand refresh | Strong | Fast (cached) | Product catalogs, news sites, blog listings |

---

## Exam Trap Alerts!

- **Trap 1:** *"Putting `'use client'` at the top of a file makes the whole page CSR."* → **FALSE!** Next.js still pre-renders Client Components into HTML on the server first and hydrates them in the browser!
- **Trap 2:** *"ISR gives real-time data on every request."* → **FALSE!** ISR serves cached pages between revalidations; for real-time per-request data, use **Dynamic Rendering (SSR)**.
- **Trap 3:** *"What happens with `export const dynamicParams = false` when someone visits an unlisted ID?"* → **Returns 404!** (MCQ #126!)
- **Trap 4:** *"In `next build` output, which symbol marks a dynamic route?"* → **`ƒ`** (whereas `○` marks static)! (MCQ #131!)
- **Trap 5:** *"Static rendering alone guarantees top Google rankings."* → **FALSE!** You also need Metadata, semantic HTML, internal links, JSON-LD, accessibility, and performance.

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q36. ⭐ What is the difference between static rendering and dynamic rendering? Give two examples of pages for each. `[3]`

**Answer:**
| Aspect | Static Rendering | Dynamic Rendering |
| :--- | :--- | :--- |
| **When HTML Is Generated** | Ahead of time (at build time or revalidation) | At **request time** on the server |
| **Reusability** | Same cached result reused across users | Generated fresh per individual request |
| **Triggers / APIs** | Default when no dynamic APIs or uncached fetches are used (includes SSG & ISR) | Triggered by `cookies()`, `headers()`, `searchParams`, `cache: "no-store"`, or `dynamic = "force-dynamic"` |
| **2 Page Examples** | `/about`, `/pricing` (or `/docs`, `/blog/my-first-post`) | `/account`, `/orders` (or `/profile`, `/dashboard`) |

---

### Q37. What is Incremental Static Regeneration (ISR)? Explain with an example of a blog page that updates every hour. `[3]`

**Answer:**
1. **Definition:** **ISR** is a form of static rendering that allows statically generated pages to update in the background after a configured time interval (or on demand) **without rebuilding the whole application**.
2. **How It Works:** After the `revalidate` window expires (e.g., `3600` seconds = 1 hour), the next visitor still gets the cached page instantly while Next.js regenerates the updated version in the background for subsequent visitors.
3. **Example (Hourly Blog Page):**
   ```tsx
   // app/blog/page.tsx
   export const revalidate = 3600; // Revalidate at most once every 3600 seconds (1 hour)

   export default async function BlogPage() {
   	const res = await fetch("https://api.example.com/posts", {
   		next: { revalidate: 3600 },
   	});
   	const posts = await res.json();
   	return <ul>{posts.map((p: { id: number; title: string }) => <li key={p.id}>{p.title}</li>)}</ul>;
   }
   ```

---

### Q38. Why are SSR and SSG better than CSR for SEO? Explain with examples. `[3]`

**Answer:**
1. **CSR Limitation:** In Client-Side Rendering, the server initially sends an almost empty HTML shell and relies on JavaScript to fetch data and build content in the browser, delaying what search crawlers see.
2. **Why SSG & SSR Win for SEO:** Both **SSG** and **SSR** generate complete HTML on the server/build **before** browser JavaScript executes, so search engine bots immediately read headings, descriptions, and product content in the first response.
3. **Examples:**
   - **SSG:** A public `/pricing` or `/blog/nextjs-guide` page is pre-built HTML, ready instantly for Google crawlers.
   - **SSR:** A `/products?category=phones` search-filtered page renders matching product HTML per request for indexing.

---

### Q39. What is Client-Side Rendering (CSR)? When should CSR be used in a Next.js application? Explain with an example. `[3]`

**Answer:**
1. **Definition:** **CSR** means key data fetching and UI rendering work happens in the browser after JavaScript loads (`useEffect`, client `fetch`, or client libraries like SWR/TanStack Query inside `"use client"` components). Note that `"use client"` alone does not make an entire route CSR—Next.js pre-renders Client Components and hydrates them.
2. **When to Use CSR:** Use CSR for highly interactive, browser-driven sections where SEO on initial HTML is not the main goal—such as **live chat**, **interactive analytics charts**, **admin panels**, or **search-as-you-type**.
3. **Example:**
   ```tsx
   "use client";
   import { useEffect, useState } from "react";

   export default function LiveClock() {
   	const [time, setTime] = useState<string>("Loading...");
   	useEffect(() => {
   		setTime(new Date().toLocaleTimeString());
   	}, []);
   	return <p>Browser time: {time}</p>;
   }
   ```

---

### Q40. What is `generateStaticParams`? Explain how it is used to pre-render dynamic routes, with an example. `[3]`

**Answer:**
1. **Definition:** `generateStaticParams()` is an async function exported from a dynamic route (like `app/products/[id]/page.tsx`) that returns an array of param objects so Next.js can **statically pre-render** those known dynamic URLs at build time.
2. **Flow:** `app/products/[id]/page.tsx` → `generateStaticParams()` returns `[{ id: "1" }, { id: "2" }]` → Next.js builds static HTML for `/products/1` and `/products/2`.
3. **Example:**
   ```tsx
   export async function generateStaticParams() {
   	const res = await fetch("https://fakestoreapi.com/products");
   	const products = await res.json();
   	return products.map((p: { id: number }) => ({ id: p.id.toString() }));
   }
   ```

---

### Q41. How can you check whether a page is rendered statically or dynamically? Explain with an example using `Date.now()`. `[3]`

**Answer:**
1. **Method:** Display `Date.now()` (or `new Date(Date.now()).toLocaleString()`) inside the page, run a production build (`npm run build && npm run start`), and refresh the browser multiple times (plus inspect the build output symbols: `○` = Static, `ƒ` = Dynamic).
2. **Observed Behavior:**
   - **Static (SSG):** The timestamp **stays identical** across refreshes until the next build.
   - **Dynamic (SSR):** The timestamp **changes on every refresh**.
   - **ISR:** Stays identical until the `revalidate` window passes.
3. **Example:**
   ```tsx
   export const dynamic = "force-dynamic"; // Remove to test Static

   export default function TimeCheckPage() {
   	return <p>Rendered at: {new Date(Date.now()).toLocaleString()}</p>;
   }
   ```

---

### Q42. ⭐ Explain the rendering methods in Next.js: CSR, SSR, SSG and ISR. For each method, explain how it works, give one example and one suitable use case. End with a comparison table. `[6]`

**Answer:**
**1. Overview:**
Rendering determines **where** and **when** HTML/UI is generated. Next.js supports four main strategies in the App Router so different routes can pick the best fit.

**2. The Four Strategies Explained:**
1. **CSR (Client-Side Rendering):** Browser loads JS, runs React (`useEffect`), fetches data, and updates UI.
   - *Example:* `"use client"` component fetching live notifications with `useEffect`.
   - *Use case:* Chat apps, live interactive analytics, drag-and-drop tools.
2. **SSR (Server-Side Rendering / Dynamic Rendering):** On every HTTP request, the Next.js server fetches fresh data and generates HTML before sending it to the browser for hydration.
   - *Example:* A page reading `cookies()` or using `fetch(url, { cache: "no-store" })`.
   - *Use case:* User dashboards (`/dashboard`), account/order pages (`/orders`).
3. **SSG (Static Site Generation / Static Rendering):** Pages are rendered **once at build time**, cached, and reused across all visitors (often served from a CDN).
   - *Example:* `app/about/page.tsx` with no dynamic APIs (or dynamic routes using `generateStaticParams()`).
   - *Use case:* `/about`, `/pricing`, documentation, static blog articles.
4. **ISR (Incremental Static Regeneration):** Extends static rendering by regenerating cached pages automatically after a `revalidate` interval (e.g., `export const revalidate = 60`) or on demand (`revalidatePath`).
   - *Example:* Product listing with `fetch(url, { next: { revalidate: 60 } })`.
   - *Use case:* E-commerce product catalogs, news sites, job boards.

**3. Comparison Table:**
| Strategy | Where | When | Speed | SEO | Suitable Use Case |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **CSR** | Browser | After JS loads | Depends on client fetch | Weakest | Live chat / interactive widget |
| **SSR** | Server | Every request | Moderate | Strong | Personalized `/dashboard` |
| **SSG** | Build | Ahead of time | Fastest (CDN) | Strong | `/about`, `/docs` |
| **ISR** | Build + Server | Build + periodic/on-demand | Fast (cached) | Strong | `/products` catalog |

---

### Q43. ⭐ What is the difference between static rendering and dynamic rendering in Next.js? Explain how Next.js decides whether a page is static or dynamic, how `generateStaticParams` pre-renders dynamic routes, and how ISR keeps static pages up to date, with examples. `[6]` *(Matches Sample Paper Q.3(c)!)*

**Answer:**
**1. Static vs. Dynamic Rendering:**
- **Static Rendering:** Renders routes **ahead of requests** (at build time or revalidation) and reuses cached output across visitors (includes SSG and ISR; marked `○` in `next build`).
- **Dynamic Rendering:** Renders routes **at request time** on the server for each visitor using request-specific data (closely related to SSR; marked `ƒ` in `next build`).

**2. How Next.js Decides (Static vs. Dynamic):**
Next.js statically renders a route **by default** unless it detects dynamic signals:
- Request-specific APIs: `cookies()`, `headers()`, `connection()`, or reading `searchParams`.
- Uncached fetch: `fetch(url, { cache: "no-store" })`.
- Explicit segment config: `export const dynamic = "force-dynamic"`.

**3. Pre-Rendering Dynamic Routes with `generateStaticParams`:**
Routes like `app/products/[id]/page.tsx` can still be statically built if known IDs are returned by `generateStaticParams()`:
```tsx
export async function generateStaticParams() {
	return [{ id: "1" }, { id: "2" }, { id: "3" }];
}
```
At build time, Next.js creates static HTML for `/products/1`, `/products/2`, and `/products/3` (setting `export const dynamicParams = false` returns 404 for unknown IDs).

**4. Keeping Static Pages Updated with ISR:**
- **Time-Based ISR:** Set `export const revalidate = 60;` or `fetch(url, { next: { revalidate: 60 } })`. After 60 seconds, the next visitor receives the cached page while Next.js regenerates a fresh page in the background.
- **On-Demand ISR:** Trigger instant refresh after an admin edit via `revalidatePath("/products")` or `revalidateTag("products", "max")`.

**5. Examples & Conclusion:**
Use Static/ISR for `/about`, `/blog`, and `/products`, and Dynamic Rendering for `/account`, `/orders`, and `/dashboard`.

---

### Q44. How do you choose the right rendering strategy for a page in Next.js? Explain the questions you should ask, and give an example page for SSG, ISR, SSR and CSR. `[6]`

**Answer:**
A single Next.js app can mix strategies per route by asking **4 decision questions**:
1. **Can the content be generated ahead of time and rarely changes?** → **YES → SSG** (e.g., `/about`, `/pricing`, `/docs`).
2. **Can it be generated ahead of time, but needs periodic or event-driven updates?** → **YES → ISR** (e.g., `/products` catalog, `/news`, `/blog` using `revalidate: 60`).
3. **Does the content depend on request-specific data (cookies, auth, headers, query params)?** → **YES → SSR / Dynamic** (e.g., `/account`, `/orders`, `/profile`).
4. **Is the section primarily a live, highly interactive browser experience?** → **YES → CSR** (e.g., `/chat`, live analytics dashboard, client-side filtering widget).

```text
Ahead of time? ─Yes─► Needs periodic refresh? ─No─► SSG (/about)
      │                                        └─Yes─► ISR (/products)
      └─No─► Request/user-specific? ─Yes─► SSR (/orders)
                                     └─No─► Interactive browser UI ─► CSR (/chat)
```

---

## Rapid-Fire MCQ Arena (Official Bank #113–#134)

113. Function to pre-render dynamic routes at build time? → **(A)** `generateMetadata` **(B)** `generateStaticParams` **(C)** `revalidatePath` **(D)** `getServerSideProps`
114. Rendering method building page in browser via JS? → **(A)** ISR **(B)** SSG **(C)** CSR **(D)** SSR
115. Rendering method regenerating static page in background after set time? → **(A)** ISR **(B)** SSR **(C)** CSR **(D)** SSG
116. In SSR, HTML is generated: → **(A)** Build time **(B)** Browser only **(C)** Cache clear **(D)** On the server for every request
117. In SSG, HTML is generated: → **(A)** Every request **(B)** After login **(C)** At build time **(D)** Browser
118. Best for a blog post that rarely changes? → **(A)** CSR **(B)** SSG **(C)** SSR **(D)** Every request
119. Best for user dashboard showing personal data per request? → **(A)** SSR **(B)** ISR **(C)** SSG **(D)** Build-time
120. Best for large product catalog whose prices change every few minutes? → **(A)** CSR **(B)** SSG **(C)** Build only **(D)** ISR
121. Which makes a route dynamically rendered? → **(A)** Calling `cookies()` **(B)** `next/image` **(C)** Importing component **(D)** Exporting `metadata`
122. What does `export const dynamic = "force-dynamic"` do? → **(A)** Build time only **(B)** Browser only **(C)** Disables route **(D)** Renders route on every request
123. What does `export const dynamic = "force-static"` do? → **(A)** Removes page **(B)** Forces static rendering **(C)** Client Component **(D)** Every request
124. What is static rendering? → **(A)** Every request **(B)** Never cached **(C)** Generated at build/revalidation and reused **(D)** Browser
125. What is dynamic rendering? → **(A)** `localStorage` **(B)** HTML generated on server for each request **(C)** Browser **(D)** Build time
126. With `export const dynamicParams = false`, an unlisted param: → **(A)** On-demand **(B)** Cached **(C)** Returns 404 **(D)** Redirects home
127. Weakest rendering method for SEO? → **(A)** CSR **(B)** SSR **(C)** ISR **(D)** SSG
128. Fastest response (served from CDN)? → **(A)** Dynamic **(B)** CSR **(C)** SSR **(D)** SSG
129. What does `generateStaticParams` return? → **(A)** HTML **(B)** String **(C)** Array of objects containing route params **(D)** `Response`
130. With ISR, what does first visitor after expiry see? → **(A)** Loading forever **(B)** Error **(C)** Blank **(D)** Old page while new one generates in background
131. Symbol marking a dynamically rendered route in `next build`? → **(A)** `●` **(B)** `ƒ` **(C)** `★` **(D)** `○`
132. Reading `searchParams` prop in a page makes it: → **(A)** Dynamically rendered **(B)** Static **(C)** ISR **(D)** CSR
133. Page with no dynamic APIs and no uncached data renders: → **(A)** Not rendered **(B)** Browser **(C)** Dynamically **(D)** Statically
134. Legacy Pages Router function for SSR? → **(A)** `generateStaticParams` **(B)** `getServerSideProps` **(C)** `generateMetadata` **(D)** `getStaticProps`

<details>
<summary><strong>Check Answer Key (#113–#134)</strong></summary>

113. **(B)** &nbsp; 114. **(C)** &nbsp; 115. **(A)** &nbsp; 116. **(D)** &nbsp; 117. **(C)** &nbsp; 118. **(B)** &nbsp; 119. **(A)** &nbsp; 120. **(D)** &nbsp; 121. **(A)** &nbsp; 122. **(D)** &nbsp; 123. **(B)**
124. **(C)** &nbsp; 125. **(B)** &nbsp; 126. **(C)** &nbsp; 127. **(A)** &nbsp; 128. **(D)** &nbsp; 129. **(C)** &nbsp; 130. **(D)** &nbsp; 131. **(B)** &nbsp; 132. **(A)** &nbsp; 133. **(D)** &nbsp; 134. **(B)**

</details>

---

## 60-Second Memory Cheat Sheet

- **Static = `○`** (SSG + ISR) | **Dynamic = `ƒ`** (SSR — triggered by `cookies()`, `headers()`, `searchParams`, `cache: "no-store"`, `force-dynamic`).
- **`generateStaticParams()`** returns `[{ id: "1" }, ...]` to pre-build dynamic segments.
- **ISR** = Static + `revalidate` (stale-while-revalidate: first expired visitor gets old page while fresh builds in background).
- **`"use client"` ≠ CSR** (Client Components still get initial server HTML + hydration!).
