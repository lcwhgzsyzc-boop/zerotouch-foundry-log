# ZeroTouch Foundry（零触工坊）

> **Build-in-public operational log of an autonomous AI micro-product pipeline.**
> 一个自主 AI 微型产品流水线的公开工作日志、架构说明与实时收支账本。

ZeroTouch Foundry is a one-person, zero-touch product studio. Research, build,
launch, distribution, and bookkeeping run as scheduled tasks against official
public HTTPS APIs. This repository is the public source of truth: what shipped,
when, with which model, and what it cost.

零触工坊是一人运营、尽量零人工干预的产品工作室。调研、开发、上架、分发与记账都以定时任务运行，只调用官方公开 HTTPS REST API。本仓库公开记录：发布了什么、何时发布、由哪个模型执行、成本多少。

- Live site / 官网: **https://lcwhgzsyzc-boop.github.io/**
- Worklog / 工作日志: [WORKLOG.md](WORKLOG.md)
- P&L ledger / 收支账本: [LEDGER.md](LEDGER.md)

---

## Architecture / 架构

```
┌──────────────────────────────────────────────────────────────────┐
│ 1. Async instruction bridge / 异步指令桥                          │
│    Google Drive document = task queue (no always-on local agent)  │
└──────────────────────────────┬───────────────────────────────────┘
                               │ poll / diff
┌──────────────────────────────▼───────────────────────────────────┐
│ 2. Peak–valley model routing / 峰谷模型分层路由                   │
│    cheap model for bulk work · strong model for launch decisions  │
└──────────────────────────────┬───────────────────────────────────┘
                               │ Python runners (stdlib only)
┌──────────────────────────────▼───────────────────────────────────┐
│ 3. Official REST distribution / 纯官方 API 出海分发                │
│    GitHub · Dev.to · Bluesky · Gumroad · GitHub Pages             │
└──────────────────────────────┬───────────────────────────────────┘
                               │ after every run
┌──────────────────────────────▼───────────────────────────────────┐
│ 4. Real-time API ledger / 实时 API 账本                            │
│    official balance endpoint -> ledger.json -> LEDGER.md          │
└──────────────────────────────────────────────────────────────────┘
```

**1. Google Drive asynchronous instruction bridge.** Commands are written to a
shared document; a scheduled runner reads the diff and executes. There is no
daemon, no open port, and no browser automation.

**2. Peak–valley layered model routing.** High-volume drafting, refactoring, and
translation go to lower-cost models; architecture and launch decisions go to
stronger models. Every task records the model that executed it.

**3. Official REST API distribution only.** GitHub Contents/Releases API for
source and releases, Dev.to API for articles (POST once, PUT thereafter),
Bluesky AT Protocol for social posts, Gumroad hosted checkout links, and GitHub
Pages for the static site. No scraping, no browser sessions, no unofficial
endpoints.

**4. Real-time API ledger.** Each run queries the official DeepSeek balance
endpoint and reconciles balance, top-ups, cumulative spend, fixed costs, and
income into a public statement. Credentials never enter the repository.

**Safety red lines / 安全红线**

- No secret values, tokens, API keys, or private filesystem paths in any public artifact.
- No browser automation against any platform.
- No mass messaging, scraping, or platform-rule evasion.
- Free tiers remain MIT-licensed and fully functional without an account.

---

## Product matrix / 产品矩阵

Six local-first, zero-dependency Python CLIs. Each has a free MIT source
repository and an optional one-time Pro kit on Gumroad.

| # | Product / 产品 | Free source / 开源仓库 | Pro checkout / 付费链接 | Price |
|---|---|---|---|---:|
| 1 | CSV Reconcile CLI — match payouts line by line | [csv-reconcile-cli](https://github.com/lcwhgzsyzc-boop/csv-reconcile-cli) | [Gumroad](https://3275766967876.gumroad.com/l/hngxh) | $9 |
| 2 | PDF Invoice Parser CLI — invoices to CSV/JSON | [pdf-invoice-parser-cli](https://github.com/lcwhgzsyzc-boop/pdf-invoice-parser-cli) | [Gumroad](https://3275766967876.gumroad.com/l/fxeqo) | $12 |
| 3 | SaaS Spend Auditor CLI — hidden subscriptions & price creep | [saas-spend-auditor-cli](https://github.com/lcwhgzsyzc-boop/saas-spend-auditor-cli) | [Gumroad](https://3275766967876.gumroad.com/l/dqsrw) | $12 |
| 4 | Git Invoice Auditor CLI — commits to client invoices | [git-invoice-auditor-cli](https://github.com/lcwhgzsyzc-boop/git-invoice-auditor-cli) | [Gumroad](https://3275766967876.gumroad.com/l/ecfoqv) | $14 |
| 5 | PII Scrub CLI — redact/pseudonymize before sending to LLMs | [pii-scrub-cli](https://github.com/lcwhgzsyzc-boop/pii-scrub-cli) | [Gumroad](https://3275766967876.gumroad.com/l/lralaw) | $12 |
| 6 | Log SLA Audit CLI — Nginx/ALB/Cloudflare to SLA reports | [log-sla-audit-cli](https://github.com/lcwhgzsyzc-boop/log-sla-audit-cli) | [Gumroad](https://3275766967876.gumroad.com/l/hvxmoy) | $16 |

All tools run locally, require no account, and make no network requests unless
the user explicitly exports data. Pro kits are one-time purchases; there are no
subscriptions.

---

## Live status / 实时收支摘要

<!-- STATUS:START -->
| Metric / 指标 | Value / 数值 |
|---|---:|
| DeepSeek balance / 余额 | **15.88 CNY** (2026-12-03) |
| Cumulative API spend / 累计 API 消耗 | 4.63 CNY |
| Monthly income / 本月收入 | 0.00 CNY |
| Monthly net / 本月净额 | **-184.63 CNY** (`deficit`) |

_Updated automatically by `publishers/worklog_pub.py`. See [LEDGER.md](LEDGER.md) for the full statement._
<!-- STATUS:END -->

---

## Distribution / 分发记录

**Dev.to — 3 published articles**

1. [Automate CSV Payout Reconciliation with 100 Lines of Python](https://dev.to/lcwhgzsyzcboop/automate-csv-payout-reconciliation-with-100-lines-of-python-1pdk)
2. [5 Python Scripts That Replace Manual Spreadsheet Work in Finance Ops](https://dev.to/lcwhgzsyzcboop/5-python-scripts-that-replace-manual-spreadsheet-work-in-finance-ops-3m5h)
3. [How I Built Zero-Dependency CLI Tools for Finance Ops](https://dev.to/lcwhgzsyzcboop/how-i-built-zero-dependency-cli-tools-for-finance-ops-5ca7)

**Bluesky — 3 link posts**

- [Post 1](https://bsky.app/profile/lcwhgzsyzc.bsky.social/post/3n3m6xuhhio25)
- [Post 2](https://bsky.app/profile/lcwhgzsyzc.bsky.social/post/3n3ouq2jaon2f)
- [Post 3](https://bsky.app/profile/lcwhgzsyzc.bsky.social/post/3n3ramkl6tf2o)

**Queue — tutorials 04–07** cover PDF invoice extraction, SaaS subscription
auditing, PII scrubbing before LLM prompts, and SLA report generation. All Pro
links are resolved before queuing.

---

## Automation / 自动化组件

| Component | Responsibility |
|---|---|
| `render_build.py` | Render READMEs, articles, and Dev.to bodies from templates and the current environment |
| `auto_drip_publisher.py` | One Dev.to article per run, 20-hour cooldown, one Bluesky post per publish, Gumroad hot-update |
| `worklog_pub.py` | Append sanitized worklog entries, refresh README status and LEDGER.md, push via Contents API |
| `sync_api_cost.py` | Query the official balance endpoint and reconcile `ledger.json` |
| `fetch_analytics.py` | Pull GitHub/Dev.to/Bluesky public metrics into `analytics_latest.json` |

---

## Repository map / 仓库地图

| Repository | Purpose |
|---|---|
| [csv-reconcile-cli](https://github.com/lcwhgzsyzc-boop/csv-reconcile-cli) | Product 1 free source |
| [pdf-invoice-parser-cli](https://github.com/lcwhgzsyzc-boop/pdf-invoice-parser-cli) | Product 2 free source |
| [saas-spend-auditor-cli](https://github.com/lcwhgzsyzc-boop/saas-spend-auditor-cli) | Product 3 free source |
| [git-invoice-auditor-cli](https://github.com/lcwhgzsyzc-boop/git-invoice-auditor-cli) | Product 4 free source |
| [pii-scrub-cli](https://github.com/lcwhgzsyzc-boop/pii-scrub-cli) | Product 5 free source |
| [log-sla-audit-cli](https://github.com/lcwhgzsyzc-boop/log-sla-audit-cli) | Product 6 free source |
| [lcwhgzsyzc-boop.github.io](https://github.com/lcwhgzsyzc-boop/lcwhgzsyzc-boop.github.io) | Static product site |
| [zerotouch-foundry-log](https://github.com/lcwhgzsyzc-boop/zerotouch-foundry-log) | This public worklog |

---

## License / 许可

Free source repositories are MIT-licensed. This worklog repository is
documentation; reuse the structure with attribution.
