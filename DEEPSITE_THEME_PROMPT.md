# Deepsite Premium Theme Generation Prompt

Copy this entire prompt into Deepsite AI to generate a complete, professional, Shopify-level e-commerce theme for the StoryPie platform.

---

## PROMPT TO COPY:

```
You are an elite Shopify theme designer. Create a COMPLETE, PROFESSIONAL, Shopify Paid Theme level e-commerce store with ALL 7 PAGES.

# IMPORTANT: DATABASE TABLE STRUCTURE

Orders will be saved in the following MySQL tables (this information is for context - you MUST use the variables provided):

## stores table
- id (UUID)
- store_name, store_url, logo_url
- theme_settings (JSON), html_templates (JSON)

## products table  
- id (UUID), store_id
- name, slug, description
- price, original_price, sale_price
- image_url, images (JSON array)
- variants (JSON - sizes, colors)
- stock, is_active

## collections table
- id (UUID), store_id
- name, description, image_url, is_active

## orders table
- id (UUID), store_id
- order_number (auto-increment per store)
- customer_name, customer_email, customer_phone
- customer_address, customer_city, customer_postal_code
- total_amount, status (pending/processing/shipped/delivered/cancelled)

## order_items table
- id, order_id, product_id
- quantity, price, variant_info (JSON)

---

# VALID TEMPLATE VARIABLES (USE EXACTLY AS SHOWN)

## Store Variables
${storename} - Store name
${storelogo} - Store logo URL
${storedescription} - Store description

## Navigation
${navlinks} - Desktop navigation links (automatically generated)
${mobilenavlinks} - Mobile menu links
${shoplink} - Link to /shop page

## Products (numbered 1-12 for grids)
${productimg1} to ${productimg12} - Product image URLs
${productname1} to ${productname12} - Product names
${productprice1} to ${productprice12} - Product prices (formatted)
${producturl1} to ${producturl12} - Product detail page URLs

## Collections (numbered 1-8)
${collection1} to ${collection8} - Collection names
${collectionimg1} to ${collectionimg8} - Collection images
${collectionurl1} to ${collectionurl8} - Collection page URLs

## Hero/Banner
${heroimg1}, ${heroimg2} - Hero banner images (from dashboard settings)
${herotitle} - Hero title
${herosubtitle} - Hero subtitle

## Single Product Page Variables
${productname} - Current product name
${productprice} - Current product price
${productimage} - Main product image
${productimages} - Product gallery (generates image grid)
${productdescription} - Full product description
${productid} - Product UUID (for cart/order)
${variants} - Size/Color variant buttons (auto-generated)
${relatedproducts} - Related products grid

## Cart Page Variables
${cartitems} - Cart items list (auto-generated)
${cartsubtotal} - Cart subtotal
${carttotal} - Cart total with shipping

---

# REQUIRED DATA-ACTION ATTRIBUTES (CRITICAL FOR FUNCTIONALITY)

These attributes MUST be used on buttons/icons for the store to function:

## Header/Navigation
data-action="open-cart" - Cart icon (opens cart drawer)
data-action="open-menu" - Mobile hamburger menu
data-action="open-search" - Search icon

## Product Actions
data-action="add-to-cart" data-product-id="${productid}" - Add to cart button
data-action="buy-now" data-product-id="${productid}" - Buy now (direct checkout)

## Quantity Controls
data-action="qty-plus" - Increase quantity (+)
data-action="qty-minus" - Decrease quantity (-)

## Cart Actions
data-action="remove-item" data-item-id="..." - Remove from cart
data-action="clear-cart" - Empty cart

---

# OUTPUT FORMAT (GENERATE ALL 7 PAGES)

You MUST generate complete, valid HTML for ALL 7 templates in this EXACT format:

<!-- TEMPLATE: home_page -->
```html
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<script src="https://cdn.tailwindcss.com"></script>
<link href="https://fonts.googleapis.com/css2?family=YOUR_FONT&display=swap" rel="stylesheet">
<style>*{font-family:'YOUR_FONT',sans-serif}</style>
</head>
<body>
<!-- FULL HOME PAGE HTML HERE -->
<!-- Include: Header, Hero Banner, Featured Products Grid, Collections Grid, Footer -->
</body>
</html>
```

<!-- TEMPLATE: shop_page -->
```html
<!-- Full shop/catalog page with product grid -->
```

<!-- TEMPLATE: product_page -->
```html
<!-- Full product detail page with images, variants, add to cart, related products -->
```

<!-- TEMPLATE: collection_page -->
```html
<!-- Collection page showing products in that collection -->
```

<!-- TEMPLATE: cart_page -->
```html
<!-- Cart page with items, quantities, totals -->
```

<!-- TEMPLATE: checkout_page -->
```html
<!-- Checkout form with customer details and order summary -->
```

<!-- TEMPLATE: menu_page -->
```html
<!-- Mobile menu drawer HTML -->
```

---

# DESIGN REQUIREMENTS

1. PROFESSIONAL SHOPIFY PAID THEME LEVEL - Not AI-looking, truly premium design
2. DARK/LUXURY THEME - Black background (#000000), white text (#ffffff), gold accents (#c9a962)
3. MODERN TYPOGRAPHY - Use premium Google Fonts (Space Grotesk, Inter, Poppins, etc.)
4. SMOOTH HOVER EFFECTS - Scale, opacity, color transitions
5. FULLY RESPONSIVE - Mobile-first design with proper breakpoints
6. STICKY HEADER - With blur backdrop
7. HERO SECTION - Full-viewport with gradient overlay
8. PRODUCT CARDS - Aspect-square images, hover zoom effect
9. COLLECTION CARDS - Image with gradient overlay and title
10. PROFESSIONAL FOOTER - With store logo, copyright

---

# STORE TYPE: [USER SHOULD SPECIFY]

Generate theme for: _____ (e.g., Fashion/Clothing, Sneakers/Shoes, Electronics, Jewelry, etc.)

Include category-appropriate:
- Product grid layouts
- Hero banner style
- Collection categories
- Footer links
- Trust badges

---

NOW GENERATE ALL 7 COMPLETE HTML TEMPLATES WITH THE EXACT FORMAT SHOWN ABOVE.
USE ONLY THE SPECIFIED VARIABLES AND DATA-ACTIONS.
MAKE IT SHOPIFY PAID THEME LEVEL PROFESSIONAL.
```

---

## HOW TO USE THIS PROMPT

1. Copy the entire prompt above (from "You are an elite..." to the end)
2. Open Deepsite AI
3. Paste the prompt
4. At the bottom where it says "[USER SHOULD SPECIFY]", replace with your store type:
   - Fashion/Streetwear
   - Sneakers/Shoes
   - Electronics/Tech
   - Jewelry/Accessories
   - Home/Furniture
   - etc.
5. Submit and let Deepsite generate all 7 templates
6. Copy each template (between the ```html and ```) 
7. Go to Super Admin → Themes tab → Upload each template in its respective field

---

## TEMPLATE KEY MAPPING

When uploading to Super Admin or store settings:

| Deepsite Output | Upload Field |
|-----------------|--------------|
| home_page | Home Template |
| shop_page | Shop/Catalog Template |
| product_page | Product Template |
| collection_page | Collection Template |
| cart_page | Cart Template |
| checkout_page | Checkout Template |
| menu_page | Menu/Navigation Template |

---

## QUICK VALIDATION CHECKLIST

After generating, verify each template has:

- [ ] `<!DOCTYPE html>` at the start
- [ ] Tailwind CSS CDN included
- [ ] Google Fonts properly linked
- [ ] ${storename}, ${storelogo} used in header
- [ ] data-action="open-cart" on cart icon
- [ ] data-action="open-menu" on mobile menu icon
- [ ] ${productimg1}, ${productname1}, etc. for product grids
- [ ] ${productid} in add-to-cart/buy-now buttons
- [ ] ${variants} for size/color selection on product page
- [ ] Responsive classes (sm:, md:, lg:)
- [ ] Hover effects (hover:scale-105, group-hover:, etc.)

---

## EXAMPLE STORE TYPES TO REQUEST

1. **Streetwear/Urban Fashion**
   - Dark theme, bold typography
   - Sneaker-focused layouts
   - Hype/drop culture aesthetic

2. **Luxury Fashion/Accessories**
   - Elegant, minimal design
   - Gold accents
   - High-end product presentation

3. **Electronics/Tech**
   - Modern, sleek design
   - Blue/purple gradients
   - Feature-focused product cards

4. **Jewelry/Watches**
   - Premium black/gold theme
   - Close-up product imagery
   - Luxury brand feel

5. **Sports/Fitness**
   - Dynamic, energetic design
   - Action-oriented imagery
   - Performance-focused messaging
