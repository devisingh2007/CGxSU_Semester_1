# Module 11: Backend & API Route Handlers — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + TypeScript + Zod
> **Exam Priority:** Critical (Covers **QB Q.67–Q.74**, **Sample Paper Q.1 #9 & Q.4(c) OR**, **MCQs #198–#222**)

---

## The Big Idea in 30 Seconds

If you know **Express.js**, you already understand 80% of Next.js Route Handlers—only **two things change**:
1. Instead of one Express router branching on `req.method`, an App Router **`route.ts`** file exports **named functions per HTTP verb** (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
2. Instead of Express `(req, res)`, App Router Route Handlers use **Web Platform `Request` / `Response`** (or `NextRequest` / **`NextResponse.json()`** from `next/server`)!

```text
app/api/products/
├── route.ts          → GET /api/products, POST /api/products
└── [id]/
    └── route.ts      → GET / PUT / PATCH / DELETE /api/products/123
```

---

## 1. Express / Pages Router vs. App Router Route Handlers

| Concept | Express / Pages Router (`pages/api/*.ts`) | App Router (`app/api/*/route.ts`) |
| :--- | :--- | :--- |
| **Method Routing** | `if (req.method === "GET")` | Named exports: `export async function GET()` |
| **JSON Body** | `req.body` (already parsed) | **`await request.json()`** |
| **Query Params** | `req.query.q` | **`new URL(request.url).searchParams.get("q")`** (or `request.nextUrl.searchParams.get("q")` with `NextRequest`) |
| **Route Params (`[id]`)** | `req.query.id` | **`const { id } = await context.params`** *(Promise in Next.js 15/16!)* |
| **Headers** | `req.headers.authorization` | **`request.headers.get("authorization")`** |
| **JSON Response** | `res.status(201).json(data)` | **`NextResponse.json(data, { status: 201 })`** (from `"next/server"`) or `Response.json(data, { status: 201 })` |
| **Empty 204 Response** | `res.status(204).end()` | `new Response(null, { status: 204 })` |

---

## 2. HTTP Methods & Status Codes (Must-Know Exam Tables!)

### HTTP Methods
- **`GET`** → Read/fetch resources
- **`POST`** → Create a new resource
- **`PUT`** → Replace the **entire** resource
- **`PATCH`** → **Partially** update only specific fields
- **`DELETE`** → Remove a resource

### HTTP Status Codes (MCQs #200, #208–#214, #221!)
| Code | Meaning | When to Return It |
| :--- | :--- | :--- |
| **`200`** | OK | Successful `GET`, `PUT`, or `PATCH` |
| **`201`** | Created | Successful `POST` that creates a new record |
| **`204`** | No Content | Successful `DELETE` returning no body |
| **`400`** | Bad Request | Invalid JSON or failed Zod validation |
| **`401`** | Unauthorized | User is **not logged in** (not authenticated) |
| **`403`** | Forbidden | User **is logged in**, but lacks permission/role |
| **`404`** | Not Found | Requested ID/resource does not exist |
| **`405`** | Method Not Allowed | Auto-returned by Next.js if HTTP method isn't exported in `route.ts` |
| **`409`** | Conflict | Duplicate resource (e.g., email already registered) |
| **`500`** | Internal Server Error | Unexpected server or database crash |

---

## 3. Server Actions vs. Route Handlers (When to Use Which?)

```text
Only your Next.js UI submits a form/mutation?  → Server Action ("use server")
Mobile app / third-party / webhook / REST API?  → Route Handler (app/api/*/route.ts)
```

> **Pro Architecture Tip:** Never duplicate business logic! Put shared validation & DB work inside **`lib/services/product.service.ts`** and call that service from **both** Server Actions and Route Handlers!

```text
Next.js UI Form ──► Server Action ──┐
                                    ├──► lib/services/product.service.ts ──► Database
Mobile / External ─► Route Handler ─┘
```

---

## Exam Trap Alerts!

- **Trap 1:** *"Can `page.tsx` and `route.ts` sit in the same folder?"* → **NO!** They conflict (both handle requests to that URL)! (MCQ #207!)
- **Trap 2:** *"Reading `context.params.id` directly without `await` in Next.js 16."* → **BUG!** `context.params` is a **Promise**: `const { id } = await context.params;`!
- **Trap 3:** *"`401` vs `403` confusion:"* → **`401`** = Not authenticated (Who are you?); **`403`** = Authenticated, but not allowed (Wrong role!).
- **Trap 4:** *"`PUT` vs `PATCH`:"* → **`PUT`** replaces the whole object; **`PATCH`** updates only specific fields!
- **Trap 5:** *"Where is `NextResponse` imported from?"* → **`"next/server"`** (NOT `next/navigation` or `next/response`!).

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q67. What is a Route Handler? How is it different from a Server Action? `[3]`

**Answer:**
1. **Route Handler:** An App Router backend file named **`route.ts`** (e.g., `app/api/products/route.ts`) that exports HTTP method functions (`GET`, `POST`, `PATCH`, `DELETE`) using Web `Request`/`Response` or `NextRequest`/`NextResponse` to expose REST API endpoints.
2. **Key Differences from a Server Action:**
   - **Purpose:** Route Handlers build **public/standard HTTP APIs** usable by browsers, mobile apps, and external webhooks; Server Actions (`"use server"`) are server functions called directly from **Next.js UI forms and events** (always over `POST`).
   - **Response Format:** Route Handlers explicitly return HTTP `Response`/`NextResponse.json()` with status codes (`200`, `201`, `404`), whereas Server Actions return plain serializable values or `redirect()`.

---

### Q68. When should you use a Route Handler instead of a Server Action? Explain with three examples. `[3]`

**Answer:**
Use a **Route Handler** whenever an explicit HTTP endpoint is needed outside your Next.js React components:
1. **Mobile App or Separate Frontend:** An iOS/Android app or external SPA needs `GET /api/products` or `POST /api/orders`.
2. **Third-Party Webhooks:** External services (such as payment gateways like Stripe or auth callbacks like Auth.js) must send HTTP requests to a known URL endpoint.
3. **Public REST / Multi-Method HTTP API:** Clients require explicit HTTP verbs (`GET`, `PUT`, `PATCH`, `DELETE`), custom status codes (`201`, `409`), and custom response headers.

---

### Q69. How does a Route Handler read route parameters, query parameters and the request body? Explain with examples. `[3]`

**Answer:**
1. **Route Parameters (`[id]`):** Received via the second `context` argument as a Promise and awaited (`const { id } = await context.params`):
   ```ts
   // app/api/products/[id]/route.ts
   export async function GET(request: Request, context: { params: Promise<{ id: string }> }) {
   	const { id } = await context.params;
   	return Response.json({ id });
   }
   ```
2. **Query Parameters (`?category=electronics`):** Read via `new URL(request.url).searchParams.get("category")` (or `request.nextUrl.searchParams.get("category")` on `NextRequest`):
   ```ts
   const category = new URL(request.url).searchParams.get("category");
   ```
3. **JSON Request Body:** Read asynchronously with `await request.json()`:
   ```ts
   const body = await request.json();
   ```

---

### Q70. Explain the HTTP methods `GET`, `POST`, `PATCH` and `DELETE`, and how each one is handled in a Route Handler. `[3]`

**Answer:**
In `app/api/products/.../route.ts`, each HTTP method is exported as a named `async` function:
1. **`GET` (Read):** Fetches and returns a list or single resource (`200 OK`).
2. **`POST` (Create):** Parses `await request.json()`, validates input, creates a new record (`201 Created`).
3. **`PATCH` (Partial Update):** Updates only the provided fields on an existing record (`200 OK`). *(Note: `PUT` replaces the entire record.)*
4. **`DELETE` (Remove):** Deletes a record by ID (`204 No Content` or `200 OK`).

```ts
export async function GET() { return NextResponse.json({ products: [] }, { status: 200 }); }
export async function POST(req: Request) { const data = await req.json(); return NextResponse.json(data, { status: 201 }); }
export async function PATCH(req: Request) { /* partial update */ return NextResponse.json({ updated: true }); }
export async function DELETE() { return new Response(null, { status: 204 }); }
```

---

### Q71. Explain the common HTTP status codes 200, 201, 400, 401, 404 and 500, and when a Route Handler should return each one. `[3]`

**Answer:**
- **`200` (OK):** Request succeeded (e.g., returning products in `GET` or updated record in `PATCH`).
- **`201` (Created):** A new resource was created successfully via `POST` (`NextResponse.json(product, { status: 201 })`).
- **`400` (Bad Request):** Client sent invalid input or failed Zod schema validation.
- **`401` (Unauthorized):** User is not logged in / missing valid session or token.
- **`404` (Not Found):** Requested product ID or record does not exist in the database.
- **`500` (Internal Server Error):** Unexpected server or database failure caught inside `catch`.

---

### Q72. ⭐ What is a Route Handler, and how is it different from a Server Action? Explain with a suitable example of a products API. Design the file and folder structure for `/api/products` and `/api/products/[id]`, and explain the CRUD operations `GET`, `POST`, `PATCH` and `DELETE` with suitable status codes. `[6]`

**Answer:**
**1. Route Handler vs. Server Action:**
A **Route Handler** (`route.ts`) exposes public HTTP REST endpoints using named method exports and Web `Request`/`Response` (`NextResponse.json()`), serving browsers, mobile apps, and external webhooks. A **Server Action** (`"use server"`) is an internal server function invoked directly by Next.js forms/UI via `POST`.

**2. Folder Structure:**
```text
app/
└── api/
    └── products/
        ├── route.ts          → GET /api/products, POST /api/products
        └── [id]/
            └── route.ts      → GET, PATCH, DELETE /api/products/[id]
```

**3. CRUD Operations Implementation (`NextResponse.json` + Status Codes):**
```ts
// app/api/products/route.ts
import { NextResponse } from "next/server";

export async function GET() {
	// Fetch products...
	return NextResponse.json({ products: [] }, { status: 200 });
}

export async function POST(request: Request) {
	const body = await request.json();
	if (!body.name) return NextResponse.json({ error: "Name required" }, { status: 400 });
	// Create product...
	return NextResponse.json({ id: 1, ...body }, { status: 201 });
}
```
```ts
// app/api/products/[id]/route.ts
import { NextResponse } from "next/server";

type Context = { params: Promise<{ id: string }> };

export async function GET(_req: Request, { params }: Context) {
	const { id } = await params;
	const product = findProduct(id);
	if (!product) return NextResponse.json({ error: "Not found" }, { status: 404 });
	return NextResponse.json(product, { status: 200 });
}

export async function PATCH(request: Request, { params }: Context) {
	const { id } = await params;
	const body = await request.json();
	// Validate with Zod (400 if invalid), update fields...
	return NextResponse.json({ id, ...body }, { status: 200 });
}

export async function DELETE(_req: Request, { params }: Context) {
	const { id } = await params;
	// Check auth (401/403) & existence (404), then delete...
	return new Response(null, { status: 204 });
}
```

---

### Q73. ⭐ Explain the recommended backend folder structure of a Next.js application with a suitable diagram. Describe the purpose of each folder, and explain where Route Handlers, Server Actions, models and database code should be placed. `[6]` *(Matches Sample Paper Q.4(c) OR!)*

**Answer:**
**1. Layered Backend Folder Diagram:**
```text
src/
├── app/
│   ├── api/
│   │   └── products/
│   │       ├── route.ts          ← Thin Route Handlers (HTTP parsing & status codes)
│   │       └── [id]/route.ts
│   └── products/
│       ├── page.tsx
│       └── actions.ts            ← Server Actions ("use server" entry points)
├── lib/
│   ├── db.ts (or mongodb.ts)     ← Cached database connection
│   ├── services/
│   │   └── product.service.ts    ← Shared business logic (called by BOTH Actions & Routes!)
│   └── validations/
│       └── product.schema.ts     ← Shared Zod validation schemas
└── models/
    └── Product.ts                ← Mongoose / ODM database schemas & models
```

**2. Purpose of Each Folder & File:**
- **`app/api/.../route.ts` (Route Handlers):** Thin HTTP boundary—reads `params`, query params, and JSON body; checks auth; calls service functions; returns `NextResponse.json()` with status codes (`200`, `201`, `400`, `401`, `404`, `500`).
- **`app/.../actions.ts` (Server Actions):** `"use server"` entry points for Next.js UI forms/buttons; extracts `FormData`, validates, checks auth, calls the same `lib/services/` functions, and runs `revalidatePath()` / `redirect()`.
- **`lib/services/` (Service Layer):** Holds core business rules so Route Handlers and Server Actions share logic without duplication.
- **`lib/validations/`:** Reusable Zod schemas shared across forms, Server Actions, and Route Handlers.
- **`lib/db.ts` & `models/`:** Cached DB connection and database schemas/models kept strictly server-side.

**3. Reading Route Params, Query Params & Body in Route Handlers (Sample Paper Q.4(c) OR sub-part):**
- **Route Params:** `const { id } = await context.params;` (must `await` in Next.js 16).
- **Query Params:** `new URL(request.url).searchParams.get("category")` (or `request.nextUrl.searchParams.get("category")`).
- **Request Body:** `const body = await request.json();`.

---

### Q74. Compare Server Actions and Route Handlers in detail. Cover how each is defined and called, who can use each, which HTTP methods each supports, and when each should be used. End with a comparison table. `[6]`

**Answer:**
1. **Definition:** Server Actions are `async` functions marked with `"use server"`; Route Handlers are `route.ts` files exporting HTTP verb functions (`GET`, `POST`, `PATCH`, `DELETE`).
2. **How Called:** Server Actions are invoked directly from `<form action={...}>` or Client Component event handlers; Route Handlers are called via HTTP URLs (`/api/products`) using `fetch()`, mobile apps, or external clients.
3. **Who Can Use Each:** Server Actions are designed specifically for **your own Next.js UI**; Route Handlers serve **any client** (web, mobile apps, third-party services, webhooks).
4. **HTTP Methods:** Server Actions always run over **`POST`**; Route Handlers support explicit REST methods (`GET`, `POST`, `PUT`, `PATCH`, `DELETE`).
5. **Summary Table:**

| Criterion | Server Actions | Route Handlers (`route.ts`) |
| :--- | :--- | :--- |
| **Defined with** | `"use server"` function | Named exports (`GET`, `POST`, etc.) in `route.ts` |
| **Called via** | `<form action={...}>` or direct JS call | HTTP request (`fetch("/api/...")`) |
| **Supported Clients** | Next.js UI only | Browser, mobile apps, third-party webhooks, REST consumers |
| **HTTP Methods** | `POST` only | `GET`, `POST`, `PUT`, `PATCH`, `DELETE` |
| **Best Use Case** | Internal UI mutations & form submits | Public REST APIs, external integrations, webhooks |

---

## Rapid-Fire MCQ Arena (Official Bank #198–#222 + Sample Paper)

198. Route Handler for an API endpoint must be named: → **(A)** `route.ts` **(B)** `handler.ts` **(C)** `server.ts` **(D)** `api.ts`
199. *(Also Sample Paper Q.1 #9)* Function returning a JSON response from Route Handler? → **(A)** `render.json()` **(B)** `sendJSON()` **(C)** `NextResponse.json()` **(D)** `res.send()`
200. HTTP status code when a new product is created successfully? → **(A)** 204 **(B)** 200 **(C)** 404 **(D)** 201
201. `NextResponse` is imported from: → **(A)** `next/navigation` **(B)** `next/response` **(C)** `next/server` **(D)** `next/api`
202. How is a `GET` handler defined in a Route Handler? → **(A)** `handleGet` **(B)** `app.get` **(C)** `export default get` **(D)** `export async function GET(request)`
203. How is the JSON body read in a Route Handler? → **(A)** `await request.json()` **(B)** `JSON.parse(request)` **(C)** `request.data` **(D)** `request.body.json`
204. How is query parameter `q` read in a Route Handler? → **(A)** `request.query.q` **(B)** `request.nextUrl.searchParams.get("q")` **(C)** `request.params.q` **(D)** `request.body.q`
205. In `app/api/products/[id]/route.ts`, how is `id` read? → **(A)** `request.query.id` **(B)** `request.id` **(C)** `process.env.id` **(D)** Second arg: `const { id } = await params`
206. `app/api/products/route.ts` handles which URL? → **(A)** `/api/products` **(B)** `/app/api/products` **(C)** `/api/products/route` **(D)** `/products`
207. Can `route.ts` and `page.tsx` be placed in the same route folder? → **(A)** In `app/api` **(B)** Always **(C)** No, they conflict **(D)** Production
208. Status code for invalid input? → **(A)** 301 **(B)** 400 **(C)** 500 **(D)** 200
209. Status code when user is not logged in? → **(A)** 403 **(B)** 409 **(C)** 404 **(D)** 401
210. Status code when user is logged in but not allowed? → **(A)** 400 **(B)** 201 **(C)** 403 **(D)** 401
211. Status code when resource doesn't exist? → **(A)** 500 **(B)** 404 **(C)** 403 **(D)** 400
212. Status code for unexpected server error? → **(A)** 500 **(B)** 400 **(C)** 404 **(D)** 201
213. Status code for success with no content to return? → **(A)** 204 **(B)** 201 **(C)** 200 **(D)** 404
214. Status code when email already exists during registration? → **(A)** 201 **(B)** 409 **(C)** 204 **(D)** 301
215. HTTP method to partially update a resource? → **(A)** `DELETE` **(B)** `GET` **(C)** `PATCH` **(D)** `POST`
216. Difference between `PUT` and `PATCH`? → **(A)** None **(B)** Delete vs create **(C)** Read vs write **(D)** `PUT` replaces whole resource; `PATCH` updates only some fields
217. HTTP method used to read data? → **(A)** `GET` **(B)** `DELETE` **(C)** `POST` **(D)** `PATCH`
218. HTTP method used to create a new resource? → **(A)** `DELETE` **(B)** `GET` **(C)** `POST` **(D)** `PATCH`
219. Return JSON with status 201 from Route Handler? → **(A)** `NextResponse.json(201, data)` **(B)** `NextResponse.json(data, { status: 201 })` **(C)** `res.status(201)` **(D)** `NextResponse.status(201)`
220. When to use a Route Handler instead of a Server Action? → **(A)** Loading UI **(B)** Internal form **(C)** Page title **(D)** When a mobile app or third-party service needs your API
221. What does Next.js return for an unexported HTTP method in `route.ts`? → **(A)** 200 **(B)** 404 **(C)** 405 Method Not Allowed **(D)** 302
222. How is a request header read in a Route Handler? → **(A)** `request.headers.get("authorization")` **(B)** `request.header.authorization` **(C)** `headers.authorization` **(D)** `getHeader()`

<details>
<summary><strong>Check Answer Key (#198–#222)</strong></summary>

198. **(A)** &nbsp; 199. **(C)** &nbsp; 200. **(D)** &nbsp; 201. **(C)** &nbsp; 202. **(D)** &nbsp; 203. **(A)** &nbsp; 204. **(B)** &nbsp; 205. **(D)** &nbsp; 206. **(A)** &nbsp; 207. **(C)**
208. **(B)** &nbsp; 209. **(D)** &nbsp; 210. **(C)** &nbsp; 211. **(B)** &nbsp; 212. **(A)** &nbsp; 213. **(A)** &nbsp; 214. **(B)** &nbsp; 215. **(C)** &nbsp; 216. **(D)** &nbsp; 217. **(A)**
218. **(C)** &nbsp; 219. **(B)** &nbsp; 220. **(D)** &nbsp; 221. **(C)** &nbsp; 222. **(A)**

</details>

---

## 60-Second Memory Cheat Sheet

- **`route.ts`** (no `page.tsx` in same folder!) exports `GET`, `POST`, `PUT`, `PATCH`, `DELETE`.
- **Read inputs:** `await context.params` | `request.nextUrl.searchParams.get(...)` | `await request.json()` | `request.headers.get(...)`.
- **Return JSON:** `NextResponse.json(data, { status: 201 })` from **`next/server`**.
- **Codes:** `200` OK, `201` Created, `204` No Content, `400` Bad Input, `401` Unauthenticated, `403` Forbidden, `404` Missing, `405` Method Not Allowed, `409` Conflict, `500` Server Error.
