# Search & Filters

Research: On-site search is used by roughly 30–40% of e-commerce visitors and these users convert at 2–3x the rate of non-searchers (multiple ecommerce studies). Baymard's research additionally shows that a majority of e-commerce search implementations fail basic query types — misspellings, synonyms, symbols, model numbers, and natural-language phrasing.

## Table of contents
1. [Search input placement and behavior](#search-input-placement-and-behavior)
2. [Autosuggest / predictive search](#autosuggest--predictive-search)
3. [Search results page](#search-results-page)
4. [No-results handling](#no-results-handling)
5. [Filters](#filters)
6. [Sorting](#sorting)
7. [Hydrogen implementation notes](#hydrogen-implementation-notes)

---

## Search input placement and behavior

### Visible search bar on desktop; icon-triggered on mobile is acceptable
**Source:** Baymard
**Why it matters:** Icon-only search on desktop cuts discoverability by a large margin. On mobile, a persistent input eats too much vertical space.
**Hydrogen implementation:** Conditionally render based on viewport. Use a search icon in the mobile header that opens a full-width input when tapped.

### Search input should persist the user's query after submit
**Source:** Baymard
**Why it matters:** If the user searches for "red wool scarf" and the results are wrong, they often want to tweak — not retype from scratch.
**Hydrogen implementation:** Read the query from the URL (`?q=...`) and pre-fill the input value with it.

### Tolerate typos, synonyms, and attribute mixes
**Source:** Baymard
**Why it matters:** "T-shirt" vs "tshirt" vs "tee shirt" should return the same results. "Mens blue running shoes size 10" mixes category + color + category + attribute and must still resolve.
**Hydrogen implementation:** Shopify's Storefront API `search(query: ...)` supports this reasonably. For harder cases, use Shopify Search & Discovery app or integrate Algolia / Typesense / Searchspring.

---

## Autosuggest / predictive search

### Show products + categories + queries in suggestions
**Source:** Baymard, NN/g
**Why it matters:** Users benefit from all three: a direct product match lets them skip the results page; categories help explorers; popular queries hint at what's available.
**Hydrogen implementation:** Use Shopify's Predictive Search API. Hydrogen templates ship with a `SearchFormPredictive` / `SearchResultsPredictive` pattern — start from that.

### Each suggestion row needs image + title + price (for products)
**Source:** Baymard
**Why it matters:** Text-only suggestions require another click to verify. A tiny image makes recognition instant.
**Hydrogen implementation:** Render `<Image>` at a small size (48–64px) alongside title and `<Money>` price.

### Debounce input; don't fire on every keystroke
**Source:** Performance best practice
**Why it matters:** Hitting the API on every character creates network thrash and race conditions.
**Hydrogen implementation:** Debounce 200–300ms. Cancel in-flight requests when a new one starts.

### Keyboard navigation in suggestions (↑↓ Enter Escape)
**Source:** Accessibility / NN/g
**Why it matters:** Power users and keyboard-only users expect this. It's a WCAG requirement for custom listbox widgets.
**Hydrogen implementation:** Use `role="combobox"` on the input, `role="listbox"` on the dropdown, `aria-activedescendant` to track focused suggestion.

---

## Search results page

### Show the query the user entered, prominently
**Source:** Baymard
**Why it matters:** "Results for 'red scarf'" confirms the system understood the query. Missing this creates doubt.
**Hydrogen implementation:** Render `<h1>Results for "{query}"</h1>` at the top of `app/routes/search.tsx`.

### Apply the same filters and sort as a collection page
**Source:** Baymard
**Why it matters:** Search results are just a product list with a specific filter. Users expect the same controls (price, size, color, category).
**Hydrogen implementation:** Reuse the same `FilterSidebar` and `SortControl` components from your collection routes. The Storefront API's `search` query supports `productFilters` the same way.

### Show the result count
**Source:** Baymard
**Why it matters:** "47 results" calibrates whether to browse or filter further.
**Hydrogen implementation:** `data.search.productTotalCount` or pagination metadata.

---

## No-results handling

### Never show an empty page — always recover gracefully
**Source:** Baymard
**Why it matters:** A blank "0 results" page is a dead end. Users abandon.
**Hydrogen implementation:** When `products.length === 0`:
- Apologize briefly, suggest reasons (typo? out of stock? too specific?)
- Suggest broader alternatives (remove filters, search a parent category)
- Show popular products or recent arrivals
- Offer a contact/help link

### Suggest spelling corrections
**Source:** Baymard
**Why it matters:** "Did you mean [correct term]?" rescues users who mistype, with zero effort.
**Hydrogen implementation:** Shopify Search & Discovery handles this at the backend. If you're using raw Storefront API, check if the result includes `spellingCorrections`.

---

## Filters

### Surface the most impactful filters first
**Source:** Baymard
**Why it matters:** A filter sidebar with 20 options, most irrelevant, overwhelms. Category, price, size, color, brand are the high-impact ones for most stores.
**Hydrogen implementation:** Configure filter order in Shopify Admin (Search & Discovery app). Keep long filter groups collapsed by default with the 5–8 most-used options expanded.

### Show counts next to each filter option
**Source:** Baymard
**Why it matters:** "Blue (12)" is informative; "Blue" is a guess. Users pick filters with higher counts to avoid dead ends.
**Hydrogen implementation:** The Storefront API returns `filters.values[].count`. Render it.

### Apply filters without a "Submit" button on desktop
**Source:** Baymard, NN/g
**Why it matters:** Auto-apply is faster and lower friction. Users adjust and see immediate feedback.
**Hydrogen implementation:** Use React Router's `useSubmit()` with a form `onChange` to auto-submit, or update `searchParams` directly. URL-based filter state makes this easy.

### On mobile, filters go in a full-screen drawer with a "Show N results" button
**Source:** Baymard mobile benchmark
**Why it matters:** Live-applying filters on mobile causes layout shifts while the user is still tapping. A drawer with an explicit "Show 47 results" confirmation is better.
**Hydrogen implementation:** Slide-over drawer on mobile. The button count updates as they toggle filters, but the grid behind doesn't re-render until they tap "Show".

### Multi-select within a filter group; single-select across sort
**Source:** NN/g
**Why it matters:** Users want "red OR blue OR green" — that's multi-select within color. Sort is always single.
**Hydrogen implementation:** Render checkboxes for filter values, radio buttons for sort.

### Keep filter state in the URL, not component state
**Source:** Baymard
**Why it matters:** URL-based filters are shareable, bookmarkable, back-button-friendly, and SSR-rendered for SEO.
**Hydrogen implementation:**
```tsx
const [searchParams, setSearchParams] = useSearchParams();
const activeFilters = parseFilters(searchParams);
```

### Clear-all and remove-individual controls
**Source:** Baymard
**Why it matters:** After applying 6 filters, users often want to reset. A single "Clear all" saves effort.
**Hydrogen implementation:** Render applied filters as removable chips above the product grid, plus a "Clear all filters" text link.

---

## Sorting

### Default sort should be "Best match" or "Featured," not alphabetical
**Source:** Baymard
**Why it matters:** Alphabetical is rarely what users want. Best-selling or relevance aligns with intent.
**Hydrogen implementation:** Shopify defines `RELEVANCE` (for search) and collection sort orders (`BEST_SELLING`, `MANUAL`). Use the appropriate default per context.

### Include these sort options at minimum:
- Best match / Featured (default)
- Price: low to high
- Price: high to low
- Newest
- Best selling
- Customer rating (if reviews are deeply integrated)

**Hydrogen implementation:** Map to `ProductCollectionSortKeys` in the Storefront API. The sort key goes in the URL so it's bookmarkable.

---

## Hydrogen implementation notes

### Search route
```tsx
// app/routes/search.tsx
export async function loader({ request, context }: LoaderFunctionArgs) {
  const url = new URL(request.url);
  const query = url.searchParams.get('q') || '';
  if (!query) return { query: '', results: null };

  const data = await context.storefront.query(SEARCH_QUERY, {
    variables: { query, ...getPaginationVariables(request, { pageBy: 24 }) },
    cache: context.storefront.CacheNone(), // search results should not cache aggressively
  });
  return { query, results: data };
}
```

### Predictive search
Predictive search has a separate, faster Storefront API endpoint. Use it for autosuggest with a short cache:

```tsx
const { predictiveSearch } = await context.storefront.query(PREDICTIVE_SEARCH_QUERY, {
  variables: { query, limit: 6 },
  cache: context.storefront.CacheShort(),
});
```

### Filter URL parsing
Use a consistent `filter.v.option.color=blue` naming so you can round-trip between URL and Storefront API `productFilters` input.

### SEO for search pages
Apply `<meta name="robots" content="noindex" />` on search result pages unless you have a strong reason. Google generally doesn't want these indexed.

### SEO for filter combinations
Faceted filter URLs can create infinite crawl space. Configure which filter URLs are canonical (often only single-facet pages) and noindex the rest.
