# Multi-Channel Research Protocol

调研阶段跑 4 个渠道，每个渠道返回统一 JSON 结构。最终在 `title-options.md` 里汇总。

## 渠道总览

| 渠道 | 工具 | 适用选题 |
|------|------|---------|
| Serper / Google SERP | `mavis mcp call serper` 或 `web_search` | 所有选题 |
| 官方源（监管/标准） | `webfetch` + RSS / 直接拉 | 合规类（角度 A） |
| 社交聆听 | `wechat-article-search` + `web_search` | 趋势类（角度 C） |
| 趋势平台 | `web_search` 限定 site: | 数据 / 报告（角度 C） |

## 通用返回结构

```json
{
  "channel": "serper|official|social|trends",
  "query": "原始关键词",
  "executed_at": "ISO 8601 timestamp",
  "findings": [
    {
      "title": "找到的文章/页面标题",
      "url": "https://...",
      "date": "发布日期（如果有）",
      "source": "publisher / 账号名",
      "relevance": "High|Mid|Low",
      "company_fit": "pass|reject",
      "snippet": "关键摘要（≤200 字符）"
    }
  ],
  "summary": "一句话总结这个渠道对选题的启示",
  "next_step_hint": "下一步建议（如有）"
}
```

`company_fit` 通过 company-profile.md 的白/黑名单判定。

## 渠道 1: Serper / Google SERP

```bash
mavis mcp call serper search '{"q":"<primary_keyword>","num":20}'
mavis mcp call serper search '{"q":"<primary_keyword> 2026","num":20}'
mavis mcp call serper search '{"q":"<primary_keyword> importer","num":20}'
```

提取：
- top 10 自然结果（title + url + snippet + date）
- People Also Ask（看用户问什么）
- Related Searches（看长尾）

**分析输出**：
- 竞品都在写什么角度（监管？选材？趋势？案例？）
- 竞品用了什么 H2 结构
- 竞品缺什么 / 没覆盖什么（这是我们的差异化机会）
- SERP feature 有没有（featured snippet、image pack、video）

## 渠道 2: 官方源（监管/标准）

直接拉原文（不二次解读）：

| 来源 | URL | 适用 |
|------|-----|------|
| FDA Food Contact | https://www.fda.gov/food/food-contact-substances | FDA 合规 |
| EU EUR-Lex FCM | https://eur-lex.europa.eu/ | EU 法规 |
| EU PPWR | https://environment.ec.europa.eu/topics/waste-and-recycling/packaging-waste | EU 包装法规 |
| ISO 22000 / FSSC 22000 | https://www.iso.org/ | 食品安全管理体系 |
| CalRecycle / AB 793 | https://calrecycle.ca.gov/ | 加州回收 |
| USP <659> / <661> | https://www.usp.org/ | 食品包装材料标准 |

**提取**：
- 法规编号（如 EU 2025/40）
- effective date（关键！用于文章里的"合规日历"）
- 适用范围
- 合规要求（limit 值、test 方法）

## 渠道 3: 社交聆听

### 微信公众号
```bash
mavis mcp call wechat-search weixin_search '{"query":"<topic>","page":1}'
```

### X / LinkedIn
```bash
web_search '<topic> 2026 site:linkedin.com'
web_search '<topic> site:x.com'
```

**提取**：
- 行业 KOL 最近的讨论焦点
- 买家在评论区问什么
- 有没有未被满足的需求

## 渠道 4: 趋势平台

### Google Trends
直接查 `web_search '<topic> trend 2024 2025 2026'` + 公开 trends.google.com 截图

### 行业报告（公开摘要）
- Statista：`statista.com <topic> market size`
- Smithers：`smithers.com <topic>`
- Grand View Research：`grandviewresearch.com <topic>`
- Mordor Intelligence：`mordorintelligence.com <topic>`

**注意**：不付费 / 不注册。只用公开摘要 + Google 搜索能拿到的片段。

## 汇总到 title-options.md

跑完 4 个渠道后，写 `research/{channel}.json` 各一份，然后汇总成 `title-options.md`，结构：

```markdown
# 调研汇总 — {用户给的关键词}

## 调研日期
2026-06-15

## 调研概览
- Serper 跑出 X 个结果，X 个高相关
- 官方源找到 X 个法规更新
- 社交渠道 X 个 KOL 在讨论
- 趋势平台 X 个报告

## 方向收敛
经过公司画像过滤后，X 个候选方向进入标题推荐

## 候选方向 A — 合规 / 监管
[Serper 竞品都在写什么]
[官方源关键法规]
[商业意图：导入商搜索痛点]

## 候选方向 B — 应用 / 选材
[Serper 竞品都在写什么]
[买家在评论什么]
[商业意图：采购决策前查询]

## 候选方向 C — 趋势 / 行业洞察
[Google Trends 数据]
[行业报告引用]
[商业意图：行业关注 + 引流]
```

## 失败回退

- 某个渠道 0 结果 → 在 summary 里写"该渠道无新数据"，不影响其他渠道
- 全部渠道都 0 → 提示用户换关键词
- 跑得太慢 → 4 个渠道并发跑（一次 tool call 里并行）
