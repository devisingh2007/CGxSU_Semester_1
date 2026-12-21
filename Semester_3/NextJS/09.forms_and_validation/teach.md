# Module 09: Forms & Validation — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 + React 19 + Zod + React Hook Form
> **Exam Priority:** High (Covers **QB Q.53–Q.59**, **Sample Paper Q.1 #8**, **MCQs #158–#178**)

---

## The Big Idea in 30 Seconds

Validation is like **airport security**:
- **Client-side validation (Checking your boarding pass at home):** Super fast and friendly—catches typos *before* you travel (`required`, `type="email"`, React Hook Form + Zod).
- **Server-side validation (Airport scanner at the gate):** **MANDATORY!** Because anyone can open DevTools, Postman, or `curl` and skip your browser checks completely!

```text
User types form → Client Validation (UX speed) → Submit → Server Validation (Security & Truth!)
```

> **Golden Rule:** Client validation = better UX. Server validation = non-negotiable security & correctness. **Use BOTH!**

---

## 1. HTML Forms & Crucial Attributes

| Attribute / API | What It Does | Exam Detail |
| :--- | :--- | :--- |
| **`name`** | Identifies field in `FormData` (`formData.get("email")`) | Forget `name` → field value is **missing** on form submit! |
| **`id` + `htmlFor`** | Connects `<label htmlFor="email">` to `<input id="email">` | Helps screen readers & focuses input when label is clicked |
| **`required`** | Field cannot be empty | Browser check only |
| **`minLength` / `maxLength`** | Min / max text characters | `minLength={8}` (NOT `minChars`!) |
| **`pattern`** | Regex check in HTML | e.g., `pattern="[0-9]{6}"` |
| **`type="email"`** | Checks email format | Enables browser email validation |
| **`event.preventDefault()`** | Used in client `onSubmit` | Stops browser from doing a full page reload |
| **`useFormStatus()`** | Imported from **`react-dom`** | Must live in a **child Client Component inside `<form>`** to read `{ pending }` |

---

## 2. Zod Schema Validation (Sample Paper Q.1 #8!)

**Zod** is a TypeScript-first schema validation library—define rules once, infer TS types, and reuse on both client and server!

```tsx
import { z } from "zod";

const signupSchema = z.object({
	name: z.string().trim().min(2, "Name must be at least 2 characters"),
	email: z.email(), // Zod v4 syntax (Zod v3 uses z.string().email())
	password: z.string().min(8, "Password must be at least 8 characters"),
});

// Auto-generate TypeScript type from schema!
type SignupValues = z.infer<typeof signupSchema>;
```

### `parse()` vs. `safeParse()` (Classic MCQ Trap!)
- **`schema.parse(data)`** → **Throws an error** if invalid.
- **`schema.safeParse(data)`** → **Never throws!** Returns `{ success: true, data }` OR `{ success: false, error }`.

---

## 3. React Hook Form + Zod (`zodResolver`)

When forms get large (10+ inputs, complex errors), combine:
- **React Hook Form** (`useForm`, `register`, `handleSubmit`, `formState: { errors }`) → manages input refs, state & submission.
- **`zodResolver(schema)`** (from **`@hookform/resolvers/zod`**) → plugs your Zod schema right into React Hook Form!

```tsx
"use client";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const loginSchema = z.object({
	email: z.email(),
	password: z.string().min(8, "Min 8 characters"),
});
type LoginValues = z.infer<typeof loginSchema>;

export default function LoginForm() {
	const {
		register,
		handleSubmit,
		formState: { errors },
	} = useForm<LoginValues>({ resolver: zodResolver(loginSchema) });

	return (
		<form onSubmit={handleSubmit((data) => console.log(data))} noValidate>
			<label htmlFor="email">Email</label>
			<input id="email" type="email" {...register("email")} />
			{errors.email && <p role="alert">{errors.email.message}</p>}

			<label htmlFor="password">Password</label>
			<input id="password" type="password" {...register("password")} />
			{errors.password && <p role="alert">{errors.password.message}</p>}

			<button type="submit">Login</button>
		</form>
	);
}
```

---

## 4. Form Accessibility Checklist

1. Connect every `<label htmlFor="email">` to `<input id="email">`.
2. Show **field-level** error messages beside the exact broken field (not just a vague `"Something went wrong"` banner!).
3. Add **`aria-invalid="true"`** and **`aria-describedby="email-error"`** linking the input to `<p id="email-error">`.
4. Never rely **only on red border color** (screen readers & color-blind users miss it!).
5. Show pending/disabled submit button (`Creating...` + `disabled={pending}`) to prevent double-submits.

---

## Exam Trap Alerts!

- **Trap 1:** *"If I validate with Zod + React Hook Form in the browser, do I still need server validation?"* → **YES!** Client validation can always be bypassed via DevTools or direct HTTP requests.
- **Trap 2:** *"Forgetting `name="email"` on `<input>` in a Server Action form."* → **`formData.get("email")` returns `null`!**
- **Trap 3:** *"What does `zod`'s `safeParse()` return?"* → Object with **`success`** boolean (`true`/`false`), NOT `valid` or `ok`!
- **Trap 4:** *"Which package links Zod and React Hook Form?"* → **`@hookform/resolvers`** (`@hookform/resolvers/zod`).

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q53. Why is server-side validation needed even when client-side validation is used? `[3]`

**Answer:**
1. **Client Checks Can Be Bypassed:** Users or attackers can disable JavaScript, edit HTML attributes in browser DevTools, or send raw HTTP requests (`curl`/Postman) directly to the server endpoint without using your UI.
2. **Trust Boundary Protection:** The server must independently verify every value before performing authentication, business rules, database writes, or third-party API calls.
3. **Rule:** Client-side validation improves **user experience** (instant feedback), while server-side validation guarantees **correctness and security**.

---

### Q54. Explain the HTML validation attributes `required`, `minLength`, `maxLength`, `pattern` and `type="email"` with an example form. `[3]`

**Answer:**
HTML attributes provide fast, built-in browser validation without extra JavaScript:
1. **`required`:** Prevents submitting an empty field.
2. **`minLength` / `maxLength`:** Enforce minimum and maximum character lengths.
3. **`pattern`:** Requires the value to match a regular expression.
4. **`type="email"`:** Checks basic email address format.

```tsx
<form>
	<label htmlFor="username">Username</label>
	<input id="username" name="username" minLength={3} maxLength={20} pattern="[A-Za-z0-9]+" required />

	<label htmlFor="email">Email</label>
	<input id="email" name="email" type="email" required />

	<button type="submit">Register</button>
</form>
```

---

### Q55. What is the difference between client-side validation and server-side validation? Give an example of each. `[3]`

**Answer:**
| Aspect | Client-Side Validation | Server-Side Validation |
| :--- | :--- | :--- |
| **Where It Runs** | In the browser | On the server (Server Action / Route Handler) |
| **Purpose** | Instant UX feedback; avoids unnecessary requests | Security & data integrity at the trusted boundary |
| **Bypassable?** | **Yes** | **No** |
| **Example** | `useForm` + `zodResolver` or `minLength={8}` on `<input>` | `signupSchema.safeParse(formDataObj)` inside a `"use server"` action before saving to DB |

---

### Q56. What is React Hook Form? Explain `register`, `handleSubmit` and `formState.errors` with an example of a login form. `[3]`

**Answer:**
**React Hook Form** is a lightweight React library for managing form inputs, submission, and validation errors cleanly:
- **`register("email", rules)`:** Connects an HTML input to React Hook Form and attaches validation rules.
- **`handleSubmit(onSubmit)`:** Runs validation on all fields and invokes `onSubmit(data)` only when valid.
- **`formState.errors`:** Object holding field-specific error messages (`errors.email?.message`).

```tsx
"use client";
import { useForm } from "react-hook-form";

type LoginValues = { email: string; password: string };

export default function LoginForm() {
	const { register, handleSubmit, formState: { errors } } = useForm<LoginValues>();
	const onSubmit = (data: LoginValues) => console.log(data);

	return (
		<form onSubmit={handleSubmit(onSubmit)}>
			<input type="email" {...register("email", { required: "Email is required" })} />
			{errors.email && <p role="alert">{errors.email.message}</p>}
			<input type="password" {...register("password", { required: "Password is required" })} />
			{errors.password && <p role="alert">{errors.password.message}</p>}
			<button type="submit">Login</button>
		</form>
	);
}
```

---

### Q57. Why is accessibility important in forms? Explain how to make a form accessible, with an example. `[3]`

**Answer:**
1. **Why It Matters:** Accessible forms work smoothly for keyboard-only users and assistive technologies like screen readers, preventing confusion for all users.
2. **How to Make Forms Accessible:**
   - Bind every `<label htmlFor="...">` to its input's `id`.
   - Use semantic types (`type="email"`, `type="password"`) and `name` attributes.
   - Connect error text using `aria-invalid="true"` and `aria-describedby` (never rely only on red color!).
3. **Example:**
   ```tsx
   <label htmlFor="email">Email</label>
   <input id="email" name="email" type="email" aria-invalid="true" aria-describedby="email-error" />
   <p id="email-error" role="alert">Please enter a valid email address.</p>
   ```

---

### Q58. What is Zod? Explain how to create a Zod schema for a registration form (name, email, password), how the data is validated, and how errors are shown to the user. Also explain how React Hook Form is used with Zod, with examples. `[6]`

**Answer:**
**1. What Is Zod?**
**Zod** is a TypeScript-first schema validation library that centralizes validation rules, generates TypeScript types (`z.infer`), and works identically on both client and server.

**2. Creating & Validating a Registration Schema:**
```tsx
import { z } from "zod";

const registerSchema = z.object({
	name: z.string().trim().min(2, "Name must be at least 2 characters"),
	email: z.email(), // Zod v4 (v3 uses z.string().email())
	password: z.string().min(8, "Password must be at least 8 characters"),
});

type RegisterValues = z.infer<typeof registerSchema>;

// Validate safely without throwing:
const result = registerSchema.safeParse({ name: "A", email: "bad", password: "123" });
if (!result.success) {
	console.log(result.error); // Structured field errors
}
```

**3. Integrating React Hook Form with Zod (`zodResolver`):**
```tsx
"use client";
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";

export default function RegisterForm() {
	const { register, handleSubmit, formState: { errors } } = useForm<RegisterValues>({
		resolver: zodResolver(registerSchema),
	});

	return (
		<form onSubmit={handleSubmit((data) => console.log(data))} noValidate>
			<label htmlFor="name">Name</label>
			<input id="name" {...register("name")} />
			{errors.name && <p role="alert">{errors.name.message}</p>}

			<label htmlFor="email">Email</label>
			<input id="email" type="email" {...register("email")} />
			{errors.email && <p role="alert">{errors.email.message}</p>}

			<label htmlFor="password">Password</label>
			<input id="password" type="password" {...register("password")} />
			{errors.password && <p role="alert">{errors.password.message}</p>}

			<button type="submit">Register</button>
		</form>
	);
}
```
Here, `zodResolver(registerSchema)` feeds Zod's structured messages directly into `formState.errors` so each invalid field displays an actionable error right beside it. *(Always re-validate with the same Zod schema on the server!)*

---

### Q59. Explain form handling and validation in Next.js with examples. Cover HTML forms, client-side and server-side validation, showing error messages, and handling submission states such as loading and success. `[6]`

**Answer:**
**1. Flow Diagram:**
`User Input → Client Validation (HTML / React Hook Form + Zod) → Submit → Pending State (useFormStatus) → Server Validation (Zod safeParse) → Field Errors or Success UI`

**2. HTML Forms & `name` Attribute:**
Next.js forms use `<form>`, `<label htmlFor="...">`, `<input name="..." />`, and `<button type="submit">`. Every submitted input **must** have a `name` attribute so `formData.get("email")` can read it.

**3. Client-Side + Server-Side Validation:**
- **Client-side:** HTML attributes (`required`, `minLength={8}`, `type="email"`) or `React Hook Form + Zod` give instant pre-submit feedback.
- **Server-side:** Inside a Server Action (`<form action={createUser}>`), validate again using `schema.safeParse(...)` because browser validation can always be bypassed.

**4. Actionable Error Messages & Accessibility:**
Show field-level errors directly beside each field using `aria-invalid` and `aria-describedby` rather than only a generic `"Something went wrong"` banner.

**5. Handling Loading (`useFormStatus`) & Success States:**
```tsx
"use client";
import { useFormStatus } from "react-dom";

export function SubmitButton() {
	const { pending } = useFormStatus();
	return (
		<button type="submit" disabled={pending}>
			{pending ? "Creating..." : "Create Account"}
		</button>
	);
}
```
Disabling the button during `pending` prevents duplicate clicks, and `useActionState` displays returned `{ errors }` or `{ success: true }` cleanly after completion.

---

## Rapid-Fire MCQ Arena (Official Bank #158–#178 + Sample Paper)

158. Zod method validating data & returning result **without throwing**? → **(A)** `check()` **(B)** `safeParse()` **(C)** `validate()` **(D)** `parse()`
159. *(Also Sample Paper Q.1 #8)* Library commonly used with Next.js to define schema & validate forms? → **(A)** Zod **(B)** Lodash **(C)** Axios **(D)** Express
160. What does Zod's `parse()` do when data is invalid? → **(A)** `null` **(B)** Ignores **(C)** `false` **(D)** Throws an error
161. How is an object schema created in Zod? → **(A)** `z.model` **(B)** `z.object({ ... })` **(C)** `z.schema` **(D)** `z.form`
162. Get TypeScript type from Zod schema? → **(A)** `z.infer<typeof schema>` **(B)** `typeof schema.type` **(C)** `z.type()` **(D)** `toType()`
163. Property of `safeParse()` result telling if passed? → **(A)** `ok` **(B)** `valid` **(C)** `success` **(D)** `passed`
164. HTML attribute making a field mandatory? → **(A)** `needed` **(B)** `validate` **(C)** `mandatory` **(D)** `required`
165. HTML attribute for minimum characters in text field? → **(A)** `size` **(B)** `minChars` **(C)** `minLength` **(D)** `min`
166. HTML attribute checking regex pattern? → **(A)** `format` **(B)** `pattern` **(C)** `regex` **(D)** `match`
167. Input type for email format? → **(A)** `address` **(B)** `text` **(C)** `mail` **(D)** `type="email"`
168. Why is server-side validation needed even with client validation? → **(A)** Client-side validation can be bypassed **(B)** HTML requires **(C)** Styling **(D)** Faster
169. Hook creating a form in React Hook Form? → **(A)** `useForm` **(B)** `useFormState` **(C)** `useInput` **(D)** `useValidation`
170. React Hook Form function connecting an input field? → **(A)** `attach` **(B)** `bind` **(C)** `register` **(D)** `connect`
171. React Hook Form function validating before submit handler? → **(A)** `submitForm` **(B)** `handleSubmit` **(C)** `onSubmit` **(D)** `validateForm`
172. Where React Hook Form stores validation errors? → **(A)** `useErrors()` **(B)** `form.messages` **(C)** `errors.list` **(D)** `formState.errors`
173. Package connecting Zod schema to React Hook Form? → **(A)** `@hookform/resolvers` **(B)** `react-zod` **(C)** `zod-form` **(D)** `next/form`
174. How to read `email` field from `FormData`? → **(A)** `read` **(B)** `["email"]` **(C)** `.email` **(D)** `formData.get("email")`
175. What does `htmlFor` on `<label>` do? → **(A)** Validates **(B)** Styles **(C)** Connects label to input for screen readers **(D)** Submits
176. Zod schema requiring string ≥ 8 chars? → **(A)** `max(8)` **(B)** `z.string().min(8)` **(C)** `z.min(8)` **(D)** `length(8)`
177. What does `event.preventDefault()` do in `onSubmit`? → **(A)** Validates **(B)** Double submits **(C)** Clears **(D)** Stops browser from reloading page
178. What is a controlled input in React? → **(A)** An input whose value is stored in React state **(B)** Server only **(C)** No `name` **(D)** Read-only

<details>
<summary><strong>Check Answer Key (#158–#178)</strong></summary>

158. **(B)** &nbsp; 159. **(A)** &nbsp; 160. **(D)** &nbsp; 161. **(B)** &nbsp; 162. **(A)** &nbsp; 163. **(C)** &nbsp; 164. **(D)** &nbsp; 165. **(C)** &nbsp; 166. **(B)** &nbsp; 167. **(D)** &nbsp; 168. **(A)**
169. **(A)** &nbsp; 170. **(C)** &nbsp; 171. **(B)** &nbsp; 172. **(D)** &nbsp; 173. **(A)** &nbsp; 174. **(D)** &nbsp; 175. **(C)** &nbsp; 176. **(B)** &nbsp; 177. **(D)** &nbsp; 178. **(A)**

</details>

---

## 60-Second Memory Cheat Sheet

- **Client validation = UX | Server validation = Security** (browser checks can always be bypassed!).
- **`name`** attribute required for `formData.get("...")`.
- **Zod:** `z.object(...)`, `z.infer<typeof schema>`, **`safeParse()`** (no throw, returns `{ success, data/error }`), **`parse()`** (throws).
- **React Hook Form:** `useForm`, `register`, `handleSubmit`, `formState.errors` + `zodResolver` (`@hookform/resolvers/zod`).
- **`useFormStatus()`** (from `react-dom`) reads `{ pending }` inside child submit button.
