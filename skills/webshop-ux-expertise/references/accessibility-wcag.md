# Accessibility & WCAG 2.2 Compliance for E-Commerce

## Why Accessibility is Non-Negotiable

### Legal Reality
- **April 2026**: ADA Title II deadline requiring WCAG 2.1 Level AA for public entities
- Best practice standard: **WCAG 2.2 Level AA**
- E-commerce is the **#1 target**: 70% of 5,100+ lawsuits in 2025
- **37% YoY increase** could push 2026 to 5,500+ federal filings
- Pro se lawsuits up **40%** in 2025 (AI tools like ChatGPT enabling self-filed complaints)
- **456 lawsuits** (22.64%) targeted sites WITH accessibility widgets installed (overlays don't protect you)
- Penalties: **$75,000** first violation, **$150,000** for subsequent violations

### Business Case
- Accessibility fixes boost conversions **~15%**
- 71% of users with disabilities **leave inaccessible stores**
- People with disabilities + families: **$13 trillion market**, 54% of global economy
- Inclusive organizations report **28% more revenue**, 2x net income
- Tesco: **£13M annual revenue increase** after improving accessibility
- Accessibility fixes often boost SEO: **12% average organic traffic improvement**

### Audience Scale
- 1.3 billion people globally live with significant disabilities (WHO)
- 26% of US adults have some form of disability
- 8% have vision difficulties, 6% have cognitive difficulties
- Aging population: accessibility needs increase with age
- Temporary disabilities (broken arm, eye surgery) affect everyone

## WCAG 2.2 Level AA Complete Checklist for E-Commerce

### Perceivable (Can Users See/Hear Content?)

#### 1.1 Text Alternatives
- [ ] **Alt text for all product images**: Describe the product specifically ("Blue cotton t-shirt with V-neck, front view" not just "product image")
- [ ] **Decorative images**: Use `alt=""` and `role="presentation"`
- [ ] **Complex images** (size charts, infographics): Provide text alternative nearby
- [ ] **Product videos**: Captions and audio descriptions
- [ ] **Icons**: Either have visible text labels or `aria-label`

```html
<!-- Good product image alt text -->
<img src="shoe.avif"
     alt="Nike Air Max 270 in black/white colorway, side profile view showing air unit" />

<!-- Decorative image -->
<img src="divider.svg" alt="" role="presentation" />

<!-- Icon button -->
<button aria-label="Add to wishlist">
  <svg aria-hidden="true"><!-- heart icon --></svg>
</button>
```

#### 1.2 Time-Based Media
- [ ] **Product videos**: Synchronized captions (not auto-generated)
- [ ] **Live shopping streams**: Real-time captions
- [ ] **Audio content**: Transcripts available
- [ ] **Video testimonials**: Captions + text alternative

```html
<video controls>
  <source src="product-demo.mp4" type="video/mp4" />
  <track kind="captions" src="demo-en.vtt" srclang="en" label="English" default />
  <track kind="descriptions" src="demo-desc-en.vtt" srclang="en" label="English Audio Description" />
</video>
```

#### 1.3 Adaptable
- [ ] **Semantic HTML**: Use proper elements (`<nav>`, `<main>`, `<article>`, `<section>`, `<aside>`)
- [ ] **Heading hierarchy**: Logical h1-h6 structure (h1 = product name on PDP)
- [ ] **Lists**: Use `<ul>/<ol>` for product features, navigation
- [ ] **Tables**: Use `<th>` with `scope` for comparison tables, size charts
- [ ] **Forms**: Associate `<label>` with every input
- [ ] **Landmarks**: `<header>`, `<nav>`, `<main>`, `<footer>` for screen reader navigation

```html
<main>
  <article itemscope itemtype="https://schema.org/Product">
    <h1>Product Name</h1>

    <section aria-label="Product images">
      <!-- Gallery -->
    </section>

    <section aria-label="Product details">
      <h2>Details</h2>
      <ul>
        <li>Feature 1</li>
        <li>Feature 2</li>
      </ul>
    </section>

    <section aria-label="Size guide">
      <h2>Size Guide</h2>
      <table>
        <thead>
          <tr>
            <th scope="col">Size</th>
            <th scope="col">Chest (inches)</th>
            <th scope="col">Length (inches)</th>
          </tr>
        </thead>
        <tbody>
          <tr>
            <th scope="row">S</th>
            <td>36-38</td>
            <td>27</td>
          </tr>
        </tbody>
      </table>
    </section>
  </article>
</main>
```

#### 1.4 Distinguishable
- [ ] **Color contrast**: 4.5:1 for normal text, 3:1 for large text (18px+ or 14px+ bold)
- [ ] **UI component contrast**: 3:1 for borders, icons, focus indicators
- [ ] **Not color alone**: Don't use only color for in-stock/out-of-stock, errors, sale prices
- [ ] **Text resize**: Content readable at 200% zoom without horizontal scrolling
- [ ] **Text spacing**: Functional at 1.5x line height, 2x paragraph spacing, 0.12em letter spacing
- [ ] **Hover/focus content**: Dismissible, hoverable, persistent

```css
/* Minimum contrast: 4.5:1 for text */
:root {
  --text-primary: #1a1a1a;      /* On white: 16.7:1 */
  --text-secondary: #525252;     /* On white: 7.1:1 */
  --text-on-orange: #1a1a1a;    /* On #f97316: 4.6:1 */
  --border-default: #737373;     /* On white: 4.6:1 */
}

/* Sale price: don't rely on color alone */
.sale-price {
  color: var(--color-error);
  font-weight: 700; /* Visual weight difference */
}
.sale-price::before {
  content: "Sale: "; /* Text indicator */
  /* Screen reader will read "Sale: $49.99" */
}
```

### Operable (Can Users Navigate and Interact?)

#### 2.1 Keyboard Accessible
- [ ] **All interactive elements**: Reachable and operable via keyboard
- [ ] **Tab order**: Logical, follows visual flow
- [ ] **No keyboard traps**: User can always Tab away (except modals, which trap focus properly)
- [ ] **Custom components**: Space/Enter to activate buttons, Arrow keys for menus
- [ ] **Skip links**: "Skip to main content" as first focusable element

```html
<!-- Skip navigation -->
<a href="#main-content" class="sr-only focus:not-sr-only
   focus:absolute focus:top-4 focus:left-4 focus:z-50
   focus:bg-white focus:p-4 focus:shadow-lg">
  Skip to main content
</a>

<header>
  <nav aria-label="Main navigation"><!-- ... --></nav>
</header>

<main id="main-content" tabindex="-1">
  <!-- Main content -->
</main>
```

#### 2.2 Enough Time
- [ ] **Session timeouts**: Warn user 20+ seconds before, allow extension
- [ ] **Auto-advancing carousels**: Pause on hover/focus, provide manual controls
- [ ] **Countdown timers** (flash sales): Accessible to screen readers, pausable
- [ ] **Cart expiration**: Generous timeouts with warning

```html
<!-- Accessible carousel -->
<section aria-label="Featured products" aria-roledescription="carousel">
  <button aria-label="Pause slideshow">Pause</button>
  <div role="group" aria-roledescription="slide" aria-label="1 of 5">
    <!-- Slide content -->
  </div>
  <button aria-label="Previous slide">Previous</button>
  <button aria-label="Next slide">Next</button>
</section>
```

#### 2.4 Navigable
- [ ] **Page titles**: Descriptive (`"Blue Cotton T-Shirt | Store Name"`)
- [ ] **Focus order**: Matches visual order
- [ ] **Link purpose**: Clear from link text (not "click here")
- [ ] **Multiple navigation**: Search, breadcrumbs, categories, sitemap
- [ ] **Headings and labels**: Descriptive and unique
- [ ] **Focus visible**: Clear, high-contrast focus indicators

```css
/* High-visibility focus indicators */
:focus-visible {
  outline: 3px solid var(--color-focus);
  outline-offset: 2px;
  border-radius: 2px;
}

/* Never remove focus outlines */
/* BAD: *:focus { outline: none; } */
```

#### 2.5 Input Modalities
- [ ] **Touch targets**: Minimum 44x44 CSS pixels (48x48 recommended)
- [ ] **Pointer gestures**: Single-pointer alternatives for swipe/pinch
- [ ] **Dragging**: Non-dragging alternatives for all drag operations
- [ ] **Motion activation**: Can disable motion-based input

```css
/* Touch targets minimum size */
button, a, input, select {
  min-height: 44px;
  min-width: 44px;
}

/* Adequate spacing between touch targets */
.product-grid button + button {
  margin-top: 8px;
}
```

### Understandable (Can Users Understand Content?)

#### 3.1 Readable
- [ ] **Language**: `<html lang="en">` attribute set correctly
- [ ] **Jargon**: Plain language for error messages and instructions
- [ ] **Abbreviations**: Expand on first use

#### 3.2 Predictable
- [ ] **No unexpected changes**: Selecting a filter doesn't navigate away
- [ ] **Consistent navigation**: Same order on every page
- [ ] **Consistent identification**: Same icons/labels for same functions throughout

#### 3.3 Input Assistance
- [ ] **Error identification**: Clearly describe what's wrong
- [ ] **Labels**: Every form field has a visible label
- [ ] **Error suggestions**: Tell user how to fix it
- [ ] **Error prevention**: Confirm before purchase, allow review/correction

```html
<!-- Accessible form field with error -->
<div class="form-group">
  <label for="email">Email address <span aria-hidden="true">*</span></label>
  <input
    id="email"
    type="email"
    autocomplete="email"
    required
    aria-required="true"
    aria-invalid="true"
    aria-describedby="email-error"
  />
  <p id="email-error" role="alert" class="error">
    Please enter a valid email address (example: name@domain.com)
  </p>
</div>

<!-- Checkout confirmation -->
<section aria-label="Order review">
  <h2>Review Your Order</h2>
  <!-- Show all items, prices, shipping, total -->
  <!-- Allow editing before final submission -->
  <button>Edit Cart</button>
  <button>Place Order ($99.99)</button>
</section>
```

### Robust (Does It Work with Assistive Technology?)

#### 4.1 Compatible
- [ ] **Valid HTML**: No duplicate IDs, proper nesting
- [ ] **ARIA usage**: Correct roles, states, properties
- [ ] **Custom components**: Full ARIA implementation
- [ ] **Status messages**: `role="status"` or `aria-live` for dynamic updates

```html
<!-- Cart update notification -->
<div role="status" aria-live="polite" class="sr-only">
  Item added to cart. Cart total: 3 items, $149.97
</div>

<!-- Loading state -->
<div role="status" aria-live="polite">
  <span class="sr-only">Loading product details...</span>
  <div class="spinner" aria-hidden="true"></div>
</div>

<!-- Search results count -->
<div role="status" aria-live="polite">
  Showing 24 of 156 results for "blue shirt"
</div>
```

## E-Commerce Specific Patterns

### Product Image Gallery
```html
<div role="group" aria-label="Product images">
  <!-- Main image -->
  <div aria-live="polite">
    <img id="main-image" src="current.avif"
         alt="Blue cotton t-shirt, front view" />
  </div>

  <!-- Thumbnail navigation -->
  <div role="tablist" aria-label="Product image views">
    <button role="tab" aria-selected="true"
            aria-controls="main-image"
            aria-label="Front view (current)">
      <img src="thumb-front.avif" alt="" />
    </button>
    <button role="tab" aria-selected="false"
            aria-controls="main-image"
            aria-label="Back view">
      <img src="thumb-back.avif" alt="" />
    </button>
    <button role="tab" aria-selected="false"
            aria-controls="main-image"
            aria-label="Detail view">
      <img src="thumb-detail.avif" alt="" />
    </button>
  </div>
</div>
```

### Size/Variant Selector
```html
<fieldset>
  <legend>Select size</legend>
  <div role="radiogroup" aria-label="Available sizes">
    <label>
      <input type="radio" name="size" value="S" />
      <span>S</span>
    </label>
    <label>
      <input type="radio" name="size" value="M" checked />
      <span>M</span>
    </label>
    <label class="unavailable">
      <input type="radio" name="size" value="L" disabled />
      <span>L (Out of Stock)</span>
    </label>
  </div>
</fieldset>
```

### Add to Cart with Feedback
```html
<button
  aria-label="Add Blue Cotton T-Shirt, size M, to cart"
  aria-busy="false"
  data-loading-text="Adding to cart..."
>
  Add to Cart - $49.99
</button>

<!-- Success feedback (announced to screen readers) -->
<div role="status" aria-live="assertive" class="sr-only">
  Blue Cotton T-Shirt added to cart. Cart now contains 3 items.
</div>
```

### Modal/Drawer (Quick View, Cart, Filters)
```typescript
// Focus trap for modals
function Modal({ isOpen, onClose, children, title }) {
  const modalRef = useRef(null);

  useEffect(() => {
    if (isOpen) {
      // Save previous focus
      const previousFocus = document.activeElement;

      // Focus first element in modal
      modalRef.current?.querySelector('[tabindex="-1"]')?.focus();

      // Trap focus within modal
      const handleKeyDown = (e) => {
        if (e.key === 'Escape') onClose();
        if (e.key === 'Tab') {
          const focusable = modalRef.current.querySelectorAll(
            'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
          );
          const first = focusable[0];
          const last = focusable[focusable.length - 1];

          if (e.shiftKey && document.activeElement === first) {
            e.preventDefault();
            last.focus();
          } else if (!e.shiftKey && document.activeElement === last) {
            e.preventDefault();
            first.focus();
          }
        }
      };

      document.addEventListener('keydown', handleKeyDown);

      return () => {
        document.removeEventListener('keydown', handleKeyDown);
        previousFocus?.focus(); // Restore focus
      };
    }
  }, [isOpen, onClose]);

  if (!isOpen) return null;

  return (
    <div role="dialog" aria-modal="true" aria-label={title} ref={modalRef}>
      <h2 tabIndex={-1}>{title}</h2>
      {children}
      <button onClick={onClose} aria-label="Close dialog">Close</button>
    </div>
  );
}
```

## Testing Tools & Procedures

### Automated Testing
- **axe-core**: Industry standard, integrates with Jest, Cypress, Playwright
- **Lighthouse**: Built into Chrome DevTools, CI/CD integration
- **Pa11y**: Command-line accessibility testing
- **WAVE**: Browser extension for visual overlay of issues

### Manual Testing Checklist
1. **Keyboard only**: Navigate entire purchase flow without mouse
2. **Screen reader**: Test with NVDA (Windows) or VoiceOver (Mac)
3. **Zoom**: Test at 200% and 400% zoom levels
4. **Color**: View in grayscale to check color-only indicators
5. **Motion**: Test with `prefers-reduced-motion` enabled
6. **High contrast**: Test with Windows High Contrast Mode

### Automated Test Example
```typescript
// Playwright + axe-core accessibility test
import { test, expect } from '@playwright/test';
import AxeBuilder from '@axe-core/playwright';

test('product page accessibility', async ({ page }) => {
  await page.goto('/products/blue-tshirt');

  const results = await new AxeBuilder({ page })
    .withTags(['wcag2a', 'wcag2aa', 'wcag22aa'])
    .analyze();

  expect(results.violations).toEqual([]);
});

test('checkout flow keyboard accessible', async ({ page }) => {
  await page.goto('/checkout');

  // Tab through all form fields
  await page.keyboard.press('Tab'); // Should focus email
  await expect(page.locator(':focus')).toHaveAttribute('type', 'email');

  await page.keyboard.press('Tab'); // Should focus name
  await expect(page.locator(':focus')).toHaveAttribute('autocomplete', 'name');

  // Verify no focus traps
  // Tab through entire form and verify reaching submit button
});
```

## Screen Reader Utilities

```css
/* Visually hidden but accessible to screen readers */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}

/* Show on focus (for skip links) */
.sr-only:focus,
.sr-only:focus-within {
  position: static;
  width: auto;
  height: auto;
  padding: 1rem;
  margin: 0;
  overflow: visible;
  clip: auto;
  white-space: normal;
}
```

## Accessibility Statement Template

Every e-commerce site should publish an accessibility statement:

```markdown
# Accessibility Statement

[Store Name] is committed to ensuring digital accessibility for all users,
including those with disabilities.

## Standards
We aim to conform to WCAG 2.2 Level AA standards.

## Current Status
[Describe known issues and timeline for fixes]

## Feedback
If you encounter accessibility barriers, please contact us:
- Email: accessibility@store.com
- Phone: [accessible phone number]
- Form: [accessible contact form link]

We aim to respond within 2 business days.

## Third-Party Content
[Note any third-party content that may not be fully accessible]

## Last Updated
[Date of last accessibility audit]
```
