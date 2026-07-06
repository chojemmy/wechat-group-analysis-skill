# 微信群聊分析技能

[English README](./README.md)

这是一个隐私优先的 WorkBuddy 技能，用于对用户有权访问的微信群聊记录进行总结、话题分析和报告生成。它可以把一段群聊整理成结构化 Markdown 报告，也可以排版成适合分享的长图/PDF。

> 重要说明：本仓库只包含虚构示例数据。不要提交真实聊天记录、真实成员名单、真实群生成报告、真实截图或本地记忆文件。

## 功能特性

- 按明确时间范围拉取微信群聊记录。
- 支持分页拉取，避免大群记录遗漏。
- 支持成员名规范化：优先群备注，其次昵称，最后匿名编号。
- 生成发言排行、话题时间线、关键论点、洞察、MVP、金句、后续关注项。
- 输出 Markdown 报告，并可排版成 400px 宽 HTML 卡片，再渲染为 PNG/PDF。
- 面向公开发布场景设计了脱敏规则和虚构示例。

## 适用场景

- 每日群聊总结
- 指定时间段群聊复盘
- 重点议题分析，例如：“加班到底公不公平？”
- 社群运营复盘
- 将群聊讨论沉淀为知识库材料

## 仓库结构

```text
.
├── SKILL.md                       # WorkBuddy 技能定义和工作流
├── README.md                      # 英文说明
├── README.zh-CN.md                # 中文说明
├── docs/
│   └── privacy.md                 # 隐私与脱敏指南
└── examples/
    ├── fictional_chat.json        # 虚构聊天样例
    ├── fictional_report.md        # 虚构 Markdown 报告样例
    └── report_template.html       # 400px HTML 报告模板
```

## 使用流程

### 1. 拉取消息

必须使用明确时间范围，并分页拉取：

```bash
wechat-cli history "<群名>" \
  --start-time "YYYY-MM-DD HH:mm:ss" \
  --end-time "YYYY-MM-DD HH:mm:ss" \
  --limit 500 \
  --offset 0 \
  --format json
```

如果返回数量达到 `limit`，继续拉取：

```bash
--offset 500
--offset 1000
--offset 1500
```

直到某一页返回数量小于 `limit`，才说明拉取完成。

### 2. 成员命名与脱敏

显示名优先级：

1. `remark` / 群备注
2. `nick_name` / 昵称
3. 匿名编号，如 `成员01`

对外分享前必须删除或匿名化：

- 真实姓名和可识别昵称
- 手机号、地址、账号 ID
- 私密链接、token、内部项目名
- 真实聊天截图和媒体内容
- 可能暴露个人处境的原话

### 3. 分析内容

完整报告通常包含：

- 整体概览
- 发言排行 TOP10
- 话题时间线与深度分析
- 用户指定重点议题
- 今日洞察
- 今日 MVP
- 金句或亮点转述
- 值得关注

### 4. 渲染输出

推荐产出链路：

```text
Markdown -> 400px HTML -> PNG 长图 -> PDF
```

HTML 模板采用 CSS 变量缩放方案：

```css
:root { --s: 1; }
@media print { :root { --s: 1.75; } }
body { width: calc(400px * var(--s)); }
```

## 示例

见：

- [`examples/fictional_chat.json`](./examples/fictional_chat.json)
- [`examples/fictional_report.md`](./examples/fictional_report.md)
- [`examples/report_template.html`](./examples/report_template.html)
- [`examples/report_template.png`](./examples/report_template.png)

所有示例内容均为虚构，仅用于展示格式和表现方式。

## 对外发布检查清单

- [ ] 报告不包含真实原始聊天记录。
- [ ] 成员名已匿名化，或已获得展示授权。
- [ ] 不包含手机号、地址、账号、token、私密链接。
- [ ] 截图和长图中没有未经授权的真实聊天内容。
- [ ] 示例均为虚构内容。

## 许可证

MIT