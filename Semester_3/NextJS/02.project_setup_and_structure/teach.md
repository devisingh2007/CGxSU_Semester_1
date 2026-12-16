# Module 02: Project Setup & Structure — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + Turbopack + TypeScript
> **Exam Priority:** Very High (Covers **QB Q.6–Q.11**, **Sample Paper Q.1 #2 & Q.5(c) OR**, **MCQs #13–#32**)

---

## The Big Idea in 30 Seconds

Before writing your first e-commerce page, you need to know **where every file lives** and **which files Next.js cares about vs. which folders are just clean habits**.

Think of a Next.js project like a well-organized restaurant:
- **`app/` (App Router)** = The dining rooms & kitchens mapped directly to street doors (URLs).
- **`public/`** = The display window—anyone can grab static images straight from `/logo.png`.
- **`components/`, `lib/`, `hooks/`** = Your organized pantry shelves (helpful conventions, **not** magic Next.js folders!).
- **`next.config.ts`, `tsconfig.json`, `package.json`, `.env.local`** = The rulebooks, recipe keys, and secret vault in the manager's office.

---

## 1. Creating & Running a Next.js 16 Project

Run one command to scaffold everything:

```bash
npx create-next-app@latest my-next-app
```

The CLI prompts you for:
- **TypeScript** → Yes
- **ESLint** → Yes
- **Tailwind CSS** → Yes
- **`src/` directory** → Yes (recommended for medium/large projects)
- **App Router** → Yes (recommended for all new projects)
- **Import alias** → `@/*` (points to project root or `src/`)

**Essential npm Scripts (from `package.json`):**
| Command | Purpose | Key Exam Detail |
| :--- | :--- | :--- |
| `npm run dev` | Starts development server | Runs on **`http://localhost:3000`**; Next.js 16 uses **Turbopack** by default! |
| `npm run build` | Creates optimized production build | Saves build output inside the **`.next/`** folder |
| `npm start` | Runs the production server | Must run `npm run build` first |

---

## 2. Pages Router vs. App Router (Guaranteed 6-Mark Classic!)

Next.js supports two routing systems—you can even have both (`app/` and `pages/`) in one repo during gradual migration, though new apps should stick purely to the **App Router**.

```text
PAGES ROUTER (Legacy / Existing Apps)      APP ROUTER (Modern / Recommended)
pages/                                     app/
├── index.tsx        → /                   ├── layout.tsx     (Required root UI)
├── about.tsx        → /about              ├── page.tsx       → /
├── _app.tsx         (Global CSS/state)    ├── loading.tsx    (Route loading UI)
├── _document.tsx    (HTML skeleton)       ├── error.tsx      (Client error boundary)
├── 404.tsx          (Custom 404)          ├── not-found.tsx  (404 UI)
├── products/                              ├── about/
│   ├── index.tsx    → /products           │   └── page.tsx   → /about
│   └── [id].tsx     → /products/123       └── products/
└── api/                                       ├── page.tsx   → /products
    └── products.ts  → /api/products           └── [id]/
                                                   └── page.tsx → /products/123
```

| Feature | Pages Router (`pages/`) | App Router (`app/`) |
| :--- | :--- | :--- |
| **Main page file** | `index.tsx` / `about.tsx` | **`page.tsx`** (a folder alone creates NO route!) |
| **Layout system** | `_app.tsx` & `_document.tsx` | **`layout.tsx`** (nested & persistent) |
| **Server Components** | No App Router RSC model | **Yes (default)** |
| **Client Components** | Traditional React model | Opt-in via **`"use client"`** |
| **Loading UI** | Custom implementation | Built-in **`loading.tsx`** |
| **Error UI** | Custom implementation | Built-in **`error.tsx`** |
| **Not-found UI** | `404.tsx` | **`not-found.tsx`** |
| **Backend APIs** | `pages/api/*.ts` (API Routes) | `app/api/*/route.ts` (Route Handlers) |
| **When to use?** | Maintaining existing `pages/` apps | **All new projects** (Server Components, nested layouts, modern caching) |

---

## 3. Complete App Router Architecture (`src/` + Conventions)

```text
my-next-app/
├── src/                      ← Optional: keeps app code separate from root config
│   ├── app/                  ← Routes & special Next.js files
│   │   ├── layout.tsx        ← Root layout (must have <html> and <body>)
│   │   ├── page.tsx          ← Home route (/)
│   │   ├── loading.tsx       ← Loading UI
│   │   ├── error.tsx         ← Error boundary (MUST have "use client")
│   │   ├── not-found.tsx     ← 404 UI
│   │   └── products/
│   │       └── page.tsx      ← /products
│   ├── components/           ← Convention: reusable UI (Navbar, ProductCard)
│   ├── lib/                  ← Convention: non-UI logic (db.ts, api.ts, auth.ts)
│   └── hooks/                ← Convention: custom React hooks (useProducts.ts)
├── public/                   ← Static assets served directly at / (public/logo.png → /logo.png)
│   └── images/
├── next.config.ts            ← Next.js settings (e.g., images.remotePatterns)
├── package.json              ← Project metadata, dependencies & scripts
├── tsconfig.json             ← TypeScript compiler rules & @/ path alias
├── .env.local                ← Local secrets (NEVER commit to Git!)
└── .env.example              ← Template listing required env names without secrets
```

---

## 4. Environment Variables (Security Rule!)

- **Server-Only Variables (Default):** Any key **without** `NEXT_PUBLIC_` stays hidden on the server (`process.env.DATABASE_URL`). Accessing it in a Client Component gives `undefined` / fails!
- **Browser-Exposed Variables (`NEXT_PUBLIC_`):** Variables prefixed with `NEXT_PUBLIC_` (like `NEXT_PUBLIC_API_URL`) are bundled into browser JavaScript.

```env
# ✅ Safe: Server only
DATABASE_URL="mongodb+srv://..."
API_SECRET="super-secret-key"

# ✅ Safe: Public config
NEXT_PUBLIC_API_URL="https://api.example.com"

# ❌ NEVER DO THIS — leaks your secret to every user's browser!
NEXT_PUBLIC_API_SECRET="super-secret-key"
```

---

## Exam Trap Alerts!

- **Trap 1:** *"Creating `app/dashboard/` creates the `/dashboard` route."* → **FALSE!** In App Router, a folder alone is **not** a route. It needs **`page.tsx`** (`app/dashboard/page.tsx`).
- **Trap 2:** *"How do you access `public/logo.png` in HTML/JSX?"* → **`/logo.png`**, NEVER `/public/logo.png`!
- **Trap 3:** *"Are `components/`, `lib/`, and `hooks/` required special Next.js folders?"* → **NO!** They are team organization conventions; only `app/` (or `pages/`) and `public/` have special Next.js behavior.
- **Trap 4:** *"Why does `error.tsx` need `"use client"`?"* → Because error boundaries catch runtime errors in the browser and provide interactive recovery (`reset()` button).
- **Trap 5:** *"Default bundler in Next.js 16?"* → **Turbopack** (MCQ #30!).

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q6. Explain the purpose of the `src/`, `components/`, `lib/` and `hooks/` folders in a Next.js project, with a folder structure. `[3]`

**Answer:**
These four folders are **recommended organization conventions** (not mandatory Next.js special directories) that keep medium and large projects clean:
1. **`src/`:** Optional wrapper directory that separates application source code (`app/`, `components/`, `lib/`, `hooks/`) from root configuration files (`next.config.ts`, `package.json`, `tsconfig.json`, `.env.local`).
2. **`components/`:** Stores reusable UI components shared across multiple pages (e.g., `Navbar.tsx`, `Button.tsx`, `ProductCard.tsx`).
3. **`lib/`:** Stores reusable **non-UI** application logic such as API clients (`api.ts`), database connectors (`db.ts`), auth helpers (`auth.ts`), and server utilities.
4. **`hooks/`:** Stores reusable custom React hooks for client-side logic (e.g., `useAuth.ts`, `useProducts.ts`).

```text
my-next-app/
├── src/
│   ├── app/          (Routes)
│   ├── components/   (Reusable UI)
│   ├── lib/          (Non-UI logic & DB/API helpers)
│   └── hooks/        (Custom React hooks)
├── public/
├── next.config.ts
└── package.json
```

---

### Q7. How do you create a new Next.js project using `create-next-app`? Explain the main options it asks for and the important files it creates. `[3]`

**Answer:**
1. **Command:** Run `npx create-next-app@latest my-next-app`, then `cd my-next-app` and `npm run dev` (starts dev server at `http://localhost:3000`).
2. **Main CLI Options:**
   - **TypeScript** (type safety) & **ESLint** (code quality)
   - **Tailwind CSS** (utility styling)
   - **App Router** (`Yes` recommended for new projects)
   - **`src/` directory** (`Yes` for medium/large projects)
   - **Import alias** (usually `@/*` pointing to root or `src/`)
3. **Important Files Created:**
   - `app/layout.tsx` (root layout with `<html>` & `<body>`) and `app/page.tsx` (home page)
   - `next.config.ts` (Next.js config), `package.json` (dependencies & scripts), `tsconfig.json` (TS config), and `public/` (static assets).

---

### Q8. What is the `public/` folder? How are the files inside it accessed in the browser? Explain with an example. `[3]`

**Answer:**
1. **Purpose:** The `public/` folder at the project root stores **static assets** (images, icons, fonts, favicons) that Next.js serves directly over HTTP from the root URL `/`.
2. **How Files Are Accessed:** Files inside `public/` are referenced **starting from `/` without including the word `public`**.
3. **Example:**
   ```text
   public/
   ├── logo.png            → Accessed at /logo.png
   └── images/
       └── banner.jpg      → Accessed at /images/banner.jpg
   ```
   ```tsx
   // Inside a React component:
   <img src="/logo.png" alt="Logo" />
   ```
   *(Note: For production image optimization, `<Image>` from `next/image` is preferred over raw `<img>`.)*

---

### Q9. Explain the purpose of `next.config.ts`, `package.json`, `tsconfig.json` and `.env.local` in a Next.js project. `[3]`

**Answer:**
1. **`next.config.ts`:** Customizes Next.js framework behavior (for example, configuring `images.remotePatterns` to allow external image hostnames). Only edit it when needed.
2. **`package.json`:** Lists project metadata, installed dependencies, devDependencies, and npm scripts (`npm run dev`, `npm run build`, `npm start`).
3. **`tsconfig.json`:** Holds TypeScript compiler options and path aliases (such as `@/*` mapping to project root or `src/`).
4. **`.env.local`:** Stores local environment variables and secrets (such as `DATABASE_URL` and `API_SECRET`) outside source code so they are never committed to Git. Variables meant for browser code must start with `NEXT_PUBLIC_`.

---

### Q10. ⭐ Compare the Pages Router and the App Router with a folder structure of each. Explain the special files used in each router, and when each router should be used. `[6]` *(Matches Sample Paper Q.5(c) OR)*

**Answer:**
**1. Overview:**
Next.js provides two file-based routing systems: the traditional **Pages Router** (`pages/`) and the modern **App Router** (`app/`). Both can coexist in one project for gradual migration, though new apps should use the App Router.

**2. Folder Structures:**
```text
Pages Router:                         App Router:
pages/                                app/
├── _app.tsx      (Global wrapper)    ├── layout.tsx     (Root shared UI)
├── _document.tsx (HTML document)     ├── page.tsx       (Route UI: /)
├── index.tsx     (Route: /)          ├── loading.tsx    (Loading fallback)
├── about.tsx     (Route: /about)     ├── error.tsx      (Client error UI)
├── 404.tsx       (Custom 404)        ├── not-found.tsx  (404 UI)
├── products/                         └── products/
│   ├── index.tsx (Route: /products)      ├── page.tsx   (Route: /products)
│   └── [id].tsx  (Dynamic route)         └── [id]/
└── api/                                      └── page.tsx (Dynamic route)
    └── products.ts (/api/products)
```

**3. Special Files Explained:**
- **Pages Router Special Files:**
  - `index.tsx`: Default page for a folder (`pages/products/index.tsx` → `/products`).
  - `_app.tsx`: Top-level component wrapper for global CSS and state providers.
  - `_document.tsx`: Customizes the `<html>` and `<body>` document shell.
  - `404.tsx`: Custom Not Found page.
  - `pages/api/*.ts`: Server-side API routes.
- **App Router Special Files:**
  - `page.tsx`: Required to make a route segment publicly accessible (a folder alone creates no route).
  - `layout.tsx`: Wraps pages with shared, persistent UI (root layout must contain `<html>` and `<body>`).
  - `loading.tsx`: Instant route-segment loading fallback.
  - `error.tsx`: Route-level Error Boundary (must have `"use client"`).
  - `not-found.tsx`: UI rendered when a resource or route does not exist.

**4. Comparison Table:**
| Feature | Pages Router | App Router |
| :--- | :--- | :--- |
| Directory | `pages/` | `app/` |
| Page file | `index.tsx` / `<name>.tsx` | `page.tsx` |
| Layouts | `_app.tsx` | `layout.tsx` (supports nesting) |
| Server Components | No | Yes (default) |
| Loading / Error UI | Manual / custom | Built-in (`loading.tsx`, `error.tsx`) |
| Recommended | Legacy / existing projects | **New projects** |

**5. When to Use Each:**
- **Use Pages Router** when maintaining an existing `pages/` codebase that already works well or during a gradual migration.
- **Use App Router** for all **new projects** to gain Server Components, nested layouts, built-in loading/error files, Route Handlers, and modern caching.

---

### Q11. ⭐ Explain the folder and file structure of a Next.js App Router project with a suitable diagram. Describe the purpose of each important folder and configuration file. `[6]`

**Answer:**
**1. Recommended Medium/Large App Router Project Structure:**
```text
my-next-app/
├── src/
│   ├── app/
│   │   ├── layout.tsx        → Root layout (<html>, <body>, global Navbar/Footer)
│   │   ├── page.tsx          → Home page (/)
│   │   ├── globals.css       → Global styles
│   │   ├── loading.tsx       → Route loading UI
│   │   ├── error.tsx         → Route error UI ("use client")
│   │   ├── not-found.tsx     → 404 Not Found UI
│   │   └── products/
│   │       ├── page.tsx      → /products
│   │       └── [id]/
│   │           └── page.tsx  → /products/123
│   ├── components/           → Reusable UI (Navbar.tsx, ProductCard.tsx)
│   ├── lib/                  → Non-UI logic (db.ts, api.ts, auth.ts)
│   └── hooks/                → Custom React hooks (useProducts.ts)
├── public/
│   └── images/               → Static assets accessed via /images/...
├── next.config.ts            → Next.js configuration
├── package.json              → Scripts & dependencies
├── tsconfig.json             → TypeScript config & @/ path alias
├── .env.local                → Private local secrets & NEXT_PUBLIC_ vars
└── .env.example              → Safe template of env variable names
```

**2. Purpose of Important Folders:**
- **`src/` (Optional):** Cleanly separates application source code from root config/build files.
- **`src/app/`:** Core App Router directory. Folders define URL paths, and `page.tsx` exposes a route publicly. Special files (`layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`) manage shared UI and route states.
- **`src/components/`:** Organizational convention for shared UI components.
- **`src/lib/`:** Organizational convention for database clients, API helpers, and server logic.
- **`src/hooks/`:** Organizational convention for reusable client-side React hooks.
- **`public/`:** Serves static files directly from `/` (e.g., `public/logo.png` → `/logo.png`).

**3. Purpose of Configuration Files:**
- **`next.config.ts`:** Customizes Next.js behavior (e.g., `images.remotePatterns`).
- **`package.json`:** Manages packages and scripts (`dev`, `build`, `start`).
- **`tsconfig.json`:** Configures TypeScript compiler rules and `@/` import aliases.
- **`.env.local` & `.env.example`:** Store sensitive server variables (`DATABASE_URL`) and browser-safe `NEXT_PUBLIC_` variables cleanly without committing secrets.

**4. Conclusion:**
Separating routes (`app/`), reusable UI/logic (`components/`, `lib/`, `hooks/`), static assets (`public/`), and root configs makes Next.js applications scalable and easy to maintain.

---

## Rapid-Fire MCQ Arena (Official Bank #13–#32 + Sample Paper)

13. How does Next.js define routes in the App Router?
    - (A) Using folders and files inside `app/` &nbsp; (B) `routes.json` &nbsp; (C) router object in `index.html` &nbsp; (D) `package.json`
14. Which command creates a new Next.js project?
    - (A) `npm create react-next` &nbsp; (B) `npx next new` &nbsp; (C) `npx create-next-app@latest` &nbsp; (D) `npm install next-app`
15. Which command starts the Next.js development server?
    - (A) `npm run build` &nbsp; (B) `npm run serve` &nbsp; (C) `npm start` &nbsp; (D) `npm run dev`
16. On which port does the Next.js development server run by default?
    - (A) 5173 &nbsp; (B) 3000 &nbsp; (C) 8080 &nbsp; (D) 4200
17. Which command creates an optimized production build of a Next.js app?
    - (A) `npm run compile` &nbsp; (B) `npm run build` &nbsp; (C) `npm run dev` &nbsp; (D) `npm run prod`
18. Which command runs the production server after the app has been built?
    - (A) `npm start` &nbsp; (B) `npm run preview` &nbsp; (C) `npm run build` &nbsp; (D) `npm run dev`
19. Which folder is used to serve static files such as images and the favicon?
    - (A) `src/` &nbsp; (B) `static/` &nbsp; (C) `assets/` &nbsp; (D) `public/`
20. *(Also Sample Paper Q.1 #2)* Which file is used to configure Next.js settings for a project?
    - (A) `.env.local` &nbsp; (B) `tsconfig.json` &nbsp; (C) `next.config.ts` &nbsp; (D) `package.json`
21. Where are environment variables for local development usually stored?
    - (A) `.env.local` &nbsp; (B) `tsconfig.json` &nbsp; (C) `package.json` &nbsp; (D) `next.config.ts`
22. Which prefix makes an environment variable available in the browser?
    - (A) `CLIENT_` &nbsp; (B) `REACT_APP_` &nbsp; (C) `PUBLIC_` &nbsp; (D) `NEXT_PUBLIC_`
23. A file stored at `public/logo.png` is accessed in the browser at:
    - (A) `/static/logo.png` &nbsp; (B) `/logo.png` &nbsp; (C) `/public/logo.png` &nbsp; (D) `/assets/logo.png`
24. Which file lists a project's dependencies and npm scripts?
    - (A) `next.config.ts` &nbsp; (B) `.env.local` &nbsp; (C) `package.json` &nbsp; (D) `tsconfig.json`
25. Which file configures TypeScript options and path aliases?
    - (A) `.env.local` &nbsp; (B) `package.json` &nbsp; (C) `tsconfig.json` &nbsp; (D) `next.config.ts`
26. The `@/` import alias usually points to:
    - (A) `.next/` &nbsp; (B) `node_modules/` &nbsp; (C) `public/` &nbsp; (D) The project root or the `src/` folder
27. Which folder contains the output generated by `next build`?
    - (A) `dist/` &nbsp; (B) `.next/` &nbsp; (C) `public/` &nbsp; (D) `build/`
28. Why should `.env.local` not be committed to Git?
    - (A) It may contain secrets such as API keys and passwords &nbsp; (B) Git cannot read dotfiles &nbsp; (C) Deleted after build &nbsp; (D) Slower repo
29. In the App Router, which folder contains the application's routes?
    - (A) `pages/` &nbsp; (B) `app/` &nbsp; (C) `routes/` &nbsp; (D) `views/`
30. Which bundler is used by default in Next.js 16?
    - (A) Webpack &nbsp; (B) Vite &nbsp; (C) Parcel &nbsp; (D) Turbopack
31. Which folder is commonly used for reusable helper functions and database code?
    - (A) `node_modules/` &nbsp; (B) `public/` &nbsp; (C) `lib/` &nbsp; (D) `.next/`
32. What is the purpose of the optional `src/` folder?
    - (A) Keep application code separate from configuration files in project root &nbsp; (B) Store packages &nbsp; (C) Store build &nbsp; (D) Store static images

<details>
<summary><strong>Check Answer Key (#13–#32)</strong></summary>

13. **(A)** &nbsp; 14. **(C)** &nbsp; 15. **(D)** &nbsp; 16. **(B)** &nbsp; 17. **(B)** &nbsp; 18. **(A)** &nbsp; 19. **(D)** &nbsp; 20. **(C)** &nbsp; 21. **(A)** &nbsp; 22. **(D)**
23. **(B)** &nbsp; 24. **(C)** &nbsp; 25. **(C)** &nbsp; 26. **(D)** &nbsp; 27. **(B)** &nbsp; 28. **(A)** &nbsp; 29. **(B)** &nbsp; 30. **(D)** &nbsp; 31. **(C)** &nbsp; 32. **(A)**

</details>

---

## 60-Second Memory Cheat Sheet

- **`npx create-next-app@latest`** → Dev on **port `3000`**, default bundler in Next.js 16 = **Turbopack**, build folder = **`.next/`**.
- **Pages Router (`pages/`):** `index.tsx`, `_app.tsx`, `_document.tsx`, `404.tsx`, `pages/api/`.
- **App Router (`app/`):** `page.tsx`, `layout.tsx`, `loading.tsx`, `error.tsx`, `not-found.tsx`.
- **`public/x.png`** → **`/x.png`** (never `/public/x.png`).
- **`NEXT_PUBLIC_`** = browser-visible. **No prefix** = server-only secret!
- **`src/`, `components/`, `lib/`, `hooks/`** = clean conventions, **not** special Next.js directories.
