<div align="center">

# ⚡ Awesome Claude Stack

**A hand-picked list of the skills, MCP servers and plugins that actually make Claude better.**

Split into two tracks — one for **developers & designers**, one for **marketing & SEO**.
No 100-item dump. Just the ones worth your install time.

[![Awesome](https://img.shields.io/badge/awesome-yes-ff3b30?style=flat-square)](https://github.com/DevRohan33/awesome-claude-stack)
[![Skills](https://img.shields.io/badge/skills-24-6c4cf1?style=flat-square)](#-developer--designer)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen?style=flat-square)](#-contributing)
[![License: MIT](https://img.shields.io/badge/license-MIT-black?style=flat-square)](LICENSE)

Curated by [**@DevRohan33**](https://github.com/DevRohan33)

</div>

---

## 📌 Table of contents

- [Start here — first 5 installs](#-start-here--your-first-5-installs)
- [How to install](#-how-to-install)
- [Developer & designer](#-developer--designer)
- [Marketing, SEO & growth](#-marketing-seo--growth)
- [Pick your stack](#-pick-your-stack)
- [Contributing](#-contributing)

---

## 🚀 Start here — your first 5 installs

If you only install five things this week, make it these. They work for almost anyone.

| # | Name | Why it matters |
|---|------|----------------|
| 1 | **Superpowers** | Makes every build plan-first instead of code-first |
| 2 | **Skills by Anthropic** | Real Word, Excel, PowerPoint and PDF output |
| 3 | **Taste** | Pages that don't scream "AI made this" |
| 4 | **Context7** | Code that matches the library's *current* docs |
| 5 | **Caveman** | Short replies — your usage limit lasts far longer |

---

## 🔧 How to install

Three kinds of installs, one rule: **always follow the README in the repo**, because commands change.

### `SKILL` — a folder with a `SKILL.md`

```bash
# Claude Code — global
git clone https://github.com/<owner>/<repo> ~/.claude/skills/<name>

# Claude Code — per project
git clone https://github.com/<owner>/<repo> .claude/skills/<name>

# Many repos ship a one-liner:
npx skills add <owner>/<repo>
```

> In the Claude app you can also upload a skill in **Settings → Skills**, if your plan allows it.

### `MCP` — a connector to an app or service

```bash
claude mcp add <name> -- npx -y <package>
```

> Most MCP servers need an API key from the app. Keep it in `.env`, never commit it.

### `PLUGIN` — a bundle of skills, commands, agents and hooks

```bash
/plugin marketplace add <owner>/<repo>
/plugin install <name>
/plugin                     # browse and manage
```

---

## 👨‍💻 Developer & Designer

> For building, shipping and making it look good.

### Build quality

| Name | Type | What it does | Repo |
|------|------|--------------|------|
| **Superpowers** | `SKILL` | Brainstorm, plan and test before writing code. The most popular skill pack for Claude Code. | [`obra/superpowers`](https://github.com/obra/superpowers) |
| **Skills by Anthropic** | `SKILL` | Official skills — real Word, Excel, PowerPoint and PDF creation. | [`anthropics/skills`](https://github.com/anthropics/skills) |
| **Context7** | `MCP` | Feeds Claude up-to-date docs for thousands of libraries, so generated code matches the current version. | [`upstash/context7`](https://github.com/upstash/context7) |
| **Spec Kit** | `TOOL` | GitHub's spec-driven development toolkit: write the spec first, let the agent build it. | [`github/spec-kit`](https://github.com/github/spec-kit) |
| **Karpathy Skills** | `SKILL` | One `CLAUDE.md` of coding rules that fixes common bad default habits. | [`forrestchang/andrej-karpathy-skills`](https://github.com/forrestchang/andrej-karpathy-skills) |
| **Ponytail** | `SKILL` | "Lazy senior dev" mode — smallest complete change, short replies. Less code, same result. | [`DietrichGebert/ponytail`](https://github.com/DietrichGebert/ponytail) |

### Design & visuals

| Name | Type | What it does | Repo |
|------|------|--------------|------|
| **Taste** | `SKILL` | Art-director eye. Stops pages looking like generic AI output. | [`Leonxlnx/taste-skill`](https://github.com/Leonxlnx/taste-skill) |
| **UI UX Pro Max** | `SKILL` | Searchable database of UI styles, palettes, font pairings and chart types for apps and sites. | [`nextlevelbuilder/ui-ux-pro-max-skill`](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) |
| **Impeccable** | `SKILL` | Design critic — spots AI slop and fixes it. | [`pbakaus/impeccable`](https://github.com/pbakaus/impeccable) |
| **Diagram Design** | `SKILL` | Editorial-quality diagrams instead of default Mermaid output. | [`cathrynlavery/diagram-design`](https://github.com/cathrynlavery/diagram-design) |
| **Archify** | `SKILL` | Turns your system into a clickable architecture diagram. | [`tt-a1i/archify`](https://github.com/tt-a1i/archify) |
| **Understand Anything** | `SKILL` | Turns any codebase into a visual map that teaches, not just indexes. | [`Lum1104/Understand-Anything`](https://github.com/Lum1104/Understand-Anything) |

### Memory, testing & plumbing

| Name | Type | What it does | Repo |
|------|------|--------------|------|
| **Claude-Mem** | `PLUGIN` | Saves each session and brings the right context back next time. Stop re-explaining. | [`thedotmack/claude-mem`](https://github.com/thedotmack/claude-mem) |
| **Playwright MCP** | `MCP` | Opens your site in a real browser and tests it. | [`microsoft/playwright-mcp`](https://github.com/microsoft/playwright-mcp) |
| **Caveman** | `SKILL` | Short, plain replies so your usage limit lasts much longer. | [`JuliusBrussee/caveman`](https://github.com/JuliusBrussee/caveman) |
| **Official Plugins** | `PLUGIN` | Anthropic's own plugin directory — the safe place to start browsing. | [`anthropics/claude-plugins-official`](https://github.com/anthropics/claude-plugins-official) |
| **Get Shit Done** | `TOOL` | Turns a rough idea into specs and ordered tasks, then works through them. | [`gsd-build/get-shit-done`](https://github.com/gsd-build/get-shit-done) |
| **Graphify** | `SKILL` | Turns a folder of notes, docs or code into a knowledge graph you can question. | [`safishamsi/graphify`](https://github.com/safishamsi/graphify) |

---

## 📈 Marketing, SEO & Growth

> For getting found, getting clicks and getting paid.

### SEO

| Name | Type | What it does | Repo |
|------|------|--------------|------|
| **Claude SEO** | `SKILL` | Full audit in one command: technical checks, content, schema, local SEO and AI search visibility. | [`AgriciDaniel/claude-seo`](https://github.com/AgriciDaniel/claude-seo) |
| **GEO-SEO** | `SKILL` | Optimises your site to get cited by ChatGPT, Perplexity and AI Overviews, plus classic SEO checks. | [`zubair-trabzada/geo-seo-claude`](https://github.com/zubair-trabzada/geo-seo-claude) |
| **Akii SEO & AI Search Optimizer** | `PLUGIN` | Audits technical SEO, generates schema and checks AI search readiness in Claude Code. | [`akii-technologies-ltd/akii-seo-ai-search-optimizer`](https://github.com/akii-technologies-ltd/akii-seo-ai-search-optimizer) |
| **Claude Blog** | `SKILL` | Plans, writes and scores blog posts for search before you publish. | [`AgriciDaniel/claude-blog`](https://github.com/AgriciDaniel/claude-blog) |
| **SEO Skill** | `SKILL` | Focused skill for finding keyword and content opportunities fast. | [`iannuttall/seo`](https://github.com/iannuttall/seo) |
| **SE Ranking Skills** | `SKILL` | Live keyword, backlink and competitor data inside Claude. | [`seranking/seo-skills`](https://github.com/seranking/seo-skills) |
| **Open SEO** | `MCP` | Connects Search Console, GA4 and ranking data with ready-made SEO skills. | [`Ryze-AI-Adgent/open-seo-mcp-skills`](https://github.com/Ryze-AI-Adgent/open-seo-mcp-skills) |

### Content & marketing

| Name | Type | What it does | Repo |
|------|------|--------------|------|
| **Marketing Skills** | `SKILL` | Big pack: CRO, copywriting, email, pricing, launches and growth. | [`coreyhaines31/marketingskills`](https://github.com/coreyhaines31/marketingskills) |
| **Humanizer** | `SKILL` | Rewrites text to remove the tell-tale signs of AI writing. | [`blader/humanizer`](https://github.com/blader/humanizer) |
| **AI Marketing** | `SKILL` | Marketing audits, strategy and campaign planning commands. | [`zubair-trabzada/ai-marketing-claude`](https://github.com/zubair-trabzada/ai-marketing-claude) |
| **AI Marketing Skills** | `SKILL` | A growth agency's playbooks packaged as skills. | [`ericosiu/ai-marketing-skills`](https://github.com/ericosiu/ai-marketing-skills) |
| **Social Media Skills** | `SKILL` | The skill set behind 350k+ followers — reels, YouTube, analytics, newsletter. | [`charlie947/social-media-skills`](https://github.com/charlie947/social-media-skills) |
| **Viral Content** | `SKILL` | Hooks and script fixes grounded in 200k viral videos. | [`vyralcontent/content-skills`](https://github.com/vyralcontent/content-skills) |

### Data, ads & distribution

| Name | Type | What it does | Repo |
|------|------|--------------|------|
| **Search Console MCP** | `MCP` | Real Google Search Console data: queries, clicks and pages. | [`google/search-console-mcp`](https://github.com/search?q=search+console+mcp) |
| **Google Analytics MCP** | `MCP` | GA4 data straight into Claude. | [`googleanalytics/google-analytics-mcp`](https://github.com/googleanalytics/google-analytics-mcp) |
| **PostHog MCP** | `MCP` | Ask questions about your product analytics in plain English. | [`PostHog/mcp`](https://github.com/PostHog/mcp) |
| **Claude Ads** | `SKILL` | Every ad account, one command. Read-only by default, every finding backed by evidence. | [`AgriciDaniel/claude-ads`](https://github.com/AgriciDaniel/claude-ads) |
| **Meta Ads MCP** | `MCP` | Runs Facebook and Instagram ads. | [`pipeboard-co/meta-ads-mcp`](https://github.com/pipeboard-co/meta-ads-mcp) |
| **Last 30 Days** | `SKILL` | What people actually said about a topic this month across Reddit, X and the web. | [`mvanhorn/last30days-skill`](https://github.com/mvanhorn/last30days-skill) |
| **Firecrawl MCP** | `MCP` | Turns any website into clean, AI-ready text. Scrape a page or crawl a whole site. | [`firecrawl/firecrawl-mcp-server`](https://github.com/firecrawl/firecrawl-mcp-server) |
| **Resend MCP** | `MCP` | Sends email through Resend, straight from a chat or workflow. | [`resend/mcp-send-email`](https://github.com/resend/mcp-send-email) |
| **Postiz** | `TOOL` | Schedules posts everywhere from one place. | [`gitroomhq/postiz-app`](https://github.com/gitroomhq/postiz-app) |

---

## 🎯 Pick your stack

| You are a… | Install these |
|------------|---------------|
| **Full-stack dev** | Superpowers · Context7 · Spec Kit · Playwright MCP · Claude-Mem |
| **Frontend / designer** | Taste · UI UX Pro Max · Impeccable · Diagram Design · Superpowers |
| **SEO specialist** | Claude SEO · GEO-SEO · Search Console MCP · SE Ranking · Claude Blog |
| **Content marketer** | Marketing Skills · Humanizer · Last 30 Days · Claude Blog · Postiz |
| **Growth / performance** | Claude Ads · Meta Ads MCP · Google Analytics MCP · PostHog MCP |
| **Solo founder** | Superpowers · Skills by Anthropic · Taste · Claude SEO · Humanizer |

---

## 🤝 Contributing

Found something that belongs here? Open a PR.

1. Fork the repo
2. Add your entry to the right table, keeping the format: **Name** · type · one-line description · repo link
3. Keep descriptions under 15 words — this list stays short on purpose
4. One entry per PR

**Rules for inclusion:** open source or free tier available · actively maintained · genuinely changes how Claude works, not just a wrapper.

---

## 📄 License

[MIT](LICENSE) — list and descriptions. Each linked project keeps its own license.

---

<div align="center">

**Found this useful? Star it ⭐ so others can find it.**

Maintained by [@DevRohan33](https://github.com/DevRohan33)

</div>
