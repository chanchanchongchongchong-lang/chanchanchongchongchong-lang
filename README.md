# chanchanchongchongchong-lang

2027 届信息与计算科学本科 · 深圳 / 长沙 · 专注 **B 端 AI 应用与评测闭环**、**企业数据治理与自动化实施**。

## 核心开源与工程项目

| 项目仓库 | 核心定位与解决的问题 | 一键离线验证 |
| :--- | :--- | :--- |
| **[b2b-compliance-rag-eval](https://github.com/chanchanchongchongchong-lang/b2b-compliance-rag-eval)** | **主攻项目 · 企业制度合规 RAG 与双模型评测闭环**：表格完整切分、废止文档隔离、提示词注入与读写分离幂等护栏、40 题双模型实测（含 95% Wilson CI / McNemar 检验与人工校准）及 Dify Workflow DSL | `python -X utf8 run_demo.py --mode replay`（零 Key `0.01s` 全过） |
| **[mes-qms-feishu-audit](https://github.com/chanchanchongchongchong-lang/mes-qms-feishu-audit)** | **业务与 SQL 实践 · 离散制造 QMS/MES/RMA 稽核与飞书告警**：零第三方依赖 SQLite（`STRICT + WAL`）6 表、脏数据隔离门禁（`DQ_DEGRADED`）、10 条固定口径业务 SQL、Pre-LLM 脱敏与飞书 Card 2.0 签名 | `python -X utf8 run_audit.py --dry-run`（冷克隆零依赖一键跑通） |
| **[expcite](https://github.com/chanchanchongchongchong-lang/expcite)** | **工程底座 · 实验数字溯源审计 CLI 与沙箱 MCP 服务**：将 Markdown/LaTeX 报告数字锚定至 `provenance.json`，Half-ULP 舍入校验、历史运行溯源、45 单测 + 跨平台 CI + 离线 CSP HTML（已用于校验上方合规评测报告） | `pip install -e . && pytest -q`（[在线 Pages 报告](https://chanchanchongchongchong-lang.github.io/expcite/)） |

## 技术栈
- **语言与数据**：Python 3.10+、SQL（SQLite / PostgreSQL 窗口函数与业务口径治理）、Pandas / NumPy / SciPy
- **AI 应用与质量**：Dify Workflow、结构化输出与评测门禁（LLM-as-a-Judge + 人工盲抽校准）、FastMCP 沙箱集成、Pytest + GitHub Actions CI
- **B 端协同**：飞书多维表格与机器人告警集成、PRD/泳道图、禅道用例与 Jira 缺陷分诊规范

## 联系与简历
- 求职方向：2027 届实习转正（B 端 AI 应用/评测、带教型 AI-Coding、软件实施/数据分析）
- 联系邮箱：`j1463861494@gmail.com`
