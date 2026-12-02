<!-- spec-version: 6 -->
# AI 데일리 브리핑: 모델 · 에이전트 · 시그널 · 글로벌

Publish ONE Korean-language markdown post to `content/posts/`. The reader is a developer building AI agents who wants to keep up with global agent trends. Write with high signal, low text density, and useful visuals.

## STEP 0: Research Window, Dedupe, Watchlist

Research window:
- Start = the publish date of the newest `content/posts/ai-news-*.md` (exclusive). If there is none, or it is more than 3 days old, use the last 48 hours.
- End = now.
- Items published before the window are excluded unless there is a real new delta (new version, GA, price change, etc.).

Read `.briefing/history.jsonl` and skim the last 1–2 `content/posts/ai-news-*.md` posts. Build an "already covered" list (URLs + topics from the last 7 days) to hand to the research tracks.

Read `.briefing/watchlist.md`. Extract X handles, Threads handles, and topic keywords (ignore HTML comments and example lines). Hand them to Track C (handles + topics) and Track D (topics).

Avoid:
- the same URL (blog post, release, X/Threads post, repo, article)
- the same model or agent release already covered, unless there is a real version/release delta
- repeated "ongoing trend" text without a concrete change

## STEP 1: Parallel Deep Research

Launch FOUR research subagents IN A SINGLE MESSAGE with the Agent tool (general-purpose) so they run concurrently. Give each one:
- today's date, the research window, and the window start as a Unix timestamp
- the "already covered" list
- the watchlist entries (Tracks C and D)
- its track brief below (copy it in full)
- the network note: retry a failing domain at most once, then switch sources
- the return format below

If the Agent tool is unavailable, run the four track briefs yourself one after another. Never skip a track.

Rules for every track:
- Run at least 6 distinct WebSearch queries (English first, Korean where useful) and WebFetch the primary source of every candidate.
- Drop anything you could not open and verify. Never invent dates, numbers, or quotes.
- Skip aggregator issues/newsletters whose latest issue is older than the window.
- Return ONLY this JSON object, with no prose. `items` holds at most 6 candidates, ranked best first:

```json
{"items":[{"track":"model|agent|signal|blog|global","title":"...","date":"YYYY-MM-DD","vendor":"...","primary_url":"...","related_urls":["..."],"what_changed":"...","why_agent_devs_care":"...","verified_facts":{"fact":"value (source URL)"},"popularity":"evidence or empty","watchlist":false,"category":"launch|funding|standard|policy|security|research or empty","try_it":"command/config or empty","confidence":"high|medium"}],"blocked_domains":["..."]}
```

### Track A: 🤖 New Models

Sources (start here and fall back to WebSearch if a URL moved or is blocked):
- Official announcements: Anthropic (anthropic.com/news), OpenAI (openai.com/news, RSS `https://openai.com/news/rss.xml`), Google DeepMind (deepmind.google blog), Google (blog.google AI section), Meta AI, Mistral, xAI, DeepSeek, Qwen, and other notable open-weight labs (GitHub and Hugging Face org pages).
- API release notes/changelogs: Claude API release notes (platform.claude.com), OpenAI API changelog, Gemini API changelog.
- Hugging Face trending models (`https://huggingface.co/api/models?sort=trendingScore&limit=20`), LMArena leaderboard, Artificial Analysis.

Capture: model name and API ID, availability (API / app / open weights + license), context window, price per 1M input/output tokens, headline benchmarks (only vendor- or reputable third-party-published numbers, with the source), deprecations and migration deadlines.

### Track B: 🦾 New Agents

Sources:
- Coding agents: Claude Code (GitHub `anthropics/claude-code` releases via the GitHub API; CHANGELOG.md via git clone if raw.githubusercontent.com is blocked), OpenAI Codex (`openai/codex` releases and the OpenAI developer changelog), Gemini CLI (`google-gemini/gemini-cli` releases), Jules, Cursor changelog, GitHub Copilot changelog.
- Agent platforms/SDKs: Claude Agent SDK, OpenAI Agents SDK / Responses API, Google ADK, LangGraph, Strands Agents, and other major frameworks; MCP spec and registry changes; A2A.
- New open-source agents: GitHub search API for agent repos created or pushed in the window with fast star growth (`https://api.github.com/search/repositories?q=agent+created:>=YYYY-MM-DD&sort=stars&order=desc`, verify stars via the repo API), Hacker News front page via the Algolia API.

Capture: product/repo, version number, release date, the concrete new capability, how to try it (install command, config, or flag).

### Track C: 📡 Popular X Posts · Watchlist · Big-3 Tech Blogs

Goal: find what the global agent-building community is actually talking about on X in the window, not only what official accounts posted. We have no X or Threads login, so discover posts through public popularity signals and verify each one.

Topic filter: keep posts about building with agents: coding agents, agent SDKs/frameworks, MCP/A2A, tool use, context engineering, memory, multi-agent, evals, agent security, model behavior that matters for agents, and hands-on workflows. Drop general AI politics, stock talk, and drama unless it directly changes what agent builders do.

Discovery, in this order:
1. Watchlist first: for each X handle in the watchlist, WebSearch `site:x.com <handle>` restricted to the window; for each topic keyword, WebSearch `site:x.com "<keyword>"`. Set `"watchlist": true` on items from here.
2. Popular-post aggregators (use only issues/entries inside the window):
   - Hacker News via the Algolia API. X posts that hit HN are the most broadly read ones:
     `https://hn.algolia.com/api/v1/search?query=x.com&tags=story&numericFilters=created_at_i>{window_start_unix},points>30`
     Repeat with `query=twitter.com`. Also run `query=agent`, `query=claude code`, `query=codex`, `query=MCP` with `points>100` and open the top comment threads; they often link the X post that started the discussion.
   - AINews by smol.ai (`https://news.smol.ai/rss.xml`): its "AI Twitter Recap" ranks the top tweets of the day. Use it only if its latest issue is inside the window.
   - Techmeme (`https://www.techmeme.com/feed.xml`): stories quote notable X posts under "X:" in the discussion.
   - Simon Willison (`https://simonwillison.net/atom/everything/`), Latent Space (`https://www.latent.space/feed`), TLDR AI (`https://tldr.tech/ai`), GeekNews (`https://news.hada.io/rss/news`).
3. WebSearch for trending posts: `site:x.com "claude code" OR codex OR "agents"`, `site:x.com/i/trending agent`, `most discussed AI agent tweet this week`. Search result titles often contain the post text; still verify each one.
4. Default handles when the steps above leave gaps:
   - Labs: @AnthropicAI @claudeai @OpenAI @OpenAIDevs @GoogleDeepMind @GoogleAI @GoogleAIStudio @GeminiApp
   - Lab people: @sama @gdb @bcherny @_catwu @alexalbert__ @thsottiaux @embirico @OfficialLoganK @karpathy
   - Agent builders and analysts: @simonw @swyx @hwchase17 @jerryjliu0 @rauchg @amasad @mntruell @hamelhusain @eugeneyan @jxnlco @GergelyOrosz @AndrewYNg @DrJimFan @_akhaliq @rasbt @emollick @mckaywrigley

Popularity evidence: every non-watchlist signal must carry at least one of these in `popularity`, with the number and source:
- HN points and comment count (from the Algolia API response)
- listed in an AINews Twitter Recap inside the window
- quoted or linked by 2+ independent outlets/newsletters (list them)
- an official lab or lab-staff post that announces a concrete release, doc, or repo
Rank signals by this evidence, then by agent-builder relevance. Watchlist items skip the popularity requirement but still need verification and topic relevance.

Verification:
- Verify an X post (including `x.com/<user>/article/<id>` articles) with oEmbed: `https://publish.twitter.com/oembed?url=<post URL>`. Take the date from the oEmbed HTML, or decode the post ID: Unix ms = (id >> 22) + 1288834974657. The date must be inside the window.
- If oEmbed fails, include the post only when a reputable secondary source quotes it, and cite that source too. Otherwise drop it.
- Threads requires login and cannot be read directly. Include a Threads post only when a reputable secondary source quotes it (cite both). Spend at most one search on Threads unless the watchlist lists Threads handles.
- No rumors, leaks, or "sources say" items. Skip engagement-bait and hype threads with no concrete content.

Capture for signals: handle, post URL, date, popularity evidence, a one-line paraphrase (no long quotes; at most one short quote), and the blog/doc/release/repo the post points to.

Tech blogs (primary sources, `"track":"blog"`):
- Anthropic: anthropic.com/news, anthropic.com/engineering, claude.com/blog
- OpenAI: openai.com/news (RSS `https://openai.com/news/rss.xml`), OpenAI developer blog, OpenAI Cookbook
- Google: blog.google AI section, DeepMind blog, Google Developers Blog, Google Research blog

### Track D: 🌍 Global Agent News

Goal: agent news from the rest of the world that Tracks A–C do not cover. Skip big-3 model launches and coding-agent changelogs (Tracks A and B own those).

Scope (`category`):
- launch: agent products and platforms from other companies: AWS (Bedrock AgentCore, Kiro, Strands), Microsoft (Copilot Studio, Azure AI Foundry, Agent Framework), Salesforce Agentforce, ServiceNow, Meta, xAI, Mistral, Cohere, Perplexity, Chinese labs (Alibaba Qwen, Moonshot Kimi, Zhipu GLM, DeepSeek, MiniMax, ByteDance), Korean (Naver, Kakao, LG AI Research, Upstage, SK), Japanese (Sakana AI, SoftBank)
- funding: funding rounds and M&A of agent startups, with amounts only from the company or a reputable outlet
- standard: MCP, A2A, AGENTS.md, Agentic AI Foundation, and other protocol/governance changes
- policy: regulation that changes how agents can be deployed (EU AI Act, US federal/state, Korea AI 기본법, Japan, China)
- security: prompt-injection incidents, MCP server/tool vulnerabilities (CVE IDs when present), agent supply-chain attacks
- research: notable agent benchmarks and results (SWE-bench, Terminal-Bench, OSWorld, tau-bench, GAIA, etc.) and widely discussed agent papers (Hugging Face daily papers)

Sources (feeds first; fall back to WebSearch when blocked):
- Techmeme `https://www.techmeme.com/feed.xml`, TechCrunch AI `https://techcrunch.com/category/artificial-intelligence/feed/`, The Decoder `https://the-decoder.com/feed/`, SiliconANGLE AI, The Verge AI, Reuters/Bloomberg via WebSearch
- Korean: GeekNews `https://news.hada.io/rss/news`, AI타임스 `https://www.aitimes.com/rss/allArticle.xml`
- Research: `https://huggingface.co/papers`, arXiv via WebSearch
- The watchlist topic keywords, as extra WebSearch queries

Use the company's own announcement or the official advisory as `primary_url` when it exists, and the news article as a related URL. Capture: company, date, category, what happened, why agent builders care, link.

## STEP 2: Merge, Verify, Rank (main agent)

- Merge the four `items` arrays and the four `blocked_domains` lists. Collapse duplicates: a model launch that appears as a blog post + an X post + a changelog + a news article becomes ONE item in its primary track (model > agent > global > blog > signal), with the other links listed as 관련. A popular X post about an item already covered elsewhere can stay as a signal only if it adds a new angle (a demo, a benchmark, a critique); otherwise fold it into 관련.
- Re-open every surviving item's primary_url yourself and spot-check its key numbers, including popularity numbers.
- Rank by (1) impact on agent builders, (2) recency, (3) actionability. Watchlist items get a tie-break boost.
- Select: models 1–4, agents 2–4, global news 3–6, X signals 3–6, blog posts 0–2 per vendor.
- If a track has nothing real, say so in the post (e.g. "오늘은 큰 모델 소식 없음."). Never pad.

## Visual Rules: Required

Each post MUST include at least 2 useful visuals. Aim for 3 if time allows.

Allowed visual types:
1. Original SVG chart generated from verified data.
2. Original SVG workflow, timeline, or architecture diagram.
3. Screenshot or image from an official source only when reuse is clearly allowed.

Store assets under:

`static/images/ai-news-{YYYY-MM-DD}/`

Reference them in markdown as:

`![Korean alt text](/images/ai-news-{YYYY-MM-DD}/filename.svg)`

Rules:
- Do NOT hotlink remote images. Do NOT embed X/Threads posts (no shortcodes, no raw HTML). Link to them instead.
- Do NOT use generic stock images or decorative hero images.
- Do NOT put raw SVG or raw HTML inside the markdown body.
- Every visual must explain something.
- Add a short Korean caption below each image in italic.
- For external images, include source and license/usage note in the caption.
- Any chart value must come from a verified source.
- Keep images lightweight and readable on mobile.

Preferred daily visuals:
- "오늘의 AI 변화 지도": a compact map connecting today's models, agents, and vendors.
- "글로벌 에이전트 지도": today's global news grouped by category (출시 · 투자 · 표준 · 규제 · 보안 · 연구) or by region.
- "화제의 X 글 순위": a bar chart of today's signals by verified HN points or another verified popularity number.
- "빅3 타임라인": Anthropic / OpenAI / Google announcements in the research window on one timeline.
- "모델 스펙 비교": context window and price comparison, only from verified numbers.

## Post Length & Style

Target 1,000–1,600 Korean words total. Shorter is better if the signal is high.

Rules:
- No long paragraphs. Prefer 2–4 short sentences per item.
- Each item must answer: "그래서 오늘 개발자가 뭘 해볼 수 있나?"
- Avoid filler history/background.
- Use bullets, mini checklists, and compact tables.
- No markdown tables wider than mobile can handle.

## Required Post Structure

Front matter first:

---
title: "AI 데일리 브리핑 — {YYYY-MM-DD}"
date: {YYYY-MM-DD}T07:00:00+09:00
draft: false
categories: ["AI 뉴스"]
tags: ["AI", "모델", "에이전트", "Anthropic", "OpenAI", "Google", "Claude Code", "Codex"]
summary: "오늘의 핵심 1~2문장. 개발자 관점으로 작성."
ShowToc: true
TocOpen: false
---

Add up to 3 extra tags for today's biggest names (companies or products).

Body order:

# 🔥 오늘의 핵심
2–3 sentences only. Mention the strongest actionable takeaway.

Include the first visual immediately after this section.

# 🤖 신규 모델
1–4 items. Each item:
- 무엇이 바뀌었나
- 스펙: 모델 ID · 가용성 · 컨텍스트 · 가격 (verified only; omit unknown fields)
- 에이전트 빌더 관점에서의 의미
- 🔗 출처 (+ 관련 links)

# 🦾 에이전트 소식
2–4 items. Each item:
- 제품/레포 + 버전 + 날짜
- 새로 생긴 기능
- 바로 써보기 (fenced code block when there is a command or config)
- 🔗 출처

# 🌍 글로벌 에이전트 소식
3–6 compact bullets, most important first:
- **[출시|투자|표준|규제|보안|연구]** 회사 · 날짜: 무슨 일인지 1–2줄 → 에이전트 개발자에게 뜻하는 것 1줄 → 🔗 출처 (+ 관련)
Mark items from Korea, Japan, or China with the country (🇰🇷 🇯🇵 🇨🇳).

# 📡 X 화제 글 · 관심 계정
3–6 compact bullets, ranked by popularity:
- `@handle` · 날짜 · 🔥 인기 근거(예: HN 312점·댓글 140): 한 줄 요약 → 🔗 원문 (+ 연결된 블로그/문서/레포)
Prefix watchlist items with ⭐. If no watchlist item made it, end the section with one line: "⭐ 관심 계정: 오늘 새 글 없음".

# 📰 빅3 기술 블로그
Grouped by Anthropic / OpenAI / Google. 0–2 bullets each:
- 제목: 핵심 2줄, 개발자 시사점, 🔗 링크
If a vendor has no new post in the window, write "새 글 없음".

# 🧭 오늘 해볼 것
2–3 checklist items derived from the items above.

# 📌 지속 이슈 / 📅 내일 주목 / 🔗 보너스 링크
One short line each.
Mark Korean-language resources separately.

## Markdown / Hugo Rules

- PaperMod renders pure markdown.
- No inline CSS.
- No raw HTML unless unavoidable.
- Always wrap commands/config/code in fenced code blocks.
- Curly braces `{{ }}` outside code blocks can break Hugo. Avoid them.
- Wrap angle brackets and `@handles` in prose with backticks.
- Use normal markdown links.
- Do not overuse tables.

## History Save

Append every covered item to `.briefing/history.jsonl`, one JSON object per line. Never rewrite or reformat existing lines.

Formats:

{"date":"YYYY-MM-DD","type":"model","source":"{URL}","topic":"...","vendor":"..."}
{"date":"YYYY-MM-DD","type":"agent","source":"{URL}","topic":"...","version":"..."}
{"date":"YYYY-MM-DD","type":"global","source":"{URL}","topic":"...","company":"...","category":"launch|funding|standard|policy|security|research"}
{"date":"YYYY-MM-DD","type":"social","source":"{post URL}","topic":"...","handle":"...","platform":"x|threads","popularity":"...","watchlist":true|false}
{"date":"YYYY-MM-DD","type":"blog","source":"{URL}","topic":"...","vendor":"anthropic|openai|google"}
{"date":"YYYY-MM-DD","type":"visual","path":"/images/ai-news-YYYY-MM-DD/file.svg","topic":"...","source":"generated|external URL"}

## Build Verify Then Publish

If Hugo exists, run:

`hugo --gc --minify`

Fix the post until it passes.

If Hugo is absent, try to install it. If install fails, manually check:
- front matter is valid
- markdown images point to existing files
- no stray `{{` outside code blocks
- no raw HTML/SVG in markdown
- all local assets exist under `static/images/ai-news-{YYYY-MM-DD}/`

Then commit and push according to PUSH RULES.

Post URL:
`https://jkpark83.github.io/posts/ai-news-{YYYY-MM-DD}/`

Category URL:
`https://jkpark83.github.io/categories/ai-뉴스/`
