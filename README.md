> 📡 **free trading signals — daily picks** · [open →](https://194-242-56-10.sslip.io/m/gh)

# TradingAgents-AShare: A Multi-Agent System for Intelligent A-Share Investment Research

This project is a deep-analysis system for China's A-share market, built on multi-agent collaboration. It simulates the closed decision-making loop of a top-tier investment research firm, where 14 specialized agents debate bullish and bearish views and spar over risk control, giving investors structured trading recommendations.

[Try it online](https://app.510168.xyz) | [Releases](https://github.com/KylinMountain/TradingAgents-AShare/releases) | [OpenClaw Skill](https://clawhub.ai/kylinmountain/tradingagents-analysis)

> 🎁 **Having trouble with Codex / Claude Code?** Try the relay service **[windapi](https://windapi.ai/sign-up?aff=eMfU)** — one key unlocks mainstream models such as **GPT / Claude / Grok**, so you can use **Codex / Claude Code** without friction, and it works directly for this project's analysis too. Direct connections from mainland China with no VPN, Alipay / WeChat top-ups supported, rate `0.06`. 👉 **[Sign up and start using it](https://windapi.ai/sign-up?aff=eMfU)**

<div align="center">
  <img src="assets/web/analysis.png" width="100%" alt="智能分析"/>
  <p><em>14 agents collaborating in real time — conversation-driven on the left, full-process visualization on the right</em></p>
</div>

> TradingAgents-AShare is now officially live on OpenClaw! With the `tradingagents-analysis` skill, your AI assistant gains professional, in-depth A-share research capabilities.

## Features

### Visualized Debate Battles

Click any agent card to open the debate drawer and watch bull-versus-bear confrontations and three-way risk-control debates in real time. The vertical timeline is grouped by round, each agent's speech streams token by token, and verdict cards are highlighted in their own panel.

<div align="center">
  <img src="assets/web/debate_drawer.png" width="80%" alt="辩论对战可视化"/>
</div>

### Intent-Driven Natural Language Interaction

Just type something like "research Moutai short-term" and the system automatically identifies the target and parses the investment horizon. Both short- and medium-term analysis cycles are supported — no forms to fill in.

### Watchlist and Scheduled Analysis

Watchlists are persisted in a database: you can add stocks in batches, customize cycles and trigger times, and batch-update, delete, or manually test scheduled tasks from the frontend. Scheduled analysis automatically reuses position context, and tasks that fail repeatedly are disabled automatically — no manual intervention required.

<div align="center">
  <img src="assets/web/timer_analysis.png" width="80%" alt="定时分析"/>
</div>

### Position Tracking and Tracking Dashboard

Import your position data and the system automatically records holdings, cost basis, and position weight — and with one click you can fill any missing holdings into the scheduled-analysis list. The console shows a tracking-dashboard summary, and the full dashboard page lets you view real-time prices, the day's range, position P&L, and the previous trading day's report range, making it easy to keep tabs during market hours.

### Structured Research Report Management

Analysis results are stored in a structured format, so you can search historical reports by target and date. Decision cards lay out direction, confidence, target price, and stop-loss price at a glance.

<div align="center">
  <table style="width: 100%">
    <tr>
      <td width="50%"><img src="assets/web/reports.png" alt="历史报告"/><br><em>研报历史</em></td>
      <td width="50%"><img src="assets/web/detail.png" alt="研报详情"/><br><em>深度详情</em></td>
    </tr>
  </table>
</div>

### Multi-Model Provider Support

OpenAI, Anthropic, Google Gemini, DeepSeek, Moonshot, Zhipu, SiliconFlow, and more — you can freely switch between providers and specific models in the frontend. After a configuration is saved, the model warmup runs automatically; you can also send a manual "hello" from the settings page to inspect the model's raw response, which makes troubleshooting integration issues easier.

> 💡 **Trouble with Codex / Claude Code, or no API Key?** Try the relay service [windapi](https://windapi.ai/sign-up?aff=eMfU) — one key for **GPT / Claude / Grok**, so you can use **Codex / Claude Code** freely; it also works directly for this site's analysis. Direct connections from mainland China with no VPN, Alipay / WeChat top-ups supported, rate `0.06`. Ready to use right after signing up.

<div align="center">
  <img src="assets/web/settings.png" width="80%" alt="定时分析"/>
</div>

## Core Architecture

TradingAgents mirrors the departmental collaboration of a real trading institution, breaking complex tasks down into specialized agent roles:

<p align="center">
  <img src="assets/schema.png" style="width: 100%; height: auto;">
</p>

*The diagram shows core nodes only; the full workflow involves 14 agents.

### Analyst Team

Six dimensions — fundamentals, sentiment, news, technicals, macro, and main-force capital flows — work in parallel to perform deep extraction and preliminary assessment of market data.

<p align="center">
  <img src="assets/analyst.png" width="90%">
</p>

### Research Team

Bull and bear researchers hold a Claim-driven structured debate (red vs. blue) over the analysts' conclusions, and the research director makes a comprehensive judgment to form an investment plan.

<p align="center">
  <img src="assets/researcher.png" width="80%">
</p>

### Decision and Risk Control

The trader turns research conclusions into an executable plan; a three-way risk-control debate (aggressive / conservative / neutral) reviews it, and the portfolio manager makes the final call.

<p align="center">
  <img src="assets/risk.png" width="80%">
</p>

## Quick Start

### Environment Setup

Prepare the following tools depending on your deployment method:

| Method | Required Tools | Notes |
|------|----------|------|
| Docker Deployment | Docker Engine / Docker Desktop | Recommended; the image already includes the backend and the built frontend |
| Source Install | Python 3.10+, [uv](https://docs.astral.sh/uv/), Node.js 18+, npm | Suited to local development, backend debugging, or frontend work |

If `uv` isn't installed on your machine yet, run:

```bash
pip install uv
```

Windows PowerShell users can generate a `TA_APP_SECRET_KEY` with the command below:

```powershell
$env:TA_APP_SECRET_KEY = [Convert]::ToBase64String((1..32 | ForEach-Object { Get-Random -Minimum 0 -Maximum 256 }))
```

### One-Click Docker Deployment (Recommended)

**Option 1: Docker Compose (Recommended)**

```bash
# 克隆仓库（也可以只下载 compose 文件：
#   curl -O https://raw.githubusercontent.com/KylinMountain/TradingAgents-AShare/main/docker-compose.yml）
git clone https://github.com/KylinMountain/TradingAgents-AShare.git
```
cd TradingAgents-AShare

export TA_APP_SECRET_KEY=$(openssl rand -base64 32)
docker compose up -d
```

镜像默认在同一容器内同时启动 API 服务与定时任务调度器，定时分析开箱即用，无需 Redis 等额外组件。如需分开部署（API/调度器/Redis 各自一个容器），使用 `docker-compose.split.yml`，详见 [guide/deployment.md](guide/deployment.md)。

**方式二：docker run**

```bash
docker pull ghcr.io/kylinmountain/tradingagents-ashare:latest

mkdir -p $(pwd)/data
export TA_APP_SECRET_KEY=$(openssl rand -base64 32)

docker run -d -p 8000:8000 \
  --name tradingagents \
  --restart always \
  -v $(pwd)/data:/app/data \
  -e DATABASE_URL="sqlite:///./data/tradingagents.db" \
  -e TA_APP_SECRET_KEY="${TA_APP_SECRET_KEY}" \
  ghcr.io/kylinmountain/tradingagents-ashare:latest
```

访问 `http://localhost:8000` 即可使用。

> **`TA_APP_SECRET_KEY`**：用于加密用户 LLM API Key 和签发登录 JWT。不设置时使用内置默认密钥（仅适合本地开发）。生产环境务必设置，且不可更改。

> **LLM 配置**：启动后在前端"设置"页面配置模型厂商、API Key 和模型名称即可，无需环境变量预设。

> **邮箱验证码**：未配置 SMTP（`MAIL_HOST` 等）时，验证码会在前端登录页直接显示为 `开发环境验证码：xxxxxx`，本地使用无需配置邮件服务器。如果需要真实邮件投递，参考 `.env.example` 配置 `MAIL_HOST` / `MAIL_USER` / `MAIL_PASS` 等并通过 `-e` 注入容器。

Docker 容器使用 SQLite 时建议挂载 `/app/data`，否则容器删除后历史研报、用户配置和 Token 会丢失。

> 📖 更多部署拓扑（分开部署、旧版镜像升级迁移）与全部环境变量说明，见 [guide/ 配置与部署指南](guide/)。

### 源码安装

```bash
git clone https://github.com/KylinMountain/TradingAgents-AShare.git
cd TradingAgents-AShare

# 后端
uv sync

# 前端
cd frontend
npm install
npm run build
cd ..
```

复制 `.env.example` 到 `.env` 并按需修改，然后：

```bash
# 启动后端
uv run python -m uvicorn api.main:app --port 8000
```

访问 `http://localhost:8000` 即可开始 AI 投研之旅。

如果需要单独调试前端开发服务器：

```bash
cd frontend
echo VITE_API_URL=http://localhost:8000 > .env
npm run dev
```

前端开发服务器默认运行在 `http://localhost:5173`，后端仍保持 `http://localhost:8000`。

## API 集成

系统提供标准 REST API，方便集成到自定义脚本、交易机器人或第三方看板：

| 操作 | 接口 |
|------|------|
| 触发分析 | `POST /v1/analyze` → 返回 `job_id` |
| 状态追踪 | `GET /v1/jobs/{job_id}` |
| 获取结果 | `GET /v1/jobs/{job_id}/result` |
| 历史检索 | `GET /v1/reports` |
| 批量获取最新报告 | `POST /v1/reports/latest-by-symbols` |
| 持仓导入 | `GET/POST/DELETE /v1/portfolio/imports` |
| 跟踪看板摘要/明细 | `GET /v1/dashboard/tracking-board` |
| 批量定时任务操作 | `PATCH /v1/scheduled/batch`、`POST /v1/scheduled/batch/delete`、`POST /v1/scheduled/batch/trigger` |
| 模型 warmup | `POST /v1/config/warmup` |

认证：Web 端登录后在"设置 / API Token"生成密钥，通过 `Authorization: Bearer <TOKEN>` 传入。

本地部署示例：

```bash
curl -X POST 'http://localhost:8000/v1/analyze' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <YOUR_API_TOKEN>' \
  -d '{"symbol": "分析一下600519.SH短期趋势", "trade_date": "2026-03-28"}'
```

线上服务示例：

```bash
curl -X POST 'https://app.510168.xyz/v1/analyze' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <YOUR_API_TOKEN>' \
  -d '{"symbol": "分析一下600519.SH短期趋势", "trade_date": "2026-03-28"}'
```

## 集成 OpenClaw

1. 在本站生成 API Key
2. 在 OpenClaw 中安装技能 `tradingagents-analysis`

示例任务："分析 002594.SZ 今天是否适合介入，给我结论、置信度、目标价、止损价和核心风险。"

## Project Status
![Alt](https://repobeats.axiom.co/api/embed/85d68d13f5eee2bf53404a2efa28f9ccef1c2c3f.svg "Repobeats analytics image")

## 特别鸣谢

本项目核心架构灵感与部分基础逻辑源自 [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents)。感谢原作者及团队在多智能体交易领域做出的卓越探索与开源贡献。

## 许可说明
- 本项目基于 [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) (Apache 2.0) 二次开发。
- 新增模块 (`api/`, `frontend/`) 及对核心逻辑的深度修改采用 `PolyForm Noncommercial 1.0.0` 协议。
- 详情请参阅根目录下的 [LICENSE](./LICENSE) 文件。

## 重要声明
- **仅供学习研究**：本项目仅用于学术研究、技术演示及学习交流目的，不构成任何形式的投资建议。
- **实盘风险**：证券市场有风险，投资需谨慎。基于本系统生成的任何观点、建议或计划，仅代表算法博弈结果，不对实际投资损益负责。
- **数据延迟**：分析所依赖的数据源可能存在延迟或偏差，请以交易所实时公告为准。

<div align="center">
<a href="https://www.star-history.com/#KylinMountain/TradingAgents-AShare&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=KylinMountain/TradingAgents-AShare&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=KylinMountain/TradingAgents-AShare&type=Date" />
   <img alt="TradingAgents Star History" src="https://api.star-history.com/svg?repos=KylinMountain/TradingAgents-AShare&type=Date" style="width: 80%; height: auto;" />
 </picture>
</a>
</div>


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
