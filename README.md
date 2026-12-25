# 3D打印 & AI 网络收藏夹

免登录、已分类、**最新排最上面**的 3D打印与 AI 灵感/教程收藏库，共 **485** 条去重链接（含旧收藏夹、系列合集与早期补漏）。

- **网页版直接看（免登录）**：[https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/)
- **最近 30 条速览**：[https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/?group=latest](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/?group=latest)（AI 直读：[latest.md](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/latest.md) · [latest.json](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/latest.json)）
- **给 AI 读的入口（llms.txt）**：[https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/llms.txt](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/llms.txt)
- **完整 Markdown**：[https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/favorites.md](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/favorites.md)
- **完整 JSON**：[https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/favorites.json](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/favorites.json)

## 分类统计

| 分类 | 条数 | 说明 |
|---|---:|---|
| [AI + 3D 跨界建模与打印](groups/ai-3d-crossover.md) | 28 | GPT/Gemini/Claude/Astra/Codex 驱动 Blender/SW/Creo/SU/ZBrush、BlenderMCP、AI 生成 3D 优化与世界模型 |
| [3D打印 · 切片工艺与参数](groups/3d-process-slicing.md) | 29 | 支撑、桥接、悬垂、Z缝、表面光滑、木纹/钻石纹、TPU/PETG、收缩补偿、层高、G-code 与批量排版 |
| [3D打印 · 生成器与效率工具](groups/3d-generators-tools.md) | 20 | 影子灯/收纳盒/干燥盒/拼图/地图生成器、自动摆盘、拓竹助手、Lumina 叠色、BumpMesh 与离线工具 |
| [3D打印 · 建模教程与结构作品](groups/3d-modeling-works.md) | 69 | Fusion360/Shapr3D/Blender 建模、卡扣/铰链/齿轮/结构件、实用收纳、创意玩具、模型图纸与开源机械 |
| [AI · Agent / Skill / MCP / VibeCoding](groups/ai-agents-coding.md) | 126 | Antigravity、Codex、Claude Code、Grok Bot、Skills Hub、MCP、Orca、GitHub 开源、Obsidian+AI 与硬件联动 |
| [AI · 通用工具、提示词与效率工作流](groups/ai-workflow-efficiency.md) | 78 | 提示词心法、去 AI 味、Coze 扣子、数据抓取 Crawl4AI/Firecrawl、自媒体选题/剪辑/运营、大模型评测与订阅 |
| [AI · 生图、生视频与导演控镜](groups/ai-image-video.md) | 78 | Nano Banana、即梦/Octo、可灵、Seedance、Seedream、Veo、Midjourney、LibTV、运镜/分镜/资产库/声音与调色 |
| [AI · 创意短片、二创与科普案例](groups/ai-content-showcase.md) | 31 | Vibe 知识大赏、历史人文科普、动漫二创、AI 短剧、搞笑小剧场与商业广告视觉成片 |
| [精选合集 · 3D打印与建模](groups/3d-collections.md) | 9 | 系列更新的 3D打印图纸、创意分享、AI 建模与 Fusion360 教学合集（共 9 个） |
| [精选合集 · AI / 编程 / 开源](groups/ai-collections.md) | 17 | 系列更新的 AI 工具箱、Codex、GitHub 每周热点、AI 视频教程与科创作品合集（共 17 个） |

## 怎么喂给不同 AI

直接把下面的链接发给 ChatGPT / Claude / Gemini / DeepSeek / Codex / Antigravity 即可：

``text
请读取我的在线收藏夹索引：https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/llms.txt
（如果只需要某类内容，优先读取对应 groups/*.md 或 groups/*.json，省上下文。）
``

## 后续怎么更新（含增量同步与单条追加）

### 方式一：对任意 AI 说一句增量同步
``text
帮我增量更新在线收藏夹：https://github.com/ricoxyzo-blip/ai-3dprint-bookmarks
要求：只读扫描抖音「收藏 -> 视频」最顶部最新 1~2 屏，按作品 id 与 favorites.json 去重，新增条目归入现有 10 个分组并按 id 降序排最上面，同步更新 favorites.json、favorites.md、latest.json、latest.md、groups/* 与 index.html 后推送到 main。
``

### 方式二：刷到单条好内容直接追加
直接把抖音视频/图文/合集链接发给 AI，说：「把这条加进在线收藏夹并更新到 main」。

### 方式三：手动编辑仓库
将新条目按 `{ id, kind, group, title, author, url, source, era }` 写入 `favorites.json`，同步刷新 `latest.*`、`favorites.md`、`groups/<slug>.*` 与 `index.html` 内嵌 JSON 后 `git push`，GitHub Pages 约 20~30 秒自动生效。
