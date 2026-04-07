# Style Guide — AutoCare Pro

## Brand Identity
- Store Name: AutoCare Pro
- Tagline: "Norges storste nettbutikk innen car care" (Norway's largest car care online store)
- Design Personality: Professional, Technical, Authoritative — dark header with bold typography, trust-focused

## Color Palette
- Primary CTA: #E8846B (coral/salmon — used for: Add to Cart, Register, Read more buttons)
- Secondary/Header: #1a1a2e (dark charcoal — used for: header, navigation bar, footer)
- Accent Yellow: #F5D547 (used for: Campaign badge, promo banner backgrounds)
- Accent Green: #7DD4A0 (used for: promo banner backgrounds)
- Background: #FFFFFF (white — main body)
- Surface: #F5F5F5 (light gray — product image backgrounds, card backgrounds)
- Text Primary: #000000 (black)
- Text Secondary: #666666 (gray — brand names, meta info)
- Text on Dark: #FFFFFF (white — header text, nav links)
- Success: #22C55E (green dot — "Pa lager" / In stock)
- Warning: #F59E0B (orange dot — "Forventes lager snart" / Expected in stock soon)
- Error: #EF4444 (red — out of stock)

## Typography
- Heading Font: System/Sans-serif (bold, uppercase for product titles and section headings)
- Body Font: Inter or system sans-serif, weights: 400, 500, 600
- Heading Style: UPPERCASE, bold (800 weight), large sizes
- Product Title: Bold uppercase
- Brand Name: Regular weight, gray color, smaller size above product title
- Price Format: Bold, large, Norwegian format with comma (e.g., "2.699,-") or "KR 39,-"

## Layout Grid
- Max Width: ~1400px
- Product Grid: 4 columns
- Gutter: ~24px
- Section Padding: ~60px vertical

## Component Patterns

### Header
- Style: Dark charcoal (#1a1a2e), sticky
- Logo: Left-aligned, bold italic serif/display text "AutoCare Pro" in white
- Search: Wide search bar with placeholder "Sok blant vare 5000 produkter", centered
- Right icons: "Logg inn / Bli kunde" text + user icon, cart icon with count badge
- Two rows: Top row = logo + search + account/cart, Bottom row = category navigation

### Navigation
- Type: Mega menu with subcategories in 4-column grid
- Background: Dark charcoal, matching header
- Links: White text, horizontal
- Categories: Bilvask, Polering, Forsegling, Interior, Hoytrykk, Ekstralys, Garasjen, Annet
- Right side: Care Tips, FAQ, "Kampanje" in yellow pill/badge
- Active state: Coral/salmon underline on active category

### Category Page Hero
- Two-column layout: Large lifestyle image left (50%) + Category title (BOLD UPPERCASE) + description right (50%)
- Breadcrumbs above: "Hjem > Category" with arrow separator

### Filter Bar
- Horizontal, below category hero
- Dropdown filters: Merke (Brand), Storrelse (Size), Bruksomrade (Use area), Vanskelighetsgrad (Difficulty)
- Right side: "Sorter etter: Vi anbefaler" (Sort by: We recommend) dropdown

### Product Card
- Image: Square-ish ratio on light gray (#F5F5F5) background
- Brand: Small gray text above product name (e.g., "WashKing", "CTEK")
- Title: Bold, normal case
- Stock: Colored dot + text (green "Pa lager", orange "Forventes lager snart", yellow "Fa pa lager")
- Price: Bold, large, format "2.699,-" (Norwegian comma format with dash)
- No star rating visible on cards
- No Add to Cart button on cards (click through to product page)
- No hover overlay
- Sale badge: Red/coral badge with "-20%" on image

### Single Product Page
- Breadcrumbs: "Hjem > Category > Subcategory > Product Name"
- Two columns: Left (45%) large product image on light gray bg, Right (55%) product info
- Right column order: Brand name (gray) → BOLD UPPERCASE title → "Varenummer: X / Produktnr: SKU-X" in small gray → Description paragraph → Large bold price "KR 39,-" with green stock dot on far right → Quantity selector (- 1 +) inline with coral "Legg i handlekurv" (Add to cart) button
- Trust badges box below CTA: Bordered box with 4 items in 2x2 grid — "Fri frakt over kr. 1499", "Rask levering", "Eksperter pa norske forhold", "60 dager apent kjop"
- Below fold: Two-column — sticky product mini-card on left, "Teknisk info" heading + description + specs table on right
- Specs table: Alternating gray/white rows with key-value pairs (Varenummer, Produktnr, EAN, Merke, etc.)
- Related products at bottom

### Buttons
- Primary CTA: Coral/salmon (#E8846B), wide/full-width, rounded corners (~8px), white text, bold
- Secondary: Dark (#1a1a2e), rounded, white text (used for "Klikk her" type links)
- Outlined: Border only, used for filters

### Footer
- Background: Dark, near-black
- Top section: Logo + tagline text on left, newsletter email input + coral "Registrer meg" button
- Main section: 5+ columns of category links with subcategories (Bilvask > Pakker, Bilsape, etc.)
- Bottom: Copyright, payment icons

### Trust Bar
- Full-width, light background
- 4 items in a row with icons:
  1. Free shipping icon — "Handler du for over 1499,- spanderer vi frakten!"
  2. Fast delivery icon — "Alle ordre sendes innen 1-3 virkedager"
  3. Expert icon — "Vi er din personlige car care-instruktor"
  4. Returns icon — "Returnere varen innen 60 dager etter kjop"

### Homepage Specific Sections
1. Two side-by-side promo banners (60/40 or 50/50): Colored backgrounds (green, yellow), bold text with discount percentages in large circles, dark CTA buttons
2. Category icon strip: 8 rounded/circular thumbnails with category labels below
3. NAF member benefits section: Text-heavy content block
4. Product feature banner: Light gray bg, product image left + text right
5. Blog/Tips: 2-column cards with image placeholder, title, excerpt, "Les mer" link
6. Newsletter: Bold heading, checklist with green checkmarks, email input + CTA
7. Testimonials carousel: Rating badge, customer quote

## Responsive Notes
- Header collapses to hamburger menu on mobile
- Product grid: 4-col desktop → 2-col tablet → 1-col mobile
- Promo banners stack vertically on mobile
- Filter bar collapses to single "Filter" button on mobile
