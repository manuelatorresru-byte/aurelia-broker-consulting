# Mobile Homepage Wireframe & Structural Description
**Project:** Aurelia Broker Consulting — Quantitative Financial & Real Estate Advisory  
**Viewport:** Typical Smartphone (375px x 812px, Bootstrap 5 `xs`/`sm` breakpoint)

## Visual Mobile Wireframe (index.html)

```text
+---------------------------------------+
| [LOGO] AURELIA BROKER      [☰ MENU]   |  <-- 1. Fixed-Top Dark Navbar (Collapsed Hamburger)
+---------------------------------------+
|                                       |
|      HERO CAROUSEL (Slide 1 of 3)     |  <-- 2. Full-Width Carousel w/ Text Overlay & CTA
|  "A Financial Plan Engineered With    |
|   Mathematical Precision"             |
|  [ Request Audit ]  [ How We Work ]   |
|             <   o • o   >             |
+---------------------------------------+
|  +---------------+  +---------------+ |
|  |     55+       |  |    +84 NPS    | |  <-- 3. 2x2 Key Metrics Grid (col-6 on mobile)
|  |  Instruments  |  |  Satisfaction | |
|  +---------------+  +---------------+ |
|  +---------------+  +---------------+ |
|  |   4 Pillars   |  |    30 Yrs     | |
|  |  Math Models  |  |    Horizon    | |
|  +---------------+  +---------------+ |
+---------------------------------------+
|     FOUR PILLARS QUANT LAB (TABS)     |  <-- 4. Interactive Navs & Tabs (Stacked on mobile)
|  [1. Mortgage] [2. Compound]          |
|  [3. Annuity ] [4. Real Estate NPV]   |
|  +---------------------------------+  |
|  | Formula: PMT = P * [r(1+r)^n]/..|  |
|  | [====o-------] Loan Slider      |  |
|  | Result: $1,389.58 / mo          |  |
|  +---------------------------------+  |
+---------------------------------------+
|       CLIENT STORIES (1-COL STACK)    |  <-- 5. Responsive Cards (row-cols-1 on mobile)
|  +---------------------------------+  |
|  | [Photo]                         |  |
|  | Novak Family Mortgage Strategy  |  |
|  | [ Read Math Breakdown ]         |  |
|  +---------------------------------+  |
+---------------------------------------+
|  FOOTER: Contact, Links & Copyright   |  <-- 6. Stacked Dark Footer + Modal Trigger
+---------------------------------------+
```

## Brief Description of Structural Elements
1. **Top Navigation Bar (`navbar-dark fixed-top`):** Displays the custom SVG brand emblem and styled `Oswald` wordmark (`AURELIA BROKER`) on the left, collapsing the 6 page links and "Book Audit" button into a mobile hamburger drawer (`navbar-toggler`).
2. **Hero Carousel (`carousel slide`):** Positioned directly beneath the header, rotating 3 financial and architectural visuals with high-contrast overlay captions and action buttons (including a trigger for the Fiduciary Standards **Modal**).
3. **Key Metrics Strip (`row g-4` with `col-6`):** Adapts from 4 columns on desktop to a clean 2x2 grid on smartphones, highlighting core brokerage KPIs (`55+ Instruments`, `+84 NPS`, `4 Pillars`, `30 Yrs Horizon`).
4. **Interactive Financial Math Lab (`nav-tabs` + `tab-content`):** Four clickable tabs (*Mortgage Amortization*, *Compound Wealth*, *Retirement Annuity*, *Real Estate NPV*) revealing actuarial equations and live JavaScript range-slider calculators.
5. **Client Stories Grid (`row-cols-1` on mobile, `row-cols-lg-4` on desktop):** Vertical card stack showcasing real client case studies linking to `articles.html` and `detail.html`.
6. **Footer & Modals:** Stacked company info, quick navigation links, and modal overlays for detailed financial breakdowns.

---

## Tablet Homepage Wireframe & Structural Description
**Viewport:** Typical Tablet Portrait (`768px x 1024px`, Bootstrap 5 `md` breakpoint)

```text
+-------------------------------------------------------------------+
| [LOGO] AURELIA BROKER                                  [☰ MENU]   | <-- 1. Fixed-Top Navbar (Collapsed until 'lg')
+-------------------------------------------------------------------+
|                                                                   |
|                 HERO CAROUSEL (Slide 1 of 3 - 470px)              | <-- 2. Full-Width Carousel w/ Caption & 2 Buttons
|   "A Financial Plan Engineered With Mathematical Precision"       |
|   [ Request Financial Audit ]   [ How We Work (Modal) ]           |
|                        <     o  •  o     >                        |
+-------------------------------------------------------------------+
|  +-----------------------------+ +-----------------------------+  |
|  |            55+              | |          +84 NPS            |  | <-- 3. 2x2 Key Metrics Strip (col-6 on md)
|  | Audited Financial Products  | | Client Satisfaction Score   |  |
|  +-----------------------------+ +-----------------------------+  |
|  +-----------------------------+ +-----------------------------+  |
|  |          4 Pillars          | |           30 Yrs            |  |
|  | Quantitative Math Models    | | Long-Term Wealth Horizon    |  |
|  +-----------------------------+ +-----------------------------+  |
+-------------------------------------------------------------------+
|                   FOUR PILLARS QUANT LAB (TABS)                   | <-- 4. 4-Column Horizontal Tab Bar (nav-fill)
| [1. Mortgage] | [2. Compound] | [3. Annuity] | [4. Real Estate]   |
| +-----------------------------------+ +-------------------------+ |
| | French Constant Amortization      | | Quick Mortgage Estimator| | <-- 5. 7/5 Asymmetric Split (col-md-7 / col-md-5)
| | Formula: PMT = P*[r(1+r)^n]/...   | | Loan: [====o----] $250k | |
| | [ Compare Mortgage Rates ]        | | Result: $1,389.58 / mo  | |
| +-----------------------------------+ +-------------------------+ |
+-------------------------------------------------------------------+
|                  CLIENT STORIES (2x2 GRID - row-cols-sm-2)        | <-- 6. 2-Column Card Grid on Tablet
|  +-----------------------------+ +-----------------------------+  |
|  | [Photo]                     | | [Photo]                     |  |
|  | Novak Family Mortgage Plan  | | Compound ETF Retirement     |  |
|  | [   Read Math Breakdown   ] | | [   Read Math Breakdown   ] |  |
|  +-----------------------------+ +-----------------------------+  |
|  +-----------------------------+ +-----------------------------+  |
|  | [Photo]                     | | [Photo]                     |  |
|  | Prague Apartment IRR Study  | | Fisher Real Interest Rate   |  |
|  | [   Read Math Breakdown   ] | | [   Read Math Breakdown   ] |  |
|  +-----------------------------+ +-----------------------------+  |
+-------------------------------------------------------------------+
|  FOOTER: Brand Info (col-12) | Navigation & Desk (2-Col Split)    | <-- 7. Responsive Multi-Column Dark Footer
+-------------------------------------------------------------------+
```

### Tablet Structural Highlights (`768px – 991px`)
1. **Collapsible Navigation (`navbar-expand-lg`):** Keeps the top bar uncluttered on `768px` portrait tablets by collapsing the 6 page links and CTA button into a touch-friendly drawer.
2. **Proportional Hero Carousel (`height: 470px`):** Dedicated `@media (min-width: 768px) and (max-width: 991.98px)` rules scale headline typography (`2.35rem`) and place both CTA buttons side-by-side without wrapping.
3. **2×2 Metrics Matrix (`col-6`):** Displays the 4 brokerage KPIs in two balanced rows of two cards.
4. **Side-by-Side Quant Lab (`col-md-7` + `col-md-5`):** All 4 tabs fit horizontally in a single bar (`nav-fill`), while the active tab splits into a 7-column formula explanation on the left and a 5-column interactive slider card on the right.
5. **2×2 Case Study Grid (`row-cols-sm-2`):** Transitions from a single mobile column to two side-by-side cards per row before expanding to 4 columns on desktop (`row-cols-lg-4`).
