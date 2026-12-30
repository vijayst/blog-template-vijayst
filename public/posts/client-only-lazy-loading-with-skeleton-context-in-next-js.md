---
slug: client-only-lazy-loading-with-skeleton-context-in-next-js
title: Client‑Only Lazy Loading with Skeleton Context in Next.js
description: Create a client‑only HOC that lazy‑loads components in Next.js, shows a skeleton via Context, and disables SSR.
author: Vijay Thirugnanam
coverImage: ""
type: kb
createdTime: 2026-09-20T01:53:18.265Z
updatedTime: 2026-09-20T01:53:18.265Z
chatId: 8a7354f6-09cd-444f-93f3-60a51f0a6f42
redirects: []
---
## Overview  

The snippet defines a **higher‑order component** called `clientOnly`.  
When you invoke it like  

```tsx
const FancyChart = clientOnly(() => import("./FancyChart"));
```  

you get back a new component that  

1. **Loads the real component lazily** (only in the browser).  
2. Shows a **skeleton/placeholder UI** while the component is being fetched.  
3. Passes that skeleton to the lazy‑loaded component **through React Context** rather than a normal prop.

Below we break down every line, explain the concepts it uses, and show how you would actually use the helper in a Next.js app.

---

## 1. `"use client"` – telling Next.js this file runs in the browser  

```ts
"use client";
```  

* In Next 13+ (the App Router) files are **server‑only** by default.  
* Adding `"use client"` at the top tells Next.js: *“this file (and everything it imports) must be bundled for the client”*.  
* This is required because we’ll be using client‑side only APIs (`useContext`, `dynamic`, etc.).

---

## 2. Imports  

```ts
import dynamic from "next/dynamic";
import {
  createContext,
  useContext,
  type ComponentType,
  type ReactNode,
} from "react";

import { withPreviewDelay } from "@/lib/preview-delay";
```

| Import | What it is | Why we need it |
|--------|------------|----------------|
| `dynamic` (from `next/dynamic`) | A wrapper that lets you **import a component on demand** (code‑splitting). Internally it uses `React.lazy` + `Suspense`. | We want to load a component **only on the client** and show a fallback while it’s loading. |
| `createContext` / `useContext` | Core React hooks for **Context** – a way to share a value with any descendant component **without passing it through props**. | We will store the skeleton UI in a context so the loading component can read it without us having to thread a prop through the lazy component. |
| `ComponentType` | TypeScript type that represents a React component that receives props of type `P`. | Used to type‑check the lazy‑loaded component. |
| `ReactNode` | Anything React can render (`string`, JSX, `null`, an array, etc.). | The type of the skeleton placeholder. |
| `withPreviewDelay` | A small utility (not shown) that likely **adds an artificial delay** in development/preview mode so the loading UI is visible long enough to be useful. | Wraps the loader to make the fallback visible during preview. |

---

## 3. Creating a Context for the skeleton UI  

```ts
const SkeletonContext = createContext<ReactNode>(null);
```

* `SkeletonContext` holds **one piece of data**: the skeleton UI that should be shown while the lazy component is loading.  
* The generic `<ReactNode>` tells TypeScript that the context value can be **any renderable React element** (or `null`).  

### Why use a context instead of a prop?  

| Prop‑drilling | Context |
|---------------|---------|
| You must pass `skeleton={…}` through **every** intermediate component between the caller and the lazy component. | The skeleton lives in a **global place** that any descendant can read, no matter how deep the tree is. |
| Hard to maintain when the component hierarchy changes. | Clean separation: the caller decides *what* the skeleton looks like, the lazy component just reads it. |
| The lazy component rendered by `next/dynamic` receives **no props** while it is in its loading state – Next.js only gives it a **`loading` component**. | By putting the skeleton in context, the `loading` component (which we provide) can read it directly. |

---

## 4. Loading component that reads the skeleton from the context  

```tsx
function SkeletonFromContext() {
  return useContext(SkeletonContext);
}
```

* When the lazy component is still loading, **Next.js will render the component we passed as the `loading` option** (see later).  
* `SkeletonFromContext` is that loading component.  
* It simply calls `useContext(SkeletonContext)` and returns whatever was stored there – the skeleton UI.  
* Because it’s a regular React component, it can use hooks (`useContext`), something you cannot do in a plain function.

---

## 5. The `clientOnly` higher‑order component  

```ts
export function clientOnly<P extends object>(
  loader: () => Promise<{ default: ComponentType<P> }>
) {
  // …
}
```

### What the signature means  

| Piece | Meaning |
|-------|---------|
| `P extends object` | Generic type variable for the **props** that the lazily loaded component expects. |
| `loader: () => Promise<{ default: ComponentType<P> }>` | A **function** that, when called, returns a **dynamic import** promise. The promise resolves to a module whose `default` export is a React component that expects props of type `P`. |
| `clientOnly` returns a **new component** that you can render in your UI. |

---

### 5.1 Build the lazy component with `next/dynamic`

```ts
const Lazy = dynamic(() => withPreviewDelay(loader), {
  ssr: false,
  loading: SkeletonFromContext,
});
```

| Option | Explanation |
|--------|-------------|
| `() => withPreviewDelay(loader)` | `dynamic` expects a function that returns a promise. We first wrap `loader` with `withPreviewDelay` (maybe to add a small timeout for demo purposes) and then return it. |
| `ssr: false` | **Server‑Side Rendering is disabled** for this component. The server will never try to render it; it will just output a placeholder (or nothing). This is crucial for components that rely on browser‑only APIs (`window`, `document`, etc.). |
| `loading: SkeletonFromContext` | While the promise is pending, **render this component**. In our case it reads the skeleton from context and displays it. |

Result: `Lazy` is a **React component** that, when rendered, will  

1. Check if the target component is already loaded.  
2. If not, start the dynamic import (`loader`).  
3. Show `SkeletonFromContext` (the skeleton UI) until the import resolves.  
4. Then render the real component (`default` export of the loaded module).

---

### 5.2 Return a wrapper that provides the skeleton via context

```tsx
return function ClientOnly({
  skeleton,
  ...props
}: P & { skeleton: ReactNode }) {
  return (
    <SkeletonContext value={skeleton}>
      <Lazy {...(props as P)} />
    </SkeletonContext>
  );
};
```

* **Signature of the wrapper**: it expects **all the original props (`P`)** **plus** a new prop called `skeleton`.  

  ```tsx
  // Example: if the lazy component expects `{ title: string }`,
  // the wrapper expects `{ title: string; skeleton: ReactNode }`
  ```

* Inside the render function we do two things:  

  1. **Provide** the `skeleton` value to the context: `<SkeletonContext value={skeleton}>`.  
  2. **Render** the lazy component (`<Lazy …/>`) with the *original* props (`props`).  

  Notice that we **do not pass `skeleton` down as a normal prop**; it lives only in the context.

* **Why the wrapper?**  

  - It gives the consumer a **single component** that handles both the lazy loading logic **and** the skeleton provision.  
  - The consumer only writes:

    ```tsx
    const MyWidget = clientOnly(() => import("./MyWidget"));

    <MyWidget
      title="Hello"
      skeleton={<MyWidgetSkeleton />}
    />;
    ```

  - The consumer never touches `dynamic`, `SkeletonContext`, or any of the internal plumbing.

---

## 6. Step‑by‑step flow in the browser  

1. **Developer writes**  

   ```tsx
   const FancyChart = clientOnly(() => import("./FancyChart"));
   ```

2. **In a page/component** they use it  

   ```tsx
   <FancyChart
     data={chartData}
     skeleton={<ChartSkeleton />}
   />;
   ```

3. **Render time (client)**  

   * `<FancyChart>` is the wrapper returned by `clientOnly`.  
   * It puts `<ChartSkeleton />` into `SkeletonContext`.  
   * Then it renders `<Lazy …/>`.

4. **`Lazy` component (from `next/dynamic`)**  

   * Because `ssr: false`, Next.js outputs nothing on the server; on the client it immediately mounts.  
   * It sees that the real component isn’t loaded yet → starts the dynamic import.  

5. **While the import is pending**  

   * `Lazy` renders its `loading` component → `SkeletonFromContext`.  
   * `SkeletonFromContext` reads the value from `SkeletonContext` → returns `<ChartSkeleton />`.  

6. **When the import resolves**  

   * The real component (`FancyChart`) is rendered with the props (`data={chartData}`) that the wrapper passed.  
   * The skeleton context is still there, but the loading component is gone, so the UI now shows the actual chart.

---

## 7. Visual diagram  

```
+-------------------+            +--------------------+          +-------------------+
|   <FancyChart>    |  (wrapper) |  <SkeletonContext> | (provider|   <ChartSkeleton> |
|  props: data,    |------------| value = skeleton   |--------->|  (fallback UI)   |
|  skeleton=...    |            +--------------------+          +-------------------+
|                   |                     |
|   renders <Lazy>  |                     |
+-------------------+                     |
        |                                 |
        |   dynamic import (client)      |
        v                                 v
+-------------------+            +--------------------+
|   next/dynamic    | (loading) | SkeletonFromContext|
|   (ssr:false)     |------------| (reads context)   |
+-------------------+            +--------------------+
        |                                 |
        |   resolves after X ms           |
        v                                 v
+-------------------+            +--------------------+
|   <FancyChart>    | (real)    |   (real component) |
|   (lazy‑loaded)   |------------|   renders UI      |
+-------------------+            +--------------------+
```

---

## 8. What `withPreviewDelay` Might Do  

The file imports:

```ts
import { withPreviewDelay } from "@/lib/preview-delay";
```

A typical implementation adds a tiny artificial delay **only in development or preview mode**:

```ts
export function withPreviewDelay<T>(loader: () => Promise<T>) {
  if (process.env.NODE_ENV === "development") {
    // keep the loading UI visible for at least 500 ms
    return () =>
      new Promise<T>((resolve) =>
        setTimeout(() => loader().then(resolve), 500)
      );
  }
  return loader; // production: no artificial delay
}
```

This ensures that in **dev/preview** you actually see the skeleton; otherwise the component might load so fast the fallback never appears.

---

## 9. Full annotated code (with comments)  

```tsx
"use client"; // Must run in the browser

import dynamic from "next/dynamic";
import {
  createContext,   // create a Context object
  useContext,      // hook to read a Context value
  type ComponentType,
  type ReactNode,
} from "react";

import { withPreviewDelay } from "@/lib/preview-delay";

/* -------------------------------------------------------------
   1️⃣  Create a Context that will hold the skeleton UI.
   ------------------------------------------------------------- */
const SkeletonContext = createContext<ReactNode>(null);

/* -------------------------------------------------------------
   2️⃣  Component that will be displayed while the lazy component
       is still loading. It simply returns whatever the context
       currently holds.
   ------------------------------------------------------------- */
function SkeletonFromContext() {
  return useContext(SkeletonContext);
}

/* -------------------------------------------------------------
   3️⃣  The helper that builds a “client‑only, lazy‑loaded” component.
   ------------------------------------------------------------- */
export function clientOnly<P extends object>(
  // loader: a function that dynamically imports the component we want.
  loader: () => Promise<{ default: ComponentType<P> }>
) {
  // -----------------------------------------------------------------
  // Build a Next.js dynamic component:
  //   - `ssr: false` → never render on the server.
  //   - `loading` points to the component that reads the skeleton from context.
  //   - `withPreviewDelay` adds a small artificial delay in dev.
  // -----------------------------------------------------------------
  const Lazy = dynamic(() => withPreviewDelay(loader), {
    ssr: false,
    loading: SkeletonFromContext,
  });

  // -----------------------------------------------------------------
  // Return a wrapper component that:
  //   * receives the real props (`P`) plus a `skeleton` prop,
  //   * puts the skeleton into the context,
  //   * renders the lazy component with the original props.
  // -----------------------------------------------------------------
  return function ClientOnly({
    skeleton,          // <-- placeholder UI supplied by the caller
    ...props           // <-- all other props meant for the lazy component
  }: P & { skeleton: ReactNode }) {
    return (
      <SkeletonContext value={skeleton}>
        <Lazy {...(props as P)} />
      </SkeletonContext>
    );
  };
}
```

---

## 10. How to use it in your app  

```tsx
// 1️⃣  Declare a lazily‑loaded component
const UserProfile = clientOnly(() => import("./UserProfile"));

// 2️⃣  Use it somewhere, providing a skeleton placeholder
export default function Page() {
  return (
    <section>
      <h1>My Dashboard</h1>

      <UserProfile
        userId="123"
        skeleton={<UserProfileSkeleton />}
      />
    </section>
  );
}
```

* While `UserProfile` is being fetched, `<UserProfileSkeleton />` is rendered.  
* As soon as the import resolves, the real `UserProfile` component appears with the supplied `userId` prop.  

All the heavy lifting—**dynamic import, disabling SSR, showing a fallback, passing the fallback via context**—is hidden inside `clientOnly`, keeping your page code clean and declarative.

---