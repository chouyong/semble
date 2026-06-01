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

**git 远端**（标准 fork 工作流）：
- `origin` → `https://github.com/chouyong/semble`（个人 fork，日常 push 走这里）
- `upstream` → `https://github.com/MinishLab/semble`（上游源）

同步上游：`git fetch upstream && git merge upstream/main`（用 merge 而非 rebase，避免改写已发布的公共历史）。
fork 的 main 比上游领先一个 docs commit（本仓库根的 AGENTS.md / CLAUDE.md / .gitignore），GitHub 网页上的 "Sync fork" 按钮会保留它。详见 §9 改造历程。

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

本机 Claude Code 用户级配置同时登记了 codegraph MCP，与本项目的 semble MCP 分工互补：

| MCP | 解决问题 | 选择标准 |
|---|---|---|
| **codegraph** | "X 在哪 / 谁调 X / X 的调用链 / 改 X 影响哪" | 知道符号名、要结构精度 |
| **semble**（本项目） | "认证怎么实现的 / save 函数在哪" | 不知道符号名、自然语言 |

工作流：不知道符号名 → semble；知道符号名 → codegraph；要精确字符串 → grep。

## 8. 易混淆点

- **`--content all`** vs **`--include-text-files`**：前者是 CLI 子命令参数，后者是 MCP server 进程参数，**不互通**

## 9. 2026-06-01 fork 改造历程（一次性变更，留档备忘）

这天把本机 `D:\knowledgeBase\semble` 从"直 clone 源"模式切到"标准 fork 工作流"，并把首版 AGENTS.md/CLAUDE.md/.gitignore 推到 fork。流程留档以便日后做类似改造时参考。

### 9.1 改造前后状态

| 项 | 改造前 | 改造后 |
|---|---|---|
| `origin` | `MinishLab/semble`（源） | `chouyong/semble`（fork） |
| `upstream` | 不存在 | `MinishLab/semble`（源） |
| 本地 main | `2fe3b53`（落后源 3 个 commit） | `cefa7a9`（领先源 1 个 docs commit） |
| AGENTS.md/CLAUDE.md | 不存在 | 已提交并 push 到 fork main |

### 9.2 实际执行的命令（按顺序）

```bash
# 1. Remote 改造：origin → upstream，新 origin 指向 fork
git remote rename origin upstream
git remote add origin https://github.com/chouyong/semble.git

# 2. 三方 main 同步到上游最新（先 fast-forward 本地，再 push 到 fork）
git fetch upstream
git checkout main
git merge --ff-only upstream/main          # 2fe3b53 → ea3c918，3 个 commit
git push origin main                       # 注：此时 fork 已被 GitHub Sync fork 自动同步过去，输出 "Everything up-to-date"

# 3. 在干净的临时分支上提交首版文档与 ignore 规则
git checkout -b chouyong/add-agents-md
# （编辑 .gitignore 追加 .claude/ .codegraph/ .meta-kim/ 三行）
# （新建 AGENTS.md、CLAUDE.md）
git add AGENTS.md CLAUDE.md .gitignore
git commit -m "docs: add AGENTS.md and CLAUDE.md for AI agent collaboration"
git push -u origin chouyong/add-agents-md  # commit aa35526

# 4. 把这个 commit 合到 fork main：rebase 到最新 main，然后 fast-forward push
git rebase main                            # aa35526 → cefa7a9
git push origin chouyong/add-agents-md:main  # ea3c918..cefa7a9 main

# 5. 同步本地 main，清理临时分支
git checkout main
git merge --ff-only origin/main            # ea3c918 → cefa7a9
git push origin --delete chouyong/add-agents-md  # 第二次执行才真删（首次被并列输出掩盖）
git update-ref -d refs/remotes/origin/chouyong/add-agents-md  # 清理 stale ref
git branch -D chouyong/add-agents-md
```

### 9.3 几个踩坑点

- **fork 自动同步**：你 fork 上配了 GitHub 的 "Sync fork"（或类似 Action），所以本地 `merge --ff-only upstream/main` 后再 `git push origin main` 输出 `Everything up-to-date` —— fork 已经在 GitHub 那边被自动推到 ea3c918。**不影响**后续多 commit 的推送，但 GitHub Sync fork 在分叉时会拒绝覆盖，你那个 docs commit 是安全的。
- **`git push --delete` 与 `merge --ff-only` 混在一行 `&&` 里时，前者失败可能被后者输出掩盖**。这次第一次"`git checkout main && git merge --ff-only origin/main && git branch -d X && git push origin --delete X`" 报 exit code 1，但 fast-forward 的输出在前，导致看上去全成功了，实际 GitHub 上分支没删掉。必须 `git ls-remote origin <branch>` 验证才知道。
- **rebase 之后再 `git branch -d`** 会被 git 拒绝，因为本地分支的远端跟踪 ref 还指向 rebase 前的旧 commit（`aa35526`），git 觉得"未合并到 origin"。已合到 main 的话直接 `-D` 强删是安全的。

### 9.4 ignore 规则（已生效在 fork main）

`.gitignore` 末尾追加：
```gitignore
# Local agent tooling state (per-machine, not shared)
.claude/
.codegraph/
.meta-kim/
```

这三个目录都是本机 AI 工具的私有状态（Claude Code 配置、CodeGraph 索引数据库、Meta-Kim 工具状态），不该入库。

### 9.5 后续协作建议

- **从上游同步**：用 `git merge upstream/main`（**不要** `rebase`，因为 fork main 已是公共历史，rebase 会改写）。GitHub 网页 "Sync fork" 按钮也行，遇到分叉它会拒绝硬覆盖。
- **本地改动 push**：直接 `git push origin main`。
- **回贡献给上游**：开新分支 `chouyong/<topic>`，commit 后到 GitHub 提 PR。但 §3 的 CONTRIBUTING 纪律仍然适用 —— **必须先有 issue**。
- **关闭 fork-sync Action**（如有装）：去 https://github.com/chouyong/semble/settings/actions 检查，确认没有强制覆盖 main 的 Action，否则 docs commit 会被冲掉。GitHub 自带的 "Sync fork" 按钮在分叉时会拒绝，不需关闭。
