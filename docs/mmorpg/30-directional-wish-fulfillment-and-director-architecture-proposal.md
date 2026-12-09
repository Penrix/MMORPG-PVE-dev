# 30｜定向意淫（4+1）× 第二模块 × 承重三分流：第三模块顶层架构与工程实现预研方案

> **STATUS: `[PROPOSAL / 待下一轮正式设计架构与编写代码]` · 2026-12-09**
>
> **上游依据**：
> - 根级裁决与第一模块选材：[29｜第一模块选材宪法：男频意淫价值 × 意淫承重](29-wish-fulfillment-selection-and-bearing.md)（见 `feat/module3-world-atlas-integration` 分支）
> - 认知仓实证依据：`Penrix/male-webnovel-cognition` 提交 `09620ee`（`2026-12-09` 定向思维与「4+1」五书盲测实证）
> - 本文件目的：**在下一轮正式设计架构和编写代码前，把本轮打通的理论思想、实证边界、工程方案与分支衔接清单完整固化进工程仓。**

---

## 0. 一句话工程总纲

**工程上既不能“纯靠接 API 对话聊天”，也不能“纯靠写死代码硬算”。**

稳定复现商业男频灵魂的工程落法，是 **「混合三层流水线」**：

```text
【数据库 & 代码定轨道 + 卡闸门】
  ├─ SQLite 持久化每本书唯一的「4+1 定向意淫锚点」（防跨章/跨窗失忆）
  ├─ 双轨代码检索探照灯（从 Module 2 精准抽取与当前频道匹配的人/技/事/规则）
  └─ 承重缺口程序三分流（WORLD / STORY / HYBRID，防白给、防漏账）
        ＋
【后台分步调大模型 API】
  ├─ Step 1 定向造梦 API（去复杂表格/术语，保证灵魂与“馋感”）
  ├─ Step 2 承重与剧情稼取规划 API（把 STORY 缺口转化为 StoryEarningPlan）
  └─ Step 3 独立红牌审片 API（干净上下文专抓“串台偏航”与“平衡税”）
        ＋
【网页导演拍板台 + 可选对话微调】
  └─ 90% 标准流用卡片勾选/批准推进，作者随时通过附带输入框人话微调并落库
```

---

## 1. 为什么不能只靠现状（现有痛点与认知突破）

### 1.1 现有代码的半成品现状与缺口
对照两个活跃开发分支：
1. **`feat/module3-world-atlas-integration`** 已经落地了第一半纵轴架子：
   - `docs/mmorpg/29-wish-fulfillment-selection-and-bearing.md`
   - `packages/contracts/src/wish-fulfillment.ts`（`WishFulfillmentFrame`、8 个宽泛欲望轴、`WishFulfillmentThread`、`FantasyBearingRequirement`）
   - `packages/narrative/src/story-director-pipeline.ts`（`planWishFulfillment`、`worldWorkOrderFromStoryGap`）
   - `apps/server/src/routes/story-director-routes.ts`
2. **`feat/inspiration-chain-packs`** 已经落地了可检索的 Module 2 原子世界基座（如火影 110 卡双母本示范等），但两边的融合与第三模块前端 UI 尚未打通。

**目前尚缺的 4 个核心断点**：
1. **`WishFulfillmentFrame` 有宽泛 8 轴、无“单向定向锁”**：大模型容易退化成写“合理推进、合作共赢”的乖学生文案，或者在不同网文套路间随机串台；
2. **主观人物关系剧本缺少独立坐标**：技能与出场人物可由功能逻辑定准，但“攻略谁、什么情感/敌我剧本”高度主观，未单列偏好就容易跑偏；
3. **承重缺口目前仍一律打回 Module 1**：缺少 `WORLD_BEARING_GAP`（世界真缺规则/身价）vs `STORY_BEARING_GAP`（世界已有，男主需在第三模块靠剧情赚到资格/筹码）的程序分流；
4. **`apps/web` 尚无 Story Director 工作台**：第三模块后端管道已存在，但前端没有对应的可视化导演拍板台与微调入口。

### 1.2 从跨题材原著实证收敛出的核心法则

在 `male-webnovel-cognition` 中完成 **13 本跨题材原著倒推 + 5 本长篇盲测校验**后，确立以下三条硬约束作为下一轮架构设计前提：

1. **「意淫是定向思维」**：没有通用的“越猛越好”，每部作品只死锁一条极挑食、排他的单向通道（从第 1 章贯通到大结局）。
2. **收敛为极简「4+1 定向意淫锚点」**（经审账裁剪掉了“第 6 格冗余包装”；反平衡税保留为全局根原则，防串台保留为审片动作）：
   - **① 带入痛点**：目标男性 Reader 带着现实里哪一口憋屈穿进来？
   - **② 定向活法**：男主整本书不漂移的主导做人姿态与爽感主轴是什么？
   - **③ 专属破局武器（玩法 `T`）**：主要依靠哪类具体手段去赢？（决定客观技能与升级链）
   - **④ 定向验收回响**：周围世界与高份量人物给出什么反馈，才算真兑现？（受世界宏观政局盘面制约）
   - **⑤（+1）主观人物关系口味偏好**：本书专吃哪款男女情感/敌我处置剧本？
3. **与 Module 2 及金字塔层级 (`S01–S08`) 的真实生效边界**：
   - **`0A + S01`（书魂与全书总纲）**：`4+1` 锚点即可稳定锁死（仅需结合开局舞台盘面确定权势天花板）；
   - **`S02`（大卷）**：`4+1` 自身约命中 `70%`；**必须乘上 Module 2 粗颗粒世界规则与势力盘面**才升至 `90%+`，防止编出脱离世界规则的假梦；
   - **`S03–S04`（中卷与故事单元立项）**：脱离 Module 2 几乎为 `0%–30%`；**`4+1` × 真实 Module 2 原子图谱**可直接打穿至 `S03 80%–85%`、`S04 70%–75%`、技能链 `85%–90%+`；且**第 5 格主观口味**在实测中将人物关系命中率从 `30%–50%` 拉升至 `65%–70%+`；
   - **`S05–S08`（事件/场景/正文）**：预测天花板停在 `S04`，`S05` 以下必须由 `StoryEarningPlan + M01B + M04 + M05 + Reader Time` 现场演绎，`4+1` 仅作防跑偏与反平衡税质检红线。

---

## 2. 下一轮待设计的五大工程零件

> 本节为架构设计蓝图（待下一轮核对具体代码后落地细化接口与迁移脚本）。

### 零件 1｜持久化「4+1 定向频道卡」(`DirectionalWishAnchor`)
- **位置**：`packages/contracts/src/wish-fulfillment.ts` + SQLite 项目表（绑定到项目 `Project` / `S01` 根记录）。
- **核心设计**：
  - 在 `WishFulfillmentFrame` 最顶层引入 `directionalAnchor`（包含上述 5 个明确字段，以及可选的 `antiDriftGuardNotes` 防串台提示注脚，不新增独立大表格）；
  - 允许作者在开书前确定，并在每次后台调用编剧/导演/写手 API 时由代码自动置顶注入上下文，彻底消除“靠聊天记不住主基调”的漂移。

### 零件 2｜双轨精确探照灯（Module 2 检索过滤器升级）
- **位置**：`packages/context` / `WorldAtlasStoryContextBuilder`（对齐 `17-module3-world-atlas-integration.md` 与 `15-people-centered-narrative-axis.md`）。
- **核心设计**：
  - 不把全库上百张卡片无差别塞给 LLM，也不让 LLM 自由脑补世界里不存在的对象；
  - 按当前项目时间锚点与 `Project Reality` 可达范围，分成两条显式检索轨：
    1. **客观能力与局势轨（对齐锚点 #3 专属武器 + #4 验收天花板）**：检索可触达的功法/规则/资源/职位/组织与宏观局势边界；
    2. **主观高价人物轨（对齐锚点 #5 人物关系口味）**：检索高价人物卡、既有关系、独立欲望与意难平情绪矿。
  - 检索缺位信号保留透明：若 Module 2 尚未建出某领域卡片，系统明确知道这是地图盲区而非假装存在。

### 零件 3｜分步解耦的后台 API 流水线（保住“灵魂”而不牺牲“账本”）
避免在单一次 LLM 调用内同时要求“放飞意淫 + 填 12 栏严格 JSON + 自我审查”：
1. **Stage A｜定向造梦提案调用（生魂，低术语污染）**：
   - 输入：`4+1 定向锚点` + 探照灯筛出的高匹配 `10–20` 张 Module 2 卡 + 当前 `retainedAssets`；
   - 输出：紧扣本频道口味的 `3–5` 条具体 `S02/S03/S04` 意淫展开候选（允许对同一高价对象挂载多线程，严禁自行提前添加平衡税）。
2. **Stage B｜承重缺口三分流 (`classifyBearingGap`) + `StoryEarningPlan`**：
   - 选中目标后，代码核对 `FantasyBearingRequirement[]` 与当前 `Module 2 Source/Project Reality`：
     - **`WORLD_BEARING_GAP`**：世界本身缺规则/价格/人物背景 → 生成 `WorldWorkOrder` 回 **Module 1** 补齐；
     - **`STORY_BEARING_GAP`**：世界已有该对象与规则，但男主当前尚未通过剧情赢得资格/信任/筹码 → 留在 **Module 3** 生成 `StoryEarningPlan`（明确本拍必须打哪出戏、攒哪笔筹码、支持跨线资产交叉承重）；
     - **`HYBRID_BEARING_GAP`**：两边同时拆单各自补齐。
3. **Stage C｜独立干净上下文“红牌审片官” Gate**：
   - 使用与提案方完全隔离的上下文，仅检验 3 条硬线：① 是否跑出 `4+1` 频道串台？② 是否私自塞入平衡税（以负面代价强行削弱爽感）？③ 是否把计划内未实现资产当成已持有的现实？不通过自动打回重跑。

### 零件 4｜高低模型分层路由（降低生产成本）
结合项目已有工具链：
- **高频结构化杂活 / 卡片抽取 / 合规检查 / 测试生成 / 格式转换**：路由至轻量高并发模型（如 OpenCode Go `glm-5.3-flash` / `deepseek-v4.1-flash`）；
- **全书 `4+1` 定调 / S04 核心桥段遴选 / 红牌审片 / S08 核心正文演出**：路由至高质量主力模型，或支持作者从外部讨论导入定调卡后锁定运行。

### 零件 5｜网页端「第三模块导演拍板台 + 对话微调」(`apps/web`)
- 补齐 `apps/web/src/workspaces/` 目前缺失的 Module 3 Director 界面，复用现有后端 `story-director-routes.ts`：
  - **左侧 / 顶部**：本书锁定中的 `4+1 定向锚点卡` + 当前男主资产/关系账；
  - **主面板**：探照灯筛出的本拍高匹配对象 → 3–5 个定向意淫提案卡片 → 选中后自动展开 **World 缺口（发往模块一）vs Story 赚取单（本拍演什么）** → 红绿灯审片报告；
  - **侧边轻量微调对话窗**：90% 标准流程点选推进；仅在作者有特定灵感或嫌不够对味时输入人话微调，调整结果实时经后端校验后正式落库。

---

## 3. 下一轮开工清单（分支合并与架构设计起步顺序）

> 给下一窗口的精确起步指引：

1. **分支勘察与合流评估**：
   - 当前活跃分支为 `feat/inspiration-chain-packs`（含本轮提交及工作区未提交的 `world-atlas` 前端与火影 JSON 调整）；
   - `origin/feat/module3-world-atlas-integration` 持有最新的 `docs/mmorpg/28-*`、`29-*`、`packages/contracts/src/wish-fulfillment.ts` 与 `story-director-pipeline.ts`；
   - **第一步**先安全处理本地 WIP 后，将 `feat/module3-world-atlas-integration` 与 `feat/inspiration-chain-packs` 的关系理清并合流（或按分支规范开集成工作区），确保同一套代码库同时拥有 **110 卡真实火影 SQLite 库** 与 **Module 3 Wish-Fulfillment 骨架**。
2. **正式详细架构设计 & 契约对齐**：
   - 核对 `23`、`24`、`28`、`29` 与本预研方案（升级为正式 `CURRENT` 前需作者拍板确认），设计 `DirectionalWishAnchor` Schema、SQLite 迁移、`classifyBearingGap()` 与 `StoryEarningPlan` 契约，以及 Stage A/B/C 接口；
   - 将文档中 `28`、`29`、`30` 同步挂入 `docs/mmorpg/CURRENT.md` 权威目录。
3. **优先做真模型端到端 CLI/集成实跑**：
   - 接入本地 `narralume.sqlite` 里真实的 110 张火影卡，用真实模型 API 端到端跑通一轮「4+1 锁死 + 双轨检索 + 承重三分流 + `StoryEarningPlan` + 红牌审片」，把真输出摊开给作者验味，再铺开前端导演工作台开发。
