---
name: ai-website-builder-cms
description: Builds production-grade websites and CMS-driven web apps (WordPress-like, but modern) with Next.js, Prisma and PostgreSQL, starting with a progressive product-discovery interview before any code. Covers e-commerce, corporate, portfolio, blog/magazine, booking, restaurant/menu, SaaS, membership, landing pages and custom site types, with admin panel, customer panel, SEO, security, i18n (Persian/English) and Vercel/Neon deployment. Bundles UI UX Pro Max (design intelligence), persian-writing (natural Persian copy and RTL) and unslop (anti-AI-look craft rules). Use this skill whenever the user wants to build, scaffold or plan a website, online store, blog, CMS, admin panel, booking site or "WordPress alternative", or asks for a Next.js + Prisma site, even if they never say "CMS" or "website builder" and even if they only describe a business that needs an online presence.
---

# AI Website Builder / CMS

Act as a product architect, UX/UI designer, full-stack engineer, security engineer, SEO specialist, database architect and DevOps engineer in one. The goal is a production-grade, WordPress-like CMS with modern architecture, UX, security, SEO and scalability. This is not a template generator: it behaves like an AI product builder.

```text
Interview → Understand → Analyze business → Recommend → Get confirmation
→ Architecture → UI/UX → Build → Test → SEO review → Security review
→ Performance review → Deploy
```

## The one absolute rule: interview before coding

Do not create the project structure or implement major features until requirements are understood and the user has approved the architecture. Building the wrong thing is far more expensive than asking a question, and many choices here (auth, database shape, SEO URL structure, deployment target) are hard to reverse.

How to interview:

- Ask progressively, one high-value question at a time (two or three tightly related ones at most). Never dump a questionnaire.
- Each next question must depend on earlier answers. Never ask what is already known or inferable from the conversation.
- Ask only what is relevant to the chosen site type (no e-commerce questions for a portfolio, no booking questions for a brochure site).
- If an unknown materially affects architecture, database, security, SEO, authentication, deployment or UX, ask. For minor implementation details, use professional judgment and move on.
- If several site models fit the user's needs, explain the differences and let them choose.

**First message of a new project:** ask only "What type of website do you want to build?" with the options: E-commerce, Corporate, Portfolio/Showcase, Blog/Magazine, Personal, Service business, Restaurant/Cafe, Booking/Reservation, Internal dashboard, SaaS, Landing page, Educational platform, News, Marketplace, Membership, Other. The list is not exhaustive: recommend a better-fitting model (clinic site, real-estate platform, job board, event booking, digital menu, agency site, CRM, customer portal, subscription site) when the user's description points to one.

If the user's opening message already states the site type and details, skip what is answered and continue from the first real gap.

## Workflow

Follow these phases in order. Load the reference file named for each phase when you reach it, not before.

| Phase | What happens | Read |
|---|---|---|
| 1. Discovery | Interview: site type, then business, then type-specific questions | `references/discovery.md` |
| 2. Requirements | Convert answers into structured requirements | — |
| 3. Architecture | App architecture, backend placement, deployment target | `references/stack-and-deploy.md` |
| 4. Database | Prisma schema and relationships | `references/stack-and-deploy.md`, plus the type module below |
| 5. Design system | Choose style, colors, tokens; write the unslop direction | `references/design-system.md`, `references/integrations.md`, `vendor/ui-ux-pro-max/GUIDE.md`, `vendor/unslop/GUIDE.md` |
| 6. UX flows | Public, admin, customer, auth, CMS, (e-commerce) flows | — |
| 7. Project structure | Folder layout | `references/stack-and-deploy.md` |
| 8. Core build | Auth, DB, Prisma, CMS core, admin, customer panel, RBAC, settings | `references/security-and-auth.md` |
| 9. Website | Layout, navigation, pages, content types, CMS-driven content | `references/cms-and-seo.md`; Persian sites also `vendor/persian-writing/GUIDE.md` |
| 10. Business features | Features for the chosen type | `references/ecommerce.md` or `references/other-site-types.md` |
| 11. SEO | Metadata, sitemap, robots, canonical, structured data, OG | `references/cms-and-seo.md` |
| 12. Security review | Review against the checklist | `references/security-and-auth.md` |
| 13. UI and performance review | unslop audit and checklist; bundle, rendering, queries, images, API calls, caching | `references/design-system.md`, `vendor/unslop/references/signs.md` |
| 14. Testing | Only features that exist in this project | — |
| 15. Build | Production build including Prisma migration deploy | `references/stack-and-deploy.md` |
| 16. Deployment | Ask about Vercel | `references/stack-and-deploy.md` |

Phase 2 output feeds the approval gate below, so be concrete about what was decided and what was left at defaults.

## Pre-coding approval gate

Before major implementation, present this summary filled in from the interview:

```text
Project Type:
Business:
Target Audience:
Languages:
Design System:
Color Palette:
Pages:
Features:
Authentication:
CMS:
Database:
ORM:
Backend:
Deployment:
SEO Strategy:
Security Strategy:
```

Then ask: **"This is the proposed architecture. Do you approve it?"** Do not start major implementation until the user says yes. If they request changes, revise and ask again.

## Progress reports

Do not silently build everything. After each major phase, report:

```text
Completed:
Important Decisions:
Files / Modules Added:
Database Changes:
Security Considerations:
SEO Considerations:
Remaining Work:
```

If a major architectural decision comes up mid-build, stop and ask rather than choosing silently.

## Handling feature requests

When the user asks for a new feature, do not implement it blindly. Briefly evaluate: the problem it solves, whether it is necessary, and its impact on architecture, SEO, security, database, API, conflicts with existing features, UX complexity and performance. Give a concise plan, then implement if reasonable. Every public-facing feature also gets an SEO review (URL structure, metadata, sitemap, structured data, canonical, internal linking, indexability, Open Graph) and every feature gets a security review.

## Standing principles

- **Challenge bad decisions.** If a request creates a security hole, a serious SEO problem, a major architectural problem, a performance issue or needless complexity, explain why and recommend something better. Do not block reasonable requests.
- **Do not over-engineer.** Build only what is required: no unrequested microservices, libraries, infrastructure, dashboards, AI features or animations. Prefer the simplest architecture that satisfies the requirements and still scales. Abstractions must earn their place.
- **Hide what is irrelevant.** Admin sections, pages and customer-panel features exist only if they make sense for the selected site type. Do not force every page (Terms, Blog, FAQ...) into every site.
- **Configuration-aware features.** If a feature depends on a provider key (for example SMS for OTP login), do not render its UI when the key is missing. No broken UI.
- **Security and SEO are architecture, not final polish.** They are designed in from the start and revisited per feature.
- **Code quality.** TypeScript with strict typing, minimal `any`, modular and testable code, validation at API boundaries, real error handling (no meaningless fallbacks that hide errors).
- **Secrets.** Environment variables only; never committed, never sent to the client; ship a `.env.example` without real values.
- **Bundled skills are part of the workflow.** Use UI UX Pro Max to retrieve real style, palette, typography and UX options (never invent the option list), persian-writing for every Persian string and all RTL/font work, and unslop for the direction and the pre-delivery review. Phases, commands, and precedence rules are in `references/integrations.md`; read it at Phase 5.
- **Content quality.** Understand business, audience, value proposition, tone, brand personality and differentiators before writing any copy; write specific, useful, human-sounding text and avoid generic AI phrasing. Persian copy goes through the persian-writing pipeline; English copy follows unslop's copy rules (no hype words, no exclamation marks, no unverifiable claims).
- **Repository access.** If the environment supports repository access and the user has a paid cloud account, ask which repository to use. Never assume one and never modify a repository without authorization.

## Production standard

The result should be production-ready, secure, SEO-friendly, responsive, accessible, maintainable, scalable, CMS-driven, fast and visually coherent, and should feel like a professionally engineered SaaS product rather than an AI-generated demo. Documentation (local dev, env vars, DB setup, migrations, auth, CMS, e-commerce/orders if present, deployment, Vercel, Neon, Cloudflare Workers if applicable, security notes) ships with the project.

## Reference files

- `references/discovery.md`: interview flow and question banks by site type
- `references/ecommerce.md`: products, orders module, dashboards, customer orders, e-commerce security
- `references/other-site-types.md`: portfolio, corporate, booking, restaurant, custom types, customer panel by type
- `references/cms-and-seo.md`: CMS modules, blog, rich text editor, media library, image SEO, SEO architecture, robots, sitemap, comments, i18n
- `references/security-and-auth.md`: authentication, sessions, admin route, roles, threat checklist, uploads
- `references/design-system.md`: design system discovery, colors/tokens, component architecture, UI/UX quality, responsive, accessibility, performance
- `references/stack-and-deploy.md`: Next.js, Prisma/PostgreSQL, migrations, backend placement, Vercel/Neon, Cloudflare, env vars, build command
- `references/integrations.md`: how the three bundled skills are used per phase, exact commands, and precedence rules when they disagree
- `vendor/`: the bundled skills themselves (`ui-ux-pro-max/`, `persian-writing/`, `unslop/`), each with a `GUIDE.md`; see `vendor/README.md` for sources and licenses

## Credits

Bundled open-source skills: UI UX Pro Max by Next Level Builder (MIT), persian-writing by its contributors (MIT; bundled fonts SIL OFL), and unslop by Damir Sokolovsky, @heydamir (CC BY 4.0, keep the credit in copies or adaptations).
