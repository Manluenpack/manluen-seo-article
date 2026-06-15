---
name: manluen-seo-article
description: "manluenpack.com 端到端 SEO 文章发布流水线：用户给关键词/想法 → 多渠道调研（Serper/官方源/社交/趋势平台）→ 结合企业画像生成 3 个标题推荐附理由 → 用户选定 → 文章写作 → SEO 优化（≥75/100）→ 按段落智能配图（先询问是否有产品图）→ 转 HTML → 上传 → 直接 publish → 返回文章 URL。Use when user wants to publish a new article / blog post / press release / case study / market trend from a topic or keywords directly to the website."
---

# Manluen SEO Article

manluenpack.com 专用的「从想法到上线」端到端流水线。对外只暴露一条命令，对内自动串起调研 → 选题 → 写作 → SEO → 配图 → 发布。

## Keywords

article publish, blog post auto-publish, write and publish article, content pipeline, end-to-end article, write blog and post, publish to wordpress, 写文章发布, 自动发文, 一键发布文章, 端到端内容流水线

## 何时使用本 skill

- 用户给了关键词或写作想法，想直接出一篇能搜得到、能卖货的文章
- 用户希望减少决策：「写啥 → 调研 → 标题 → 写 → SEO → 配图 → 发」一步到位
- 用户希望尽量自动化，跑完直接 publish（不再单独让我 review draft）

## 何时不要使用本 skill

- 用户只想写但不发布 → 用 `article-creator`
- 用户已有完整 HTML / Markdown 文章，只想上传到 WP → 用 `wp-post`
- 用户只想调研不写作 → 用 `deep-research`
- 用户只想优化一篇已写好的文章 → 用 `seo-geo-optimizer`
- 用户只想生成小红书/抖音/公众号文案 → 用 `social-media-content-creator`

## 整体流水线（10 步）

```
[用户输入] 关键词 / 写作想法
     │
     ▼
1. 确认企业画像（manluenpack.com 是 PP/PS/OPS 一次性食品塑料包装工厂）
     │
     ▼
2. 多渠道调研
     ├─ Serper / Google SERP（搜索量、竞品文章）
     ├─ 监管/标准官方源（FDA / EU / ISO / 行业法规）
     ├─ 社交聆听（微信公众号 / X / LinkedIn）
     └─ 趋势平台（Google Trends / Statista / Smithers / 行业报告）
     │
     ▼
3. 交叉验证 + 关联企业画像
     ├─ 剔除跟公司产品线 / 客户群不相关的方向
     └─ 标注「贴合度」分（High / Mid / Low）
     │
     ▼
4. 输出 3 个标题推荐 + 理由
     ├─ 角度 A（合规 / 监管）
     ├─ 角度 B（应用 / 选材）
     └─ 角度 C（趋势 / 行业洞察）
     │
     ▼
5. 【阻塞点】用户选定标题（ask_user 或对话回复）
     │
     ▼
6. 调用 article-creator 写作（type: New Releases / Applications / Market Trends）
     │
     ▼
7. SEO 优化（调用 seo-geo-optimizer / article-creator 的 seo_optimizer.py）
     ├─ 目标 ≥ 75/100
     └─ 不达标 → 调 → 再评分
     │
     ▼
8. 智能配图（按段落 + 用户输入）
     ├─ 先询问用户：本轮是否有真实产品图？
     ├─ 有 → 用产品图（按段落内容挑对应图）
     ├─ 没有 → 用 matrix_generate_image 按段落生成
     └─ 混合 → 段落配段落图，产品图覆盖能挂产品图的段
     │
     ▼
9. Markdown → HTML（按 wp-post 规范：无内联样式、表格用 thead/tbody）
     │
     ▼
10. 上传到 WordPress → 直接 publish
     ├─ 调 wp-post skill
     ├─ pre-check: GET categories + tags → 按 article type 挑
     ├─ 上传图片 → 上传文章 → status: publish
     └─ 返回最终 URL 给用户
```

## 关键设计

### 1. 企业画像锚定（防止偏题）

每次调研必须用 `manluenpack.com` 真实画像做过滤器：

| 维度 | 锚定值 |
|------|--------|
| 产品线 | PP/PS/OPS 一次性食品塑料包装 |
| 核心 SKU | Sushi Trays / Bento Boxes / Clamshell Containers / Bowls / Togo Boxes / Party Trays |
| 材质 | 100% virgin, BPA-free, FDA + EU 合规 |
| 客户群 | 北美/欧洲进口商、超市、餐饮、寿司店、便利店 |
| 不应触达 | 工业包装、医药包装、奢侈品包装、生物降解（不在现有产品线） |

如果调研结果偏离产品线 / 客户群 → 直接淘汰该方向，不进入标题推荐池。

### 2. 多渠道调研协议

每个渠道给的是「数据 + 链接 + 时间戳」，不解读、不捏造。返回结构：

```json
{
  "channel": "serper|official|social|trends",
  "topic": "...",
  "findings": [
    {"title": "...", "url": "...", "date": "...", "relevance": "High|Mid|Low", "snippet": "..."}
  ],
  "summary": "一句话总结这个渠道对选题的启示"
}
```

**Serper / Google**（mcp `serper`）：搜索主关键词，找 top 5-10 竞品文章
- 看竞品都在写什么角度、用了哪些 H2、缺什么
- 提取 SERP features（People Also Ask、Related Searches）

**官方源**：FDA、EU EUR-Lex、ISO、CPSC、加州 AB 793、USP 等
- 适用于合规类（Market Trends 角度 A）
- 直接引用法规原文 + effective date

**社交聆听**：
- 微信公众号（用 `wechat-article-search` skill）
- X / LinkedIn（用 `web_search` 或 `x-link-reader`）
- 看行业 KOL 最近的讨论焦点

**趋势平台**：
- Google Trends（搜索量趋势、地域分布）
- Statista / Smithers / Grand View Research 等公开报告
- 不付费查报告，只用公开摘要

### 3. 标题推荐格式（3 个 + 理由）

每条推荐必须包含：

```
方向 A — 角度：合规 / 监管
候选标题: "Plastic Food Packaging Compliance 2026: What Importers Must Know"
主关键词: plastic food packaging compliance 2026（搜索量 XXX，竞争 XXX）
理由:
  - 贴合产品线：★★★★★（直接对应 PP/PS/OPS 食品包装）
  - 商业意图：导入商搜索 → 高转化路径
  - 内容角度：监管 + 实操 + 选材三合一
  - 竞品差距：当前 top 10 文章只覆盖 FDA / EU 一边，本文做交叉对照
潜在风险: 监管变化快，需在文中标注 effective date
```

每个候选都要带：主关键词、贴合度（1-5 星）、商业意图、竞品差距、潜在风险。

### 4. 阻塞点：用户选定

3 个候选 + 1 个 "Others..." 让用户回复。**不替代用户做决定**，这是整个流水线唯一的人工节点。

### 5. 写作调用

选定后：

```
type = 根据候选角度自动映射：
  - 角度 A 合规 → Market Trends
  - 角度 B 应用 → Applications
  - 角度 C 趋势 → Market Trends
模板 = references/{type}.md（沿用 article-creator 模板）
执行 = load article-creator skill → 走它的 6 步流程
```

但本 skill 的额外要求：
- 主关键词必须在 title、H1（虽然 article-creator 禁止 H1，但 SEO 评分仍会查标题）、第一段、URL slug、meta description 都出现
- 内链必须从 manluenpack.com sitemap 找（避免链竞品），外链用官方源 / 行业权威
- 不要在标题里写 "FDA, EU PPWR" 这类主体名（沿用 article-creator 规则）

### 6. SEO 优化循环

```bash
python ~/.mavis/skills/article-creator/scripts/seo_optimizer.py \
  content/<slug>/article.md \
  "<primary_keyword>" \
  "<secondary,keywords,list>"
```

**目标 ≥ 75/100**，不达标就调整：
- 关键词密度太低 → 在 H2、表格标题、首段、alt 文本里加自然出现
- 标题字符超 60 → 改写
- meta description 字符不符 → 重写
- 缺内部 / 外部链接 → 补
- 缺数据卡片 / 对比表 → 补

最多跑 3 轮，超过 3 轮仍 < 75 → 回到内容层调整结构。

### 7. 智能配图（按段落）

**配图决策树**：

```
对每个 H2 段：
  1. 该段内容是否适合配图？（场景 / 产品 / 数据可视化）
  2. 询问用户：本轮是否有真实产品图？
     ├─ 有 → 用户上传 / 指定路径
     │   └─ 按段内容挑对应的产品图（如果用户没指定就按产品名匹配）
     ├─ 没有 → matrix_generate_image 按段提示词生成
     └─ 部分有 → 已上传的段落用产品图，其余用 AI 图
```

**AI 图生成提示词公式**：
```
photo of {subject}, {scene}, {lighting}, {style}, commercial photography, food packaging industry, high resolution, no text, no watermark
```

**配图数量**：每篇 2-4 张，看段落数量决定。

**强制约束**：
- AI 图必须过 `gemini-watermark-remover` 去水印（如果用了 Gemini 模型）
- 图片尺寸统一 1200x800 或 1600x900
- alt 文本必须包含主关键词或相关长尾

### 8. Markdown → HTML

直接调用 wp-post skill 的 HTML 规范：
- 无内联样式
- `##` → `<h2>`，`###` → `<h3>`
- 表格用 `<table><thead><tbody>` 结构
- 链接只有 `href` 属性
- 图片：`src` 用 WP media URL，`alt` 含关键词，`width/height` 给具体值

配图插入位置：每个 H2 段开头插一张对应的图（如果该段配了图）。

### 9. WordPress 发布（直接 publish）

按 wp-post skill 工作流：

1. **凭据自检**（macOS/Linux 走 bash 风格自检；Windows 走 PowerShell）
2. **pre-check categories**：GET `/wp-json/wp/v2/categories` → 按文章语言挑
   - 英文 → News-en（manluenpack 当前 id=406）
   - 中文 → News（id=1）
3. **pre-check tags**：GET `/wp-json/wp/v2/tags` → 按文章 type 挑
   - New Releases → tag "New Releases"（id=284）
   - Applications → tag "Solutions Center"（id=283）
   - Market Trends → tag "Market Trends"（id=426）
   - 主题 tag（如 EU PPWR / FDA / PFAS）→ 缺失就 POST 创建
4. **上传图片**（按 wp-post skill 的 curl 模板）
5. **上传文章**（`status: "publish"`，不再是 draft）
6. **验证**：GET `/wp/v2/posts/{id}?_embed` 看 `_embedded.wp:term` 确认 terms 正确
7. **返回 URL**：`https://www.manluenpack.com/?p={id}`

### 10. 完成后必须告知用户

回复模板：

```
搞定！直接上线了 👇
📄 标题: {title}
🔗 URL: {url}
🏷️ 分类: {category} | 标签: {tags}
📊 SEO 评分: {score}/100（主关键词密度 {density}%）
🖼️ 配图: {n} 张（AI 生成 / 真实产品图）
```

## 工作目录约定

每次执行在 workspace 下新建目录：

```
content/
  └─ {article-slug}/
       ├─ research/
       │    ├─ serper.json
       │    ├─ official-sources.json
       │    ├─ social-listening.json
       │    └─ trends-platforms.json
       ├─ title-options.md       # 3 个候选 + 理由
       ├─ article.md              # Markdown 源
       ├─ article.html            # WP 上传用的 HTML body
       ├─ post-data.json          # WP 请求体
       ├─ images/
       │    ├─ 01-hero.{png|webp}
       │    ├─ 02-{section}.{png|webp}
       │    └─ ...
       └─ publish-log.md          # 最终 URL + 验证截图
```

## 与子 skill 的协作

| 阶段 | 调用 skill | 接管什么 |
|------|-----------|---------|
| 调研 + 选标题 | 本 skill 自管（多 MCP + 多个 web 工具） | 全程 |
| 写作 | `article-creator` | 走它的 6 步流程 + 模板 |
| SEO 评分 | `seo-geo-optimizer` 或 `article-creator/scripts/seo_optimizer.py` | 二选一；推荐用 article-creator 自带的脚本（已经对接） |
| 配图（AI） | matrix MCP `matrix_generate_image` + `gemini-watermark-remover` | AI 生成 + 去水印 |
| 发布 | `wp-post` | 凭据 + curl + WP REST API |

## 失败回退

| 失败点 | 表现 | 回退 |
|--------|------|------|
| 凭据未设 | wp-post 报错 | 提醒用户去 shell export 三件套（不说值） |
| 调研全空 | 4 个渠道都没结果 | 提示用户换关键词 / 给更具体的方向 |
| 标题推荐用户不选 | ask_user 超时或回 "Other" | 重新跑调研 + 重新推荐 |
| SEO 评分 3 轮不过 | 仍 < 75 | 暂停，问用户是否接受当前分继续发 |
| WP 上传 5xx | 凭据 / 网络问题 | 不重试，让用户检查；保留本地文件等手动 |
| AI 图生成失败 | matrix 报错 | 跳过该张图，继续；记录到 publish-log |

## 强约束（违反会导致 skill 跑不通）

1. **凭据安全**（继承自 wp-post）：禁止在任何 prompt / 文件 / 命令历史中明文出现 `WP_APP_PASSWORD`
2. **标题不带主体名**（继承自 article-creator）：不要在 title 里写 "FDA, EU PPWR, ISO..." 这种列举
3. **内部链接走 sitemap**：https://www.manluenpack.com/post-sitemap1.xml，不能链竞品
4. **不要 H1**：article-creator 规则；markdown 第一个标题必须是 `##`
5. **状态 publish**（本 skill 区别于 wp-post）：用户既然选了这个 skill，意图就是「跑完就上线」，不再 draft
6. **企业画像过滤**：所有调研结果必须过 manluenpack 画像这道关，不贴合的直接砍掉

## 快速命令

```bash
# 一键从关键词到发布（由 skill 内部执行，不直接给用户拼命令）
# 用户只需要说：/manluen-seo-article 我的关键词是 XXX
```

## Notes

- 用户输入可以是中文想法或英文关键词，最终文章用英文输出（沿用 article-creator 规则）
- 每次执行都在 workspace 下新建 `content/{slug}/`，方便用户事后回看
- publish-log.md 必须记录：最终 URL、SEO 分数、分类 ID、标签 ID 列表、配图列表（含 alt）
- 用户说"重写"或"再发一篇" → 走完整流程，不复用之前的研究（除非用户明确指定）
