---
name: "daily-stem-report"
description: "Generates a daily self-contained HTML STEM frontier report (9 sections, 25-30 items) from fresh Chinese+English research, with color rotation and browser verification. Invoke for the scheduled daily STEM science report or when asked to build the 每日STEM科学前沿日报."
---

# daily-stem-report

Generate today's **STEM 科学前沿日报** — a self-contained, visually polished HTML daily report aggregating the latest science & technology developments across 9 curated sections, with domestic (国内) and international (国际) sources weighted equally.

## Trigger

Invoke when:
- The scheduled daily task fires ("生成今天的 STEM 科学前沿日报").
- The user asks for the STEM daily / 科学前沿日报 / stem-daily report.
- Rebuilding an issue for a specific date.

## Output convention

- Directory: `/workspace/stem-daily-YYYYMMDD/`
- File: `/workspace/stem-daily-YYYYMMDD/stem-daily-YYYYMMDD.html`
- Self-contained (inline CSS, no external network dependencies at render time; links are clickable external references).

## Workflow

### Step 1 — Date + dedup
1. Confirm today's date with the system (`date +%Y%m%d` and weekday).
2. Glob `/workspace/stem-daily-*/` and read the most recent 2–3 issues' item titles to **deduplicate** — skip any item whose headline already appeared recently.
3. If no prior issues exist (first run), skip dedup.

### Step 2 — Parallel retrieval (two batches)
Run **two batches in parallel** using WebSearch / WebFetch, covering:
- **Batch A (English / 国际):** Nature, Science, Cell, arXiv, Phys.org, ScienceDaily, MIT Tech Review, IEEE Spectrum, NASA/ESA, etc.
- **Batch B (中文 / 国内 + 国际):** 中科院 (CAS), 中国科学报, 科技日报, 清华大学/北京大学/中科大 news, 国家自然科学基金, 新华社/人民网 sci-tech, plus Chinese coverage of international breakthroughs.

Coverage must span: **peer-reviewed papers, tech news, academic magazine features, and opinion/editorial (社评) & policy**. Domestic and international equally weighted.

### Step 3 — Curate 25–30 items across 9 sections
| Code | Section | 板块 |
|------|---------|------|
| 00 | Headline snapshot | 头条速览 (4–5 top items) |
| 01 | Physics & quantum | 物理与量子 |
| 02 | Artificial intelligence | 人工智能 |
| 03 | Life science & medicine | 生命科学与医学 |
| 04 | Energy & materials | 能源与材料 |
| 05 | Space & astronomy | 空间与天文 |
| 06 | Climate & environment | 气候与环境 |
| 07 | Top-journal paper picks | 顶刊论文精选 (Nature/Science/Cell/NSR/Science Bulletin etc.) |
| 08 | Opinion & policy | 社评与政策 |

**Every item must carry:**
- A 国内/国际 (domestic/international) source tag.
- Institution / authoring body.
- Journal or outlet name.
- Publication date (prefer the actual date; use "YYYY-MM" or recent window when exact date unavailable — never fabricate).
- A real, clickable source URL (verify it resolves; do not fabricate slugs).

### Step 4 — Color rotation rule (当日配色轮换)
Pick the accent theme by **weekday index** (Mon=0 … Sun=6), so colors rotate daily:

| Idx | Day | Theme (CN) | Primary | Dark |
|-----|-----|------------|---------|------|
| 0 | Mon | 科技蓝 Tech Blue | `#2563eb` | `#1d4ed8` |
| 1 | Tue | 量子紫 Quantum Purple | `#7c3aed` | `#6d28d9` |
| 2 | Wed | 生命绿 Life Green | `#059669` | `#047857` |
| 3 | Thu | 能源橙 Energy Orange | `#ea580c` | `#c2410c` |
| 4 | Fri | 宇宙青 Cosmic Teal | `#0891b2` | `#0e7490` |
| 5 | Sat | 暗夜红 Crimson | `#dc2626` | `#b91c1c` |
| 6 | Sun | 流金 Black Gold | `#ca8a04` | `#a16207` |

Use CSS variables `--accent` / `--accent-dark`; derive gradient `linear-gradient(135deg, var(--accent), var(--accent-dark))`. Section number badges use the accent.

### Step 5 — HTML generation
Build a single self-contained HTML file:
- Inline `<style>` (CSS variables for the day's theme).
- Header: report title, date (YYYY年MM月DD日 周X), issue number, theme name.
- A top "00 头条速览" hero block.
- 8 more sections, each a card grid. Each item: headline + one-line summary + meta chips (国内/国际 · 机构 · 期刊 · 日期) + "原文链接 →".
- Footer: ≥ 20 clickable source links grouped by outlet, plus a small disclaimer.
- Fully responsive (mobile + desktop).

### Step 6 — Browser render verification (6-item checklist)
1. Serve the file with `python3 -m http.server` on a port in **8090–8099** (never 8088/8999/16000 — those are system-reserved).
2. Open the rendered URL in a headless/automated browser and verify:
   - [ ] Page loads with **no console errors** and no broken local resources (self-contained).
   - [ ] All **9 section headers (00–08)** render; total item count is **25–30**.
   - [ ] **Accent color** matches today's weekday rotation theme (badge + gradient visible).
   - [ ] Footer contains **≥ 20 clickable source links** and none are empty `href=""`.
   - [ ] Layout is **readable at desktop width** (no horizontal overflow / overlapping cards).
   - [ ] Every item shows the **four meta fields**: 国内/国际 tag, institution, journal/outlet, date.
3. **Close the http.server** after verification passes.

### Step 7 — Deliver
Report to the user:
- The `computer://` link to the generated HTML.
- A short 本期亮点摘要 (3–5 bullet highlights of this issue).

## Quality guardrails
- **No fabricated links or dates.** If a source cannot be verified, drop the item.
- Prefer primary sources (journal pages, institutional press releases, arXiv) over secondary blogs.
- Keep summaries factual and one line; avoid hype.
- Balance domestic and international items (aim for roughly 1:1).
