# AI Tools — Open Directory — ai.vocino.com

[![Website](https://img.shields.io/badge/Website-ai.vocino.com-00CCFF?style=flat-square&labelColor=161B22)](https://ai.vocino.com)
[![Tools](https://img.shields.io/badge/Tools-200%2B-4DA3FF?style=flat-square&labelColor=161B22)](https://ai.vocino.com)
[![License: MIT](https://img.shields.io/badge/License-MIT-3DFA9A?style=flat-square&labelColor=161B22)](LICENSE)
[![Built with Jekyll](https://img.shields.io/badge/Built%20with-Jekyll-%23CC0000?style=flat-square&labelColor=161B22)](https://jekyllrb.com/)
[![Curated by Vocino](https://img.shields.io/badge/Curated%20by-Vocino-00CCFF?style=flat-square&labelColor=161B22)](https://vocino.com)

open directory of 200+ ai tools i keep for my agents. not my products. shared because it's useful.

**[Browse at ai.vocino.com →](https://ai.vocino.com)**

---

## What is this?

`ai.vocino.com` is one file per tool, no db. third-party products, not mine. if it ships — writing, coding, designing, researching, automating — it goes here. prs welcome.

jekyll + github pages. i use this with my agents daily.

This is the successor to **8ai.ac** — same spirit, more *Vocino*.

## Why Vocino's directory?

I build AI products, I invest in AI companies, I live in Claude Code every day. I'm picky. This list is the tools I actually track and recommend — not SEO spam.

Every tool has my taxonomy (categories, use cases, modalities, pricing) and is searchable/filterable. No affiliate theater, just signal.

## Add a Tool

1. Copy `_tools/_template.md`
2. Rename to `your-tool-slug.md`
3. Fill in front matter (see CONTRIBUTING.md)
4. PR it

See [CONTRIBUTING.md](CONTRIBUTING.md) for full instructions, AI-assisted prompt, and taxonomy.

## How It Works

- **One file per tool** — `_tools/*.md` with YAML front matter
- **Jekyll + GitHub Pages** — static, fast, free
- **Client-side filtering** — JS sidebar filters (categories, use cases, modalities, pricing)
- **200+ tools validated** — `node validate.js` on every PR
- **Vocino-ish design** — `--bg #0F1419 / --brand #00CCFF` dark hacker theme, HUD corners, V brandmark

## Local Development

```bash
gem install bundler
bundle install
bundle exec jekyll serve
# http://localhost:4000
```

With Node (for validation & build):

```bash
npm install
npm run build        # generate-added-dates + jekyll build (evergreen)
npm run validate     # front matter + dates freshness
# or: node scripts/generate-added-dates.js && node validate.js
```

## Project Structure

```
_tools/        → Tool listings (one .md per tool)
_data/         → Taxonomies (categories, use_cases, modalities)
_layouts/      → Page layouts (default, tool, category)
_includes/     → Components (nav, sidebar, cards, brandmark)
assets/        → CSS (vocino.com tokens) + JS
```

## The Vocino Ecosystem

- **[vocino.com](https://vocino.com)** — home
- **[ai.vocino.com](https://ai.vocino.com)** — this directory (200+ tools)
- **[@vocino on Threads](https://threads.com/@vocino)** — daily updates
- **GitHub: [vocino/ai-tools](https://github.com/vocino/ai-tools)**

Part of my path to building great AI-tools in public — Karpathy-style deep dives, from-scratch primitives, ambient agents (claude-hue/govee), autonomous forge.

## Contributors

<!-- readme: contributors -start -->
<div style="display:flex;flex-wrap:wrap;gap:6px;align-items:center">
<a href="https://github.com/vocino" title="Vocino — curator"><img src="https://avatars.githubusercontent.com/u/65593?v=4" width="36" alt="Vocino" style="border-radius:50%"/></a>
<a href="https://github.com/BlueSkyID666" title="BlueSkyID666"><img src="https://avatars.githubusercontent.com/u/280636370?v=4" width="36" alt="BlueSkyID666" style="border-radius:50%"/></a>
<a href="https://github.com/InsightFactoryAPP" title="InsightFactoryAPP"><img src="https://avatars.githubusercontent.com/u/168487014?v=4" width="36" alt="InsightFactoryAPP" style="border-radius:50%"/></a>
<a href="https://github.com/Lucas-CX" title="Lucas-CX"><img src="https://avatars.githubusercontent.com/u/57147405?v=4" width="36" alt="Lucas-CX" style="border-radius:50%"/></a>
<a href="https://github.com/Whs-Codeking" title="Whs-Codeking"><img src="https://avatars.githubusercontent.com/u/204150606?v=4" width="36" alt="Whs-Codeking" style="border-radius:50%"/></a>
<a href="https://github.com/akii-technologies" title="akii-technologies"><img src="https://avatars.githubusercontent.com/u/170073448?v=4" width="36" alt="akii-technologies" style="border-radius:50%"/></a>
<a href="https://github.com/durofycom" title="durofycom"><img src="https://avatars.githubusercontent.com/u/328894810?v=4" width="36" alt="durofycom" style="border-radius:50%"/></a>
<a href="https://github.com/fdarkaou" title="fdarkaou"><img src="https://avatars.githubusercontent.com/u/62242714?v=4" width="36" alt="fdarkaou" style="border-radius:50%"/></a>
<a href="https://github.com/fuyunzhishang" title="fuyunzhishang"><img src="https://avatars.githubusercontent.com/u/19215394?v=4" width="36" alt="fuyunzhishang" style="border-radius:50%"/></a>
<a href="https://github.com/itsloukman" title="itsloukman"><img src="https://avatars.githubusercontent.com/u/10832846?v=4" width="36" alt="itsloukman" style="border-radius:50%"/></a>
<a href="https://github.com/juxinzhang200-cell" title="juxinzhang200-cell"><img src="https://avatars.githubusercontent.com/u/244686833?v=4" width="36" alt="juxinzhang200-cell" style="border-radius:50%"/></a>
<a href="https://github.com/langyi-ship-it" title="langyi-ship-it"><img src="https://avatars.githubusercontent.com/u/255881889?v=4" width="36" alt="langyi-ship-it" style="border-radius:50%"/></a>
<a href="https://github.com/leokadieff-codes" title="leokadieff-codes"><img src="https://avatars.githubusercontent.com/u/244400445?v=4" width="36" alt="leokadieff-codes" style="border-radius:50%"/></a>
<a href="https://github.com/mesmerlord" title="mesmerlord"><img src="https://avatars.githubusercontent.com/u/76161333?v=4" width="36" alt="mesmerlord" style="border-radius:50%"/></a>
<a href="https://github.com/pluginmd" title="pluginmd"><img src="https://avatars.githubusercontent.com/u/249755733?v=4" width="36" alt="pluginmd" style="border-radius:50%"/></a>
<a href="https://github.com/runshouse" title="runshouse"><img src="https://avatars.githubusercontent.com/u/23641679?v=4" width="36" alt="runshouse" style="border-radius:50%"/></a>
<a href="https://github.com/sdkfuyr" title="sdkfuyr"><img src="https://avatars.githubusercontent.com/u/3898804?v=4" width="36" alt="sdkfuyr" style="border-radius:50%"/></a>
<a href="https://github.com/xqliu" title="xqliu"><img src="https://avatars.githubusercontent.com/u/22554?v=4" width="36" alt="xqliu" style="border-radius:50%"/></a>
</div>
<!-- readme: contributors -end -->

## License

MIT — see [LICENSE](LICENSE). Listings are community contributed.
