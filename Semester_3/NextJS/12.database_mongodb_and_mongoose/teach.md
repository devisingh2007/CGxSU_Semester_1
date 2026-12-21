# Module 12: Database Integration (MongoDB & Mongoose) — Study & Project Guide

> **Subject:** Full Stack Development (BECE0303) | **Stack:** Next.js 16 + MongoDB + Mongoose
> **Exam Scope Note:** *Topic 12 is omitted from the 100-question theory Question Bank, so study this guide for your E-commerce practical project, viva, and full-stack coding understanding!*

---

## The Big Idea in 30 Seconds

In a traditional Express server, your app boots **once** and opens **one** MongoDB connection that stays alive forever.

In Next.js (serverless & dev hot-reloading), your modules can reload repeatedly across requests! If you call `mongoose.connect()` blindly every time, you will open **hundreds of duplicate connections** and crash MongoDB!

**The Fix (`lib/mongodb.ts`):** Cache the connection inside **`global.mongooseCache`** so Next.js reuses the existing connection across hot reloads and concurrent calls!

```text
Server Entry (Route Handler or Server Action)
       ↓
connectToDatabase()  ──► Already cached on global? ──Yes──► Reuse instant connection!
       │
       No
       ▼
mongoose.connect(MONGODB_URI) ──► Save in global.mongooseCache
       ↓
Mongoose Model (models/Product.ts) ──► MongoDB Atlas / Local
```

---

## 1. Setup & Environment Security

```bash
npm install mongoose
```

Store your URI strictly as a **server-only** variable inside `.env.local` (NEVER prefix with `NEXT_PUBLIC_`, NEVER commit `.env.local` to Git):

```env
MONGODB_URI="mongodb://127.0.0.1:27017/ecommerce"
```

---

## 2. Reusable Cached Connection (`lib/mongodb.ts`)

```ts
import mongoose from "mongoose";

const MONGODB_URI = process.env.MONGODB_URI;
if (!MONGODB_URI) throw new Error("Please define MONGODB_URI in .env.local");

type MongooseCache = {
	conn: typeof mongoose | null;
	promise: Promise<typeof mongoose> | null;
};

declare global {
	// eslint-disable-next-line no-var
	var mongooseCache: MongooseCache | undefined;
}

const cached = global.mongooseCache ?? { conn: null, promise: null };
global.mongooseCache = cached;

export async function connectToDatabase() {
	if (cached.conn) return cached.conn;

	if (!cached.promise) {
		cached.promise = mongoose.connect(MONGODB_URI, { bufferCommands: false });
	}

	try {
		cached.conn = await cached.promise;
	} catch (err) {
		cached.promise = null; // Reset failed promise so future attempts can retry!
		throw err;
	}
	return cached.conn;
}
```

---

## 3. Mongoose Schema & Model (`models/Product.ts`)

Notice the **dev hot-reload guard** at the bottom—without `mongoose.models.Product || ...`, Next.js throws `OverwriteModelError: Cannot overwrite Product model once compiled`:

```ts
import mongoose, { Schema } from "mongoose";

const productSchema = new Schema(
	{
		name: { type: String, required: true, trim: true },
		description: { type: String, trim: true },
		price: { type: Number, required: true, min: 0 },
		stock: { type: Number, required: true, default: 0, min: 0 },
	},
	{ timestamps: true }, // Auto-adds createdAt & updatedAt!
);

const Product =
	mongoose.models.Product || mongoose.model("Product", productSchema);

export default Product;
```

---

## 4. Using Mongoose in Route Handlers vs. Server Actions

### A. Inside a Route Handler (`app/api/products/route.ts`)
```ts
import { NextResponse } from "next/server";
import { connectToDatabase } from "@/lib/mongodb";
import Product from "@/models/Product";

export async function GET() {
	await connectToDatabase();
	const products = await Product.find().sort({ createdAt: -1 });
	return NextResponse.json({ products }, { status: 200 });
}

export async function POST(request: Request) {
	await connectToDatabase();
	const body = await request.json();
	// Note: always validate body with Zod in production!
	const product = await Product.create({
		name: body.name,
		description: body.description,
		price: body.price,
		stock: body.stock,
	});
	return NextResponse.json({ product }, { status: 201 });
}
```

### B. Inside a Server Action (`app/products/actions.ts`)
```ts
"use server";
import { revalidatePath } from "next/cache";
import { connectToDatabase } from "@/lib/mongodb";
import Product from "@/models/Product";

export async function createProduct(formData: FormData) {
	await connectToDatabase();
	// Validate FormData on the server before saving!
	await Product.create({
		name: String(formData.get("name") ?? ""),
		description: String(formData.get("description") ?? ""),
		price: Number(formData.get("price")),
		stock: Number(formData.get("stock")),
	});
	revalidatePath("/products"); // Refresh the product listing cache!
}
```

---

## Quick Viva / Trap Checklist

1. **Why cache `cached.promise` AND `cached.conn`?** So two concurrent requests arriving before the first connection finishes share the **same** connecting promise instead of opening 2 DB connections!
2. **Why `mongoose.models.Product || mongoose.model(...)`?** Prevents Mongoose model recompilation crashes during Next.js hot reloads.
3. **Can a Client Component import `models/Product.ts` or read `MONGODB_URI`?** **NEVER!** Database operations must run strictly on the server (Server Components, Route Handlers, Server Actions).
4. **What does `{ timestamps: true }` add?** Automatic `createdAt` and `updatedAt` fields on every document.
