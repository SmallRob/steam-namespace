# steam-namespace

Steam 系列用户脚本（`steamplus-kit/steam-scriptcat-scripts`）的**共享库与数据分发仓**。
通过 jsDelivr / raw.githubusercontent 以 `@main` 提供给脚本的 `@require` / `@resource`。

## 目录

| 目录 | 内容 |
|---|---|
| `libs/` | 共享 JS 库（`@require`）：`sglv-plugin-host`、`saa-auth`、`saa-search`、`saa-game-news`、`hub-relay` |
| `data/` | 数据索引与清单（`@resource` / 运行时拉取）：绝版清单、游戏库、中文名索引、挂刀比价索引、HLTB 索引、Epic 免费、PS Plus、年度数据、技能库等 |
| `prompts/` | AI 提示词模板（JSON） |

## 用法（CDN）

```
库    https://cdn.jsdelivr.net/gh/steamplus-kit/steam-namespace@main/libs/<file>.js
数据  https://cdn.jsdelivr.net/gh/steamplus-kit/steam-namespace@main/data/<file>.json
技能  https://raw.githubusercontent.com/steamplus-kit/steam-namespace/refs/heads/main/data/saa-skills.json
```

## 说明

- 本仓只放**分发副本**（成品库与数据），构建流程与抓取脚本不入本仓。
- 数据按 `@main` 跟随更新；jsDelivr 对分支引用有缓存（约 12 小时），客户端应配合本地缓存与 `digest` 判定新旧。
- 各数据文件的字段含义、缺值语义与覆盖口径，见 `data/*.README.md`。
