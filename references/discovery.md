# Discovery Interview

## Contents
1. Order of questions
2. Business discovery
3. Type-specific discovery
4. Cross-cutting questions

## 1. Order of questions

1. Site type (always first, see SKILL.md).
2. Business discovery (below).
3. Type-specific discovery.
4. Design system (see `design-system.md`), color, language.
5. Backend placement and deployment (see `stack-and-deploy.md`).
6. Architecture approval gate.

Skip any question whose answer is already known. Adapt order if the user volunteers information early.

## 2. Business discovery

Progressively learn (not all at once):

- Business name and category
- Target audience
- Main objective and primary CTA
- Products and/or services
- Geographic target
- Main differentiators
- Brand personality and preferred tone
- Competitors
- Required integrations
- Special business requirements

Do not write website copy before this is understood.

## 3. Type-specific discovery

Ask only what is relevant to the chosen type. Examples of what matters per type:

- **E-commerce**: catalog size, variants/attributes, inventory tracking, payment provider(s) and region, shipping model, taxes, discount types, guest checkout vs accounts, refund handling. See `ecommerce.md`.
- **Portfolio / showcase**: project types, media (images/video), client attribution, case-study depth. See `other-site-types.md`.
- **Corporate**: services, case studies, testimonials, clients, team, FAQ, contact flow. See `other-site-types.md`.
- **Booking / reservation**: what is being booked, staff/experts, availability model, slot length, cancellation policy, notifications, payment at booking or not. Design the booking system around the business; do not add unneeded booking features.
- **Restaurant / cafe**: menu structure, dietary/ingredient info, availability, specials. If online ordering is wanted, run a separate discovery round first (delivery vs pickup, payment, hours, zones).
- **Blog / magazine / news**: authors and roles, editorial workflow, categories/tags, comments, monetization.
- **SaaS / membership / education / marketplace / internal dashboard / CRM**: adapt the architecture to the business model; ask about user roles, billing or access tiers, content gating, multi-tenancy, and data ownership.

If requirements point to a better-fitting model than the user picked, recommend it and explain the trade-off.

## 4. Cross-cutting questions

Ask when relevant and not yet answered:

- Do customers need accounts? (drives customer panel, see `other-site-types.md`)
- Email login only, or also phone + OTP? (OTP only if an SMS provider/API key exists, see `security-and-auth.md`)
- Languages (see `cms-and-seo.md`, i18n)
- Blog needed? Comments needed?
- Which pages are actually needed (do not force every page)
