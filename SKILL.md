---
name: wechat-group-analysis
description: |
  WeChat group chat analysis skill. Pulls authorized group chat records, anonymizes participants, summarizes topics, ranks activity, extracts quotes, and formats reports as Markdown/HTML/PNG/PDF.
  微信群聊总结与分析技能：在用户授权的数据范围内拉取群聊记录，做成员脱敏、话题分析、活跃排行、金句摘录，并输出 Markdown/HTML/PNG/PDF 报告。
agent_created: true
---

# WeChat Group Analysis / 微信群聊分析技能

## Purpose / 用途

Analyze authorized WeChat group chat logs and produce shareable daily or time-range reports.

用于对已授权获取的微信群聊记录进行总结分析，生成适合内部复盘、社群运营、知识沉淀的报告。

## Trigger examples / 触发示例

- "总结今天这个群的聊天记录"
- "把上午 8 点到 12 点半的群聊整理成报告"
- "重点分析刚才关于加班公平性的讨论"
- "Generate a daily WeChat group analysis report"

## Privacy first / 隐私优先

Before publishing or sharing any output:

1. Do not include raw private chat logs unless the user explicitly requests it.
2. Prefer aliases or role labels instead of real names.
3. Remove phone numbers, addresses, account IDs, order numbers, tokens, and private links.
4. Use fictional sample data in public documentation.
5. If a quote may expose a sensitive personal situation, paraphrase it instead of quoting verbatim.

公开发布时必须使用虚构示例，不得包含真实群名、真实成员、真实聊天记录、真实截图或任何可反向识别的信息。

## Recommended workflow / 推荐流程

### 1. Pull messages / 拉取消息

Use a trusted local WeChat CLI or connector. Always define an explicit time range.

```bash
wechat-cli history "<group-name>" \
  --start-time "YYYY-MM-DD HH:mm:ss" \
  --end-time "YYYY-MM-DD HH:mm:ss" \
  --limit 500 \
  --offset 0 \
  --format json
```

If the result count reaches the limit, continue with offsets `500`, `1000`, `1500` until all messages are retrieved.

如果返回数量达到 `limit`，必须继续分页拉取，避免遗漏。

### 2. Normalize names / 规范成员命名

Preferred display order:

1. remark / 群备注
2. nick_name / 昵称
3. anonymized id / 匿名编号

Replace self markers such as `me` with the user's chosen display name, or anonymize as `我` / `Me`.

### 3. Analyze / 分析

Report sections should normally include:

- Overall overview / 整体概览
- Activity ranking TOP10 / 发言排行 TOP10
- Topic timeline and deep analysis / 话题时间线与深度分析
- Focus topic if requested / 用户指定重点议题
- Insights / 今日洞察
- MVP / 今日 MVP
- Quotes or paraphrased highlights / 金句或亮点转述
- Items worth following up / 值得关注

### 4. Render / 渲染

A common output chain is:

```text
Markdown report -> 400px HTML card -> PNG long image -> PDF
```

The HTML card should use scalable CSS variables:

```css
:root { --s: 1; }
@media print { :root { --s: 1.75; } }
body { width: calc(400px * var(--s)); }
```

## Output naming / 输出命名

Recommended:

```text
chat-records/YYYY-MM-DD_分析报告.md
chat-records/YYYY-MM-DD_分析报告.html
chat-records/YYYY-MM-DD_分析报告.png
chat-records/YYYY-MM-DD_分析报告.pdf
```

For partial-day reports:

```text
chat-records/YYYY-MM-DD_上午群聊分析报告.md
```

## Public sample policy / 公开示例策略

The files in `examples/` are fictional and only demonstrate format, layout, and analysis style. They are not real chat records.

`examples/` 目录中的内容均为虚构，仅用于展示格式与表现方式。