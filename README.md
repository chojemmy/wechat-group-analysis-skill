# WeChat Group Analysis Skill

[中文说明](./README.zh-CN.md)

A privacy-first WorkBuddy skill for summarizing and analyzing authorized WeChat group chat records. It can turn a group conversation into a structured Markdown report and a shareable visual report.

> Important: this repository contains only fictional sample data. Do not commit real chat records, real member lists, generated reports from private groups, screenshots, or local memory files.

## Features

- Pull messages from a defined time range through a trusted local WeChat CLI or connector.
- Paginate large chat histories to avoid missing messages.
- Normalize member names with remark-first display logic.
- Analyze activity rankings, topic timelines, key arguments, insights, MVP, quotes, and follow-up items.
- Produce Markdown reports and 400px HTML cards that can be rendered as PNG/PDF.
- Designed with privacy and public-sample sanitization in mind.

## Typical use cases

- Daily group discussion digest
- Partial-day discussion summary
- Focus-topic analysis, for example: "Was overtime fair in this discussion?"
- Community operation review
- Knowledge-base input from chat discussions

## Repository structure

```text
.
├── SKILL.md                       # WorkBuddy skill definition and workflow
├── README.md                      # English documentation
├── README.zh-CN.md                # Chinese documentation
├── docs/
│   └── privacy.md                 # Privacy and sanitization guide
└── examples/
    ├── fictional_chat.json        # Fictional chat sample
    ├── fictional_report.md        # Fictional Markdown report sample
    └── report_template.html       # 400px fictional HTML report template
```

## Workflow

### 1. Pull messages

Always use an explicit time range and paginate results:

```bash
wechat-cli history "<group-name>" \
  --start-time "YYYY-MM-DD HH:mm:ss" \
  --end-time "YYYY-MM-DD HH:mm:ss" \
  --limit 500 \
  --offset 0 \
  --format json
```

If the returned message count reaches the limit, continue with:

```bash
--offset 500
--offset 1000
--offset 1500
```

Stop only when the returned page is smaller than the limit.

### 2. Normalize and sanitize

Display-name priority:

1. `remark`
2. `nick_name`
3. anonymized id such as `Member 01`

Before sharing outside the original context, remove or anonymize:

- real names and aliases
- phone numbers, addresses, account IDs
- private links, tokens, internal project names
- screenshots and media from real conversations
- sensitive personal circumstances

### 3. Analyze

A full report usually includes:

- Overall overview
- Activity ranking TOP10
- Topic timeline and deep analysis
- User-requested focus topic
- Insights
- MVP
- Quotes or paraphrased highlights
- Follow-up items

### 4. Render

Recommended output chain:

```text
Markdown -> 400px HTML -> PNG long image -> PDF
```

The HTML template uses CSS variable scaling:

```css
:root { --s: 1; }
@media print { :root { --s: 1.75; } }
body { width: calc(400px * var(--s)); }
```

## Example

See:

- [`examples/fictional_chat.json`](./examples/fictional_chat.json)
- [`examples/fictional_report.md`](./examples/fictional_report.md)
- [`examples/report_template.html`](./examples/report_template.html)
- [`examples/report_template.png`](./examples/report_template.png)

All example content is fictional and only demonstrates the format and presentation style.

## Safety checklist before publishing reports

- [ ] The report does not contain raw private logs.
- [ ] Member names are anonymized or authorized for display.
- [ ] No phone numbers, addresses, accounts, tokens, or private links remain.
- [ ] Screenshots and generated images do not contain real chat content unless explicitly authorized.
- [ ] The examples are fictional.

## License

MIT