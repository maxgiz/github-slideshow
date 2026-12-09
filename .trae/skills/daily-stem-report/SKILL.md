---
name: "daily-stem-report"
description: "Generates a daily self-contained HTML STEM frontier report (9 sections, 25-30 items) from fresh Chinese+English research, with weekday color rotation and browser verification. Invoke for the scheduled daily STEM science report or when asked to build the 每日STEM科学前沿日报."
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
- Self-contained: all CSS inline, favicon inline (data: URI), no external network needed to render. External links are clickable references only.

## Workflow

### Step 1 — Date + dedup
1. Confirm today's date (`date +%Y%m%d` and weekday number 1=Mon…7=Sun).
2. Glob `/workspace/stem-daily-*/` and read the most recent 2–3 issues' item headlines; **skip duplicates**.
3. If no prior issues exist (first run), skip dedup.

### Step 2 — Parallel retrieval (batches)
Run research in parallel batches via WebSearch + WebFetch, covering papers, tech news, academic-magazine features, and editorial/policy. Domestic and international equally weighted:
- **Batch A:** physics & quantum, AI, space & astronomy (English/intl).
- **Batch B:** life science & medicine, energy & materials, climate & environment (English/intl).
- **Batch C:** Chinese sources — CAS, 中国科学报, 科技日报, NSFC, 清华/北大/中科大 news, 新华社/人民网, NSR, Science Bulletin.
- **Batch D:** headline snapshot + top-journal picks (Nature/Science/Cell/NEJM/Lancet/NSR/PNAS) + policy & editorial.

### Step 3 — Curate 25–30 items across 9 sections
| Code | Section | 板块 |
|------|---------|------|
| 00 | Headline snapshot | 头条速览 |
| 01 | Physics & quantum | 物理与量子 |
| 02 | Artificial intelligence | 人工智能 |
| 03 | Life science & medicine | 生命科学与医学 |
| 04 | Energy & materials | 能源与材料 |
| 05 | Space & astronomy | 空间与天文 |
| 06 | Climate & environment | 气候与环境 |
| 07 | Top-journal paper picks | 顶刊论文精选 |
| 08 | Opinion & policy | 社评与政策 |

**Every item must carry:** 国内/国际 tag, institution, journal/outlet, publication date, and a real clickable URL (verified — never fabricate slugs or dates).

### Step 4 — Color rotation (当日配色轮换)
Pick by weekday index (Mon=0 … Sun=6):

| Idx | Day | Theme | Primary | Dark |
|-----|-----|-------|---------|------|
| 0 | Mon | 科技蓝 Tech Blue | `#2563eb` | `#1d4ed8` |
| 1 | Tue | 量子紫 Quantum Purple | `#7c3aed` | `#6d28d9` |
| 2 | Wed | 能源橙 Energy Orange | `#ea580c` | `#c2410c` |
| 3 | Thu | 生命绿 Life Green | `#059669` | `#047857` |
| 4 | Fri | 宇宙青 Cosmic Teal | `#0891b2` | `#0e7490` |
| 5 | Sat | 暗夜红 Crimson | `#dc2626` | `#b91c1c` |
| 6 | Sun | 流金 Black Gold | `#ca8a04` | `#a16207` |

Use CSS vars `--accent` / `--accent-dark`; gradient `linear-gradient(135deg, var(--accent), var(--accent-dark))`.

### Step 5 — HTML generation
Single self-contained file: inline `<style>` with the day's theme; header (title, date YYYY年MM月DD日 周X, issue no., theme chip); hero "00 头条速览"; 8 card-grid sections; each item = headline + one-line summary + 3 meta chips (🏛 institution · 📰 journal · 📅 date) + 国内/国际 tag + "原文链接 →". Footer: ≥20 clickable source links grouped by outlet + disclaimer. Responsive.

### Step 6 — Browser render verification (6-item checklist)
1. Serve with `python3 -m http.server` on **8090–8099** (never 8088/8999/16000 — system-reserved).
2. Verify in an automated browser:
   - [ ] Loads with no console errors and no broken local resources (self-contained).
   - [ ] All **9 section headers (00–08)** render; total items **25–30**.
   - [ ] Accent color matches today's weekday theme (hero gradient + badge).
   - [ ] Footer has **≥20 clickable links**, none with empty `href`.
   - [ ] Readable at desktop width (no horizontal overflow).
   - [ ] Every item shows the **4 meta fields**: 国内/国际, institution, journal/outlet, date.
3. **Stop the http.server** after verification.

### Step 7 — Deliver
Report the `computer://` link + a 3–5 bullet 本期亮点摘要.

## Quality guardrails
- No fabricated links or dates. Drop unverifiable items.
- Prefer primary sources (journal pages, institutional releases, arXiv).
- Factual one-line summaries; no hype. Balance 国内/国际 ~1:1.
