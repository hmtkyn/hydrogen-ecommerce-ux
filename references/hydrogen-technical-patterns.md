# Hydrogen Technical Patterns

Framework-specific guidance for Shopify Hydrogen 2026 (React Router v7, Oxygen, Storefront API). Use this alongside the UX reference files — the UX guidelines tell you *what* to build, this tells you *how* in Hydrogen idiom.

## Table of contents
1. [Project structure](#project-structure)
2. [Routing conventions](#routing-conventions)
3. [Data loading](#data-loading)
4. [Caching strategy](#caching-strategy)
5. [Client vs server code](#client-vs-server-code)
6. [Forms, actions, and mutations](#forms-actions-and-mutations)
7. [Error handling](#error-handling)
8. [SEO](#seo)
9. [Common anti-patterns](#common-anti-patterns)

---

## Project structure

Default Hydrogen 2026 layout:
```
app/
├── routes/
│   ├── _index.tsx              # Homepage
│   ├── products.$handle.tsx    # PDP
│   ├── collections.$handle.tsx # Collection/listing
│   ├── cart.tsx                # Cart route (handles actions)
│   ├── search.tsx              # Search results
│   ├── account.*.tsx           # Customer account routes
│   └── api.*.ts                # API-only routes (e.g., predictive search)
├── components/                 # Shared UI
├── lib/                        # Helpers, fragments, types
│   ├── fragments.ts            # GraphQL fragments
│   └── session.server.ts       # Session helpers
├── styles/                     # Global CSS / Tailwind entry
├── root.tsx                    # Root layout, head, global loaders
├── entry.client.tsx
└── entry.server.tsx
server.ts                       # Oxygen worker entry
```

**Rule of thumb:** keep route files thin — they own loader, action, and layout. Push UI into `components/` and GraphQL into `lib/fragments.ts`.

---

## Routing conventions

### File-based routing follows React Router v7
- Dot-segments for route params: `products.$handle.tsx` → `/products/:handle`
- Underscore prefix for layout routes: `_index.tsx`, `account.tsx`, `account._index.tsx`
- Flat routing (dots) is preferred over nested folders in Hydrogen templates

### Product URL pattern: `/products/:handle`
Shopify's canonical product URL. Don't change it unless you have a strong reason — Shopify's sitemap, redirects, and MCP expect this.

### Collection URL pattern: `/collections/:handle`
Same — canonical. For filtered sub-views, use query params: `/collections/shirts?filter.v.option.color=blue`.

### Internationalization (i18n)
Shopify's Markets feature expects language/country prefix: `/en-US/products/...`. Hydrogen provides `getLocaleFromRequest()` or you can use a `($locale)` segment.

---

## Data loading

### `loader` for server data, `clientLoader` sparingly
```tsx
export async function loader({ context, params }: LoaderFunctionArgs) {
  const { product } = await context.storefront.query(PRODUCT_QUERY, {
    variables: { handle: params.handle },
    cache: context.storefront.CacheLong(),
  });
  return { product };
}

export default function ProductRoute() {
  const { product } = useLoaderData<typeof loader>();
  // ...
}
```

### Defer slow/non-critical queries
Non-critical data (recommendations, reviews) should not block the initial render:

```tsx
export async function loader({ context, params }: LoaderFunctionArgs) {
  const critical = await context.storefront.query(PRODUCT_QUERY, { ... });
  const deferred = context.storefront.query(RECOMMENDED_QUERY, { ... });
  // Note: no await on deferred
  return { critical, deferred };
}

// In component:
<Suspense fallback={<Skeleton />}>
  <Await resolve={deferred}>
    {(data) => <Recommendations products={data.products} />}
  </Await>
</Suspense>
```

### Always query only the fields you need
Overfetching GraphQL is a common Hydrogen pitfall. Build narrow fragments per route:

```ts
// lib/fragments.ts
export const PRODUCT_CARD_FRAGMENT = `#graphql
  fragment ProductCard on Product {
    id
    title
    handle
    featuredImage { url altText width height }
    priceRange {
      minVariantPrice { amount currencyCode }
    }
  }
`;
```

---

## Caching strategy

### Three cache helpers
```tsx
context.storefront.CacheLong()   // 1 hour SWR
context.storefront.CacheShort()  // 1 sec stale, 9 sec SWR
context.storefront.CacheNone()   // no caching
```

### Cache decision table

| Query | Cache |
|-------|-------|
| Product details | `CacheLong()` |
| Collection listings | `CacheLong()` |
| Homepage content | `CacheLong()` |
| Menu/navigation | `CacheLong()` |
| Predictive search | `CacheShort()` |
| Search results | `CacheShort()` or `CacheNone()` |
| Cart | `CacheNone()` |
| Customer-specific | `CacheNone()` |

### Custom cache with tags
For granular invalidation (e.g., flash sales, inventory updates):
```tsx
cache: CacheCustom({
  mode: 'public',
  maxAge: 60,
  staleWhileRevalidate: 300,
})
```

---

## Client vs server code

Hydrogen uses React Server Components via React Router. The default is server — a component runs on the edge worker, zero JS shipped to the browser.

### A component should be client-only if and only if it:
- Uses state (`useState`, `useReducer`)
- Uses effects (`useEffect`)
- Uses browser APIs (localStorage, window, document)
- Uses event handlers (onClick, onChange, etc.)

Mark with `'use client'` at the top of the file. Everything else stays server.

### Common pattern: server shell, client island
```tsx
// ProductPage.server.tsx — server component, no 'use client'
export default function ProductPage({ product }) {
  return (
    <div>
      <ImageGallery images={product.images} />  {/* client */}
      <ProductInfo product={product} />          {/* server */}
      <AddToCartForm variant={product.variant} /> {/* client */}
    </div>
  );
}
```

### Pass server data into client components via props
Don't fetch in client components. Fetch in the loader, pass as props. This keeps network calls out of the browser.

---

## Forms, actions, and mutations

### Use React Router actions, not fetch() in onClick
```tsx
// In the route file
export async function action({ request, context }: ActionFunctionArgs) {
  const formData = await request.formData();
  const result = await context.storefront.mutate(SOMETHING_MUTATION, {
    variables: { ... }
  });
  return { result };
}

// In the component — plain HTML form
<Form method="post">
  <input name="email" type="email" />
  <button type="submit">Subscribe</button>
</Form>
```

### CartForm for cart mutations
```tsx
import { CartForm } from '@shopify/hydrogen';

<CartForm
  route="/cart"
  action={CartForm.ACTIONS.LinesAdd}
  inputs={{ lines: [{ merchandiseId, quantity: 1 }] }}
>
  {(fetcher) => (
    <button type="submit" disabled={fetcher.state !== 'idle'}>
      {fetcher.state === 'idle' ? 'Add to cart' : 'Adding...'}
    </button>
  )}
</CartForm>
```

### Optimistic UI pattern
```tsx
import { useOptimisticCart } from '@shopify/hydrogen';

function CartDrawer({ cart }) {
  const optimisticCart = useOptimisticCart(cart);
  // optimisticCart reflects pending changes instantly
  return optimisticCart.lines.map(line => <LineItem key={line.id} line={line} />);
}
```

---

## Error handling

### ErrorBoundary per route
```tsx
export function ErrorBoundary() {
  const error = useRouteError();
  if (isRouteErrorResponse(error)) {
    if (error.status === 404) return <NotFound />;
  }
  return <GenericError />;
}
```

### Don't throw raw on product not found
```tsx
if (!product?.id) {
  throw new Response(null, { status: 404, statusText: 'Product not found' });
}
```

### Graceful degradation for deferred data
If a recommendation query fails, the page should still render. Use Suspense + error boundaries within `<Await>`.

---

## SEO

### Meta tags via `getSeoMeta`
```tsx
import { getSeoMeta } from '@shopify/hydrogen';

export const meta: MetaFunction<typeof loader> = ({ data }) => {
  return getSeoMeta({
    title: data?.product.title,
    description: data?.product.description,
    media: data?.product.featuredImage,
  });
};
```

### JSON-LD for products
Every PDP should emit `Product` schema:
```tsx
<script
  type="application/ld+json"
  dangerouslySetInnerHTML={{
    __html: JSON.stringify({
      '@context': 'https://schema.org',
      '@type': 'Product',
      name: product.title,
      image: product.featuredImage?.url,
      description: product.description,
      sku: variant.sku,
      offers: {
        '@type': 'Offer',
        url: canonicalUrl,
        priceCurrency: variant.price.currencyCode,
        price: variant.price.amount,
        availability: variant.availableForSale
          ? 'https://schema.org/InStock'
          : 'https://schema.org/OutOfStock',
      },
    }),
  }}
/>
```

### Sitemap
Hydrogen templates include `app/routes/[sitemap.xml].tsx`. Make sure it covers products, collections, pages, and blog posts — and regenerates on a reasonable cadence.

### Robots and AI crawlers (2026)
Shopify's 2026 update emphasizes letting AI crawlers (GPTBot, ClaudeBot, PerplexityBot) access the site for AI shopping discovery. Don't blanket-block them in `robots.txt` unless you have a specific reason.

---

## Common anti-patterns

### ❌ Fetching cart in a client component with useEffect
```tsx
// Don't do this
useEffect(() => {
  fetch('/api/cart').then(...)
}, []);
```
✅ Fetch cart in the root loader, pass via context.

### ❌ Using `'use client'` liberally
Every client component ships JS. Start server; opt into client only when necessary.

### ❌ Overfetching GraphQL
Don't query 50 product fields when the card only renders 4.

### ❌ Building your own cart state management
Zustand/Redux for cart is a common mistake. Shopify's cart is the source of truth — use `context.cart` + `useOptimisticCart()`.

### ❌ Bypassing `<Image>` for standard `<img>`
You lose responsive `srcset`, lazy loading defaults, and CDN transforms.

### ❌ Hardcoding currency formatting
Use `<Money>` — it respects the storefront's locale.

### ❌ Running GraphQL mutations client-side
Authentication and rate limiting are handled server-side. Mutations go through route actions.

### ❌ Client-side redirects for SEO-relevant URLs
Use `throw redirect('/new-url')` server-side (returns 301/302) rather than `window.location.href = '...'`.
