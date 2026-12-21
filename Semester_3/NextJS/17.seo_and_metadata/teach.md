# Module 17: SEO & Metadata — Exam Mastery Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 (App Router) + TypeScript
> **Exam Priority:** High (Covers **QB Q.90–Q.95**, **Sample Paper Q.5(a)**, **MCQs #294–#310**)

---

## The Big Idea in 30 Seconds

Think of your website like a **bookshop on Google Street**:
- **`metadata` / `generateMetadata()`** = The book's front cover & title (`<title>`, `<meta description>`)!
- **Open Graph (`openGraph`) & Twitter tags** = The pretty link preview card when someone shares your URL on WhatsApp, LinkedIn, or X!
- **Canonical URL (`alternates.canonical`)** = Telling Google *"This is the ONE official URL; ignore `?sort=price&ref=123` duplicates!"*
- **`app/sitemap.ts` (`/sitemap.xml`)** = The complete map of every **public** page you want Google to discover.
- **`app/robots.ts` (`/robots.txt`)** = The "Welcome / Please Don't Index" sign for search bots (**NOT** a lock—use Auth for real security!).

---

## 1. Metadata API: Static vs. Dynamic (Server Components ONLY!)

> **Golden Rule:** Metadata can **ONLY** be exported from **Server Components** (`page.tsx` or `layout.tsx`)—NEVER from a `"use client"` file!

### A. Layout Inheritance + Title Template + `metadataBase` (`app/layout.tsx`)
```tsx
import type { Metadata } from "next";

export const metadata: Metadata = {
	metadataBase: new URL("https://example.com"), // Base URL for resolving relative OG images!
	title: {
		default: "Example Store",
		template: "%s | Example Store", // Child "Products" → "Products | Example Store"
	},
	description: "Shop technology products at Example Store.",
};
```

### B. Static vs. Dynamic Metadata
```tsx
// Static Metadata (fixed pages like /products, /about)
export const metadata: Metadata = {
	title: "Products",
	description: "Browse our latest products.",
	alternates: { canonical: "https://example.com/products" },
};

// Dynamic Metadata (routes like /products/[id])
export async function generateMetadata({ params }: { params: Promise<{ id: string }> }): Promise<Metadata> {
	const { id } = await params;
	const product = await getProduct(id); // Deduped with page's getProduct(id) via Request Memoization!

	return {
		title: product.name,
		description: product.description,
		alternates: { canonical: `https://example.com/products/${id}` },
		openGraph: {
			title: product.name,
			description: product.description,
			images: [{ url: product.image, width: 1200, height: 630, alt: product.name }],
		},
		twitter: {
			card: "summary_large_image",
			title: product.name,
			description: product.description,
			images: [product.image],
		},
	};
}
```

---

## 2. `sitemap.ts`, `robots.ts` & Private Pages (Sample Paper Q.5(a)!)

| Special File | Generated URL | Purpose |
| :--- | :--- | :--- |
| **`app/sitemap.ts`** | **`/sitemap.xml`** | Gives crawlers a list of public, indexable URLs (dynamic + static) |
| **`app/robots.ts`** | **`/robots.txt`** | Tells crawlers which routes they may crawl (`allow` / `disallow`) + points to sitemap |
| **`app/opengraph-image.tsx`** | Social preview image | Dynamically generates social sharing image for a route |

```tsx
// app/sitemap.ts
import type { MetadataRoute } from "next";

export default async function sitemap(): Promise<MetadataRoute.Sitemap> {
	const products = await getProducts();
	return [
		{ url: "https://example.com", lastModified: new Date() },
		{ url: "https://example.com/products", lastModified: new Date() },
		...products.map((p) => ({ url: `https://example.com/products/${p.id}`, lastModified: p.updatedAt })),
	];
}
```
```tsx
// app/robots.ts
import type { MetadataRoute } from "next";

export default function robots(): MetadataRoute.Robots {
	return {
		rules: { userAgent: "*", allow: "/", disallow: ["/admin/", "/dashboard/"] },
		sitemap: "https://example.com/sitemap.xml",
	};
}
```

### Protecting Private Pages from Indexing
Private pages (`/dashboard`, `/account`, `/admin`) shouldn't appear in search results or waste crawl budget:
1. Exclude them from `sitemap.ts`.
2. Add **`robots: { index: false }`** in metadata (MCQ #302!).
3. Protect access with real authentication & authorization (remember: **`robots.txt` is NOT security!**).

---

## 3. Semantic HTML & Structured Data (JSON-LD)

- **Semantic HTML:** `<main>` for primary content, `<article>` for products/posts, logical `<h1> → <h2> → <h3>` hierarchy (don't pick heading tags just for font size!), descriptive `<Link>` text.
- **JSON-LD (`<script type="application/ld+json">`):** Schema.org structured data (`"@type": "Product"`, price, availability) matching visible page content accurately!

---

## Exam Trap Alerts!

- **Trap 1:** *"Exporting `export const metadata = ...` inside a `'use client'` file."* → **NOT ALLOWED!** Keep metadata in the Server Component page/layout and import interactive Client Components inside it! (MCQ #306!)
- **Trap 2:** *"Does calling `getProduct(id)` in both `generateMetadata` and `ProductPage` make 2 network requests?"* → **NO! Only ONCE**, thanks to **Request Memoization**! (MCQ #304!)
- **Trap 3:** *"What is the recommended Open Graph image size?"* → **`1200 × 630` pixels**! (MCQ #301!)
- **Trap 4:** *"Does `disallow: ['/admin/']` in `robots.ts` block hackers from visiting `/admin`?"* → **NO!** `robots.txt` is a polite crawler hint, **not** security!

---

## Professor's Question Bank Solutions (Exam-Ready Format)

### Q90. ⭐ What are `sitemap.ts` and `robots.ts` in Next.js? Explain the purpose of each in SEO, with an example of each. `[3]` *(Matches Sample Paper Q.5(a)!)*

**Answer:**
1. **`app/sitemap.ts` (generates `/sitemap.xml`):** Lists all important public, indexable static and dynamic URLs of your site so search engines discover and crawl them efficiently (exclude private routes like `/admin` or `/dashboard`).
   ```tsx
   import type { MetadataRoute } from "next";
   export default function sitemap(): MetadataRoute.Sitemap {
   	return [
   		{ url: "https://example.com", lastModified: new Date() },
   		{ url: "https://example.com/products", lastModified: new Date() },
   	];
   }
   ```
2. **`app/robots.ts` (generates `/robots.txt`):** Gives search crawlers rules on which paths they are allowed or disallowed from crawling and points to the sitemap URL. *(Note: `robots.txt` is a crawl instruction, not a security mechanism!)*
   ```tsx
   import type { MetadataRoute } from "next";
   export default function robots(): MetadataRoute.Robots {
   	return {
   		rules: { userAgent: "*", allow: "/", disallow: ["/admin/", "/dashboard/"] },
   		sitemap: "https://example.com/sitemap.xml",
   	};
   }
   ```

---

### Q91. What are Open Graph tags? Why are they important when a page is shared on social media? Explain with an example. `[3]`

**Answer:**
1. **Definition:** **Open Graph (OG) tags** are metadata fields (`og:title`, `og:description`, `og:image`, `og:type`) that control how a rich preview card looks when someone shares your URL on social media or messaging apps (LinkedIn, WhatsApp, Facebook, Slack).
2. **Why Important:** Clean titles, descriptions, and `1200 × 630` preview images make shared product/article links trustworthy and dramatically improve click-through rates instead of showing plain bare links.
3. **Example:**
   ```tsx
   export const metadata = {
   	openGraph: {
   		title: "MacBook Pro",
   		description: "Powerful laptop for professionals.",
   		images: ["/images/macbook-pro-preview.jpg"],
   		type: "website",
   	},
   };
   ```

---

### Q92. ⭐ Explain the Metadata API in Next.js. Explain static metadata using the `metadata` object and dynamic metadata using `generateMetadata()`, with an example of each. `[3]`

**Answer:**
In the App Router, metadata must be exported from **Server Components** (`page.tsx` or `layout.tsx`), never Client Components:
1. **Static Metadata (`export const metadata`):** Used when title and description are fixed.
   ```tsx
   import type { Metadata } from "next";
   export const metadata: Metadata = {
   	title: "Products",
   	description: "Browse our latest products.",
   };
   ```
2. **Dynamic Metadata (`generateMetadata()`):** Used when metadata depends on dynamic route parameters (`[id]`) or fetched database data (deduplicated with page fetches via Request Memoization).
   ```tsx
   export async function generateMetadata({ params }: { params: Promise<{ id: string }> }): Promise<Metadata> {
   	const { id } = await params;
   	const product = await getProduct(id);
   	return { title: product.name, description: product.description };
   }
   ```

---

### Q93. What is a canonical URL? Why is it important for SEO? Explain with an example. `[3]`

**Answer:**
1. **Definition:** A **canonical URL** tells search engines which URL is the single official/preferred version of a page when the same content is reachable via multiple URLs (e.g., `?sort=price`, `?category=phones`, or tracking parameters).
2. **Why Important:** Prevents search engines from splitting ranking signals across duplicate URLs or treating parameterized variants as duplicate content.
3. **Example:**
   ```tsx
   export const metadata = {
   	alternates: {
   		canonical: "https://example.com/products/123",
   	},
   };
   ```

---

### Q94. Why should private pages, such as a user dashboard, not be indexed by search engines? How can you prevent them from being indexed? `[3]`

**Answer:**
1. **Why Avoid Indexing Private Pages:** Pages like `/dashboard`, `/account`, and `/admin` contain user-specific or sensitive operational views meant only for authenticated users—indexing them adds zero public search value, wastes crawler budget, and risks exposing private routes.
2. **How to Prevent Indexing:**
   - **Authentication & Authorization:** Protect pages on the server (`auth()` + `redirect("/login")`)—real security!
   - **Metadata `noindex`:** Set `export const metadata = { robots: { index: false } };`.
   - **Exclude from `sitemap.ts` & list in `robots.ts` `disallow`** (`/admin/`, `/dashboard/`).

---

### Q95. ⭐ Explain SEO and metadata in Next.js with examples. Cover static metadata using the `metadata` object, dynamic metadata using `generateMetadata()`, Open Graph tags, and `sitemap.ts` and `robots.ts`. `[6]`

**Answer:**
**1. Overview:**
Next.js supports SEO for public pages via server-rendered HTML plus built-in Metadata APIs (which work strictly in Server Components).

**2. Static Metadata & Layout Templates:**
```tsx
// app/layout.tsx
export const metadata: Metadata = {
	metadataBase: new URL("https://example.com"),
	title: { default: "My Shop", template: "%s | My Shop" },
	description: "Online store",
};

// app/products/page.tsx (renders "Products | My Shop")
export const metadata: Metadata = { title: "Products" };
```

**3. Dynamic Metadata (`generateMetadata`) + Open Graph:**
```tsx
export async function generateMetadata({ params }: { params: Promise<{ id: string }> }): Promise<Metadata> {
	const { id } = await params;
	const product = await getProduct(id);
	return {
		title: product.name,
		description: product.description,
		alternates: { canonical: `https://example.com/products/${id}` },
		openGraph: {
			title: product.name,
			description: product.description,
			images: [{ url: product.image, width: 1200, height: 630, alt: product.name }],
		},
	};
}
```
Open Graph tags control link preview cards when shared on social media.

**4. `sitemap.ts` & `robots.ts`:**
- **`app/sitemap.ts`** generates **`/sitemap.xml`** listing all public static and dynamic product URLs.
- **`app/robots.ts`** generates **`/robots.txt`** telling bots what paths to crawl (`allow: "/"`, `disallow: ["/admin/", "/dashboard/"]`) and where the sitemap lives. *(Remember: `robots.txt` is not security—protect private routes with server-side auth.)*

---

## Rapid-Fire MCQ Arena (Official Bank #294–#310)

294. Function creating dynamic titles/descriptions from route params? → **(A)** `getStaticProps` **(B)** `setTitle` **(C)** `generateMetadata` **(D)** `useMetadata`
295. File telling search engines which pages they may crawl? → **(A)** `manifest.ts` **(B)** `sitemap.ts` **(C)** `metadata.ts` **(D)** `robots.ts`
296. File giving search engines a list of URLs on your website? → **(A)** `sitemap.ts` **(B)** `route.ts` **(C)** `robots.ts` **(D)** `layout.tsx`
297. How is static metadata added to a page or layout? → **(A)** `document.title` **(B)** `useMetadata` **(C)** `<Head>` **(D)** `export const metadata = { ... }`
298. What do Open Graph tags control? → **(A)** Caching **(B)** Speed **(C)** How a link preview looks when shared on social media **(D)** Login
299. Make every page title end with `| My Shop`? → **(A)** `title: { template: "%s | My Shop", default: "My Shop" }` **(B)** `suffix` **(C)** `titleSuffix` **(D)** `+`
300. How is a canonical URL set in Metadata API? → **(A)** `openGraph` **(B)** `alternates: { canonical: "https://example.com/page" }` **(C)** `canonical: true` **(D)** `robots`
301. Recommended size for an Open Graph image? → **(A)** 300×50 **(B)** 100×100 **(C)** 1200 × 630 pixels **(D)** 1920×1920
302. Stop search engines from indexing a page? → **(A)** `robots: { index: false }` in metadata **(B)** `noindex.tsx` **(C)** Remove layout **(D)** `force-static`
303. What is `metadataBase` used for? → **(A)** Font **(B)** Setting base URL to resolve relative URLs in metadata **(C)** DB URL **(D)** API URL
304. If `generateMetadata` and the page both fetch same data, how many fetches happen in one render? → **(A)** 0 **(B)** 3 **(C)** 2 **(D)** Once (Request Memoization)
305. What is JSON-LD used for? → **(A)** Forms **(B)** Adding structured data helping search engines understand page **(C)** Sessions **(D)** Fonts
306. Can `metadata` be exported from a Client Component? → **(A)** Always **(B)** Layouts **(C)** With `"use client"` **(D)** No, only from Server Components
307. URL generated by `app/sitemap.ts`? → **(A)** `/sitemap.xml` **(B)** `/sitemap.ts` **(C)** `/api/sitemap` **(D)** `/sitemap.json`
308. URL generated by `app/robots.ts`? → **(A)** `/api/robots` **(B)** `/robots.json` **(C)** `/robots.txt` **(D)** `/robots.ts`
309. What does SEO stand for? → **(A)** Site Error **(B)** Search Engine Optimization **(C)** Server Engine **(D)** Secure Encrypted
310. Special file generating social sharing image for a route? → **(A)** `og.tsx` **(B)** `preview.tsx` **(C)** `opengraph-image.tsx` **(D)** `share-image.tsx`

<details>
<summary><strong>Check Answer Key (#294–#310)</strong></summary>

294. **(C)** &nbsp; 295. **(D)** &nbsp; 296. **(A)** &nbsp; 297. **(D)** &nbsp; 298. **(C)** &nbsp; 299. **(A)** &nbsp; 300. **(B)** &nbsp; 301. **(C)** &nbsp; 302. **(A)** &nbsp; 303. **(B)**
304. **(D)** &nbsp; 305. **(B)** &nbsp; 306. **(D)** &nbsp; 307. **(A)** &nbsp; 308. **(C)** &nbsp; 309. **(B)** &nbsp; 310. **(C)**

</details>

---

## 60-Second Memory Cheat Sheet

- **Server Components ONLY:** `export const metadata` (static) & `generateMetadata()` (dynamic, Request-Memoized).
- **`title: { template: "%s | My Shop", default: "My Shop" }`** + **`metadataBase`**.
- **OG image = `1200 × 630`** | **Canonical = `alternates: { canonical }`** | **Noindex = `robots: { index: false }`**.
- **`app/sitemap.ts` → `/sitemap.xml`** | **`app/robots.ts` → `/robots.txt`** *(NOT security!)*.
