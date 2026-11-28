# Design System, UI/UX, Accessibility and Performance

## Contents
1. Design system discovery
2. Color system and tokens
3. Component architecture
4. UI/UX quality
5. Responsive design
6. Accessibility
7. Performance

## 1. Design system discovery

After business and site type are understood, ask: **"What visual design system would you like to use?"**

Read `integrations.md` section 3 and use the bundled UI UX Pro Max to retrieve the options; do not invent a list:

```bash
python3 vendor/ui-ux-pro-max/scripts/search.py "<business> <audience> <mood>" --domain style -n 8          # add --rtl=full for Persian/RTL
python3 vendor/ui-ux-pro-max/scripts/search.py "<product type> <industry> <keywords>" --design-system -p "<Project>"
```

Present 3-5 fitting results (one line each: feel, best for, accessibility note) and have the user explicitly choose or approve. Familiar families you may see (Minimal, Modern, Glassmorphism, Bento, Brutalist, Editorial, Luxury, Corporate, SaaS, Neo-Brutalism, Material, Soft UI, Dark Tech) come from the search results, not from memory.

If none suit, ask: sites they like, sites they dislike, desired visual style, a reference site, and whether it should feel premium, playful, corporate, technical or minimal. Re-search with their words, then define a custom system.

Then write the unslop **direction** (Product, Character, World, Moments, Signature; see `integrations.md` section 5) and include it with the design system in the architecture approval summary. The chosen style is the family; the direction is what makes it this business's.

## 2. Color system and tokens

Ask: **"What is your preferred primary color?"** Accept HEX, RGB, a color name, a reference image, or a request for recommendations. If they want recommendations, offer several palettes based on industry, audience, brand personality, design system, accessibility and conversion goals (UI UX Pro Max `--domain color`, plus the palette in the `--design-system` output).

Use design tokens / CSS variables; no scattered hard-coded colors. Export them with `--design-system --tokens css` and map onto this vocabulary:

```text
primary, primary-foreground, secondary, secondary-foreground,
background, foreground, muted, muted-foreground, border,
success, warning, danger
```

Follow unslop's color rules: one tinted neutral ramp, three text roles, one accent used sparingly, 4.5:1 contrast where text sits on the accent, semantic colors only for meaning.

## 3. Component architecture

```text
Design Tokens → Primitive Components → Reusable Components → Patterns → Layouts → Pages
```

Likely components: Button, Input, Select, Textarea, Modal, Dialog, Dropdown, Card, Table, Tabs, Toast, Form, Editor, DataTable, Pagination, Navigation. Do not create abstractions for their own sake.

## 4. UI/UX quality

The UI should read as intentionally designed by a professional, following the chosen design system and the unslop rules (`integrations.md` section 5). Run the unslop audit and checklist at Phase 13. Avoid generic dashboards, random gradients, excessive rounded cards, excessive glassmorphism, huge unnecessary hero sections, generic AI copy and repetitive UI patterns. Avoid decorative UI without purpose, unnecessary dependencies, duplicate components or logic, and over-complicated layouts.

## 5. Responsive design

Support desktop, tablet and mobile; mobile must not be a broken desktop layout. Pay special attention to navigation, tables, forms, dashboards, editors, CMS screens, modals and data-heavy interfaces.

## 6. Accessibility

At minimum: semantic HTML, keyboard navigation, visible focus states, accessible labels, ARIA where appropriate, proper contrast, alt text, accessible forms, logical heading hierarchy.

## 7. Performance

Use where appropriate: Server Components, dynamic imports, image optimization, lazy loading, caching, pagination, database indexes, query optimization, efficient rendering, reduced client JavaScript. Avoid N+1 queries. Do not optimize blindly: measure bundle size, rendering, queries, images, API calls and caching in the performance review phase.
