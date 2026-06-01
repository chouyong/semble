# Semble 项目（AGENTS.md）

> 这份文档面向在本仓库工作的 AI 编程助手（Claude Code、Codex、Cursor、OpenCode 等）。
> 中文，UTF-8 编码。

## 1. 项目是什么

**Semble** 是一个面向 AI agent 的本地代码搜索库，纯 CPU 运行，无需 API key、GPU 或外部服务。
- 把仓库切成 tree-sitter 解析的代码块（chunks）
- 用 Model2Vec 静态嵌入（`potion-code-16M`）+ BM25 双路检索，再用 RRF 融合
- 自然语言或符号名查询，返回最相关的代码片段
- README 给的指标：~98% 比 grep+read 省 token，索引 ~250 ms / 查询 ~1.5 ms

源码语言：**纯 Python**，包管理器 `uv`，linter `ruff`，类型检查 `mypy`。

**git 远端**：
- 上游源 / `origin`：`https://github.com/MinishLab/semble`
- 本地无 fork，直接克隆源（与 semgrep 仓库的 fork 模式不同）。如要贡献回上游，先在 GitHub 上 fork，再加为 `origin`、把当前的 `origin` 改名为 `upstream`。

## 2. 仓库结构

```
src/semble/
├── chunking/       tree-sitter 切块逻辑
├── index/          索引构建与持久化
├── ranking/        排序信号（adaptive 权重、定义加分、标识符 stem 等）
├── cli.py          CLI 入口（semble search / index / find-related / init / savings）
├── mcp.py          MCP server 实现（stdio）
├── search.py       搜索主流程
├── stats.py        token-savings 统计
├── tokens.py       token 计数
├── types.py        ContentType 等公共类型
├── utils.py        通用工具
└── version.py
benchmarks/         质量与速度对比脚本
tests/              pytest 套件（含 conftest、index/、test_*.py）
```

## 3. 在本仓库写代码时的纪律（来自 CONTRIBUTING.md）

**这是上游强制要求，不要绕过：**

- **每个 PR 必须先有 issue**（PR 描述里 `Closes #N`）。没 issue 的 PR 会直接关掉，不审。
- **AI 生成、未事先讨论的 PR 一律拒绝**。CONTRIBUTING.md 第 75 行原文：
  > "PRs that appear to be unreviewed AI output (large scope, multiple unrelated files touched, no prior discussion, new deps) will be closed with a pointer to this document."
- **不接受**：未讨论的大特性、显著扩展库范围的特性、新依赖、AI 代码倾倒。
- **欢迎**：bug 修复（带 issue + 复现测试）、文档改进（带 issue）。

写代码时务必：
1. 改动范围**单一**，diff 聚焦
2. 改了行为就**加测试**
3. 改了公共 API 就**更新 docstring**
4. 不要新增 dependency

## 4. 常用开发命令

通过 `Makefile` 走（不要直接调 `pytest` / `ruff`，Makefile 里有正确的 `uv run` 包装）：

```bash
make install      # uv sync --all-extras + pre-commit install（首次执行）
make test         # 跑全部 pytest
make test-no-git  # 跳过依赖 git 的测试（CI 之外更快）
make lint         # ruff check + pydoclint
make typecheck    # mypy src/
make fix          # 自动修复可修复的 lint 问题（ruff --fix + ruff format）
make pre-commit   # 全套 pre-commit 钩子
```

提交前最低要求：`make test` + `make lint` + `make typecheck` 全过。

## 5. CLI / MCP 子命令速查（库本身的功能，不是开发命令）

```bash
# 搜索
semble search "query" [path]              # 默认搜代码
semble search "query" [path] --content docs    # 文档/markdown
semble search "query" [path] --content config  # yaml/toml/...
semble search "query" [path] --content all     # 全部
semble search "query" [path] --top-k 10

# 索引（多次搜索时建议先建）
semble index ./project -o my-index
semble search "query" --index my-index

# 找相似实现
semble find-related src/foo.py 42 [path]

# 子 agent 安装
semble init                       # Claude Code → .claude/agents/semble-search.md
semble init --agent codex/cursor/opencode/gemini/copilot/kiro

# 统计
semble savings [--verbose]
```

注意：`--content all` 是 **`semble search` CLI 子命令**的过滤器，**不是 MCP server 进程的参数**。
MCP server 同等效果用 `--include-text-files`（详见下文 §7）。

## 6. 索引行为

- `semble index` 不会自动跟踪后续代码改动，仓库变了**要手动 reindex**。
- 但 **MCP server 模式下**（`uvx --from "semble[mcp]" semble`），传入的本地路径会启用 file watcher 自动重建。
- 远程 git URL 会按需 clone，索引在 session 期间缓存。

## 7. 跟其它本机 MCP server 的关系

本机 Claude Code 用户级配置已登记三个 MCP server，分工互补：

| MCP | 解决问题 | 选择标准 |
|---|---|---|
| **codegraph** | "X 在哪 / 谁调 X / X 的调用链 / 改 X 影响哪" | 知道符号名、要结构精度 |
| **semble**（本项目） | "认证怎么实现的 / save 函数在哪" | 不知道符号名、自然语言 |
| **semgrep** | "这段代码有没有 SQL 注入" | 安全 / 合规扫描 |

工作流：不知道符号名 → semble；知道符号名 → codegraph；要精确字符串 → grep；安全审 → semgrep。

semgrep MCP 是另一个项目（`D:\knowledgeBase\semgrep`），运行在 Docker 容器里，跟本仓库**无任何代码或依赖关系**，只是分工互补。它的部署细节见 `D:\knowledgeBase\semgrep\AGENTS.md`，不要混淆到本仓库。

## 8. 易混淆点

- **semble**（本仓库）：代码搜索库，纯 Python
- **semgrep**：第三方静态分析工具（位于 `D:\knowledgeBase\semgrep\`），跟本仓库同名相近但**完全是两个东西**
- **`--content all`** vs **`--include-text-files`**：前者是 CLI 子命令参数，后者是 MCP server 进程参数，**不互通**
