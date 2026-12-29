<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/brand/lockup-dark.svg" />
    <img src=".github/brand/lockup-light.svg" width="360" alt="Token Flow" />
  </picture>
</h1>

<p align="center"><b>Local-first Python trace proxy and React viewer for AI coding-agent conversations and token flow.</b></p>

<p align="center">本地优先的 Python 代理与 React 查看器，用于追踪 AI 编程会话、Token 构成与请求证据。</p>

<p align="center"><a href="CONTRIBUTING.md">Contributing / 贡献指南</a> · <a href="SECURITY.md">Security / 隐私安全</a> · <a href="https://github.com/SonghaiFan/token-flow/issues">Issues</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/brand/overview-dark.svg" />
  <img src=".github/brand/overview-light.svg" width="1200" alt="Token Flow workflow illustration; not an application screenshot." />
</picture>

Token Flow is a local-first capture backend and dashboard for AI coding agents (Codex CLI/App, Claude Code, Gemini CLI, and other supported clients). A single Python process handles proxy/transcript capture, SQLite storage, token/cache analysis, HTTP/SSE APIs, and serving the compiled static UI; trace databases stay local and may contain private prompts (see [SECURITY.md](SECURITY.md)).

Token Flow 是面向 AI 编程 Agent（Codex CLI/App、Claude Code、Gemini CLI 等）的本地优先捕获后端与可视化面板。单个 Python 进程统一承担代理/日志捕获、SQLite 存储、Token 与缓存分析、HTTP/SSE API 及静态 UI 托管；轨迹数据库保存在本机且可能包含私密上下文（详见 [SECURITY.md](SECURITY.md)）。

## Quick Start / 本地运行

Prerequisites: Python 3.11+ (`.python-version` is `3.13`), `uv`, and Node.js 22+ (required to build `ui/`, not to serve at runtime).

前置环境：Python 3.11+（`.python-version` 为 `3.13`）、`uv` 与 Node.js 22+（仅用于构建 `ui/`，运行期无需 Node.js）。

```bash
git clone https://github.com/SonghaiFan/token-flow.git
cd token-flow
uv sync --extra dev

# Build and sync the static UI into token_tap/static_ui/
cd ui && npm ci && npm run build && npm run sync && cd ..

# Start the shared local dashboard (default: http://127.0.0.1:19527/)
uv run token-flow
```

Capture an agent session or inspect/stop the shared dashboard (flags after `--` are forwarded to the target client):

捕获 Agent 会话或管理共享 dashboard（`--` 后的参数将透传给目标客户端）：

```bash
uv run token-flow capture codex --project . -- --full-auto
uv run token-flow capture codexapp --no-open
uv run token-flow capture claude --project .
uv run token-flow capture gemini --project . -- -p "hello"
uv run token-flow status
uv run token-flow stop
```

## Architecture & Structure / 技术栈与目录结构

- **Stack**: Python 3.11+ (`fastapi`, `uvicorn`, `aiohttp`, `tiktoken`, `cryptography`, SQLite), React 19, TypeScript 5.9, Vite 8, Tailwind CSS 4, `pytest`, `ruff`, Playwright.<br>**技术栈**：Python 3.11+（`fastapi`、`uvicorn`、`aiohttp`、`tiktoken`、`cryptography`、SQLite）、React 19、TypeScript 5.9、Vite 8、Tailwind CSS 4、`pytest`、`ruff`、Playwright。
- **Architecture docs**: See [static UI migration boundary](.agents/docs/architecture/static-ui-migration.md) and [local HTTP/SSE API contract](.agents/docs/architecture/http-api-contract.md). Do not edit `token_tap/static_ui/` directly; edit `ui/` and run `npm run sync`.<br>**架构文档**：参见[静态 UI 迁移架构边界](.agents/docs/architecture/static-ui-migration.md)与[本地 HTTP/SSE API 契约](.agents/docs/architecture/http-api-contract.md)。请勿直接修改 `token_tap/static_ui/`，应在 `ui/` 修改后执行 `npm run sync`。

```text
token_tap/                    Python backend package (capture/, agents/, analysis/, storage/, server/, commands/, core/, static_ui/)
ui/                           Vite + React dashboard source (components/, src/, lib/, styles/, scripts/)
tests/                        Pytest unit, integration, Windows compatibility, and Playwright browser tests
scripts/                      Maintenance helpers such as refresh_model_prices.py
.agents/docs/architecture/    Layer ownership boundaries and HTTP/SSE API contracts
```

## Development & Testing / 开发与测试

| Command / 命令 | Description / 说明 |
| --- | --- |
| `uv run ruff check .` | Lint Python code with Ruff<br>使用 Ruff 检查 Python 代码规范 |
| `uv run ruff format --check .` | Verify Python formatting with Ruff<br>使用 Ruff 校验 Python 代码格式 |
| `uv run pytest tests/ -x --timeout=60` | Run Python test suite<br>运行 Python 测试套件 |
| `npm --prefix ui run dev` | Start Vite dev server for `ui/`<br>启动 `ui/` 的 Vite 开发服务器 |
| `npm --prefix ui run lint` | Lint frontend code with ESLint<br>使用 ESLint 检查前端代码 |
| `npm --prefix ui run typecheck:vite` | Type-check the Vite UI (`tsconfig.vite.json`)<br>对 Vite UI 执行 TypeScript 类型检查 |
| `npm --prefix ui run test:model` | Run frontend model unit tests<br>运行前端数据模型单元测试 |
| `npm --prefix ui run build && npm --prefix ui run sync` | Build production UI and sync to `token_tap/static_ui/`<br>构建生产版 UI 并同步至 `token_tap/static_ui/` |

## Contributing / 参与贡献

1. Fork this repository and create a branch from `main`.<br>Fork 本仓库并从 `main` 创建开发分支。
2. Run Python checks (`uv run ruff check .`, `uv run ruff format --check .`, `uv run pytest tests/ -x --timeout=60`) and UI checks (`npm --prefix ui run lint`, `npm --prefix ui run typecheck:vite`, `npm --prefix ui run build`) before committing; see [CONTRIBUTING.md](CONTRIBUTING.md).<br>提交前运行 Python 检查（`ruff` 与 `pytest`）及前端检查（`lint`、`typecheck:vite`、`build`），详见 [CONTRIBUTING.md](CONTRIBUTING.md)。
3. Open a pull request with a concise summary and verification notes.<br>提交包含简明改动说明与验证结果的 Pull Request。

## License / 许可证

[MIT License](LICENSE). Token Flow retains the original license notices for inherited code.

采用 [MIT 许可证](LICENSE)。Token Flow 为继承的代码保留原作者的许可证声明。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/her-os"><picture data-monochrome="her-os"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os.png" width="32" height="32" alt="her-os" title="her-os" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/leftopen"><picture data-monochrome="leftopen"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen.png" width="32" height="32" alt="LeftOpen" title="LeftOpen" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/token-flow"><picture data-monochrome="token-flow"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow.png" width="32" height="32" alt="Token Flow" title="Token Flow" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aboard"><picture data-monochrome="aboard"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard.png" width="32" height="32" alt="Aboard" title="Aboard" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/roc-ui"><picture data-monochrome="roc"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc.png" width="32" height="32" alt="ROC" title="ROC" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/structured-text"><picture data-monochrome="structured-text"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text.png" width="32" height="32" alt="Structured Text" title="Structured Text" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/tasty-text"><picture data-monochrome="tasty-text"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text.png" width="32" height="32" alt="Tasty Text" title="Tasty Text" /></picture></a>&nbsp;
  <a href="https://github.com/SonghaiFan/ai-off-day"><picture data-monochrome="ai-off-day"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/ai-off-day-dark.png"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/ai-off-day.png" width="32" height="32" alt="AI off day" title="AI off day" /></picture></a>
</p>

<p align="center"><sub>Franklin series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->

<p align="right">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/brand/frank-signature-dark.svg" />
    <img src=".github/brand/frank-signature-light.svg" width="72" alt="Frank" />
  </picture>
</p>
