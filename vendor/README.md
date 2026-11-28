# Bundled third-party skills

These are copies of open-source skills, included so the website builder works without installing anything separately. Each directory has its own LICENSE. `GUIDE.md` in each is the upstream SKILL.md (renamed so this folder is not mistaken for a skill itself, with a header noting the source).

| Directory | Upstream | License | Commit |
|---|---|---|---|
| `ui-ux-pro-max/` | https://github.com/nextlevelbuilder/ui-ux-pro-max-skill | MIT, (c) Next Level Builder | 11ca2b3 (2026-11-27) |
| `persian-writing/` | https://github.com/ali2000hos/persian-writing | MIT (fonts: SIL OFL) | 75fcdf3 (2026-10-04) |
| `unslop/` | https://github.com/heydamir/unslop | CC BY 4.0, by Damir Sokolovsky (@heydamir) | 620163e (2026-11-15) |

What was changed from upstream:
- **ui-ux-pro-max**: `GUIDE.md` is the Claude template rendered with the quick reference included and script paths pointed at `vendor/ui-ux-pro-max/scripts/search.py`. Data and scripts are unmodified; the test suite was left out.
- **persian-writing**: references, scripts and fonts copied unmodified. Left out: tests, evals, docs images, the chat-only universal build, and the version-check helper.
- **unslop**: references and scripts copied unmodified. Left out: example pages and the OpenAI agent manifest.

To update, re-clone the upstream repo and replace the directory, keeping the `GUIDE.md` header and (for ui-ux-pro-max) re-rendering the guide from `src/ui-ux-pro-max/templates/base/`.
