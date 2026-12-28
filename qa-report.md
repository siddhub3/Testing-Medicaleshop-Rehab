# QA & UX Audit Report — https://www.medicaleshop.rehab/

- **Date:** 2026-12-24
- **Target Site:** `https://www.medicaleshop.rehab/`
- **Audit Scope:** Phases 0–8 (Read-only QA audit; no real orders, no real payment details, no form submissions without user approval)
- **Viewports:** Desktop (`1440x900`), Tablet (`768x1024`), Mobile (`390x844`)
- **Personas:**
  1. Parent/caregiver on a phone, unsure of product names
  2. Therapist seeking specs, sizes, and fast quote
  3. School/clinic bulk buyer needing quotes, terms, contacts
  4. Older/low-vision user relying on zoom and keyboard
  5. Returning customer checking account, cart, quote history

---

## Test Plan

| Phase | Scope | Status |
|---|---|---|
| **Phase 0: Map** | Inventory pages, menus, mega menus, mobile drawers/bars, categories, brands, forms, footer links, `robots.txt`/`sitemap.xml`, initial viewport check | Done |
| **Phase 1: Homepage & Navigation** | Test every header, mega menu, mobile bottom bar, footer link, banners, carousels, arrows, category tiles, logo link, back button, breadcrumbs, 404 page, truncated labels across desktop/tablet/mobile | In Progress |
| **Phase 2: Search** | Exact name, brand, SKU, partial, misspelling, plural, everyday terms (`"shower chair"`, `"walker for child"`), empty search, nonsense, special characters, suggestions, relevance, no-results page | Pending |
| **Phase 3: Category & Listing Pages** | Every top category + ≥3 subcategories each; filters, sorting, combined filters, reset, pagination, counts, misplacements, duplicates, missing images/prices | Pending |
| **Phase 4: Product Pages** | ≥20 products across categories/brands; gallery/zoom, title, price, variants/SKU updates, stock, specs, weight capacity, dimensions, manuals, warranty, shipping, returns, add to cart/quote, related products | Pending |
| **Phase 5: Cart, Quote & Checkout** | Add/update/remove, 0 & huge quantities, persistence after refresh, Add to Cart vs Request Quote clarity, shipping/tax/coupon, guest checkout validation (stop before payment/order confirmation) | Pending |
| **Phase 6: Account & Forms** | Login/wrong password/forgot password, signup, B2B signup, Contact & Quote form validation *(requires user-provided test email & approval before submitting)* | Pending |
| **Phase 7: Trust & Content** | About, Our Promise, Policies, Terms, Privacy, Services, FAQs, Contact; placeholder copy, wrong company names, fake/conflicting phone numbers, spelling, dates, medical claims | Pending |
| **Phase 8: Technical, Accessibility, SEO** | Console errors, network failures, layout shift, horizontal scroll, overlaps, keyboard-only navigation, focus visibility, contrast, alt text, labels, 200% zoom, titles, meta descriptions, H1s, URLs | Pending |

---

## Phase 0: Site Map Summary

### Top-Level Health
- **Homepage URL:** `https://www.medicaleshop.rehab/` (`HTTP 200 OK`)
- **Title:** `Medicaleshop : Homecare equipment and medical supplies Store`
- **Robots & Sitemaps:** `/robots.txt` (`200`), `/sitemap.xml` (`200`) indexing 4 child sitemaps: `/sitemaps/pages`, `/sitemaps/categories/0`, `/sitemaps/products/0`, `/sitemaps/brands/0`
- **Brands Directory:** `/brands` lists `142 brands` (`24` per page, A–Z filter A–W & Z, search, Grid/List toggle)
- **Aborted Network Requests Observed:** Analytics/tracker requests (`google-analytics.com`, `google.com/rmkt/collect`, `google.com/ccm/collect`, `ad.doubleclick.net`, `knownagents.com/tracker.js`) reported `net::ERR_ABORTED`; 5 `/_next/image` banner/thumbnail requests aborted during viewport resize.

### Header & Utility Controls (Desktop `1440px`)
- Announcement bar: `"MedicalEshop: Your Trusted Healthcare Partner | Since 2006"` -> `/`
- Logo: `Company Logo` -> `/`
- Search input: `Search for products...`
- Utility links: `Hello, Guest · Sign In` (`/login`), `Your · Quotes` (`/cart?type=quote`), `Need Help? · Contact` (`/contact-us`), `Open cart` (slide-out drawer)

### Main Navigation & Submenus (46 subcategory links; 2 levels)
1. **Pediatric Rehab** (`/category/pediatric-and-special-needs`) — 10 subcategories
2. **Wheelchairs & Mobi...** *(truncated)* (`/category/wheelchairs-and-mobility`) — 8 subcategories *(incl. raw UUID URL `/category/f0741c14-0798-4650-90cc-ab44629ee2d3`)*
3. **Treatment Tables** (`/category/treatment-tables-and-therapy`) — 9 subcategories
4. **Patient Lifts** (`/category/patient-lifts-and-transfers`) — 6 subcategories
5. **Bath & Toilet** (`/category/bath-and-toilet-safety`) — 10 subcategories
6. **Medical Equipment** (`/category/medical-equipment-and-daily-living`) — 3 subcategories
7. **Shop By Brands** (`/brands`) — no submenu

### `"All"` Menu Drawer
- 17 top-level categories, 9 expandable (41 subcategory links), plus `Welcome!` / `Sign in to continue` (`/login`).

### Homepage Sections
1. Hero Carousel (4 slides; Slide 1 `"2027 medicaleshop"` has `"SHOP NOW"` baked into image without link)
2. Shop Popular Categories (12 tiles)
3. Limited-Time Offers `"Celebrate with Savings"` / `"This Month's Featured Deals"` (6 product cards; `Explore All Deals` -> `/wheelchairs-and-mobility`)
4. Deals on Rehab & Mobility Essentials (7 promo tiles; 2 duplicated destination URLs/alt texts on Col 4)
5. Shop by Brands (11 brand cards + `View All Brands` -> `/brands`)
6. Trending Products (8 product cards)
7. Why Choose MedicalEshop (`See Payment Plans` -> `/payment-plan`)
8. Empower Your Business with MedicalEshop (4 cards)
9. Newsletter Subscription Bar
10. Floating widgets: bottom-left `accessible mate` menu (`accessibility menu`), bottom-right `Support Chat` + proactive orange popup

### Forms Discovered (None Submitted)
- Header Search (`/`), Promotional Newsletter Modal (`/`), Login (`/login`), Personal Signup (`/login?step=signup`), B2B Account 3-step Signup (`/login?step=b2b-signup`), Contact Us (`/contact-us`), Request Quotes (`/quotes` -> redirects to `/login?redirect=%2Fquotes`), Your Quotes (`/cart?type=quote`).

### Footer Mapping
- **Desktop (`1440px`):** `Home`, `About Us`, `Our Promise`, `Request Quotes`, `Categories`, `Brands`, `Contact Us` (wraps to line 2), `(866) 563-6812` (`tel:8665636812`), `"Copyright © 2026 Medicaleshop Inc. All Rights Reserved"`, `Our Policies`, `Terms & Conditions`, `Privacy & Security`, `Services`, `FAQs`. Plus 16 hidden empty `<a>` elements (`href=""`). No email or physical address.
- **Tablet (`768px`):** Displays `"Copyright © 2026 Lumina Inc. All Rights Reserved"` and plain-text `"(123) 456-7890"` (while header shows `(866) 563-6812`).
- **Mobile (`390px`):** Company/policy/copyright footer absent; only fixed bottom bar (`Home`, `Menu`, `Category`, `Account`, `Cart`) + 25 hidden empty `<a>` elements.

### External Links Noted (Not Visited)
- `https://mickidum.github.io/acc_toolbar/` (inside `accessible mate` menu)
- `tel:8665636812`

---

## Findings Log

### Phase 0 Initial Findings

| ID | Severity | Page URL | Device | Persona | Summary |
|---|---|---|---|---|---|
| P0-001 | **High** | `https://www.medicaleshop.rehab/` | Tablet 768px | All (esp. Buyer/Caregiver) | Footer displays placeholder `"Copyright © 2026 Lumina Inc. All Rights Reserved"` and fake phone `"(123) 456-7890"` (conflicting with header `(866) 563-6812`). |
| P0-002 | **High** | `https://www.medicaleshop.rehab/` | Mobile 390px | Parent/Caregiver | Entire company/policy/copyright footer is absent on mobile; only bottom nav bar renders, hiding About, Policies, Terms, Privacy, Contact, FAQs. |
| P0-003 | **High** | `https://www.medicaleshop.rehab/` | Desktop 1440px | All | Open Shopping Cart drawer renders mostly off-screen to the right and does not close with `Escape`. |
| P0-004 | **High** | `https://www.medicaleshop.rehab/` | Tablet 768px | All | Header drops `Your Quotes`, clips `Contact` behind header bar, and drops 4 nav categories (`Patient Lifts`, `Bath & Toilet`, `Medical Equipment`, `Shop By Brands`). |
| P0-005 | **High** | `https://www.medicaleshop.rehab/` | Mobile 390px | Low-Vision / Caregiver | Floating `accessibility menu` button overlaps the `Home` icon/label in the fixed mobile bottom nav bar. |
| P0-006 | **Medium** | `https://www.medicaleshop.rehab/` | Tablet 768px | All | Proactive orange Support Chat popup covers the Newsletter `Subscribe` button; floating chat button overlaps `"(123) 456-7890"` in footer. |
| P0-007 | **Medium** | `https://www.medicaleshop.rehab/` | Desktop 1440px | Therapist / SEO | Hero Slide 1 (`"2027 medicaleshop"`) has `"SHOP NOW"` text baked into the image without an `<a>` link. |
| P0-008 | **Medium** | `https://www.medicaleshop.rehab/` | Desktop 1440px | All / SEO | Deals grid Col 4 duplicates Col 3's destination URLs and `alt` text (`Rifton` -> `/medical-equipment-and-daily-living`, `Convaid` -> `/beds-and-pressure-relief`), mismatched with visual brand offers. |
| P0-009 | **Medium** | `https://www.medicaleshop.rehab/` & `/login` | Desktop / Mobile | SEO / All | Raw UUID slugs used in category nav links on `/login`, submenu item `Wheelchair Accessible Products` (`/category/f0741c14-0798-4650-90cc-ab44629ee2d3`), and 5 of 6 Mobile `TRENDING CATEGORIES` links. |
| P0-010 | **Medium** | `https://www.medicaleshop.rehab/brands` | Desktop 1440px | Therapist / Buyer | `"Comfort Company"` brand card description leaks raw CSS text (`a { color: inherit; ... }`). |
| P0-011 | **Medium** | `https://www.medicaleshop.rehab/` | Desktop 1440px | All | `Wheelchairs & Mobi...` nav item truncated; `Flexible Payment Options` card truncates to `"...or send us a..."`; footer `"Contact Us"` wraps to second line; `Smirthwaite Mobi Changer` discount wraps. |
| P0-012 | **Medium** | `https://www.medicaleshop.rehab/` | Desktop 1440px | Low-Vision | Timed promotional Subscribe modal footer uses low-contrast dark text on dark teal background. |
| P0-013 | **Low** | `https://www.medicaleshop.rehab/` | Desktop / Mobile | Low-Vision / SEO | `<footer>` contains 16 (desktop) / 25 (mobile) hidden empty `<a>` elements with `href=""` and no text. |
| P0-014 | **Low** | `https://www.medicaleshop.rehab/` | Mobile 390px | All | Blurred orange rectangle visual artifact behind Newsletter section; `"EasyStand"` logo tagline clipped as `"standing made e"`. |
| P0-015 | **Low** | `https://www.medicaleshop.rehab/` | All | Returning Customer | Header `"Your Quotes"` links to `/cart?type=quote` without login, while footer `"Request Quotes"` links to `/quotes` which redirects to `/login?redirect=%2Fquotes`. |

---

### Detailed Issue Records (Phase 0)

- **P0-001** — URL: `https://www.medicaleshop.rehab/` | Device: Tablet `768x1024` | Persona: All (esp. Buyer/Caregiver) | Steps: Open homepage at `768x1024` and scroll to footer. | Expected: Real company copyright (`Medicaleshop Inc.`) and clickable real phone `(866) 563-6812`. | Actual: `"Copyright © 2026 Lumina Inc. All Rights Reserved"` and plain-text `"(123) 456-7890"`. | Screenshot: Not host-verified directly in this turn (subagent captured `step_51_shot_2_tablet_bottom_clean.png`; will re-verify in Phase 7). | Severity: **High** | Fix: Remove placeholder template footer component for the tablet breakpoint and share the single source-of-truth company footer config across all viewports.
- **P0-002** — URL: `https://www.medicaleshop.rehab/` | Device: Mobile `390x844` | Persona: Parent/Caregiver | Steps: Open homepage at `390x844` and scroll to bottom. | Expected: Accessible company info, phone, Contact, Policies, Terms, Privacy, FAQs, copyright. | Actual: Only fixed bottom nav bar (`Home`, `Menu`, `Category`, `Account`, `Cart`) is rendered inside `<footer>`. | Screenshot: Re-verify in Phase 1/7. | Severity: **High** | Fix: Render a collapsible/compact mobile footer above the fixed bottom navigation bar.
- **P0-003** — URL: `https://www.medicaleshop.rehab/` | Device: Desktop `1440x900` | Persona: All | Steps: Click `Open cart` in header; press `Escape`. | Expected: Cart drawer slides fully into view inside viewport and closes on `Escape`. | Actual: Drawer rendered mostly off-screen to the right and `Escape` did not close it. | Screenshot: Re-verify in Phase 1/5. | Severity: **High** | Fix: Anchor drawer properly with `right: 0; position: fixed;` and bind `Escape` key handler + focus trap.
- **P0-004** — URL: `https://www.medicaleshop.rehab/` | Device: Tablet `768x1024` | Persona: All | Steps: Open homepage at `768x1024` and inspect header & nav bar. | Expected: All utility links and top categories accessible (or moved cleanly into hamburger menu). | Actual: `Your Quotes` disappears, `Contact` is clipped behind header, and 4 of 7 top nav links are omitted without overflow menu. | Screenshot: Re-verify in Phase 1. | Severity: **High** | Fix: Switch to tablet drawer navigation below `1024px` or implement responsive overflow menu.
- **P0-005** — URL: `https://www.medicaleshop.rehab/` | Device: Mobile `390x844` | Persona: Low-Vision / Caregiver | Steps: Open homepage at `390x844` and inspect bottom-left corner. | Expected: Floating accessibility widget does not obscure bottom navigation tabs. | Actual: Blue `accessibility menu` button overlaps the `Home` icon/label in bottom bar. | Screenshot: Re-verify in Phase 8. | Severity: **High** | Fix: Offset floating button `bottom: 84px` on viewports with fixed bottom nav bar.
- **P0-006** — URL: `https://www.medicaleshop.rehab/` | Device: Tablet `768x1024` | Persona: All | Steps: Scroll to bottom on tablet viewport. | Expected: Floating chat popup does not obscure interactive controls or phone text. | Actual: Proactive Support Chat orange popup covers Newsletter `Subscribe` button; chat button overlaps `"(123) 456-7890"`. | Screenshot: Re-verify in Phase 1. | Severity: **Medium** | Fix: Suppress auto-popup on tablet/mobile or reposition above/away from interactive CTAs and add bottom padding.
- **P0-007** — URL: `https://www.medicaleshop.rehab/` | Device: Desktop `1440x900` | Persona: Therapist / Parent | Steps: Click Slide 1 `"SHOP NOW"` in hero carousel. | Expected: Navigates to New Year sale/featured collection. | Actual: Image is not wrapped in a link; `"SHOP NOW"` is unclickable baked-in image text. | Screenshot: Re-verify in Phase 1. | Severity: **Medium** | Fix: Wrap Slide 1 in a valid `<a>` link and render headline/CTA as live accessible HTML text.
- **P0-008** — URL: `https://www.medicaleshop.rehab/` | Device: Desktop `1440x900` | Persona: All / SEO | Steps: Inspect the 7 tiles in `"Deals on Rehab & Mobility Essentials"`. | Expected: Each brand/offer tile links to its matching brand/collection page with accurate `alt` text. | Actual: Col 4 tiles (`Rifton Flat 15% OFF`, `Convaid Flat 15% OFF`) duplicate Col 3's URLs and `alt` text (`/medical-equipment-and-daily-living`, `/beds-and-pressure-relief`). | Screenshot: Re-verify in Phase 1. | Severity: **Medium** | Fix: Map each promotional tile to its correct brand/category URL and unique descriptive `alt` text.
- **P0-009** — URL: `https://www.medicaleshop.rehab/`, `/login` | Device: Desktop / Mobile | Persona: SEO / All | Steps: Inspect `href` of nav links on `/login`, `Wheelchair Accessible Products` submenu item, and mobile `TRENDING CATEGORIES`. | Expected: Consistent SEO-friendly category slugs across all menus and pages. | Actual: Raw UUID URLs used instead of friendly slugs; `/login` nav also loses submenu dropdown buttons. | Screenshot: N/A (DOM inspection). | Severity: **Medium** | Fix: Consistently resolve slugs from the same menu data source across SSR/CSR pages and mobile menus.
- **P0-010** — URL: `https://www.medicaleshop.rehab/brands` | Device: Desktop `1440x900` | Persona: Therapist / Buyer | Steps: Navigate to `/brands` and locate `"Comfort Company"`. | Expected: Clean brand description text. | Actual: Card displays raw CSS code (`a { color: inherit; text-decoration: none; ... }`). | Screenshot: Re-verify in Phase 3/7. | Severity: **Medium** | Fix: Strip `<style>` tags and CSS when sanitizing/rendering brand descriptions.
- **P0-011** — URL: `https://www.medicaleshop.rehab/` | Device: Desktop `1440x900` | Persona: All | Steps: Inspect main nav, Empower Your Business cards, footer, and Trending Products cards at `1440x900`. | Expected: Full readable labels without awkward truncation/wrapping. | Actual: `Wheelchairs & Mobi...` truncated; `Flexible Payment Options` truncated to `"...or send us a..."`; footer `Contact Us` wraps; `(50% off)` wraps. | Screenshot: Re-verify in Phase 1. | Severity: **Medium** | Fix: Shorten or tighten horizontal padding/font-size slightly so nav/footer fit single rows cleanly at `1100–1440px`, and remove artificial line-clamping on short card copy.
- **P0-012** — URL: `https://www.medicaleshop.rehab/` | Device: Desktop `1440x900` | Persona: Low-Vision | Steps: Wait for `"Subscribe for Special Deals & Updates"` modal; inspect footer links. | Expected: WCAG AA contrast (≥4.5:1) for all text/links. | Actual: Dark text placed over dark teal background in modal footer. | Screenshot: Re-verify in Phase 8. | Severity: **Medium** | Fix: Use white/light-tinted link text in the dark teal modal footer.
- **P0-013** — URL: `https://www.medicaleshop.rehab/` | Device: Desktop / Mobile | Persona: Low-Vision / SEO | Steps: Query hidden `<a>` tags in `<footer>`. | Expected: No empty `href=""` anchor elements. | Actual: 16 (desktop) / 25 (mobile) hidden empty `<a>` elements with `href=""`. | Screenshot: N/A (DOM inspection). | Severity: **Low** | Fix: Remove empty placeholder anchor tags from footer template.
- **P0-014** — URL: `https://www.medicaleshop.rehab/` | Device: Mobile `390x844` | Persona: All | Steps: Scroll to Brand carousel and Newsletter on mobile. | Expected: Clean unclipped brand logos and solid newsletter background. | Actual: Blurred orange rectangle artifact behind Newsletter; `"EasyStand"` logo tagline clipped (`"standing made e"`). | Screenshot: Re-verify in Phase 1. | Severity: **Low** | Fix: Fix logo `object-fit: contain` / container aspect ratio and remove decorative blur overflow.
- **P0-015** — URL: `https://www.medicaleshop.rehab/` | Device: Desktop `1440x900` | Persona: Returning Customer / Therapist | Steps: Compare header `Your Quotes` vs footer `Request Quotes`. | Expected: Clear distinction or consistent auth/destination behavior. | Actual: Header `Your Quotes` opens `/cart?type=quote` without login, while footer `Request Quotes` goes to `/quotes` which redirects to `/login?redirect=%2Fquotes`. | Screenshot: N/A (navigation inspection). | Severity: **Low** | Fix: Clarify label wording (e.g., `"Quote Cart"` vs `"Saved Quotes"`) and make quote-list behavior consistent.

---

## Phase 1: Homepage & Navigation Findings

> **Correction to P0-003:** On re-test (`1280x800` settled), the Shopping Cart drawer anchored cleanly (`x: 832, width: 448`) and closed on `Escape`. The earlier off-screen coordinates were recorded mid-slide-in transition (`x: 1280` sliding in). Will re-verify settled behavior specifically at `1440px` in Phase 5.

| ID | Severity | Page URL | Device | Persona | Summary |
|---|---|---|---|---|---|
| P1-001 | **Critical** | `https://www.medicaleshop.rehab/` (Deals grid + Explore All Deals) | All | All | All 7 promo tiles + `"Explore All Deals"` omit `/category/` prefix and return **HTTP 404** (`/wheelchairs-and-mobility`, `/treatment-tables-and-therapy`, `/bath-and-toilet-safety`, `/medical-equipment-and-daily-living`, `/beds-and-pressure-relief`). |
| P1-002 | **Critical** | `https://www.medicaleshop.rehab/` (Footer) | Desktop / Tablet | All (esp. Buyer/Caregiver) | **7 of 12 footer links return HTTP 404:** `/about-us`, `/our-promise`, `/our-policies`, `/terms-conditions`, `/privacy-and-security`, `/product-services`, `/faq`. |
| P1-003 | **High** | `https://www.medicaleshop.rehab/` (Mobile Drawer) | Mobile 390px | All | `/b2b` (`B2B Purchase`) returns **HTTP 404**, and **all 5 UUID `TRENDING CATEGORIES` links return HTTP 404 (`Category Not Found`)** (`/category/bed7a00b-...`, `/category/e97246a9-...`, `/category/4a305eb3-...`, `/category/b2d5aa1f-...`, `/category/892596e6-...`). |
| P1-004 | **High** | `https://www.medicaleshop.rehab/` (`See Payment Plans`) | All | Parent / Caregiver | `"See Payment Plans"` CTA links to `/payment-plan`, which returns **HTTP 404**. |
| P1-005 | **High** | `https://www.medicaleshop.rehab/` | Tablet 768px | All | Re-verified: Tablet footer displays `"Copyright © 2026 Lumina Inc. All Rights Reserved"` & plain-text `"(123) 456-7890"` overlapped by chat icon; Tablet header (`120px`) overlaps top of Hero banner and drops 4 nav categories. |
| P1-006 | **High** | `https://www.medicaleshop.rehab/cart` | Mobile 390px | Parent / Caregiver | Mobile bottom navigation bar (`Home`, `Menu`, `Category`, `Account`, `Cart`) disappears entirely on `/cart` (`<footer role="contentinfo">` is empty). |
| P1-007 | **High** | `https://www.medicaleshop.rehab/` | Desktop / A11y | Low-Vision / All | Main nav literally renders `<span>Wheelchairs &amp; Mobi...</span>` in the DOM (not CSS ellipsis); `listitem` accessibility name leaks `"lity"`. |
| P1-008 | **Medium** | `https://www.medicaleshop.rehab/cart?type=quote` | Desktop 1440px | Therapist / Buyer | Slow load & hydration: `8986 ms` total load time (empty `body` after `domcontentloaded` at `1826 ms`). |
| P1-009 | **Medium** | `https://www.medicaleshop.rehab/` | Mobile 390px | Low-Vision / Caregiver | Exact bounding-box overlap confirmed: `accessibility menu` (`x:8..60, y:738..790`) overlaps bottom bar `Home` (`x:33.69..66.69, y:776.42..821.56`) by `357.27 sq px` (`26.31px × 13.58px`). Floating chat icon also overlaps top edge above `Cart`. |
| P1-010 | **Medium** | `https://www.medicaleshop.rehab/` & `/brands` | Desktop 1440px | All | Missing brand logos: `Merritt Car Seat` renders no `<img>` on homepage carousel; `Attainment Company` renders blank box on `/brands`. |
| P1-011 | **Medium** | `https://www.medicaleshop.rehab/category/pediatric-wheelchairs` | Desktop 1440px | All | Browser Back button from product page resets scroll position to top instead of restoring previous scroll position. |
| P1-012 | **Low** | `https://www.medicaleshop.rehab/this-page-does-not-exist-qa-test-404` | Desktop 1440px | All | 404 page (`HTTP 404`, `"Oops! The page you're looking for..."`) has only `Go Back Home` inside `<main>` (no inline search bar or popular categories; header search works). |
| P1-013 | **Low** | `https://www.medicaleshop.rehab/` | Mobile 390px | Parent / Caregiver | Mobile drawer `Medical Supplies` links to generic `/category` (`Browse All Categories`) instead of a medical supplies subcategory. |
| P1-014 | **Low** | `https://www.medicaleshop.rehab/` | Desktop 1440px | All | Repeated `net::ERR_ABORTED` requests on navigation for `knownagents.com/tracker.js`, `google-analytics.com`, `google.com/ccm/collect`, `google.com/rmkt/collect`, `doubleclick.net`, and `?_rsc=` prefetches. |

### Verified Working in Phase 1
- Logo link & top announcement bar navigate cleanly to `/` from interior pages.
- Hero Slides 2, 3, 4 link to valid `HTTP 200` category pages (only Slide 1 is non-clickable).
- Carousel Previous/Next arrows work across Hero, Shop Popular Categories, Featured Deals, Shop by Brands, and Trending Products.
- Working footer links (`HTTP 200`): `/`, `/category`, `/brands`, `/contact-us`, `/quotes` (redirects to `/login?redirect=%2Fquotes`).
- Mobile account drawer links (`/profile`, `/wishlist`, `/orders`, `/quotes`, `/cases`, `/loyalty-rewards`, `/autoreorder`) return `HTTP 200` redirecting to `/login?redirect=<path>`.
- Breadcrumbs on `/category/pediatric-wheelchairs` and `/drive-medical-kanga-ts-pediatric-tilt-wheelchair.html` navigate cleanly.
- Header search works from the 404 page (navigates to `/s?q=wheelchair`).

---

## Phase 2: Search Testing Findings

| ID | Severity | Page URL | Device | Persona | Summary |
|---|---|---|---|---|---|
| P2-001 | **Critical** | `https://www.medicaleshop.rehab/s?q=shower%20chair` | Mobile 390px | Parent / Caregiver | Pressing `Enter` in Mobile Search Dialog navigates underneath to `/s?q=...`, but leaves full-screen white `dialog "Search"` stuck open over the viewport completely hiding results. |
| P2-002 | **High** | `https://www.medicaleshop.rehab/` (Mobile Search Dialog) | Mobile 390px | Parent / Caregiver / Low-Vision | `Cancel search` back-arrow SVG renders `stroke="rgb(255,255,255)"` on `#FFFFFF` white background (100% invisible); per-item `Recent` remove icons are similarly invisible. |
| P2-003 | **High** | `https://www.medicaleshop.rehab/s?q=kids%20toilet%20seat` (and `walker for child`, `bath chairs`, `wheelchairs`) | Desktop / Mobile | Parent / Caregiver | Poor search relevance: `kids toilet seat` returns 5 results with **zero toilet seats**; `walker for child` ranks adult EVA walkers #1–#3 ahead of pediatric walkers; `bath chairs` (plural) ranks 5 Rifton accessories above actual bath chairs; `wheelchairs` (plural) ranks accessories above wheelchairs; `rifton` ranks 4 HTS pads in top 5. |
| P2-004 | **Medium** | `https://www.medicaleshop.rehab/s?q=rifton` (all `/s` pages) | Desktop / Mobile | Therapist / Buyer | **No Sort dropdown** exists on search results (cannot sort by price, bestseller, or newest). |
| P2-005 | **Medium** | `https://www.medicaleshop.rehab/s?q=bath%20chair` | Desktop 1440px | Buyer / Caregiver | Discontinued items (`Convaid Safari Tilt Stroller`, several Kaye walkers) still display `"Earn X pts"`; multiple products display identical strikethrough and sale prices (`$755.00 / $755.00`, `$9,663.31 / $9,663.31`, `$1,400.00 / $1,400.00`). |
| P2-006 | **Medium** | `https://www.medicaleshop.rehab/` (Autocomplete) | Desktop 1440px | All / Low-Vision | Rapid typing triggers async race condition (`View all >` link updates to `/s?q=rifton` before the 5 product items update); `ArrowDown` leaves focus in `<input>` instead of navigating dropdown; no prices shown in dropdown. |
| P2-007 | **Medium** | `https://www.medicaleshop.rehab/` (Mobile Search Dialog) | Mobile 390px | Parent / Caregiver | Missing clear-input (`X`) button on mobile search dialog (present on desktop, absent on mobile). |
| P2-008 | **Medium** | `https://www.medicaleshop.rehab/s?q=rifton` | Desktop 1440px | All | Pressing `Escape` on `Select Page Size` dropdown leaves invisible `div.fixed.inset-0` backdrop blocking `List View` button; toggling `List View` left card bounding box unchanged (`772.75x307.5`). |
| P2-009 | **Low** | `https://www.medicaleshop.rehab/s?q=xyzqwerty123456789` | Desktop 1440px | Parent / Caregiver | No-results page shows empty filter box with unnecessary `Clear All Filters` button; `Clear Search` and `Browse All` both link to `/` (not `/s`); no suggested categories/popular products or inline Contact CTA inside no-results block. |
| P2-010 | **Low** | `https://www.medicaleshop.rehab/s?q=AMSX1072` & `wheechair` | Desktop 1440px | All | Grammar bug: `"Showing 1 results"`. Typo-corrected queries show no `"Showing results for..."` / `"Did you mean..."` UI banner. |
| P2-011 | **Low** | `https://www.medicaleshop.rehab/s?q=%26` | Desktop 1440px | Buyer | Pagination caps at `Page 100` instead of `180` pages (`2,151` results at `12` per page). |
| P2-012 | **Low** | `https://www.medicaleshop.rehab/s?q=rifton` | Desktop 1440px | Tech | Console error logged: `WebSocket is already in CLOSING or CLOSED state.` (`_next/static/chunks/0bx_0lppf9hbn.js:1`). |

### Verified Working in Phase 2
- Exact product names (`Leckey PAL Classroom Seat` -> 18 results, #1 relevant; `Armedica AM-SX1072` -> 120 results, #1 relevant).
- SKUs without hyphens return exact match #1 (`AMSX1072`, `LC1351600`, `SSCROCODILE-GT`, `SSCROCODILEGT` -> 1 result each).
- Misspelling tolerance works (`wheechair`, `stroler`, `commodee`, `shwer chair` all return relevant results).
- Special chars & XSS (`&`, `'"<script>alert(1)</script>`, `100%`, `child's`, `A/B`, `wheelchair+seat`) all return `HTTP 200` with proper escaping and zero XSS execution.
- Empty/whitespace search stays on current page safely; direct `/s` or `/s?q=` renders clean prompt.
- Mobile `shower chair` results have clean 2-column layout with zero horizontal overflow (`380px` inside `390px`).

---

## Phase 3: Category, Subcategory & Brand Listing Findings

*Tested: `/category` directory (+ 3 extra top categories), `/brands` + 2 brand pages, all 6 main-nav top categories + 19 subcategories (Desktop `1440px`), deep filter/pagination/view tests on 3 categories, Mobile `390px` spot-check on 2 categories.*

| ID | Severity | Page URL | Device | Persona | Summary |
|---|---|---|---|---|---|
| P3-001 | **High** | `https://www.medicaleshop.rehab/category/adaptive-strollers-and-pushchairs` | Desktop 1440px | Therapist / Parent | Combined 0-result filter (`Ormesa` + `Adjustable Tilt`) leaks raw Brand UUID in heading: `No products found for “ befe3635-5592-4be8-baa3-42a3f04afe29 ”`; `"Clear Search"` links to `/` instead of clearing filters. |
| P3-002 | **High** | All `/category/*` & `/brands/*` pages | Desktop / Mobile | Therapist / Buyer | **No Sort dropdown** and **no Price Range filter** exist on any category or brand listing page; `Select Page Size` dropdown contains only **1 option (`12 per page`)**. |
| P3-003 | **Medium** | `/brands/rifton`, `/category/power-wheelchairs`, `/category/power-patient-lifts`, `/category/adaptive-strollers-and-pushchairs` | Desktop 1440px | Buyer / Caregiver | Identical duplicate strikethrough/sale prices on **all 12 Page-1 Rifton cards** (`$365.00 \| $365.00`, `$5,130.00 \| $5,130.00`, etc.), `Hippocampe Marathon` (`$6,125.00`), `Zinger® Chair` (`$2,545.00`), `Zoomer® Chair` (`$2,945.00`), `Molift 150` (`$3,999.99`), `Arjo Maxi Twin` (`$8,090.10`). |
| P3-004 | **Medium** | `/category/adaptive-strollers-and-pushchairs` (and mobile) | Desktop / Mobile | All | Sticky `"Showing N results"` toolbar overlaps/clips the top row of product cards on scroll; tall sidebar creates large blank space above pushed-down short/empty result areas. |
| P3-005 | **Medium** | `/brands/comfort-company` & `/category/school-and-educational-furniture` | Desktop 1440px | All | Category/brand description contains hardcoded production links to `https://www.medicaleshop.com/...` instead of `medicaleshop.rehab` (also Comfort Company Featured carousel clips 3rd card at `1440px`). |
| P3-006 | **Medium** | `https://www.medicaleshop.rehab/brands` | Desktop 1440px | All / SEO | `Bestcare Lifts` description leaks literal HTML entity `&amp;`; `FILTER:` label renders with no alphabet letters underneath; empty `<h1>` on both `/brands` and `/category` (headings are `<h2>`). |
| P3-007 | **Medium** | `/category/f0741c14-0798-4650-90cc-ab44629ee2d3` (`Wheelchair Accessible Products`) | Desktop 1440px | SEO / All | Raw UUID URL, `<title>` contains duplicate `"Products Products"`, blank banner image box, `ImageNotAvailable` placeholder card on parent `/category/wheelchairs-and-mobility`, and Page Size dropdown truncated to `"12"`. |
| P3-008 | **Low** | `/category/adaptive-strollers-and-pushchairs` | Desktop 1440px | Parent / Therapist | Discontinued `Convaid Safari Tilt Stroller` (`CV900493`) sits prominently on Page 1 with `"Earn 2856 pts"`; 3 `"Price Upon Request"` Ormesa strollers also show loyalty points; `Hippocampe Marathon` adult trail wheelchair placed in Adaptive Strollers. |
| P3-009 | **Low** | `/brands/rifton`, `/category/commode-chairs`, `/category/beds-and-pressure-relief` | Desktop 1440px | All | Copy/naming/URL typos: Rifton says `"At Medicaleshop, to be an authorized dealer..."`; slug typo `/lumex-drop-arm-versamode-cammode-chair`; `Beds & Pressure Relief` card opens H1 `Beds & Mattresses`; 1-variant items show `"1 option available"` + `"Starts from"`. |
| P3-010 | **Low** | `/category/therapy-rolls-and-wedges` & `/category/shower-chairs-and-stools` | Desktop 1440px | All | `X` button on green Applied Filters category pill is a no-op; `Read more` description toggle has no `Read less` button after expanding. |

### Verified Working in Phase 3
- All 6 main-nav top categories, 19 subcategories, 3 extra `/category` top links, `/category`, `/brands`, `/brands/rifton`, and `/brands/comfort-company` return `HTTP 200`.
- Single and combined Brand/Attribute filters accurately narrow counts and items; `Clear All` cleanly restores counts.
- Pagination math exact across `adaptive-strollers-and-pushchairs` (`12+12+8=32`) and `therapy-rolls-and-wedges` (`12+12+12+6=42`) with zero duplicate items between pages.
- Grid/List View toggle updates card dimensions cleanly on `adaptive-strollers-and-pushchairs`.
- Mobile (`390x844`) listing pages have zero horizontal overflow, and the `Filters` drawer applies/clears cleanly.

---

## Phase 4: Product Pages Audit Findings (21 Products Tested)

*All 21 products returned `HTTP 200`. Includes 6 deep multi-variant tests, 4+ lightbox/zoom tests, and 3 Mobile (`390x844`) spot-checks. All PDF manuals are hosted externally on `cdn.medicaleshop.com` (plus 2 on `potential-adventure-mes.s3.us-east-1.amazonaws.com` for TiLite) and were not navigated off-domain.*

| # | Product | URL | Price (Sale / Strike) | Wt Cap | Dim | Variants | Notable Issue |
|---|---|---|---|---|---|---|---|
| 1 | Leckey PAL Classroom Seat | `/leckey-pal-classroom-seat.html` | `$896.00 / $1,120.00` | Yes | Yes | 10 (2 req) | Colour-count copy conflict; 1280px nav overlap |
| 2 | Roosevelt Special Needs Car Seat | `/roosevelt-pediatric-car-seat-with-head-support.html` | `$882.30 / $1,195.00` | **No** | Yes | 1 | Missing weight capacity |
| 3 | Stealth Lightning Stroller | `/stealth-lightning-standard-stroller.html` | `$635.35 / $1,622.25` | Yes | Yes | 5 (2 req) | 2 `medicaleshop.com` links; failed `_next/image` |
| 4 | Convaid Cruiser Stroller | `/convaid-cruiser-stroller` | `$1,886.40 / $2,096.00` | Yes | Yes | 16 (4 req) | Wrong harness option shown for CX14; options omitted in cart drawer |
| 5 | Ormesa New Bug Four Wheel Stroller | `/ormesa-new-bug-four-wheel-stroller` | **Price Upon Request** | Yes | Yes | 0 | **No Add to Quote / Request Quote CTA**; blank 4th thumb |
| 6 | EasyStand Bantam Medium | `/easystand-bantam-sit-to-stand-stander-medium.html` | `$2,068.04 / $2,522.00` | Yes | Yes | 22 (4 req) | 1 `medicaleshop.com` link |
| 7 | R82 Crocodile Gait Trainer | `/r82-crocodile-gait-trainer.html` | `$659.70 / $733.00` | **No** | Yes | 13 (1 req) | Missing weight capacity |
| 8 | Inspired by Drive P Pod | `/columbia-medical-p-pod-postural-support-system.html` | `$1,899.00 / $2,157.44` | **No** | Yes | 8 (1 req) | Missing weight capacity |
| 9 | Tumble Forms Deluxe Floor Sitter | `/tumble-forms-2-deluxe-floor-sitter` | `$286.09 / $448.98` | **No** | **No** | 2 radios | **Silent no-op** Add to Cart; `4""` typo; failed `_next/image` |
| 10 | Drive Medical Kanga 2G | `/drive-medical-kanga-ts-pediatric-tilt-wheelchair.html` | `$1,124.79 / $3,047.64` | Yes | Yes | 6 (1 req) | Missing MPN & UOM |
| 11 | TiLite TRA Rigid Wheelchair | `/tilite-tra-series-rigid-ultralight-wheelchair.html` | `$3,332.00 / $4,800.00` | Yes | Yes | 42 | 2 `medicaleshop.com` links; raw S3 PDF links |
| 12 | Zinger® Folding Power Chair | `/zinger-folding-power-chair` | `$2,545.00` | Yes | Yes | 1 (req) | Missing MPN & UOM |
| 13 | Comfort Company M2 Gel Cushion | `/comfort-company-m2-cushion.html` | `$198.07 / $474.00` | Yes | Yes | 5 (4 req) | **Stuck red validation error**; broken liner thumb; `"Dimension's"` |
| 14 | Armedica AM-SX1072 Table | `/armedica-am-sx-1072-changing-table.html` | `$2,053.51 / $2,788.00` | Yes | Yes | 3 (2 req) | 2 `medicaleshop.com` links; no Free Shipping badge |
| 15 | Smirthwaite Mobi Changer | `/smirthwaite-mobi-changing-table.html` | `$3,957.74 / $7,915.48` | **No** | Yes | 2 (2 req) | Missing weight capacity; mislabeled manual PDF |
| 16 | Clinton Platform Parallel Bars | `/clinton-platform-mounted-parallel-bars` | `$946.28 / $1,407.00` | **No** | **No** | 1 (req) | Missing weight capacity, dimensions, shipping badge |
| 17 | Molift 150 Portable Patient Lift | `/molift-smart-150-portable-patient-lift.html` | `$3,999.99` | Yes | Yes | 4 | **Lithium-Ion vs NiMH conflict**; duplicate Authorized Dealer badges; 1 `medicaleshop.com` link |
| 18 | Invacare ISA Stand-Up Lift | `/invacare-isa-stand-assist-patient-lift` | `$3,549.00 / $5,660.00` | Yes | Yes | 6 (1 req) | Missing MPN & UOM; SKU/image unchanged on XPlus |
| 19 | Etac Swift Shower Chair | `/etac-swift-shower-chair-with-arm-supports.html` | `$196.63 / $329.97` | Yes | Yes | 1 | Minimal gallery (2 images) |
| 20 | Rifton Wave Bath Chair - Medium | `/rifton-wave-bath-chair-medium.html` | `$755.00` | **No** | Yes | 7 (3 req) | **7 `medicaleshop.com` links**; missing weight capacity |
| 21 | Convaid Safari Tilt Stroller | `/convaid-safari-tilt-stroller.html` | **Discontinued** | Yes | Yes | 0 | Shows Free Shipping & FSA/HSA; `"Etac Safari Tilt Stroller"` typo |

| ID | Severity | Page URL | Device | Persona | Summary |
|---|---|---|---|---|---|
| P4-001 | **High** | `/ormesa-new-bug-four-wheel-stroller` | Desktop 1440px | Therapist / Buyer | `"Price Upon Request"` PDP has **no `Add to Quote` / `Request Quote` button** (only `Ask a Question`) and a blank 4th gallery thumbnail. |
| P4-002 | **High** | `/tumble-forms-2-deluxe-floor-sitter` & `/comfort-company-m2-cushion.html` | Desktop 1440px | Parent / Therapist | **Broken variant validation:** Tumble Forms `Add to Cart` without radio selection is a **silent no-op**; Comfort Company M2 keeps red `"This option is required"` border stuck after selecting `Cover Fabric Option*` and renders broken `Incontinence liner` thumbnail. |
| P4-003 | **High** | 6 PDPs (15 links total) | Desktop 1440px | All | Hardcoded production links to `https://www.medicaleshop.com/...` instead of `medicaleshop.rehab` on Rifton Wave (7), Stealth Lightning (2), TiLite TRA (2), Armedica AM-SX1072 (2), EasyStand Bantam (1), and Molift 150 (1). |
| P4-004 | **Medium** | `/convaid-cruiser-stroller` | Desktop 1440px | Therapist / Buyer | Adding configured stroller (`14" CX14`, `Textilene`, `Navy Blue`, `3-Point Pelvic Belt`) to Cart drawer displays `$1,935.00` & `CV903314` **without listing any selected options**. |
| P4-005 | **Medium** | Multiple PDPs | Desktop 1280px / Mobile 390px | All / Low-Vision | On `1280px` PDPs, nav links overlap `Promotions B2B (866) 563-6812`. Floating Accessibility/Chat widgets overlap Description tabs, `$269.43` price, `Back to top`, and mobile `SKU:` text. On Mobile Tumble Forms, Fullscreen icon overlaps top color swatch. |
| P4-006 | **Medium** | 7 of 21 PDPs | Desktop 1440px | Therapist / Buyer | **Missing critical specs:** 7/21 PDPs omit Weight Capacity (Roosevelt, R82 Crocodile, P-Pod, Tumble Forms, Smirthwaite Mobi, Clinton Bars, Rifton Wave); Tumble Forms & Clinton omit Dimensions; 4/21 omit MPN & UOM. |
| P4-007 | **Medium** | `/molift-smart-150-portable-patient-lift.html`, `/convaid-safari-tilt-stroller.html`, `/convaid-cruiser-stroller`, `/smirthwaite-mobi-changing-table.html` | Desktop 1440px | Therapist / Caregiver | **Spec & metadata conflicts:** Molift 150 lists **Lithium-Ion** (Description) vs **NiMH** (Specs) + duplicate Authorized Dealer badges; discontinued Convaid Safari shows Free Shipping & FSA/HSA + wrong brand `"Etac Safari Tilt Stroller"`; Convaid Cruiser shows CX10/CX12-only harness for CX14; Smirthwaite manual mislabeled `"shower trolley manual"`. |
| P4-008 | **Medium** | All 21 PDPs | Desktop 1440px | All | Variant selection does not update SKU (5/6 tested) or main image (6/6 tested; e.g., Rifton Wave stayed pink when Blue chosen, Tumble Forms stayed Blue/Red when Purple chosen). Also `PayPal Pay Later` monthly amount on Rifton Wave remained `$34.60/month` after price jumped `$755 -> $1,115`. |
| P4-009 | **Medium** | All 21 PDPs | Desktop / Mobile | Parent / Therapist | **0 of 21 PDPs** render a Related Products carousel; no inline explainer compares `Add to Cart` vs `Add to Quote`; homepage advertises **Afterpay** which appears on **0 of 21 PDPs** (only PayPal Pay Later shown). |
| P4-010 | **Low** | All 21 PDPs | Desktop 1440px | Tech | `https://knownagents.com/tracker.js?project_key=[REDACTED]` returns **HTTP 404** on every PDP; failed `/_next/image` requests on Stealth Lightning (`image-0.jpg`) & Tumble Forms. |
| P4-011 | **Low** | Multiple PDPs | Desktop 1440px | All | Minor copy/URL polish: Comfort Co M2 `"Dimension's"` typo & 2-vs-3 cover conflict; Leckey PAL `"two bright colours"` vs `"four interesting colors"`; Tumble Forms `4""` typo; TiLite links 2 PDFs on raw AWS S3 bucket URL. |

---

## Audit Paused — Resume Checkpoint

- **Paused at:** 2026-12-24 08:27 EST (user requested pause to continue from home starting at **Phase 5**)
- **Completed & Saved:** Phase 0 (Map), Phase 1 (Homepage & Navigation), Phase 2 (Search), Phase 3 (Category & Listing Pages), Phase 4 (21 Product Pages)
- **Total Issues Logged So Far:** **62 issues** (`P0-001`–`P0-015`, `P1-001`–`P1-014`, `P2-001`–`P2-012`, `P3-001`–`P3-010`, `P4-001`–`P4-011`)
- **Next Up:**
  - **Phase 5:** Cart, Quote, and Checkout (Desktop `1440px` settled Cart drawer, `/cart` qty/remove/persistence/coupon, `/cart?type=quote`, checkout entry & guest checkout validation — stop before payment/order confirmation)
  - **Phase 6:** Account & Forms *(needs user-provided test email + approval before submitting)*
  - **Phase 7:** Trust & Content pages *(confirm 404s, verify Lumina Inc. / `(123) 456-7890` / duplicated links)*
  - **Phase 8:** Technical, Accessibility (keyboard, focus, contrast, alt text, labels, 200% zoom) & SEO
  - **Final Wrap-Up:** Top 10 fixes by customer impact, quick wins, and full coverage table

---

## Phase 5: Cart, Quote & Checkout Findings

*Tested Desktop (`1440x900` settled) and Mobile (`390x844`). Stopped cleanly before entering any real payment details, submitting any quote/order, or clicking `Pay now`. Checkout Step 1 used placeholder `qatest@example.com` only to reach shipping/tax/payment validation without submitting an order.*

> **Note on P0-003 (Cart Drawer settled at `1440x900`):** After 1.5s settle, Cart drawer anchored at `x: 675, y: 0, width: 448, height: 938` (within `body` width `1113px`; Close button at `x: 1075, y: 16`) and closed cleanly on `Escape`.

| ID | Severity | Page URL | Device | Persona | Summary |
|---|---|---|---|---|---|
| P5-001 | **High** | `/cart?type=cart` | Desktop 1440px | All | **Line-item `"Item total"` bug & qty update race:** `"Item total"` shows unit price (`$196.63` for Qty 2; `$984.00` for Qty 2) instead of `qty × unit price`. Updating `1 -> 2` leaves `Decrease (-)` disabled, `Item total` unchanged, and Summary Subtotal stale until reload. |
| P5-002 | **High** | `/checkout` | Desktop 1440px | All | **Checkout validation & auto-fill bugs:** Invalid phone `"12345"` is **accepted** despite `"10 digit number required"` hint; valid ZIP `06604` leaves `City *` unselected (`"Select City"`) despite auto-fill hint; changing ZIP `06604 -> 123` leaves **stale `County = "Fairfield County"`**; `Address Line 1 *` lacks `for=` label; native HTML5 tooltip overlapped by sticky header. |
| P5-003 | **High** | `/cart?type=quote` -> `/login?redirectUrl=newquote` | Desktop / Mobile | Parent / Therapist / Buyer | **Forced login on quote submission:** Clicking `"Submit Quote Request"` redirects to `/login?redirectUrl=newquote` with no guest quote submission option. |
| P5-004 | **High** | `/cart` & `/cart?type=quote` | Mobile 390px | Parent / Caregiver / Low-Vision | **Sticky bar & widget collisions:** Floating Accessibility button covers `"Total"` label and touches `Secure Checkout` / `Move to Cart`; floating Chat button overlaps `$196.63` / `$2,919.00` total & chevron; sticky header occludes `"Selected Items (0) / Total Items (1)"` on `/cart`; Qty (`32x32`) and action (`28px` high) targets fall below `44x44px`. |
| P5-005 | **High** | `/cart` & `/cart?type=quote` | Desktop / Mobile | All | **Slow hydration & empty-state flash:** Initial `/cart` showed `"Your Cart is Empty"` while 4 `POST /api/graphql` requests aborted (`status: 0`); `/cart?type=quote` took **6.13s** to hydrate and flashed empty draft-quote state; mobile `/cart?type=quote` briefly flashed desktop `1113px` width. |
| P5-006 | **Medium** | `/checkout` & `/cart` | Desktop 1440px | Buyer / Caregiver | **Payment option mismatch:** Homepage advertises **Afterpay**, **FSA/HSA**, and **Purchase Orders**; empty `/cart` shows **PayPal Pay Later** & **FSA/HSA**; populated `/cart` shows **none**; Checkout Step 6 offers only **Card, PayPal, Amazon Pay** (no Afterpay, PO, or FSA/HSA option/badge). |
| P5-007 | **Medium** | `/cart` (Drawer & Coupons) | Desktop 1440px | All | Toast `"Product added to cart"` overlaps `"View Cart"` button inside drawer; Coupons drawer renders partially off-screen right and shows `"No Promotions Available"` even while `15OFFMES` (`-$290.25`) is applied; promo input lacks clear (`X`) button. |
| P5-008 | **Medium** | `/cart`, `/cart?type=quote`, Cart Drawer | Desktop 1440px | Therapist / Buyer | **Variant visibility & copy/count bugs:** Variants hidden in Cart drawer and collapsed behind `"Customizations (2)"` on `/cart` & quote cart; Summary counts distinct lines (`3 items`) vs drawer counting units (`5 items`); `"Subtotal (1 items)"` grammar bug; Quote delete modal heading says `"Remove Item from Cart"`; Cart delete modal lacks explicit `"Cancel"` button and undo; `"Share"` text slightly clipped. |
| P5-009 | **Medium** | `/leckey-pal-classroom-seat.html`, `/checkout` | Desktop 1440px | All | Floating chat prompt occluded `Blue` dropdown option on Leckey PAL until dismissed; sticky header clipped `"Secure Checkout"` heading on scroll; top PDP CTA turned disabled `"Customize and Buy"` after adding Etac Swift to cart; header nav overlapped `"Promotions"` at `1440x900` (`body` width `1113px`). |
| P5-010 | **Low** | `/cart` & `/cart?type=quote` | Desktop 1440px | All | Quantity `9999` clamps to `1000` (`$200,533.00` total, persists on reload); header `"Your Quotes"` has no badge count; no inline `"Move to Quote"` per line item; no tax/shipping estimate on `/cart`; Checkout Step 6 logs `"WebSocket is already in CLOSING or CLOSED state."`. |

### Verified Working in Phase 5
- Settled Cart drawer closes on `Escape`.
- `0` and `-1` quantities clamp safely back to `1` on blur.
- Cart & Quote Cart persistence survives `location.reload()`.
- Invalid promo code `QATESTINVALID` returns clear error (`"Invalid or expired coupon code."`).
- Guest checkout IS available (`Continue as Guest` alongside `Sign In`), with live CT tax calculation (`$12.49` / `6.35%` -> `$209.12` total, `$0.00` shipping), Terms checkbox enforcement, and Stripe Elements loading cleanly (Card, PayPal, Amazon Pay).
- Mobile `/cart` & `/cart?type=quote` settle at `380px` width with zero steady horizontal overflow.

---

## Phase 7: Trust & Content Audit Findings

*Read-only audit across Desktop (`1440px`), Tablet (`768px–1023px`), and Mobile (`390px`). Current audit date: `2026-12-28`.*

### Verified Footer Breakpoints (`1440`, `1280`, `1024`, `1023`, `992`, `991`, `768`, `767`, `640`, `390`)
- **`>=1024px` (Desktop):** `"Copyright © 2026 Medicaleshop Inc. All Rights Reserved"` + clickable `<a href="tel:8665636812">(866) 563-6812</a>` (13 visible + 16 hidden empty `href=""` links).
- **`768px–1023px` (Tablet, `data-device-layout="tablet"` / `hidden md:max-lg:block`):** **`"Copyright © 2026 Lumina Inc. All Rights Reserved"`** + non-clickable `<span>` **`"(123) 456-7890"`** overlapped by chat button (12 visible + 17 hidden/empty `href=""` links).
- **`<=767px` (Mobile):** Only 5-item bottom bar (`Home`, `Menu`, `Category`, `Account`, `Cart`). No copyright, phone, or policy links (4 visible links + 25 hidden links).

### Routes Returning HTTP 404 (20 Confirmed)
- **Footer / Login-linked (7):** `/about-us`, `/our-promise`, `/faq`, `/terms-conditions` *(also linked from `/login` "Terms of Use")*, `/privacy-and-security` *(also linked from `/login` "Privacy Policy")*, `/product-services`, `/our-policies`.
- **Homepage Promo Modal / CTAs / Common Alternates (13):** `/payment-plan`, `/b2b`, `/fsa-eligible`, `/reorder-terms-and-conditions`, `/about`, `/privacy-policy`, `/terms`, `/terms-of-service`, `/faqs`, `/shipping-policy`, `/returns`, `/return-policy`, `/warranty`.

| ID | Severity | Page URL | Device | Persona | Summary |
|---|---|---|---|---|---|
| P7-001 | **Critical** | `/terms-conditions`, `/privacy-and-security`, `/fsa-eligible`, `/reorder-terms-and-conditions` (+ 16 trust/policy routes) | All | Buyer / Caregiver | **20 trust, legal, and policy URLs return HTTP 404**, including `/terms-conditions` & `/privacy-and-security` linked from `/login` and footer, and `/fsa-eligible` & `/reorder-terms-and-conditions` linked from the promo modal. Only `/contact-us` resolves (`200`). |
| P7-002 | **High** | `https://www.medicaleshop.rehab/` (`768px–1023px`) | Tablet `768px–1023px` | All | Confirmed exact breakpoint (`hidden md:max-lg:block`, `data-device-layout="tablet"`): displays **`"Copyright © 2026 Lumina Inc. All Rights Reserved"`** and non-clickable **`"(123) 456-7890"`** overlapped by floating chat icon. |
| P7-003 | **High** | `https://www.medicaleshop.rehab/` (`"Celebrate with Savings"` & Deals) | Desktop / Mobile | Buyer / Caregiver | **Live discount % contradicts promo copy:** Copy claims `15%` off R82 Crocodile (actual **`10%`**, `$659.70/$733.00`), `7%` off Leckey PAL (actual **`20%`**, `$896/$1,120`), and `7%` off Etac Swift Mobil-2 (actual **`46%`**, `$1,052.50/$1,949.97`). Deals tiles also claim `"R82 Flat 15% OFF"` & `"Leckey Flat 15% OFF"`. |
| P7-004 | **High** | `https://www.medicaleshop.rehab/contact-us` | Desktop 1440px | Buyer / Caregiver | Embedded Google Maps iframe renders as a **solid black box** with `PLACES_GET_PLACE` `PERMISSION_DENIED` console error; **no business hours** listed; iframe `title` typo `"loacation"`; contact-card phone `(866) 563-6812` is plain text (not `tel:`). *(Valid address `87 Danbury Road Unit 1, New Milford, CT 06776` & email `csteam@medicaleshop.com`.)* |
| P7-005 | **Medium** | `https://www.medicaleshop.rehab/` (Top Header) | Desktop 1440px | Buyer | `"Promotions"` and `"B2B"` labels in the top header are **non-interactive `<span>` elements** (clicking does nothing). |
| P7-006 | **Medium** | `https://www.medicaleshop.rehab/brands` | Desktop 1440px | Therapist / Buyer | **3 of 24 Page-1 brands leak raw CSS or HTML entities in DOM/`innerText`:** `Comfort Company` (raw CSS rule), `Bestcare Lifts` (`&amp;`), `Clinton Industries` (`&rsquo;`, `&amp;`). Also `/brands` List view overlaps `"Medical Equipment"` with `"Promotions B2B (866) 563-6812"`. |
| P7-007 | **Low** | `https://www.medicaleshop.rehab/` (Footer) | All | All / SEO | Footer contains **29 `<a>` elements** across responsive wrappers, including `16–17` empty `href=""` placeholder links (zero social media links configured). |

### Verified Clean in Phase 7
- No unsupported medical/clinical claims (`"cures"`, `"prevents disease"`, unverified `"FDA approved"`) found on audited pages/PDPs.
- `/category` (`9` categories) and `/brands/comfort-company` detail page render without CSS/HTML entity leaks.
- `"Happy NEW YEAR 2027"` banner matches upcoming New Year relative to `2026-12-28`.
- `contact-us` displays consistent real address (`87 Danbury Road Unit 1, New Milford, Connecticut, 06776`), email (`csteam@medicaleshop.com`), and phone (`(866) 563-6812`).

---

## Phase 8: Technical, Accessibility & SEO Audit Findings

*Read-only audit across 6 URLs representing all 5 page types: Homepage (`/`), Search (`/s?q=shower+chair`), Category (`/category/adaptive-strollers-and-pushchairs`), PDP (`/leckey-pal-classroom-seat.html`), Login (`/login`), and Contact Us (`/contact-us`).*

### Page Load Timing & Technical Matrix (Desktop `1440x900`)
| Page | HTTP | DCL / Load | Overflow (`1440` / `768` / `390`) | Notable Technical Issue |
|---|---:|---:|---|---|
| Homepage (`/`) | 200 | 612 / 1604 ms | `0px` / `0px` / `0px` | `knownagents.com/tracker.js` 404; aborted GraphQL & `_rsc` prefetches; mobile `390px` logo disappeared |
| Search (`/s?q=shower+chair`) | 200 | 769 / 1341 ms | `0px` / `0px` / `0px` | `knownagents.com` 404; aborted GraphQL; empty hidden `<h1>`, 0 `<h2>` |
| Category (`adaptive-strollers-and-pushchairs`) | 200 | 176 / 841 ms | `0px` / `0px` / `0px` | `knownagents.com` 404; aborted GraphQL; JSON-LD `/category/category/` + Ormesa leaked `$3284.27` |
| PDP (`leckey-pal-classroom-seat.html`) | 200 | 559 / 916 ms | `0px` / `0px` / `0px` | 6 aborted `_rsc` prefetches; 8 missing `alt` imgs; Excel CSS leaked in JSON-LD |
| Login (`/login`) | 200 | 485 / 1101 ms | `0px` / `0px` / `0px` | `knownagents.com` 404; aborted GraphQL/GA; **2 visible `<h1>`s** |
| Contact Us (`/contact-us`) | 200 | 828 / 1314 ms | `0px` / `0px` / `0px` | `PLACES_GET_PLACE PERMISSION_DENIED`; delayed request-card hydration CLS; **0 `<h1>` & 0 `<h2>`** |

| ID | Severity | Page URL | Device | Persona | Summary |
|---|---|---|---|---|---|
| P8-001 | **High** | `/`, `/leckey-pal-classroom-seat.html`, `/s`, `/contact-us` | Desktop / A11y | Low-Vision / Keyboard | **Keyboard navigation blockers:** No Skip-to-content link (Tab 1 hits bottom-left a11y button); Search auto-opens Recent Searches forcing **11 extra Tab stops** and **stays open** obscuring content when tabbing past it; top utility links tab **right-to-left**; PDP variant buttons use `outline-hidden` with no visible focus ring, lack `aria-expanded`, and do not close on `Escape`. |
| P8-002 | **High** | `/s?q=shower+chair`, `/leckey-pal-classroom-seat.html`, `/contact-us` | Desktop / A11y | Low-Vision / Screen Reader | **Missing accessible labels & alt text:** **16 visible Search filter checkboxes** have NO accessible name; Contact `Phone number` input lacks `<label>`/`aria-label` (7 request cards are clickable `<div>`s); PDP Q&A sort combobox unlabeled; 10 PDP variant buttons share `"Select an option…"` without `aria-labelledby`; **8 PDP images missing `alt`** (4 visible feature images). |
| P8-003 | **High** | `/`, `/s`, `/category/*`, `/contact-us`, PDP | Desktop / Mobile | Low-Vision / All | **Floating widget & header collisions:** Accessibility button overlaps filter checkboxes (Search & Category), `Email Address *` input (`Contact Us`), `Home` bottom tab (`390px`), and hero arrows; Chat/Top buttons overlap `Customize Your Product` edge (`PDP`); mobile `390px` header dropped `Company Logo` (blank teal bar); `768px` header clips after `Patient Lifts`. |
| P8-004 | **High** | `/`, `/s`, `/leckey-pal-classroom-seat.html` | Mobile / Desktop | Low-Vision | **WCAG contrast failures & 200% zoom crowding:** Mobile `Cancel search` icon is **`1.00:1`** (white on white); Search placeholder `text-muted-foreground/70` is **`2.95:1`**; Disabled Login `Continue` is **`2.64:1`**. At 200% zoom (`720x450`), fixed header + bottom bar + floating widgets leave only `~250px` (Homepage) / `~310px` (PDP) usable vertical height. |
| P8-005 | **Medium** | `/category/adaptive-strollers-and-pushchairs`, `/leckey-pal-classroom-seat.html`, `/` | Desktop / SEO | Search / All | **Broken JSON-LD structured data:** Category `BreadcrumbList` outputs double **`/category/category/...`**; Category `ItemList` marks `"Price Upon Request"` Ormesa New Bug as **`InStock` `$3284.27`**; PDP `Product.description` leaks **raw HTML + Excel `<style>td{...}mso-data-placement:same-cell</style>`** (`gtin14: ""`); Homepage `Organization.sameAs` contains `["","",""]`. |
| P8-006 | **Medium** | All 6 audited pages | Desktop / SEO | Low-Vision / SEO | **Broken heading hierarchy:** Homepage & Search have empty hidden `<h1>` (Search jumps straight to `<h3>`, 0 `<h2>`); Login has **2 visible `<h1>`s**; Contact Us has **0 `<h1>` & 0 `<h2>`** (starts at `<h3>`); PDP has **9 empty hidden `<h2>`s**. |
| P8-007 | **Medium** | All 6 audited pages | Desktop / SEO | SEO | **Missing `og:image` & canonicals:** `og:image` missing on **5 of 6 pages** (all except PDP); `<link rel="canonical">` missing on indexable `/contact-us` (plus `/s`, `/login`). Product URLs mix `.html` and non-`.html` slugs; initial SSR nav links expose raw `/category/<uuid>` paths before hydration. |
| P8-008 | **Low** | All audited pages | Desktop 1440px | Tech | Repeated `404` for `https://knownagents.com/tracker.js?project_key=[REDACTED]`, aborted `POST /api/graphql` (`status: 0`), aborted `_rsc` prefetches, Google Maps `PLACES_GET_PLACE PERMISSION_DENIED` console error on `/contact-us`, and delayed request-card hydration CLS shift on `/contact-us`. |

### Verified Good in Phase 8
- `<html lang="en">` and `<meta name="viewport" content="width=device-width, initial-scale=1">` (pinch-to-zoom enabled) on all 6 pages.
- Zero horizontal document overflow across `1440x900`, `768x1024`, `390x844`, and `720x450` (200% zoom simulation).
- Primary teal CTAs (`#0F4C4C` / white) pass WCAG AAA (**`9.73:1`**); rust/orange CTAs (`#B4532F` / white) pass AA (**`4.98:1`**); body text passes AAA (**`18.5:1`**).
- Zero canonical tag leaks to `medicaleshop.com`.

---

## Phase 6: Account & Forms Audit Findings

*Tested across Desktop (`1440x900`) and Mobile (`390x844`) with non-real test data (`"QA Test"`, `qa-test-audit@example.com`, `"not-an-email"`, `"12345"`, `"WrongPass!123"`). Final live submissions were withheld (`Not submitted — production hygiene`) to avoid creating spam accounts or sending junk tickets to `csteam@medicaleshop.com`.*

| ID | Severity | Page URL | Device | Persona | Summary |
|---|---|---|---|---|---|
| P6-001 | **Critical** | `/contact-us` | Mobile 390px | Parent / Caregiver, Buyer | **Required `Select type of request *` cards do not render visually on mobile** (`0` `<select>` elements), making the Contact Us form unusable/unsubmittable on mobile. Floating chat icon also overlaps `Subject` input. |
| P6-002 | **High** | `/login` & `/login?step=forgot-password` | Desktop 1440px | Security / All | **User enumeration:** Both pages call `POST /api/graphql` (`emailOrPhoneVerified: null`) and explicitly reveal `"Account not found. Please check your email/phone..."`. |
| P6-003 | **High** | `/login?step=forgot-password` & `/login` | Desktop 1440px | Returning Customer | **Weak client-side validation:** Forgot password submits `"not-an-email"` directly to GraphQL (`"Account not found"`); `/login` leaves `Continue` enabled for `"123"`, wipes input back to `#email`, and shows `"Account not found"`. |
| P6-004 | **Medium** | `/login?step=signup` | Desktop / Mobile | All / Low-Vision | `Phone *` marked required visually but lacks HTML `required`/`id`/`aria-label`; newsletter/SMS checkboxes lack `id`/`aria-label`; names don't trim whitespace; no password rules shown upfront; mobile `Create Account` is `36px` tall (eye toggles `40x32`, checkboxes `16x16`). |
| P6-005 | **Medium** | `/login?step=b2b-signup` | Desktop 1440px | School / Clinic Buyer | 3-step B2B form: `#taxExemptUpload` file input is `0x0` without `tabindex` (unreachable by keyboard); `Tax Number` accepts `"!@#<script>"`; `Phone *` fields lack HTML `required`. *(Zip `06851` cleanly auto-filled `Norwalk, CT`.)* |
| P6-006 | **Medium** | `/ormesa-new-bug-four-wheel-stroller` | Desktop 1440px | Therapist, Buyer | `"Ask a Question"` modal enables `Continue as Guest` / `Continue with Medicaleshop Rehab` as soon as question text exists — **even when First Name*, Last Name*, and Email* are empty or `"not-an-email"`**. |
| P6-007 | **Medium** | `/contact-us` | Desktop 1440px | Buyer, Caregiver | Selecting `Orders` reveals raw internal helper string **`"order_number"`** below `Order Number`; Google Map iframe overlaps sticky header on scroll; Accessibility button overlaps left inputs & footer Shopper Approved badge; no `<main>` landmark. |
| P6-008 | **Medium** | `/login` | Desktop / Mobile | All | `"Browser does not support WebAuthn autofill"` toast occludes `Create Personal Account` / `Create Business Account` on desktop; mobile bottom bar & chat icon overlap them before scrolling; `Terms of Use` (`/terms-conditions`) & `Privacy Policy` (`/privacy-and-security`) return **404**. |

---

# Final Audit Summary (All Phases 0–8 Complete)

## Verified Issue Totals (`qa-issues.csv`)
- **Total Issues Logged:** **95**
  - **Critical:** **5** (`P1-001`, `P1-002`, `P2-001`, `P6-001`, `P7-001`)
  - **High:** **31**
  - **Medium:** **41**
  - **Low:** **18**
- **Breakdown by Phase:** Phase 0 (`15`) | Phase 1 (`14`) | Phase 2 (`12`) | Phase 3 (`10`) | Phase 4 (`11`) | Phase 5 (`10`) | Phase 6 (`8`) | Phase 7 (`7`) | Phase 8 (`8`)

---

## Top 10 Fixes by Customer Impact
1. **Restore all 20 broken trust, legal, FAQ & policy routes (`HTTP 404`)** (`P1-002`, `P7-001`) — Includes `/about-us`, `/our-promise`, `/faq`, `/terms-conditions`, `/privacy-and-security` (linked from footer & `/login`), `/payment-plan`, `/b2b`, `/fsa-eligible`, `/reorder-terms-and-conditions`. Without policies/terms/privacy/FAQs, buyers cannot trust the site.
2. **Fix all 8 broken Deals Grid & `"Explore All Deals"` links + Mobile Drawer dead links** (`P1-001`, `P1-003`, `P1-004`) — Add the missing `/category/` prefix to Deals tiles, map Col 4 tiles (`Rifton`, `Convaid`) to unique targets, fix `/b2b`, and replace the 5 dead UUID `TRENDING CATEGORIES` URLs on mobile.
3. **Fix Mobile Search Dialog stuck open on `Enter` & invisible `Cancel search` icon (`1.00:1`)** (`P2-001`, `P2-002`, `P8-004`) — Currently breaks mobile product discovery completely when a caregiver taps `Enter`.
4. **Fix Mobile `/contact-us` missing `Select type of request *` cards** (`P6-001`) — Required inquiry type cards do not render on `390px` mobile, blocking Contact submission entirely.
5. **Remove Tablet (`768px–1023px`) `"Lumina Inc."` copyright & `"(123) 456-7890"` placeholder footer and add Mobile footer** (`P0-001`, `P0-002`, `P7-002`) — Unify footer config across every viewport (`Medicaleshop Inc.`, clickable `(866) 563-6812`).
6. **Fix `/cart` `"Item total"` unit-price bug, quantity mutation race & slow/flashing empty states** (`P5-001`, `P5-005`) — Show `qty × unitPrice`, synchronize summary/button state on qty change, and render loading skeletons instead of flashing empty cart/quote states.
7. **Enable Guest Quote Submission + Add `Request Quote` CTA on `"Price Upon Request"` PDPs** (`P4-001`, `P5-003`) — Currently blocks therapists, schools, and caregivers from quoting `Ormesa New Bug` or submitting draft quotes without logging in.
8. **Fix Checkout & Form validation bugs** (`P5-002`, `P6-002`, `P6-003`, `P4-002`) — Reject invalid 5-digit phones in checkout, auto-select City / reset County on ZIP change, fix silent no-op (`Tumble Forms`) & stuck error border (`Comfort Co M2`), add client-side email validation on Forgot Password, and prevent account enumeration.
9. **Fix Everyday Search Relevance + Add Sort & Price Filter** (`P2-003`, `P2-004`, `P3-002`) — Fix `"kids toilet seat"` (0 toilet seats returned), `"walker for child"` (adult walkers #1–#3), and plural queries ranking accessories above chairs/wheelchairs; add Sort dropdown & Price Range filter.
10. **Fix Global Layout Collisions, Keyboard Traps & Missing Accessible Labels** (`P0-005`, `P5-004`, `P8-001`, `P8-002`, `P8-003`) — Offset floating Accessibility & Chat widgets above mobile bottom/sticky bars, restore missing mobile `390px` header logo, fix `1280px`/`1440px` nav overlap, add Skip link, close Recent Searches on Tab-out, add `aria-labelledby`/labels to 16 Search filter checkboxes and Contact Phone input, and add `alt` text to 8 PDP images.

---

## Quick Wins (Low Effort, High Value)
- Fix literal truncated nav label `<span>Wheelchairs &amp; Mobi...</span>` -> `"Wheelchairs & Mobility"` (`P1-007`).
- Fix `Bestcare Lifts`, `Clinton Industries`, and `Comfort Company` raw CSS/HTML entity leaks on `/brands` (`P0-010`, `P3-006`, `P7-006`).
- Replace hardcoded `https://www.medicaleshop.com/...` links across 6 PDPs (15 links), `/brands/comfort-company`, and `/category/school-and-educational-furniture` (`P3-005`, `P4-003`).
- Hide strikethrough compare-at price whenever `listPrice == salePrice` (fixes all 12 Page-1 Rifton cards + power chairs/lifts) (`P2-005`, `P3-003`).
- Align `"Celebrate with Savings"` discount copy (`15%`/`7%`) with live prices (`10%`/`20%`/`46%`) (`P7-003`).
- Fix typos: `"order_number"` on `/contact-us`, iframe `title="...loacation"`, `"Dimension's"`, `4""`, `"Etac Safari"`, `"Showing 1 results"`, `"Subtotal (1 items)"`, Quote delete modal `"Remove Item from Cart"`, and `"cammode"` URL slug (with 301 redirect).
- Fix `/brands/comfort-company` + Category JSON-LD `/category/category/` double path, hide `Price Upon Request` Ormesa price in JSON-LD, strip Excel CSS from PDP JSON-LD, and remove empty `sameAs: ["","",""]` (`P8-005`).
- Suppress or remove dead `knownagents.com/tracker.js` (`404`) and fix Google Maps `PLACES_GET_PLACE PERMISSION_DENIED` API key on `/contact-us` (`P7-004`, `P8-008`).

---

## Manual Testing Checklist (Intentionally Not Submitted to Live Production)
Use a personal throwaway/alias email (e.g., `yourname+qa@gmail.com`) and coordinate with CS if testing live inbox delivery:
1. **Personal Account Creation & Email Verification (`/login?step=signup`)** — Create account with `"QA Test"`, confirm welcome/verification email arrives, check spam score and link destination.
2. **Sign In, Wrong Password & Sign Out (`/login`)** — Enter the real registered test email -> verify password step appears -> enter wrong password (confirm error message + rate limiting/lockout) -> enter correct password -> verify account dashboard, order/quote history, wishlist, saved cart merge -> sign out and confirm protected pages redirect back to `/login`.
3. **Forgot Password Email Delivery (`/login?step=forgot-password`)** — Submit the registered test email -> confirm reset email arrives -> open reset link -> set new password -> verify old password fails and new password works.
4. **3-Step B2B Application (`/login?step=b2b-signup`)** — Attach a dummy PDF tax certificate -> submit Step 3 -> verify confirmation message and pending-approval state.
5. **Quote Submission & History (`/cart?type=quote` -> `/quotes`)** — While signed in, submit a 1-item quote labeled `"QA TEST - PLEASE IGNORE"` -> confirm quote number, email confirmation, and visibility in `/quotes` history.
6. **Contact Us & Ask a Question Delivery (`/contact-us`, Ormesa PDP)** — Submit one test ticket labeled `"QA TEST - PLEASE IGNORE"` -> confirm confirmation message and receipt at `csteam@medicaleshop.com`.
7. **Final Payment Confirmation (`/checkout`)** — Do **not** test with real cards unless running an authorized sandbox/test transaction with an immediate refund.

---

## Full Coverage Table

| Area | Scope Tested | Result / Notes |
|---|---|---|
| **Viewports** | Desktop `1440×900` (and `1280px` / `1024px`), Tablet `768×1024` (plus breakpoint sweep `1023/992/991/767/640`), Mobile `390×844`, 200% zoom (`720×450`) | Full pass across all phases |
| **Homepage & Nav** | Header, `"All"` drawer (17 categories), 6 main-nav dropdowns (46 subcats), Hero carousel (4 slides), Popular Categories (12), Featured Deals (6), Deals Grid (7), Brand carousel (11), Trending (8), Newsletter, Footer (Desktop/Tablet/Mobile), 404 page, Mobile drawer | Complete |
| **Search** | Exact names (2), Brands (3), SKUs with/without dashes (3 products), Partial (3), Misspellings (4), Plural vs singular (3 pairs), Everyday terms (5), Empty/whitespace, Nonsense, Special chars & XSS (6), Autocomplete & keyboard, Mobile search dialog | Complete |
| **Categories & Brands** | `/category` (9 top + 3 extra), `/brands` (142 total, Page 1 deep check), `/brands/rifton`, `/brands/comfort-company`, **all 6 main-nav top categories + 19 subcategories**, deep filter/combo/reset/pagination/view-mode tests on 3 categories, Mobile filter drawer on 2 | Complete |
| **Product Pages (21)** | Leckey PAL Classroom Seat, Roosevelt Car Seat, Stealth Lightning Stroller, Convaid Cruiser Stroller, Ormesa New Bug (`Price Upon Request`), EasyStand Bantam Medium, R82 Crocodile, Inspired by Drive P Pod, Tumble Forms Deluxe Floor Sitter, Drive Medical Kanga 2G, TiLite TRA, Zinger® Chair, Comfort Company M2 Cushion, Armedica AM-SX1072, Smirthwaite Mobi Changer, Clinton Parallel Bars, Molift 150, Invacare ISA, Etac Swift Shower Chair, Rifton Wave Bath Chair Medium, Convaid Safari Tilt Stroller (`Discontinued`); 6 multi-variant tests, 4+ lightboxes, 3 Mobile PDPs | Complete |
| **Cart, Quote & Checkout** | Cart drawer (`1440px` settled), `/cart` (qty `1->2`, `0`, `-1`, `9999->1000`, remove, reload persistence, invalid coupon `QATESTINVALID`), `/cart?type=quote` (hydration, qty, remove, reload, submit redirect), `/checkout` Steps 1–6 (guest checkout, ZIP/city/county/phone/email/terms validation, CT tax calc, Stripe Payment Elements — stopped before `Pay now`), Mobile `390px` `/cart` & `/cart?type=quote` | Complete *(Stopped before payment/order submission)* |
| **Account & Forms** | `/login` (empty, invalid email, invalid phone, unregistered email), `/login?step=forgot-password`, `/login?step=signup`, `/login?step=b2b-signup` (Steps 1–3), `/contact-us` (empty, invalid, `Orders`/`General Assistance` dynamic fields), `/quotes` & `/cart?type=quote` redirects, Ormesa `"Ask a Question"` modal, Mobile `390px` `/login`, `/login?step=signup`, `/contact-us` | Validation & UI complete *(Live submissions & authenticated flows: Not tested — production hygiene; manual checklist above)* |
| **Trust & Content** | All 7 footer trust links + `/contact-us` + 13 alternate/promo routes, footer breakpoint sweep (`1440`–`390`), discount % audit vs live PDPs, `/brands` leaks, clinical claims check, external link inventory | Complete |
| **Technical, A11y & SEO** | 6 URLs across all 5 page types: load timing, overflow, console/network errors, keyboard tabbing & focus rings, headings, `alt` text, labels/ARIA, color contrast tokens, 200% zoom (`720×450`), `<title>`, meta description, canonical, `robots`, `og:image`, JSON-LD, URL structure | Complete |
