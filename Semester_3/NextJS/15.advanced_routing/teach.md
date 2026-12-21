# Module 15: Advanced Routing — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router Only)
> **Exam Scope Alert:** **MCQs ONLY in the theory exam!** (Covers **Sample Paper Q.1 #11**, **MCQs #262–#273**)

---

## The Big Idea in 30 Seconds

Ever clicked a photo on Instagram or a product quick-view on an e-commerce store and noticed **two magical things** happen?
1. Clicking from the feed pops open a **modal overlay** over the feed AND updates the URL to `/products/123` (so Back closes it!).
2. Hitting **Refresh** (or pasting `/products/123` in a new tab) opens the **full product page** instead of the modal!

That magic is **Modal Routing**, built by combining **Parallel Routes (`@slot`)** + **Intercepting Routes (`(.)`, `(..)`, `(...)`)**! *(Note: Supported ONLY in the App Router—not the Pages Router!)*

---

## 1. Parallel Routes (`@slot` + `default.tsx`)

Parallel Routes render **multiple independent pages simultaneously** inside one layout using folders prefixed with **`@`** (slots):

```text
app/dashboard/
├── layout.tsx               ← Receives { children, analytics, notifications } as PROPS!
├── page.tsx                 → children slot (/dashboard)
├── @analytics/
│   ├── page.tsx             → analytics slot (has own loading.tsx & error.tsx!)
│   └── default.tsx          → Fallback if URL doesn't match this slot on refresh!
└── @notifications/
    ├── page.tsx             → notifications slot
    └── default.tsx
```

**4 Crucial MCQ Facts for Parallel Routes:**
1. **`@analytics` does NOT appear in the URL!** (It's a slot, not `/dashboard/analytics`.)
2. **How does `layout.tsx` receive `@team`?** As a prop named **`team`** alongside `children`!
3. **What is `default.tsx`?** Rendered inside a parallel route slot when no matching page exists for the current URL on direct load/refresh (**Sample Paper Q.1 #11!**).
4. **Use cases:** Showing multiple routed panels at once (analytics + notifications), independent `loading.tsx`/`error.tsx` per panel, or **conditional rendering** (showing different dashboard slots for admins vs normal users!).

---

## 2. Intercepting Routes (`(.)`, `(..)`, `(..)(..)`, `(...)`)

Intercepting Routes hijack client-side `<Link>` navigation to show an **overlay/modal** while keeping the shareable URL—yet a hard **refresh** or **direct URL visit** renders the real full page!

### The 4 Prefix Symbols (Memorize for MCQs #267–#270!)
| Symbol | Meaning | Example |
| :--- | :--- | :--- |
| **`(.)`** | Matches route at the **same level** | `(.)products` intercepts sibling `/products` |
| **`(..)`** | Matches route **one level above** | `(..)products` intercepts parent level |
| **`(..)(..)`** | Matches route **two levels above** | Two levels up in URL segments |
| **`(...)`** | Matches route from **root `app/` directory** | `(...)login` intercepts `/login` from anywhere |

> **Important Rule:** Route groups `(shop)` and parallel slot folders `@modal` **do NOT count** as URL segments when counting `(.)` vs `(..)` levels!

---

## 3. Modal Routing Pattern (Parallel + Intercepting Combined)

```text
app/
├── layout.tsx                        ← Renders {children} and {modal}
├── @modal/
│   ├── default.tsx                   ← Returns null when modal is closed
│   └── (.)products/[id]/page.tsx     ← Shown as MODAL OVERLAY on client <Link> click
└── products/
    ├── page.tsx                      → /products
    └── [id]/page.tsx                 → Full page shown on browser REFRESH or direct URL!
```

| Action | What User Sees |
| :--- | :--- |
| Click `<Link href="/products/123">` from `/products` | **Modal overlay** (`@modal/(.)products/[id]/page.tsx`), URL changes to `/products/123` |
| Press Browser **Back** button | Modal closes smoothly, URL returns to `/products` |
| Press **Refresh** (`F5`) or open `/products/123` directly | **Full page** (`app/products/[id]/page.tsx`)! |

---

## Rapid-Fire MCQ Arena (Official Bank #262–#273 + Sample Paper)

262. How is a parallel route slot named in App Router? → **(A)** `(analytics)` **(B)** `[analytics]` **(C)** `_analytics` **(D)** `@analytics`
263. *(Also Sample Paper Q.1 #11)* File rendered in parallel route slot when no matching page is found for current URL? → **(A)** `page.tsx` **(B)** `default.tsx` **(C)** `fallback.tsx` **(D)** `not-found.tsx`
264. What do parallel routes allow? → **(A)** Render more than one page in the same layout simultaneously **(B)** Two root layouts **(C)** Two servers **(D)** Parallel fetch
265. How does a layout receive parallel slot `@team`? → **(A)** As a prop named `team` **(B)** `children` only **(C)** Env var **(D)** Context
266. Do `@analytics` parallel route slots appear in URL? → **(A)** Always **(B)** No **(C)** Query param **(D)** Production
267. Convention intercepting a route at the **same level**? → **(A)** `[.]` **(B)** `(..)` **(C)** `(...)` **(D)** `(.)`
268. Convention intercepting a route **one level above**? → **(A)** `(...)` **(B)** `(-1)` **(C)** `(..)` **(D)** `(.)`
269. Convention intercepting a route from **root `app/`**? → **(A)** `(..)` **(B)** `(/)` **(C)** `(.)` **(D)** `(...)`
270. Convention intercepting a route **two levels above**? → **(A)** `(..)(..)` **(B)** `(...)` **(C)** `(.)(.)` **(D)** `(..2)`
271. Common use of intercepting routes? → **(A)** Forms **(B)** Opening a photo/item in a modal while keeping a shareable URL **(C)** Caching **(D)** Fonts
272. When user refreshes browser on an intercepted route URL: → **(A)** Modal again **(B)** Error **(C)** The full, non-intercepted page is shown **(D)** 404
273. Feature showing different dashboard section for admins vs users in same layout? → **(A)** Catch-all **(B)** Route groups **(C)** Parallel routes with conditional rendering **(D)** `generateStaticParams`

<details>
<summary><strong>Check Answer Key (#262–#273)</strong></summary>

262. **(D)** &nbsp; 263. **(B)** &nbsp; 264. **(A)** &nbsp; 265. **(A)** &nbsp; 266. **(B)** &nbsp; 267. **(D)** &nbsp; 268. **(C)** &nbsp; 269. **(D)** &nbsp; 270. **(A)** &nbsp; 271. **(B)** &nbsp; 272. **(C)** &nbsp; 273. **(C)**

</details>

---

## 60-Second Memory Cheat Sheet

- **`@slot`** = Parallel route slot (not in URL; passed as layout prop; needs **`default.tsx`** fallback!).
- **Intercepting:** `(.)` = same level | `(..)` = 1 up | `(..)(..)` = 2 up | `(...)` = root `app/`.
- **Client click** → Modal overlay | **Browser refresh / direct URL** → Full page!
- **App Router only** (Pages Router does NOT support them).
