# Module 05: Server & Client Components — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + React 19 + TypeScript
> **Exam Priority:** Critical (Covers **QB Q.23–Q.28**, **Sample Paper Q.1 #5 & Q.2(b)**, **MCQs #74–#93**)

---

## The Big Idea in 30 Seconds

Think of a theater play:
- **Server Components (Backstage Kitchen/Crew — DEFAULT):** Read the database, keep secret recipes (`API_SECRET`), prepare the final dish, and hand over pure HTML/UI without sending kitchen tools to the customer's table!
- **Client Components (Interactive Tableware — `"use client"`):** Buttons, dropdowns, counters, `useState`, `onClick`, and browser APIs (`localStorage`, `window`). Only send JavaScript to the browser for the interactive buttons that actually need it!

```text
ProductPage (Server Component)
├── Product Title & Description    → Runs ONLY on server (0 KB client JS!)
├── Product Price & Stock          → Runs ONLY on server (safe DB/API access)
└── <AddToCartButton />            → "use client" (ONLY this small leaf sends JS!)
```

> **Crucial Distinction:**
> - **Server vs. Client Components** = **WHERE** component code executes.
> - **Rendering (CSR/SSR/SSG/ISR)** = **HOW & WHEN** the UI is generated (Module 07).

---

## 1. Server Components vs. Client Components (Head-to-Head)

| Feature / Requirement | Server Component (Default) | Client Component (`"use client"`) |
| :--- | :--- | :--- |
| **Default in App Router?** | **Yes** | No (must add `"use client"` at very top, before imports) |
| **Where does it run?** | Only on the server | Pre-rendered to HTML on server + **hydrated** in browser |
| **Client JS bundle impact** | **Zero** component JS sent (sends compact **RSC Payload**) | Adds component + its imports to browser JS bundle |
| **`async` / `await` data fetching** | **Yes** | No (`async` component functions are not supported) |
| **Database & secrets (`API_SECRET`)** | **Yes (safe)** | **No — never put secrets here!** |
| **`useState`, `useEffect`, `onClick`** | **No** | **Yes** |
| **Browser APIs (`window`, `localStorage`)** | **No** | **Yes** |

---

## 2. How `"use client"` Works (The Boundary Rule!)

Putting `"use client";` at line 1 (before all imports) creates a **Client Component boundary**:
- Any component **imported directly** inside a `"use client"` file ALSO becomes part of the client bundle!
- Therefore, push `"use client"` **as low in the component tree as possible**—only on interactive leaves (e.g., `VariantSelector`, `QuantitySelector`, `AddToCartButton`), never on the whole `ProductPage`!

```tsx
// ✅ Client Component (small interactive leaf)
"use client";

import { useState } from "react";

export default function AddToCartButton({ productId }: { productId: string }) {
	const [added, setAdded] = useState(false);

	return (
		<button onClick={() => setAdded(true)}>
			{added ? "Added!" : `Add ${productId} to Cart`}
		</button>
	);
}
```

---

## 3. Passing Data & The `children` Composition Pattern

### Rule A: Only Serializable Props Can Cross the Boundary
Server → Client props must be **serializable** (strings, numbers, booleans, plain objects/arrays). You **cannot** pass normal functions, class instances with methods, or database connections.

### Rule B: How to Render a Server Component Inside a Client Component (`children` Pattern!)
You **cannot** `import ServerChild` inside a `"use client"` file (it would turn into client code). Instead, **pass it as `children`** from a parent Server Component:

```tsx
// 1. Client Component wrapper (components/InteractivePanel.tsx)
"use client";
import { useState } from "react";

export default function InteractivePanel({ children }: { children: React.ReactNode }) {
	const [open, setOpen] = useState(true);
	return (
		<div>
			<button onClick={() => setOpen(!open)}>Toggle Panel</button>
			{open && children}
		</div>
	);
}

// 2. Parent Server Component (app/products/page.tsx)
import InteractivePanel from "@/components/InteractivePanel";
import ProductDetails from "@/components/ProductDetails"; // Stays a Server Component!

export default function Page() {
	return (
		<InteractivePanel>
			<ProductDetails />
		</InteractivePanel>
	);
}
```

---

## 4. `"use client"` vs. `"use server"`

| Directive | Meaning | Used For |
| :--- | :--- | :--- |
| **`"use client"`** | Marks a **Client Component boundary** | Interactive browser UI (`useState`, `onClick`, `localStorage`) |
| **`"use server"`** | Marks a **Server Function / Server Action** | Server-side form submissions, database mutations, server validation |

*(Bonus Security Guard — MCQ #90: Importing the **`server-only`** package inside a server module triggers a build error if a Client Component accidentally imports it!)*

---

## Exam Trap Alerts!

- **Trap 1:** *"Putting `"use client"` on a page makes the whole app client-side."* → **FALSE!** It only creates a boundary for that component and modules it imports.
- **Trap 2:** *"Client Components run ONLY in the browser and NEVER on the server."* → **FALSE!** On the initial page load, Client Components are **rendered to HTML on the server, then hydrated in the browser** (MCQ #91!).
- **Trap 3:** *"What is hydration?"* → **Attaching JavaScript and event handlers to server-rendered HTML in the browser** (MCQ #87!).
- **Trap 4:** *"Can a Client Component directly `import` a Server Component?"* → **NO!** Pass the Server Component as **`children`** (or another ReactNode prop) instead.

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q23. ⭐ Explain Server Components and Client Components with an example of each. When should you use a Client Component instead of a Server Component? `[3]`

**Answer:**
1. **Server Components (Default in App Router):** Execute only on the server and send rendered output (zero component JS) to the browser. Ideal for `async`/`await` data fetching, database queries, and keeping secrets safe.
   ```tsx
   // Server Component (no directive needed)
   export default async function ProductsPage() {
   	const products = await getProducts();
   	return <ul>{products.map((p) => <li key={p.id}>{p.name}</li>)}</ul>;
   }
   ```
2. **Client Components (`"use client"`):** Run client-side JavaScript in the browser (after initial server HTML + hydration).
   ```tsx
   "use client";
   import { useState } from "react";
   export default function Counter() {
   	const [count, setCount] = useState(0);
   	return <button onClick={() => setCount(count + 1)}>Count: {count}</button>;
   }
   ```
3. **When to Choose a Client Component:** Use a Client Component **only** when the UI requires React state/lifecycle hooks (`useState`, `useEffect`), event handlers (`onClick`, `onChange`), or browser APIs (`window`, `localStorage`).

---

### Q24. ⭐ What is the `"use client"` directive? Explain with an example why hooks such as `useState` and event handlers such as `onClick` can be used only in Client Components. `[3]` *(Matches Sample Paper Q.2(b)!)*

**Answer:**
1. **What `"use client"` Does:** Written at the very top of a file (before imports), `"use client"` declares a **Client Component boundary**, telling Next.js to bundle that component and its imported client dependencies for execution in the browser.
2. **Why `useState` and `onClick` Require Client Components:**
   - Server Components execute **once on the server** to produce UI output and ship **no interactive component JavaScript** to the browser.
   - Hooks like `useState` maintain interactive memory across re-renders in the user's browser, and event handlers like `onClick` attach DOM listeners in the browser via **hydration**—neither exists on the server.
3. **Example:**
   ```tsx
   "use client";
   import { useState } from "react";

   export default function LikeButton() {
   	const [likes, setLikes] = useState(0);
   	return <button onClick={() => setLikes(likes + 1)}>Likes: {likes}</button>;
   }
   ```

---

### Q25. How can a Server Component pass data to a Client Component? What kind of data can be passed as props? `[3]`

**Answer:**
1. **How Data Is Passed:** A parent Server Component fetches data on the server and passes it down to a child Client Component via **React props**:
   ```text
   Server Component (fetches data) ──props──► Client Component (renders interactive UI)
   ```
   ```tsx
   // Inside Server Component:
   <ProductCard id="p001" name="iPhone 16" price={79999} />
   ```
2. **Allowed Prop Types (Serializable Data Only):** Because props cross the network boundary from server to client, they **must be serializable**—strings, numbers, booleans, arrays, and plain JSON-like objects (`{ id: "p001", name: "iPhone 16", price: 79999 }`).
3. **Disallowed Prop Types:** Normal functions, class instances with methods, or live database connections cannot be serialized across this boundary.

---

### Q26. What are the benefits of Server Components? Explain any four benefits. `[3]`

**Answer:**
1. **Smaller Browser JavaScript Bundles:** Server Component code stays on the server; only the compact **RSC payload** is sent, speeding up page loads.
2. **Direct Access to Server Resources:** Can query databases, read server files (`fs`), and call internal services directly inside `async` components without extra API boilerplate.
3. **Stronger Security (Secrets Stay on Server):** Database passwords, secret tokens, and private API keys never leak into client-side JavaScript.
4. **Faster Initial Data Display & SEO:** Data is fetched on the server before sending HTML, avoiding client loading waterfalls and delivering complete content to search engines.

---

### Q27. What are the limitations of Server Components? Explain what they cannot do and why. `[3]`

**Answer:**
Because Server Components run **only on the server** and send no interactive component JavaScript to the browser, they cannot use browser-dependent features:
1. **No React State or Effect Hooks:** `useState`, `useReducer`, and `useEffect` fail because state updates and browser lifecycle effects require client-side JavaScript.
2. **No DOM Event Handlers:** `onClick`, `onChange`, and `onSubmit` cannot attach to server-only code because user interactions happen in the browser.
3. **No Browser APIs:** `window`, `document`, and `localStorage` do not exist in a server environment.
*(Solution: Keep data fetching in the Server Component and move only the interactive leaf widget into a `"use client"` component.)*

---

### Q28. Compare Server Components and Client Components in detail: where they run, data fetching, interactivity, bundle size and access to secrets. Explain how both are used together, including the `children` pattern, with examples. `[6]`

**Answer:**
**1. Overview:**
In the Next.js App Router, every component is a **Server Component by default**; adding `"use client"` at the top of a file opts into a **Client Component boundary**.

**2. Detailed Comparison Table:**
| Aspect | Server Components (Default) | Client Components (`"use client"`) |
| :--- | :--- | :--- |
| **Where They Run** | **Only on the server** | Rendered to HTML on server on initial load, then **hydrated** & executed in browser |
| **Data Fetching** | `async`/`await` directly on server (DB/APIs) | Via `useEffect`, SWR, or props passed from Server Components |
| **Interactivity** | **None** (no `useState`, `onClick`, or browser APIs) | **Full** (`useState`, `useEffect`, `onClick`, `window`, `localStorage`) |
| **Bundle Size** | **Zero component JS** added to client bundle | Adds component + imported modules to browser JS bundle |
| **Access to Secrets** | **Safe** (DB URLs, private API keys stay on server) | **Unsafe** (browser code is visible to users) |

**3. Using Server & Client Components Together (Leaf Pattern):**
Keep pages/parents as Server Components and isolate small interactive controls into Client Components, passing serializable props:
```tsx
// app/products/[id]/page.tsx (Server Component)
import AddToCartButton from "@/components/AddToCartButton";

export default async function ProductPage() {
	const product = await getProduct();
	return (
		<div>
			<h1>{product.name}</h1>
			<AddToCartButton productId={product.id} />
		</div>
	);
}
```
```tsx
// components/AddToCartButton.tsx (Client Component)
"use client";
export default function AddToCartButton({ productId }: { productId: string }) {
	return <button onClick={() => console.log(productId)}>Add to Cart</button>;
}
```

**4. The `children` Composition Pattern:**
When a Client Component wrapper (such as a collapsible panel or layout drawer) needs to wrap server-rendered content without converting that content into client code, pass the Server Component as **`children`**:
```tsx
// Client Component (components/InteractivePanel.tsx)
"use client";
export default function InteractivePanel({ children }: { children: React.ReactNode }) {
	return (
		<div>
			<button onClick={() => alert("Toggled")}>Toggle</button>
			{children}
		</div>
	);
}

// Parent Server Component (app/page.tsx)
<InteractivePanel>
	<ProductDetails /> {/* Remains a Server Component! */}
</InteractivePanel>
```

**5. Conclusion:**
Default to Server Components for data, secrets, and static display; isolate `"use client"` to the smallest interactive leaves and use `children` when wrapping server UI inside client shells.

---

## Rapid-Fire MCQ Arena (Official Bank #74–#93 + Sample Paper)

74. *(Also Sample Paper Q.1 #5)* In the App Router, components are by default:
    - (A) Web Components &nbsp; (B) Client Components &nbsp; (C) Static HTML only &nbsp; (D) Server Components
75. Directive to make a Client Component? → **(A)** `"use browser"` **(B)** `"use strict"` **(C)** `"use client"` **(D)** `"use server"`
76. Where must `"use client"` be placed? → **(A)** Top of file before imports **(B)** Inside return **(C)** End of file **(D)** `next.config.ts`
77. Used **only** in a Client Component? → **(A)** Importing component **(B)** `useState` **(C)** Returning JSX **(D)** `fetch()`
78. Allowed in Server Component but **not** Client Component? → **(A)** `async`/`await` component fetching **(B)** `useState` **(C)** `onClick` **(D)** `useEffect`
79. Where do Server Components run? → **(A)** Service worker **(B)** Only in browser **(C)** Only on the server **(D)** User's device
80. Main benefit of Server Components? → **(A)** Access `window` **(B)** `useState` **(C)** Click events **(D)** Less JavaScript sent to browser
81. Safely uses secret API keys and accesses DB directly? → **(A)** Server Component **(B)** Neither **(C)** Client Component **(D)** Both
82. Browser API usable **only** in a Client Component? → **(A)** `fs` **(B)** `localStorage` **(C)** `cookies()` **(D)** `headers()`
83. When a file has `"use client"`, components it imports: → **(A)** Ignored **(B)** Stay Server Components **(C)** Also become part of client bundle **(D)** Build error
84. Best practice for placing `"use client"`? → **(A)** Every file **(B)** Only `page.tsx` **(C)** Root layout **(D)** As low in component tree as possible, only on interactive parts
85. Data passable as props from Server → Client Component? → **(A)** Normal functions **(B)** Class instances with methods **(C)** Serializable data (strings, numbers, plain objects) **(D)** DB connections
86. How can a Server Component be rendered inside a Client Component? → **(A)** `useEffect` **(B)** Passing as `children` or another prop **(C)** Direct import inside client file **(D)** Impossible
87. What is hydration? → **(A)** Compressing images **(B)** Caching data **(C)** HTML to JSON **(D)** Attaching JS & event handlers to server-rendered HTML in browser
88. An "Add to Cart" button with `onClick` should be a: → **(A)** Client Component **(B)** Route Handler **(C)** Layout **(D)** Server Component
89. Product details page only displaying DB data should be a: → **(A)** Client Component **(B)** Route Handler **(C)** Server Component **(D)** Proxy
90. Package causing build error if server-only code is imported in Client Component? → **(A)** `server-only` **(B)** `next/server` **(C)** `use-server` **(D)** `client-only`
91. How are Client Components rendered on first page load? → **(A)** Build time only **(B)** Server only **(C)** Browser only **(D)** Rendered to HTML on server, then hydrated in browser
92. What is the RSC payload? → **(A)** Image format **(B)** Compact data format describing rendered Server Components sent to browser **(C)** Cookie **(D)** CSS file
93. Can a Server Component use an `onClick` handler? → **(A)** Yes in `async` **(B)** Yes in layouts **(C)** Always **(D)** No, event handlers need a Client Component

<details>
<summary><strong>Check Answer Key (#74–#93)</strong></summary>

74. **(D)** &nbsp; 75. **(C)** &nbsp; 76. **(A)** &nbsp; 77. **(B)** &nbsp; 78. **(A)** &nbsp; 79. **(C)** &nbsp; 80. **(D)** &nbsp; 81. **(A)** &nbsp; 82. **(B)** &nbsp; 83. **(C)**
84. **(D)** &nbsp; 85. **(C)** &nbsp; 86. **(B)** &nbsp; 87. **(D)** &nbsp; 88. **(A)** &nbsp; 89. **(C)** &nbsp; 90. **(A)** &nbsp; 91. **(D)** &nbsp; 92. **(B)** &nbsp; 93. **(D)**

</details>

---

## 60-Second Memory Cheat Sheet

- **Default = Server Component** (`async`/`await`, DB, secrets, 0 client JS, sends **RSC Payload**).
- **`"use client"`** = top of file before imports → creates client boundary (push down to interactive leaves!).
- **Props Server → Client:** Must be **serializable**.
- **Server inside Client:** Pass via **`children`** prop!
- **Hydration** = attaching JS/listeners to server HTML in browser.
- **`server-only`** = protects server modules from accidental client import.
