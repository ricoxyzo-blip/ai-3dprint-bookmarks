# 3D打印 & AI 网络收藏夹

免登录、已去重、带**精确发布日期（YYYY-MM-DD）**的精选收藏库：
- **精选主清单（233 条）**：AI 仅保留 **2026年10月起（12月置顶先看）**；**3D打印创意、建模、工具、工艺与 AI+3D 跨界全量保留**；另含 **26 个系列合集**。
- **旧 AI 归档（252 条）**：2026年9月及更早的纯 AI 已移入独立归档分组，默认不在主视图和 `favorites.md` 里干扰视野。

- **网页版直接看（免登录）**：[https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/)
- **最近 30 条速览**：[https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/?group=latest](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/?group=latest)（[latest.md](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/latest.md) · [latest.json](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/latest.json)）
- **给 AI 读的入口（llms.txt）**：[https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/llms.txt](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/llms.txt)
- **精选主清单 Markdown**：[https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/favorites.md](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/favorites.md)
- **全量 JSON（带 `tier` 区分主清单/归档）**：[https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/favorites.json](https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/favorites.json)

## 分类统计

| 分类 | 分层 | 条数 | 说明 |
|---|---|---:|---|
| [12月 AI 先看（置顶）](groups/ai-dec-2026.md) | 精选主视图 | 18 | 2026年12月最新发布的 AI / Agent / AIGC 内容，优先阅读 |
| [10–11月 AI 值得看](groups/ai-oct-nov-2026.md) | 精选主视图 | 43 | 2026年10月–11月仍有参考价值的 AI / Agent / 编程 / AIGC 内容 |
| [AI + 3D 跨界建模与打印](groups/ai-3d-crossover.md) | 精选主视图 | 28 | GPT/Gemini/Claude/Astra/Codex 驱动 Blender/SW/Creo/SU/ZBrush、BlenderMCP 与世界模型（全时段保留） |
| [3D打印 · 切片工艺与参数](groups/3d-process-slicing.md) | 精选主视图 | 29 | 支撑、桥接、悬垂、Z缝、表面光滑、木纹/钻石纹、TPU/PETG、收缩补偿与层高（全时段保留） |
| [3D打印 · 生成器与效率工具](groups/3d-generators-tools.md) | 精选主视图 | 20 | 影子灯/收纳盒/干燥盒/拼图/地图生成器、自动摆盘、拓竹助手、Lumina 叠色与 BumpMesh（全时段保留） |
| [3D打印 · 建模教程与结构作品](groups/3d-modeling-works.md) | 精选主视图 | 69 | Fusion360/Shapr3D/Blender 建模、卡扣/铰链/齿轮、实用收纳、创意玩具与模型图纸（全时段保留） |
| [精选合集 · 3D打印与建模](groups/3d-collections.md) | 精选主视图 | 9 | 系列更新的 3D打印图纸、创意分享、AI 建模与 Fusion360 教学合集（9个） |
| [精选合集 · AI / 编程 / 开源](groups/ai-collections.md) | 精选主视图 | 17 | 系列更新的 AI 工具箱、Codex、GitHub 每周热点、AI 视频教程与科创作品合集（17个） |
| [归档 · 旧 AI（2026-09及以前）](groups/ai-archive-old.md) | 旧归档 | 252 | 2026年9月及更早的纯 AI 内容（已从默认主视图隐藏，仅保留归档备查） |

## 怎么喂给不同 AI

直接把下面的链接发给 ChatGPT / Claude / Gemini / DeepSeek / Codex / Antigravity 即可：

``text
请读取我的在线收藏夹索引：https://ricoxyzo-blip.github.io/ai-3dprint-bookmarks/llms.txt
（AI 部分只需看 2026-10 之后且 12 月优先；3D打印全量都在主清单里。只需某类时直接读对应 groups/*.md。）
``

## 后续怎么更新（含增量同步与单条追加）

### 方式一：对任意 AI 说一句增量同步
``text
帮我增量更新在线收藏夹：https://github.com/ricoxyzo-blip/ai-3dprint-bookmarks
要求：只读扫描抖音「收藏 -> 视频」最顶部最新 1~2 屏，按作品 id 与 favorites.json 去重；AI 仅保留 2026-10 起（12月先看），3D打印全量保留，更新 favorites.json、favorites.md、latest.*、groups/* 与 index.html 后推送到 main。
``

### 方式二：刷到单条好内容直接追加
直接把抖音视频/图文/合集链接发给 AI，说：「把这条加进在线收藏夹并更新到 main」。

### 方式三：手动编辑仓库
按 `{ id, kind, group, tier, subtopic, title, author, url, source, pub_date }` 写入 `favorites.json` 并刷新对应静态文件后 `git push`，GitHub Pages 约 20~30 秒自动生效。
