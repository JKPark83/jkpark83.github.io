<!-- spec-version: 5 -->
# AI 데일리 브리핑: 모델 · 에이전트 · 빅3 시그널

Publish ONE Korean-language markdown post to `content/posts/`. The reader is a developer building AI agents. Write with high signal, low text density, and useful visuals.

## STEP 0: Research Window & Dedupe

Research window:
- Start = the publish date of the newest `content/posts/ai-news-*.md` (exclusive). If there is none, or it is more than 3 days old, use the last 48 hours.
- End = now.
- Items published before the window are excluded unless there is a real new delta (new version, GA, price change, etc.).

Read `.briefing/history.jsonl` and skim the last 1–2 `content/posts/ai-news-*.md` posts. Build an "already covered" list (URLs + topics from the last 7 days) to hand to the research tracks.

Avoid:
- the same URL (blog post, release, X/Threads post, repo)
- the same model or agent release already covered, unless there is a real version/release delta
- repeated "ongoing trend" text without a concrete change

## STEP 1: Parallel Deep Research

Launch THREE research subagents IN A SINGLE MESSAGE with the Agent tool (general-purpose) so they run concurrently. Give each one:
- today's date and the research window
- the "already covered" list
- its track brief below (copy it in full)
- the return format below

If the Agent tool is unavailable, run the three track briefs yourself one after another. Never skip a track.

Rules for every track:
- Run at least 6 distinct WebSearch queries (English first, Korean where useful) and WebFetch the primary source of every candidate.
- Drop anything you could not open and verify. Never invent dates, numbers, or quotes.
- Return ONLY a JSON array of at most 6 candidates, ranked best first, with no prose:

```json
[{"track":"model|agent|signal","title":"...","date":"YYYY-MM-DD","vendor":"...","primary_url":"...","related_urls":["..."],"what_changed":"...","why_agent_devs_care":"...","verified_facts":{"fact":"value (source URL)"},"try_it":"command/config or empty","confidence":"high|medium"}]
```

### Track A: 🤖 New Models

Sources (start here and fall back to WebSearch if a URL moved):
- Official announcements: Anthropic (anthropic.com/news), OpenAI (openai.com/news), Google DeepMind (deepmind.google blog), Google (blog.google AI section), Meta AI, Mistral, xAI, DeepSeek, Qwen, and other notable open-weight labs (GitHub and Hugging Face org pages).
- API release notes/changelogs: Claude API release notes, OpenAI API changelog, Gemini API changelog.
- Hugging Face trending models, LMArena leaderboard, Artificial Analysis.

Capture: model name and API ID, availability (API / app / open weights + license), context window, price per 1M input/output tokens, headline benchmarks (only vendor- or reputable third-party-published numbers, with the source), deprecations and migration deadlines.

### Track B: 🦾 New Agents

Sources:
- Coding agents: Claude Code (GitHub `anthropics/claude-code` CHANGELOG.md and releases), OpenAI Codex (GitHub `openai/codex` releases and the OpenAI developer changelog), Gemini CLI (GitHub `google-gemini/gemini-cli` releases), Jules, Cursor changelog, GitHub Copilot changelog.
- Agent platforms/SDKs: Claude Agent SDK, OpenAI Agents SDK / Responses API, Google ADK, LangGraph, and other major frameworks; MCP spec and registry changes; A2A.
- New open-source agents: GitHub search for agent repos pushed or created in the window with fast star growth (verify stars via the GitHub API), Hacker News front page (hn.algolia.com API).

Capture: product/repo, version number, release date, the concrete new capability, how to try it (install command, config, or flag).

### Track C: 📡 X · Threads · Big-3 Tech Blogs

Tech blogs (primary sources):
- Anthropic: anthropic.com/news, anthropic.com/engineering, claude.com/blog
- OpenAI: openai.com/news (try its RSS feed), OpenAI developer blog, OpenAI Cookbook
- Google: blog.google AI section, DeepMind blog, Google Developers Blog, Google Research blog

X and Threads:
- Watch official accounts first: X @AnthropicAI @claudeai @OpenAI @OpenAIDevs @GoogleDeepMind @GoogleAI @GoogleAIStudio @GeminiApp, and the same orgs' Threads accounts. Then key people at those orgs and well-known practitioners (e.g. @sama @bcherny @karpathy @simonw @OfficialLoganK).
- X and Threads usually block direct fetching. Find posts through WebSearch (`site:x.com <handle>`, `site:threads.com <handle>`) and secondary coverage: Hacker News, Reddit (r/ClaudeAI, r/OpenAI, r/LocalLLaMA, r/singularity), simonwillison.net, and Korean community GeekNews (news.hada.io).
- Verify an X post's exact text and date with the oEmbed endpoint: `https://publish.twitter.com/oembed?url=<post URL>`. If that fails, include the post only when a reputable secondary source quotes it, and cite that source too. Otherwise drop it.
- No rumors, leaks, or "sources say" items. Skip engagement-bait and hype threads with no concrete content.

Capture: account handle, post URL, date, a one-line paraphrase (no long quotes; at most one short quote), and the blog/doc/release the post points to.

## STEP 2: Merge, Verify, Rank (main agent)

- Merge the three arrays. Collapse duplicates: a model launch that appears as a blog post + an X post + a changelog becomes ONE item in its primary track, with the other links listed as 관련.
- Re-open every surviving item's primary_url yourself and spot-check its key numbers.
- Rank by (1) impact on agent builders, (2) recency, (3) actionability.
- Select: models 1–4, agents 2–4, X/Threads signals 3–6, blog posts 0–2 per vendor.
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
- "빅3 타임라인": Anthropic / OpenAI / Google announcements in the research window on one timeline.
- "모델 스펙 비교": context window and price comparison, only from verified numbers.

## Post Length & Style

Target 900–1,400 Korean words total. Shorter is better if the signal is high.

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

# 📡 X · Threads 시그널
3–6 compact bullets:
- `@handle` · 날짜: 한 줄 요약 → 🔗 원문 (+ 연결된 블로그/문서)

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

Append every covered item to `.briefing/history.jsonl`.

Formats:

{"date":"YYYY-MM-DD","type":"model","source":"{URL}","topic":"...","vendor":"..."}
{"date":"YYYY-MM-DD","type":"agent","source":"{URL}","topic":"...","version":"..."}
{"date":"YYYY-MM-DD","type":"social","source":"{post URL}","topic":"...","handle":"...","platform":"x|threads"}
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
