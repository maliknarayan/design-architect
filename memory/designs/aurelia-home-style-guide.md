# Style Guide — Aurelia Home

## Brand Identity
- Store Name: Aurelia Home
- Tagline: "Curated Living, Timeless Design"
- Design Personality: Warm & Premium — sophisticated earthiness with luxurious restraint
- Target Audience: Design-conscious consumers + interior designers / trade buyers (B2B+B2C)
- Products: Furniture, lighting, textiles, home accessories, candles, ceramics

## Color Palette
- Primary: #C4774C (Warm Terracotta — CTAs, links, active states)
- Secondary: #3D4F3D (Deep Olive — headers, navigation, key text)
- Accent: #C4A265 (Muted Gold — badges, highlights, premium indicators)
- Background: #FAF7F2 (Warm Cream — page background)
- Surface: #F0EBE3 (Warm Beige — cards, input fields, sidebar)
- Dark Section: #2C2C2C (Charcoal — contrast sections, footer, hero overlays)
- Text Primary: #2C2C2C (Charcoal)
- Text Secondary: #7A7267 (Warm Gray)
- Text on Dark: #FAF7F2 (Warm Cream)
- Success: #5B8A5B (Sage Green — in stock, confirmations)
- Warning: #D4A843 (Amber — low stock, pending)
- Error: #C75B4A (Deep Red — out of stock, errors)
- Border: #E2DDD5 (Light Warm Gray — dividers, card borders)

## Typography
- Heading Font: "Playfair Display", Georgia, serif — weights: 400, 500, 600, 700
- Body Font: "DM Sans", "Helvetica Neue", sans-serif — weights: 400, 500, 600
- Accent/Label Font: "DM Sans" uppercase, letter-spacing: 2px, weight: 600
- Heading Sizes: H1(48px) H2(36px) H3(28px) H4(22px) H5(18px)
- Body Size: 16px
- Small Text: 14px
- Caption: 12px
- Line Heights: headings(1.2) body(1.65)
- Letter Spacing: headings(-0.5px) body(normal) labels(2px)

## Layout Grid
- Max Width: 1440px
- Content Width: 1200px
- Columns: 12
- Gutter: 32px
- Section Padding: 80px top/bottom desktop, 48px mobile
- Page Padding: 24px desktop, 16px mobile

## Component Patterns

### Header
- Style: Light (warm cream #FAF7F2) with subtle bottom border (#E2DDD5)
- Top Bar: Deep olive (#3D4F3D) background with cream text — free shipping notice, trade login link
- Logo: Center-aligned, "Aurelia Home" in Playfair Display 600 weight, deep olive
- Search: Expandable search icon, right of logo area
- Nav: Below header, centered horizontal links in DM Sans 500, deep olive
- Icons: Account (with "Trade Login" label for B2B), Wishlist (heart), Cart (bag with count) — right aligned
- Sticky: Yes (compact version on scroll — logo left, nav center, icons right)
- Mobile: Hamburger left, logo center, cart right

### Navigation
- Type: Mega menu on hover
- Background: White (#FFFFFF) with warm cream (#FAF7F2) featured section
- Levels: 2 deep (category → subcategory)
- Layout: 4 columns — 3 link columns + 1 featured image/promo column
- Font: DM Sans 500, 15px, deep olive
- Hover: Terracotta underline
- Special items: "New In" badge (gold), "Sale" badge (terracotta)
- Categories: Living Room, Bedroom, Dining, Lighting, Textiles, Accessories, Sale

### Product Card
- Image: 4:5 ratio, warm cream (#F0EBE3) background, subtle shadow on hover
- Hover: Second image crossfade + quick view overlay
- Brand: Hidden (single brand store)
- Title: Playfair Display 500, 17px, sentence case
- Subtitle: DM Sans 400, 14px, warm gray — material/variant info
- Price: DM Sans 600, 17px, charcoal | Sale: original strikethrough + terracotta sale price
- Stock: Small dot indicator (green=in stock, amber=low stock, red=out of stock)
- Rating: 5 small gold stars + review count in warm gray
- CTA: "Add to Bag" button appears on hover — terracotta bg, cream text, 4px radius
- Badge position: Top-left overlay
- Badges: "New" (olive bg), "Sale -XX%" (terracotta bg), "Trade Price" (gold bg), "Bestseller" (charcoal bg)
- Grid: 4 columns desktop, 3 tablet, 2 mobile

### Buttons
- Primary: bg(#C4774C) text(#FAF7F2) radius(4px) padding(14px 32px) — hover: darken 10%
- Secondary: border(2px #3D4F3D) text(#3D4F3D) radius(4px) padding(14px 32px) — hover: fill olive
- Tertiary/Ghost: text(#C4774C) underline on hover
- Large CTA: height(56px) font-size(16px) DM Sans 600 uppercase letter-spacing(1.5px)
- Small: height(40px) font-size(14px)
- Icon Button: 44px square, border(1px #E2DDD5), radius(4px)

### Footer
- Background: #2C2C2C (charcoal)
- Text: #FAF7F2 (warm cream), links: #C4A265 (gold) on hover
- Layout: 4 columns
  - Col 1: Logo + brand story blurb + social icons (Instagram, Pinterest, Facebook)
  - Col 2: Shop links (categories)
  - Col 3: Customer Service (shipping, returns, FAQ, contact, trade program)
  - Col 4: Newsletter signup — "Join the Aurelia Edit" with email input + terracotta submit
- Bottom bar: Copyright, payment icons, privacy/terms links
- Padding: 80px top, 40px bottom

### Trust Bar
- Position: Below header OR above footer
- Background: #F0EBE3 (warm beige)
- Layout: 4 items in a row, centered
- Items with icons:
  - "Free Shipping over kr 999" (truck icon)
  - "14-Day Returns" (refresh icon)
  - "Handpicked Quality" (star icon)
  - "Trade Discounts Available" (briefcase icon)
- Font: DM Sans 500, 14px, deep olive

### B2B-Specific Elements
- Trade Account Badge: Gold (#C4A265) "Trade" label next to account icon when logged in
- Trade Pricing: "Your Price: kr XXX" in gold below retail price on product cards
- Bulk Quantity Selector: Stepped quantity input with tiered pricing table
- Trade Login: Separate "Trade Account" link in top bar — dedicated login/register page
- Quick Order: CSV upload or SKU-based quick order form for trade customers
- Customer-Specific Pricing: "Logged in as [Company]" indicator in header

## Section Patterns

### Homepage Sections (top to bottom)
1. **Announcement Bar** — Deep olive bg, cream text, shipping promo or seasonal message
2. **Header** — As described above
3. **Hero Banner** — Full-width lifestyle image (living room scene), overlay text left-aligned, Playfair Display H1, CTA button
4. **Category Strip** — 4-6 circular or rounded-square category images with labels below
5. **Featured Collection** — Section title "The Spring Edit" + 4-column product grid (8 products, 2 rows)
6. **Split Banner** — 50/50 image + text block, warm beige bg, promoting Trade Program
7. **Bestsellers Carousel** — Horizontal scroll of product cards with arrows
8. **Brand Story Strip** — Full-width charcoal bg, cream text, "Our Philosophy" with lifestyle image
9. **Instagram Feed** — 6-column image grid from @aureliahome
10. **Newsletter Section** — Warm beige bg, "Join the Aurelia Edit" centered
11. **Trust Bar** — As described above
12. **Footer** — As described above

### Category Page Layout
- Hero: Category name (Playfair H1) + description + breadcrumbs on warm beige bg
- Sidebar Filters (left, 240px): Price range slider, Material checkboxes, Color swatches, Room type, Sort dropdown
- Grid: 3-column (with sidebar) or 4-column (no sidebar), 24px gap
- Pagination: Numbered with prev/next arrows, centered
- Results count: "Showing 1-24 of 96 products"

### Product Page Layout
- Breadcrumbs at top
- Left (55%): Image gallery — large main image + thumbnail strip below, lightbox on click
- Right (45%): Title (Playfair H2), subtitle, rating stars, price (retail + trade if logged in), color/variant swatches, quantity selector, "Add to Bag" primary CTA, "Add to Wishlist" secondary, shipping estimate, accordion: description/specs/care
- Below: Tabs — Full Description | Specifications | Reviews (with rating breakdown)
- Cross-sell: "Complete the Look" — 4-column product row
- Recently Viewed: Horizontal scroll strip

### Cart Page
- Header: "Your Bag (3 items)"
- Table: Product image (80x100), title, variant, price, quantity stepper, line total, remove X
- Right sidebar (sticky): Order summary — subtotal, shipping estimate, promo code input, total, "Proceed to Checkout" CTA
- Below cart: "You May Also Like" product row
- Trade customers see: bulk discount applied line, trade pricing column

### Checkout Page
- Clean 2-column layout
- Left (60%): Steps — Shipping Address form, Shipping Method radio, Payment (card form)
- Right (40%): Sticky order summary with product thumbnails, prices, total
- Express checkout: Vipps, Klarna buttons at top
- Guest checkout available, account creation optional

### My Account / Dashboard
- Left sidebar (240px): Avatar + name, navigation links (Dashboard, Orders, Addresses, Account Details, Wishlist, Trade Portal, Logout)
- Main area: Dashboard overview — recent orders, saved addresses summary, trade status
- Trade Portal tab: Quick order form, trade price list, credit status, order history with PO numbers

### Login / Register Page
- Split layout 50/50
- Left: "Welcome Back" — email + password login form, "Forgot Password" link, social login (Google)
- Right: "Create Account" — name, email, password form with toggle "Register as Trade Customer" that reveals company name, org number, trade reference fields
- Warm beige background, centered on page with max-width 960px
