---
name: "daily-stem-report"
description: "Generates a daily self-contained HTML STEM frontier report (9 sections, 25-30 items) from fresh Chinese+English research, with weekday color rotation and browser verification. Invoke for the scheduled daily STEM science report or when asked to build the 每日STEM科学前沿日报."
---

# daily-stem-report

Daily **STEM 科学前沿日报** — self-contained HTML, 9 sections, 国内/国际 balanced.

## Output
`/workspace/stem-daily-YYYYMMDD/stem-daily-YYYYMMDD.html` — inline CSS + inline favicon, no external deps to render.

## Workflow
1. **Date+dedup**: `date +%Y%m%d`; glob `/workspace/stem-daily-*/` and read latest 2–3 issues, skip duplicate headlines (if none on disk, dedup vs known prior headlines).
2. **Two parallel batches** (EN + ZH) via WebSearch+WebFetch; keep only verified real URLs/dates; cover papers, tech news, magazine, editorial/policy.
3. **Curate 25–30 items across 9 sections**: 00 头条速览 · 01 物理与量子 · 02 人工智能 · 03 生命科学与医学 · 04 能源与材料 · 05 空间与天文 · 06 气候与环境 · 07 顶刊论文精选 · 08 社评与政策. Each item: 国内/国际 tag, institution, journal, date, real link.
4. **Color by weekday** (Mon=0…Sun=6): 0 科技蓝 #2563eb/#1d4ed8 · 1 量子紫 #7c3aed/#6d28d9 · 2 能源橙 #ea580c/#c2410c · 3 生命绿 #059669/#047857 · 4 宇宙青 #0891b2/#0e7490 · 5 暗夜红 #dc2626/#b91c1c · 6 流金 #ca8a04/#a16207.
5. **HTML**: theme vars, hero 00, 8 card-grid sections, footer ≥20 grouped source links, responsive.
6. **Verify** via `python3 -m http.server` on 8090–8099 (never 8088/8999/16000): no console errors; 9 sections + 25–30 items; accent = weekday theme; ≥20 footer links no empty href; no horizontal overflow; every item has 4 meta fields. Then stop server.
7. **Deliver**: `computer://` link + 3–5 bullet highlights.

## Guardrails
No fabricated links/dates; prefer primary sources; factual one-line summaries; 国内/国际 ~1:1.
