# Zibbo Foods

## Brand

- **Name:** Zibbo Foods
- **Tagline:** "Goodness in Every Bite"
- **Product:** Premium Makhana (Fox Nuts) — launched
- **Positioning:** Healthy, clean, guilt-free snacking brand

## Legal Entity

- **Trade Name:** Jiwan Karyana Store
- **GSTIN:** 03BSKPG2293N1ZH
- **FSSAI:** 22126688000252
- **Address:** Railway Road, M/s Jiwan Karyana Store, Dhuri, Dhuri, Sangrur, Punjab – 148024

## Domains & Socials

- **Website:** zibbofoods.com / zibbofoods.in
- **Email:** zibbofoods@gmail.com
- **Instagram:** [@zibbofoods](https://instagram.com/zibbofoods)
- **WhatsApp:** +91 94642 68002

## Brand Colors

| Name         | Hex       | Usage                        |
|-------------|-----------|------------------------------|
| Dark Green  | `#1B5E20` | Footer, deep accents         |
| Mid Green   | `#2E7D32` | Primary brand, buttons, links|
| Leaf Green  | `#7CB342` | Accent highlights            |
| Pale Green  | `#E8F5E9` | Card borders, backgrounds    |
| Green BG    | `#F5F9F0` | Section backgrounds          |
| Orange      | `#F9A825` | CTA, badge, secondary accent |
| Orange Light| `#FFF8E1` | Warm background tints        |

- **Font:** Poppins (Google Fonts) — weights 300-800

## Product USPs

1. Naturally Nutritious
2. Light & Crunchy
3. Clean Snacking
4. Guilt Free
5. Plant Based
6. Rich in Fibre
7. Protein Source
8. No Preservatives

## Project Structure

```
zibbo/
├── index.html                 # Main page — products, hero, about, contact, checkout
├── why-makhana.html           # SEO content — health benefits, nutrition, snack comparison
├── terms.html                 # Terms & Conditions
├── privacy.html               # Privacy Policy
├── refund-policy.html         # Refund & Cancellation Policy
├── shipping-policy.html       # Shipping & Delivery Policy
├── css/style.css              # All styles (responsive, animations, patterns)
├── js/main.js                 # Nav, scroll, carousel, lightbox, cart, checkout, Cashfree
├── api/
│   ├── create-order.js        # Vercel serverless — creates Cashfree order (server-side price validation)
│   └── verify-payment.js      # Vercel serverless — verifies payment via Cashfree Get Order API
├── package.json               # Dependencies (cashfree-pg SDK for serverless functions)
├── assets/images/
│   ├── hero/                  # Legacy hero images (not currently used in carousel)
│   ├── products/
│   │   ├── red-standup/       # Makhana Mini Pack (100g) — 1-front.png, 2-back.png
│   │   ├── gold/              # Gold Makhana (250g) — 1-front.jpeg + gallery
│   │   ├── red-handle/        # Makhana Handle Pack (250g) — 1-front.png, 2-back.png
│   │   └── premium/           # Premium Makhana (250g) — 1-front.jpeg + gallery
│   ├── gift-hampers/          # Custom gift hamper images (cover, features, cover-portrait, bulk)
│   ├── zibbo-logo.jpeg        # Brand logo
│   ├── favicon-32.png         # Browser tab icon 32x32
│   ├── favicon-16.png         # Browser tab icon 16x16
│   ├── apple-touch-icon.png   # iOS home screen icon 180x180
│   └── amazon-button.png      # "Buy now on Amazon" button image (320x80 @2x)
├── sitemap.xml                # Sitemap for Google Search Console
├── robots.txt                 # Crawler directives + sitemap reference
├── .gitignore
├── CLAUDE.md                  # This file
└── README.md
```

### Product Image Pattern

Each product folder follows this structure:
- `1-front.png` or `1-front.jpeg` — Front pack image (main card image, also used in hero carousel for red packs)
- `2-back.png` — Back panel image (shown in lightbox gallery)
- `3-gallery.jpeg` to `6-gallery.jpeg` — Additional gallery/lightbox images (gold/premium only)

## Website Pages

### index.html (Main Page)

0. **Offer Bar** — Fixed top banner for time-limited offers (e.g. Diwali 10% OFF). Auto-hides after expiry date via JS date check. All offer elements use `.diwali-offer` class and `style="display:none"` default, JS reveals them if `new Date() < offerEnd`.
1. **Navbar** — Fixed top (shifts down 28px when offer bar active), logo + links (About, Products dropdown [Flavoured 250g Family Pack, Plain Makhana, Flavoured Box Packs, Custom Gift Hampers], Why Makhana, Contact) + "Shop Now" button, mobile hamburger with same links expanded
2. **Hero** — Diwali badge (or "Now Available" when no offer), keyword-rich H1 "Premium Makhana Delivered to You", subtitle with pricing, two CTAs ("Shop Now" primary, "WhatsApp" secondary), coupon code text, auto-rotating image carousel (all 4 pack images, 3s interval, click adds product to cart & scrolls to card)
3. **Flavoured Makhana — 250g Family Pack** — 9 flavoured makhana in 250g zip-lock pouches. 3 new flavours (Magic Masala, Smokey Barbeque, Lemon Chilli) shown first with gold "New" highlight, then 6 original flavours. Each has "Add to Cart" + "Buy now on Amazon" image button (orange pill, links to individual Amazon product page)
4. **Plain Makhana** — 4 product cards (Mini 100g, Gold 250g, Handle 250g, Premium 250g). Each has "Add to Cart" + "Buy now on Amazon" image button
5. **Flavoured Makhana — Box Packs** — 6 flavours (60-77g box packs). No "Add to Cart" — only "Buy on WhatsApp" button (green, links to WhatsApp with product name)
6. **Custom Gift Hampers** — 4-image gallery (2x2 grid, clickable lightbox), 4 feature cards (Your Mix, Natural Jute Bag, Your Logo, Bulk Orders), WhatsApp CTA (+91 97814 04190) + Email CTA for enquiries
7. **WhatsApp CTA Banner** — Secondary option for bulk/wholesale/gift hamper orders
8. **Reviews** — 4.9/5 rating badge, 3 customer review cards with order badges
9. **About** — 3 cards: Our Story, Our Mission, Made in India
10. **Why Zibbo** — 4 pillar cards with numbered headers and top-border hover effect
11. **FAQ** — 8 expandable accordion questions including gift hamper FAQs (also in JSON-LD FAQPage schema for Google)
12. **Contact** — 3 cards: WhatsApp (link), Email (link), Instagram (link)
13. **Footer** — Centered stacked layout: logo, nav links, policy links, social icons, FSSAI + GSTIN + address
14. **Sticky Cart Bar** — Fixed bottom, appears when items added, shows item count + subtotal + shipping + offer tag + Checkout button
15. **Checkout Modal** — Order summary → offer reminder with coupon code → address form (name, phone, email optional, address, city, state, pincode) → delivery estimate (3-7 days) → Cashfree payment → success/failure screen
16. **Floating WhatsApp button** — Fixed bottom-right, smaller on mobile, shifts up when cart bar visible

### why-makhana.html (SEO Content)

- What is Makhana (origin, GI tag, harvesting)
- Nutrition facts per 100g (styled table)
- 8 health benefit cards
- Makhana vs Chips vs Popcorn vs Almonds comparison table
- Flavoured Makhana — all 9 flavours now available (250g family pouches & box packs, also on Amazon)
- Shop CTA

### Policy Pages (terms, privacy, refund-policy, shipping-policy)

- Professional legal content specific to Zibbo Foods
- Required for payment gateway activation
- Consistent navbar/footer across all pages

## Products (SKUs)

### Flavoured Makhana — 250g Family Pouches (shown first on site)

| Flavour | SKU ID | Format | Weight | MRP | Selling |
|---------|--------|--------|--------|-----|---------|
| Peri Peri | peri-peri-250g | Zip-lock standup pouch | 250g | ₹649 | ₹299 |
| Cream & Onion | cream-onion-250g | Zip-lock standup pouch | 250g | ₹649 | ₹299 |
| Cheddar Cheese | cheddar-cheese-250g | Zip-lock standup pouch | 250g | ₹649 | ₹299 |
| Tangy Tomato | tangy-tomato-250g | Zip-lock standup pouch | 250g | ₹649 | ₹299 |
| Minty Pudina | minty-pudina-250g | Zip-lock standup pouch | 250g | ₹649 | ₹299 |
| Himalayan Salt | himalayan-salt-250g | Zip-lock standup pouch | 250g | ₹649 | ₹299 |
| Magic Masala | magic-masala-250g | Zip-lock standup pouch | 250g | ₹649 | ₹299 |
| Smokey Barbeque | smokey-barbeque-250g | Zip-lock standup pouch | 250g | ₹649 | ₹299 |
| Lemon Chilli | lemon-chilli-250g | Zip-lock standup pouch | 250g | ₹649 | ₹299 |

All 250g pouches have "Add to Cart" + "Buy on Amazon" buttons.

### Plain Makhana

| Pack | Name | Format | Weight | MRP | Selling | Grade |
|------|------|--------|--------|-----|---------|-------|
| Red Mini | Makhana Mini Pack | Zip-lock standup pouch | 100g | ₹299 | ₹149 | Regular |
| Gold | Gold Makhana | Zip-lock standup pouch | 250g | ₹699 | ₹349 | Jumbo, handpicked |
| Red Handle | Makhana Handle Pack | Handle packet | 250g | ₹600 | ₹299 | Regular |
| Premium | Premium Makhana | Zip-lock standup pouch | 250g | ₹899 | ₹399 | Largest, most premium, handpicked |

All plain makhana have "Add to Cart" + "Buy on Amazon" buttons.

### Flavoured Makhana — Box Packs (60-77g, WhatsApp-only buy)

| Flavour | SKU ID | Format | Weight | MRP | Selling |
|---------|--------|--------|--------|-----|---------|
| Peri Peri | peri-peri-70g | Box pack | 60-77g | ₹299 | ₹189 |
| Cream & Onion | cream-onion-70g | Box pack | 60-77g | ₹299 | ₹189 |
| Cheddar Cheese | cheddar-cheese-70g | Box pack | 60-77g | ₹299 | ₹189 |
| Tangy Tomato | tangy-tomato-70g | Box pack | 60-77g | ₹299 | ₹189 |
| Minty Pudina | minty-pudina-70g | Box pack | 60-77g | ₹299 | ₹189 |
| Himalayan Salt | himalayan-salt-70g | Box pack | 60-77g | ₹299 | ₹189 |

Box packs have "Buy on WhatsApp" button only — no Add to Cart or online checkout.

### Amazon Product Links

All 250g pouches and plain makhana are available on Amazon with individual product pages.

### Custom Gift Hampers (Enquiry-based, not online checkout)

- **Format:** Natural jute bag with lace trim & clear window, 2/3/4 flavoured makhana jars
- **Customisation:** Custom sticker with company logo, name, or personalised message
- **Use cases:** Corporate gifting, Diwali hampers, wedding favours, festive gifts, employee welcome kits
- **Contact:** WhatsApp +91 97814 04190 / Email zibbofoods@gmail.com
- **Images:** `assets/images/gift-hampers/` (cover.jpg, features.jpg, cover-portrait.jpg, bulk.jpg)

## Shipping & Returns

- **Shipping:** Free above ₹500, flat ₹50 below. All-India. 3-5 to 5-7 days based on partner/pincode.
- **Returns:** Only for genuine issues (damaged/defective/wrong items). 7-day window. Photos required within 48 hours. Refund to original payment method in 5-7 business days.

## Checkout & Payments

### Flow
1. User adds items via "Add to Cart" buttons on product cards
2. Sticky cart bar shows at bottom with item count, subtotal, shipping
3. "Checkout" opens modal with order summary + address form
4. Form submit → `api/create-order.js` creates Cashfree order (server-side price validation)
5. Cashfree checkout opens (redirect mode — UPI, cards, wallets, netbanking)
6. On return → `api/verify-payment.js` fetches order status from Cashfree API
7. Redirects back to site with success/failure → modal shown

### Cashfree Setup (env vars on Vercel)
- `CASHFREE_APP_ID` — from Cashfree dashboard (Developers → API Keys)
- `CASHFREE_SECRET_KEY` — from Cashfree dashboard
- `CASHFREE_ENV` — `SANDBOX` for testing, `PRODUCTION` for live

### Offers / Coupons
- Coupons are configured in Cashfree dashboard (not in our code)
- Site shows offer banners with coupon code — user applies it on Cashfree payment page
- Time-limited offers use JS date check: all elements with `.diwali-offer` class auto-show/hide
- When offer expires, "Now Available" badge shows instead, navbar reverts to top position

### Order Management
- All orders visible in Cashfree Dashboard with customer details in order notes/tags
- Cashfree sends email notification on each successful payment
- Manual fulfilment: check dashboard/email → pack → ship → WhatsApp tracking to customer

## Coming Soon

### Future Products
- Royal Medley (mix of makhana, seeds, dry fruits)
- Roasted & salted cashews and almonds

## Deployment

- **Hosting:** Vercel (free tier) connected to GitHub repo
- **GitHub repo:** github.com/nakulGoyal19/zibbo
- Static site + Vercel serverless functions (api/ directory)
- Vercel auto-detects `api/*.js` as serverless functions

## Tech Stack

- Vanilla HTML5 / CSS3 / JavaScript (no frameworks)
- Cashfree JS SDK (client-side checkout)
- Cashfree REST API (server-side order creation & verification)
- Vercel Serverless Functions (Node.js)
- Google Fonts (Poppins)
- SVG icons (inline, no external icon library)
- CSS-only decorative patterns (dots, circles, leaf SVG, radial gradients)
- IntersectionObserver for scroll animations
- `<picture>` elements for responsive images

## Features

- Auto-scroll from hero to products after 2.5s (cancelled if user interacts)
- Time-limited offer banners with auto-expiry (JS date check, `.diwali-offer` class pattern)
- Hero image carousel (all 4 pack images, 3s auto-rotate, crossfade, click to add & scroll)
- Product image lightbox with keyboard/touch/swipe navigation
- 4-column portrait product grid (2-col tablet, 1-col mobile)
- Add to Cart → qty picker transformation (250g pouches + plain makhana)
- "Buy now on Amazon" image button (orange pill, `assets/images/amazon-button.png`) on 250g pouches + plain makhana (links to individual Amazon product pages)
- "Buy on WhatsApp" green button on box packs (no online checkout for box packs)
- Sticky cart bar with live totals, shipping calculation, and offer tag
- Checkout modal with offer reminder, address form + Cashfree payment
- Customer reviews section with rating badge
- FAQ accordion section (also in JSON-LD for Google rich results)
- Scroll-triggered fade-in animations with staggered timing
- Active nav link highlighting on scroll
- Mobile-responsive hamburger menu
- Full-screen checkout modal on mobile
- SEO: JSON-LD structured data (LocalBusiness, 4x Product, FAQPage), sitemap.xml, robots.txt

## Development

```bash
# Run locally
python3 -m http.server 8080
# Open http://localhost:8080

# Note: Cashfree checkout and API calls won't work locally
# (serverless functions only run on Vercel). Test with Cashfree sandbox keys after deploy.
```
