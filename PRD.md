# Retrocamco — Product Requirements Document

### Website Build Reference for Claude Code

**Version:** 1.1

**Template Reference:** drinkvuum.com (source code analyzed + screenshots reviewed)

**Platform:** Shopify

**ICP Reference:** Retrocamco ICP Guide v1.0

---

## 1. PROJECT OVERVIEW

**Brand:** Retrocamco

**Product:** Mini Thumb Camera — tiny wearable digital camera (keychain/necklace form factor), 1080P photo & video, retro Y2K/2000s aesthetic, 9 colorways

**Price:** $29

**Channels:** Instagram, TikTok, Facebook

**Target Audience:** 18–30 year olds, Gen Z / young Millennial, aesthetic-driven, social-media-native

**Stage:** Startup — first website build

**Primary Goal:** Drive direct-to-consumer product sales via a visually striking, mobile-first Shopify storefront

**Template to mimic:** drinkvuum.com — custom Shopify theme using Vue.js components, Tailwind CSS utility classes, and Swiper.js for carousels. We replicate the layout system, interaction patterns, and section structure — not their branding or colors.

---

## 2. TECH STACK

* **Platform:** Shopify (Dawn as base theme or custom)
* **Frontend framework:** Vue.js 3 (used by VUUM for header, popups, featured products, cart drawer)
* **CSS:** Tailwind CSS utility classes + CSS custom properties
* **Carousel:** Swiper.js (load via CDN) — also used for the auto-scrolling colorway panel
* **Fonts:** Google Fonts
  * Display: `Bebas Neue` — headlines, hero, section titles
  * Body: `DM Sans` — paragraphs, descriptions
  * Accent/Labels: `Space Mono` — tags, badges, small meta text
* **Icons:** Inline SVGs only
* **Animations:** CSS transitions + `requestAnimationFrame` for the auto-scroll panel. Intersection Observer for scroll-reveal. No heavy JS animation libraries.
* **Images:** WebP with JPG fallback. All compressed aggressively. Shopify CDN srcsets for responsive delivery.

---

## 3. DESIGN TOKENS

### Color Palette

```css
:root {
  --color-bg:           #F5F0E8;  /* Warm cream — main background */
  --color-bg-dark:      #0F1A2E;  /* Deep navy — hero overlay, dark sections */
  --color-red:          #D92B2B;  /* Bold red — primary CTA, accents */
  --color-teal:         #1A9BAF;  /* Teal — secondary accent, links */
  --color-orange:       #E8732A;  /* Orange — highlights, tertiary accent */
  --color-yellow:       #F2C12E;  /* Yellow — colorway accent */
  --color-text:         #3A3530;  /* Warm dark gray — body text */
  --color-text-muted:   #7A726B;  /* Muted warm gray — meta, captions */
  --color-white:        #FFFFFF;
  --color-surface:      #FFFFFF;  /* Card/panel backgrounds */
  --color-border:       rgba(0,0,0,0.08);
  --color-logo:         var(--color-white); /* overrides to dark on scroll */
}
```

### Typography Scale

```css
:root {
  --font-display: 'Bebas Neue', sans-serif;
  --font-body:    'DM Sans', sans-serif;
  --font-mono:    'Space Mono', monospace;

  --text-hero:    clamp(72px, 12vw, 140px);
  --text-h1:      clamp(48px, 7vw, 88px);
  --text-h2:      clamp(36px, 5vw, 64px);
  --text-h3:      clamp(24px, 3.5vw, 40px);
  --text-h4:      clamp(16px, 2vw, 22px);
  --text-body:    16px;
  --text-small:   13px;

  --gutter:         32px;
  --gutter-mobile:  20px;
  --section-gap:    clamp(40px, 6vw, 80px);
}
```

### Colorway Data (All 9 Products)

```js
const colorways = [
  { handle: "black",        title: "Black",        hex: "#1A1A1A",  fg: "#FFFFFF" },
  { handle: "blue",         title: "Blue",         hex: "#1B4FD8",  fg: "#FFFFFF" },
  { handle: "green",        title: "Green",        hex: "#4CAF50",  fg: "#FFFFFF" },
  { handle: "white",        title: "White",        hex: "#F5F0E8",  fg: "#0F1A2E" },
  { handle: "yellow",       title: "Yellow",       hex: "#F2C12E",  fg: "#0F1A2E" },
  { handle: "red",          title: "Red",          hex: "#D92B2B",  fg: "#FFFFFF" },
  { handle: "blue-green",   title: "Blue / Green", hex: "#1A9BAF",  fg: "#FFFFFF" },
  { handle: "gray",         title: "Gray",         hex: "#8A8A8A",  fg: "#FFFFFF" },
  { handle: "transparent",  title: "Transparent",  hex: "#D0EAF0",  fg: "#0F1A2E" },
]
```

> **Note on hex values:** The values above are starting approximations based on the product images. Refine to exact match once final product photography is confirmed.

---

## 4. PAGE LAYOUT SYSTEM

### Critical: VUUM's Overlap Layout Pattern

VUUM uses a CSS trick where the main content pulls up behind the hero. Replicate exactly:

```css
:root {
  --margin-main: -100vh;
  --margin-main-right: 0;
}

#main {
  padding-top: var(--margin-main);
  padding-right: var(--margin-main-right);
}

@media (min-width: 1024px) {
  :root {
    --margin-main-right: 33.333333%;
  }
}
```

**What this creates:**

* Hero image fills 100vh, header floats above it (transparent/absolute)
* Main content slides up underneath the hero on scroll
* On desktop, right 1/3 is reserved for the auto-scrolling colorway panel
* On mobile, the colorway panel stacks below the hero copy in normal document flow

### Header Position

```css
header {
  position: absolute;
  top: 0; left: 0;
  width: 100%; height: 100%;
  pointer-events: none;
}
header * { pointer-events: auto; }
```

Logo uses `var(--color-logo)` — white over hero, switches to dark (`--color-text`) after scrolling past hero height via IntersectionObserver.

---

## 5. SITE STRUCTURE

### Pages

```
/                            Homepage
/collections/all             Shop — all 9 colorways
/products/[handle]           Product page (one per colorway)
/pages/about                 Brand story
/pages/faq                   FAQ
/pages/contact               Contact form
```

### Navigation

**Desktop:**

* Left: `Shop` (mega dropdown), `About`
* Center: Retrocamco wordmark → `/`
* Right: `FAQ`, Cart icon with item count badge

**Mobile (hamburger drawer, slides from left):**

* Primary: Shop (expands to list all 9 colorways), About, FAQ, Contact
* Secondary: Instagram, TikTok, Facebook

**Announcement Bar (2 rotating slides, auto-rotates every 4s):**

* Slide 1: "Free shipping on orders over $50"
* Slide 2: "pick your colorway. own your aesthetic."

---

## 6. HOMEPAGE SECTIONS

### Section 1 — Hero

* Full `100vh` background image (lifestyle photo: camera worn as necklace or clipped to keys, warm/candid/slightly lo-fi)
* Fallback background: `var(--color-bg-dark)`
* No text in hero — text lives in the overlapping section below (VUUM pattern)
* Header is transparent with white logo over image
* Mobile: `80vh`

```html
<section id="hero">
  <div class="relative" style="height: 100vh;">
    <div class="absolute inset-0 w-full h-full">
      <img src="[hero-lifestyle.jpg]" loading="eager" class="w-full h-full object-cover"
           alt="Retrocamco mini thumb camera worn as a necklace" />
    </div>
  </div>
</section>
<style>
  :root { --margin-main: -100vh; --color-logo: var(--color-white); }
</style>
```

---

### Section 2 — Auto-Scrolling Colorway Panel ⭐ KEY INTERACTION

**VUUM equivalent:** `#featured-products` — right 1/3 panel, products scroll upward continuously

This is the most important interaction to replicate. Based on the VUUM screenshots, here is the exact behavior:

#### Layout

* **Desktop:** Absolutely positioned right panel, `width: 33.333%; top: 0; bottom: 0; right: 0;`
* **Mobile:** Horizontal Swiper carousel below the text section

#### Auto-Scroll Behavior (desktop)

The colorway cards continuously and slowly scroll **upward** on their own — creating a living, breathing product showcase. The scroll loops infinitely so there is no visible end.

```js
// Auto-scroll implementation using requestAnimationFrame
class AutoScrollPanel {
  constructor(el) {
    this.el = el;           // the scrollable container
    this.speed = 0.5;       // px per frame — slow, deliberate scroll upward
    this.paused = false;
    this.position = 0;
    this.totalHeight = 0;   // calculated from all cards
    this.animate();
  }

  animate() {
    if (!this.paused) {
      this.position += this.speed;
      // Reset when first set of cards has fully scrolled out — creates seamless loop
      if (this.position >= this.totalHeight / 2) {
        this.position = 0;
      }
      this.el.style.transform = `translateY(-${this.position}px)`;
    }
    requestAnimationFrame(() => this.animate());
  }

  pause()  { this.paused = true; }
  resume() { this.paused = false; }
}
```

**Infinite loop technique:** Duplicate the full list of 9 colorway cards so the DOM contains 18 cards total. When the scroll offset reaches the height of the first 9 cards, reset to 0. This creates a seamless, gap-free loop with no jump.

#### Hover Behavior (desktop)

When the user hovers over any colorway card in the panel:

1. **The auto-scroll stops immediately** — the carousel freezes on whatever card the cursor is over
2. **The background of that card changes** to the colorway's own hex color (e.g., hovering Red card → card background becomes `#D92B2B`)
3. **Foreground text** switches to the appropriate `fg` value for legibility (e.g., white text on dark colorways)
4. **A "Shop Now" button** appears (or becomes visible) within the card
5. When the cursor leaves the card, the background reverts and the scroll resumes

```js
// Attach to each card
card.addEventListener('mouseenter', () => {
  scroller.pause();
  card.style.backgroundColor = colorway.hex;
  card.style.color = colorway.fg;
  card.querySelector('.shop-btn').style.opacity = '1';
});

card.addEventListener('mouseleave', () => {
  scroller.resume();
  card.style.backgroundColor = '';
  card.style.color = '';
  card.querySelector('.shop-btn').style.opacity = '0';
});
```

#### Card Structure (each colorway)

```html
<a href="/products/[handle]" class="colorway-card" data-hex="[hex]" data-fg="[fg]">
  <!-- Product image — square, clean product shot -->
  <div class="card-image">
    <img src="[colorway-image.webp]" alt="[Colorway Name] Retrocamco camera" />
  </div>

  <!-- Info row below image -->
  <div class="card-info">
    <div class="card-meta">
      <span class="card-name">[Colorway Name]</span>
      <span class="card-price">$29</span>
    </div>
    <button class="shop-btn" style="opacity: 0; transition: opacity 200ms ease;">
      SHOP
    </button>
  </div>
</a>
```

#### Card Styling

```css
.colorway-card {
  display: block;
  width: 100%;
  padding: 24px;
  border-bottom: 1px solid var(--color-border);
  text-decoration: none;
  transition: background-color 250ms ease, color 250ms ease;
  cursor: pointer;
}

.card-image img {
  width: 100%;
  aspect-ratio: 1 / 1;
  object-fit: contain;
  transition: transform 300ms ease;
}

.colorway-card:hover .card-image img {
  transform: scale(1.04);
}

.card-info {
  display: flex;
  align-items: center;
  justify-content: space-between;
  margin-top: 16px;
}

.card-name {
  font-family: var(--font-display);
  font-size: 22px;
  letter-spacing: 1px;
  text-transform: uppercase;
}

.card-price {
  font-family: var(--font-mono);
  font-size: 14px;
}

.shop-btn {
  font-family: var(--font-display);
  font-size: 14px;
  letter-spacing: 2px;
  padding: 8px 20px;
  border: 1px solid currentColor;
  background: transparent;
  color: inherit;
  cursor: pointer;
  transition: opacity 200ms ease;
}
```

#### Panel Container

```css
#colorway-panel {
  position: absolute;
  right: 0;
  top: 0;
  bottom: 0;
  width: 33.333333%;
  overflow: hidden;        /* clip the scrolling list */
  background: var(--color-bg);
  border-left: 1px solid var(--color-border);
}

.colorway-scroll-track {
  /* Will contain 18 cards (9 originals + 9 duplicates for seamless loop) */
  will-change: transform;
}
```

#### Mobile Fallback

On mobile (`< 1024px`), the auto-scroll panel does not exist. Replace with a horizontal Swiper carousel:

```js
new Swiper('.colorway-swiper-mobile', {
  slidesPerView: 1.3,
  spaceBetween: 16,
  grabCursor: true,
})
```

---

### Section 3 — Text with Inline Popups

Large flowing paragraph with hoverable inline keyword popups (VUUM's signature pattern).

**Body copy:**

> "tiny camera [POPUP-1], always on you. shoots warm, shoots grainy, shoots like it's 2004 [POPUP-2]. clip it to your keys or wear it around your neck. made for people who collect moments, not megapixels."

**Popup 1 — "tiny camera":**

* Image: product in palm of hand / close-up of lens
* Heading: "Record Anytime, Anywhere"
* Body: "1080P photo and video in a camera the size of your thumb. Rechargeable, reusable, and always ready."

**Popup 2 — "shoots like it's 2004":**

* Image: example lo-fi photo taken with the camera
* Heading: "The Y2K Look, Captured"
* Body: "Warm, grainy, imperfect. The way photos looked before everyone had a studio in their pocket."

**Popup behavior:**

* Desktop: hover to open, hover-leave to close. Card (~400px wide) fades in with `opacity` transition, positioned left of trigger, `translateY(-50%)`
* Mobile: tap to open as full-width bottom sheet, slides up with `transform` transition
* Trigger: small circular `<button>` (~20px mobile / 10px desktop), inline in text flow

**CTA:** "Shop Now" → `/collections/all`

---

### Section 4 — Social Proof / Review Carousel

Horizontal Swiper carousel of review cards. Recommend **Judge.me** or  **Junip** .

**Card structure:** 5-star rating + quote + customer name/handle + card border

**Placeholder cards (pre-reviews):**

1. ★★★★★ "literally got stopped three times at a concert asking where i got this" — maya
2. ★★★★★ "under $30 and it's my favorite thing i own. the red one slaps." — j.creates
3. ★★★★★ "bought the transparent one and it looks insane as a necklace. obsessed." — soph

**Swiper config:**

```js
new Swiper('.review-swiper', {
  slidesPerView: 1.2, spaceBetween: 16,
  breakpoints: {
    577:  { slidesPerView: 2,  spaceBetween: 16 },
    1024: { slidesPerView: 3,  spaceBetween: 24 }
  }
})
```

---

### Section 5 — Value Props

**Section heading:** "tiny camera. huge personality."

**Bordered box — top row (3 text chips):**

* "Always With You"
* "Pick Your Colorway"
* "Under $30"

**Bordered box — bottom row (3 icon + label columns):**

| Icon               | Label               |
| ------------------ | ------------------- |
| Camera/lens SVG    | 1080P Photo & Video |
| Chain/keychain SVG | Keychain + Necklace |
| Color palette SVG  | 9 Colorways         |

Match VUUM's HTML structure exactly (see PRD v1.0 Section 5 for full markup).

---

### Section 6 — Brand Story Text

Large h3 paragraph + CTA:

> "Retrocamco is more than a camera. it's a daily carry, a creative act, a way of saying — this moment mattered enough to capture. built for people who love the look of early 2000s photos but live in the present."

CTA: "About Us" → `/pages/about`

---

### Section 7 — Footer

**Left (1/3):** Newsletter signup — "Stay in the Loop" + "Sign up and get 10% off."

**Right (2/3):** 3 columns — Explore (Shop, About), Support (Contact, FAQ), Follow (Instagram, TikTok, Facebook)

**Bottom bar:** ©2025 Retrocamco. All Rights Reserved. | Privacy Policy | Terms of Use

**Background:** `var(--color-bg)` (cream) with `border-top`

---

## 7. PRODUCT PAGE

### URL

`/products/[colorway-handle]` — one Shopify product per colorway.

### Desktop Layout

Two-column, 55/45 split:

* Left 55%: Image gallery (main + thumbnails)
* Right 45%: Product info + Add to Cart

### Product Info Panel

```
[Colorway Name]                  ← Bebas Neue, ~48px
Retrocamco Mini Thumb Camera

$29.00

[Color swatch selector — 9 swatches]
● ● ● ● ● ● ● ● ●               ← active has ring border
  [Active colorway name]

[Add to Cart — $29]              ← full width, red bg, white text

─────────────────────────────────
• 1080P photo & video
• Keychain + necklace chain included
• MicroSD card compatible
• Rechargeable via USB-C
• Tiny enough to forget you're wearing it

─────────────────────────────────
[FAQ Accordion — 4 questions]
```

### Color Swatch Selector (9 swatches)

* Each is an `<a>` linking to `/products/[handle]`
* Background: each colorway's hex
* Active: `box-shadow: 0 0 0 2px white, 0 0 0 4px [hex]`
* Hover: `transform: scale(1.1)`
* Label below shows name of active colorway

### Sticky Add to Cart (mobile)

```css
.sticky-atc {
  position: fixed; bottom: 0; left: 0; right: 0;
  padding: 12px 20px;
  background: var(--color-bg);
  border-top: 1px solid var(--color-border);
  z-index: 100;
}
```

### Trust Signals

```
🔒 Secure Checkout   📦 Ships in 2–3 days   ↩️ 30-day returns
```

### FAQ Accordion (product page)

1. "Does it actually take real photos and video?"
2. "What's in the box?"
3. "How do I transfer photos to my phone?"
4. "Is it waterproof?"

---

## 8. HEADER COMPONENT

### Behavior

* **Homepage:** `position: absolute` — transparent, white logo
* **All other pages:** `position: sticky; top: 0` — solid cream background, dark logo
* **Scroll trigger (homepage):** IntersectionObserver on hero bottom → add `.scrolled` class → transitions to solid bg + dark logo
* **Height:** `110px` desktop / `70px` mobile

### Desktop Layout

```
[Shop ↓]  [About]        [RETROCAMCO]        [FAQ]  [🛒]
```

### Shop Mega Dropdown

* Full-width panel, 9 colorway cards in a grid (3×3 on desktop)
* Each card: product image + colorway name + color dot
* "View All Colorways →" link
* Background: `var(--color-bg)`, top border, `opacity` transition

### Mobile Nav Drawer

* Slides from left, full height
* Shop expands to show all 9 colorways with colored dots
* Secondary: Instagram, TikTok, Facebook

### Cart Drawer

* Slides from right, `width: 400px; max-width: 90vw`
* Line items: image + name + colorway + qty stepper + price
* Subtotal + Checkout button (red)
* Empty state: "Your cart is empty. Go find your vibe." + Shop Now CTA

---

## 9. SHOPIFY SETUP

### Products (one per colorway — 9 total)

| Product Title | Handle          | Price |
| ------------- | --------------- | ----- |
| Black         | `black`       | $29   |
| Blue          | `blue`        | $29   |
| Green         | `green`       | $29   |
| White         | `white`       | $29   |
| Yellow        | `yellow`      | $29   |
| Red           | `red`         | $29   |
| Blue / Green  | `blue-green`  | $29   |
| Gray          | `gray`        | $29   |
| Transparent   | `transparent` | $29   |

### Product Metafields

| Namespace  | Key                         | Type             | Example     |
| ---------- | --------------------------- | ---------------- | ----------- |
| `custom` | `colorway_hex`            | Color            | `#D92B2B` |
| `custom` | `colorway_hex_foreground` | Color            | `#FFFFFF` |
| `custom` | `colorway_short_name`     | Single line text | `Red`     |

### Collections

* `all` — all 9 products

### Theme Sections (Liquid)

1. `section-hero.liquid`
2. `section-colorway-panel.liquid` — auto-scroll + hover interaction
3. `section-text-popups.liquid` — reusable (used twice on homepage)
4. `section-value-props.liquid`
5. `section-review-carousel.liquid`
6. `section-footer.liquid`
7. `snippet-header-bar.liquid`
8. `snippet-cart-drawer.liquid`
9. `template-product.liquid`

### Apps to Install

| App               | Purpose                |
| ----------------- | ---------------------- |
| Judge.me or Junip | Reviews                |
| Klaviyo           | Email capture          |
| Meta Pixel        | Facebook/Instagram ads |
| TikTok Pixel      | TikTok ads             |
| Google & YouTube  | GA4                    |

---

## 10. COPY & CONTENT

### Global

* **Tagline:** "shoot like it's 2004."
* **Meta title:** "Retrocamco — Tiny Camera. Huge Nostalgia."
* **Meta description:** "Mini thumb cameras with a retro Y2K feel. 1080P photo & video. 9 colorways to choose from. Clip it to your keys or wear it as a necklace. $29."

### CTA Buttons

| Location                  | Text                 |
| ------------------------- | -------------------- |
| Homepage hero copy        | "Shop Now"           |
| Homepage brand story      | "About Us"           |
| Product page              | "Add to Cart — $29" |
| Colorway panel (on hover) | "SHOP"               |
| Cart empty state          | "Find Your Vibe"     |
| Nav mega dropdown         | "View All Colorways" |
| Footer newsletter         | "Sign Up"            |

---

## 11. RESPONSIVE BREAKPOINTS

```css
/* Mobile first */
/* Tablet: 768px+ */
@media (min-width: 768px) { ... }
/* Desktop: 1024px+ — matches VUUM's lg: breakpoint */
@media (min-width: 1024px) { ... }
```

| Element                 | Mobile                       | Desktop                        |
| ----------------------- | ---------------------------- | ------------------------------ |
| Hero height             | 80vh                         | 100vh                          |
| Colorway panel          | Horizontal Swiper carousel   | Auto-scroll right 1/3 panel    |
| Panel hover interaction | N/A (tap navigates directly) | Pause scroll + bg color change |
| Header                  | Sticky, hamburger            | Absolute over hero             |
| Inline popups           | Bottom sheet                 | Floating card                  |
| Value props             | Stacked                      | 3-column grid                  |
| Footer                  | Single column                | 2-column                       |
| Product swatches        | 3×3 grid                    | Row of 9                       |

---

## 12. PERFORMANCE

* **LCP target:** < 2.5s on mobile 4G
* Hero: `loading="eager"`, max 1920px, full srcset
* All other images: `loading="lazy"`, WebP, explicit `width` + `height`
* Auto-scroll: uses `transform: translateY()` (GPU-composited, no layout reflow)
* `will-change: transform` on the scroll track element
* Swiper: loaded only on pages using carousels
* All non-critical scripts: `defer` or `async`

---

## 13. ACCESSIBILITY

* Color swatches: `aria-label="[Name] colorway"` on each, `aria-current="true"` on active
* Auto-scroll panel: `prefers-reduced-motion` media query — disable auto-scroll, show static list instead
* Popup modals: `aria-controls`, `aria-expanded`, focus management on open
* Cart drawer: `role="dialog"`, `aria-modal="true"`, focus trap, Escape to close
* Announcement bar: `aria-live="polite"`
* All tap targets: minimum 44×44px

```css
@media (prefers-reduced-motion: reduce) {
  .colorway-scroll-track {
    animation: none;
    transform: none !important;
  }
}
```

---

## 14. OUT OF SCOPE (Launch v1)

* Subscription / subscribe-and-save
* Wholesale or stockist locator
* Affiliate program
* Blog or editorial content
* Loyalty points
* Product bundles
* Multi-currency

---

## 15. DEVELOPMENT CHECKLIST

### Foundation

* [ ] Shopify store with 9 products (one per colorway)
* [ ] `colorway_hex`, `colorway_hex_foreground`, `colorway_short_name` metafields on all products
* [ ] Collection `all` with all 9 products
* [ ] Google Fonts loaded
* [ ] CSS custom properties defined
* [ ] Swiper.js loaded via CDN

### Global Components

* [ ] Announcement bar (2 slides, 4s auto-rotate)
* [ ] Header (transparent homepage / solid other pages)
* [ ] Mobile nav drawer with all 9 colorways
* [ ] Shop mega dropdown (3×3 grid of 9 colorways)
* [ ] Cart drawer

### Homepage — Colorway Panel ⭐

* [ ] 18 cards rendered (9 originals + 9 duplicates for seamless loop)
* [ ] `requestAnimationFrame` auto-scroll upward at `0.5px/frame`
* [ ] Seamless loop — no visible jump at reset point
* [ ] Hover: scroll pauses immediately
* [ ] Hover: card background transitions to colorway hex (`250ms ease`)
* [ ] Hover: text/button color switches to `fg` value
* [ ] Hover: "SHOP" button becomes visible (`opacity: 0` → `opacity: 1`)
* [ ] Mouse-leave: scroll resumes, colors revert
* [ ] `prefers-reduced-motion`: auto-scroll disabled, static list shown
* [ ] Mobile: replaced with horizontal Swiper carousel

### Homepage — Other Sections

* [ ] Hero (100vh image)
* [ ] Text + inline popup section (2 popups)
* [ ] Review carousel (Swiper, 3+ cards)
* [ ] Value props bordered grid
* [ ] Brand story text + CTA
* [ ] Footer

### Product Page

* [ ] Image gallery + thumbnail row
* [ ] 9-swatch color selector (links to colorway URLs)
* [ ] Add to Cart + sticky mobile ATC
* [ ] Features list
* [ ] FAQ accordion
* [ ] Trust signals row

### Apps & Pixels

* [ ] Judge.me or Junip
* [ ] Klaviyo
* [ ] Meta Pixel
* [ ] TikTok Pixel
* [ ] GA4

### Performance

* [ ] All images WebP + compressed
* [ ] Lazy loading on all non-hero images
* [ ] `width` + `height` on all `<img>` tags
* [ ] Auto-scroll uses `transform` (not `top`/`margin`)
* [ ] LCP < 2.5s verified on mobile (Lighthouse)

---

*End of PRD — Retrocamco v1.1*
