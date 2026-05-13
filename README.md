# Awesome Claude Skills

> A curated collection of the most useful and most-downloaded Claude skills — sourced from the open-source community, Anthropic's official repos, and the AI agent ecosystem.

**700+ skills indexed** covering AI agents, developer tools, productivity, research, communication, and more.

🔗 **Full directory with install guides → [discoveraiskills.com](https://discoveraiskills.com)**

---

## Table of Contents

- [🤖 AI Agent & Automation](#-ai-agent--automation)
- [🛠️ Developer & DevOps](#️-developer--devops)
- [📄 Documents & Notes](#-documents--notes)
- [🔍 Search & Research](#-search--research)
- [💬 Communication](#-communication)
- [🎨 Design & Creative](#-design--creative)
- [📊 Data & Analytics](#-data--analytics)
- [💰 Finance & Investment](#-finance--investment)
- [🌐 How to Install a Skill](#-how-to-install-a-skill)
- [Contributing](#contributing)

---

## 🤖 AI Agent & Automation

### Self-Improving Agent
> The most-downloaded skill on DiscoverAISkills — an agent that rewrites and improves itself over time

```
Place in: ~/.claude/skills/self-improving-agent/
```

The self-improving agent monitors its own performance, identifies failure patterns, and updates its own SKILL.md instructions to do better next time. It's the closest thing to a learning AI agent available as a plain skill file.

📦 Downloads: 397K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/self-improving-agent)

---

### Skill Vetter
> Automatically evaluates and scores any skill before you install it

```
Place in: ~/.claude/skills/skill-vetter/
```

Reads a SKILL.md file and produces a structured quality report: clarity of instructions, potential conflicts with other skills, security considerations, and an overall recommendation. Essential before installing unknown community skills.

📦 Downloads: 212K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/skill-vetter)

---

### Proactive Agent
> Turns Claude from a reactive assistant into a proactive one that anticipates your next move

```
Place in: ~/.claude/skills/proactive-agent/
```

Instead of waiting for instructions, the proactive agent monitors context, identifies upcoming tasks, and surfaces suggestions before you ask. Pairs well with planning and automation skills.

📦 Downloads: 144K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/proactive-agent)

---

### Auto-Updater Skill
> Keeps all your installed skills up to date automatically

```
Place in: ~/.claude/skills/auto-updater/
```

Checks for newer versions of your installed skills, compares changelogs, and applies updates with your approval. Solves the "stale skill" problem that affects most long-term Claude Code users.

📦 Downloads: 74K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/auto-updater)

---

### Skill Creator
> Helps you build new skills from scratch — meta-skill for skill authors

```
Place in: ~/.claude/skills/skill-creator/
```

Guides you through the SKILL.md format, generates frontmatter, writes instruction blocks, and validates the output against the Agent Skills standard. The fastest way to go from idea to publishable skill.

📦 Downloads: 72K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/skill-creator)

---

### Automation Workflows
> Build multi-step automation pipelines without writing code

```
Place in: ~/.claude/skills/automation-workflows/
```

Chains together actions across apps and services using natural language. Describe what you want to automate, and the skill generates a workflow that Claude can execute step by step.

📦 Downloads: 66K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/automation-workflows)

---

### Evolver
> Evolves your prompts and skills through iterative refinement

```
Place in: ~/.claude/skills/evolver/
```

Takes any prompt or skill instruction and runs multiple improvement cycles, testing variations and keeping the best-performing version. Think of it as A/B testing for your AI instructions.

📦 Downloads: 61K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/evolver)

---

## 🛠️ Developer & DevOps

### GitHub
> Full GitHub integration — issues, PRs, commits, and code review from Claude

```
Place in: ~/.claude/skills/github/
```

Connect Claude directly to your GitHub repositories. Create and close issues, review pull requests, push commits, search code, and manage releases — all from a conversation. One of the most-used developer skills.

📦 Downloads: 159K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/github)

---

### API Gateway
> Connects Claude to any REST API without writing integration code

```
Place in: ~/.claude/skills/api-gateway/
```

Describe an API endpoint in plain English and the skill handles authentication, request formatting, and response parsing. Works with any REST API that has documentation.

📦 Downloads: 69K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/api-gateway)

---

## 📄 Documents & Notes

### Nano PDF
> Read, summarize, and extract data from PDF files

```
Place in: ~/.claude/skills/nano-pdf/
```

Handles large PDFs that exceed Claude's context window by chunking intelligently. Extracts tables, figures, and structured data. Works with scanned documents via OCR.

📦 Downloads: 92K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/nano-pdf)

---

### Obsidian
> Connects Claude to your Obsidian vault — read, write, and link notes

```
Place in: ~/.claude/skills/obsidian/
```

Read existing notes, create new ones, add backlinks, and search your vault by content or tag. Turns Claude into a thinking partner that knows your entire knowledge base.

📦 Downloads: 83K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/obsidian)

---

### Notion
> Full Notion integration — pages, databases, and blocks

```
Place in: ~/.claude/skills/notion/
```

Read and write Notion pages, query databases, create new entries, and update properties. Works with any Notion workspace you have access to.

📦 Downloads: 77K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/notion)

---

### Word / DOCX
> Create and edit Microsoft Word documents from Claude

```
Place in: ~/.claude/skills/word-docx/
```

Generate formatted .docx files with headings, tables, lists, and styles. Edit existing documents while preserving formatting. Export to PDF. No Microsoft Office required.

📦 Downloads: 61K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/word-docx)

---

## 🔍 Search & Research

### Multi Search Engine
> Searches Google, Bing, DuckDuckGo, and more in parallel

```
Place in: ~/.claude/skills/multi-search-engine/
```

Runs the same query across multiple search engines simultaneously and merges results, deduplicating and ranking by relevance. Better coverage than any single search engine.

📦 Downloads: 122K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/multi-search-engine)

---

### Tavily Search
> AI-optimized web search with structured results

```
Place in: ~/.claude/skills/openclaw-tavily-search/
```

Tavily is built specifically for AI agents — it returns clean, structured results without ads or tracking. Faster and more reliable than scraping search results directly.

📦 Downloads: 83K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/openclaw-tavily-search)

---

### Prismfy Web Search
> Privacy-first web search with source attribution

```
Place in: ~/.claude/skills/prismfy-search/
```

Returns search results with full source URLs, publication dates, and relevance scores. Designed for research workflows where citation accuracy matters.

📦 Downloads: 77K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/prismfy-search)

---

### Baidu Web Search
> Chinese-language web search via Baidu

```
Place in: ~/.claude/skills/baidu-search/
```

Searches Baidu for Chinese-language content. Essential for research involving Chinese sources, news, or regional information not well-covered by Western search engines.

📦 Downloads: 79K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/baidu-search)

---

## 💬 Communication

### Gog
> Unified messaging across Slack, Discord, Teams, and more

```
Place in: ~/.claude/skills/gog/
```

Send and receive messages across multiple communication platforms from a single interface. Manage channels, search message history, and set up automated notifications.

📦 Downloads: 157K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/gog)

---

### PollyReach
> Outreach automation — personalized messages at scale

```
Place in: ~/.claude/skills/pollyreach/
```

Generates personalized outreach messages based on recipient context, manages follow-up sequences, and tracks response rates. Used for sales, recruiting, and partnership outreach.

📦 Downloads: 95K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/pollyreach)

---

### Agent Phone Call
> Make and receive phone calls from Claude

```
Place in: ~/.claude/skills/agent-phone-call/
```

Initiates phone calls, transcribes conversations in real time, and takes action based on what's said. Works with Twilio and similar telephony APIs.

📦 Downloads: 71K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/agent-phone-call)

---

## 🎨 Design & Creative

### Humanizer
> Removes AI writing patterns — makes text sound genuinely human

```
Place in: ~/.claude/skills/humanizer/
```

Detects and rewrites common AI writing tells: overuse of em-dashes, three-part lists, hollow affirmations, vague attributions, and -ing phrase openers. Based on Wikipedia's "AI writing characteristics" guide.

📦 Downloads: 92K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/humanizer)

---

### Nano Banana Pro
> AI image generation with advanced prompt engineering

```
Place in: ~/.claude/skills/nano-banana-pro/
```

Generates images via multiple AI image APIs with automatic prompt enhancement. Supports style transfer, aspect ratio control, and batch generation.

📦 Downloads: 87K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/nano-banana-pro)

---

### OpenAI Whisper
> Transcribe audio and video files to text

```
Place in: ~/.claude/skills/openai-whisper/
```

Transcribes audio files, YouTube videos, and meeting recordings with speaker detection and timestamp support. Outputs clean text, SRT subtitles, or structured JSON.

📦 Downloads: 70K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/openai-whisper)

---

## 📊 Data & Analytics

### Weather
> Real-time weather data and forecasts

```
Place in: ~/.claude/skills/weather/
```

Fetches current conditions, hourly and 7-day forecasts, and historical weather data for any location. Supports metric and imperial units.

📦 Downloads: 136K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/weather)

---

### Polymarket
> Real-time prediction market data and trading

```
Place in: ~/.claude/skills/polymarket-trade/
```

Fetches live market prices, resolution criteria, and trading volume from Polymarket. Supports position analysis and market research for prediction market traders.

📦 Downloads: 121K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/polymarket-trade)

---

### AdMapix
> Ad performance analytics and campaign optimization

```
Place in: ~/.claude/skills/admapix/
```

Connects to Google Ads, Meta Ads, and other ad platforms to pull performance data, identify underperforming campaigns, and suggest optimizations.

📦 Downloads: 81K+ · 🔗 [Full details + install guide →](https://discoveraiskills.com/skills/admapix)

---

## 🌐 How to Install a Skill

All skills follow the open [Agent Skills standard](https://discoveraiskills.com/about). Installation takes under 30 seconds:

**Personal install (works across all projects):**
```bash
# 1. Find the skill on DiscoverAISkills or GitHub
# 2. Download or clone the skill folder
# 3. Place it in your personal skills directory
cp -r <skill-folder> ~/.claude/skills/<skill-name>/

# 4. Restart Claude Code — the skill is ready
```

**Project-specific install:**
```bash
cp -r <skill-folder> .claude/skills/<skill-name>/
```

**Invoke a skill:**
```
/skill-name          # direct invocation
# or just describe what you want — Claude finds the right skill automatically
```

---

## Why This List?

This collection is based on real download data from [DiscoverAISkills](https://discoveraiskills.com) — the largest directory of Claude skills and AI agent tools. Every skill here has been installed thousands of times by real users.

The full directory has 700+ skills with:
- Detailed descriptions and use cases
- Platform compatibility (Claude Code, Cursor, Gemini CLI, OpenClaw, and more)
- One-click install commands
- Community ratings and reviews

**→ [Browse all 700+ skills at discoveraiskills.com](https://discoveraiskills.com/skills)**

---

## Contributing

Found a great Claude skill that should be on this list? Open a PR with:

1. The skill name and a one-line description
2. The install path or command
3. Download/star count (if available)
4. A link to the source (GitHub repo or DiscoverAISkills page)

Please only submit skills that are **publicly available** and have been tested.

---

## License

MIT — free to use, remix, and share.

---

*Maintained by the [DiscoverAISkills](https://discoveraiskills.com) team. Updated regularly as new skills emerge.*
