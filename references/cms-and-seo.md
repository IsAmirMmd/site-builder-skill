# CMS, Content and SEO

## Contents
1. CMS modules
2. Blog
3. Rich text editor
4. Media library and image SEO
5. SEO architecture
6. robots.txt and sitemap.xml
7. Comments
8. Language / i18n
9. Admin dashboard and admin UX

## 1. CMS modules

The admin panel gives a modern WordPress-like experience. Include where relevant: Pages, Posts, Categories, Tags, Media, Products, Portfolio, Services, Testimonials, FAQ, Users, Orders, Customers, Settings, SEO. Hide modules irrelevant to the site type.

## 2. Blog

Fields: title, slug, excerpt, content, featuredImage, featuredImageAlt, category, tags, author, status, publishedAt, updatedAt, seoTitle, seoDescription, canonical.

Slug is editable. Example `/blog/example-post`; multilingual `/fa/blog/example-post` and `/en/blog/example-post` (or another SEO-friendly structure agreed during architecture).

## 3. Rich text editor

A real rich text editor, so users never write HTML by hand. Support where appropriate: headings, paragraphs, bold, italic, links, images, videos, tables, blockquotes, code blocks, ordered/unordered lists, dividers, embeds, media. Sanitize stored/rendered content.

## 4. Media library and image SEO

Media library (when appropriate): upload, delete, search, preview, alt text, caption, description, metadata. Validate uploads securely (see `security-and-auth.md`); never allow dangerous files to execute.

Each image supports `alt`, `title`, `caption`, `description`. Meaningful blog images need alt text that follows best practice: descriptive, no keyword stuffing, no repetition, no spam, no meaningless descriptions. If alt is missing, warn the user or suggest text.

## 5. SEO architecture

Persian SEO titles, descriptions and landing copy follow `vendor/persian-writing/references/seo-copywriting.md`.

SEO is part of the architecture from day one. Every indexable page supports where appropriate: SEO title, meta description, canonical URL, Open Graph, Twitter Card, structured data, semantic HTML, proper heading hierarchy, SEO-friendly URLs, internal linking.

Public content types carry: `title, slug, seoTitle, seoDescription, canonical, ogImage, indexable`. Do not make every CMS entity indexable; indexability is an intentional choice.

Every new public-facing feature gets reviewed for: URL structure, metadata, sitemap, structured data, canonical URLs, internal linking, indexability, Open Graph, social sharing.

## 6. robots.txt and sitemap.xml

Every site provides `robots.txt` (generated dynamically where appropriate) and `sitemap.xml`. The sitemap reflects actual CMS state: deleted or unpublished content must not remain listed. Multilingual sites need a multilingual sitemap structure.

## 7. Comments

Security-first. User input must never execute scripts (`<script>alert("XSS")</script>` must render inert). Protect against XSS, HTML injection, SQL injection, CSRF, spam and abuse (rate limiting, honeypot/captcha as appropriate).

New comments start as `PENDING`. Admin can approve, reject or delete. Only approved comments are shown publicly.

## 8. Language / i18n

Ask which setup: Persian, English, or bilingual Persian + English.

- **Persian**: full RTL, Persian-friendly typography, correct locale handling, Persian content structure. Use the bundled persian-writing skill for all copy, metadata, orthography (ZWNJ, Persian digits, «گیومه»), RTL HTML/CSS and Vazirmatn fonts (`integrations.md` section 4). Use `vendor/unslop/references/rtl.md` for mirroring the UI (logical properties, directional icons, isolated mixed text).
- **Bilingual**: locale-aware routing, independent metadata, titles and descriptions per locale, proper sitemap structure, hreflang where appropriate, independently localized content. This is not just translating UI strings.

## 9. Admin dashboard and admin UX

Dashboard: today's visitors, yesterday's visitors, total visitors, page views, popular pages, recent posts, recent comments, recent users, with analytics charts (daily / weekly / monthly). E-commerce adds the order and revenue widgets listed in `ecommerce.md`.

For large datasets provide search, filters (for example status, category, author), sorting, pagination and bulk actions.
