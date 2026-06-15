# Manluen SEO Article — Reference

本目录的辅助参考文件，由 `manluen-seo-article` SKILL.md 调用。

## 文件清单

| 文件 | 用途 |
|------|------|
| `company-profile.md` | manluenpack.com 企业画像锚定（防止调研偏题） |
| `channel-protocol.md` | 多渠道调研协议（每个渠道返回什么格式） |
| `title-template.md` | 3 个标题推荐的输出格式模板 |
| `image-prompts.md` | matrix_generate_image 提示词库（按段落类型） |

## 调用顺序

1. SKILL.md 启动
2. 读取 `company-profile.md` → 锁画像
3. 读取 `channel-protocol.md` → 跑调研
4. 读取 `title-template.md` → 输出 3 候选
5. 用户选定 → 调用 article-creator 写文章
6. 读取 `image-prompts.md` → 配图
7. 调用 wp-post 发布
