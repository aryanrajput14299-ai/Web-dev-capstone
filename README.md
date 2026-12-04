# Fashionista — Responsive E-Commerce Store UI (INR ₹)

**Web Dev I — Lab Assignment 5 Capstone: Responsive Website Project**

- **Theme:** E-Commerce Store UI (`Fashionista`)
- **Currency:** All product pricing, filter ranges, flash-sale thresholds, and shipping offers are denominated in **Indian Rupees (₹)**.
- **Tech Stack:** Pure **HTML5** & **CSS3** (no JavaScript).

---

## Sections Implemented

1. **Skip Link & Sticky Header / Navigation (`<header>`, `<nav>`)**:
   - Accessible "Skip to main content" link for keyboard users.
   - Brand mark & `FASHIONISTA` logo, pill search bar with `<label>` and SVG search icon, internal navigation links (`#categories`, `#products`, `#featured-detail`, `#reviews`, `#newsletter`), and cart/account/login actions.
2. **Hero Banner & Flash Sale Bar (`<section>`)**:
   - Full-width wardrobe banner with gradient overlay, animated entrance (`@keyframes heroFadeSlide`), INR starter price callout, and `Shop Now` CTA.
   - Coral-red Flash Sale ticker highlighting an extra 20% OFF on orders above ₹1,999 with visual countdown badges.
3. **Filter Sidebar (`<aside>`) & Category Showcase**:
   - Visual filter controls grouped by **Category** (Men, Women, Accessories), **Price (INR)** (`Under ₹999`, `₹1,000 – ₹2,999`, `₹3,000+`), **Color** swatches, and interactive CSS **Size** pills (`S`, `M`, `L`, `XL`).
   - 3-column category showcase grid for Men, Women, and Accessories.
4. **Product Listing Grid (`<article>`) & Product Detail Spotlight**:
   - 8 responsive product cards arranged via CSS Grid with badges, star ratings, INR pricing + MRP strikethrough, hover image zoom, and `Add to Cart` actions.
   - Featured Product Detail section (`#featured-detail`) featuring interactive pure-CSS radio size selector (`XS`–`XL`), quantity input, `Add to Bag — ₹2,499` CTA, and fabric/return highlights.
5. **Customer Testimonials (`<article>`) & Newsletter Sign-Up (`<form>`)**:
   - 3-column testimonial grid with circular customer avatars and INR-localized reviews.
   - Dark newsletter sign-up banner with accessible `<label>`, `required` email validation, and `Subscribe` CTA.
6. **Footer (`<footer>`)**:
   - Account, Help (Free Shipping over ₹999, 15-Day Returns), Policies, inline SVG social icons, and copyright notice.

---

## Layout Techniques & Breakpoints

- **CSS Custom Properties (`:root`)**: Centralized design tokens for colors, typography (`Inter`), spacing scale, border radii, shadows, and `transition: all 0.25s ease`.
- **Flexbox**: Used for sticky header alignment, navigation links, flash-sale strip, product card vertical stacking, newsletter form, and footer columns.
- **CSS Grid**: Used for the sidebar + catalog layout (`16.5rem 1fr`), 3-column category cards, 4-column product grid, 2-column product detail view, and 3-column testimonials.
- **Breakpoints**:
  - **Desktop (`> 1024px`)**: 2-column shop layout (sidebar + main), 4-column product grid, horizontal header.
  - **Tablet (`<= 1024px`)**: Wrapping nav bar, compact sidebar (`14.5rem`), 2-column product grid, stacked product detail card.
  - **Mobile / Small Tablet (`<= 768px`)**: Stacked header items (`flex-direction: column`), single-column grids (`1fr`) across sidebar, categories, products, and testimonials.
  - **Small Mobile (`<= 520px`)**: Compact hero height, full-width stacked newsletter input/button, and tightened card padding.

---

## How to Open & View Locally

1. Clone or download the project folder (for submission, name your repository `capstone-<Your Name>-lab5`).
2. Open `index.html` directly in any modern browser, or serve locally via Python:
   ```bash
   cd capstone-lab5-fashionista
   python3 -m http.server 8080
   ```
   Then visit `http://localhost:8080`.
3. *(Optional)* Deploy via **GitHub Pages**: push `index.html`, `style.css`, `images/`, and `README.md` to your repository's `main` branch and enable Pages in **Settings → Pages**.
