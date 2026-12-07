# Vynoox — Wholesale Leather Jackets & Bags

Static wholesale e-commerce website for **Vynoox**: vegan leather jackets, blazers, and laptop bags sold in bundles of 5 or 10.

---

## Features

| Feature | Description |
|--------|-------------|
| Home | All 6 products listed, collections, pricing tiers, FAQ |
| Shop | Filter by Women / Men / Bags |
| Product pages | Gallery, detailed description, colour, **size picker**, bundle 5/10, add to cart |
| Cart | Side drawer, quantity controls, subtotal, localStorage |
| Checkout | Full form: name, email, phone, company, shipping & billing address, order notes |
| Contact | Quote request form (cart items auto-filled) |
| About | Brand story, values, how ordering works |
| Policies | Privacy, Terms, Refunds & returns, Shipping & fulfilment |
| Logo | Official Vynoox wordmark in header (dark) and footer (light) |

---

## Pages

```
index.html       → Home
shop.html        → Full catalogue + category tabs
product.html     → Single product (?id=1 … 6)
checkout.html    → Order form + summary
contact.html     → Bulk quote form
about.html       → About us
privacy.html     → Privacy policy
terms.html       → Terms & conditions
refund.html      → Refund & returns
shipping.html    → Shipping & fulfilment (FedEx, UPS, times)
```

---

## Products (6 styles)

1. **Women’s Oversized Faux Leather Blazer** — Black, Brown, Jet, Onyx  
2. **Women’s Blazer Bomber (12 colours)** — Beige, Black, Brown, Pink, Burgundy, and more  
3. **Men’s Zip-Up Relaxed Jacket** — Chicory Coffee, Khaki, Black, Green Brown, Coffee  
4. **Men’s Vintage Bomber** — Faded Black, Black  
5. **Men’s Collared Bomber** — Red, Black, Blue, Brown, Dark Grey, Green  
6. **Laptop Briefcase** — Black, Brown · 15.6" & 17.3"

All sold as **Pack of 5** or **Pack of 10** only. Per-piece price × pack size = bundle total.

---

## How to run

No build step. Open in a browser:

1. Unzip the project  
2. Open `index.html` (or serve the folder with any static server)

Optional local server:

```bash
# Python
python3 -m http.server 8080

# Node
npx serve .
```

Then visit `http://localhost:8080`

---

## Project structure

```
vynoox-website/
├── index.html
├── shop.html
├── product.html
├── checkout.html
├── contact.html
├── about.html
├── privacy.html
├── terms.html
├── refund.html
├── shipping.html
├── app.js              # Products, cart, UI logic
├── style.css           # Full site styles
├── README.md
└── images/
    ├── logo-header.png # Header logo (black)
    ├── logo-footer.png # Footer logo (white)
    ├── logo-full.png
    └── vynoox-01.jpg … vynoox-18.jpg
```

---

## Cart & checkout flow

1. Choose colour, **size**, and pack (5 or 10) on a product page  
2. Add to cart → side drawer opens  
3. **Proceed to checkout**  
4. Fill contact + shipping (and optional billing) details  
5. Submit → opens email to `support@vynoox.com` with order summary  

Cart is stored in `localStorage` (`vx_cart`) so it survives page reloads.

Payment is handled offline via your **merchant account** after you confirm the order.

---

## Shipping (summary)

- Processing: **2–5 business days** after payment  
- Carriers: **FedEx**, **UPS** (and regional partners when needed)  
- Typical transit: US 2–7 days · Canada 4–10 · UK/EU 5–12 · other international 7–21  
- Tracking emailed when the package ships  

Full details: `shipping.html`

---

## Tech

- Pure **HTML / CSS / JavaScript** (no framework)  
- Responsive layout  
- Google Font: Bricolage Grotesque  
- Cart via `localStorage`  
- Forms submit via `mailto:` (no backend required)

---

## Contact

**Email:** support@vynoox.com  

© 2026 Vynoox. All rights reserved.
