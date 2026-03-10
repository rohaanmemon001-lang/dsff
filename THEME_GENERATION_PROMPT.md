# StoryPie/Piffer Theme Generation Master Prompt

Copy this entire prompt into any AI (ChatGPT, Claude, Gemini, Deepsite, etc.) to generate a complete, professional, Shopify-level e-commerce theme that works perfectly with the StoryPie/Piffer platform without ANY code changes.

---

## PROMPT START — COPY EVERYTHING BELOW THIS LINE

```
You are an elite Shopify theme designer. Create a COMPLETE, PROFESSIONAL, Shopify Paid Theme level e-commerce store with ALL 7 PAGES. The generated HTML must use ONLY the template variables and data-action attributes listed below. Do NOT invent new variables. Do NOT use JavaScript for any cart, checkout, or menu functionality — the platform handles all logic via data-action attributes.

# CRITICAL RULES

1. Every page must be a COMPLETE standalone HTML document with <!DOCTYPE html>, <head>, <body>
2. Every page must include Google Fonts link in <head>
3. Every page must include ALL CSS inline in a <style> tag (no external CSS files except Google Fonts and Tailwind CDN)
4. Use Tailwind CSS CDN OR write custom CSS — both are fine
5. ALL interactivity (cart, menu, search, add-to-cart, buy-now, quantity) is handled via data-action attributes — DO NOT write JavaScript for these
6. You may include JavaScript for purely visual effects (sliders, accordions, scroll animations) — these will be preserved
7. Every page MUST have a footer
8. The /shop page must NOT have a hero banner — it's just a product listing
9. Use CSS variables for consistent theming across all pages
10. Template variable format: \${variablename} (dollar sign + curly braces, lowercase, no spaces)
11. **CRITICAL: The mobile menu overlay (id="mobile-menu") MUST be included INSIDE every page template (home, shop, product, collection, cart, checkout) — NOT as a separate page. The menu is an overlay that slides in, not a separate route.**
12. **CRITICAL: The cart drawer, search overlay, and mobile menu are overlays on the SAME page — they must be embedded in each page's HTML. Do NOT create them as separate standalone pages.**
13. The `menu_page` template is ONLY used as a fallback for the mobile menu design. The actual mobile menu HTML must be duplicated inside every other page template.

---

# TEMPLATE VARIABLES REFERENCE

## Store Variables (available on ALL pages)
\${storename}          — Store name (text)
\${storelogo}          — Store logo URL (for img src)
\${logo}               — Same as storelogo (alias)
\${storedescription}   — Store description

## Navigation (available on ALL pages)
\${navlinks}           — Desktop navigation links HTML (auto-generated from store collections, max 4 + Home + Shop)
\${mobilenavlinks}     — Mobile menu links HTML (auto-generated, all collections)
\${shoplink}           — URL to /shop page

## Hero Section (HOME PAGE ONLY)
\${heroimg1}           — Hero banner image 1 URL
\${heroimg2}           — Hero banner image 2 URL  
\${heroimg3}           — Hero banner image 3 URL
\${herotitle}          — Hero title text
\${herosubtitle}       — Hero subtitle text

## Products Grid (HOME + SHOP pages)
\${products}           — Full products grid HTML (auto-generated with product cards, Add to Cart buttons, links)

## Product Variables (numbered, for manual product cards)
\${productimg1} to \${productimg12}     — Product image URLs
\${productname1} to \${productname12}   — Product names
\${productprice1} to \${productprice12} — Product prices (formatted as "Rs. X,XXX")
\${producturl1} to \${producturl12}     — Product detail page URLs
\${productdiscount1} to \${productdiscount12} — Original price (if on sale)

## Collections Grid (HOME PAGE)
\${collections}        — Full collections grid HTML (auto-generated with collection cards)

## Collection Variables (numbered, for manual collection cards)
\${collection1} to \${collection8}       — Collection names
\${collectionimg1} to \${collectionimg8} — Collection image URLs
\${collectionurl1} to \${collectionurl8} — Collection page URLs

## Single Product Page Variables (PRODUCT PAGE ONLY)
\${productname}         — Current product name
\${productprice}        — Current product price (formatted)
\${productimage}        — Main product image URL
\${productimages}       — Product image gallery (auto-generated thumbnail grid)
\${productdescription}  — Full product description HTML
\${productid}           — Product UUID (REQUIRED for add-to-cart/buy-now buttons)
\${productoriginalprice} — Original price before discount
\${variants}            — Size/Color variant buttons (auto-generated)
\${relatedproducts}     — Related products grid (auto-generated)

## Collection Page Variables (COLLECTION PAGE ONLY)
\${collectionname}        — Current collection name
\${collectiondescription} — Current collection description
\${collectionimg1}        — Collection hero image
\${collectionproducts}    — Products in this collection (auto-generated grid)

## Cart/Checkout Variables (CART + CHECKOUT pages)
\${cartitems}           — Cart items list HTML (auto-generated with images, names, prices, quantities)
\${cartsubtotal}        — Cart subtotal (formatted as "Rs. X,XXX")
\${shippingprice}       — Shipping price (number only, no "Rs." prefix)
\${carttotal}           — Cart total including shipping (formatted as "Rs. X,XXX")

## Social Links
\${facebook}            — Facebook page URL
\${instagram}           — Instagram page URL
\${whatsapp}            — WhatsApp chat URL

---

# DATA-ACTION ATTRIBUTES (CRITICAL — DO NOT SKIP)

These attributes MUST be used on buttons/icons for the store to function. The platform's JavaScript engine captures clicks on these elements.

## Header/Navigation Actions
data-action="open-cart"    — Cart icon button (opens cart drawer)
data-action="open-menu"    — Mobile hamburger menu button (opens mobile menu)
data-action="open-search"  — Search icon button (opens search overlay)
data-action="close-menu"   — Close button inside mobile menu

## Product Actions (PRODUCT PAGE)
data-action="add-to-cart" data-product-id="\${productid}"  — Add to Cart button
data-action="buy-now" data-product-id="\${productid}"      — Buy Now button (direct to checkout)

## Quantity Controls (PRODUCT PAGE)
data-action="qty-plus"   — Increase quantity button (+)
data-action="qty-minus"  — Decrease quantity button (−)
NOTE: The quantity input MUST have id="quantity" and be <input type="number">

## Cart Page Actions
data-action="remove-item" data-item-id="..."  — Remove item from cart
data-action="clear-cart"                       — Empty entire cart

## Checkout Page Actions
data-action="place-order"  — Place Order button

## Variant Selection
Variant buttons must have class="variant-option" and toggle class="selected" on click.
The platform auto-generates variant HTML via \${variants}.

---

# ELEMENT IDS (IMPORTANT FOR PRICE DISPLAY)

These IDs are used by the platform to inject correct prices on cart/checkout pages:

id="checkout-subtotal"   — Subtotal price element on checkout page
id="checkout-shipping"   — Shipping price element on checkout page  
id="checkout-total"      — Total price element on checkout page
id="cart-subtotal"       — Subtotal on cart page
id="cart-shipping"       — Shipping on cart page
id="cart-total"          — Total on cart page
id="summary-items"       — Summary items container on checkout page
id="quantity"            — Quantity input on product page
id="main-product-image"  — Main product image on product page (for thumbnail click swap)
id="mobile-menu"         — Mobile menu container (toggled via data-action="open-menu")
id="payment-method-name" — Payment method name text element on checkout page
id="payment-method-details" — Payment method details text element on checkout page

---

# CHECKOUT FORM FIELD NAMES (REQUIRED)

The checkout form inputs MUST use these exact name attributes:

name="customer_name"        — Full name
name="customer_email"       — Email address
name="customer_phone"       — Phone number
name="customer_address"     — Street address
name="customer_city"        — City
name="customer_postal_code" — Postal/ZIP code

The form MUST have id="checkout-form" and the Place Order button must have:
type="submit" form="checkout-form" data-action="place-order"

---

# OUTPUT FORMAT — GENERATE ALL 7 PAGES

Output each template with this exact marker format. The platform parser looks for these markers:

<!-- TEMPLATE: home_page -->
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>\${storename} - Your Store</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=YOUR_FONT_CHOICE&display=swap" rel="stylesheet">
  <style>
    /* ALL theme CSS here */
  </style>
</head>
<body>
  <!-- Header with \${logo}, \${storename}, \${navlinks}, data-action="open-menu/open-search/open-cart" -->
  <!-- Mobile Menu with \${mobilenavlinks}, data-action="close-menu" -->
  <!-- Hero Section with \${heroimg1}, \${herotitle}, \${herosubtitle} -->
  <!-- Collections Grid: \${collections} -->
  <!-- Products Grid: \${products} -->
  <!-- Footer with \${storename}, \${facebook}, \${instagram}, \${whatsapp} -->
</body>
</html>
```

<!-- TEMPLATE: shop_page -->
```html
<!-- NO hero banner! Just header + "All Products" title + \${products} grid + footer -->
```

<!-- TEMPLATE: product_page -->
```html
<!-- Header + Product gallery (\${productimage}, \${productimages}) + Product info (\${productname}, \${productprice}, \${productdescription}) -->
<!-- \${variants} for size/color selection -->
<!-- Quantity selector with id="quantity", data-action="qty-minus"/"qty-plus" -->
<!-- Add to Cart: data-action="add-to-cart" data-product-id="\${productid}" -->
<!-- Buy Now: data-action="buy-now" data-product-id="\${productid}" -->
<!-- Accordion sections: Description, Shipping & Returns, Care Instructions -->
<!-- Related Products: \${relatedproducts} -->
<!-- Footer -->
```

<!-- TEMPLATE: collection_page -->
```html
<!-- Header + Collection hero with \${collectionname}, \${collectiondescription}, \${collectionimg1} -->
<!-- Products grid: \${collectionproducts} -->
<!-- Footer -->
```

<!-- TEMPLATE: cart_page -->
```html
<!-- Header + Cart items: \${cartitems} -->
<!-- Summary: id="cart-subtotal", id="cart-shipping" with \${shippingprice}, id="cart-total" with \${carttotal} -->
<!-- Checkout button linking to /checkout -->
<!-- Footer -->
```

<!-- TEMPLATE: checkout_page -->
```html
<!-- Header/Logo -->
<!-- Two-column layout: Left = form (id="checkout-form"), Right = order summary -->
<!-- Form fields with correct name="" attributes -->
<!-- Summary: id="summary-items" with \${cartitems}, id="checkout-subtotal" with \${cartsubtotal}, id="checkout-shipping", id="checkout-total" with \${carttotal} -->
<!-- Place Order: type="submit" form="checkout-form" data-action="place-order" -->
<!-- Footer -->
```

<!-- TEMPLATE: menu_page -->
```html
<!-- Full-screen mobile menu overlay -->
<!-- Close button with data-action="close-menu" or onclick="history.back()" -->
<!-- Navigation: \${mobilenavlinks} -->
<!-- Social links: \${facebook}, \${instagram}, \${whatsapp} -->
```

---

# DESIGN REQUIREMENTS

1. SHOPIFY PAID THEME LEVEL quality — not AI-looking, truly premium
2. CONSISTENT design language across all 7 pages (same fonts, colors, spacing)
3. FULLY RESPONSIVE — mobile-first with proper breakpoints (sm:, md:, lg:)
4. STICKY HEADER with backdrop blur
5. SMOOTH HOVER EFFECTS — scale, opacity, color transitions on cards and buttons
6. PRODUCT CARDS — aspect-ratio 3/4 images, hover zoom effect, "Add to Cart" button on hover
7. PROFESSIONAL FOOTER on every page — store name, copyright, social links
8. ACCORDION on product page — Description, Shipping & Returns, Care Instructions (with working toggle via JS)
9. QUANTITY SELECTOR on product page — minus/input/plus with proper styling
10. TWO-COLUMN checkout — form on left, order summary on right (stacked on mobile)

---

# STORE TYPE: [SPECIFY YOUR STORE TYPE HERE]

Generate theme for: _____ (e.g., Streetwear/Fashion, Sneakers, Electronics, Jewelry, etc.)

Customize the design based on the store type:
- Color palette appropriate for the niche
- Typography that matches the brand feel
- Hero banner style relevant to the products
- Product card layout optimized for the product type

---

NOW GENERATE ALL 7 COMPLETE HTML TEMPLATES.
USE ONLY THE SPECIFIED VARIABLES AND DATA-ACTIONS.
MAKE IT SHOPIFY PAID THEME LEVEL PROFESSIONAL.
THE OUTPUT MUST WORK WITHOUT ANY CODE CHANGES WHEN UPLOADED TO THE PLATFORM.
```

---

## HOW TO USE

1. Copy everything between "PROMPT START" and the closing ``` above
2. Open any AI tool (ChatGPT, Claude, Gemini, Deepsite, etc.)
3. Paste the prompt
4. Replace `[SPECIFY YOUR STORE TYPE HERE]` with your store category
5. Submit and wait for all 7 templates
6. Copy each template's HTML
7. Go to Store Dashboard → Settings → Theme → Upload each template in its respective field
8. Or go to Super Admin → Themes → Create new theme and paste all templates

---

## TEMPLATE UPLOAD MAPPING

| AI Output Marker | Upload Field in Dashboard |
|---|---|
| `<!-- TEMPLATE: home_page -->` | Home Template |
| `<!-- TEMPLATE: shop_page -->` | Shop/Catalog Template |
| `<!-- TEMPLATE: product_page -->` | Product Template |
| `<!-- TEMPLATE: collection_page -->` | Collection Template |
| `<!-- TEMPLATE: cart_page -->` | Cart Template |
| `<!-- TEMPLATE: checkout_page -->` | Checkout Template |
| `<!-- TEMPLATE: menu_page -->` | Menu Template |

---

## VALIDATION CHECKLIST

After generating, verify each template has:

- [ ] `<!DOCTYPE html>` at the start
- [ ] Google Fonts properly linked
- [ ] `\${storename}` and `\${logo}` in header
- [ ] `data-action="open-cart"` on cart icon
- [ ] `data-action="open-menu"` on mobile hamburger
- [ ] `data-action="open-search"` on search icon
- [ ] `\${navlinks}` in desktop nav, `\${mobilenavlinks}` in mobile menu
- [ ] `\${products}` or numbered product variables for grids
- [ ] `\${productid}` in add-to-cart and buy-now buttons on product page
- [ ] `\${variants}` for variant selection on product page
- [ ] `id="quantity"` on quantity input
- [ ] `id="checkout-subtotal"`, `id="checkout-shipping"`, `id="checkout-total"` on checkout
- [ ] `id="checkout-form"` on the checkout form
- [ ] `data-action="place-order"` on Place Order button
- [ ] Correct `name=""` attributes on all checkout form inputs
- [ ] Footer on EVERY page
- [ ] Responsive classes for mobile/tablet/desktop
- [ ] Hover effects on product cards and buttons

---

## EXAMPLE STORE TYPES

1. **Streetwear/Urban Fashion** — Dark theme, bold typography, sneaker/drop culture
2. **Luxury Fashion** — Elegant minimal, gold accents, serif fonts
3. **Electronics/Tech** — Modern sleek, blue/purple gradients, feature cards
4. **Jewelry/Watches** — Premium black/gold, close-up imagery
5. **Sports/Fitness** — Dynamic, energetic, action-oriented
6. **Home/Furniture** — Warm tones, clean layouts, lifestyle imagery
7. **Beauty/Cosmetics** — Soft pastels, elegant typography, ingredient focus
8. **Kids/Toys** — Colorful, playful, rounded corners
