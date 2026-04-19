# Cart & Checkout

Research: Baymard's 2025 Checkout benchmark found 65% of leading e-commerce sites have "mediocre" or worse checkout UX, and the average large-sized site can gain up to a 35% increase in conversion rate from checkout design changes alone. 70% of users who add items to cart abandon before completing purchase.

Note on Hydrogen: Shopify handles the final payment step via Shopify Checkout. Hydrogen primarily owns **cart** and the handoff. Don't try to rebuild the payment form — use `cart.checkoutUrl` and redirect.

## Table of contents
1. [Cart page / drawer](#cart-page--drawer)
2. [Guest checkout and account creation](#guest-checkout-and-account-creation)
3. [Form design](#form-design)
4. [Address entry](#address-entry)
5. [Order summary and costs](#order-summary-and-costs)
6. [Trust signals at checkout](#trust-signals-at-checkout)
7. [Error handling](#error-handling)
8. [Hydrogen implementation notes](#hydrogen-implementation-notes)

---

## Cart page / drawer

### Every line item needs: image, title, variant, quantity, unit price, line total
**Source:** Baymard
**Why it matters:** Missing any of these causes users to scroll-hunt or second-guess. The image in particular is a fast recognition cue.
**Hydrogen implementation:** Query `cart.lines.nodes` with `merchandise.image`, `merchandise.product.title`, `merchandise.title` (variant), `quantity`, `cost.totalAmount`.

### Quantity must be editable without leaving the cart
**Source:** Baymard
**Why it matters:** Users routinely adjust quantities before checkout. A re-nav or full-page reload kills the flow.
**Hydrogen implementation:** Use `<CartForm action={CartForm.ACTIONS.LinesUpdate}>` with +/− buttons. Combine with `useOptimisticCart()` for instant UI feedback.

### "Save for later" / wishlist
**Source:** Baymard
**Why it matters:** Shoppers often add to cart to "hold" items while deciding. Without save-for-later, they remove the item and lose it.
**Hydrogen implementation:** Implement a wishlist route backed by a customer metafield or a session cookie for guests. Add a "Move to wishlist" action per cart line.

### Show item-level promotions and discounts explicitly
**Source:** Baymard
**Why it matters:** A $30 item with a $5 discount should show both numbers, not just $25. Hiding the discount amount hides the value perception.
**Hydrogen implementation:** Use `line.cost.totalAmount` and `line.cost.compareAtAmountPerQuantity`. Display as `$30.00 ~~$35.00~~` with the discount clearly visible.

### Show estimated shipping and taxes in the cart, not just at checkout
**Source:** Baymard
**Why it matters:** Surprise charges at the final step are the #1 cause of abandonment. A shipping estimator in the cart (by ZIP/country) removes that risk.
**Hydrogen implementation:** Use the Storefront API's `cart.deliveryGroups` or add a ZIP-code input that calls `cartBuyerIdentityUpdate` to re-calculate.

---

## Guest checkout and account creation

### Offer guest checkout; never require account creation
**Source:** Baymard (top-3 abandonment cause)
**Why it matters:** ~25% of users abandon when forced to create an account. Account creation should be a post-purchase benefit, not a gate.
**Hydrogen implementation:** Shopify checkout supports guest checkout by default. Do not build custom flows that require login. If offering both, put "Continue as guest" as the primary button.

### Offer account creation AFTER purchase
**Source:** Baymard
**Why it matters:** Once the purchase is done, users are in a "I trust this site" state. A "Save your info for next time? Just set a password" CTA on the confirmation page converts well.
**Hydrogen implementation:** On the order confirmation route, offer a single-field "Create password" form that uses the Customer Account API.

---

## Form design

### One-column layout; never two-column for form fields
**Source:** Baymard, NN/g
**Why it matters:** Two-column forms force users to scan in Z-patterns, causing skipped fields and errors. One column is consistently faster to complete.
**Hydrogen implementation:** Use CSS Grid or Flexbox with a single column on mobile AND desktop. Max form width around 480–560px.

### Inline validation on blur, not on every keystroke
**Source:** Baymard
**Why it matters:** Validating while the user is still typing shows errors for fields not yet complete. Validating on blur (field exit) catches real errors without harassment.
**Hydrogen implementation:** Use `onBlur` handlers + React state. For form libraries, `react-hook-form` with `mode: 'onBlur'` is the standard.

### Required vs optional: mark optional fields, assume required
**Source:** NN/g
**Why it matters:** Marking every required field with * is visually noisy. Users assume most fields are required; marking the few optional ones is less cluttered.
**Hydrogen implementation:** Visually denote optional with "(optional)" next to the label. Do not use the asterisk convention for required.

### Labels above inputs, never placeholder-only
**Source:** Baymard, NN/g
**Why it matters:** Placeholders disappear on focus, stripping context from users with memory or cognitive load issues. Placeholder-only also fails most accessibility audits.
**Hydrogen implementation:** `<label for="x">` above `<input id="x">`. Placeholder is supplementary hint text only.

### Input types match data (tel, email, numeric)
**Source:** Baymard mobile benchmark
**Why it matters:** Wrong `type` on mobile shows the wrong keyboard. Users entering a credit card number on an alphabetic keyboard is a pure UX mistake.
**Hydrogen implementation:**
- Phone: `type="tel"`
- Email: `type="email"` + `inputMode="email"`
- Postal/ZIP: `inputMode="numeric"` (or `"text"` for alphanumeric like UK)
- Card number: `inputMode="numeric"` + `autocomplete="cc-number"`

### Always use `autocomplete` attributes
**Source:** Baymard
**Why it matters:** Browser autofill can complete an address in under a second. Missing `autocomplete` values disable it entirely.
**Hydrogen implementation:** Match the WHATWG list — `shipping street-address`, `shipping postal-code`, `given-name`, `family-name`, `email`, `tel`, `cc-number`, `cc-exp`, `cc-csc`.

---

## Address entry

### Single-line address with autocomplete is best; otherwise split clearly
**Source:** Baymard
**Why it matters:** Google Places / Mapbox Autofill reduce address entry from 9 fields to 1 tap. For users who don't use autocomplete, a clear split is fine.
**Hydrogen implementation:** If you integrate Google Places Autocomplete, remember to fall back gracefully if the script fails to load (network, adblocker). Never disable the manual entry as a fallback.

### Postal code → city/state auto-fill
**Source:** Baymard
**Why it matters:** Most countries have deterministic mappings (ZIP 94103 → San Francisco, CA). Asking the user to type what you can derive wastes time.
**Hydrogen implementation:** For US: use a ZIP lookup API or bundled dataset. For Turkey, postal code (posta kodu) maps to ilçe; use PTT's data or a service like `turkish-postal-codes`. Pre-fill but allow override.

### Separate billing and shipping only when needed
**Source:** Baymard
**Why it matters:** Most orders use the same address. Defaulting to "same as shipping" with a checkbox to differentiate is faster.
**Hydrogen implementation:** Shopify checkout handles this correctly by default. If building a custom cart summary step, mirror this pattern.

---

## Order summary and costs

### Keep the order summary visible throughout checkout
**Source:** Baymard
**Why it matters:** Users re-reference their order constantly. Hiding it behind a collapsed section or "review" step increases anxiety.
**Hydrogen implementation:** On desktop: sticky sidebar with summary. On mobile: collapsible summary at the top of the page, always showing the total.

### Itemize every cost — no surprise line items
**Source:** Baymard
**Why it matters:** "Handling fees" or "processing fees" discovered at the last step are abandonment triggers. If the fee exists, show it in the cart.
**Hydrogen implementation:** The cart page must show: subtotal, shipping (or "calculated at checkout" with ZIP estimator), taxes (where predictable), any promotion discount, final total.

### Promo code field: present but understated
**Source:** Baymard
**Why it matters:** A prominent "enter promo code" box suggests that deals exist and that you, without one, are overpaying. Users leave to search for a code.
**Hydrogen implementation:** Collapsed by default (`<details>`: "Have a discount code?"). Expanded on click. Use `<CartForm action={CartForm.ACTIONS.DiscountCodesUpdate}>`.

---

## Trust signals at checkout

### Show security badges near payment, not in the footer
**Source:** NN/g (Trust and Credibility)
**Why it matters:** The moment of payment is when trust anxiety peaks. Lock icons, "Secure checkout" text, and recognized card logos help.
**Hydrogen implementation:** Shopify checkout shows these by default. In the cart, you can add a small "Secure checkout" indicator with a lock icon near the "Checkout" CTA.

### Return policy and shipping info accessible from checkout
**Source:** Baymard
**Why it matters:** Users re-check the return policy right before paying. If they have to leave the page to find it, some won't come back.
**Hydrogen implementation:** Summary links in the footer of the cart/checkout page: "Free 30-day returns" and "Free shipping on orders over $X" linking to full policies in a modal (not a new page).

### Show trust-building reviews or guarantees in the cart
**Source:** NN/g
**Why it matters:** "100,000+ happy customers" or a small row of recent reviews at the bottom of the cart can tip hesitant users.
**Hydrogen implementation:** Only include if you have the content to back it up. Avoid fake counts.

---

## Error handling

### Errors appear next to the offending field, in plain language
**Source:** Baymard
**Why it matters:** A red banner at the top saying "please correct errors" without pointing to which ones is cruel. Users scroll the whole form hunting.
**Hydrogen implementation:** Use `<form>` server actions and return structured errors keyed by field name. Render the error directly under the input with `aria-describedby` for screen readers.

### Error message tells the user what to do, not just what's wrong
**Source:** NN/g
**Why it matters:** "Invalid email" is unhelpful. "Please include @ in the email address" is actionable.
**Hydrogen implementation:** Maintain a small mapping of validation scenarios to user-facing messages. Use them consistently across the site.

---

## Hydrogen implementation notes

### Cart fetching pattern
Hydrogen's `createCartHandler` (set up in `server.ts`) gives you `context.cart` with methods for all mutations. Query the cart in the root loader so every route has access:

```tsx
// app/root.tsx
export async function loader({ context }: LoaderFunctionArgs) {
  const cart = await context.cart.get();
  return { cart };
}
```

### Optimistic UI for every cart mutation
```tsx
import { useOptimisticCart } from '@shopify/hydrogen';

function CartDrawer({ cart }) {
  const optimisticCart = useOptimisticCart(cart);
  // Render from optimisticCart; UI updates instantly on +/−/add/remove
}
```

### CartForm for all mutations
```tsx
import { CartForm } from '@shopify/hydrogen';

<CartForm
  route="/cart"
  action={CartForm.ACTIONS.LinesAdd}
  inputs={{ lines: [{ merchandiseId: variant.id, quantity: 1 }] }}
>
  <button type="submit">Add to cart</button>
</CartForm>
```

### Handoff to Shopify Checkout
Do NOT build payment, shipping-rate selection, or address validation yourself. When the user clicks "Checkout," redirect to `cart.checkoutUrl`:

```tsx
<a href={cart.checkoutUrl}>Checkout</a>
// Or programmatically:
window.location.href = cart.checkoutUrl;
```

### Cart persistence
Hydrogen stores the cart ID in a session cookie by default. Make sure your `server.ts` session config uses `Secure`, `HttpOnly`, `SameSite=Lax`. On checkout completion, clear the cart.

### Analytics at the checkout step
Fire `checkout_started` when the user clicks "Checkout" (before redirect). Fire `purchase` on the order confirmation page (post-redirect back). Shopify's Customer Events Pixel handles most of this server-side — don't duplicate.
