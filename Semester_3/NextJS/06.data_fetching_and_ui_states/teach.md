# Module 06: Data Fetching & UI States — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + React 19 + TypeScript
> **Exam Priority:** Critical (Covers **QB Q.29–Q.35**, **Sample Paper Q.1 #6 & Q.3(a)**, **MCQs #94–#112**)

---

## The Big Idea in 30 Seconds

A real production app never just "gets data and renders." What happens while data is still traveling, when the API crashes, or when product `#9999` doesn't exist? Next.js turns all four states into **clean built-in files**:

```text
Request (/products/25)
  ├── Waiting for data?      → loading.tsx  (or <Suspense> for one slow widget!)
  ├── API/DB crashed?        → error.tsx    ("use client" + reset() retry button)
  ├── Resource missing?      → notFound()   → not-found.tsx (404 UI)
  └── Everything succeeded!  → page.tsx     (Final UI!)
```

---

## 1. Server-Side vs. Client-Side Fetching (Sample Paper Q.3(a)!)

| Feature | Server-Side Fetching (`async` Server Component) | Client-Side Fetching (`useEffect` / SWR in Client Component) |
| :--- | :--- | :--- |
| **Where it executes** | Server | Browser |
| **Initial page data?** | **PREFERRED!** (Faster first paint + SEO) | Slower (browser renders shell first, then fetches) |
| **Secrets & DB access** | **Safe** (API keys & DB stay on server) | **Unsafe** for private keys |
| **Route / Search params** | `await params` & `await searchParams` | `useParams()` & `useSearchParams()` |
| **When to use** | Initial page load, public SEO pages, DB queries | Live browser-driven interactions, user-triggered updates |

### Sequential Waterfall vs. Parallel Fetching (`Promise.all`)

```text
❌ Waterfall (Slow = Time1 + Time2):
const user = await fetchUser();      // waits 500ms
const orders = await fetchOrders();  // waits another 500ms → 1000ms total!

✅ Parallel (Fast = max(Time1, Time2)):
const [user, orders] = await Promise.all([fetchUser(), fetchOrders()]); // ~500ms total!
```

*(Only fetch sequentially when the second request needs a value returned by the first!)*

---

## 2. Loading States: `loading.tsx` vs. `<Suspense>` (Streaming)

| Tool | Scope | How It Works |
| :--- | :--- | :--- |
| **`loading.tsx`** | **Route-segment level** (applies to its segment + child segments unless overridden) | Next.js automatically wraps `page.tsx` inside a React **`<Suspense>`** boundary using `loading.tsx` as fallback. |
| **`<Suspense fallback={...}>`** | **Section / widget level** inside a page | **Streaming:** Fast page shell renders immediately while a slow async Server Component (e.g., `<Reviews />`) streams in when ready! |

```tsx
import { Suspense } from "react";

export default function ProductPage() {
	return (
		<div>
			<h1>Fast Product Details</h1>
			<Suspense fallback={<p>Loading reviews...</p>}>
				<Reviews /> {/* Slow async Server Component */}
			</Suspense>
		</div>
	);
}
```

> **Important Note:** Normal `fetch` inside `useEffect()` does **NOT** trigger `<Suspense>` fallback automatically (only `async` Server Components or Suspense-compatible APIs like React's `use()` suspend).

---

## 3. Error Handling (`error.tsx`) vs. Missing Resource (`not-found.tsx`)

| Scenario | File / API | Why? |
| :--- | :--- | :--- |
| **Something broke** (API failed, `!res.ok`, DB crash) | `throw new Error(...)` → **`error.tsx`** | Unexpected/system failure; user gets a recovery **`reset()`** button. |
| **Resource does not exist** (Product ID `#9999` not found) | `notFound()` → **`not-found.tsx`** | Valid request, missing record; renders a clean 404 UI. |
| **Root layout crashed** (`app/layout.tsx` threw error) | **`app/global-error.tsx`** | `error.tsx` cannot catch errors inside the root layout; `global-error.tsx` must define its own `<html>` and `<body>`! |

### Why MUST `error.tsx` be `"use client"`?
Because React Error Boundaries run in the browser and provide interactive recovery—receiving `{ error, reset }` and calling `reset()` from an `onClick` button to re-render the failed route segment!

```tsx
// app/products/error.tsx
"use client";

export default function ErrorPage({
	error,
	reset,
}: {
	error: Error & { digest?: string };
	reset: () => void;
}) {
	return (
		<div>
			<h2>Something went wrong: {error.message}</h2>
			<button onClick={() => reset()}>Try again</button>
		</div>
	);
}
```

---

## Exam Trap Alerts!

- **Trap 1:** *"Does `app/error.tsx` catch errors thrown in `app/layout.tsx`?"* → **NO!** You need **`app/global-error.tsx`** (MCQ #99!).
- **Trap 2:** *"Does `reset()` reload the entire browser page?"* → **NO!** `reset()` attempts to **re-render only the affected route segment** (MCQ #98!).
- **Trap 3:** *"Does `fetch()` automatically throw an error on HTTP 404 or 500?"* → **NO!** Always check **`response.ok`** (MCQ #112!): use `notFound()` if 404 / missing, or `throw new Error(...)` if `!response.ok`.
- **Trap 4:** *"In TypeScript client state, writing `useState([])` without a type."* → Causes **`never[]`** type errors; always write `useState<Product[]>([])`!

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q29. ⭐ Explain the special files `loading.tsx`, `error.tsx` and `not-found.tsx` with an example of each. When is each one shown to the user? `[3]`

**Answer:**
1. **`loading.tsx` (Route Loading State):** Shown automatically while a route segment (and its child segments without their own loader) is fetching data or preparing UI.
   ```tsx
   // app/products/loading.tsx
   export default function Loading() {
   	return <p>Loading products...</p>;
   }
   ```
2. **`error.tsx` (Route Error Boundary):** Must have `"use client"`. Shown when an unhandled error is thrown during rendering or data fetching in that route segment, offering a `reset()` retry button.
   ```tsx
   // app/products/error.tsx
   "use client";
   export default function Error({ reset }: { reset: () => void }) {
   	return <button onClick={() => reset()}>Try again</button>;
   }
   ```
3. **`not-found.tsx` (404 / Missing Resource UI):** Shown when a URL matches no route or when `notFound()` (from `next/navigation`) is called because a record does not exist.
   ```tsx
   // app/products/[id]/not-found.tsx
   export default function NotFound() {
   	return <h1>Product Not Found</h1>;
   }
   ```

---

### Q30. ⭐ What is the difference between server-side and client-side data fetching? Explain with an example of each, and state which one is preferred for loading the initial data of a page. `[3]` *(Matches Sample Paper Q.3(a)!)*

**Answer:**
1. **Server-Side Data Fetching:** Runs on the server inside an `async` Server Component using `await fetch(...)` or direct DB access before HTML is sent. Keeps API keys/secrets safe and improves SEO and first paint.
   ```tsx
   // Server Component (app/products/page.tsx)
   export default async function ProductsPage() {
   	const res = await fetch("https://fakestoreapi.com/products");
   	const products = await res.json();
   	return <div>{products.length} products loaded</div>;
   }
   ```
2. **Client-Side Data Fetching:** Runs in the browser inside a `"use client"` component using `useEffect` (or SWR/TanStack Query) after the component mounts. Useful for interactive, browser-driven updates.
   ```tsx
   "use client";
   import { useEffect, useState } from "react";
   export default function ClientProducts() {
   	const [items, setItems] = useState([]);
   	useEffect(() => {
   		fetch("https://fakestoreapi.com/products").then((r) => r.json()).then(setItems);
   	}, []);
   	return <p>{items.length} items</p>;
   }
   ```
3. **Which Is Preferred for Initial Page Data?** **Server-side data fetching in a Server Component** is preferred because it keeps secrets on the server, avoids browser loading waterfalls, and sends ready HTML for faster display and SEO.

---

### Q31. Why must `error.tsx` be a Client Component? What does the `reset()` function do? `[3]`

**Answer:**
1. **Why `"use client"` Is Required:** React Error Boundaries catch rendering/runtime errors on the client and provide interactive recovery UI (such as a "Try again" `<button onClick={() => reset()}>`). Because event handlers and client error boundaries require browser JavaScript, `error.tsx` must start with `"use client"`.
2. **What `reset()` Does:** Calling `reset()` inside `error.tsx` attempts to **re-render the affected route segment** (re-running data fetching/rendering for that segment) without reloading the entire browser window.

---

### Q32. What is `<Suspense>`? How is it used to show a loading UI for one slow section of a page? Explain with an example. `[3]`

**Answer:**
1. **Definition:** `<Suspense>` is a React component that renders a `fallback` UI while an `async` child component inside it is still loading, allowing Next.js to **stream** the fast parts of the page immediately and fill in the slow widget once ready.
2. **Example (Fast Product Header + Slow Reviews Section):**
   ```tsx
   import { Suspense } from "react";

   async function Reviews() {
   	const res = await fetch("https://example.com/api/reviews");
   	const reviews = await res.json();
   	return <div>{reviews.length} reviews</div>;
   }

   export default function ProductPage() {
   	return (
   		<div>
   			<h1>Product Details</h1>
   			<Suspense fallback={<p>Loading reviews...</p>}>
   				<Reviews />
   			</Suspense>
   		</div>
   	);
   }
   ```
   Here, `<h1>Product Details</h1>` displays immediately while `<Reviews />` shows `"Loading reviews..."` until its fetch finishes.

---

### Q33. What is the difference between `not-found.tsx` and `error.tsx`? When is each one shown to the user? `[3]`

**Answer:**
| Aspect | `error.tsx` | `not-found.tsx` |
| :--- | :--- | :--- |
| **Purpose** | Handles **unexpected failures** (something went wrong) | Handles **missing routes or non-existent resources** (404) |
| **Component Type** | Must be a **Client Component** (`"use client"`) | Server Component by default |
| **When Shown** | When an API fails, database crashes, or an Error is thrown | When no route matches OR `notFound()` is called |
| **Recovery / Action** | Provides `reset()` to retry rendering the segment | Displays a friendly 404 message / navigation back |

- **Rule of Thumb:** Something crashed? → `error.tsx`. Resource doesn't exist? → `notFound()` → `not-found.tsx`.

---

### Q34. Explain data fetching in Server Components with examples. Cover fetching data with `async`/`await`, fetching independent data in parallel, showing a loading UI with `loading.tsx` and `<Suspense>`, and handling errors and missing data. `[6]`

### Q35. ⭐ Explain UI states in Next.js with examples and a folder structure. Cover the loading state (`loading.tsx` and `<Suspense>`), the error state (`error.tsx` and `reset()`), and the not-found state (`not-found.tsx` and `notFound()`). `[6]`

*(Combine these cleanly for any 6-mark Data Fetching + UI States question!)*

**Answer:**
**1. Complete Folder Structure & Request Flow:**
```text
app/
└── products/
    ├── loading.tsx        ← Route-level loading fallback (wraps segment in Suspense)
    ├── error.tsx          ← Client Error Boundary ("use client", receives error + reset)
    ├── page.tsx           ← Server Component fetching products
    └── [id]/
        ├── page.tsx       ← Fetches single product + streams <Reviews />
        └── not-found.tsx  ← 404 UI triggered by notFound()
```
```text
Request → Server Component → Fetch Data
   ├── Pending?           → loading.tsx / <Suspense>
   ├── Failure / Error?   → error.tsx (with reset() retry)
   ├── Missing resource?  → notFound() → not-found.tsx
   └── Success?           → Render final UI
```

**2. Server Fetching (`async`/`await`) & Parallel Fetching (`Promise.all`):**
Server Components are preferred for initial data because secrets stay on the server and HTML arrives ready:
```tsx
// Sequential (slow waterfall): await A then await B
// Parallel (fast — waits only for slowest independent fetch):
const [productRes, relatedRes] = await Promise.all([
	fetch(`https://fakestoreapi.com/products/${id}`),
	fetch(`https://fakestoreapi.com/products`),
]);
```

**3. Loading States: `loading.tsx` vs. `<Suspense>` Streaming:**
- **`loading.tsx`** shows a fallback UI for the entire route segment (and child segments) while the page prepares:
  ```tsx
  export default function Loading() {
  	return <p>Loading products...</p>;
  }
  ```
- **`<Suspense>`** wraps only a slow independent widget (like `<Reviews />`) so fast product details render immediately and reviews stream in when ready.

**4. Error State (`error.tsx` + `reset()`):**
Check `response.ok` and throw on server failure. `error.tsx` must use `"use client"` so users can click **Try again** (`reset()`), which re-renders the segment. *(Note: Root layout errors require `app/global-error.tsx`.)*

**5. Missing Resource State (`notFound()` + `not-found.tsx`):**
When a requested record does not exist (e.g., `/products/9999`), call `notFound()` from `"next/navigation"` to render the nearest `not-found.tsx` instead of throwing a generic crash:
```tsx
import { notFound } from "next/navigation";

if (response.status === 404) notFound();
if (!response.ok) throw new Error("Failed to fetch product");
```

**6. Conclusion:**
Combining `async`/`await` + `Promise.all` on the server with `loading.tsx`, `<Suspense>`, `error.tsx`, and `notFound()` creates fast, resilient App Router experiences without manual boilerplate.

---

## Rapid-Fire MCQ Arena (Official Bank #94–#112 + Sample Paper)

94. *(Also Sample Paper Q.1 #6)* Special file showing fallback UI while a route segment loads? → **(A)** `fallback.tsx` **(B)** `suspense.tsx` **(C)** `loading.tsx` **(D)** `pending.tsx`
95. Function called in Server Component to show 404 page when data missing? → **(A)** `notFound()` **(B)** `throw404()` **(C)** `redirect()` **(D)** `error()`
96. `error.tsx` must be a: → **(A)** Server Component **(B)** Client Component **(C)** `async` component **(D)** Route Handler
97. Props received by `error.tsx`? → **(A)** `children` & `slot` **(B)** `params` & `searchParams` **(C)** `request` & `response` **(D)** `error` & `reset`
98. What does `reset()` in `error.tsx` do? → **(A)** Reloads window **(B)** Tries to render the route segment again **(C)** Logs out **(D)** Clears cache
99. File handling errors in the root layout? → **(A)** `error.tsx` **(B)** `root-error.tsx` **(C)** `global-error.tsx` **(D)** `not-found.tsx`
100. `loading.tsx` works by wrapping the page in a React: → **(A)** `<Suspense>` boundary **(B)** Fragment **(C)** Context **(D)** Error boundary
101. `<Suspense>` prop setting UI while loading? → **(A)** `loading` **(B)** `pending` **(C)** `placeholder` **(D)** `fallback`
102. How is data fetched in a Server Component? → **(A)** `componentDidMount` **(B)** `getInitialProps` **(C)** Making component `async` and using `await` **(D)** `useEffect`
103. Method running independent requests in parallel? → **(A)** `Promise.all()` **(B)** Sequential `await` **(C)** `useEffect()` **(D)** `setTimeout()`
104. What is a request waterfall? → **(A)** Always fail **(B)** Requests running one after another waiting on previous **(C)** Cached **(D)** Parallel
105. Client-side fetching usually uses: → **(A)** `generateMetadata` **(B)** `useEffect` or SWR in Client Component **(C)** `async` Server Component **(D)** `generateStaticParams`
106. Preferred approach for loading initial page data? → **(A)** Cookie **(B)** `useEffect` **(C)** `localStorage` **(D)** Fetching on the server in a Server Component
107. What is streaming? → **(A)** Sending parts of a page to browser as soon as ready **(B)** Compressing HTML **(C)** Waiting for all data **(D)** Video
108. When is `not-found.tsx` shown? → **(A)** Logout **(B)** Crash **(C)** When `notFound()` is called or URL matches no route **(D)** Loading
109. What is a skeleton UI? → **(A)** Placeholder layout shown while content loads **(B)** Final page **(C)** Error page **(D)** Admin layout
110. `app/dashboard/error.tsx` catches errors in: → **(A)** Root layout only **(B)** Dashboard segment and its child segments **(C)** API only **(D)** Whole app
111. **Not** a special file for UI states? → **(A)** `error.tsx` **(B)** `not-found.tsx` **(C)** `route.ts` **(D)** `loading.tsx`
112. Property checked after `fetch()` to confirm success? → **(A)** `res.done` **(B)** `res.loaded` **(C)** `res.valid` **(D)** `res.ok`

<details>
<summary><strong>Check Answer Key (#94–#112)</strong></summary>

94. **(C)** &nbsp; 95. **(A)** &nbsp; 96. **(B)** &nbsp; 97. **(D)** &nbsp; 98. **(B)** &nbsp; 99. **(C)** &nbsp; 100. **(A)** &nbsp; 101. **(D)** &nbsp; 102. **(C)** &nbsp; 103. **(A)**
104. **(B)** &nbsp; 105. **(B)** &nbsp; 106. **(D)** &nbsp; 107. **(A)** &nbsp; 108. **(C)** &nbsp; 109. **(A)** &nbsp; 110. **(B)** &nbsp; 111. **(C)** &nbsp; 112. **(D)**

</details>

---

## 60-Second Memory Cheat Sheet

- **Initial page data:** Fetch on **Server** (`async` Server Component).
- **Independent fetches:** **`Promise.all([...])`** (avoid request waterfalls!).
- **`loading.tsx`** = Route-level React `<Suspense>` (inherits to children).
- **`<Suspense fallback={...}>`** = Section-level streaming!
- **`error.tsx`** = Client Component (`"use client"`), `{ error, reset }`. Root layout errors → **`global-error.tsx`**.
- **Missing record:** Check `res.ok` → call **`notFound()`** → renders **`not-found.tsx`**.
