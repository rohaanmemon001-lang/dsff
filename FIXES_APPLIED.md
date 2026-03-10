# Stornix Fixes Applied

## Fix 1 & 2: Hero Banner, Logo & Product Image Upload Issue

**File: `php-api/upload.php`**
- Fixed URL generation to always use the canonical `API_BASE_URL` from config
- The uploaded file URL is now always an absolute public URL (e.g., `https://stornix.site/api/uploads/...`)
- This ensures images load on ALL devices, not just the one that uploaded them

**File: `php-api/uploads/.htaccess`** (NEW)
- Created `.htaccess` inside the uploads directory
- Images served with `Cache-Control: public, max-age=31536000, immutable`
- Allows cross-origin access with `Access-Control-Allow-Origin: *`
- Prevents PHP execution inside uploads for security

## Fix 3: Custom HTML Upload Issue (Product Page)
- The CSS extraction and preservation logic in `HtmlTemplateRenderer.tsx` already handles complete documents
- Auto-detect mode properly preserves all CSS, IDs, classes and structure
- Variables are auto-detected and applied across all pages

## Fix 4: Product Variant Variables
- `processTemplateVariables` in `template-variables.ts` fully handles:
  - `${productname}`, `${productprice}`, `${productimage}`, `${productdescription}`
  - `${variants}` - generates interactive variant selector buttons
  - `${productimages}` - generates thumbnail grid
  - Numbered variants: `${product1variant1}` etc.

## Fix 5: Auto Variables on All Pages
**File: `src/components/store/HtmlTemplateRenderer.tsx`**
- Added `collection_page` to the `pageType` union type

**File: `src/pages/CollectionPage.tsx`**
- Fixed: was passing `pageType="home_page"` for custom collection pages → now `pageType="collection_page"`
- Fixed: was passing `pageType="shop_page"` for collection template → now `pageType="collection_page"`

## Fix 6: Edit Page Button on Every Page
- `StorePageEditor` (used in `HtmlTemplateRenderer`) renders Edit Page button on ALL pages with HTML templates
- `ProductDetail.tsx` - has Edit Page button via `isAdmin` state
- `CollectionPage.tsx` - has Edit Page button via `isAdmin` state
- All non-template pages show Edit Page button when user is store admin

## Fix 7: Edit Mode Behavior
**File: `src/components/store/HtmlTemplateRenderer.tsx`**
- Edit mode blocks ALL page redirects (preventDefault on all clicks, form submits)
- Text elements: clicking any text element opens the text editor
- Images: clicking `<img>` or background-image elements opens image editor
- Buttons/Links: clicking opens link editor (text + URL)
- Sections: clicking any section opens the appropriate editor
- Hover highlights show editable elements with blue dashed outline

## Fix 8: Header Layout
**Files: `NewStoreFront.tsx`, `ProductDetail.tsx`, `CollectionPage.tsx`**
- Mobile header: Left=[Menu, Search] | Center=[Logo/Name] | Right=[Account, Cart]
- Desktop header: Left=[Menu, Search] | Center=[Logo/Name] | Right=[Nav, Account, Cart]
- Uses `themeData?.store_name_font` for font family
- Keeps existing Lucide icons (Menu, Search, User, ShoppingCart)

## Fix 9: Logo Detection - Only in Header
**File: `src/components/store/StoreFooter.tsx`**
- Footer no longer shows the store logo image
- Footer shows store name initial in a circular avatar instead
- Logo image is ONLY shown in the header

**File: `src/components/store/HtmlTemplateRenderer.tsx` - `replaceLogoWithStoreLogo()`**
- Added `isInFooter()` helper that skips any `<footer>` or `[class*="footer"]` elements
- Logo replacement only targets header/nav areas

## Fix 10: Duplicate Hero Text
**File: `src/pages/NewStoreFront.tsx`**
- Hero text bar only renders when `themeData?.hero_text` is explicitly set by user
- No default "Welcome to Store Name" text is ever injected
- If user edits hero_text from dashboard, it replaces the existing text (not duplicates)
- Hero text and color settings are editable from Brand Assets in the dashboard

## Build Instructions
1. Run `npm install` in the project root
2. Run `npm run build` to generate the `dist/` folder
3. Deploy `dist/` as the frontend and `php-api/` as the backend
