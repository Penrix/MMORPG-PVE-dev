# 第二模块｜World Atlas 设计防脱节锚点与独立 Obsidian + MCP 架构裁决（2026-12-17）

> **STATUS: CURRENT SUPPORT / ANTI-DRIFT GUARDRAILS & STANDALONE TOOLING.**
> 本文用于防止后续新窗口在阅读或改造第二模块 World Atlas 时再次脱节或单维度偏科。
> 本文件完全服从 [13：World Atlas 轻量核心](13-world-atlas-lightweight-core.md)、[14：世界内容框架 v0.1](14-world-atlas-content-framework-v01.md)、[15：People-Centered Narrative Axis](15-people-centered-narrative-axis.md) 与 [25：双对象空间](25-module2-dual-object-space.md)，**不新增任何与 13～15 冲突的新 Card Type 或专表**。

---

## 0. 一句话防脱节总纲

**第二模块 World Atlas 不是“干瘪的百科词条表”，也不是“某单一理论（圈层 / 物价 / 龙套 / 场景）的特化数据库”。它是以 `SilverBullet + Breadcrumbs + Relations` 三种插件思想为底座、承载「十个 World Family × 以人为本（People-Centered）」双轴的立体社会世界卡片网。**

```text
【底层极简结构（绝不动摇）】
  SilverBullet 思想 → 自由长文 Markdown 卡片是唯一真相（人/组织/地点保持立体血肉，不被死字段阉割）
  Breadcrumbs 思想  → 正文 `关系名：[[目标]]` 表达有向语义边 + 自动推导反向关系
  Relations 思想    → 任意卡片都可做图中心，按关系类型/卡类型自由筛选、1～2 跳展开

【上层双轴并存（绝不偏废）】
  内容分类轴：十个 World Family 并排（Space / People / Organization / Power / Asset / Economy / Activity / Information / Value / Playable）
  叙事关系轴：People-Centered 以人为本（同一批 Card + Typed Edge 上的默认查询与展开优先级）
```

---

## 1. 2026-12-17 实测中暴露并纠正的四类高频脱节错误（严禁重犯）

在 2026-12-17 跨窗口协作与 16 本完本小说反向对照中，模型曾连续出现以下四类典型脱节误判，特此立为红线：

| 脱节错误 | 误判表现 | 权威纠偏 |
| :--- | :--- | :--- |
| **错误 1：把模块边界混为一谈** | 拿完本小说正文去单考 World Atlas，把“爽点节拍、打脸公式、桥段套路、台词模板”算作 World Atlas 缺失 | 遵守 [25 号文档](25-module2-dual-object-space.md)：第二模块分 **A. World Object Space（World Atlas + Project Reality）** 与 **B. Creative Material Space（M03 创意素材库）**，爽点桥段与套路归 B 区和第三模块，**绝不塞进 World Atlas** |
| **错误 2：为了某个局部维度瞎加新 `kind` / 专表** | 看到小说里有物价、微场景、办事流程，就擅自发明 `price_ledger` / `scene_unit` / `procedure_sop` / `npc_cast` 等新 Card Type | 遵守 [14 号文档](14-world-atlas-content-framework-v01.md) 第 2.1 与第 8 节：严守 **17 种官方 `kind`**（`character / population / organization / institution / position / location / ability / rule / technology / resource / item / work / information / event / activity / creature / other`）。视图、玩法、观察镜头一律归派生视图或正文，不新建 Card Type |
| **错误 3：把“龙套基层生态”抬成母体重点** | 看到前 100 章出现很多房东、车夫、路人甲，误判“名人堂头重脚轻，应把龙套大量建卡” | **一本书的核心是高价名人与真实社会结构，一次性龙套没有资格污染第二模块公共母体。** 值得建卡的非顶层人物，仅限承载真实组织职能、关键入口或跨圈层桥接的具名人物；普通群体用 `population` 卡承载 |
| **错误 4：把“圈层理论”当成第二模块全部** | 听到作者强调圈层与咖位后，又走极端把整个 World Atlas 改成“圈层专用工具” | **圈层理论只是人际交往切面的一部分，远非全部。** 一个世界同时包含组织架构、势力阵营、职位权限、制度约束、地点场域、力量规则、资源流通、历史事件与信息认知。正因为人同时横跨组织、职位、阵营、圈子与资源，才需要 `Card + Typed Edge` + 以人为本（People-Centered）来自然渗透这一切 |

---

## 2. 卡片内容真正需要提升的方向（不改架构，只厚血肉与立体连接）

对标 16 本完本小说实读后，在**完全保留 17 种 `kind` 与 56+ 组可扩展中文语义关系词**的前提下，下一轮打磨 World Atlas 卡片应聚焦两件事：

1. **摆脱“精简百科履历腔”，发挥 SilverBullet 自由长文优势**：
   - `character` 卡：不只写生平概括，写实其性格判断倾向、标志性说话/处事方式、所处多维位置（组织/职位/阵营/人际圈子）、筹码、欲望、私人生活与跨期状态变化；
   - `organization` / `position` / `institution` 卡：写实组织内部派系、任命与否决权、准入门槛、日常运转与潜规则、可调动财源与人形接口；
   - `location` 卡：不只写宏观地名，写实可进入的空间层次、常驻与把关人物、日常运行与核心活动；
   - `resource` / `item` / `ability` 卡：写实具体交易价格/稀缺来源、实际可演动作与社会流通链，不杜撰原著未明示的平衡代价。
2. **加密多维立体 `Typed Relations`**：
   - 同一个人物同时连出「所属组织 / 任职职位 / 阵营立场（盟友·敌对·竞争）/ 人际关系（师徒·亲属·搭档·中间人）/ 掌握能力 / 拥有资产 / 活动地点 / 参与事件 / 知晓信息」，让 **组织架构、势力阵营、人际圈层、咖位权重、权力人形接口** 自然交织在同一张图谱上。

---

## 3. 独立工具化落地形态（Obsidian Vault + 插件 + 独立 MCP）

为让第二模块脱离单一写作软件前端束缚、同时服务「作者人工浏览编辑」与「任意 AI 写作 Agent 按需调用」，确立以下独立双壳架构（独立工程：`world-atlas-obsidian`）：

```text
标准 Markdown Obsidian Vault（一世界一目录，纯 .md 卡片 = 唯一真相源）
                         │
               @world-atlas/core（共享解析与派生图索引内核）
               ├── 严格 17 种官方 kind + 建议性非强制模板提示
               ├── 正文 `关系名：[[目标]]` 解析 + 56+ 组反向关系自动推导
               ├── Relations 过滤（按关系类型 / 卡片类型 / 1～2 跳遍历）
               └── People-Centered 默认展开优先级 + LLM 子图上下文打包
               ┌─────────┴─────────┐
               ▼                   ▼
   obsidian-world-atlas      world-atlas-mcp
  （Obsidian 社区插件）     （独立 stdio MCP Server）
   给人浏览、筛选、建卡、    不开 Obsidian 也能供任意
   点红链、看反向关系与图    AI / 写作流按需检索母体
```

- **绝不把 MCP 绑死在 Obsidian 进程内**；
- **派生索引随时可删可重建**，卡片 `.md` 文件永远是唯一真相源；
- **MCP 默认只读母体**，严禁写章 AI 把单本小说的 L4 派生现实写回公共母体。
