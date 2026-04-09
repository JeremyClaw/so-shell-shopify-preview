# So Shell Shopify Rebuild Starter

This folder contains a Shopify-ready starter rebuild of the public-facing So Shell homepage based on the currently live site at https://www.so-shell.com/.

## What I found

The current site is **Webflow-rendered**, not a bespoke headless frontend. It includes:
- Webflow publish markup and CSS bundles
- Shopify shop references
- a `shopyflow_auto_install` script

So the current stack appears to be **Webflow + Shopify/Shopyflow integration**, rather than a pure native Shopify theme.

## What is included

- `layout/theme.liquid` — minimal theme layout
- `templates/index.json` — homepage assembly
- reusable homepage sections:
  - `announcement-bar`
  - `site-header`
  - `home-hero`
  - `collection-feature`
  - `spotlight-banner`
  - `editorial-panel`
  - `newsletter-panel`
  - `site-footer`
- `assets/base.css` — styling to approximate the current So Shell visual direction

## What this rebuild does

- Recreates the homepage structure in native Shopify section architecture
- Uses Shopify collections/products instead of Webflow CMS + Shopyflow widgets
- Gives you a clean starting point to plug into Shopify directly

## What still needs manual Shopify setup

1. Upload this into a Shopify theme (or merge into an existing custom theme)
2. Create/confirm these collections:
   - rings
   - earrings
   - pendants
   - chains
3. Create/confirm these pages:
   - our-story
   - our-ethos
   - ring-size-guide
   - care-guide
   - faq
4. Match product handles where spotlight buttons expect them:
   - `sentinel-ring`
   - `leon-pendant`
5. Replace placeholder/remote imagery with properly hosted Shopify theme assets if desired
6. Add product, collection, cart, and policy templates as phase 2

## Important migration notes

### 1) Assets and imagery
The live site uses Webflow-hosted CDN assets. For a proper production migration, those images should be:
- exported/downloaded
- uploaded into Shopify theme assets or Shopify files
- relinked locally

### 2) Navigation/content parity
The homepage copy and section sequence were mapped from the live page, but a full migration should also cover:
- collection pages
- product templates
- story/ethos pages
- footer utility pages
- policies

### 3) Ecommerce logic
The current site uses embedded Shopyflow cart/product bindings. In native Shopify, these should be replaced by:
- Liquid product data
- standard cart routes/forms
- Shopify variant selectors
- native cart drawer or theme cart

## Conversion improvements added in this pass

Without changing the So Shell tone or brand identity, I added a few higher-conversion homepage patterns:
1. **Trust bar below the hero** — reinforces made-to-order, local craftsmanship, and free shipping quickly
2. **Why buy section** — adds clear purchase reasons without sounding like generic dropshipping fluff
3. **Light FAQ block** — reduces hesitation around lead time, materials, and fit/exchanges

These are intentionally soft-sell changes: more clarity, less friction, same brand mood.

## Suggested next phase

If you want the closest practical migration path, next I would build:
1. collection template
2. product template with stronger ATC, shipping/lead-time clarity, and sizing reassurance
3. cart drawer/cart page
4. page templates for story/ethos/guides
5. asset localization so nothing depends on Webflow CDN

## Install steps

### Option A: add into an existing Shopify theme
- Copy `layout/theme.liquid` carefully only if replacing a minimal/custom theme
- Copy `sections/*`
- Copy `assets/base.css`
- Copy `templates/index.json`
- Open Shopify theme customizer and confirm sections/settings

### Option B: use as a scaffold in a new custom theme
- Create a new blank/custom Shopify theme
- Add the files in their matching folders
- Publish after checking navigation, product handles, and page handles

## Notes

This is intentionally a **solid homepage-first scaffold**, not yet a full 1:1 production theme clone.
That is the safest and fastest way to get you off the Webflow/Shopyflow setup and into native Shopify structure.
