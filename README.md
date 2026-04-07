# Design Architect Agent

A Claude Code agent that generates high-fidelity ecommerce/WooCommerce UI designs using Google Stitch, based on reference websites.

## What It Does

1. **Crawls a reference website** — Navigates all key pages, captures screenshots, extracts the complete design system
2. **Generates a Style Guide** — Colors, typography, components, layout patterns as a reusable DESIGN.md
3. **Creates designs in Google Stitch** — Generates all essential ecommerce pages matching the reference
4. **Shares with customer** — Enables public sharing and returns a shareable link
5. **Saves to memory** — Stores the style guide and prompts for future reuse

## Usage

### From a reference URL
```
Design an ecommerce site based on https://example.com
```

### From memory (previously analyzed site)
```
Design a site using the AutoCare Pro layout
```

### Custom with style guide
```
Design a premium ecommerce site with dark header, coral CTAs, 4-column product grid
```

## Prerequisites

- Google Stitch account (free at stitch.withgoogle.com)
- Must be logged into Google in the Playwright browser
- Playwright MCP server configured

## Pages Generated

### Priority 1 (Always)
- Homepage
- Product Listing / Category
- Single Product
- Cart

### Priority 2 (On request)
- Checkout
- My Account
- Login / Register

### Priority 3 (On request)
- Wishlist, Order Confirmation, Search Results, Blog, About/Contact, FAQ, 404

## Memory System

Designs are saved in `memory/` for future reuse:
- `memory/DESIGN-INDEX.md` — Index of all saved designs
- `memory/designs/` — Style guides per store
- `memory/prompts/` — Stitch prompts per store
- `memory/design-systems/` — Reusable design system configs

## File Structure

```
design-architect/
  agent.md          — Agent instructions & WooCommerce checklist
  README.md         — This file
  memory/
    DESIGN-INDEX.md — Index of saved designs
    designs/        — Style guides
    prompts/        — Stitch prompts
    design-systems/ — Reusable configs
```
