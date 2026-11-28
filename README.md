<div align="center">

# site-builder-skill

**Describe your business. Your AI agent interviews you, proposes an architecture, and builds a production-grade website and CMS with Next.js, Prisma and PostgreSQL.**

[![GitHub stars](https://img.shields.io/github/stars/IsAmirMmd/site-builder-skill?style=for-the-badge&logo=github&color=f95c4b)](https://github.com/IsAmirMmd/site-builder-skill/stargazers)
[![License: MIT](https://img.shields.io/github/license/IsAmirMmd/site-builder-skill?style=for-the-badge&color=blue)](LICENSE)

[Guide](https://isamirmmd.github.io/site-builder-skill/) · [فارسی](README.fa.md)

Developed by [Nim Byte](https://nimbyte.ir)

</div>

A Claude skill that behaves like a product team instead of a template generator. It interviews you first, shows the architecture, and writes code only after you approve it. The result is a CMS-driven site, WordPress-like but modern, with admin panel, customer panel, SEO, security and Persian/English support.

## How it works

```text
Interview → Analyze → Recommend → You approve
→ Architecture → Design → Build → Test
→ SEO review → Security review → Performance review → Deploy
```

- Questions come one at a time, each based on earlier answers, and only about your site type.
- Before any major code, you get a summary (type, languages, pages, features, auth, CMS, database, deployment, SEO, security) and a clear "Do you approve it?".
- After each phase you get a report: what was done, decisions, files, database changes, remaining work.
- Bad ideas get challenged. No microservices or dashboards nobody asked for.

## Site types

E-commerce, corporate, portfolio, blog/magazine, booking, restaurant/cafe, SaaS, membership, landing page, educational platform, marketplace, news, internal dashboard, personal, service business, or anything custom.

## Install

```bash
git clone https://github.com/IsAmirMmd/site-builder-skill.git ~/.claude/skills/ai-website-builder-cms
```

Then tell Claude what you want, for example *"I want an online store for handmade rugs"*. The skill activates and starts the interview.

## Bundled skills

Three open-source skills live in `vendor/`, so nothing else needs installing.

| Skill | For | License |
|---|---|---|
| [UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Real style, palette, font and UX options | MIT |
| [persian-writing](https://github.com/ali2000hos/persian-writing) | Natural Persian copy, RTL, fonts | MIT |
| [unslop](https://github.com/heydamir/unslop) | Craft rules so the UI doesn't look AI-made | CC BY 4.0 |

Sources and changes are listed in [vendor/README.md](vendor/README.md).

## Repository

```text
SKILL.md        the skill and its workflow
references/     one reference per phase
vendor/         bundled open-source skills
docs/           GitHub Pages site
```

## License

[MIT](LICENSE). Bundled skills keep their own licenses. unslop is CC BY 4.0 by Damir Sokolovsky (@heydamir), so keep the credit in copies.
