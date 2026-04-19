# Mobile UX, Accessibility, Trust & Performance

Mobile is now the majority of e-commerce traffic in most categories. Baymard's mobile benchmark consistently finds that even top sites have "mediocre" mobile UX, and the gap between mobile and desktop conversion rates remains wide.

## Table of contents
1. [Mobile-specific patterns](#mobile-specific-patterns)
2. [Tap targets and gestures](#tap-targets-and-gestures)
3. [Accessibility (WCAG)](#accessibility-wcag)
4. [Trust and credibility](#trust-and-credibility)
5. [Performance and Core Web Vitals](#performance-and-core-web-vitals)
6. [Hydrogen implementation notes](#hydrogen-implementation-notes)

---

## Mobile-specific patterns

### Bottom navigation for primary actions when apt
**Source:** Baymard mobile benchmark
**Why it matters:** Thumbs naturally rest in the bottom third of the screen. Primary actions (ATC, checkout) placed there reduce reach strain on large phones.
**Hydrogen implementation:** Sticky bottom bar on PDP and cart. Height around 64px, safe-area inset padding for notched devices (`padding-bottom: env(safe-area-inset-bottom)`).

### Don't hide primary actions behind hamburger menus
**Source:** Baymard
**Why it matters:** Cart, search, account are primary actions. Hiding them behind ☰ reduces engagement.
**Hydrogen implementation:** Hamburger for category navigation is OK. Cart and search stay as separate icons in the header.

### Modal/drawer dismissal must be obvious
**Source:** Baymard
**Why it matters:** Drawers without a clear close button or backdrop-tap cause users to reload the page.
**Hydrogen implementation:** Always include an × close button in the top corner plus a backdrop-tap-to-dismiss. ESC key closes on desktop.

### Avoid horizontal scrolling for product lists inside pages
**Source:** Baymard
**Why it matters:** Horizontal carousels hide content and force users to discover the swipe interaction. Vertical grids show more at once.
**Hydrogen implementation:** Use a 2-column grid on mobile for product cards. Carousels are acceptable only for hero banners or clearly-scoped sections ("Recently viewed").

---

## Tap targets and gestures

### Minimum 44×44px tap targets (Apple), 48×48 CSS px (Material)
**Source:** WCAG 2.5.5, Apple HIG, Material Design
**Why it matters:** Smaller targets cause mis-taps, especially on variant swatches and quantity selectors.
**Hydrogen implementation:** Use CSS `min-width: 44px; min-height: 44px;` on all interactive controls. Invisible padding around icons also counts.

### Spacing between targets: minimum 8px
**Source:** WCAG 2.5.8 (Target Size Minimum)
**Why it matters:** Adjacent taps cause adjacent errors. "Decrease quantity" and "Remove item" next to each other with no gap is a common cart-page mistake.

### Don't intercept native gestures
**Source:** Baymard
**Why it matters:** Horizontal swipe inside a product image gallery that ALSO conflicts with the browser's swipe-to-go-back gesture is disorienting.
**Hydrogen implementation:** Use `touch-action: pan-y` on horizontally-swipeable elements only; let browser handle vertical scrolling.

---

## Accessibility (WCAG)

### Color contrast: 4.5:1 for body text, 3:1 for large text
**Source:** WCAG 2.1 AA
**Why it matters:** Low-contrast text excludes users with low vision. Also fails automated audits many enterprise buyers run.
**Tools:** Use Stark (Figma), axe DevTools, or WebAIM contrast checker. Tailwind users: `text-gray-500` on white rarely passes — prefer `text-gray-700` or darker.

### Every interactive element has a visible focus state
**Source:** WCAG 2.4.7
**Why it matters:** Keyboard users (including power users who use Tab) lose track of where they are without clear focus.
**Hydrogen implementation:** Never remove focus outlines without replacing them. Tailwind: use `focus-visible:ring-2 focus-visible:ring-offset-2`.

### Semantic HTML first, ARIA second
**Source:** WCAG principle
**Why it matters:** `<button>` handles click, Space, Enter, and focus automatically. A `<div role="button">` requires you to reimplement all of that (and most people forget).
**Hydrogen implementation:** Use `<button>`, `<a>`, `<input>`, `<select>`, `<dialog>` before reaching for ARIA. React Router's `<Link>` renders a real `<a>`.

### All images need `alt` text (meaningful or empty)
**Source:** WCAG 1.1.1
**Why it matters:** Screen reader users rely on alt text to understand product images. Decorative images must have `alt=""` (not omitted) so screen readers skip them.
**Hydrogen implementation:** Pull `image.altText` from the Storefront API. If missing, construct from product title: `alt={image.altText || product.title}`.

### Form labels are mandatory; no placeholder-only fields
**Source:** WCAG 1.3.1, 3.3.2
**Why it matters:** Placeholders disappear on focus, disorienting users who rely on them. Screen readers sometimes skip placeholder text entirely.

### Headings form a logical outline
**Source:** WCAG 1.3.1
**Why it matters:** Screen reader users navigate by headings. Skipping from `<h1>` to `<h4>` breaks this.
**Hydrogen implementation:** One `<h1>` per page (the product title on PDP, the page title on collections). `<h2>` for major sections (reviews, related products). Don't pick heading level by font size — use CSS for that.

### Announce dynamic updates (cart changes, errors, toasts)
**Source:** WCAG 4.1.3
**Why it matters:** A "Added to cart" toast that only updates visually is invisible to screen readers.
**Hydrogen implementation:** Use `aria-live="polite"` regions for non-urgent updates, `aria-live="assertive"` for errors. React Router's form errors can be announced this way.

### Keyboard-only users must be able to complete a purchase
**Source:** WCAG 2.1.1
**Why it matters:** Not optional. Also, many power users navigate primarily by keyboard.
**Test:** Unplug the mouse. Can you search, filter, view a PDP, change variants, add to cart, and check out? If not, fix.

---

## Trust and credibility

### Return policy must be easy to find
**Source:** NN/g Trust and Credibility, Baymard
**Why it matters:** Return policy is checked on the PDP, cart, and often pre-purchase. If it's three clicks deep, users assume the worst.
**Hydrogen implementation:** Link in header/footer + inline mention on PDP and cart. Summarize ("Free 30-day returns") with a link to full details.

### About / Contact pages that feel real
**Source:** NN/g
**Why it matters:** A faceless site triggers skepticism. Names, faces, addresses, phone numbers build trust.
**Hydrogen implementation:** Build these as proper routes (`app/routes/about.tsx`), not footer links to a generic "contact us" form.

### Customer service contact options on the site, not just email
**Source:** NN/g
**Why it matters:** Email-only support signals slow or non-existent service. Live chat, phone, or WhatsApp (especially in regions where it's standard) increase trust.
**Hydrogen implementation:** Integrate a chat widget (Gorgias, Intercom, Shopify Inbox) in the footer or as a floating button. Don't let it auto-open immediately — that's annoying.

### Payment method logos at the point of payment
**Source:** NN/g
**Why it matters:** Seeing Visa / Mastercard / Apple Pay / Shop Pay logos reassures users their preferred method is supported.
**Hydrogen implementation:** Small logo row in the footer and near the checkout button. Shopify checkout handles the real ones; your job is to hint pre-click.

### Social proof, but real
**Source:** NN/g
**Why it matters:** Fake review counts, fake urgency, and fake "X people are viewing this" are trust destroyers when users catch on (and they do).
**Implementation note:** Be honest. If you have 100 reviews, say 100 — not "thousands of happy customers."

---

## Performance and Core Web Vitals

### LCP (Largest Contentful Paint) < 2.5s
**Source:** Google Core Web Vitals
**Why it matters:** LCP is the strongest web-vital correlate with conversion. On PDPs, LCP is typically the hero product image.
**Hydrogen implementation:**
- Use `<Image loading="eager" fetchPriority="high">` for above-the-fold images.
- Preload critical fonts with `<link rel="preload">` in `root.tsx`.
- Avoid render-blocking CSS.

### CLS (Cumulative Layout Shift) < 0.1
**Source:** Core Web Vitals
**Why it matters:** Layout shifts cause mis-clicks (wrong button tapped) and frustration.
**Hydrogen implementation:**
- Always set `aspectRatio` on `<Image>`.
- Reserve space for ads, embeds, review widgets.
- Avoid loading fonts that cause FOUT/FOIT without `font-display: swap` and matched fallback metrics.

### INP (Interaction to Next Paint) < 200ms
**Source:** Core Web Vitals
**Why it matters:** INP replaced FID in 2024. Slow taps/clicks on interactive elements hurt perceived quality.
**Hydrogen implementation:**
- Minimize JS on client — Hydrogen's RSC / server-first model helps here.
- Wrap expensive computations in `useMemo` / `React.lazy`.
- Avoid synchronous storage reads on interaction handlers.

### Bundle size discipline
**Source:** Shopify engineering
**Why it matters:** Every KB of JS parsed blocks interaction. Third-party scripts (reviews, analytics, chat) often bloat faster than your own code.
**Hydrogen implementation:**
- Audit with `npm run build` output.
- Load third-party scripts with `defer` or in Web Workers (via Partytown) where possible.
- Prefer `use client` sparingly — server components ship zero JS.

---

## Hydrogen implementation notes

### Image primitive tuning
```tsx
// Hero PDP image
<Image
  data={product.featuredImage}
  aspectRatio="1/1"
  sizes="(min-width: 1024px) 50vw, 100vw"
  loading="eager"
  fetchPriority="high"
/>

// Below-fold gallery images
<Image
  data={image}
  aspectRatio="1/1"
  sizes="(min-width: 1024px) 10vw, 20vw"
  loading="lazy"
/>
```

### Font loading
```tsx
// root.tsx
export const links = () => [
  {
    rel: 'preload',
    href: '/fonts/Inter-variable.woff2',
    as: 'font',
    type: 'font/woff2',
    crossOrigin: 'anonymous',
  },
];
```

### Analytics without blocking
Use `Analytics.Provider` from `@shopify/hydrogen`. It sends events to Shopify's server-side pipeline. Avoid adding GA/Meta Pixel client-side scripts without `async` / defer.

### Accessibility testing in CI
Consider adding `axe-core` + Playwright to your CI. Fails build on new WCAG violations. Start with `axe.configure({ rules: [...] })` on a small scope and expand.

### Core Web Vitals monitoring in production
Use `web-vitals` library to beacon CWV to your analytics. Or use Shopify's Web Pixel API. Track by route so you can see which pages regress.
