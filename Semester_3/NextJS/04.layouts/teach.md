# Module 04: Layouts — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + TypeScript
> **Exam Priority:** High (Covers **QB Q.18–Q.22**, **Sample Paper Q.1 #4 & Q.5(c)**, **MCQs #61–#73**)

---

## The Big Idea in 30 Seconds

Imagine a website as a **picture frame** (`layout.tsx`) holding a **photo** (`page.tsx`).
When you flip from `/dashboard` to `/dashboard/settings`, Next.js **doesn't throw away the wooden frame and build a new one**—the sidebar, navbar, and layout state stay pinned right there, and **only the photo (`children`) swaps out**!

```text
Root Layout (Navbar + Footer)         ← Stays mounted across the app
  └── Dashboard Layout (Sidebar)      ← Stays mounted across /dashboard/*
        └── {children} (page.tsx)     ← ONLY this swaps when navigating!
```

---

## 1. `page.tsx` vs `layout.tsx` vs `template.tsx`

| Special File | Role | Re-mounts on Navigation? |
| :--- | :--- | :--- |
| **`page.tsx`** | Unique UI for a single route | Yes, each route has its own page |
| **`layout.tsx`** | Shared UI wrapping segment + child segments | **No — persists & keeps state!** |
| **`template.tsx`** | Like a layout, but creates a fresh instance per route | **Yes — re-mounts on every navigation** (MCQ #65!) |

---

## 2. The Root Layout (`app/layout.tsx`) — Mandatory Rules

Every App Router project **must** have `app/layout.tsx`, and it **must** render `<html>` and `<body>` (unlike nested layouts, which must **not** repeat `<html>`/`<body>`):

```tsx
// app/layout.tsx
import "./globals.css";
import Navbar from "@/components/Navbar";
import Footer from "@/components/Footer";

export default function RootLayout({
	children,
}: {
	children: React.ReactNode;
}) {
	return (
		<html lang="en">
			<body>
				<Navbar />
				<main>{children}</main>
				<Footer />
			</body>
		</html>
	);
}
```

- **What does `{children}` represent?** The active `page.tsx` or the next nested `layout.tsx` inside that segment.
- **What belongs in Root Layout?** Global CSS, global context/theme providers, app-wide Navbar & Footer.

---

## 3. Nested Layouts & Hierarchy

A `layout.tsx` inside a folder applies to **its own route and all nested child routes** beneath it:

```text
app/
├── layout.tsx                   ← Wraps EVERYTHING (Root Layout)
└── dashboard/
    ├── layout.tsx               ← Wraps /dashboard & /dashboard/settings (Sidebar)
    ├── page.tsx                 → /dashboard
    └── settings/
        ├── layout.tsx           ← Wraps /dashboard/settings
        └── page.tsx             → /dashboard/settings
```

**Render Nesting Order (Outside → Inside):**
```text
RootLayout → DashboardLayout → SettingsLayout → SettingsPage
```

### Layout Persistence (Why Layouts Feel Fast!)
When the user navigates from `/dashboard` → `/dashboard/settings` → `/dashboard/profile`:
- `DashboardLayout` stays mounted without resetting scroll position, sidebar open/close state, or input text.
- Only `{children}` (`page.tsx`) re-renders!

---

## 4. Section-Specific Layouts Using Route Groups (`(group)`)

What if **Public pages** need a Navbar + Footer, **User Dashboard** needs a User Sidebar, and **Admin Panel** needs an Admin Sidebar—without adding `(public)` or `(admin)` to the URL? Use **Route Groups**!

```text
app/
├── layout.tsx                   ← Shared Root Layout (<html>, <body>)
├── (public)/
│   ├── layout.tsx               ← Public Navbar + Footer
│   ├── page.tsx                 → /
│   └── products/page.tsx        → /products
├── (dashboard)/
│   ├── layout.tsx               ← User Dashboard Sidebar
│   └── dashboard/page.tsx       → /dashboard
└── (admin)/
    ├── layout.tsx               ← Admin Panel Sidebar & Controls
    └── admin/
        ├── page.tsx             → /admin
        └── orders/page.tsx      → /admin/orders
```

*(Bonus Fact — MCQ #68: Removing top-level `app/layout.tsx` and giving each route group its own `layout.tsx` with `<html>` and `<body>` even lets different sections have **completely different root layouts**!)*

---

## Exam Trap Alerts!

- **Trap 1:** *"My dashboard sidebar needs `useState` to toggle open/close, so I put `"use client"` at the top of `app/dashboard/layout.tsx`."* → **BAD PRACTICE!** Layouts are **Server Components by default**. Keep `layout.tsx` as a Server Component and extract **only** the interactive sidebar/search bar into its own `"use client"` component!
- **Trap 2:** *"Putting product-specific filters in `app/layout.tsx`."* → **WRONG LEVEL!** Application-wide UI → Root Layout; Section UI → Nested Layout; Single-page UI → `page.tsx`; Reusable UI → `components/`.
- **Trap 3:** *"What prop renders the child page inside `layout.tsx`?"* → **`children`** (Sample Paper Q.1 #4!).
- **Trap 4:** *"Which file re-mounts on every navigation instead of persisting state?"* → **`template.tsx`** (MCQ #65!).

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q18. What is layout persistence? What stays the same when a user moves between pages that share a layout? `[3]`

**Answer:**
1. **Definition:** **Layout persistence** means that in the App Router, a `layout.tsx` remains mounted in memory and is **not** re-created or reset when navigating between routes that share that layout segment.
2. **Example Navigation:** Moving from `/dashboard` → `/dashboard/settings` → `/dashboard/profile`.
3. **What Stays the Same vs. What Changes:**
   - **Stays the Same:** The shared `DashboardLayout` (sidebar, header, navigation menu, and any component state inside that layout) remains mounted and intact.
   - **Changes:** Only the `{children}` slot (`page.tsx`) updates to show the new route's content.

---

### Q19. How is a nested layout created? Explain with an example of a dashboard layout that has a sidebar. `[3]`

**Answer:**
1. **How It Is Created:** Place a `layout.tsx` file inside a subfolder (such as `app/dashboard/layout.tsx`). It automatically wraps `app/dashboard/page.tsx` and all child routes (`/dashboard/settings`, `/dashboard/profile`) inside the parent Root Layout.
2. **Folder Structure:**
   ```text
   app/
   ├── layout.tsx
   └── dashboard/
       ├── layout.tsx      ← Nested Dashboard Layout
       ├── page.tsx        → /dashboard
       └── settings/
           └── page.tsx    → /dashboard/settings
   ```
3. **Code Example (`app/dashboard/layout.tsx`):**
   ```tsx
   export default function DashboardLayout({
   	children,
   }: {
   	children: React.ReactNode;
   }) {
   	return (
   		<section style={{ display: "flex" }}>
   			<aside>Dashboard Sidebar</aside>
   			<main>{children}</main>
   		</section>
   	);
   }
   ```

---

### Q20. What is the root layout? Why must it contain the `<html>` and `<body>` tags? Explain with an example. `[3]`

**Answer:**
1. **Definition:** The **root layout** (`app/layout.tsx`) is the mandatory top-level layout in an App Router project that wraps every page and nested layout in the entire application.
2. **Why It Must Contain `<html>` and `<body>`:** Unlike the Pages Router (which used `_document.tsx` and `_app.tsx`), the App Router defines the outer HTML document shell directly in `app/layout.tsx`. Without `<html>` and `<body>`, Next.js cannot construct a valid browser HTML document.
3. **Example:**
   ```tsx
   // app/layout.tsx
   import "./globals.css";

   export default function RootLayout({
   	children,
   }: {
   	children: React.ReactNode;
   }) {
   	return (
   		<html lang="en">
   			<body>{children}</body>
   		</html>
   	);
   }
   ```

---

### Q21. How can a navbar and a footer be shared across all pages using a layout? Explain with an example. `[3]`

**Answer:**
1. **Approach:** Build reusable `Navbar` and `Footer` components inside `components/`, then render them inside the **root layout** (`app/layout.tsx`) above and below `{children}` so every route automatically inherits them without duplication.
2. **Example (`app/layout.tsx`):**
   ```tsx
   import Navbar from "@/components/Navbar";
   import Footer from "@/components/Footer";

   export default function RootLayout({
   	children,
   }: {
   	children: React.ReactNode;
   }) {
   	return (
   		<html lang="en">
   			<body>
   				<Navbar />
   				<main>{children}</main>
   				<Footer />
   			</body>
   		</html>
   	);
   }
   ```
   Routes `/`, `/products`, and `/about` all render inside `<main>{children}</main>` with the exact same `Navbar` and `Footer`.

---

### Q22. ⭐ What are layouts in the App Router? Explain the root layout and nested layouts, and how different sections of a website (public pages, user dashboard, admin panel) can use different layouts, with a folder structure and examples. `[6]` *(Matches Sample Paper Q.5(c)!)*

**Answer:**
**1. What Are Layouts?**
A layout (`layout.tsx`) is a special App Router Server Component (by default) that defines shared UI wrapping a route segment and all of its child segments via the `children` prop. Layouts **persist across navigation** within their segment without losing state.

**2. Root Layout vs. Nested Layouts:**
- **Root Layout (`app/layout.tsx`):** Mandatory top-level file wrapping the whole app. Must contain `<html>` and `<body>`, and typically loads global CSS and providers.
- **Nested Layout (`app/<section>/layout.tsx`):** Wraps only routes inside that folder and its subfolders (e.g., a dashboard sidebar inside `app/dashboard/layout.tsx`), rendered inside the Root Layout (`Root Layout → Section Layout → Page`).

**3. Multi-Section Layouts via Route Groups (`(group)`):**
Using route groups—folders in parentheses like `(public)`, `(dashboard)`, and `(admin)`—allows completely distinct section layouts **without** putting the group folder name in the URL:

```text
src/app/
├── layout.tsx                     ← Root Layout (<html>, <body>, global CSS)
├── (public)/
│   ├── layout.tsx                 ← Public Layout (Storefront Navbar + Footer)
│   ├── page.tsx                   → /
│   └── products/page.tsx          → /products
├── (dashboard)/
│   ├── layout.tsx                 ← User Dashboard Layout (Account Sidebar)
│   └── dashboard/
│       ├── page.tsx               → /dashboard
│       └── orders/page.tsx        → /dashboard/orders
└── (admin)/
    ├── layout.tsx                 ← Admin Panel Layout (Admin Sidebar & Header)
    └── admin/
        ├── page.tsx               → /admin
        └── products/page.tsx      → /admin/products
```

**4. Code Examples:**
```tsx
// app/(public)/layout.tsx
import Navbar from "@/components/Navbar";
import Footer from "@/components/Footer";

export default function PublicLayout({ children }: { children: React.ReactNode }) {
	return (
		<>
			<Navbar />
			<main>{children}</main>
			<Footer />
		</>
	);
}
```
```tsx
// app/(admin)/layout.tsx
export default function AdminLayout({ children }: { children: React.ReactNode }) {
	return (
		<div className="admin-shell">
			<aside>Admin Sidebar (Products | Orders | Users)</aside>
			<section>{children}</section>
		</div>
	);
}
```

**5. Best Practices & Conclusion:**
Keep application-wide UI in Root Layout, section UI in nested/route-group layouts, and page-specific UI in `page.tsx`. Keep layouts as Server Components by extracting interactive buttons/sidebars into small `"use client"` components.

---

## Rapid-Fire MCQ Arena (Official Bank #61–#73 + Sample Paper)

61. Required file in every App Router project that must contain `<html>` and `<body>`?
    - (A) `app/layout.tsx` &nbsp; (B) `pages/_document.tsx` &nbsp; (C) `app/template.tsx` &nbsp; (D) `app/page.tsx`
62. *(Also Sample Paper Q.1 #4)* Prop received by a layout to render the page or nested layout inside it?
    - (A) `content` &nbsp; (B) `page` &nbsp; (C) `slot` &nbsp; (D) `children`
63. What must the root layout contain?
    - (A) `<main>` only &nbsp; (B) `<head>` only &nbsp; (C) `<html>` and `<body>` tags &nbsp; (D) `<div id="root">`
64. When a user moves between two pages sharing a layout, the layout:
    - (A) Unmounts & remounts &nbsp; (B) Keeps its state and is not re-mounted &nbsp; (C) Reloads from server &nbsp; (D) Loses state
65. Which file is similar to a layout but is re-mounted on every navigation?
    - (A) `page.tsx` &nbsp; (B) `default.tsx` &nbsp; (C) `layout.tsx` &nbsp; (D) `template.tsx`
66. Where should a layout applying only to `/dashboard` be created?
    - (A) `app/dashboard/page.tsx` &nbsp; (B) `app/dashboard/layout.tsx` &nbsp; (C) `app/layout.tsx` &nbsp; (D) `app/layouts/dashboard.tsx`
67. How is a nested layout combined with its parent layout?
    - (A) Wrapped inside the parent layout &nbsp; (B) Replaces root layout &nbsp; (C) Parent ignored &nbsp; (D) Side by side
68. How can different sections of a site use completely different root layouts?
    - (A) Several `app/` folders &nbsp; (B) `template.tsx` &nbsp; (C) Route groups, each with its own `layout.tsx` &nbsp; (D) `next.config.ts`
69. Where should a navbar appearing on every page be placed?
    - (A) Every `page.tsx` &nbsp; (B) `next.config.ts` &nbsp; (C) `not-found.tsx` &nbsp; (D) Root layout
70. A `layout.tsx` file applies to:
    - (A) Only child segments &nbsp; (B) Its own route segment and all its child segments &nbsp; (C) Only its own page &nbsp; (D) Whole app
71. Navigating `/dashboard/settings` → `/dashboard/profile`, what re-renders?
    - (A) Root layout &nbsp; (B) Nothing &nbsp; (C) Only the page content; shared dashboard layout stays &nbsp; (D) Whole app
72. By default, layouts in the App Router are:
    - (A) Server Components &nbsp; (B) Static HTML &nbsp; (C) Client Components &nbsp; (D) Route Handlers
73. Which component wraps every page of the application?
    - (A) `loading.tsx` &nbsp; (B) The root layout &nbsp; (C) `not-found.tsx` &nbsp; (D) Nested layout

<details>
<summary><strong>Check Answer Key (#61–#73)</strong></summary>

61. **(A)** &nbsp; 62. **(D)** &nbsp; 63. **(C)** &nbsp; 64. **(B)** &nbsp; 65. **(D)** &nbsp; 66. **(B)** &nbsp; 67. **(A)** &nbsp; 68. **(C)** &nbsp; 69. **(D)** &nbsp; 70. **(B)**
71. **(C)** &nbsp; 72. **(A)** &nbsp; 73. **(B)**

</details>

---

## 60-Second Memory Cheat Sheet

- **`app/layout.tsx`** = Mandatory root layout, **must** include `<html>` and `<body>`.
- **`children`** prop = renders active page or nested layout inside parent layout.
- **Persistence:** `layout.tsx` stays mounted & keeps state; `template.tsx` re-mounts on every navigation.
- **Server by default:** Extract only interactive navbar/sidebar buttons to Client Components.
- **Route Groups `(public)`, `(dashboard)`, `(admin)`** give different sections separate layouts without affecting URLs!
