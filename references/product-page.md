# Product Detail Page (PDP)

Research: Baymard's 2026 Product Page benchmark found that 52% of desktop, 62% of mobile, and 64% of app ecommerce sites have "mediocre" or worse PDP UX. Suitable products are regularly abandoned at this step due to *resolvable* design issues. ([source](https://baymard.com/blog/current-state-ecommerce-product-page-ux))

## Table of contents
1. [Above-the-fold essentials](#above-the-fold-essentials)
2. [Product imagery](#product-imagery)
3. [Variant selection](#variant-selection)
4. [Price, shipping, availability](#price-shipping-availability)
5. [Add to cart and post-ATC behavior](#add-to-cart-and-post-atc-behavior)
6. [Product information architecture](#product-information-architecture)
7. [Reviews and social proof](#reviews-and-social-proof)
8. [Hydrogen implementation notes](#hydrogen-implementation-notes)

---

## Above-the-fold essentials

### The "decision kit" must fit above the fold
**Source:** Baymard
**Why it matters:** Before scrolling, users expect to see: product name, primary image, price, variant selectors, stock status, and add-to-cart. Missing any of these creates doubt.
**Hydrogen implementation:** Two-column layout on desktop (image left, decision kit right); stacked on mobile with sticky CTA. Do not push the CTA below a long description.

### Product title should be descriptive, not just branded
**Source:** Baymard, NN/g
**Why it matters:** "Model X3" tells users nothing. "Model X3 Wireless Noise-Canceling Headphones" anchors context and helps search/SEO.
**Hydrogen implementation:** In Shopify Admin, ensure product titles follow the pattern `[Brand] [Product Name] [Key Attribute]`. Render as semantic `<h1>`.

---

## Product imagery

### Minimum 5 high-quality images, including context shots
**Source:** Baymard
**Why it matters:** Users repeatedly cited "not enough images" as a reason for abandonment. Front, back, detail, scale, and in-use are the five standard angles.
**Hydrogen implementation:** Render `product.images.nodes` in a gallery component. First image loads eager/high priority; rest are lazy.

### Zoom must work — and on mobile too
**Source:** Baymard
**Why it matters:** For apparel, jewelry, electronics, users want to inspect stitching, ports, finish details. Click-to-zoom is acceptable; hover-zoom is expected on desktop for visual categories.
**Hydrogen implementation:** Use a library like `react-medium-image-zoom` or build with CSS `background-size` + cursor tracking. On mobile, use pinch-zoom on a full-screen modal (the browser's native zoom on a small thumbnail is not enough).

### Image gallery must show which image is selected
**Source:** NN/g
**Why it matters:** Thumbnails without an "active" state create confusion when users navigate back and forth.
**Hydrogen implementation:** Border + opacity change on the active thumbnail. Keyboard focusable (WCAG).

### Variant-specific imagery must update when the user selects a variant
**Source:** Baymard
**Why it matters:** Selecting "red" but still seeing blue images in the gallery breaks trust immediately.
**Hydrogen implementation:** Map variants to their images via `variant.image.id`, then set the gallery's active index on variant selection. Use `useOptimisticVariant()` for instant feedback while server validates.

---

## Variant selection

### Show all variants upfront; do not hide behind dropdowns
**Source:** Baymard
**Why it matters:** Dropdowns hide the range of choices. Visual swatches and size buttons let users scan options in parallel.
**Hydrogen implementation:** For color use color circles; for size use buttons with clear labels. Hydrogen's `VariantSelector` component (from `@shopify/hydrogen`) handles the state management — but you control the visual rendering.

### Show out-of-stock variants, but mark them clearly
**Source:** Baymard
**Why it matters:** Hiding out-of-stock variants makes users think the option doesn't exist. Showing them with a strikethrough or "notify me" link preserves information and captures demand.
**Hydrogen implementation:** Render all variants, apply a `disabled` state on unavailable ones, and optionally attach a back-in-stock email capture (via `Klaviyo`, `Omnisend`, or custom notification app).

### Pre-select a sensible default variant
**Source:** Baymard
**Why it matters:** If no variant is pre-selected, users don't know the starting price and can't click "add to cart" at all. Conversion killed.
**Hydrogen implementation:** The default `selectedVariant` in the loader query. If URL has `?variant=X`, use that; otherwise use `product.selectedOrFirstAvailableVariant`.

### Size-guide link near the size selector
**Source:** Baymard
**Why it matters:** Apparel return rates are widely reported in the 25–40% range (industry reports vary: ~24–26% US D2C average, up to 30–40% for some categories), and fit is the primary driver. A size guide linked at the point of decision measurably reduces wrong-size orders.
**Hydrogen implementation:** Inline link or small modal trigger next to size buttons. Render guide content from a metafield or a dedicated Shopify page so merchandisers can edit without a code deploy.

---

## Price, shipping, availability

### Price must never jump — show variant-specific price inline
**Source:** Baymard
**Why it matters:** If the S costs $40 and the XL costs $50, the price must update visibly when the user taps XL. "From $40" without update causes post-purchase surprise.
**Hydrogen implementation:** Bind price to `selectedVariant.price` via `useOptimisticVariant()`. Use `<Money>` for locale-aware formatting.

### Show shipping cost / free-shipping threshold on the PDP
**Source:** Baymard
**Why it matters:** Shipping is the #1 reason for cart abandonment. Surfacing "Free shipping over $75" (or "$8.99 shipping") on the PDP prevents checkout-time surprise.
**Hydrogen implementation:** Pull the threshold from a metafield or store setting. Show it as a line under the price. Combine with a "You're $12 away from free shipping" message driven by cart state.

### Stock status: be specific, not just "in stock"
**Source:** Baymard
**Why it matters:** "Only 3 left" creates justified urgency (if true). "In stock" is adequate but bland. "Out of stock" must offer an alternative action.
**Hydrogen implementation:** Render from `selectedVariant.quantityAvailable` and `selectedVariant.availableForSale`. Do not fabricate low-stock numbers — Baymard explicitly calls out fake scarcity as trust-damaging.

### Delivery estimate with date, not just duration
**Source:** Baymard
**Why it matters:** "Ships in 3–5 business days" requires math. "Arrives Thu, Nov 13" is immediate.
**Hydrogen implementation:** Compute from today + carrier lead time. Use the user's locale timezone if available (via `context.storefront.i18n`).

---

## Add to cart and post-ATC behavior

### The ATC button must be unambiguous
**Source:** Baymard
**Why it matters:** Users have been trained to scan for a single, prominent "Add to cart" or "Add to bag" button. "Buy now" alongside ATC causes hesitation unless Buy Now is a true 1-click checkout.
**Hydrogen implementation:** One primary ATC button, full-width on mobile. Use `<CartForm>` with `action={CartForm.ACTIONS.LinesAdd}`.

### Give immediate visual feedback on ATC
**Source:** Baymard
**Why it matters:** A network round-trip can take 1–3 seconds. During that window, users tap again (creating duplicates) or assume the site is broken.
**Hydrogen implementation:** Use `useOptimisticCart()` to reflect the addition instantly. Disable the button for the duration of the fetch. Show a brief confirmation toast or open a mini-cart drawer.

### Do not force a redirect to the cart page
**Source:** Baymard, NN/g
**Why it matters:** Redirecting to `/cart` kills browsing momentum. Users want to keep shopping. A slide-out mini-cart is the current standard.
**Hydrogen implementation:** Open an `<Aside>` or `<Drawer>` mini-cart on successful ATC. Preserve the user's scroll position on the PDP. Provide clear "Keep shopping" and "Checkout" CTAs inside the drawer.

### Sticky add-to-cart on mobile
**Source:** Baymard mobile benchmark
**Why it matters:** Long product descriptions push the ATC off-screen. Scroll-hunting for the CTA causes drop-off.
**Hydrogen implementation:** After the user scrolls past the fold, reveal a sticky bar at the bottom with product thumbnail, variant summary, price, and ATC. Use an `IntersectionObserver` watching the main ATC button.

---

## Product information architecture

### Present details in collapsible sections, not one wall of text
**Source:** NN/g
**Why it matters:** Description + specs + shipping + returns + care all being visible at once buries the most important info.
**Hydrogen implementation:** Use `<details>`/`<summary>` semantically, or a tabbed UI. Sections to offer:
- Description
- Specifications / Materials
- Shipping & Returns
- Care instructions (where applicable)
- Reviews

### The description should answer, not sell
**Source:** NN/g
**Why it matters:** Marketing copy that dodges concrete facts ("premium quality") frustrates informed buyers. Concrete attributes ("100% merino wool, 320gsm, machine washable cold") convert.
**Hydrogen implementation:** Pull `product.descriptionHtml` from the Storefront API. Sanitize before rendering. If descriptions are thin, surface `product.metafields` with structured attributes.

### Show related / recently viewed, but clearly labeled
**Source:** Baymard
**Why it matters:** Unlabeled carousels of products create confusion about what the relationship is. "Customers also bought" is meaningfully different from "More in this collection" or "Recently viewed."
**Hydrogen implementation:** Use Shopify's Product Recommendations API (`productRecommendations` query) for "you may also like." Implement "Recently viewed" client-side using localStorage.

---

## Reviews and social proof

### Star rating near the title; full reviews below the fold
**Source:** Baymard, NN/g
**Why it matters:** Star summary is a fast trust signal scanned during the decision phase. Full reviews are consulted during the consideration phase.
**Hydrogen implementation:** If using a review app (Judge.me, Yotpo, Okendo, Shopify Reviews), they typically expose a JS snippet or a REST/GraphQL endpoint. Fetch the summary server-side for SEO; lazy-load full reviews.

### Show both positive and critical reviews
**Source:** NN/g
**Why it matters:** All-five-star reviews trigger skepticism. A filter for "Most critical" actually increases trust because it signals authenticity.
**Hydrogen implementation:** Expose rating filters and sort options (Most Recent, Most Helpful, Highest/Lowest). Make sure the review count and average are structured data (`AggregateRating` JSON-LD) for SEO.

---

## Hydrogen implementation notes

### Loader pattern for PDPs

```tsx
// app/routes/products.$handle.tsx
export async function loader({ params, context, request }: LoaderFunctionArgs) {
  const { handle } = params;
  const selectedOptions = getSelectedProductOptions(request);

  const { product } = await context.storefront.query(PRODUCT_QUERY, {
    variables: { handle, selectedOptions },
    cache: context.storefront.CacheLong(),
  });

  if (!product?.id) throw new Response(null, { status: 404 });

  // Defer non-critical data (recommendations, reviews)
  const recommended = context.storefront.query(RECOMMENDED_QUERY, {
    variables: { productId: product.id },
    cache: context.storefront.CacheLong(),
  });

  return { product, recommended };
}
```

### Variant state with optimistic UI

```tsx
import { useOptimisticVariant } from '@shopify/hydrogen';

function ProductForm({ product, variants }) {
  const selectedVariant = useOptimisticVariant(
    product.selectedOrFirstAvailableVariant,
    variants
  );
  // Price and image react to selectedVariant immediately
}
```

### JSON-LD structured data
Every PDP should emit a `Product` JSON-LD block with price, availability, and aggregateRating if reviews exist. Shopify's Hydrogen seo package (`@shopify/hydrogen` exports `getSeoMeta`) can help but review the emitted schema against Google's Rich Results Test.

### Analytics events
Fire `product_viewed` on mount and `product_added_to_cart` on ATC success. Hydrogen's `Analytics.Provider` + `Analytics.ProductView` handle this with minimal setup; do not reinvent.
