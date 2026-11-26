# 高考化学真题卡 · 公开引用索引

**Cognifair** · 墨墨记忆卡牌组《【27高考化学】5年真题 · 各地选择题分类全刷》

1171 道真题（2022–2026，92 套卷）/ 93 个考点 / 21 章，全部免费公开引用。

## 给 Agent 的入口（纯 JSON，无鉴权）

| 用途 | URL |
|---|---|
| 主索引（考点 → root_id） | `https://cdn.jsdelivr.net/gh/Cognifair/chem-exam-index@v1/points.json` |
| 元信息（章清单、题量） | `https://cdn.jsdelivr.net/gh/Cognifair/chem-exam-index@v1/index.json` |
| 逐题分片（题干/选项/答案） | `https://cdn.jsdelivr.net/gh/Cognifair/chem-exam-index@v1/chapters/<文件名>` |
| 备用线路 | `https://raw.githubusercontent.com/Cognifair/chem-exam-index/v1/points.json` |

## 引用语法

```
[Card#ID/<root_id>#<显示文字>]
```

- 只能用 `root_id`（`mkjr_` 开头），不要用 card_id（`mkjc_` 开头）；
- ID 大小写敏感；一条引用最多用短横线串 5 个 root_id；
- 显示文字建议「年份省份·考点」。

## 字段

`root_id` / `chapter` / `points` / `province` / `year` / `type` / `answer` / `stem` / `options` /
`has_media` / `ref`。索引只含题干、选项、答案、考点；**不含解析与插图**，解析请点引用进牌组看。

## 边界

- 真题文字版权归原命题方，本索引仅用于题目定位与学习检索。
- `root_id` 稳定：改卡不影响，删卡会使引用失效。
- 版本：当前 `v1`。
