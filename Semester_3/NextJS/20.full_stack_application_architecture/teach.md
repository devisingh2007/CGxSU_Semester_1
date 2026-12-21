# Module 20: Full-Stack Application Architecture — Capstone & Interview Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + TypeScript
> **Exam Scope Note:** *Marked **not in the theory exam** in `nextjs-syllabus-overview.md`—use this as your master blueprint for building clean E-commerce / Portfolio capstones and acing system-design interviews!*

---

## The Big Idea in 30 Seconds

A messy Next.js app dumps database queries, Zod validation, auth checks, JSX styling, and `Response.json()` inside **one 400-line `route.ts` or `page.tsx`**.

**Clean Architecture** gives every piece ONE job so **Route Handlers, Server Actions, and Server Components** all share the exact same business rules without duplication:

```text
                        USER / CLIENT
                              │
                              ▼
                NEXT.JS ROUTING (app/ — thin!)
              ┌───────────────┴───────────────┐
              ▼                               ▼
       SERVER PAGE                        CLIENT UI
     (Composition)              (Forms, Buttons, Local/Zustand)
              │                               │ (Server Action / fetch)
              └───────────────┬───────────────┘
                              ▼
             SERVER ENTRY POINT (route.ts / actions.ts)
         → Authenticate → Authorize → Runtime Validate (Zod)
                              │
                              ▼
               APPLICATION SERVICE (features/*/services)
            → Business rules & workflows (NO Request/Response!)
                              │
                              ▼
             DATA-ACCESS / REPOSITORY (optional when needed)
                              │
                              ▼
              ORM / ODM / DB CLIENT (Mongoose / Prisma / Drizzle)
                              │
                              ▼
                  DATABASE / EXTERNAL SERVICES
```

---

## 1. Feature-Based Project Structure (Recommended for Growing Apps)

| Directory | Responsibility |
| :--- | :--- |
| **`app/`** | Keep focused ONLY on routing, layouts, `loading.tsx`/`error.tsx`, and thin entry points |
| **`components/ui/`** | Generic reusable UI (`Button`, `Input`, `Modal` — knows nothing about "Product" or "Order"!) |
| **`components/layout/`** | Shared layout shells (`Navbar`, `Footer`, `Sidebar`) |
| **`features/<name>/`** | Domain-grouped code (`components/`, `services/`, `repositories/`, `actions/`, `schemas/`, `types/`) |
| **`server/database/`** | Server-only DB client connection & ORM/ODM schemas/models |
| **`lib/`** | Shared focused helpers (`auth/`, `env.ts`, `currency.ts` — avoid one giant `utils.ts`!) |
| **`types/`** | Only types genuinely shared across multiple unrelated features |

---

## 2. Clean TypeScript & Naming Rules

| Item | Convention | Example |
| :--- | :--- | :--- |
| Folders | lowercase / kebab-case | `product-details/` |
| Component files & Types | **PascalCase** | `ProductCard.tsx`, `ProductSummary` |
| Functions & variables | **camelCase** | `getProductById`, `activeProducts` |
| Fixed config constants & Env vars | **UPPER_SNAKE_CASE** | `DEFAULT_PAGE_SIZE`, `DATABASE_URL` |
| Booleans | descriptive prefix | `isActive`, `hasStock`, `canEdit` |
| Declarations | **`const`** default, **`let`** when reassigned, **never `var`**; avoid **`any`** | `const total = ...` |

---

## 3. Critical Architectural Rules (Interview Gold!)

1. **Types Are NOT Runtime Validation!**
   TypeScript types disappear at runtime (`as Product` trusts attacker JSON blindly!). Always validate untrusted input at system boundaries using **Zod** (`safeParse()`).
2. **Keep HTTP Details Out of Services & Repositories!**
   A service function accepts typed arguments (`createProduct(input)`), applies business rules (e.g., `price > 0`), and throws meaningful **domain errors** (`ProductNotFoundError`, `InsufficientStockError`). Only the **Route Handler** translates those errors into HTTP `404`/`400`/`500`!
3. **Don't Leak Persistence/DB Types to the UI (DTOs):**
   Map database records to clean, serializable application **DTOs** (`toProductDTO`) when needed so sensitive internal fields never leak to Client Components.
4. **Add Layers Only When Justified (Avoid Over-Abstraction!):**
   - **Stage 1 (Simple CRUD):** Entry Point → DB Client → DB.
   - **Stage 2 (Growing business logic / shared by Action + Route Handler):** Add a **Service** layer.
   - **Stage 3 (Complex/reused queries or test isolation):** Add a **Repository** layer.
   Never create empty pass-through repository classes just to follow a diagram!

---

## 4. Top 10 Mistakes to Never Make

1. One giant page handling auth, DB queries, business rules, and UI together.
2. Adding `"use client"` everywhere instead of small interactive leaf components.
3. Putting business logic directly inside `route.ts` (making reuse from Server Actions impossible).
4. Mixing business rules inside repositories.
5. Forcing unnecessary pass-through repositories on tiny features.
6. Passing raw ORM/ODM document types straight into browser Client Components.
7. Trusting TypeScript `as` casts instead of runtime Zod validation.
8. Relying only on hidden UI buttons or `proxy.ts` for authorization.
9. Putting secrets in `NEXT_PUBLIC_` variables or Client Components.
10. Over-engineering simple tasks with pointless factories/adapters.

---

## 60-Second Architecture Cheat Sheet

- **Frontend (`app/`, `components/`, `features/*/components`)** ↔ **Server Entry (`route.ts` / `actions.ts`)** ↔ **Service (`services/`)** ↔ **Data-Access (`repositories/` / ORM/ODM)** ↔ **DB**.
- **Rule of 3:** Validate at runtime (**Zod**), authorize on the **server**, and keep **HTTP (`Response`)** out of business services!
