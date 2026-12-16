# Module 03: Routing & Navigation — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + TypeScript
> **Exam Priority:** Critical (Covers **QB Q.12–Q.17**, **Sample Paper Q.1 #3 & Q.2(c)**, **MCQs #33–#60**)

---

## The Big Idea in 30 Seconds

In plain React, you have to wire up `react-router-dom` routes in code manually. In Next.js, **your folder structure IS your router**!

Think of `app/` like a building directory:
- **Folder name** = Street/hallway name (`about/`, `products/`)
- **`page.tsx`** = The open shop door (without `page.tsx`, the folder is just a hallway—**no public URL exists**!)
- **`[id]`** = A blank name badge (matches `/products/1`, `/products/25`, ...)
- **`(group)`** = Invisible organizer folder (organizes code without changing the URL!)
- **`_folder`** = "Staff Only" private folder (never routable!)

---

## 1. The 6 App Router Folder Patterns

```text
app/
├── page.tsx                         → /                        (Root / Static)
├── about/page.tsx                   → /about                   (Static Route)
├── dashboard/settings/page.tsx      → /dashboard/settings      (Nested Route)
├── products/[id]/page.tsx           → /products/25             (Dynamic Route)
├── docs/[...slug]/page.tsx          → /docs/a/b                (Catch-All: ≥1 segment; /docs 404s!)
├── store/[[...slug]]/page.tsx       → /store OR /store/a/b     (Optional Catch-All: 0+ segments!)
├── (marketing)/pricing/page.tsx     → /pricing                 (Route Group: invisible in URL!)
└── _components/Button.tsx           → NOT A ROUTE              (Private Folder: _ prefix)
```

### Catch-All `[...slug]` vs. Optional Catch-All `[[...slug]]`

| Question | `[...slug]` (Catch-All) | `[[...slug]]` (Optional Catch-All) |
| :--- | :--- | :--- |
| **Matches base path (e.g. `/docs`)?** | **No!** Needs ≥1 segment (`/docs/a`) | **Yes!** Matches `/docs` AND `/docs/a/b` |
| **Use case** | Separate `docs/page.tsx` exists for `/docs` | One file handles both `/docs` hub & nested articles |
| **Value for `/shop/a/b/c`** | `slug = ["a", "b", "c"]` | `slug = ["a", "b", "c"]` (or `undefined` at `/shop`) |

---

## 2. Route Params vs. Search Params (Next.js 15/16 Rule!)

| Feature | Route Parameters (`/products/25`) | Search Parameters (`/products?search=phone&page=2`) |
| :--- | :--- | :--- |
| **Location in URL** | Inside the path (`[id]`) | After `?` (query string) |
| **Purpose** | Identifies **which resource** | Filtering, pagination, sorting, search |
| **Server Component** | **`const { id } = await params`** (Promise!) | **`const { search, page } = await searchParams`** |
| **Client Component** | `useParams()` from `next/navigation` | `useSearchParams()` from `next/navigation` |

```tsx
// app/products/[id]/page.tsx (Next.js 16 Server Component)
export default async function ProductPage({
	params,
}: {
	params: Promise<{ id: string }>;
}) {
	const { id } = await params; // Must await params in Next.js 15/16!
	return <h1>Product ID: {id}</h1>;
}
```

```tsx
// Client Component reading current pathname for active navbar styling:
"use client";
import { usePathname } from "next/navigation";

const pathname = usePathname(); // e.g., "/products"
```

---

## 3. Navigation: `<Link>` vs `useRouter()` vs `redirect()`

```text
User clicks a link in UI?          → <Link href="/products">      (from "next/link")
Client event (button/form submit)? → router.push() / replace()    (useRouter from "next/navigation")
Server check (not logged in)?      → redirect("/login")           (from "next/navigation")
```

| Method | Where Used? | What It Does |
| :--- | :--- | :--- |
| **`<Link href="...">`** | Server & Client Components | Client-side navigation without full page reload; **prefetches** routes in production when visible in viewport (`prefetch`, `replace`, `scroll` props). |
| **`<a>` tag** | External websites | Causes a full browser page reload (loses client state, slower for internal routes). |
| **`useRouter()`** | **Client Components only** | Programmatic navigation (`router.push()`, `router.replace()`, `router.back()`, `router.refresh()`, `router.prefetch()`). |
| **`redirect()`** | **Server** (Server Components, Server Actions, Route Handlers) | Server-side redirect before/during render (e.g., unauthenticated user → `/login`). |

---

## Exam Trap Alerts!

- **Trap 1:** Importing `useRouter` from `"next/router"` in App Router → **CRASH!** App Router uses **`"next/navigation"`** (`next/router` is Pages Router only).
- **Trap 2:** Calling `useRouter()` inside a Server Component → **FAILS!** Hooks only work in `"use client"` components.
- **Trap 3:** Wrapping `redirect("/login")` inside `try { ... } catch (err) { ... }` → **BUG!** `redirect()` works by throwing a special internal Next.js error; `try/catch` accidentally swallows the redirect!
- **Trap 4:** In `app/shop/[...slug]/page.tsx` for URL `/shop/a/b/c`, what is `slug`? → `["a", "b", "c"]` (**NOT** `["shop", "a", "b", "c"]`!).
- **Trap 5:** Forgetting `await params` in Next.js 15/16 → `params` and `searchParams` are **Promises** on Server Component pages!

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q12. What is the difference between catch-all `[...slug]` and optional catch-all `[[...slug]]` routes? Give example URLs that each one matches. `[3]`

**Answer:**
1. **Catch-All Route (`[...slug]`):** Matches **one or more** nested URL segments into an array (`slug: string[]`), but does **not** match the parent base path itself.
   - *Folder:* `app/docs/[...slug]/page.tsx`
   - *Matches:* `/docs/react`, `/docs/react/hooks`, `/docs/react/hooks/use-state` (`slug = ["react", "hooks", "use-state"]`).
   - *Does NOT match:* `/docs` (requires a separate `app/docs/page.tsx`).
2. **Optional Catch-All Route (`[[...slug]]`):** Double brackets make segments optional, matching **zero or more** segments—including the parent base path itself.
   - *Folder:* `app/docs/[[...slug]]/page.tsx`
   - *Matches:* `/docs` (`slug` is `undefined`), `/docs/react`, and `/docs/react/hooks`.
3. **When to Use:** Use `[...slug]` when `/docs` has its own dedicated `page.tsx`; use `[[...slug]]` when one component handles both the landing route and all nested depths.

---

### Q13. What are route groups `(group)`? Explain how they help organize routes without changing the URL, with a folder structure. `[3]`

**Answer:**
1. **Definition:** Wrapping a folder name in parentheses like `(marketing)` or `(shop)` creates a **route group**. Next.js treats the folder as an organizational container and **omits it from the public URL path**.
2. **Folder Structure Example:**
   ```text
   app/
   ├── (marketing)/
   │   ├── page.tsx          → /
   │   └── pricing/
   │       └── page.tsx      → /pricing   (NOT /marketing/pricing!)
   └── (shop)/
       └── cart/
           └── page.tsx      → /cart      (NOT /shop/cart!)
   ```
3. **Key Benefits:**
   - Organizes large codebases into logical sections (`(marketing)`, `(support)`, `(dashboard)`).
   - Allows different sections to have completely separate `layout.tsx` files without altering URLs.

---

### Q14. ⭐ Explain dynamic routes such as `[id]` with a folder structure. How does a page read the route parameter? Explain with an example. `[3]`

**Answer:**
1. **Definition:** Dynamic routes match variable URL segments (such as product IDs or blog slugs) by naming a folder inside square brackets like `[id]`.
2. **Folder Structure:**
   ```text
   app/
   └── products/
       └── [id]/
           └── page.tsx     → Matches /products/1, /products/25, /products/100
   ```
3. **Reading `params` in Next.js 16:**
   - **Server Component (Default):** Receives `params` as a Promise prop and awaits it:
     ```tsx
     // app/products/[id]/page.tsx
     export default async function ProductPage({
     	params,
     }: {
     	params: Promise<{ id: string }>;
     }) {
     	const { id } = await params;
     	return <p>Product ID: {id}</p>;
     }
     ```
   - **Client Component:** Uses the `useParams()` hook from `"next/navigation"`.

---

### Q15. What is the difference between the `<Link>` component and the HTML `<a>` tag? Why should `<Link>` be used for navigation inside a Next.js application? `[3]`

**Answer:**
1. **HTML `<a>` Tag:** Performs standard browser navigation, triggering a **full page reload** (re-downloading HTML/CSS/JS and wiping client state). Best for external links.
2. **Next.js `<Link>` Component (`next/link`):** Extends `<a>` to perform **client-side navigation** and automatic **route prefetching** in production when the link enters the viewport.
3. **Why Use `<Link>` Internally:**
   - Transitions between routes smoothly without a full browser reload (keeps shared layouts mounted and preserves state).
   - Prefetches destination route data in the background for near-instant navigation.
   - Supports props like `replace` and `scroll={false}` alongside standard `<a>` attributes.

---

### Q16. ⭐ Explain file-based routing in the App Router with folder structures and examples. Cover static and nested routes, dynamic routes, catch-all routes, and navigation using `<Link>`, `useRouter()` and `redirect()`. `[6]`

### Q17. ⭐ Explain dynamic routing in the App Router with folder structures and examples. Cover dynamic segments such as `[id]`, catch-all and optional catch-all routes, and the difference between `<Link>`, `useRouter()` and `redirect()` for navigation. `[6]` *(Matches Sample Paper Q.2(c)!)*

*(Both Q.16 and Q.17 follow this complete 6-mark structure—cover every sub-part cleanly as written below!)*

**Answer:**
**1. File-Based Routing Overview:**
In Next.js App Router, folders inside `app/` define URL segments, and a **`page.tsx`** file exposes that segment as a public route (a folder alone without `page.tsx` is not routable).

**2. Complete Route Types & Folder Structure:**
```text
app/
├── page.tsx                       → /                    (Static root)
├── about/page.tsx                 → /about               (Static route)
├── dashboard/
│   └── settings/page.tsx          → /dashboard/settings  (Nested route)
├── products/
│   └── [id]/page.tsx              → /products/25         (Dynamic segment)
├── docs/
│   └── [...slug]/page.tsx         → /docs/react/hooks    (Catch-all: ≥1 segment)
├── store/
│   └── [[...slug]]/page.tsx       → /store & /store/a/b  (Optional catch-all: 0+ segments)
└── (marketing)/pricing/page.tsx   → /pricing             (Route group: excluded from URL)
```

- **Static & Nested Routes:** Fixed folders (`app/about/page.tsx` → `/about`; nested `app/dashboard/settings/page.tsx` → `/dashboard/settings`).
- **Dynamic Segments `[id]`:** Matches single variable paths like `/products/25`. In Next.js 16 Server Components, `params` is awaited (`const { id } = await params`); in Client Components, `useParams()` from `next/navigation` is used.
  ```tsx
  // app/products/[id]/page.tsx
  export default async function ProductPage({ params }: { params: Promise<{ id: string }> }) {
  	const { id } = await params;
  	return <h1>Product ID: {id}</h1>;
  }
  ```
- **Catch-All `[...slug]` vs Optional Catch-All `[[...slug]]`:**
  - `[...slug]` captures one or more segments as an array (e.g., `/docs/react/hooks` → `slug = ["react", "hooks"]`), **not** matching `/docs`.
  - `[[...slug]]` captures zero or more segments, matching **both** the base path `/store` and nested paths `/store/electronics/mobile`.

**3. Navigation Mechanisms Compared (`<Link>` vs `useRouter()` vs `redirect()`):**

| API | Context | Purpose & Behavior | Example |
| :--- | :--- | :--- | :--- |
| **`<Link>`** (`next/link`) | UI JSX (Server/Client) | User-clicked declarative navigation; client-side transition without full reload + viewport prefetching in production. | `<Link href="/products">Products</Link>` |
| **`useRouter()`** (`next/navigation`) | **Client Components** (`"use client"`) | Programmatic navigation after client events (button clicks, form submit) via `push()`, `replace()`, `back()`, `refresh()`. | `router.push("/dashboard")` |
| **`redirect()`** (`next/navigation`) | **Server** (Server Components, Actions, Route Handlers) | Automatic server-side redirect (e.g., auth guard). Never wrap in `try/catch` (throws internal redirect signal). | `if (!isLoggedIn) redirect("/login");` |

**4. Conclusion:**
App Router file conventions eliminate manual router setup while `<Link>`, `useRouter()`, and `redirect()` cover declarative UI links, client event redirects, and server-side guards cleanly.

---

## Rapid-Fire MCQ Arena (Official Bank #33–#60 + Sample Paper)

33. Dynamic route folder for `/products/101`? → **(A)** `:id` **(B)** `[id]` **(C)** `{id}` **(D)** `(id)`
34. File making a segment publicly accessible as a page? → **(A)** `loading.tsx` **(B)** `template.tsx` **(C)** `layout.tsx` **(D)** `page.tsx`
35. `app/about/page.tsx` maps to: → **(A)** `/pages/about` **(B)** `/app/about` **(C)** `/about` **(D)** `/about/page`
36. URL matched by `app/blog/[slug]/page.tsx`? → **(A)** `/blog/hello-world` **(B)** `/blog/2024/hello-world` **(C)** `/hello-world` **(D)** `/blog`
37. Syntax of catch-all route segment? → **(A)** `(slug)` **(B)** `@slug` **(C)** `[...slug]` **(D)** `[slug]`
38. Syntax of optional catch-all segment? → **(A)** `((slug))` **(B)** `[[...slug]]` **(C)** `[...slug]` **(D)** `[slug?]`
39. Matched by `app/docs/[[...slug]]/page.tsx` but NOT `app/docs/[...slug]/page.tsx`? → **(A)** `/docs` **(B)** `/docs/intro/setup` **(C)** `/docs/a/b/c` **(D)** `/docs/intro`
40. For `/shop/a/b/c` in `app/shop/[...slug]/page.tsx`, `slug` equals: → **(A)** `"c"` **(B)** `["shop","a","b","c"]` **(C)** `"a/b/c"` **(D)** `["a","b","c"]`
41. Syntax of a route group? → **(A)** `(marketing)` **(B)** `_marketing` **(C)** `[marketing]` **(D)** `@marketing`
42. Main purpose of a route group? → **(A)** Dynamic segment **(B)** Hide from SEO **(C)** Organize routes without changing URL **(D)** Parallel slot
43. Private folder name that is not routable? → **(A)** `(components)` **(B)** `@components` **(C)** `[components]` **(D)** `_components`
44. *(Sample Paper Q.1 #3)* Component for client-side navigation between pages? → **(A)** `<a>` **(B)** `<Link>` **(C)** `<Navigate>` **(D)** `<Route>`
45. `<Link>` is imported from: → **(A)** `next/router` **(B)** `next/link` **(C)** `next/navigation` **(D)** `react-router-dom`
46. In App Router, `useRouter()` is imported from: → **(A)** `next/router` **(B)** `react` **(C)** `next/navigation` **(D)** `next/link`
47. `useRouter()` method that navigates and adds history entry? → **(A)** `go()` **(B)** `navigate()` **(C)** `open()` **(D)** `push()`
48. `useRouter()` method that navigates without adding history entry? → **(A)** `replace()` **(B)** `back()` **(C)** `refresh()` **(D)** `push()`
49. `useRouter()` method returning to previous page? → **(A)** `undo()` **(B)** `previous()` **(C)** `back()` **(D)** `return()`
50. Hook returning current URL path in a Client Component? → **(A)** `useRouter()` **(B)** `useSearchParams()` **(C)** `useParams()` **(D)** `usePathname()`
51. Hook reading query string values (`?page=2`) in Client Component? → **(A)** `useQuery()` **(B)** `useSearchParams()` **(C)** `useParams()` **(D)** `usePathname()`
52. Hook reading dynamic route params in Client Component? → **(A)** `useParams()` **(B)** `useSearchParams()` **(C)** `useRoute()` **(D)** `usePathname()`
53. In Next.js 15+, how does a Server page read `id` param? → **(A)** `const { id } = await params` **(B)** `useRouter().id` **(C)** `params.query` **(D)** `getStaticProps().id`
54. Function redirecting from a Server Component or Server Action? → **(A)** `window.location.href` **(B)** `useRouter()` **(C)** `redirect()` from `next/navigation` **(D)** `navigate()`
55. Main benefit of `<Link>` over `<a>` internally? → **(A)** New tab **(B)** External only **(C)** SEO keywords **(D)** Navigates without full reload & prefetches
56. `<Link>` prop setting destination? → **(A)** `path` **(B)** `href` **(C)** `src` **(D)** `to`
57. `app/(shop)/cart/page.tsx` maps to URL: → **(A)** `/cart` **(B)** `/shop` **(C)** `/(shop)/cart` **(D)** `/shop/cart`
58. `app/dashboard/settings/page.tsx` maps to URL: → **(A)** `/settings` **(B)** `/app/dashboard/settings` **(C)** `/dashboard` **(D)** `/dashboard/settings`
59. Folder inside `app/` without `page.tsx`: → **(A)** Blank page **(B)** Default page **(C)** Folder isn't a public route, though child folders can be **(D)** Build error
60. In production, `<Link>` prefetches by default when: → **(A)** After click **(B)** When link enters viewport **(C)** On refresh **(D)** Never

<details>
<summary><strong>Check Answer Key (#33–#60)</strong></summary>

33. **(B)** &nbsp; 34. **(D)** &nbsp; 35. **(C)** &nbsp; 36. **(A)** &nbsp; 37. **(C)** &nbsp; 38. **(B)** &nbsp; 39. **(A)** &nbsp; 40. **(D)** &nbsp; 41. **(A)** &nbsp; 42. **(C)**
43. **(D)** &nbsp; 44. **(B)** &nbsp; 45. **(B)** &nbsp; 46. **(C)** &nbsp; 47. **(D)** &nbsp; 48. **(A)** &nbsp; 49. **(C)** &nbsp; 50. **(D)** &nbsp; 51. **(B)** &nbsp; 52. **(A)**
53. **(A)** &nbsp; 54. **(C)** &nbsp; 55. **(D)** &nbsp; 56. **(B)** &nbsp; 57. **(A)** &nbsp; 58. **(D)** &nbsp; 59. **(C)** &nbsp; 60. **(B)**

</details>

---

## 60-Second Memory Cheat Sheet

- **`[id]`** = 1 dynamic segment | **`[...slug]`** = 1+ segments | **`[[...slug]]`** = 0+ segments | **`(group)`** = invisible URL group | **`_folder`** = private/non-routable.
- **Server `page.tsx`:** `await params` & `await searchParams`.
- **Client Component (`"use client"`):** `useParams()`, `useSearchParams()`, `usePathname()`, `useRouter()` — ALL from **`"next/navigation"`**.
- **`redirect()`** = Server-side redirect; **never** inside `try/catch`.
- **`router.replace()`** after form submit/logout so the Back button doesn't re-open the form!
