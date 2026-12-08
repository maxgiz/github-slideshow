---
name: "daily-stem-report"
description: "Generates a daily Chinese-language STEM frontier digest as a polished self-contained HTML report, covering papers, news, journals and editorials from China and abroad. Invoke when the user asks for a daily/weekly STEM or science news report, 科学前沿日报, 科技日报, or research roundup."
---

# 每日 STEM 科学前沿日报

把「检索 → 筛选 → 分领域编排 → HTML 排版 → 渲染验证」固化为一条可复用流水线。产出物是一份自包含的中文 HTML 日报，覆盖国内外论文、科技新闻、学术杂志与社评。

## 适用场景

- 用户说「生成今天的日报」「每日 STEM 前沿」「科技日报」「科学新闻汇总」
- 用户希望按天/按周持续追踪科研动态
- 用户需要可分享、可归档的科学资讯页面

## 产出规范

| 项目 | 要求 |
| --- | --- |
| 语言 | 简体中文（专有名词保留英文原名） |
| 目录 | `/workspace/stem-daily-YYYYMMDD/` |
| 主文件 | `stem-daily-YYYYMMDD.html` |
| 动态数量 | 25–30 条，国内 ≥ 10 条，国际 ≥ 14 条 |
| 板块 | 9 个（00–08），见下 |
| 来源 | 每条正文末尾带上标引用，页脚 `ol` 至少 20 条可点击链接 |
| 验证 | 必须用浏览器实际渲染检查，不通过不交付 |

## 执行流程

### 第 1 步：确定日期与去重基线

1. 取当前系统日期，生成 `REPORT_DATE`（YYYYMMDD）与中文日期（含星期）。
2. 用 `Glob` 查找 `/workspace/stem-daily-*/` 下已有报告，记录最近 2–3 期已收录的标题。
3. 新一期**不得重复**近期已收录的条目；若确有重大进展（如后续数据更新），需在正文标注「进展更新」。

### 第 2 步：并行检索

用 `WebSearch` 分 2 批并行检索，每批 4 条，覆盖中英文：

**第一批（通用 + 国内）**
```
STEM science breakthrough news {Month} {Day} {Year} latest research
中国 科技 前沿 {年}年{月}月{日}日 中科院 最新成果
Nature Science paper {Month} {Day} {Year} published study
中科院 科研进展 {年}年{月}月 Nature 论文
```

**第二批（分领域 + 社评）**
```
AI artificial intelligence news {Month} {Day} {Year} model release
biology medicine clinical trial breakthrough {Month} {Year} Cell Science
space astronomy discovery {Month} {Day} {Year} telescope launch
climate energy materials breakthrough {Month} {Year} COP
```

补充要点：

- 每条检索取回 6–8 条结果即可，不要反复重试同一 query。
- 检索结果若出现**晚于今天**的日期，视为索引噪声，丢弃。
- 优先采纳有明确机构、期刊名、日期的结果（如 `Nature`、`Cell`、`Science`、`中科院`、`MIT News`、`NIH`、`ESA`）。
- 每条素材必须记录：**标题 / 机构 / 期刊或媒体 / 日期 / URL**，供后续引用。

### 第 3 步：分领域归档

按下表归类，每类目标 3–5 条；不足时宁可该类少一条，也不要编造。

| 编号 | 板块 | 典型内容 |
| --- | --- | --- |
| 00 | 头条速览 | 4 张卡片，从下面各板块挑最重要的 4 条 |
| 01 | 物理与量子 | 量子计算、凝聚态、粒子物理、光学、超导、精密测量 |
| 02 | 人工智能 | 模型发布、AI for Science、算力、AI 安全与治理 |
| 03 | 生命科学与医学 | 临床试验、基因编辑、细胞治疗、神经科学、药物审批 |
| 04 | 能源与材料 | 光伏、储能、核能、催化、超材料、绿色化工 |
| 05 | 空间与天文 | 发射任务、望远镜成果、系外行星、宇宙学 |
| 06 | 气候与环境 | 气候大会、极端天气、生态、碳捕集 |
| 07 | 顶刊论文精选 | 5–6 篇，标注期刊名与机构 |
| 08 | 社评与政策 | 期刊社论、科学政策、科研评价、国际比较 |

**去重规则**：同一成果若同时属「学科板块」与「顶刊论文」，两处都保留但措辞不同——学科板块讲**发现与意义**，顶刊板块讲**期刊、方法与数据**。

### 第 4 步：内容写作规范

每条动态固定三段式结构：

```html
<div class="news-item phys">
  <div class="item-head">
    <h3>标题（≤ 24 字，动词开头或名词短语，不用问句）</h3>
    <span class="badge cn">国内</span>
  </div>
  <div class="source-line">机构 · 期刊/媒体 · 2026-11-18</div>
  <p>一段话 80–140 字：先给结论，再给关键数据，最后给意义。
    关键数字/术语用 <span class="key">…</span> 包裹，每段 1–2 处。
    <sup><a href="#cite-N">[N]</a></sup></p>
</div>
```

硬性要求：

- **badge**：国内成果 `cn`（红），国际成果 `intl`（蓝）。
- **key 高亮**：每段最多 2 处，优先高亮**数字**（倍数、百分比、距离、时间）。
- **不夸大**：不用「颠覆」「革命性」「世界第一」等词，除非原文明确表述「全球首个」。
- **不确定的细节不写**：宁可少一个数字，也不要编造实验细节。
- 中文标题使用中文标点；英文期刊名保留原名且不加书名号。

### 第 5 步：脚手架与字体

```bash
bash /data/user/plugins/trae-remote-official/html-report-presentation/0.1.0/skills/html-report/scripts/new-report.sh \
  stem-daily-YYYYMMDD /workspace

cp <skill-dir>/canvas-fonts/WorkSans-Regular.ttf \
   <skill-dir>/canvas-fonts/WorkSans-Bold.ttf \
   <skill-dir>/canvas-fonts/BigShoulders-Bold.ttf \
   <skill-dir>/canvas-fonts/JetBrainsMono-Regular.ttf \
   <skill-dir>/canvas-fonts/JetBrainsMono-Bold.ttf \
   /workspace/stem-daily-YYYYMMDD/_shared/fonts/
```

`<skill-dir>` = `/data/user/plugins/trae-remote-official/html-report-presentation/0.1.0/skills/html-report`

### 第 6 步：配色轮换

每期换一套主色，避免视觉疲劳。按日期轮换：

| 序 | 主题 | `--accent` | `--accent2` | Hero 渐变 |
| --- | --- | --- | --- | --- |
| 0 | 深蓝科技 | `#0ea5e9` | `#8b5cf6` | `#0f172a → #1e293b` |
| 1 | 青绿实验 | `#0f766e` | `#ea580c` | `#042f2e → #0c4a6e` |
| 2 | 靛紫学术 | `#4c1d95` | `#d97706` | `#1e1b4b → #4c1d95` |
| 3 | 酒红编辑 | `#8c1c34` | `#b8860b` | `#1c0d12 → #7a1730` |

选定后把色值写入 `:root`，正文 CSS **只允许**用 `var(--*)`，不得出现硬编码色值。

### 第 7 步：页面结构

```
hero（eyebrow + h1 + subtitle + meta 三项）
stats（4 格：板块数 / 国内 / 国际 / 顶刊论文数）
toc（9 条锚点，两列自适应）
section 00–08（每节 section-head 带大号编号 + 英文小标）
footer.sources（ol，每条 id="cite-N"）
```

必需的排版细节：

- `sup a` 上标引用、`footer .sources .src-url` 强制 `word-break: break-all`。
- 移动端 `@media (max-width: 640px)` 收敛单列。
- `@media print` 下 `news-item { break-inside: avoid }`，hero 保留深色。
- 原生支持锚点跳转，`html { scroll-behavior: smooth }`。

### 第 8 步：渲染验证

```bash
cd /workspace/stem-daily-YYYYMMDD && python3 -m http.server 8093
```

端口选择：从 **8090–8099** 中挑一个空闲端口，避开系统保留端口（8088、8999、16000）。启动后交给浏览器子代理检查。

检查清单（逐项 PASS/FAIL）：

1. Hero 渐变与主标题正确
2. 目录 9 条、编号 00–08
3. 头条 4 张卡片内容正确
4. 至少抽查 2 个板块的关键条目存在
5. 页脚来源条数与链接可点击
6. 字体已加载、卡片无重叠、中文无乱码

验证通过后 `StopCommand` 关闭服务，交付 `computer://` 链接。

## 交付话术

正文输出保持精简，结构固定：

```
📄 [STEM 科学前沿日报 · YYYY年M月D日](computer:///workspace/...)

## 本期亮点（N 条动态）

| 领域 | 今日头条 |
| --- | --- |
| ... 8 行 ... |

### 设计说明
（配色、来源条数、与上期的差异，1–2 句）
```

## 持续化建议

若用户要求「每天自动生成」，提示可用 `Schedule` 创建定时任务，周期设为每日固定时刻，指令为「生成今天的 STEM 日报」并携带本 skill 名称。不要擅自创建定时任务，需用户确认。

## 常见问题

| 现象 | 处理 |
| --- | --- |
| 检索结果日期混杂 | 只取 ≤ 今天的条目，未来日期视为索引噪声 |
| 国内素材不足 | 换「中科院 + 具体研究所」或「高校 + 具体成果」再搜一轮，仍不足则该板块减量 |
| 用户要求补足某领域 | 单独针对该领域补搜 1–2 条 query，不做全量重跑 |
| 字体未生效 | 确认 `_shared/fonts/` 五个 ttf 齐全、`@font-face` 路径为 `./_shared/fonts/` |
| 端口占用 | 换 8090–8099 内其他端口，勿改动系统进程 |
