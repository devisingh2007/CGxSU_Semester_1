# Module 14: State Management — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 + Zustand + TanStack Query
> **Exam Priority:** High (Covers **QB Q.80–Q.84**, **Sample Paper Q.3(b)**, **MCQs #244–#261**)

---

## The Big Idea in 30 Seconds

Putting **all** your app's data inside one giant global store is like carrying your fridge, couch, and bed in your backpack everywhere you go! Next.js splits state cleanly into **3 buckets**:

```text
STATE IN NEXT.JS
├── 1. Local State (useState / useReducer)
│      → Belongs to 1 component (modal open, active tab, search text input)
│
├── 2. Server State (Server Components fetch / TanStack Query)
│      → Owned by backend/DB (products, orders, users, reviews)
│
└── 3. Global Client State (Zustand / Redux Toolkit / Context API)
       → Shared UI/browser state across unrelated Client Components (cart, wishlist, theme)
```

---

## 1. Local vs. Server vs. Global Client State

| State Type | Who Owns It? | Examples | Best Tool |
| :--- | :--- | :--- | :--- |
| **Local State** | Single component | Modal open/closed, dropdown toggle, input text | `useState` |
| **Server State** | Backend / Database | Products list, user orders, reviews | Server Component `fetch` (or **TanStack Query** on client) |
| **Global Client State** | Multiple Client Components | Shopping cart count (Navbar + `/cart`), wishlist, theme | **Zustand** (or Redux Toolkit / Context API to avoid **prop drilling**) |

---

## 2. TanStack Query (Server State on Client)

When Client Components need live refetching, shared query caching (`queryKey`, `queryFn`), loading/error states (`isPending`, `isError`), or invalidation after mutations (`queryClient.invalidateQueries({ queryKey: ["products"] })`), use **TanStack Query** (`useQuery`, `useMutation`).
- **Don't** use TanStack Query for local UI state like opening a modal!
- **Don't** copy backend DB products into Zustand as your source of truth!

---

## 3. Zustand — The Exam Favorite! (Sample Paper Q.3(b)!)

**Zustand** is a tiny, zero-boilerplate global state library for React **Client Components**:
- **`create()`** (from `"zustand"`) builds the store hook—**NO `<Provider>` wrapper required!**
- **`set()`** updates store state; **`get()`** reads current state inside an action.
- **Selectors** (`useCartStore((s) => s.count)`) prevent wasted re-renders—the component only re-renders when `count` changes!

```ts
// lib/stores/cart.store.ts
import { create } from "zustand";

type CartStore = {
	count: number;
	addItem: () => void;
	removeItem: () => void;
};

export const useCartStore = create<CartStore>((set) => ({
	count: 0,
	addItem: () => set((state) => ({ count: state.count + 1 })),
	removeItem: () => set((state) => ({ count: Math.max(0, state.count - 1) })),
}));
```

```tsx
// components/CartButton.tsx (MUST be a Client Component!)
"use client";
import { useCartStore } from "@/lib/stores/cart.store";

export function CartButton() {
	const count = useCartStore((state) => state.count); // Selector!
	const addItem = useCartStore((state) => state.addItem);
	return <button onClick={addItem}>Cart ({count})</button>;
}
```

### Saving Zustand in `localStorage` with `persist` (QB Q.83 & MCQ #245!)
By default, Zustand resets when you refresh the browser! Wrap your store callback in **`persist(..., { name: "cart-storage" })`** from `"zustand/middleware"` to persist automatically in **`localStorage`** (and optionally `devtools()` to inspect in Redux DevTools!).

```ts
import { create } from "zustand";
import { persist } from "zustand/middleware";

export const useCartStore = create(
	persist(
		(set, get) => ({
			items: [] as { id: string; name: string }[],
			addItem: (item: { id: string; name: string }) =>
				set({ items: [...get().items, item] }),
			clearCart: () => set({ items: [] }),
		}),
		{ name: "cart-storage" }, // Saved in localStorage under "cart-storage"
	),
);
```

---

## 4. Zustand vs. Redux Toolkit

| Feature | Zustand | Redux Toolkit |
| :--- | :--- | :--- |
| **Boilerplate & Setup** | Minimal (`create` + `set`) | More structured (slices, reducers, store config) |
| **Provider Required?** | **No** (for standard `create()`) | **Yes** (`<Provider store={store}>`) |
| **Learning Curve** | Simple | Steeper |
| **DevTools** | Supported (`devtools` middleware) | Built-in & strong ecosystem |
| **Best Fit** | Small & medium apps (e.g., cart, wishlist, theme) | Large enterprise apps with complex workflows or existing Redux code |

---

## Exam Trap Alerts!

- **Trap 1:** *"Does Zustand automatically keep state after refreshing the page?"* → **NO!** You need **`persist`** middleware (`localStorage`)! (MCQ #245, #260!)
- **Trap 2:** *"Can a Server Component call `useCartStore()`?"* → **NO!** Zustand stores use React hooks, so only **Client Components** (`"use client"`) can read them! (MCQ #259!)
- **Trap 3:** *"Does Zustand require wrapping `app/layout.tsx` in a Provider?"* → **NO!** (MCQ #249!)
- **Trap 4:** *"Passing props through 5 intermediate components that don't use them"* → Called **prop drilling** (solved by Context API or Zustand). (MCQ #252–#253!)

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q80. ⭐ What is the difference between local state and global state? Explain with examples, and explain why a library such as Zustand is used for global state. `[3]`

**Answer:**
1. **Local State:** Belongs to a single component (or immediate parent/child) using `useState`.
   - *Example:* Search input text, dropdown open/closed state, or a modal toggle.
2. **Global State:** Shared across multiple unrelated components across the app.
   - *Example:* Shopping cart item count shown in both `Navbar` and `/cart`, wishlist items, or UI theme.
3. **Why Zustand Is Used:** Passing shared state manually down many component layers causes **prop drilling**. Zustand solves this cleanly with minimal boilerplate, **no `<Provider>` wrapper**, and selector hooks (`useCartStore(s => s.count)`) so components only re-render when their slice changes.

---

### Q81. ⭐ What is Zustand? Explain how a Zustand store is created and used in a component, with an example such as a theme or counter store. `[3]` *(Matches Sample Paper Q.3(b)!)*

**Answer:**
1. **What Is Zustand?** Zustand is a lightweight React global client-state library using `create()` to define state + actions (`set()`, `get()`) without boilerplate or a Provider wrapper.
2. **Creating a Counter Store (`lib/stores/counter.store.ts`):**
   ```ts
   import { create } from "zustand";

   type CounterStore = {
   	count: number;
   	increment: () => void;
   	decrement: () => void;
   };

   export const useCounterStore = create<CounterStore>((set) => ({
   	count: 0,
   	increment: () => set((state) => ({ count: state.count + 1 })),
   	decrement: () => set((state) => ({ count: state.count - 1 })),
   }));
   ```
3. **Using It in a Client Component:**
   ```tsx
   "use client";
   import { useCounterStore } from "@/lib/stores/counter.store";

   export function CounterWidget() {
   	const count = useCounterStore((state) => state.count);
   	const increment = useCounterStore((state) => state.increment);
   	return <button onClick={increment}>Count: {count}</button>;
   }
   ```

---

### Q82. What is the difference between server state and client state? Give examples of each. `[3]`

**Answer:**
| Aspect | Server State | Client State |
| :--- | :--- | :--- |
| **Ownership** | Owned by the **backend / database** | Owned by the **browser UI** |
| **Characteristics** | Asynchronous, fetched over network, can become stale when DB changes | Synchronous, immediate in browser memory |
| **Managed with** | Server Component `fetch` or TanStack Query (`useQuery`) | `useState` (local) or Zustand (global client) |
| **Examples** | Product catalog, user orders, customer reviews | Dark/light theme, open modal state, shopping cart UI |

---

### Q83. How is Zustand state saved in `localStorage` using the `persist` middleware? Explain with an example of a cart store. `[3]`

**Answer:**
By default, Zustand stores live only in memory and reset on page refresh. Wrapping the store definition with **`persist`** from `"zustand/middleware"` automatically saves and restores state in browser **`localStorage`**:

```ts
// lib/stores/cart.store.ts
import { create } from "zustand";
import { persist } from "zustand/middleware";

type CartItem = { productId: string; name: string; price: number; quantity: number };

type CartStore = {
	items: CartItem[];
	addItem: (item: CartItem) => void;
	clearCart: () => void;
};

export const useCartStore = create<CartStore>()(
	persist(
		(set, get) => ({
			items: [],
			addItem: (item) => set({ items: [...get().items, item] }),
			clearCart: () => set({ items: [] }),
		}),
		{ name: "ecommerce-cart" }, // Key used in localStorage
	),
);
```

---

### Q84. Compare Zustand and Redux Toolkit. When would you choose each one? `[3]`

**Answer:**
| Aspect | Zustand | Redux Toolkit |
| :--- | :--- | :--- |
| **Setup & Boilerplate** | Minimal (`create` + `set`) | More setup (slices, reducers, store config) |
| **Provider Wrapper** | **Not required** | Requires `<Provider>` |
| **Learning Curve** | Simple and fast to adopt | More concepts (`dispatch`, slices, thunks) |
| **When to Choose** | Small-to-medium shared client state (cart, wishlist, UI theme) | Large complex workflows, strict Redux patterns, or existing Redux codebases |

---

## Rapid-Fire MCQ Arena (Official Bank #244–#261)

244. Library commonly used for global client state in Next.js? → **(A)** Zod **(B)** Mongoose **(C)** Zustand **(D)** Axios
245. Zustand middleware saving store data in `localStorage`? → **(A)** `devtools` **(B)** `storage` **(C)** `immer` **(D)** `persist`
246. Function creating a Zustand store? → **(A)** `makeStore` **(B)** `createStore` **(C)** `create` from `zustand` **(D)** `useStore`
247. Function updating state inside a Zustand store? → **(A)** `set` **(B)** `setState` **(C)** `dispatch` **(D)** `update`
248. Function reading current state inside a Zustand action? → **(A)** `read` **(B)** `get` **(C)** `fetch` **(D)** `select`
249. Does Zustand require a Provider component? → **(A)** No **(B)** Always **(C)** Production only **(D)** Layouts only
250. What is local state? → **(A)** DB **(B)** Whole app **(C)** State belonging to single component (`useState`) **(D)** Cookies
251. What is global state? → **(A)** One component **(B)** Env vars **(C)** Server only **(D)** State shared across many components
252. What is prop drilling? → **(A)** Zod props **(B)** Passing props through many component levels that don't need them **(C)** Server fetch **(D)** `localStorage`
253. Built-in React feature helping avoid prop drilling? → **(A)** Context API **(B)** `useRef` **(C)** Fragments **(D)** `useId`
254. Benefit of using a selector with Zustand? → **(A)** Saved in DB **(B)** Component re-renders only when selected slice changes **(C)** Validated **(D)** Server Component
255. Cart items shown in navbar & cart page belong in: → **(A)** Navbar local state **(B)** Route param **(C)** Env var **(D)** Global state
256. Text typed in single-component search input belongs in: → **(A)** Global state **(B)** Env var **(C)** Local state **(D)** Cookie
257. Example of server state? → **(A)** Dark mode **(B)** Input text **(C)** List of products fetched from database **(D)** Modal open
258. Main advantage of Zustand over Redux Toolkit? → **(A)** Replaces DB **(B)** Built into Next.js **(C)** Server only **(D)** Needs much less boilerplate
259. Where can a Zustand store hook be used? → **(A)** Route Handlers **(B)** Client Components **(C)** `proxy.ts` **(D)** Server Components
260. Default storage used by Zustand `persist` middleware? → **(A)** `localStorage` **(B)** Cookies **(C)** `sessionStorage` **(D)** Database
261. What does Zustand `devtools` middleware do? → **(A)** `localStorage` **(B)** Zod **(C)** Connects store to Redux DevTools extension **(D)** Server Component

<details>
<summary><strong>Check Answer Key (#244–#261)</strong></summary>

244. **(C)** &nbsp; 245. **(D)** &nbsp; 246. **(C)** &nbsp; 247. **(A)** &nbsp; 248. **(B)** &nbsp; 249. **(A)** &nbsp; 250. **(C)** &nbsp; 251. **(D)** &nbsp; 252. **(B)** &nbsp; 253. **(A)**
254. **(B)** &nbsp; 255. **(D)** &nbsp; 256. **(C)** &nbsp; 257. **(C)** &nbsp; 258. **(D)** &nbsp; 259. **(B)** &nbsp; 260. **(A)** &nbsp; 261. **(C)**

</details>

---

## 60-Second Memory Cheat Sheet

- **Local (`useState`)** vs **Server (`async` Server Component / TanStack Query)** vs **Global Client (`Zustand`)**.
- **Zustand:** `create((set, get) => ...)` — **No Provider!** Only in **`"use client"`** components.
- **`persist`** = saves in **`localStorage`** | **`devtools`** = Redux DevTools | **Selectors** = prevent wasted re-renders!
