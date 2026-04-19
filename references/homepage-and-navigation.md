# Homepage, Navigation & Collection Pages

Research-backed guidelines for the first surfaces a shopper sees on a Hydrogen storefront.

## Table of contents
1. [Homepage essentials](#homepage-essentials)
2. [Primary navigation](#primary-navigation)
3. [Category / collection pages](#category--collection-pages)
4. [Product cards in listings](#product-cards-in-listings)
5. [Hydrogen implementation notes](#hydrogen-implementation-notes)

---

## Homepage essentials

### State clearly what the site sells
**Source:** NN/g (Ecommerce UX Vol. 2)
**Why it matters:** If first-time visitors can't identify your product category within seconds, they bounce. The homepage has about 3–5 seconds to establish this.
**Hydrogen implementation:** Put a descriptive tagline in the hero section (not just the brand name). Use semantic `<h1>` on the homepage route (`app/routes/_index.tsx`) that describes what the store sells.

### Do not hide the search bar
**Source:** Baymard
**Why it matters:** Search-dominant users (roughly half on mobile) will abandon if search requires extra clicks. Magnifying-glass-only icons on desktop hurt discoverability.
**Hydrogen implementation:** Render a visible input field in the header on desktop (≥ 768px), icon-triggered expansion is acceptable on mobile. Use Hydrogen's Predictive Search API via `app/routes/search.tsx` pattern.

### Cart icon belongs in the top-right
**Source:** Baymard
**Why it matters:** Users have a very strong learned expectation for cart placement. Breaking this convention increases friction at the moment they want to buy.
**Hydrogen implementation:** Place the cart link in the `<Header>` component, top-right, with a visible badge counting items. Pull the count from `useOptimisticCart()` for instant feedback.

### Announce shipping, returns, and promotions above the fold
**Source:** Baymard, NN/g
**Why it matters:** Free-shipping thresholds and return policies are among the top factors in whether users bother to browse at all.
**Hydrogen implementation:** A thin announcement bar above the header is the standard pattern. Keep it dismissable but remember the dismissal in a cookie/session so it doesn't re-appear every page.

---

## Primary navigation

### Prefer shallow menus over deep mega-menus
**Source:** NN/g
**Why it matters:** More than two levels of nesting causes users to lose track of where they are. Modern e-commerce has moved away from 4-level mega-menus.
**Hydrogen implementation:** Model the menu in Shopify Admin (Online Store → Navigation) and fetch it via the `menu` field in the Storefront API. Cap visible depth at 2; put overflow in the collection page itself.

### Highlight the user's current location
**Source:** Baymard
**Why it matters:** Users repeatedly lose context about where they are inside a category tree, which breaks the sense of progress through a task.
**Hydrogen implementation:** Use React Router's `useLocation()` or `useMatches()` to mark the active nav item. Visually: underline + weight change, not just a color swap (color alone fails WCAG contrast checks for many palettes).

### Sticky header on scroll (desktop + mobile)
**Source:** Baymard
**Why it matters:** Long collection and product pages cause users to scroll-hunt for the cart or search. A sticky header removes that friction.
**Hydrogen implementation:** `position: sticky; top: 0` on the header wrapper. Watch performance — avoid heavy backdrop-filter effects, they repaint the full viewport on every scroll frame.

---

## Category / collection pages

### Show the total item count
**Source:** Baymard
**Why it matters:** Users need to know whether a list has 12 or 1,200 items before deciding to filter vs. browse. "316 products" triggers filtering behavior; "12 products" invites scrolling.
**Hydrogen implementation:** Show count from the Storefront API's `products.totalCount` (if available) or infer from pagination metadata. Display it near the filter bar: *"247 products"*.

### Show the applied filters inline, not just in a sidebar
**Source:** Baymard
**Why it matters:** Users forget which filters are active after scrolling. Inline "pills" with a clear remove (×) allow fast correction.
**Hydrogen implementation:** Store filters in the URL via `useSearchParams()` so they are shareable, bookmarkable, and SSR-rendered. Render chips above the product grid that read from the same source.

### Preserve scroll position when returning from a PDP
**Source:** Baymard
**Why it matters:** Nothing frustrates shoppers more than scrolling through 80 items, tapping one, going back, and landing at the top. Measurable abandonment.
**Hydrogen implementation:** React Router v7 supports `preventScrollReset` and scroll restoration by default. Make sure you're using `<Link>` (not `<a>`) for product links and that you haven't disabled `ScrollRestoration` in `root.tsx`.

### Offer both "Load more" and pagination for long lists
**Source:** Baymard
**Why it matters:** Pure infinite scroll breaks the footer (users can never reach it) and destroys scroll position on back-navigation. Pure pagination frustrates casual browsers.
**Hydrogen implementation:** Use the hybrid pattern Hydrogen templates ship with — paginated cursors from Storefront API, revealed progressively via a "Load more" button, with real pagination links for deep jumps.

### Filters should show applied + remaining counts
**Source:** Baymard
**Why it matters:** Filter options that lead to zero results are a dead end. Numeric counts next to each option prevent the "click, load, see zero results, back out" loop.
**Hydrogen implementation:** Shopify's Storefront API returns filter facets with counts. Render them as `Color (Black) (12)` so users see impact before clicking.

---

## Product cards in listings

### Image is the primary decision driver — treat it with care
**Source:** NN/g
**Why it matters:** On listings, users scan images first and text second. Inconsistent aspect ratios make the grid feel "junky" and increase cognitive load.
**Hydrogen implementation:** Enforce a fixed `aspectRatio` prop on `<Image>` across every card. A typical apparel store uses `4/5`; home goods `1/1`. Lock it once.

```tsx
<Image
  data={product.featuredImage}
  aspectRatio="4/5"
  sizes="(min-width: 768px) 25vw, 50vw"
  loading="lazy"
/>
```

### Show price clearly; show discounts explicitly
**Source:** Baymard
**Why it matters:** Buyers scan price + discount percentage as a single unit. Hiding the original price removes the "deal" signal that drives clicks.
**Hydrogen implementation:** Use `<Money>` for the current price. If `compareAtPrice > price`, show both with strike-through on the original and a subtle accent on the current.

### Quick-view is optional; clear tap targets are not
**Source:** Baymard (mobile UX benchmark)
**Why it matters:** Mobile shoppers frequently mis-tap small or overlapping targets. Apple HIG, Material, and WCAG all converge on ~44×44px minimum.
**Hydrogen implementation:** Wrap the entire card in a single `<Link>` with `min-height` padding — do not scatter multiple links inside one card (the card, image, and title all linking separately is an accessibility smell and hurts tap accuracy).

### Variant selectors on cards are a tradeoff
**Source:** Baymard
**Why it matters:** Showing color swatches on the card surfaces choice early but clutters the grid. Apparel benefits; commodity items often don't.
**Hydrogen implementation:** Only expose variant swatches when they materially change the image (color). Query `variants.nodes` in the collection loader but render at most 4 swatches + a "+N more" indicator.

---

## Hydrogen implementation notes

### Prefer server-rendered lists
Collection pages should render product data server-side from the loader. Client-side fetching causes empty states on first paint and breaks SEO.

```tsx
// app/routes/collections.$handle.tsx
export async function loader({ params, context, request }: LoaderFunctionArgs) {
  const { collection } = await context.storefront.query(COLLECTION_QUERY, {
    variables: { handle: params.handle, ...getPaginationVariables(request, { pageBy: 24 }) },
    cache: context.storefront.CacheLong(),
  });
  return { collection };
}
```

### Cache aggressively, revalidate correctly
Collection and product queries can use `CacheLong()` (1 hour by default) because Shopify's CDN handles invalidation. Search and cart queries must use `CacheNone()`.

### Image sizing is non-negotiable for Core Web Vitals
Always provide `sizes`, `aspectRatio`, and appropriate `loading`. The first fold images should be `loading="eager"` with `fetchPriority="high"`; below the fold, `lazy`. LCP on a collection page is typically the first card's image.
