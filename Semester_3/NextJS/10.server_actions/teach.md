# Module 10: Server Actions — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + React 19 + Zod
> **Exam Priority:** Critical (Covers **QB Q.60–Q.66**, **Sample Paper Q.4(c)**, **MCQs #179–#197**)

---

## The Big Idea in 30 Seconds

Normally, submitting a form looks like:
`Client Component → fetch("/api/todos", { method: "POST", body: ... }) → Route Handler → Database`.

**Server Actions** let you skip writing manual `fetch()` + API glue code for internal app mutations! You write an `async` server function marked **`"use server"`** and plug it straight into `<form action={myAction}>`:

```text
<form action={createTodo}> ──(POST automatically)──► Server Action ("use server")
                                                            │
      ┌─────────────────────────────────────────────────────┘
      ▼
1. Authenticate & Authorize (Who are you? Allowed?)
2. Validate Input (Zod safeParse — NEVER trust FormData!)
3. Perform DB Mutation (Create / Update / Delete)
4. Revalidate Cache (revalidatePath / revalidateTag)
5. Return { errors / success } OR redirect("/products")
```

> **Progressive Enhancement Bonus:** `<form action={...}>` works **even before client JavaScript finishes loading**! (MCQ #191!)

---

## 1. Two Ways to Write `"use server"`

1. **Top of a dedicated file (e.g., `actions.ts`)** → Every exported `async` function becomes a Server Action (can be imported into both Server and Client Components!).
2. **Inline inside a function** (only inside a Server Component) → Marks just that function as a Server Action.

```tsx
// app/actions.ts
"use server";

export async function createProduct(formData: FormData) { ... }
export async function deleteProduct(id: string) { ... }
```

*(Note: A Client Component **cannot** define an inline `"use server"` function—it must import it from a `"use server"` file!)*

---

## 2. `useActionState` (React 19) — Form Errors + Pending State

Imported from **`"react"`**, `useActionState` connects a Server Action's returned result to your UI:

```tsx
const [state, formAction, pending] = useActionState(createUser, initialState);
```

```tsx
// app/actions.ts
"use server";
import { z } from "zod";
import { revalidatePath } from "next/cache";

const schema = z.object({
	name: z.string().trim().min(1, "Name is required"),
	price: z.coerce.number().positive("Price must be > 0"), // FormData strings → number!
});

export type FormState = { error?: string; success?: boolean };

export async function createProduct(prevState: FormState, formData: FormData): Promise<FormState> {
	// 1. Check auth & role first!
	// 2. Validate FormData:
	const result = schema.safeParse({
		name: formData.get("name"),
		price: formData.get("price"),
	});
	if (!result.success) return { error: "Invalid product input" };

	// 3. Save to DB...
	revalidatePath("/products");
	return { success: true };
}
```

```tsx
// components/ProductForm.tsx
"use client";
import { useActionState } from "react";
import { createProduct } from "@/app/actions";

export default function ProductForm() {
	const [state, formAction, pending] = useActionState(createProduct, {});

	return (
		<form action={formAction}>
			<input name="name" required />
			<input name="price" type="number" required />
			{state.error && <p role="alert">{state.error}</p>}
			{state.success && <p>Product saved!</p>}
			<button type="submit" disabled={pending}>
				{pending ? "Saving..." : "Save"}
			</button>
		</form>
	);
}
```

---

## 3. Extra Tricks Exam Papers Love Testing!

1. **Passing extra arguments (like `productId`) with `.bind()`:**
   ```tsx
   const deleteWithId = deleteProduct.bind(null, product.id);
   // <form action={deleteWithId}><button>Delete</button></form>
   ```
2. **Calling outside a `<form>` (e.g., Like button):**
   `<button onClick={() => likePost(postId)}>Like</button>` (Server Action still gets called via `POST`, and MUST check auth/validation!).
3. **Expected Errors vs. Unexpected Errors (Sample Paper Q.4(c)!):**
   - **Expected errors** (missing field, email already exists, unauthorized) → **Return** a safe object like `{ error: "Email already exists" }` so UI renders cleanly without crashing!
   - **Unexpected errors** (DB outage, coding bug) → Caught by nearest **`error.tsx`** and logged on server (NEVER send raw DB stack traces to browser!).
4. **Never put `redirect()` inside `try/catch`!** `redirect()` throws a special internal Next.js error—wrapping it in `try/catch` swallows the redirect!

---

## Exam Trap Alerts!

- **Trap 1:** *"Server Actions are private internal functions that cannot be called directly from outside."* → **FALSE!** Under the hood, Server Actions create **`POST` endpoints** that can be invoked directly—always check **authentication, authorization, and Zod validation** inside them!
- **Trap 2:** *"FormData automatically turns `<input type='number'>` into a JS `number`."* → **FALSE!** `formData.get("price")` returns a **string**—use **`z.coerce.number()`**!
- **Trap 3:** *"Where is `useActionState` imported from?"* → **`"react"`** (NOT `react-dom` and NOT `next/navigation`!).
- **Trap 4:** *"Does hiding the Delete button in the UI secure `deleteProduct`?"* → **NO!** The Server Action itself must verify `session` & `role === "admin"`.

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q60. What are Server Actions? Explain with a simple example of adding a todo item. `[3]`

**Answer:**
1. **Definition:** A **Server Action** is an `async` function marked with **`"use server"`** that executes securely on the server and can be invoked directly via a `<form action={...}>` (using a `POST` request) or Client Component event handlers, avoiding manual `fetch()` API boilerplate for internal app mutations.
2. **Example (Adding a Todo Item):**
   ```tsx
   // app/actions.ts
   "use server";
   import { revalidatePath } from "next/cache";

   export async function addTodo(formData: FormData) {
   	const title = String(formData.get("title") ?? "").trim();
   	if (!title) return;
   	// await db.todo.create({ data: { title } });
   	revalidatePath("/todos");
   }
   ```
   ```tsx
   // app/todos/page.tsx
   import { addTodo } from "@/app/actions";

   export default function TodosPage() {
   	return (
   		<form action={addTodo}>
   			<input name="title" placeholder="New todo" required />
   			<button type="submit">Add Todo</button>
   		</form>
   	);
   }
   ```

---

### Q61. Why must a Server Action validate its data and check authentication, even when it is called only from your own form? `[3]`

**Answer:**
1. **Public HTTP `POST` Surface:** Next.js exposes every Server Action as a reachable server endpoint. Any user or script can craft a direct `POST` request bypassing your React UI and client validation completely.
2. **UI Guards Are Not Security:** Hiding a "Delete" button or protecting a page layout only hides UI—it does not stop someone from invoking the action directly.
3. **Required Order Inside Every Sensitive Server Action:**
   `Authenticate (Who is the user?) → Authorize (Is this role/owner allowed?) → Validate input (Zod safeParse) → Mutate DB`.

---

### Q62. How do you refresh data and redirect the user after a Server Action completes successfully? Explain with an example. `[3]`

**Answer:**
1. **Refreshing Cached Data:** Call **`revalidatePath("/products")`** (or `revalidateTag("products", "max")`) from `"next/cache"` so stale cached routes/data update right after the mutation.
2. **Redirecting After Success:** Call **`redirect("/products")`** from `"next/navigation"` **outside** any `try/catch` block (because `redirect()` works by throwing an internal Next.js signal).
3. **Example:**
   ```tsx
   "use server";
   import { revalidatePath } from "next/cache";
   import { redirect } from "next/navigation";

   export async function createProduct(formData: FormData) {
   	// 1. Auth, validate & insert into DB...
   	revalidatePath("/products"); // Refresh list cache
   	redirect("/products");       // Navigate after mutation
   }
   ```

---

### Q63. What is the difference between expected errors and unexpected errors in Server Actions? Explain how each should be handled, with examples. `[3]`

**Answer:**
| Type | Meaning | How to Handle | Example |
| :--- | :--- | :--- | :--- |
| **Expected Errors** | Predictable validation or business-rule outcomes (blank email, duplicate account, forbidden edit) | **Return** a serializable, user-safe object so `useActionState` renders helpful UI feedback without crashing | `return { error: "Email is already registered" };` |
| **Unexpected Errors** | Unanticipated server bugs or infrastructure failures (DB crash, network failure) | Log on server and let nearest **`error.tsx`** boundary show safe fallback UI—never leak sensitive DB errors/stack traces to users | Uncaught DB failure caught by `error.tsx` |

---

### Q64. How can a Server Action be called outside a form, for example from a button click? Explain with an example. `[3]`

**Answer:**
1. **Mechanism:** Define the Server Action in a separate file with `"use server"` at the top, import it into a `"use client"` component, and call it directly inside an event handler like `onClick` (even passing arguments like `postId`—or via `.bind()` in forms).
2. **Example (Like Button):**
   ```tsx
   // app/actions.ts
   "use server";
   export async function likePost(postId: string) {
   	// Authenticate user, validate postId, increment like in DB
   	return { success: true };
   }
   ```
   ```tsx
   // components/LikeButton.tsx
   "use client";
   import { likePost } from "@/app/actions";

   export function LikeButton({ postId }: { postId: string }) {
   	return <button type="button" onClick={() => likePost(postId)}>Like</button>;
   }
   ```

---

### Q65. ⭐ What are Server Actions? Explain the following with examples: the `"use server"` directive, using a Server Action with a `<form>`, validating form data inside the action, showing errors and a pending state using `useActionState`, and revalidating data and redirecting the user after a successful change. `[6]`

**Answer:**
**1. What Are Server Actions?**
Server Actions are `async` server-side functions invoked via `POST` from `<form>` elements or Client Components to perform database mutations without writing separate API fetch wrappers.

**2. `"use server"` Directive (File-level vs. Inline):**
- Top of file (`"use server";`): marks all exported functions in that module as Server Actions (required when imported by Client Components).
- Inside function (`async function add() { "use server"; ... }`): marks a single inline action inside a Server Component.

**3. Form + Server-Side Validation + Revalidation + Redirect:**
```tsx
// app/actions.ts
"use server";
import { z } from "zod";
import { revalidatePath } from "next/cache";
import { redirect } from "next/navigation";

const productSchema = z.object({
	name: z.string().trim().min(1, "Name is required"),
	price: z.coerce.number().positive("Price must be > 0"),
});

export type ProductState = { error?: string };

export async function createProduct(prevState: ProductState, formData: FormData): Promise<ProductState> {
	const parsed = productSchema.safeParse({
		name: formData.get("name"),
		price: formData.get("price"),
	});
	if (!parsed.success) return { error: "Please check product name and price." };

	// Save parsed.data to DB...
	revalidatePath("/products"); // Refresh cached list
	redirect("/products");       // Must be outside try/catch!
}
```

**4. Showing Errors & Pending State with `useActionState`:**
```tsx
// components/CreateProductForm.tsx
"use client";
import { useActionState } from "react";
import { createProduct } from "@/app/actions";

export default function CreateProductForm() {
	const [state, formAction, pending] = useActionState(createProduct, {});

	return (
		<form action={formAction}>
			<input name="name" placeholder="Name" required />
			<input name="price" type="number" placeholder="Price" required />
			{state.error && <p role="alert">{state.error}</p>}
			<button type="submit" disabled={pending}>
				{pending ? "Saving..." : "Create Product"}
			</button>
		</form>
	);
}
```
`useActionState` returns `[state, formAction, pending]`—displaying server validation errors from `state` and disabling the submit button while `pending` is `true`.

---

### Q66. ⭐ Explain with examples how Server Actions are used to create, update and delete data, how they return success and error results, and the difference between expected errors and unexpected errors. `[6]` *(Matches Sample Paper Q.4(c)!)*

**Answer:**
**1. Overview (CRUD Mutations via Server Actions):**
Server Actions (`"use server"`) handle Create, Update, and Delete mutations directly on the server. Every mutation must **authenticate → authorize → validate → mutate → revalidate**.

**2. Create, Update, and Delete Examples (Returning Structured Results):**
```tsx
// app/products/actions.ts
"use server";
import { z } from "zod";
import { revalidatePath } from "next/cache";

const schema = z.object({
	name: z.string().trim().min(1, "Name is required"),
	price: z.coerce.number().positive("Price must be greater than zero"),
});

// CREATE
export async function createProduct(formData: FormData) {
	const parsed = schema.safeParse({ name: formData.get("name"), price: formData.get("price") });
	if (!parsed.success) return { ok: false, error: "Invalid product input" };
	// await db.product.create({ data: parsed.data });
	revalidatePath("/products");
	return { ok: true, message: "Product created!" };
}

// UPDATE (receives id + price or bound FormData)
export async function updateProductPrice(id: string, price: number) {
	if (price <= 0) return { ok: false, error: "Price must be positive" };
	// await db.product.update({ where: { id }, data: { price } });
	revalidatePath("/products");
	revalidatePath(`/products/${id}`);
	return { ok: true, message: "Price updated!" };
}

// DELETE (often bound with .bind(null, product.id))
export async function deleteProduct(id: string) {
	// Verify admin authorization first!
	// await db.product.delete({ where: { id } });
	revalidatePath("/products");
	return { ok: true, message: "Product deleted!" };
}
```
```tsx
// Passing extra argument in a form using .bind():
const deleteWithId = deleteProduct.bind(null, product.id);
// <form action={deleteWithId}><button type="submit">Delete</button></form>
```

**3. Returning Success & Error Results:**
Always return **plain serializable objects** (`{ ok: true, message }` or `{ ok: false, errors: { name: "..." } }`) so `useActionState` can show field-level or form-level feedback cleanly without leaking internal secrets or DB details.

**4. Expected Errors vs. Unexpected Errors:**
| Criterion | Expected Errors | Unexpected Errors |
| :--- | :--- | :--- |
| **Examples** | Invalid input, missing field, duplicate email, record not found, unauthorized role | Database server crash, uncaught null reference, network failure |
| **Handling** | **Return** a safe error object (`{ ok: false, error: "..." }`) for UI display | Log securely on server and let nearest **`error.tsx`** boundary display safe fallback UI |
| **Security Rule** | Helpful message, no internal secrets | Never expose raw database stack traces to the client; keep `redirect()` outside `try/catch` |

---

## Rapid-Fire MCQ Arena (Official Bank #179–#197)

179. Directive marking a function as a Server Action? → **(A)** `"use strict"` **(B)** `"use action"` **(C)** `"use server"` **(D)** `"use client"`
180. Hook showing errors and pending state for a form using a Server Action? → **(A)** `useState` **(B)** `useActionState` **(C)** `useEffect` **(D)** `useRouter`
181. Where do Server Actions run? → **(A)** On the server **(B)** Service worker **(C)** CDN **(D)** Browser
182. How is a Server Action connected to a form? → **(A)** `href` **(B)** `<form action={createTodo}>` **(C)** `method` **(D)** `onSubmit`
183. What does a Server Action receive when used as form action? → **(A)** JSON string **(B)** `Request` **(C)** `Response` **(D)** `FormData` object
184. `useActionState` is imported from: → **(A)** `next/navigation` **(B)** `next/form` **(C)** `react` **(D)** `next/server`
185. Hook giving pending status of the `<form>` it sits inside? → **(A)** `useParams` **(B)** `useFormStatus` **(C)** `useEffect` **(D)** `useRouter`
186. HTTP method used to call a Server Action? → **(A)** `DELETE` **(B)** `GET` **(C)** `POST` **(D)** `PUT`
187. `"use server"` at top of a file makes: → **(A)** Browser only **(B)** Ignored **(C)** Route Handler **(D)** Every exported function in file a Server Action
188. JS method used to pass an extra arg (like product id) to a Server Action? → **(A)** `bind()` **(B)** `filter()` **(C)** `map()` **(D)** `reduce()`
189. Function refreshing cached page data after Server Action mutation? → **(A)** `useEffect()` **(B)** `revalidatePath()` **(C)** `notFound()` **(D)** `router.push()`
190. Function sending user to another page after Server Action succeeds? → **(A)** `redirect()` **(B)** `useRouter()` **(C)** `revalidateTag()` **(D)** `notFound()`
191. What is progressive enhancement in Server Actions? → **(A)** Faster over time **(B)** JS required **(C)** Mobile only **(D)** Forms keep working even before JavaScript loads
192. Why must a Server Action validate input & check auth? → **(A)** Private **(B)** Browser validates **(C)** Server Actions are public endpoints callable directly **(D)** Auto-validated
193. How should expected errors (invalid input) be handled? → **(A)** Return them as values `{ error: "..." }` **(B)** Throw **(C)** Ignore **(D)** Console only
194. Which file handles unexpected errors thrown inside a Server Action? → **(A)** `loading.tsx` **(B)** `route.ts` **(C)** `not-found.tsx` **(D)** Nearest `error.tsx`
195. Server Actions can be called from: → **(A)** `next.config.ts` **(B)** Forms and event handlers in Client Components **(C)** `proxy.ts` **(D)** `route.ts`
196. How can a Client Component use a Server Action? → **(A)** `fetch("/actions")` **(B)** Define inline **(C)** Import from a separate file with `"use server"` at top **(D)** `useEffect`
197. What does `useActionState` return? → **(A)** `[data, error]` **(B)** `[state, formAction, isPending]` **(C)** `[value, setValue]` **(D)** `[loading, refetch]`

<details>
<summary><strong>Check Answer Key (#179–#197)</strong></summary>

179. **(C)** &nbsp; 180. **(B)** &nbsp; 181. **(A)** &nbsp; 182. **(B)** &nbsp; 183. **(D)** &nbsp; 184. **(C)** &nbsp; 185. **(B)** &nbsp; 186. **(C)** &nbsp; 187. **(D)** &nbsp; 188. **(A)**
189. **(B)** &nbsp; 190. **(A)** &nbsp; 191. **(D)** &nbsp; 192. **(C)** &nbsp; 193. **(A)** &nbsp; 194. **(D)** &nbsp; 195. **(B)** &nbsp; 196. **(C)** &nbsp; 197. **(B)**

</details>

---

## 60-Second Memory Cheat Sheet

- **`"use server"`** (top of file or inline in Server Component) → always runs as **`POST`** on server.
- **`useActionState`** (from **`react`**) → `[state, formAction, pending]`.
- **`z.coerce.number()`** converts `FormData` text into numbers before Zod checks.
- **`.bind(null, id)`** passes extra IDs into `<form action={boundFn}>`.
- **Expected errors → return object** | **Unexpected errors → `error.tsx`** | **`redirect()` outside `try/catch`!**
