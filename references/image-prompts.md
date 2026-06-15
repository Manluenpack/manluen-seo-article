# Image Prompt Library

按文章段落类型划分的提示词库。用 `matrix_generate_image` 生成，提示词统一公式：

```
photo of {subject}, {scene}, {lighting}, commercial photography, food packaging industry, high resolution, no text, no watermark
```

## 段落类型 → 提示词映射

### Hero 图（开篇）

| 段落内容 | 提示词 |
|---------|--------|
| 合规 / 监管 | "FDA and EU compliance documents on desk next to disposable sushi tray and bento box, professional studio lighting, corporate photography" |
| 选材对比 | "Three rows of plastic food containers: PP bento box, OPS sushi tray, PET clamshell, arranged on white background, top-down product photography" |
| 趋势 / 行业 | "Aerial view of modern food packaging production line, plastic containers moving on conveyor belt, factory floor, clean industrial photography" |
| 应用案例 | "Disposable sushi tray filled with fresh sushi on wooden table, overhead shot, restaurant photography, soft natural light" |

### 段落配图（按 H2 内容）

#### H2 = "Market Overview" / "数据图表"
提示词: "Infographic style photo of empty sushi tray next to growth chart visualization, clean white background, business presentation photography"

#### H2 = "Compliance & Regulation" / "法规"
提示词: "Close-up of official regulatory document next to food contact plastic sample, professional legal photography, document and sample on wood desk"

#### H2 = "Material Comparison" / "材质对比"
提示词: "Side-by-side comparison of PP, OPS, PS, PET plastic food containers, all with FDA label, product photography on neutral background"

#### H2 = "Manufacturing Process" / "生产工艺"
提示词: "Inside view of plastic food container thermoforming machine in operation, worker inspecting sushi tray, factory floor, industrial photography"

#### H2 = "Application Scenarios" / "应用场景"
- 寿司店：提示词 = "Busy sushi counter with OPS plastic trays displaying fresh sushi, restaurant photography, warm lighting"
- 餐饮外卖：提示词 = "Takeout bento boxes stacked ready for delivery, modern restaurant kitchen background, food service photography"
- 超市：提示词 = "Supermarket prepared food section with disposable plastic containers, retail photography, bright lighting"
- 派对 / 聚会：提示词 = "Party table setting with plastic serving trays, celebration background, event photography"

#### H2 = "Quality Control" / "品质控制"
提示词: "Quality inspector checking plastic food containers with caliper, clean laboratory setting, QC photography"

#### H2 = "Sustainability" / "可持续（仅在合规框架内讨论）
提示词: "Recyclable plastic food containers sorted in bins, environmental theme, sustainability photography, clean and bright"

#### H2 = "Conclusion" / 结尾 CTA
提示词: "Professional contact desk with sample sushi tray and business card, modern office, B2B photography, inviting tone"

## 配图决策算法

对每个 H2 段：

```
1. 该段标题匹配上面的某个场景吗？
   ├─ 是 → 用对应提示词生成
   └─ 否 → 用通用公式："photo of {从段标题提取的名词}, related to disposable food packaging, commercial photography"

2. 这段适合放真实产品图吗？
   ├─ 是 → 用户上传或从 manluenpack.com 拉产品图
   └─ 否 → 用 AI 图

3. 一篇 2-4 张，不超过 4 张
```

## 强制约束

- 所有 AI 图生成后必须用 `gemini-watermark-remover` 去水印（如果用了 Gemini 模型）
- 图片尺寸统一 1200x800 (3:2) 或 1600x900 (16:9)
- 文件格式 webp 或 png
- alt 文本必须包含主关键词或长尾关键词（用于 SEO）
- 不要在图片里出现文字（提示词最后加 `no text`）

## 调用方式

```bash
# 生成图片
mavis mcp call matrix matrix_generate_image '{"prompt":"<上面的提示词>","size":"1600x900","output_path":"<workspace>/content/<slug>/images/01-hero.png"}'

# 去水印（如果是 Gemini 生成的）
mavis mcp call gemini-watermark-remover gemini_remove_watermark '{"input_path":"...","output_path":"..."}'
```

## 失败回退

- matrix_generate_image 报错 → 跳过该张图，记录到 publish-log，文章照常发
- 去水印失败 → 直接用原图，不阻塞
- 用户给的真实产品图分辨率太低 → 提示用户换高清版
