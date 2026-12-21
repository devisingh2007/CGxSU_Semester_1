# Module 16: Images, Fonts & Performance — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 + React 19 + TypeScript
> **Exam Priority:** High (Covers **QB Q.85–Q.89**, **Sample Paper Q.1 #10 & Q.4(b)**, **MCQs #274–#293**)

---

## The Big Idea in 30 Seconds

Your Next.js app can have perfect code, yet users bounce in 3 seconds if a 5 MB hero banner jumps the layout around, external Google Fonts flash invisibly, and every page downloads a giant 2 MB chart library it doesn't even use!

Next.js solves the **4 biggest speed killers** out of the box:
1. **Huge / jumpy images** → **`<Image>`** from `next/image` (WebP/AVIF + lazy loading + zero layout shift!)
2. **Slow / jumpy fonts** → **`next/font`** (downloaded at build time & self-hosted—zero extra Google requests!)
3. **Giant JS bundles** → **Automatic route splitting + `next/dynamic`** (load heavy charts/editors only when needed!)
4. **Too much client JS** → Keep **Server Components** as the default and only use `"use client"` on small interactive parts!

---

## 1. `next/image` (Sample Paper Q.1 #10!)

```tsx
import Image from "next/image";

// 1. Local public/ image (explicit width & height prevent layout shift!)
<Image src="/images/product.jpg" alt="Wireless Headphones" width={800} height={600} quality={75} />

// 2. Responsive fill container (parent MUST have position: relative + height/width!)
<div className="relative h-96 w-full">
	<Image src="/images/hero.jpg" alt="Hero Banner" fill sizes="(max-width: 768px) 100vw, 50vw" className="object-cover" />
</div>
```

**Why `<Image>` beats plain `<img>`:**
- Serves modern **WebP and AVIF** formats automatically at optimal responsive sizes (`sizes`).
- **Prevents layout shift (CLS)** by requiring `width` & `height` (or `fill`) to reserve space.
- **Lazy-loads images below the viewport by default** (use `priority` — or `preload` in Next.js 16+ — only for critical above-the-fold hero images).
- **Accessibility:** Always provide meaningful **`alt`** text (MCQ #293!).
- **External images:** Must whitelist domain in **`next.config.ts`** under **`images.remotePatterns`**:
  ```ts
  const nextConfig = {
  	images: { remotePatterns: [{ protocol: "https", hostname: "cdn.example.com" }] },
  };
  ```

---

## 2. `next/font` (Zero Layout Shift Fonts)

`next/font/google` downloads Google Fonts **at build time** and serves them directly from your own domain—**no browser request to Google**, and **zero layout shift / FOIT / FOUT**!

```tsx
// app/layout.tsx
import { Inter } from "next/font/google";
// For local project fonts: import localFont from "next/font/local";

const inter = Inter({
	subsets: ["latin"],
	weight: ["400", "600", "700"], // Load ONLY weights you actually use!
	display: "swap",
});

export default function RootLayout({ children }: { children: React.ReactNode }) {
	return (
		<html lang="en">
			<body className={inter.className}>{children}</body>
		</html>
	);
}
```

---

## 3. Code Splitting & Dynamic Imports (`next/dynamic`) (Sample Paper Q.4(b)!)

- **Automatic Route-Level Code Splitting:** Every `page.tsx` gets its own JS chunk automatically—visiting `/` never downloads `/admin`'s code!
- **Manual Component-Level Splitting (`next/dynamic`):** Lazy-load heavy widgets (charts, rich-text editors, admin panels, maps) inside a page only when needed:

```tsx
import dynamic from "next/dynamic";

const HeavyChart = dynamic(() => import("@/components/HeavyChart"), {
	loading: () => <p>Loading chart...</p>,
});
```

### `next/dynamic` vs. `React.lazy()` & `{ ssr: false }`
| Feature | `React.lazy()` | `next/dynamic()` |
| :--- | :--- | :--- |
| **SSR Support** | No | **Yes (by default)** |
| **Loading Fallback** | Requires `<Suspense>` | Built-in `loading` option |
| **Browser-only (`window` / Maps)** | N/A | `{ ssr: false }` *(MUST be inside a `"use client"` file!)* |

```tsx
// Client Component ONLY! (ssr: false throws build error in a Server Component)
"use client";
import dynamic from "next/dynamic";
const Map = dynamic(() => import("./Map"), { ssr: false });
```

---

## 4. Core Web Vitals & Third-Party Scripts

- **Core Web Vitals (MCQs #283–#285!):**
  - **LCP (Largest Contentful Paint):** Loading performance—when main content appears.
  - **INP (Interaction to Next Paint):** Responsiveness to user clicks/interactions.
  - **CLS (Cumulative Layout Shift):** Unexpected visual page jumping (`next/image` & `next/font` fix this!).
- **Inspecting Bundle Size:** **`@next/bundle-analyzer`** shows which dependencies bloat your JS bundle (MCQ #291!).
- **Third-Party Scripts:** **`<Script>`** from `"next/script"` (e.g., `strategy="lazyOnload"` loads scripts during browser idle time — MCQs #288–#289!).

---

## Exam Trap Alerts!

- **Trap 1:** *"Putting `{ ssr: false }` in `dynamic(...)` inside a Server Component."* → **BUILD ERROR!** `ssr: false` is ONLY allowed inside a **`"use client"`** component!
- **Trap 2:** *"Using `<Image fill />` inside a normal `<div>` without `position: relative` or dimensions."* → Breaks layout; parent MUST have `position: relative` and a height/width!
- **Trap 3:** *"Does `next/font/google` fetch fonts from Google servers on every visitor's page load?"* → **NO!** It downloads them at **build time** and self-hosts them from your domain! (MCQ #280!)
- **Trap 4:** *"Adding `'use client'` to every component."* → Largest bundle-size killer! Keep components as Server Components unless interactivity is needed!

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q85. ⭐ Explain `next/image` and `next/font` with an example of each. What performance benefits does each one provide? `[3]`

**Answer:**
1. **`next/image`:** Next.js's `<Image>` component replaces `<img>` to automatically serve **WebP/AVIF** formats, resize responsively (`sizes`), **lazy-load** below-the-fold images by default, and prevent **layout shift (CLS)** by reserving space via `width`/`height` (or `fill`).
   ```tsx
   import Image from "next/image";
   <Image src="/images/product.jpg" alt="Laptop" width={800} height={600} />
   ```
2. **`next/font`:** Loads Google Fonts (`next/font/google`) or local fonts (`next/font/local`) at **build time** and self-hosts them from your domain—eliminating extra external browser requests, Flash of Invisible/Unstyled Text (FOIT/FOUT), and font layout shifts.
   ```tsx
   import { Inter } from "next/font/google";
   const inter = Inter({ subsets: ["latin"], weight: ["400", "700"] });
   // Apply in RootLayout: <body className={inter.className}>{children}</body>
   ```

---

### Q86. ⭐ What is code splitting? Explain how dynamic imports using `next/dynamic` reduce the bundle size, with an example. `[3]` *(Matches Sample Paper Q.4(b)!)*

**Answer:**
1. **What Is Code Splitting?** Code splitting breaks one large JavaScript bundle into smaller chunks so the browser downloads only the code required for the current route or interaction instead of downloading everything upfront.
2. **How `next/dynamic` Reduces Initial Bundle Size:** While Next.js automatically splits code per route (`page.tsx`), `next/dynamic` performs **manual component-level splitting**—deferring heavy components (charts, modals, rich editors, admin panels) into separate chunks loaded only when actually rendered.
3. **Example:**
   ```tsx
   "use client";
   import { useState } from "react";
   import dynamic from "next/dynamic";

   const HeavyChart = dynamic(() => import("@/components/HeavyChart"), {
   	loading: () => <p>Loading chart...</p>,
   });

   export default function AnalyticsPage() {
   	const [show, setShow] = useState(false);
   	return (
   		<div>
   			<button onClick={() => setShow(true)}>Show Chart</button>
   			{show && <HeavyChart />}
   		</div>
   	);
   }
   ```

---

### Q87. Why does web performance matter? Explain how a slow website affects users and SEO. `[3]`

**Answer:**
1. **Impact on Users:** Even a functionally correct app delivers a frustrating experience if large images, heavy JS bundles, slow fonts, or request waterfalls delay loading or cause layout jumping (CLS) and sluggish button responses (INP)—causing visitors to abandon pages and lowering conversions.
2. **Impact on SEO:** Search engines evaluate Core Web Vitals (**LCP**, **INP**, **CLS**) and page speed when ranking public pages; faster, server-rendered, responsive sites rank better and retain organic traffic.

---

### Q88. What causes large JavaScript bundles in a Next.js application, and how can they be reduced? `[3]`

**Answer:**
1. **Common Causes:** Overusing `"use client"` on pages that don't need interactivity, installing large/unused packages, importing heavy chart libraries or rich-text editors eagerly, and duplicate dependencies.
2. **How to Reduce Bundle Size:**
   - Keep components as **Server Components** by default (0 component JS sent to browser) and isolate `"use client"` to small leaf buttons.
   - Use **`next/dynamic`** to lazy-load heavy optional components.
   - Remove unused packages and inspect chunk sizes with **`@next/bundle-analyzer`**.

---

### Q89. Explain the performance features of Next.js with examples: `next/image`, `next/font`, code splitting and dynamic imports, and avoiding unnecessary Client Components. `[6]`

**Answer:**
**1. Overview:**
Next.js optimizes loading speed, Core Web Vitals (**LCP, INP, CLS**), and bundle size across images, fonts, JavaScript delivery, and rendering architecture.

**2. Four Core Performance Features (with Examples):**
1. **`next/image` (Image Optimization):** Automatically serves WebP/AVIF, lazy-loads below-the-fold images, resizes via `sizes`, and prevents CLS with `width`/`height` (or `fill` + `remotePatterns` in `next.config.ts`).
   ```tsx
   <Image src="/images/hero.jpg" alt="Hero" width={1200} height={600} />
   ```
2. **`next/font` (Self-Hosted Font Optimization):** Downloads Google/local fonts at build time so browsers make zero external Google font requests and suffer zero font layout shift.
   ```tsx
   const inter = Inter({ subsets: ["latin"], weight: ["400", "600"] });
   // <body className={inter.className}>
   ```
3. **Code Splitting & Dynamic Imports (`next/dynamic`):** Next.js automatically splits JS by route (`page.tsx`), and `next/dynamic` lazy-loads heavy optional components (with `{ loading }` or `{ ssr: false }` inside Client Components for browser-only libraries like maps):
   ```tsx
   const HeavyChart = dynamic(() => import("@/components/HeavyChart"), {
   	loading: () => <p>Loading...</p>,
   });
   ```
4. **Avoiding Unnecessary Client Components:** Server Components run strictly on the server and ship **zero component JS** to the browser. Never mark an entire `ProductPage` as `"use client"` when only a small `<AddToCartButton />` needs `onClick` or `useState`.

**3. Conclusion:**
Combining Server Components, `next/image`, `next/font`, and `next/dynamic` minimizes client JavaScript, avoids layout shift, and speeds up initial paint without manual Webpack tuning.

---

## Rapid-Fire MCQ Arena (Official Bank #274–#293 + Sample Paper)

274. *(Also Sample Paper Q.1 #10)* Component to display optimized images in Next.js? → **(A)** `<img>` **(B)** `<Img>` **(C)** `<Picture>` **(D)** `<Image>` from `next/image`
275. Function to lazy-load a component only when needed? → **(A)** `dynamic()` from `next/dynamic` **(B)** `loadComponent()` **(C)** `lazyImport()` **(D)** `defer()`
276. How does `next/image` prevent layout shift? → **(A)** Load all first **(B)** Requiring `width`/`height` (or `fill`) so space is reserved **(C)** Remove mobile **(D)** Text
277. Default loading for images below viewport in `next/image`? → **(A)** Lazily when near viewport **(B)** Never **(C)** All at once **(D)** On click
278. `next.config.ts` option allowing external domain images? → **(A)** `images.cdn` **(B)** `allowAll` **(C)** `externalImages` **(D)** `images.remotePatterns`
279. What does `fill` prop on `<Image>` do? → **(A)** Full screen **(B)** Color fill **(C)** Makes image fill its parent element **(D)** Repeat
280. How does `next/font/google` load Google Fonts? → **(A)** Every request **(B)** Downloads at build time and serves from your own domain **(C)** Images **(D)** Mobile only
281. Main benefit of `next/font`? → **(A)** Animations **(B)** No layout shift from fonts & no extra browser request to Google **(C)** Translate **(D)** Remove CSS
282. Module to load local font file stored in project? → **(A)** `next/local-font` **(B)** `next/assets` **(C)** `next/font/google` **(D)** `next/font/local`
283. Core Web Vital measuring unexpected layout shifts? → **(A)** TTFB **(B)** INP **(C)** CLS **(D)** LCP
284. What does LCP stand for? → **(A)** Largest Contentful Paint **(B)** Last Content **(C)** Largest Component **(D)** Layout Content
285. Core Web Vital measuring responsiveness to user interactions? → **(A)** CLS **(B)** FCP **(C)** INP **(D)** LCP
286. What does `ssr: false` in `dynamic(() => import("./Map"), { ssr: false })` do? → **(A)** Disables **(B)** Renders component only in browser **(C)** Server only **(D)** Caches
287. What is code splitting? → **(A)** Splitting JS into smaller chunks loaded only when needed **(B)** Splitting CSS **(C)** Splitting DB **(D)** Splitting URL
288. `next/script` strategy loading script during browser idle time? → **(A)** `eager` **(B)** `beforeInteractive` **(C)** `afterInteractive` **(D)** `lazyOnload`
289. Component to load third-party scripts in Next.js? → **(A)** `<Load>` **(B)** `<Js>` **(C)** `<Script>` from `next/script` **(D)** `<script>`
290. Modern image formats `next/image` can serve automatically? → **(A)** WebP and AVIF **(B)** GIF **(C)** PDF/SVG **(D)** BMP/TIFF
291. Tool showing what makes a Next.js JS bundle large? → **(A)** `zod` **(B)** `@next/bundle-analyzer` **(C)** `@next/font` **(D)** `next-sitemap`
292. Practice reducing JS sent to browser? → **(A)** Disable `next/image` **(B)** Heavy root imports **(C)** `"use client"` everywhere **(D)** Keep Server Components unless interactive
293. `<Image>` prop important for accessibility? → **(A)** `sizes` **(B)** `alt` **(C)** `quality` **(D)** `fill`

<details>
<summary><strong>Check Answer Key (#274–#293)</strong></summary>

274. **(D)** &nbsp; 275. **(A)** &nbsp; 276. **(B)** &nbsp; 277. **(A)** &nbsp; 278. **(D)** &nbsp; 279. **(C)** &nbsp; 280. **(B)** &nbsp; 281. **(B)** &nbsp; 282. **(D)** &nbsp; 283. **(C)**
284. **(A)** &nbsp; 285. **(C)** &nbsp; 286. **(B)** &nbsp; 287. **(A)** &nbsp; 288. **(D)** &nbsp; 289. **(C)** &nbsp; 290. **(A)** &nbsp; 291. **(B)** &nbsp; 292. **(D)** &nbsp; 293. **(B)**

</details>

---

## 60-Second Memory Cheat Sheet

- **`<Image>` (`next/image`):** WebP/AVIF + auto lazy-load + `width`/`height` or `fill` (stops **CLS**) + **`images.remotePatterns`**.
- **`next/font`:** Build-time self-hosted Google/local fonts (**zero** external request, **zero** CLS).
- **`next/dynamic`:** Manual component chunk splitting (`{ ssr: false }` ONLY in Client Components!).
- **Core Web Vitals:** **LCP** (load) | **INP** (interaction) | **CLS** (layout shift).
- **`@next/bundle-analyzer`** & **`<Script strategy="lazyOnload">`** & **Server Components by default**!
