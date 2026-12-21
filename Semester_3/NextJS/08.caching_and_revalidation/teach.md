# Module 08: Caching & Revalidation — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + TypeScript
> **Exam Priority:** Critical (Covers **QB Q.45–Q.52**, **Sample Paper Q.1 #7 & Q.3(c) OR**, **MCQs #135–#157**)

---

## The Big Idea in 30 Seconds

Imagine ordering coffee while studying:
1. **Request Memoization (Same 5-minute conversation):** If two friends at the same table ask "What's the Wi-Fi password?" during one visit, you look it up **once** and tell both.
2. **Data Cache (Kitchen Pantry Notebook):** Write down the supplier's product list so tomorrow's orders don't have to call the supplier again.
3. **Full Route Cache (Already-printed Menu Page):** Keep the entire rendered `/products` HTML/RSC page ready to hand out!
4. **Client Router Cache (Customer's Pocket Copy):** Your browser remembers visited routes in memory so hitting Back or clicking `/products` again feels instant!

```text
BROWSER (Client)                              SERVER
┌──────────────────────┐                      ┌────────────────────────────────────┐
│ Client Router Cache  │  ◄─── Back/Nav ────  │ Full Route Cache (HTML + RSC)      │
│ (visited segments)   │                      │         ▲                          │
└──────────────────────┘                      │         │ renders                  │
                                              │ Request Memoization (same render)  │
                                              │         ▲                          │
                                              │ Data Cache (persisted fetch JSON)  │
                                              └────────────────────────────────────┘
```

---

## 1. The 4 Caching Layers (Memorize This Table for Sample Paper Q.3(c) OR!)

| Layer | Where? | What It Stores / Does | Lifetime | Example |
| :--- | :--- | :--- | :--- | :--- |
| **1. Request Memoization** | Server | Deduplicates identical `GET` `fetch()` calls (same URL + options) during a **single server render** | **1 render pass only** | Both `generateMetadata` & `Page` call `getProduct("10")` → only 1 real fetch! *(For non-fetch DB calls, use React `cache()`!)* |
| **2. Data Cache** | Server | Stores JSON results of `fetch()` requests | Persists across requests & deployments | `fetch(url, { next: { revalidate: 60 } })` |
| **3. Full Route Cache** | Server | Stores the rendered **HTML + RSC payload** of static/ISR routes | Across requests until revalidated/rebuilt | Static `/about` or `/products` output |
| **4. Client Router Cache** | **Browser** | Stores visited/prefetched route segments in browser memory | User session / navigation | Going `/home → /products → /profile → /products` reuses browser segment |

---

## 2. Controlling `fetch()` Cache Options

```tsx
// 1. Reuse cached data (Data Cache)
fetch("https://api.example.com/products", { cache: "force-cache" });

// 2. Skip Data Cache — fetch fresh every request (also opts into Dynamic Rendering)
fetch("https://api.example.com/account", { cache: "no-store" });

// 3. Time-based revalidation (refresh after 60 seconds)
fetch("https://api.example.com/products", { next: { revalidate: 60 } });

// 4. Tag data for on-demand invalidation
fetch("https://api.example.com/products", { next: { tags: ["products"] } });
```

---

## 3. Time-Based vs. On-Demand Revalidation

Caching trades **speed** against **staleness** (stale data = cached data older than the source). Revalidation refreshes stale caches cleanly:

| Approach | Trigger | How to Configure | Best For |
| :--- | :--- | :--- | :--- |
| **Time-Based** | Fixed timer expires (e.g., 60s) | `export const revalidate = 60;` or `next: { revalidate: 60 }` | Blogs, news, catalogs changing periodically |
| **On-Demand** | Event occurs (form submit, admin edit, webhook) | **`revalidatePath("/products")`** or **`revalidateTag("products", "max")`** (imported from **`next/cache`**) | Admin price edit (`₹999 → ₹799`) needing instant visibility |

### `revalidatePath()` vs. `revalidateTag()`
- **Known single affected route?** → `revalidatePath("/products")` (clears that route's cached output).
- **Same dataset shared across `/products`, `/search`, and `/home`?** → Tag the fetch (`next: { tags: ["products"] }`) and call `revalidateTag("products", "max")`!

---

## Exam Trap Alerts!

- **Trap 1:** *"Every `fetch()` in Next.js is automatically cached forever (or never cached)."* → **FALSE!** Never assume—caching depends on Next.js version, `cache` options, and dynamic route APIs.
- **Trap 2:** *"Data Cache and Full Route Cache are the same thing."* → **FALSE!** Data Cache = *fetched data*; Full Route Cache = *rendered HTML + RSC output*.
- **Trap 3:** *"A fetch uses `cache: 'no-store'`, yet pressing Back still shows old UI. Why?"* → **Client Router Cache** in the browser! Use **`router.refresh()`** from `useRouter()` in a Client Component to refresh current server data.
- **Trap 4:** *"Which React function memoizes non-fetch database queries for a single request?"* → **`cache()`** from `react` (MCQ #156!).
- **Trap 5:** *"Where are `revalidatePath()` and `revalidateTag()` imported from?"* → **`"next/cache"`** (NOT `next/navigation`!).

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q45. What is caching? Why does Next.js cache data and pages? `[3]`

**Answer:**
1. **Definition:** **Caching** means storing previously fetched data or rendered page output so subsequent requests can reuse it instead of repeating expensive work from scratch.
2. **Without vs. With Cache:**
   ```text
   Without Cache: Req 1 → API, Req 2 → API, Req 3 → API
   With Cache:    Req 1 → API → Cache | Req 2, 3 → Served instantly from Cache
   ```
3. **Why Next.js Caches Data & Pages:**
   - **Faster response times** for end users.
   - **Reduced server CPU work** (no re-rendering static routes every visit).
   - **Fewer database & external API calls** (lower cost and better scalability).

---

### Q46. What is the difference between time-based revalidation and on-demand revalidation? Give an example of each. `[3]`

**Answer:**
1. **Time-Based Revalidation:** Refreshes cached data automatically after a fixed number of seconds. Best when content updates periodically (e.g., news or catalog).
   ```tsx
   const res = await fetch("https://api.example.com/products", {
   	next: { revalidate: 60 }, // Revalidate every 60 seconds
   });
   ```
2. **On-Demand Revalidation:** Refreshes cached data immediately when a specific event occurs (like an admin updating a price or submitting a form), using `revalidatePath()` or `revalidateTag()` inside a Server Action or Route Handler.
   ```tsx
   "use server";
   import { revalidatePath } from "next/cache";

   export async function updatePrice() {
   	// Update DB...
   	revalidatePath("/products"); // Marks /products stale right away
   }
   ```

---

### Q47. What is the difference between `revalidatePath()` and `revalidateTag()`? When should each one be used? `[3]`

**Answer:**
| Aspect | `revalidatePath()` | `revalidateTag()` |
| :--- | :--- | :--- |
| **Focus** | **Route / URL path** | **Tagged fetched data** |
| **How It Works** | Invalidates cached output for a specific path | Invalidates every cached `fetch` tagged with that label across all routes |
| **Example** | `revalidatePath("/products")` | `revalidateTag("products", "max")` (with `next: { tags: ["products"] }`) |
| **When to Use** | When you know **which specific route** changed | When the **same data is shared across multiple routes** (`/home`, `/search`, `/products`) |

---

### Q48. What is the Data Cache? How is it different from the Full Route Cache? `[3]`

**Answer:**
1. **Data Cache:** Stores the **JSON / data results** returned by `fetch()` requests on the server across multiple requests and deployments. (*Question answered: "What data did we fetch?"*)
2. **Full Route Cache:** Stores the **rendered HTML and RSC payload** of statically rendered/ISR routes on the server so Next.js doesn't re-render JSX on every request. (*Question answered: "What did we render for this route?"*)
3. **Flow on One Route:** `getProducts()` → **Data Cache** → Server Component renders JSX → **Full Route Cache** → Browser.

---

### Q49. Explain the `fetch` cache options `cache: "force-cache"`, `cache: "no-store"` and `next: { revalidate }` with an example of each. `[3]`

**Answer:**
1. **`cache: "force-cache"`:** Requests that Next.js store and reuse the cached response from the Data Cache when applicable (ideal for static data):
   ```tsx
   await fetch("https://api.example.com/about", { cache: "force-cache" });
   ```
2. **`cache: "no-store"`:** Bypasses the Data Cache and fetches fresh data on every request (ideal for user account/live data; triggers dynamic rendering):
   ```tsx
   await fetch("https://api.example.com/account", { cache: "no-store" });
   ```
3. **`next: { revalidate: N }`:** Caches the response and allows periodic background revalidation every `N` seconds:
   ```tsx
   await fetch("https://api.example.com/products", { next: { revalidate: 60 } });
   ```

---

### Q50. ⭐ Explain caching and revalidation in Next.js. Cover what caching is, time-based revalidation using `export const revalidate`, on-demand revalidation using `revalidatePath()` and `revalidateTag()`, and the difference between the two, with examples. `[6]`

**Answer:**
**1. What Is Caching & Why Revalidate?**
Caching stores fetched data or rendered HTML so Next.js avoids repeating API/database work, improving speed and efficiency. Because cached values eventually become **stale**, **revalidation** defines when and how stale cache entries should refresh.

**2. Time-Based Revalidation (`export const revalidate`):**
Automatically marks cached data/routes eligible for refresh after `N` seconds—ideal for blogs or product listings that change occasionally:
```tsx
// app/products/page.tsx
export const revalidate = 60; // Revalidates route every 60 seconds

export default async function ProductsPage() {
	const res = await fetch("https://api.example.com/products");
	const products = await res.json();
	return <div>{products.length} products</div>;
}
```

**3. On-Demand Revalidation (`revalidatePath()` & `revalidateTag()`):**
Triggered manually from a Server Action or Route Handler (imported from `"next/cache"`) right after a mutation:
- **`revalidatePath()`** (targets a specific route):
  ```tsx
  "use server";
  import { revalidatePath } from "next/cache";

  export async function updateProduct() {
  	// Update database...
  	revalidatePath("/products");
  }
  ```
- **`revalidateTag()`** (targets shared tagged data across many routes):
  ```tsx
  // Fetch with tag:
  await fetch("https://api.example.com/products", { next: { tags: ["products"] } });

  // After mutation:
  import { revalidateTag } from "next/cache";
  revalidateTag("products", "max");
  ```

**4. Time-Based vs. On-Demand Comparison:**
| Feature | Time-Based Revalidation | On-Demand Revalidation |
| :--- | :--- | :--- |
| **Trigger** | Fixed timer (`revalidate = 60`) | Application event (`revalidatePath` / `revalidateTag`) |
| **Delay before update** | Up to `N` seconds | Marked stale immediately upon mutation |
| **Use case** | Periodic external feeds, blogs | Admin edits, form submissions, webhooks |

---

### Q51. ⭐ Explain the caching layers in Next.js (Request Memoization, Data Cache, Full Route Cache and Client Router Cache) with a simple diagram and an example of each. `[6]` *(Matches Sample Paper Q.3(c) OR!)*

**Answer:**
Next.js App Router uses four complementary caching/optimization mechanisms spanning server and browser:

```text
Browser:  [ Client Router Cache ]  (stores visited/prefetched route segments in memory)
                 ▲
Server:   [ Full Route Cache ]     (stores rendered HTML + RSC payload for static routes)
                 ▲
          [ Request Memoization ]  (dedupes identical fetch calls within ONE render)
                 ▲
          [ Data Cache ]           (persists fetch JSON across requests & deployments)
```

1. **Request Memoization (Server — Single Render):**
   - *Purpose:* Automatically deduplicates identical `GET` `fetch()` calls (same URL + options) within a single server render pass (React `cache()` provides the same for DB queries).
   - *Example:* Both `generateMetadata()` and `ProductPage` call `getProduct("10")`; Next.js performs only **one** network fetch.
2. **Data Cache (Server — Across Requests):**
   - *Purpose:* Persists `fetch()` results on the server across requests and deployments so APIs aren't repeatedly queried.
   - *Example:* `fetch("https://api.example.com/products", { next: { revalidate: 60 } })` caches JSON for 60s.
3. **Full Route Cache (Server — Rendered Output):**
   - *Purpose:* Stores the complete rendered **HTML and RSC payload** of statically rendered/ISR routes on the server.
   - *Example:* Static `/about` or ISR `/products` pages are served directly from Full Route Cache without re-running React rendering.
4. **Client Router Cache (Browser — Navigation Memory):**
   - *Purpose:* Caches previously visited or `<Link>`-prefetched route segments in browser memory for instant back/forward transitions.
   - *Example:* Navigating `/home → /products → /profile → /products` reuses the cached `/products` segment in the browser (`router.refresh()` clears/refreshes it when needed).

---

### Q52. Explain the common caching mistakes in Next.js applications and the best practices to avoid them, with examples. `[6]`

**Answer:**
**1. Five Common Caching Mistakes:**
1. **Assuming `fetch()` is always cached (or never cached):** Actual caching depends on Next.js version, `cache` options, and dynamic APIs (`cookies()`).
2. **Caching real-time data:** Caching live stock tickers or real-time chat serves stale data—use `cache: "no-store"` instead.
3. **Setting a huge `revalidate` time blindly:** `revalidate: 86400` (24 hours) leaves price changes outdated all day.
4. **Confusing Router Cache with Data Cache:** Router Cache lives in the **browser** (route segments); Data Cache lives on the **server** (fetch JSON).
5. **Revalidating the wrong path:** Calling `revalidatePath("/products")` when product data also appears on `/home` and `/search` leaves `/home` stale—use `revalidateTag("products", "max")` instead.

**2. Best Practices:**
- Cache reusable public data (catalogs, categories, blogs, docs).
- Match `revalidate` intervals to real business freshness requirements.
- Use `revalidatePath()` for a single route and `revalidateTag()` for shared multi-route data.
- Call `router.refresh()` on the client if you need the browser to reflect fresh server data immediately.

---

## Rapid-Fire MCQ Arena (Official Bank #135–#157 + Sample Paper)

135. Export regenerating a page at most once every 60s? → **(A)** `cache = 60` **(B)** `dynamic = 60` **(C)** `export const revalidate = 60` **(D)** `refresh = 60`
136. *(Also Sample Paper Q.1 #7)* Function clearing cached data of a specific path on demand? → **(A)** `revalidatePath()` **(B)** `router.reload()` **(C)** `refreshPath()` **(D)** `clearCache()`
137. Layer removing duplicate `fetch` calls with same URL/options during a single render? → **(A)** Full Route Cache **(B)** Data Cache **(C)** Client Router Cache **(D)** Request Memoization
138. What does `revalidateTag()` do? → **(A)** Clears cached data of all fetches with given tag **(B)** Clears every cache **(C)** Single path **(D)** Browser cache
139. How is a tag added to a `fetch` request? → **(A)** `{ revalidate: "products" }` **(B)** `{ tags: ["products"] }` **(C)** `{ next: { tags: ["products"] } }` **(D)** `{ cache: "products" }`
140. `fetch` option skipping cache for fresh data on every request? → **(A)** `always` **(B)** `cache: "no-store"` **(C)** `force-cache` **(D)** `default-store`
141. `fetch` option always reusing cached data when available? → **(A)** `reload` **(B)** `skip` **(C)** `no-store` **(D)** `cache: "force-cache"`
142. Make a single `fetch` revalidate every hour? → **(A)** `{ expire: 3600 }` **(B)** `{ next: { revalidate: 3600 } }` **(C)** `{ cache: 3600 }` **(D)** `{ revalidate: "1h" }`
143. What does the Data Cache store? → **(A)** Single render **(B)** Cookies **(C)** Results of `fetch` requests across requests & deployments **(D)** Browser memory
144. What does the Full Route Cache store? → **(A)** Rendered HTML and RSC payload of static routes on server **(B)** Browser data **(C)** Env vars **(D)** Images
145. What does the Client Router Cache store? → **(A)** DB records **(B)** CDN images **(C)** Fetch results **(D)** Visited route segments in browser's memory
146. Which caching layer lives in the browser? → **(A)** Request Memoization **(B)** Client Router Cache **(C)** Full Route Cache **(D)** Data Cache
147. What is time-based revalidation? → **(A)** User action **(B)** Every request **(C)** Refreshing cached data after fixed time interval **(D)** Never
148. What is on-demand revalidation? → **(A)** Refreshing cached data when an event happens (form submit/webhook) **(B)** Build time **(C)** Fixed timer **(D)** Never
149. Where is `revalidatePath()` usually called? → **(A)** Layout **(B)** `next.config.ts` **(C)** Server Action or Route Handler after data changes **(D)** `useEffect`
150. `revalidatePath()` and `revalidateTag()` are imported from: → **(A)** `next/cache` **(B)** `react` **(C)** `next/server` **(D)** `next/navigation`
151. Main benefit of caching? → **(A)** Passwords **(B)** Smaller images **(C)** Form validation **(D)** Faster responses & fewer DB/API calls
152. Main risk of caching? → **(A)** Broken images **(B)** Users may see stale (out-of-date) data **(C)** Broken forms **(D)** Slower pages
153. Admin updates product price — best revalidation? → **(A)** Browser clear **(B)** On-demand revalidation with `revalidatePath()` **(C)** None **(D)** 1 week timer
154. Method refreshing current route's server data from a Client Component? → **(A)** `revalidate()` **(B)** `window.cache.clear()` **(C)** `router.reset()` **(D)** `router.refresh()`
155. Request Memoization applies to: → **(A)** `POST` only **(B)** Across deployments **(C)** `GET` fetch requests with same URL/options within a single render **(D)** Different users
156. React function memoizing non-fetch calls (e.g., DB queries) for one request? → **(A)** `cache` **(B)** `memo` **(C)** `useCallback` **(D)** `useMemo`
157. What does "stale data" mean? → **(A)** Invalid JSON **(B)** Deleted **(C)** Cached data older than latest data at source **(D)** Encrypted

<details>
<summary><strong>Check Answer Key (#135–#157)</strong></summary>

135. **(C)** &nbsp; 136. **(A)** &nbsp; 137. **(D)** &nbsp; 138. **(A)** &nbsp; 139. **(C)** &nbsp; 140. **(B)** &nbsp; 141. **(D)** &nbsp; 142. **(B)** &nbsp; 143. **(C)** &nbsp; 144. **(A)** &nbsp; 145. **(D)** &nbsp; 146. **(B)**
147. **(C)** &nbsp; 148. **(A)** &nbsp; 149. **(C)** &nbsp; 150. **(A)** &nbsp; 151. **(D)** &nbsp; 152. **(B)** &nbsp; 153. **(B)** &nbsp; 154. **(D)** &nbsp; 155. **(C)** &nbsp; 156. **(A)** &nbsp; 157. **(C)**

</details>

---

## 60-Second Memory Cheat Sheet

- **4 Layers:** Request Memoization (1 render) → Data Cache (`fetch` JSON) → Full Route Cache (HTML+RSC) → Client Router Cache (**browser**).
- **Fetch flags:** `"force-cache"` (reuse) | `"no-store"` (always fresh) | `next: { revalidate: 60 }` (timer) | `next: { tags: ["x"] }`.
- **`revalidatePath()`** = known route | **`revalidateTag("x", "max")`** = shared data across routes (both from **`next/cache`**).
- **`cache()`** from `react` memoizes non-fetch DB queries per render; **`router.refresh()`** refreshes client view.
