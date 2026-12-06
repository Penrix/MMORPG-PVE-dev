# MMORPG-PVE-dev｜双端 AI 协作规范（Antigravity ↔ Gemini 网页版）

> **目的**：以 GitHub 仓库 `Penrix/MMORPG-PVE-dev` 作为唯一正式进度与内容中转站，打通本地 **Antigravity 客户端** 与云端 **Gemini 网页版（`@GitHub MCP Server`）** 两个独立额度池，避免重复上下文消耗、互相覆盖或破坏主分支。

---

## 0. 基础红线

1. **唯一工程仓库**：`Penrix/MMORPG-PVE-dev`（历史仓库 `Penrix/MMORPG-PVE` 严禁写入当前开发内容）。
2. **公开仓库安全底线**：本仓库为 **Public（公开）仓库**。任何一端都**严禁**写入账号邮箱、API Key、Token、OAuth 凭据、服务器/代理配置、个人隐私或未经作者授权的私密素材。
3. **服从文档权威**：任何业务与架构修改仍必须服从 [`docs/mmorpg/CURRENT.md`](CURRENT.md) 的权威层级（`CURRENT AUTHORITY` > `CURRENT SUPPORT` > `IMPLEMENTATION` > `SUPERSEDED`）。网页端提出的新方案在作者未拍板前，必须标注为 **`[PROPOSAL / 待作者拍板]`**，不得直接改写权威文档结论。

---

## 1. 双端角色与额度池分工

| 端 | 擅长与负责范围 | 禁止/不做范围 |
| :--- | :--- | :--- |
| **Gemini 网页版**（云端 Pro 额度池，`@GitHub MCP Server`） | 架构推演、方案评审、长文档与设定起草、Deep Research 资料调研、世界观/剧情/模块文档审校、移动端随时记录想法并写入仓库 | 不直接向 `main` 推送未经测试的代码；不擅自删除仓库文件；不编造“已通过编译/单测”的结论 |
| **Antigravity 客户端**（本地执行与工具链额度池） | 多文件工程实现、本地构建/类型检查/`vitest`/`playwright`/数据库迁移、审核并合并网页端分支与 PR、本地脚本与批量数据工具执行、最终实测验收 | 合并前必须 `git pull` 检查网页端最新提交，避免静默覆盖 `HANDOFF.md` 或文档修改 |

### 关于内置浏览器直连网页端的边界
- **日常 90% 协作一律走 GitHub 中转**（速度最快、最省额度、零风控风险）。
- **仅在 10% 特殊场景**使用 Antigravity 内置浏览器访问网页版 Gemini：例如将网页端刚完成但尚未 Push 的 **Deep Research / Canvas** 报告带回本地整理，或做偶发的「第二意见」交叉评审。**禁止**高频循环自动化刷网页端对话。

---

## 2. 标准开工与收工流程

### 开工前（任何一端新开对话必须先做）
1. 读取根目录 [`HANDOFF.md`](../../HANDOFF.md)，确认**当前活跃开发分支**、最新已完成事项与待接力任务。
2. 涉及业务/架构改动时，按 [`AGENTS.md`](../../AGENTS.md) 与 [`docs/mmorpg/CURRENT.md`](CURRENT.md) 的强制阅读顺序加载对应模块权威文档。
3. 本地端先同步远端最新状态（`git fetch` / `git pull`）；网页端明确指定读取/写入的目标分支（以 `HANDOFF.md` 顶部为准）。

### 收工前（干完一轮活必须更新交接）
1. 提交本次明确范围内的改动，提交信息清晰标明模块与类型（如 `docs(collab): ...`、`feat(module2): ...`）。
2. 更新根目录 [`HANDOFF.md`](../../HANDOFF.md) 的：
   - **当前状态**
   - **下一步交给谁**（明确写清交给 `Gemini 网页版` 还是 `Antigravity 客户端`）
   - **交接日志**（在表头下方追加最新一条记录）
3. 推送到 GitHub（遵守下方第 3 节分支规则）。

---

## 3. 分支策略与读写删除铁律

1. **以 `HANDOFF.md` 声明的活跃分支为准**：
   - 常规功能开发在当前活跃开发分支进行（当前为 `feat/inspiration-chain-packs`，对应 PR #7）；
   - `main` 为默认基线分支（网页端未显式指定分支时默认读取 `main`，因此重大交接与规范变更需保持两处一致或及时同步）。
2. **Gemini 网页版写入规则**：
   - **纯文档 / 进度 / 评审提案**（`HANDOFF.md`、`docs/` 下的草案或评审记录）：可直接提交到活跃开发分支，或新建 `web-gemini/<topic>` 分支；
   - **代码 / Schema / 数据集 JSON**（`apps/`、`packages/`、`scripts/`、`datasets/`）：**必须新建 `web-gemini/<topic>` 分支并创建 Pull Request**，交由 Antigravity 客户端拉取到本地跑编译、测试、格式与合规检查后再合并，**禁止直推 `main`**。
3. **删除文件红线**：
   - **严禁随意删除已有文档或代码文件**（特别是 `docs/mmorpg/` 下的历史文档，只允许标为 `SUPERSEDED`，不得删除）；
   - 网页端 `Delete file` 工具保持「始终询问」，任何删除操作必须经作者明确确认。
4. **防冲突约定**：
   - 本地端存在未提交的工程修改时，网页端若需修改同一目录文件，应另开 `web-gemini/<topic>` 分支，由本地端统一合并；
   - 推送前若远端有新提交，优先 `git pull --rebase`（或清晰合并）后再推，严禁对共享分支执行 `git push --force`。

---

## 4. `HANDOFF.md` 交接格式约定

根目录 `HANDOFF.md` 保持精简可读（建议不超过 150 行，过旧日志可定期归档），固定包含四段：
1. **协作锚点**：唯一仓库、当前活跃分支、对应 PR、规范与权威地图链接；
2. **当前进展快照**：最近已落地成果 + 当前进行中/阻塞点；
3. **下一步交接队列**：分别列出 `交给 Gemini 网页版` 与 `交给 Antigravity 客户端` 的明确任务；
4. **交接日志**：按时间倒序记录 `日期时间 | 执行端 | 分支 | 本次交付 | 下一步交接`。

---

## 5. 可直接粘贴到 Gemini 网页版「给 Gemini 的指令」的精简版

如果你希望每次在 Gemini 网页版里不用重复交代规则，可以把下面这段复制到 `设置 → 个性化智能服务 → 给 Gemini 的指令`：

```text
在协作项目 Penrix/MMORPG-PVE-dev 时，请严格遵守：
1. 唯一活跃仓库是 Penrix/MMORPG-PVE-dev（不要操作 Penrix/MMORPG-PVE）；本仓库公开，严禁写入任何隐私、邮箱或凭据。
2. 开始任何任务前，先通过 GitHub MCP 读取根目录 HANDOFF.md（确认当前活跃分支和进度），涉及架构/模块时再读 docs/mmorpg/CURRENT.md 和 docs/mmorpg/COLLABORATION.md。
3. 纯文档/提案可提交到 HANDOFF.md 指定的活跃分支或 web-gemini/<topic> 分支；涉及代码/JSON/Schema 改动必须新建 web-gemini/<topic> 分支并提 PR，不要直接向 main 推送未经测试的代码。
4. 禁止随意删除仓库文件；未拍板的新设计标注 [PROPOSAL / 待作者拍板]。
5. 每次写入完成后，同步更新 HANDOFF.md 的当前状态、下一步交接与交接日志。
```
