# AI Skills & GitHub Repos Research
**Goal:** Find useful repos to build out Growfish tools using Claude Code skills.

**Sourced from:** Instagram posts, YouTube videos, and GitHub links shared — June 2026.
**Accounts researched:** @theromanknox (Roman Knox, 280K+ followers — GitHub: `rediumvex`), posts about Claude Code, n8n, automation, social media AI.
**Note on sources:** Instagram posts blocked (auth required). Video title recovered via search. Repos discovered via web search of account handles and indexed post content.

---

## YouTube Video Summary

### "How AI agents & Claude skills work (Clearly Explained)"
- **URL:** https://www.youtube.com/watch?v=S_oN3vlzpMw
- **Topic:** Explains the mechanics of Claude agent context windows and how Claude Skills actually work under the hood. Core concept: skills are instruction packages (~100 token metadata load, <5k full load) that teach Claude structured workflows for specific task classes. Activates progressively — metadata first, full instructions only when task is relevant.

*(Second YouTube video `-EInjdpjKy0` title not found via search — content unknown.)*

---

## Theme 1: Behavior & Methodology (How Claude Thinks and Works)

These repos don't add skills — they change *how* Claude approaches every task.

### 1. multica-ai/andrej-karpathy-skills ⭐ ~172k stars
- **URL:** https://github.com/multica-ai/andrej-karpathy-skills
- **What it is:** A single `CLAUDE.md` file derived from Andrej Karpathy's observations about LLM coding pitfalls. Zero runtime dependencies.
- **Install:** `/plugin marketplace add forrestchang/andrej-karpathy-skills` then `/plugin install andrej-karpathy-skills@karpathy-skills`
- **4 Core Principles:**
  1. **Think Before Coding** — Surface assumptions, present alternatives, seek clarification
  2. **Simplicity First** — Write minimal code solving only what was asked; no speculative features
  3. **Surgical Changes** — Edit only what's necessary; preserve existing code style
  4. **Goal-Driven Execution** — Define verifiable success criteria and loop until met
- **Growfish Relevance:** HIGH — Foundational. Install this on every Growfish project to prevent Claude from overcomplicating tools and making unchecked assumptions.
- **Notes:** One of the fastest-growing AI workflow repos ever. Also supports Cursor via `.cursor/rules/`.

---

## Theme 2: Mega All-in-One Skill Packs

Large bundles you install once and get hundreds of skills immediately.

### 2. obra/superpowers ⭐ 234k stars — #1 OVERALL
- **URL:** https://github.com/obra/superpowers
- **What it is:** An agentic skills framework and software development methodology. The most-starred Claude skills repo. When installed, Claude steps back, asks what you're building, creates a spec, generates an implementation plan, then executes.
- **Install:** `/plugin install superpowers@claude-plugins-official`
- **7-Stage Methodology:** Brainstorming → Git Worktree → Plan Writing → Subagent Development → TDD (RED-GREEN-REFACTOR) → Code Review → Branch Completion
- **Skill Categories:** Testing, Debugging, Collaboration (brainstorming, planning, parallel agents), Meta (skill creation)
- **Growfish Relevance:** HIGH — Use this as the foundation for any Growfish tool you build. Especially valuable for the plan → build → test loop.
- **Related Repos (same ecosystem — pick ONE):**
  - `obra/superpowers-skills` — Community-editable add-on skills
  - `obra/superpowers-lab` — Experimental skills
  - `TechyMT/claude-code-superpowers` — 16 engineering patterns as skills (5.9k stars) — REDUNDANT with superpowers core

### 3. sickn33/antigravity-awesome-skills ⭐ 41.2k stars
- **URL:** https://github.com/sickn33/antigravity-awesome-skills
- **What it is:** Installable library of 1,678+ skills with a CLI installer. Curated bundles, 14+ domain plugins, role-based recommendations.
- **Install:** `npx antigravity-awesome-skills --claude`
- **Categories:** Dev/backend, frontend, security, DevOps, QA, product/UX, data/SQL, MCP building, OSS maintenance, documents, API design, SaaS launch
- **Growfish Relevance:** MEDIUM-HIGH — Too broad for everyday use, but valuable as a library to pull specific skills from. Their SaaS launch and revenue ops bundles are relevant.

### 4. alirezarezvani/claude-skills ⭐ 18.6k stars
- **URL:** https://github.com/alirezarezvani/claude-skills
- **What it is:** 345+ production-ready skills across 17 domains + 579 CLI Python tools + 702 templates. Cross-platform (13 tools).
- **17 Domains include:** Engineering (129 skills), Marketing (46 skills), C-Level Advisory (66 skills), Research (13 skills), Compliance (9), Finance (4), PM (9), Regulatory (18)
- **Notable:** 3 pre-configured personas (Startup CTO, Growth Marketer, Solo Founder), security auditor for skill vetting, zero pip-install requirements
- **Growfish Relevance:** HIGH — The Growth Marketer persona and 46 marketing skills are directly relevant. The C-Level Advisory persona could be useful for client presentations.
- **Overlap:** Competes with sickn33/antigravity-awesome-skills. Both are mega-packs. alirezarezvani is more domain-structured; antigravity is more developer-tooling focused.

### 5. rohitg00/awesome-claude-code-toolkit ⭐ 2.1k stars
- **URL:** https://github.com/rohitg00/awesome-claude-code-toolkit
- **What it is:** The most structured toolkit — 135 named agents, 42 commands, 176+ plugins, 20 hooks, 15 rules, 7 templates, 14 MCP configs, 26 companion apps.
- **Install:** `/plugin marketplace add rohitg00/awesome-claude-code-toolkit`
- **Notable Agents:** Fullstack engineer, API designer, competitive analyst, ML engineer, security auditor, penetration tester, blockchain dev, game dev, fintech, healthcare
- **Growfish Relevance:** MEDIUM — The competitive analyst agent and business/product agents are useful. Otherwise too engineering-heavy for a marketing agency context.

---

## Theme 3: Curated Lists / Directories

These are indexes pointing to other repos — not skills themselves. Use to discover repos, not to install.

### 6. ComposioHQ/awesome-claude-skills ⭐ 65.3k stars
- **URL:** https://github.com/ComposioHQ/awesome-claude-skills
- **What it is:** Curated list of 1,000+ production-ready skills organized by category. 78 SaaS integrations (Slack, GitHub, Salesforce, Notion, etc.).
- **Best for:** Discovery — finding the right skill for a specific task.
- **⚠ Overlaps with:** hesreallyhim/awesome-claude-code, travisvn/awesome-claude-skills, GetBindu/awesome-claude-code-and-skills — all do essentially the same thing (curate lists of skills). Pick ONE as your discovery tool.

### 7. hesreallyhim/awesome-claude-code ⭐ 46.9k stars
- **URL:** https://github.com/hesreallyhim/awesome-claude-code
- **What it is:** Curated collection of skills, hooks, slash-commands, orchestrators, apps, and plugins. Currently undergoing reorganization.
- **⚠ REDUNDANT with** ComposioHQ/awesome-claude-skills — same category.

### 8. VoltAgent/awesome-agent-skills ⭐ 25.9k stars
- **URL:** https://github.com/VoltAgent/awesome-agent-skills
- **What it is:** 1,000+ skills from official dev teams (Anthropic, Google, Vercel, Cloudflare, Microsoft, Stripe, Sentry, Hugging Face, Figma, Binance). Hand-picked, not AI-generated.
- **Distinction:** The only directory with skills from official vendor teams. More trustworthy/maintained than community lists.
- **Growfish Relevance:** MEDIUM — Best for finding vetted, officially-supported integrations.

### 9. travisvn/awesome-claude-skills ⭐ 13.6k stars
- **URL:** https://github.com/travisvn/awesome-claude-skills
- **⚠ REDUNDANT with** ComposioHQ/awesome-claude-skills — same format, overlapping content.

### 10. GetBindu/awesome-claude-code-and-skills ⭐ 141 stars
- **URL:** https://github.com/GetBindu/awesome-claude-code-and-skills
- **⚠ REDUNDANT with** above curated lists — small/early stage, lower value.

### 11. obviousworks/Claude-AI-skills-collection-2026 ⭐ 20 stars
- **URL:** https://github.com/obviousworks/Claude-AI-skills-collection-2026
- **⚠ REDUNDANT with** above curated lists — small and early stage.

---

## Theme 4: Marketing & Agency Tools ← MOST RELEVANT FOR GROWFISH

### 12. OpenClaudia/openclaudia-skills ⭐ 484 stars — TOP PICK for Marketing
- **URL:** https://github.com/OpenClaudia/openclaudia-skills
- **What it is:** 34 open-source marketing skills (67+ modular capabilities) organized into 10 categories. Free, no SaaS required.
- **Full Skill List by Category:**
  - **SEO & Site Audit:** seo-audit, keyword-research (SemRush API), serp-analyzer, backlink-audit, schema-markup, programmatic-seo, ahrefs-research, geo-query-finder (brand mentions in ChatGPT searches)
  - **Content Writing:** write-blog, write-landing, copywriting, copy-editing, content-strategy, seo-content-brief, content-gap-analysis, content-repurposing
  - **Email Marketing:** email-sequence, email-subject-lines
  - **Social Media:** social-content, thread-writer, content-calendar, linkedin-content, bluesky, reddit-marketing
  - **Ads & Conversion:** google-ads, facebook-ads, linkedin-ads, page-cro, ab-test-setup, video-ad-analysis
  - **Analytics & Research:** semrush-research, brand-monitor, brand-research, google-analytics (GA4), search-console, google-ads-report, google-reviews, youtube-analytics, github-stars
  - **Strategy & Planning:** marketing-ideas (139 tactics), competitor-analysis, pricing-strategy, launch-strategy, icp-builder, growth-strategy (AARRR), product-marketing, demand-gen
  - **Messaging:** discord-bot, slack-bot, telegram-bot
  - **Content Assets:** stock-images (Unsplash), ai-image-gen, i18n
  - **Growth & Automation:** referral-program, lead-magnet, signup-flow-cro, onboarding-cro, affiliate-marketing, newsletter, podcast-marketing, stripe-dispute
  - **CRM & Outreach:** hubspot, apollo-outreach, domain-research
- **Growfish Relevance:** VERY HIGH — Covers the full marketing stack: SEO, paid ads (Google + Meta), content, email, analytics, CRM. Start here.

### 13. thatrebeccarae/claude-marketing ⭐ 58 stars
- **URL:** https://github.com/thatrebeccarae/claude-marketing
- **What it is:** 56 skills across 6 packs targeting DTC and agency workflows. Produces scored audits (A-F grading).
- **6 Packs:**
  1. Content Pack — SEO writing, editorial workflows, client comms
  2. Creative & Design Pack — Web interfaces, technical diagrams, programmatic video
  3. Developer Tools Pack — Security scanning, README generation
  4. DTC Skill Pack — Klaviyo, Shopify, GA4, Looker Studio ← highly relevant for e-commerce clients
  5. Paid Media Pack — Google, Meta, Microsoft, competitive analysis ← directly relevant
  6. Strategy & Research Pack — Market research, ICP development
- **Platform support:** Klaviyo, Shopify, Google Ads, Meta Ads, Microsoft Ads, LinkedIn Ads, TikTok Ads, GA4, Looker Studio, Braze
- **Growfish Relevance:** VERY HIGH — Especially DTC and Paid Media packs. Scored audits make it useful for client reporting.
- **⚠ Partial Overlap with OpenClaudia/openclaudia-skills** — Both cover Google Ads, Meta Ads, GA4. OpenClaudia is more comprehensive; claude-marketing goes deeper on DTC and reporting format.

### 14. coreyhaines31/marketingskills ⭐ 281.9k installs (not stars)
- **URL:** https://github.com/coreyhaines31/marketingskills
- **What it is:** OG marketing skills repo — CRO, SEO, copywriting, analytics, growth engineering. Procedural marketing department.
- **⚠ REDUNDANT TRIO:** `coreyhaines31/marketingskills`, `syntax-syndicate/marketing-skills`, and `ayrshare/marketingskills` all share an identical description: *"Marketing skills for Claude Code and AI agents. CRO, copywriting, SEO, analytics, and growth engineering."* These are very likely forks or copies of the same base codebase. Use only ONE — coreyhaines31 is the original (highest install count).

### 15. zubair-trabzada/ai-marketing-claude
- **URL:** https://github.com/zubair-trabzada/ai-marketing-claude
- **What it is:** 15 marketing skills using parallel subagents. Capabilities: audit any website, generate copy, email sequences, ad campaigns, content calendars, competitive intelligence, client-ready PDF reports.
- **Growfish Relevance:** HIGH — The parallel subagent approach and PDF report output are useful for agency client deliverables.
- **⚠ Partial Overlap with** OpenClaudia and claude-marketing.

---

## Theme 5: Social Media Content Creation ← HIGH RELEVANCE FOR GROWFISH

Repos built by / discovered via **@theromanknox** (Roman Knox, `rediumvex` on GitHub). These are production tools he uses on his own 280K+ account.

### 16. rediumvex/social-media-caption-generator-claude ⭐ 74 stars
- **URL:** https://github.com/rediumvex/social-media-caption-generator-claude
- **What it is:** The actual Claude skill Roman Knox uses to caption every post. Feed it any content (script, screenshot, article, competitor post) → get 7 platform-optimized captions in one prompt.
- **7 Platforms:** Instagram Reels (DM shares), Instagram Carousel (saves), TikTok (80-char hook), Threads (conversation starter), Facebook Page (reach-safe), Facebook Group (discussion prompt), YouTube Shorts (SEO title + description)
- **Output:** Caption + 3-5 hashtags + formula breakdown (hook type, CTA type, algorithm signal being optimized)
- **Install:** `cd ~/.claude/skills && git clone ... social-captions` → use `/social-captions`
- **Growfish Relevance:** VERY HIGH — Cross-platform caption generation for client social accounts. Zero extra cost.

### 17. rediumvex/viral-hooks-skill ⭐ 54 stars
- **URL:** https://github.com/rediumvex/viral-hooks-skill
- **What it is:** 100 viral hook formulas organized by 10 psychology triggers for short-form video scripts.
- **Growfish Relevance:** HIGH — Direct input for Reels/TikTok/Shorts scripts for clients.

### 18. rediumvex/ai-video-generator-claude ⭐ 49 stars
- **URL:** https://github.com/rediumvex/ai-video-generator-claude
- **What it is:** Transforms Claude into a video director — generates production-grade prompts for Seedance 2.0 on Higgsfield. 10 skill categories covering viral hooks, faceless content, SaaS launch videos, testimonials, personal brand, luxury aesthetic, AI avatars. Output includes exact timing, camera angles, lighting setup, sound design.
- **Platforms:** TikTok, Instagram Reels, YouTube Shorts, LinkedIn (4–15 second format)
- **Growfish Relevance:** HIGH — AI video prompt generation for client video campaigns.

### 19. rediumvex/ai-marketing-claude ⭐ 42 stars
- **URL:** https://github.com/rediumvex/ai-marketing-claude
- **What it is:** 12 marketing skills + 5 subagents for audits, CRO, SEO, copywriting, email, ads, client reporting.
- **Growfish Relevance:** HIGH — Similar scope to zubair-trabzada/ai-marketing-claude (see overlap note below).
- **⚠ Overlap:** Same name and very similar description as `zubair-trabzada/ai-marketing-claude`. Likely independent implementations targeting the same use case — evaluate both.

### 20. rediumvex/seo-blog-writer-claude ⭐ 21 stars
- **URL:** https://github.com/rediumvex/seo-blog-writer-claude
- **What it is:** Transforms URLs, notes, or topics into SEO-optimized blog posts that bypass AI detection. Auto-fills title, meta description, FAQ schema, table of contents.
- **Growfish Relevance:** HIGH — Client SEO content at scale.
- **⚠ Overlap with** OpenClaudia's `write-blog` skill — same job, different implementation.

### 21. rediumvex/hormozi-sales-cold-outreach-claude ⭐ 6 stars
- **URL:** https://github.com/rediumvex/hormozi-sales-cold-outreach-claude
- **What it is:** 3 integrated skills: Hormozi-style offer construction, 0-to-$10M business framework, reply-worthy cold outreach messaging.
- **Growfish Relevance:** MEDIUM-HIGH — Useful for Growfish's own sales process and for clients doing outbound.

### 22. nicojunk/claude-ig — Full Instagram Content Engine
- **URL:** https://github.com/nicojunk/claude-ig
- **What it is:** Most comprehensive Instagram-specific Claude tool found. 13 commands, 6 specialized agents, 100-point scoring system. 2026 algorithm-optimized.
- **13 Commands:** `/ig reel`, `/ig hook`, `/ig caption`, `/ig story`, `/ig carousel`, `/ig analyze`, `/ig audit`, `/ig competitor`, `/ig calendar`, `/ig strategy`, `/ig affiliate`, `/ig comment`, `/ig repurpose`
- **6 Parallel Agents:** Content, Engagement, Creative, Growth, Competitor, Compliance — all run simultaneously on `/ig audit`
- **Scoring (100 pts):** Hook Strength (25), Content Quality (25), Caption & CTA (20), Format Compliance (15), Algorithm Signals (15). Publish threshold: 90+.
- **Install:** `curl -fsSL https://raw.githubusercontent.com/NicoJunk/claude-ig/main/install.sh | bash`
- **Growfish Relevance:** VERY HIGH — If Growfish manages Instagram for clients, this is the most complete tool. Audits, competitor research, calendar, performance scoring all in one.
- **⚠ Overlap with** rediumvex/social-media-caption-generator-claude on captions. But claude-ig goes much deeper (full lifecycle vs. just captions).

### 23. charlie947/social-media-skills — LinkedIn + Multi-Platform Suite
- **URL:** https://github.com/charlie947/social-media-skills
- **Creator:** Charlie Hills — runs a newsletter distributed to 350K+ followers across 5 channels, 100M+ annual views.
- **What it is:** 20 skills built from production experience at scale. LinkedIn-heavy but also covers Instagram Reels, YouTube, community.
- **Skills:** voice-builder, newsletter-voice, post-writer, profile-optimizer, graphic-designer, post-scorer, post-formatter, hook-generator, content-matrix, niche-research, gemini-infographic, gemini-carousel, quote-post, analytics-dashboard, reels-scripting, youtube-thumbnail, pinned-comment, linkedin-content
- **Growfish Relevance:** HIGH — Especially for B2B clients on LinkedIn. The analytics-dashboard and post-scorer skills complement nicojunk/claude-ig.
- **⚠ Overlap:** LinkedIn focus overlaps with OpenClaudia's `linkedin-content` and `linkedin-ads` skills.

---

## Theme 6: YouTube & Video Research

### 24. AgriciDaniel/claude-youtube
- **URL:** https://github.com/AgriciDaniel/claude-youtube
- **What it is:** Skill for YouTube creators — channel audits, video SEO, retention-engineered scripts, hook writing, thumbnail briefs, content strategy, content calendars, Shorts optimization, analytics, monetization, competitor research, upload metadata packages.
- **Growfish Relevance:** MEDIUM — Useful if Growfish manages YouTube for clients.

### 25. ZeroPointRepo/youtube-skills
- **URL:** https://github.com/ZeroPointRepo/youtube-skills
- **What it is:** YouTube Transcript API skill — get transcripts, search videos, browse channels. Works with Claude Code, Cursor, Windsurf. Includes 100 free credits.
- **Growfish Relevance:** MEDIUM — Useful for content research and repurposing client video content.
- **⚠ Overlaps with:** AgriciDaniel/claude-youtube — both serve YouTube but from different angles. ZeroPointRepo focuses on transcript/research; AgriciDaniel focuses on content creation.

### 26. BayramAnnakov/notebooklm-youtube-skill
- **URL:** https://github.com/BayramAnnakov/notebooklm-youtube-skill
- **What it is:** Automates NotebookLM notebook creation from YouTube videos — researches featured people, adds sources, generates Audio Overviews.
- **Growfish Relevance:** LOW-MEDIUM — Useful for turning research videos into structured notes.

---

## Theme 7: Automation & Workflows (n8n)

n8n is a workflow automation tool (open-source Zapier). These repos let Claude build, manage, and debug n8n workflows via natural language.

### 27. czlonkowski/n8n-skills — Best n8n Integration
- **URL:** https://github.com/czlonkowski/n8n-skills
- **What it is:** 14 Claude Code skills that teach Claude to build production-ready n8n workflows. Covers 525+ n8n nodes and 2,653+ workflow templates.
- **Install:** `/plugin install czlonkowski/n8n-skills`
- **14 Skills cover:** Expression syntax, MCP tools, workflow patterns, validation, node config, JS/Python code nodes, error handling, binary data, sub-workflows, AI agents, multi-instance, self-hosting
- **Growfish Relevance:** HIGH — n8n is a core automation layer for any agency tool stack. This lets Claude build automations for you.
- **Requires:** `czlonkowski/n8n-mcp` MCP server running.

### 28. czlonkowski/n8n-mcp — MCP Server for n8n
- **URL:** https://github.com/czlonkowski/n8n-mcp
- **What it is:** MCP server that gives Claude Desktop/Code direct access to n8n — build workflows via AI.
- **Growfish Relevance:** HIGH — Pair with n8n-skills above. Install both.
- **⚠ Note:** These two repos (n8n-skills + n8n-mcp) work as a pair — install both or neither.

### 29. theNetworkChuck/n8n-claude-code-guide
- **URL:** https://github.com/theNetworkChuck/n8n-claude-code-guide
- **What it is:** Guide and setup for connecting n8n to Claude Code via SSH for powerful automation workflows.
- **Growfish Relevance:** MEDIUM — Reference guide rather than installable skills.

---

## Theme 8: Knowledge Management & Productivity

### 30. glebis/claude-skills ⭐ 278 stars
- **URL:** https://github.com/glebis/claude-skills
- **What it is:** 150+ specialized skills with deep Obsidian vault integration. Unique niche: meeting processing, cognitive tools, personal productivity.
- **Standout Skills:**
  - Fathom / Granola — Meeting transcript → structured action items
  - TDD — Multi-agent test-driven development
  - GWS — Google Workspace CLI (Gmail, Calendar, Drive, Sheets, Meet)
  - Zoom — Create meetings, access recordings + transcripts
  - NotebookLM — Full CLI for Google's research notebook
  - Linear — Issue tracker integration
  - Session Anonymizer — 3-layer PII detection
  - De-AI — Transform AI-sounding text into human writing
  - Deep Research — OpenAI Deep Research API automation
- **Growfish Relevance:** MEDIUM-HIGH — GWS (Google Workspace), meeting processing, and De-AI (for client-facing copy) are directly useful.

---

## Overlap & Redundancy Map (Updated)

| Group | Repos | Keep |
|-------|-------|------|
| **Curated Lists** (all index skills, don't install) | ComposioHQ/awesome-claude-skills, hesreallyhim/awesome-claude-code, travisvn/awesome-claude-skills, GetBindu/awesome-claude-code-and-skills, obviousworks/Claude-AI-skills-collection-2026 | ✅ ComposioHQ (largest) + VoltAgent (official vendor skills) |
| **Mega Skill Packs** (all-in-one) | sickn33/antigravity-awesome-skills, alirezarezvani/claude-skills | ✅ Pick ONE: alirezarezvani for domain structure, antigravity for dev tooling |
| **Superpowers Ecosystem** | obra/superpowers, obra/superpowers-skills, obra/superpowers-lab, TechyMT/claude-code-superpowers | ✅ obra/superpowers (core) + obra/superpowers-skills (community add-ons) |
| **Marketing Forks** (identical repos) | coreyhaines31/marketingskills, syntax-syndicate/marketing-skills, ayrshare/marketingskills | ✅ coreyhaines31 only |
| **Marketing Coverage** (different depth) | OpenClaudia/openclaudia-skills, thatrebeccarae/claude-marketing, zubair-trabzada/ai-marketing-claude | ✅ Keep all 3 — different focus areas |
| **YouTube** | AgriciDaniel/claude-youtube, ZeroPointRepo/youtube-skills, BayramAnnakov/notebooklm-youtube-skill | ✅ AgriciDaniel (content creation) + ZeroPointRepo (research) |
| **Instagram Full-Lifecycle** | nicojunk/claude-ig, rediumvex/social-media-caption-generator-claude | ✅ Keep both — claude-ig is complete lifecycle; rediumvex is lightweight cross-platform captions |
| **Marketing AI Suites** | rediumvex/ai-marketing-claude, zubair-trabzada/ai-marketing-claude | ⚠ Same name, independent builds — evaluate both, keep one |
| **SEO Blog Writing** | rediumvex/seo-blog-writer-claude, OpenClaudia `write-blog` skill | ✅ OpenClaudia if you're already using it; rediumvex if you want AI-detection bypass |
| **LinkedIn Content** | charlie947/social-media-skills, OpenClaudia `linkedin-content` | ✅ charlie947 if LinkedIn is primary; OpenClaudia's is lighter |
| **n8n Automation** | czlonkowski/n8n-skills, czlonkowski/n8n-mcp | ✅ Install as a pair — they're complementary not redundant |

---

## Growfish Priority Build Stack

Recommended install order for building Growfish tools:

| Priority | Repo | Why |
|----------|------|-----|
| 🔴 Install first | `multica-ai/andrej-karpathy-skills` | Sets Claude's baseline behavior — foundational for all projects |
| 🔴 Install first | `obra/superpowers` | Gives Claude a structured plan→build→test methodology |
| 🟠 Core tooling | `OpenClaudia/openclaudia-skills` | Full marketing stack: SEO, ads, content, analytics, CRM |
| 🟠 Core tooling | `thatrebeccarae/claude-marketing` | DTC + paid media packs, scored client audits |
| 🟡 Specialized | `alirezarezvani/claude-skills` → Growth Marketer persona | 46 marketing skills + C-Level Advisory for client context |
| 🟡 Specialized | `glebis/claude-skills` → GWS, De-AI, meeting skills | Google Workspace integration + human-sounding copy |
| 🟡 Specialized | `zubair-trabzada/ai-marketing-claude` | Parallel subagents + PDF report generation for client deliverables |
| 🟢 Discovery | `ComposioHQ/awesome-claude-skills` | Use to find point solutions as needs arise |
| 🟡 Specialized | `nicojunk/claude-ig` | Full Instagram lifecycle management for client accounts (audit, calendar, scoring) |
| 🟡 Specialized | `rediumvex/social-media-caption-generator-claude` | Cross-platform captions for any post in seconds |
| 🟡 Specialized | `czlonkowski/n8n-skills` + `czlonkowski/n8n-mcp` | Build n8n automations with Claude — pair required |
| 🟡 Specialized | `rediumvex/viral-hooks-skill` | Short-form video hooks (100 formulas, 10 psychology triggers) |
| 🟢 Discovery | `ComposioHQ/awesome-claude-skills` | Use to find point solutions as needs arise |
| 🟢 Discovery | `VoltAgent/awesome-agent-skills` | Official vendor integrations (Stripe, Vercel, Figma, etc.) |

---

## Source Account: @theromanknox

**Roman Knox** (GitHub: `rediumvex`) — 280K+ Instagram followers. Posts daily about Claude Code, n8n, and social media automation. All 6 of his repos are production tools he runs on his own accounts, not demos. Also runs **Knox Community on Skool** (n8n library, cold outreach systems, Claude skills, weekly live sessions).

His full repo list at https://github.com/rediumvex:
| Repo | Stars | Best for |
|------|-------|---------|
| social-media-caption-generator-claude | 74 | Cross-platform captions |
| viral-hooks-skill | 54 | Short-form video hooks |
| ai-video-generator-claude | 49 | AI video prompt generation |
| ai-marketing-claude | 42 | Marketing audits + client reports |
| seo-blog-writer-claude | 21 | SEO blog content |
| hormozi-sales-cold-outreach-claude | 6 | Sales + cold outreach |

---

## Instagram Posts — Access Limitation

All 9 Instagram links (reels and carousel posts) returned HTTP 403 — they require being logged into an Instagram account. The image content in the carousel slides was not accessible. To get the repo lists from those posts, the options are:

1. **Screenshot/paste the slide text** directly into this chat — I can then process it immediately
2. **Share the account names** — I can search for what that account posts about
3. **Copy the captions** from the posts — captions are sometimes indexed by search engines

---

*Sources consulted: GitHub repos via WebFetch, WebSearch across blockchain-council.org, firecrawl.dev, analyticsvidhya.com, medium.com/all-about-claude, composio.dev, openaitoolshub.org, quemsah/awesome-claude-plugins metrics, and direct raw GitHub content for multica-ai/andrej-karpathy-skills.*
