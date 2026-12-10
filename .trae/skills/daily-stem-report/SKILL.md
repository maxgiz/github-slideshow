---
name: "daily-stem-report"
description: "Generates a daily self-contained HTML STEM frontier report (9 sections, 25-30 items) from fresh Chinese+English research, with weekday color rotation and browser verification. Invoke for the scheduled daily STEM science report or when asked to build the 每日STEM科学前沿日报."
---

# daily-stem-report

Generate today's **STEM 科学前沿日报** — a self-contained, visually polished HTML daily report across 9 curated sections, domestic (国内) and international (国际) equally weighted.

## Output convention
- Directory: `/workspace/stem-daily-YYYYMMDD/`
- File: `/workspace/stem-daily-YYYYMMDD/stem-daily-YYYYMMDD.html`
- Self-contained: inline CSS, inline favicon (data URI), no external resources needed to render.

## Workflow

### Step 1 — Date + dedup
1. Confirm date (`date +%Y%m%d`, weekday 1=Mon…7=Sun).
2. Glob `/workspace/stem-daily-*/`; read the latest 2–3 issues' headlines and skip duplicates. If none exist, skip on-disk dedup (still avoid repeating headlines known from prior issues).

### Step 2 — Parallel retrieval (two batches: EN + ZH)
WebSearch + WebFetch for each item; keep only verified real URLs/dates. Cover papers, tech news, magazine features, editorial/policy.
- EN batch: physics/quantum, AI, space, life/medicine, energy/materials, climate.
- ZH batch: CAS, 中国科学报, 科技日报, NSFC, 清华/北大/中科大, 新华社/人民网, NSR, Science Bulletin.

### Step 3 — Curate 25–30 items across 9 sections
00 头条速览 · 01 物理与量子 · 02 人工智能 · 03 生命科学与医学 · 04 能源与材料 · 05 空间与天文 · 06 气候与环境 · 07 顶刊论文精选 · 08 社评与政策.
Every item: 国内/国际 tag, institution, journal/outlet, date, real clickable URL.

### Step 4 — Color rotation (weekday index Mon=0…Sun=6)
| Idx | Day | Theme | Primary | Dark |
|-----|-----|-------|---------|------|
| 0 | Mon | 科技蓝 | `#2563eb` | `#1d4ed8` |
| 1 | Tue | 量子紫 | `#7c3aed` | `#6d28d9` |
| 2 | Wed | 能源橙 | `#ea580c` | `#c2410c` |
| 3 | Thu | 生命绿 | `#059669` | `#047857` |
| 4 | Fri | 宇宙青 | `#0891b2` | `#0e7490` |
| 5 | Sat | 暗夜红 | `#dc2626` | `#b91c1c` |
| 6 | Sun | 流金 | `#ca8a04` | `#a16207` |

Use CSS vars `--accent`/`--accent-dark`; gradient `linear-gradient(135deg,var(--accent),var(--accent-dark))`.

### Step 5 — HTML generation
Single file: inline style + theme; header (title, date, issue no., theme chip); hero "00 头条速览"; 8 card-grid sections; each item = headline + one-line summary + 3 meta chips (🏛/📰/📅) + tag + "原文链接 →". Footer ≥20 clickable source links grouped by outlet + disclaimer. Responsive.

### Step 6 — Browser render verification (6-item checklist)
1. Serve `python3 -m http.server` on **8090–8099** (never 8088/8999/16000).
2. Verify:
   - [ ] No console errors / broken local resources.
   - [ ] 9 section headers (00–08) + total items 25–30.
   - [ ] Accent matches weekday theme (hero gradient + badge).
   - [ ] Footer ≥20 clickable links, none empty href.
   - [ ] No horizontal overflow at desktop width.
   - [ ] Every item has 4 meta fields (国内/国际, institution, journal, date).
3. Stop the http.server.

### Step 7 — Deliver
`computer://` link + 3–5 bullet 本期亮点摘要.

## Guardrails
No fabricated links/dates; prefer primary sources; factual one-line summaries; balance 国内/国际 ~1:1.
