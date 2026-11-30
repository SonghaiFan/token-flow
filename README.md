<h1 align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/brand/lockup-dark.svg" />
    <img src=".github/brand/lockup-light.svg" width="360" alt="Token Flow" />
  </picture>
</h1>

<p align="center"><b>Follow coding-agent conversations, token flow and request evidence on your own machine.</b></p>

<p align="center">在本机追踪 AI 编程会话、token 构成与请求证据。</p>

<p align="center"><a href="#development-setup--开发环境">Get started / 开始</a> · <a href="#capture-an-agent--捕获-agent">Capture an agent / 捕获会话</a> · <a href="#architecture--架构">Architecture / 架构</a> · <a href="SECURITY.md">Privacy / 隐私</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/brand/overview-dark.svg" />
  <img src=".github/brand/overview-light.svg" width="1200" alt="Token Flow workflow illustration; not an application screenshot." />
</picture>

Token Flow is a local-first viewer for AI-agent conversations. It watches or proxies supported coding agents, stores their model requests locally, and turns raw traces into understandable conversations, turns, token composition, cache flow, and structured request evidence.

Token Flow 是一个本地优先的 AI Agent conversation 查看器。它通过监听或代理支持的编程 Agent，把模型请求保存在本地，并将原始轨迹整理成容易理解的 conversation、turn、token 构成、cache flow 和结构化 request evidence。

> This project is evolving quickly and will remain free and open source forever. If you’ve downloaded it or are using it, please **Star** the repository and [**Follow @SonghaiFan**](https://github.com/SonghaiFan) to keep up with my projects. Your Star is my biggest source of support and motivation to keep building.
>
> 这个项目正在快速迭代，并将永久免费开源。如果你已经下载或正在使用，欢迎 **Star** 收藏项目，并 [**Follow @SonghaiFan**](https://github.com/SonghaiFan) 关注后续项目动态。你的 Star 是对我最大的支持，也是我持续开发的最大动力。

## What Token Flow does / Token Flow 做什么

- Watches Codex CLI, Codex App, Claude Code, Gemini CLI, and other supported agent clients through the local capture backend.<br>通过本地 capture backend 监听 Codex CLI、Codex App、Claude Code、Gemini CLI 等支持的 Agent 客户端。
- Groups captured requests into conversations, queries, and turns.<br>把捕获的请求整理成 conversation、query 和 turn。
- Shows token composition and how categories change across turns.<br>展示 token 构成，以及不同 category 在多轮之间的变化。
- Keeps structured, tree, and raw evidence linked to the same selected block.<br>让 structured、tree 和 raw evidence 联动到同一个选中块。
- Stores traces on the local machine and redacts common authorization headers before recording.<br>轨迹保存在本机，写入前会移除常见的 authorization header。

## Development setup / 开发环境

Token Flow requires Python 3.11+, `uv`, and Node.js 22+.

需要 Python 3.11+、`uv` 和 Node.js 22+。

```bash
git clone https://github.com/SonghaiFan/token-flow.git
cd token-flow
uv sync --extra dev

cd ui
npm ci
npm run build
npm run sync
cd ..
```

Open the local dashboard (starts the shared service when needed, then returns to the shell):

打开本地 dashboard（必要时启动共享服务，随后返回终端）：

```bash
uv run token-flow
```

The default dashboard is `http://127.0.0.1:19527/`.

默认地址是 `http://127.0.0.1:19527/`。

## Capture an agent / 捕获 Agent

Flags after `--` are passed to the selected client.

`--` 后面的参数会传给所选客户端。

```bash
# Codex CLI
uv run token-flow capture codex --project . -- --full-auto

# Codex App
uv run token-flow capture codexapp --no-open

# Claude Code
uv run token-flow capture claude --project .

# Gemini CLI
uv run token-flow capture gemini --project . -- -p "hello"
```

To stop the shared dashboard:

停止共享 dashboard：

```bash
uv run token-flow stop
```

Use `uv run token-flow status` to show the dashboard URL and active database. The older `--tap-*` capture syntax remains available for compatibility.

运行 `uv run token-flow status` 可查看 dashboard 地址和当前使用的数据库。旧版 `--tap-*` 捕获参数仍保留以保持兼容。

## UI development / UI 开发

The Vite + React application in `ui/` is the static UI source served by the Python dashboard.

`ui/` 中的 Vite + React 应用是由 Python dashboard 托管的静态 UI 源码。

```bash
cd ui
npm run dev
```

For the Python server to serve the latest production UI:

让 Python 服务端加载最新的生产版 UI：

```bash
cd ui
npm run lint
npm run typecheck:vite
npm run build
npm run sync
```

Vite output is synced to `token_tap/static_ui/`; do not edit it directly.

Vite 构建产物会同步到 `token_tap/static_ui/`，请勿直接修改该目录。

## Architecture / 架构

```text
agent client
    ↓ local proxy or transcript watcher
Python capture backend (`token_tap/`, compatibility namespace)
    ↓ SQLite + local HTTP / SSE API
Compiled static UI, served by the Python process
```

The Python package name is temporarily retained because it is part of the working capture engine and local-data compatibility. It is not the product identity, and the separate `../claude-tap` checkout is reference material only. The target runtime uses one Python process for capture, storage, analysis, API, SSE, and static UI serving; Node.js is needed to build the UI, not to serve it. See [the static UI migration architecture boundary](.agents/docs/architecture/static-ui-migration.md) for layer ownership and current migration gaps. The observed route, payload, and event behavior is recorded in the [local HTTP and SSE API contract](.agents/docs/architecture/http-api-contract.md).

Python package 名称暂时保留，用于支撑当前捕获引擎与本地数据兼容，它并非产品身份；旁边的 `../claude-tap` 目录仅作参考。目标运行时由单个 Python 进程统一承担捕获、存储、分析、API、SSE 与静态 UI 托管；Node.js 仅用于构建 UI，不参与运行期托管。各层职责边界与当前迁移缺口见[静态 UI 迁移架构边界](.agents/docs/architecture/static-ui-migration.md)，路由、负载与事件行为记录见[本地 HTTP 与 SSE API 契约](.agents/docs/architecture/http-api-contract.md)。

## Privacy / 隐私

Traces can contain prompts, tool schemas, tool results, file paths, and other private context. Keep trace databases and exports local unless they have been reviewed and redacted. See [SECURITY.md](SECURITY.md).

轨迹数据可能包含 prompt、tool schema、tool result、文件路径和其他私密上下文。未经检查与脱敏，请勿分享数据库或导出文件。详见 [SECURITY.md](SECURITY.md)。

## License / 许可证

MIT. Token Flow retains the original license notices for inherited code.

MIT。Token Flow 为继承的代码保留原作者的许可证声明。

---

<!-- series-footer:start -->

<p align="center">
<a href="https://github.com/SonghaiFan/her-os"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/her-os.svg" width="32" height="32" alt="her-os" title="her-os" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/leftopen"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/leftopen.svg" width="32" height="32" alt="LeftOpen" title="LeftOpen" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/token-flow"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/token-flow.svg" width="32" height="32" alt="Token Flow" title="Token Flow" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/aboard"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/aboard.svg" width="32" height="32" alt="Aboard" title="Aboard" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/roc-ui"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/roc.svg" width="32" height="32" alt="ROC" title="ROC" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/structured-text"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/structured-text.svg" width="32" height="32" alt="Structured Text" title="Structured Text" /></a>&nbsp;
  <a href="https://github.com/SonghaiFan/tasty-text"><img src="https://raw.githubusercontent.com/SonghaiFan/SonghaiFan/main/assets/series/tasty-text.svg" width="32" height="32" alt="Tasty Text" title="Tasty Text" /></a>
</p>

<p align="center"><sub>Franklin series · Made by <a href="https://github.com/SonghaiFan">Songhai Fan</a></sub></p>

<!-- series-footer:end -->

<p align="right">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset=".github/brand/frank-signature-dark.svg" />
    <img src=".github/brand/frank-signature-light.svg" width="72" alt="Frank" />
  </picture>
</p>
