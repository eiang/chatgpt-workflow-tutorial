# 个人 ChatGPT Agent 工作流最佳实践指南

> 适用范围：ChatGPT 的 Chat、ChatGPT Work、Codex、Projects、聊天/任务及 Side Chat  
> 核验日期：2026-07-31  
> 原则：优先采用 OpenAI 官方公开说明；官方没有明确说明的界面行为，会标注为“未公开”或“界面观察”。

---

## 1. 一页结论

### 1.1 三种工作方式

| 模式 | 核心职责 | 典型任务 | 主要输出 |
|---|---|---|---|
| **Chat** | 提问、讨论、探索和轻量创作 | 问答、搜索、头脑风暴、比较选项、短文改写 | 答案、建议、草稿、决策方向 |
| **ChatGPT Work** | 承接较大、多步骤工作，并产出可审阅结果 | 研究、分析文件、制作报告/表格/演示、项目计划、重复工作 | 可复用文档、文件、分析和完成结果 |
| **Codex** | 使用开发工具处理软件工程任务，并展示技术细节 | 理解代码库、实现功能、调试、运行测试、审查 PR | 代码变更、测试结果、技术说明、Diff |

OpenAI 的官方选择标准是：问题或来回讨论用 Chat；需要把较大任务推进到可审阅成果时用 Work；需要开发者工具和技术细节，尤其是软件开发时用 Codex。[官方说明：Use ChatGPT](https://learn.chatgpt.com/docs/use-chatgpt)

### 1.2 核心工作流

```text
Chat：探索问题与做决定
  ↓
交接摘要 / 项目来源 / 明确规格
  ↓
Work：研究、组织、制作可审阅成果
  ↓
PRD / 技术规格 / 验收标准 / 项目文件
  ↓
Codex：实现、测试、审查和交付代码
```

这是一种推荐的任务分流方法，不是所有任务都必须依次经过三个模式。简单任务只用 Chat；需求已经清楚的软件任务可以直接进入 Codex；不涉及开发的交付物通常到 Work 即可结束。

---

## 2. Chat、Work、Codex 的职责边界

## 2.1 Chat：把问题想清楚

适合：

- 快速问答、解释和学习；
- 搜索资料或比较选项；
- 头脑风暴、澄清目标；
- 撰写或改写较短内容；
- 在投入较大工作前确认方向。

Chat 阶段应回答：

1. 我真正要解决的问题是什么？
2. 哪些选择已经确定？
3. 哪些是假设或待验证事项？
4. 是否值得升级为一个多步骤任务？

不建议让 Chat 承担：

- 需要持续使用多个工具的大型任务；
- 需要生成并反复检查多个文件的交付；
- 直接修改复杂代码库并运行验证。

## 2.2 ChatGPT Work：把目标做成可审阅成果

适合：

- 需要多个步骤、来源、文件或工具；
- 手工完成需要较多时间；
- 要生成可审阅、编辑或复用的结果；
- 需要定期重复、监控或更新。

给 Work 的请求应包含：

- **Outcome**：最终要得到什么；
- **Sources**：必须使用哪些资料、文件或插件；
- **Constraints**：边界、格式、受众、禁止事项；
- **Quality bar**：什么样才算好；
- **Review point**：何时停下让人确认。

Work 可以在桌面端使用本地文件、应用和浏览器；Cloud 选项适合在关闭电脑后继续或跨设备查看，Local 适合依赖本机文件和应用的任务。实际可用能力取决于套餐、工作区设置和权限。[官方说明：Get started with ChatGPT Work](https://learn.chatgpt.com/docs/get-started-with-work)

## 2.3 Codex：把工程要求实现并验证

适合：

- 阅读和理解代码库；
- 实现或修改功能；
- 定位和修复缺陷；
- 编写、运行测试及检查构建；
- 审查变更、提交或 Pull Request。

给 Codex 的默认任务结构：

```markdown
## Goal
要实现或修复什么。

## Context
相关仓库、目录、文件、报错、PRD 或技术文档。

## Constraints
架构、兼容性、安全要求、编码规范和禁止事项。

## Done when
可验证的完成条件，例如测试通过、问题无法复现、行为符合规格。
```

复杂或含糊的开发工作先使用 Plan mode，让 Codex 收集上下文、提出问题并形成计划；然后再实施。长期仓库约定应写入 `AGENTS.md`，而不是在每个任务中重复。[官方说明：Codex best practices](https://learn.chatgpt.com/docs/best-practices)

---

## 3. 上下文如何流转

不要把“账号记忆”“Project 上下文”“当前聊天记录”和“交接材料”混为一谈。

## 3.1 四层上下文

### A. 当前聊天上下文

同一聊天保留自己的消息、结果和工作轨迹。相关工作继续在同一聊天中，有利于沿用同一上下文；真正独立的结果应新建聊天。

### B. Project 共享上下文

Project 用于保存相关聊天、文件、项目指令和连接来源。项目内的 Chat 和 Work 聊天可以共享项目文件、指令及来源，但每个聊天仍保留自己的独立记录。

Project 适合：

- 工作会持续一段时间；
- 会产生多个成果；
- 多个聊天依赖同一批资料；
- 需要明确的上下文边界。

[官方说明：Projects and chats](https://learn.chatgpt.com/docs/projects)

### C. Memory

Memory 是跨聊天使用有用背景的机制，不等同于把全部历史聊天逐字装入当前上下文。其行为受个人设置、套餐和工作区策略影响。

新建 Project 时如可选：

- **Project-only memory**：可参考同一项目内的其他对话，但不参考项目外的对话或此前保存的个人记忆；
- **Default memory**：可参考项目内对话和保存的记忆；能否参考项目外对话取决于套餐和工作区。

需要敏感信息隔离或长期专注于单一项目时，优先新建启用了 Project-only memory 的 Project。[官方说明：Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

#### 如何开启 Project-only memory

Project-only memory 必须在**新建 Project 时**选择，不能在一个已经创建的 Project 上直接切换。

操作步骤：

1. 打开 ChatGPT 的 **Settings（设置）**；
2. 进入 **Personalization（个性化）→ Memory（记忆）**；
3. 确认账号和工作区所需的 Memory 设置已经开启；
4. 返回侧边栏，选择 **New project（新建项目）**；
5. 在新建 Project 的窗口中找到 **Memory**；
6. 选择 **Project-only（仅限项目）**，而不是 **Default（默认）**；
7. 设置项目名称、图标等信息并创建；
8. 在该 Project 内添加项目指令、Sources、文件和聊天。

> 不同客户端、语言和灰度版本的菜单名称可能略有差异，但必须在“创建 Project”的流程中选择 Project-only，而不是在创建后的普通项目设置里寻找转换开关。

#### 开启所需的 Memory 设置

根据 OpenAI 当前官方说明：

- **Enterprise 用户**：个人设置中需要开启 **Reference saved memories**，同时管理员必须在 Workspace 中启用 Memory；
- **其他订阅用户**：个人设置中需要开启 **Reference saved memories** 和 **Reference chat history**；
- 如果使用了新版统一 Memory 界面，开关文字可能显示为 **Enable memory** 或类似名称；
- 工作区管理员关闭 Memory、账号开关未启用或功能尚未出现在当前客户端时，Project-only 选项可能不会显示。

#### 已有 Project 怎么办

现有 Project 不能直接改为 Project-only memory。需要：

1. 新建一个 Project；
2. 创建时选择 **Project-only**；
3. 重新设置 Project Instructions；
4. 将需要的文件和 Sources 加入新 Project；
5. 把原 Project 中需要保留的聊天移动到新 Project；
6. 检查旧 Project 中是否还留有敏感或不再需要的聊天和文件。

聊天移入新 Project 后，会继承新 Project 的指令和文件上下文。Project-only memory 不能设置为账号级全局默认，每个 Project 都需要单独选择。

#### 共享 Project 的特殊规则

共享 Project 会自动变为 Project-only memory，以避免使用任何成员在该 Project 之外的个人上下文、Custom Instructions 或 Memories。进入这一状态后，官方说明不能再改回 Default memory。

#### 如何确认已经开启

打开 Project 的设置或项目信息，检查其 Memory 是否标为 **Project-only**。还可以在项目聊天中询问：

```text
请说明当前对话可使用的上下文边界。
你是否可以引用本 Project 之外的聊天或我的个人保存记忆？
```

模型的回答只能作为辅助检查，最终仍应以 Project 设置界面显示的 Memory 类型为准。

#### 看不到 Project-only 选项时

依次检查：

1. 你是否正在**新建** Project，而不是编辑已有 Project；
2. Settings → Personalization 中的 Memory 是否开启；
3. 工作区管理员是否启用了 Memory；
4. 当前登录的账号、套餐和 Workspace 是否正确；
5. Web、桌面端或移动端是否已更新；
6. 退出并重新登录后是否出现。

如果仍未出现，不要假设当前 Project 已隔离。可以暂时避免放入敏感信息，并查阅最新的 [Projects in ChatGPT 官方说明](https://help.openai.com/en/articles/10169521-projects-in-chatgpt) 或联系工作区管理员/OpenAI Support。

### D. 显式交接材料

最可靠的跨模式交接不是期待 AI 自动“全都记得”，而是提供一份短而明确的交接材料：

```markdown
# Handoff

## 目标

## 已确认的决定

## 输入资料

## 约束和非目标

## 未解决问题

## 下一阶段交付物

## 验收标准
```

对于软件开发，PRD、技术规格、验收标准和仓库内文档是比长篇探索聊天更可靠的执行依据。

## 3.2 Chat → Work 的流转

如果界面提供 **Continue in Work mode**，可以用它继续当前工作。不过，OpenAI 官方公开文档确认了 Chat/Work 的模式选择，却没有公开该菜单在所有客户端中究竟是“沿用同一线程”“创建分支”还是“生成摘要后迁移”的完整内部规则。

因此切换后先做一次交接检查：

```text
请先用不超过 10 条总结你从此前上下文获得的：
目标、已确认决定、约束、待办和预期交付物。
不要开始执行，等我确认后再继续。
```

发现遗漏时，补充 Handoff 或项目来源，不要盲目假设上下文已完整迁移。

## 3.3 Work → Codex 的流转

官方文档说明，在 Codex 的 New chat 中可以打开已有 ChatGPT 聊天并把它加入 Codex 聊天；但官方没有承诺任何方式都会把此前所有隐含判断无损传入代码任务。[官方说明：Projects and chats](https://learn.chatgpt.com/docs/projects)

正式开发前至少交付：

- 已批准的 PRD 或 Feature Spec；
- 技术约束和非目标；
- 目标仓库或工作目录；
- 验收标准；
- 测试、构建和审查要求。

---

## 4. Project、Task、Side Chat 的组织方式

## 4.1 Project：长期上下文容器

建议结构：

```text
Project：产品或长期主题
├── Project Instructions：角色、风格、通用约束
├── Sources：稳定资料、决策记录、规格和参考文件
├── Chat：方向探索
├── Work Chat：某项可审阅成果
├── Work Chat：另一项独立成果
└── Codex Chat / Local Project：某项工程实现
```

原则：

- 一个 Project 对应一个长期主题或同一组资料；
- 一个聊天对应一个明确结果；
- 不相关的工作拆到不同 Project；
- 对所有聊天都有效的要求写进 Project Instructions；
- 需要跨聊天稳定复用的内容保存为 Project Source 或文件。

### Work Project 和 Codex Project 能否是同一个

**在 ChatGPT 桌面端可以把它们组织在同一个项目工作空间中，但需要区分两个上下文层：**

| 上下文层 | 主要内容 | 主要使用者 |
|---|---|---|
| **ChatGPT Project 上下文** | Project Instructions、Sources、上传文件、连接来源、Chat/Work 聊天 | Chat、Work，以及从该 Project 启动的相关聊天 |
| **Local/Codex Project 上下文** | 本地文件夹、代码、Git 仓库、`AGENTS.md`、`.codex/config.toml`、本地工具 | 桌面端 Codex、Codex CLI、IDE 扩展 |

ChatGPT 桌面端的 **Projects** 视图会把 ChatGPT Projects 和 Local Projects 放在一起。一个 Project 可以没有本地文件夹，也可以通过 **Edit project → Add folder** 关联一个或多个本地文件夹。因此，同一个长期产品可以使用一个项目入口，同时承载：

- Chat 的需求探索；
- Work 的研究、PRD、报告和设计成果；
- Codex 对本地代码库的开发、测试和审查。

但以下几件事**不会仅因 Project 名称相同而自动发生**：

- 两个同名 Project 不会自动合并；
- ChatGPT Project 的 Sources 不会自动写入 Git 仓库；
- 本地仓库的代码不会自动上传成 Project Source；
- Codex CLI 和 IDE 扩展不直接显示 ChatGPT 的 Projects 视图；
- Web 或移动端的 Work 不会自动获得你电脑上某个本地文件夹的访问权。

因此，“同一个 Project”最佳理解为：**在桌面端使用同一个项目入口，把知识上下文和本地代码文件夹显式关联起来；在 CLI、IDE 或 Cloud 中则通过仓库文件和明确交接材料保持一致。**

[官方说明：Projects and chats](https://learn.chatgpt.com/docs/projects)

### 如何把 Work 和本地 Codex 组织到同一个 Project

推荐步骤：

1. 在 ChatGPT 中创建用于长期产品的 Project；
2. 设置 Project Instructions，并添加需求、调研和决策类 Sources；
3. 在桌面端打开 Project 菜单，选择 **Edit project**；
4. 选择 **Add folder**，添加本地代码仓库根目录；
5. 将主要 Git 仓库设为 **Primary folder**；
6. 在同一 Project 内分别新建 Work Chat 和 Codex Chat；
7. Work 负责维护业务和产品成果，Codex 负责修改 Primary folder 中的代码；
8. 将必须长期约束开发的内容同步进仓库内的 `AGENTS.md` 或 `docs/`；
9. 每个独立成果使用单独聊天，不要把研究、开发和审查全部塞进一个线程。

Primary folder 很重要：

- 新聊天默认从 Primary folder 开始；
- Codex 的 Git 操作以 Primary repository 为目标；
- Codex 会从 Primary folder 自动发现 `AGENTS.md`、skills 和 `config.toml`；
- Secondary folders 可以读写和搜索，但 Codex 不会自动从其中发现上述工程配置。

### 本地代码文件如何管理

如果代码已经在电脑上：

```text
Product Project
├── ChatGPT Context
│   ├── Project Instructions
│   ├── Sources
│   └── Chat / Work Chats
└── Attached folders
    ├── Primary: product-repo/
    │   ├── AGENTS.md
    │   ├── README.md
    │   ├── docs/
    │   ├── src/
    │   └── tests/
    └── Secondary: design-assets/ 或 shared-docs/
```

建议把以下内容放入 Git 仓库，作为工程侧的长期事实来源：

- `AGENTS.md`：构建、测试、代码规范、禁止事项和完成标准；
- `README.md`：项目用途、安装和基本运行方法；
- `docs/product/`：已批准的 PRD、用户流程和业务规则；
- `docs/architecture/`：架构、数据模型、接口和重要决策；
- `docs/decisions/`：需要版本管理的 ADR 或 Decision Log；
- `tests/`：可执行的验收和回归验证。

Project Sources 更适合保存调研、会议资料、外部参考和便于 Work 使用的总结。对实现有约束力的最终规格应尽量进入 Git 仓库，避免 Project Source 和代码仓库出现两个互相冲突的“最终版本”。

### GitHub 仓库已经拉到本地

GitHub 仓库一旦 clone 到本地，对 Codex 来说就是普通本地 Git 仓库：

1. 把 clone 后的仓库根目录添加到 Project；
2. 将它设为 Primary folder；
3. 确认当前 branch 和工作区状态；
4. 在仓库根目录维护 `AGENTS.md`；
5. 让 Codex 在这个 Project 内开发、测试和审查；
6. 需要并行修改时，为不同 Codex Chat 使用独立 worktree，避免同时写同一个工作目录；
7. 人工审查后再 commit、push 或创建 PR。

本地仓库的 remote 是否指向 GitHub，不改变 Project 的基本组织方式。Codex 操作的是本地 working tree，GitHub 是其远程协作和发布目标。

### GitHub 仓库只在远端，没有拉到本地

有两种方式：

#### 方式 A：先 clone 到本地（个人开发的默认推荐）

- 适合需要本机 IDE、数据库、应用、浏览器或已有开发环境；
- clone 后按“本地代码文件”方式添加为 Primary folder；
- 本地测试、人工审查和调试最直接。

#### 方式 B：使用 Codex Cloud environment

- 在 Codex 设置中连接可访问的 GitHub 仓库并配置环境；
- Cloud Chat 启动时会在隔离容器中 checkout 所选仓库、分支或 commit；
- 可配置依赖安装、环境变量、Secrets 和网络权限；
- 完成后查看 Diff，并根据权限创建 PR 或继续修改。

[官方说明：Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environment)

Cloud environment 和本地 clone 是两套执行环境。不要假设其中一边的未提交修改、依赖、Secret 或临时文件会自动出现在另一边。需要在两边衔接时，通过 Git commit/branch/PR，或使用产品提供的 Handoff/apply 流程。

### 多仓库或前后端分离项目

桌面端 Local Project 可以添加多个文件夹。建议：

```text
Project：电商 SaaS
├── Primary folder: ecommerce-web/       # 主要开发和 Git 操作目标
├── Secondary folder: ecommerce-api/     # 可供读取和修改
└── Secondary folder: product-docs/      # 共享设计或文档
```

每次 Codex 任务都应明确本次允许修改哪些仓库。需要对另一个仓库执行主要 Git 操作时，可以调整 Primary folder，或为该仓库建立独立 Project。无关仓库不要放入同一个 Project，以免扩大上下文和写入范围。

官方说明 Remote Projects 当前只支持一个文件夹；涉及多仓库的远程任务应拆分 Project，或将仓库组织成合适的 monorepo。[官方说明：Projects and chats](https://learn.chatgpt.com/docs/projects)

### 推荐的“单一事实来源”规则

| 内容 | 推荐事实来源 |
|---|---|
| 个人偏好、项目沟通风格 | Project Instructions |
| 原始调研、会议材料、外部参考 | Project Sources |
| 当前业务决策摘要 | `Decision_Log.md` 或保存的 Project Source |
| 最终 PRD、接口、架构和开发约束 | Git 仓库的 `docs/` |
| Codex 工作方法、命令和验收规则 | Git 仓库的 `AGENTS.md` |
| 实际实现状态 | Git commit、branch、PR 和测试结果 |

如果同一文档既存在于 Project Sources 又存在于仓库中，应明确哪一个是主版本。推荐让仓库内版本成为需要和代码同步演进的正式版本，Project Source 只保存摘要或入口。

## 4.2 Task / Chat：一个明确结果

桌面界面可能把 Work 或 Codex 会话称作 Task，其他官方文档常用 Chat。实务上可把它理解为“围绕一个结果的执行线程”，但不要默认它是传统项目管理软件中的任务卡。

命名建议：

```text
[研究] 2026 AI 工作流官方资料核验
[文档] 个人 Agent 工作流指南 v1
[开发] 工作流路由器 MVP
[审查] MVP 验收与回归测试
```

保持“一聊天一结果”。同一问题的修订留在原聊天；目标已经改变则新建聊天。

## 4.3 Side Chat（界面可能显示“侧边任务”）

官方把 `/side` 描述为从当前聊天创建的 **ephemeral side chat**：

- 从当前聊天临时分叉；
- 侧聊记录与主聊天分开；
- 适合在不打断主任务的情况下询问状态、解释或做一次聚焦检查；
- 完成后返回主聊天。

[官方说明：Side chat](https://learn.chatgpt.com/docs/reference/slash-commands#start-a-side-chat-with-side)

适合：

- “当前做到哪了？请给我非技术摘要。”
- “解释一下刚才提到的概念，不要改变主任务。”
- “帮我快速检查这个计划是否有明显风险。”

不适合：

- 需要长期保存和持续推进的独立成果；
- 与主任务同时修改同一批文件；
- 需要成为正式项目输入的重要决策。

如果侧聊形成重要结论，应把结论明确写回主聊天或保存成 Project Source。

> **关于“选中文字 → 更多详情”**：当前官方资料未明确说明这个具体 UI 入口在所有客户端中的实现。若实际体验是打开一个快速、聚焦的侧聊，可以按 Side Chat 使用；但不应把它称为 Artifact，也不应假设它自动成为长期项目资产。

---

## 5. Chat → Work → Codex 最佳实践

## 5.1 阶段一：Chat 探索

目标：澄清问题，不急于制作大型成果。

操作：

1. 描述背景、目标和当前困惑；
2. 比较方案并识别假设；
3. 明确最终选择和不做什么；
4. 让 Chat 生成 Handoff；
5. 通过下一节的 Project 决策门，决定继续当前聊天还是建立 Project；
6. 决定下一阶段使用 Work、Codex，还是直接结束。

退出条件：

- 目标基本明确；
- 关键选择已记录；
- 下一阶段成果和受众清楚。

## 5.2 阶段转换前：Project 决策门

Project 不是必须等 Chat 阶段结束后才建立。最佳实践分为两种路径：

### 路径 A：开始前就新建 Project

如果任务一开始已经满足以下任一情况，应先建 Project，再在 Project 内开始 Chat：

- 明确会持续数天、数周或更久；
- 预计产生两个或更多独立成果；
- 后续多个 Chat、Work 或人员需要使用同一批文件和来源；
- 需要稳定的项目指令、术语、受众或输出标准；
- 属于敏感工作，需要使用 Project-only memory 建立上下文边界；
- 需要与团队成员共享并持续积累上下文。

典型例子：

- 创业项目：市场研究、PRD、路线图和 MVP 开发；
- 论文或课程：选题、资料整理、写作和答辩材料；
- 软件产品：需求、设计、开发、测试和发布；
- 长期客户、部门或公司知识工作。

### 路径 B：先 Chat 探索，再升级为 Project

如果一开始只是一个不确定、一次性的问题，可以先使用普通 Chat。当出现以下任一信号时，在进入 Work 前建立 Project：

- 一个问题开始分化出研究、报告、计划等多个成果；
- 需要上传或反复使用同一批文件；
- 预计要开启多个独立聊天；
- 当前讨论已经形成值得长期保留的决定；
- 准备把探索结果交给 Work 或 Codex 继续；
- 普通聊天开始变长，后续上下文容易混乱。

此时的推荐操作：

1. 让 Chat 生成 Handoff；
2. 新建 Project，并选择合适的 memory 类型；
3. 添加 Project Instructions；
4. 将现有 Chat 移入 Project，或在 Project 内新建聊天并加入 Handoff；
5. 把稳定资料、最终决定和规格保存到 Sources；
6. 再启动 Work 或后续 Codex 工作。

官方说明：现有聊天移入 Project 后，会继承该 Project 的指令和文件上下文。[官方说明：Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

### 不需要新建 Project 的情况

同时满足以下条件时，继续使用普通 Chat 即可：

- 一次性、自包含的问题；
- 只需要一个较短结果；
- 不依赖长期文件、指令或其他聊天；
- 完成后基本不会继续；
- 不需要独立的上下文边界。

### 项目创建时点速查

| 当前情况 | 何时建 Project |
|---|---|
| 一开始就知道是长期、多成果工作 | **开始 Chat 前建立** |
| 一开始只是探索，后来扩大 | **Chat 探索完成、进入 Work 前建立** |
| 只做一个自包含的报告，但需要 Work | Project 可选；资料不会复用时可直接用独立 Work Chat |
| 已有明确规格，直接修改一个代码库 | 可直接进入对应的 Codex 本地项目；若还要管理产品资料和多个非代码成果，再建 ChatGPT Project |
| 涉及敏感或需严格隔离的上下文 | **开始前新建并选择 Project-only memory** |
| 多个聊天需要共享文件和项目指令 | **开启第二个聊天前建立** |

推荐的默认判断：

```text
会持续？会产生多个成果？会复用同一批资料？
需要多个聊天？需要严格上下文边界？
        │
        ├─ 任一为“是” → 新建 Project
        │
        └─ 全部为“否” → 继续独立 Chat / Work
```

OpenAI 官方建议：当工作会持续、产生多个输出或依赖相同文件和来源时创建 Project；自包含且不需要共享项目上下文的工作可以不建 Project。[官方说明：Projects and chats](https://learn.chatgpt.com/docs/projects)

## 5.3 阶段二：Work 交付

目标：把已确认方向变成可审阅、可复用成果。

操作：

1. 如果通过了 Project 决策门，在新建或现有 Project 内启动 Work；否则启动独立 Work Chat；
2. 添加 Handoff、文件和必要来源；
3. 指定成果格式、受众、质量标准；
4. 要求标明假设、来源和无法访问的信息；
5. 打开生成文件并逐项检查；
6. 将最终版本保存为 Project Source 或正式文件。

退出条件：

- 成果已通过人工审阅；
- 关键事实和引用已核查；
- 若需开发，规格和验收标准已冻结到可执行程度。

## 5.4 阶段三：Codex 实现

目标：在正确的代码库和权限边界内完成、验证并审查变更。

操作：

1. 选择正确的本地项目、仓库或工作目录；
2. 提供规格、约束、相关文件和 Done when；
3. 复杂任务先 Plan；
4. 实施后运行测试、构建、Lint 或类型检查；
5. 审查 Diff 和潜在回归；
6. 让 Codex 汇报变更、验证结果和剩余风险。

退出条件：

- 验收标准满足；
- 必要检查通过，或失败项已明确说明；
- 人工审阅了关键代码和副作用；
- 规格、文档和实现保持一致。

---

## 6. 实际操作 SOP

## SOP A：一次性问题

1. 新建 Chat；
2. 提问并补充必要上下文；
3. 核对答案；
4. 结束，不创建 Project。

## SOP B：研究、报告或文件交付

1. Chat 澄清问题；
2. 工作会持续或有多个成果时创建 Project；
3. 设置 Project Instructions；
4. 添加稳定来源；
5. 在 Work 中提交 Outcome / Sources / Constraints / Quality / Review point；
6. 审阅生成结果；
7. 将最终结果保存为 Project Source 或文件；
8. 完成后归档聊天以整理侧边栏。

## SOP C：软件功能开发

1. Chat 讨论需求和方案；
2. Work 生成并审阅 PRD、流程及验收标准；
3. 将产品 Project 与本地仓库文件夹显式关联，或配置对应的 Codex Cloud environment；
4. 将正式规格加入代码仓库的 `docs/`，并在 Project Sources 中保存摘要或入口；
5. 将目标 Git 仓库设为 Primary folder；多仓库任务明确允许修改的范围；
6. 在 Codex 中确认正确仓库、branch 和工作目录；
7. 提供 Goal / Context / Constraints / Done when；
8. 复杂任务先 Plan；
9. Codex 实现、测试和自查；
10. 人工审查 Diff；
11. 记录决策和后续事项；
12. 完成后归档当前聊天。

## SOP D：长期项目

1. 新建专用 Project；敏感或需隔离时，在创建窗口的 Memory 设置中选择 Project-only；
2. 写清 Project Instructions；
3. 建立 `Vision.md`、`Decision_Log.md`、`PRD.md` 等稳定资产；
4. 每个独立成果开启一个新聊天；
5. 跨聊天依赖优先放入 Sources 或正式文档；
6. 定期合并过时资料并更新决策记录；
7. 归档已完成聊天，但不要把归档当作上下文隔离；
8. 要排除某段项目对话时，将其移出 Project 或删除，并检查 Memory。

---

## 7. 额度与 Token：官方纠错

### 已由官方明确说明

- **ChatGPT Work 与 Codex 共享 pricing、credits 和 usage limits。**
- **Standard Chat usage 与 Work/Codex 的 agentic usage 分开。**
- 消耗会随模型、上下文长度、任务时长、工具调用、检索、缓存和输出大小变化；不能只按输入 Prompt 的字数估算。
- 项目内聊天的额度仍基于订阅级别，Project 本身不会建立一个独立 Token 池。

[官方说明：Pricing](https://learn.chatgpt.com/docs/pricing)  
[官方说明：ChatGPT Work admin FAQ](https://learn.chatgpt.com/docs/enterprise/work-admin-faq)

### 不应再采用的说法

此前“Work 和 Codex 是否共享额度没有官方结论”的说法已经过时。当前官方文档已明确它们共享额度体系。

### 官方未提供统一固定公式

官方没有给出一个对所有套餐和任务永久有效的“每次 Work/Codex 消耗多少 Token 或 credits”的简单公式。实际数字和限制会随套餐、模型、功能、地区及政策变化，应以产品内 Usage/Plan 页面和当前官方 Pricing 为准。

---

## 8. 归档、删除与上下文：官方纠错

### 归档

官方明确说明：

- 归档用于把聊天从侧边栏隐藏；
- 归档不等于删除；
- 归档聊天仍保存在账号中，遵循与未归档聊天相同的保留规则；
- 可以从设置中的 Archived chats 恢复。

[官方说明：Chat and File Retention Policies](https://help.openai.com/en/articles/8983778-chat-and-file-retention-policies-in-chatgpt)

### 归档是否停止共享上下文或记忆

不能把归档当作可靠的上下文隔离开关。

当前官方 Project FAQ 明确说：如果希望 Project memory 忽略某个对话，需要**删除该对话或把它移到其他 Project**。当前 Memory FAQ 还说明，要彻底删除 ChatGPT 可能知道的信息，需要处理其所有来源，包括历史聊天、归档聊天、文件和 Memory summary。[官方说明：Projects in ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)；[官方说明：Memory FAQ](https://help.openai.com/en/articles/8590148)

因此：

| 目标 | 应采取的操作 |
|---|---|
| 只想整理侧边栏 | 归档 |
| 暂时隐藏但以后恢复 | 归档 |
| 不想让某项目对话影响 Project memory | 移出 Project 或删除 |
| 删除聊天数据 | 删除聊天 |
| 清除已经形成的记忆 | 同时检查并编辑/删除 Memory summary 或 Saved memories |
| 从一开始不使用或产生记忆 | 使用 Temporary Chat；Temporary Chat 不能加入 Project |

---

## 9. 常见错误和避免方法

### 错误 1：所有事情都放在一个超长聊天

后果：目标漂移、噪声增加、难以复用。

改法：同一项目共享资料，但每个明确结果使用独立聊天。

### 错误 2：每个问题都启动 Work 或 Codex

后果：增加等待和 agentic credits 消耗。

改法：快速问题、轻量改写和决策建议使用 Chat。

### 错误 3：把探索聊天原样交给 Codex

后果：候选方案、废弃想法和最终决定混在一起。

改法：先生成 Handoff、PRD、技术约束和验收标准。

### 错误 4：相信 Project 会逐字、完整地记住全部聊天

后果：隐含细节丢失，执行结果与预期不一致。

改法：关键决定进入 Project Instructions、Sources、Decision Log 或规格文档。

### 错误 5：把 Side Chat 当作正式并行任务

后果：重要决定留在临时分支，主任务无法稳定获得。

改法：Side Chat 只做解释、状态或风险检查；正式结论写回主聊天。

### 错误 6：把“更多详情”当作 Artifact

后果：误以为内容已成为长期资产。

改法：只有明确保存为 Project Source、文件或正式可编辑产物后，才把它视作项目资产。

### 错误 7：把归档当作删除或上下文隔离

后果：数据仍被保留，相关记忆也可能仍存在。

改法：整理用归档；隔离用 Project-only memory、移出项目、删除和 Memory 管理。

### 错误 8：只要求“做完”，不定义验收

后果：输出看似完整，但无法判断是否真的完成。

改法：始终加入 Done when、测试、核查项或人工 Review point。

### 错误 9：同时让多个任务修改同一资源

后果：文件、分支或外部系统发生冲突。

改法：并行任务保持独立；代码并行使用不同 worktree；避免两个聊天同时写同一来源。[官方说明：Long-running work](https://learn.chatgpt.com/docs/long-running-work)

---

## 10. 可直接复制的路由检查表

```markdown
# 开始任务前

## 1. 这是什么任务？
- [ ] 快速问答、讨论、比较或短改写 → Chat
- [ ] 多步骤、文件、工具或可审阅交付物 → Work
- [ ] 代码库、调试、测试、PR 或功能实现 → Codex

## 2. 是否需要 Project？
- [ ] 会持续一段时间
- [ ] 会产生多个成果
- [ ] 多个聊天依赖同一批资料
- [ ] 需要严格上下文边界

任一项为“是”，优先建立 Project。

## 3. 输入是否齐全？
- [ ] 目标
- [ ] 相关上下文或来源
- [ ] 约束与非目标
- [ ] 输出格式和受众
- [ ] 验收标准
- [ ] 审阅或批准节点

## 4. 结束前是否完成？
- [ ] 关键事实和引用已核查
- [ ] 生成文件已实际打开检查
- [ ] 假设和无法访问的信息已标明
- [ ] 重要决定已进入长期资产
- [ ] 后续任务已有明确 Handoff
```

---

## 11. 推荐的个人 Project 模板

```text
Project：我的 AI 工作流系统
├── Project Instructions
│   ├── 默认语言和表达风格
│   ├── 引用与事实核验要求
│   └── 交付质量和审批规则
├── Sources
│   ├── 个人 ChatGPT Agent 工作流最佳实践指南.md
│   ├── Prompt_Templates.md
│   ├── Decision_Log.md
│   └── Lessons_Learned.md
├── Chats
│   ├── [探索] 新功能和使用场景
│   ├── [文档] 工作流指南迭代
│   ├── [产品] AI Workflow Generator PRD
│   └── [审查] 官方资料季度复核
└── Attached local folders
    ├── Primary: ai-workflow-generator/
    │   ├── AGENTS.md
    │   ├── README.md
    │   ├── docs/
    │   │   ├── product/
    │   │   ├── architecture/
    │   │   └── decisions/
    │   ├── src/
    │   └── tests/
    └── Secondary: design-assets/
```

---

## 12. 官方依据与未公开边界

### 官方已明确

- Chat、Work、Codex 的主要职责和选择标准；
- Project 可组织并共享聊天、文件、指令和来源；
- Project memory 和 Project-only memory 的基本规则；
- Side Chat 是与主聊天记录分开的临时分叉；
- Work 与 Codex 共享 pricing、credits 和 usage limits，Standard Chat 分开；
- 归档是隐藏和保留，不是删除；
- 复杂任务应定义结果、约束和完成标准。

### 官方未完整公开

- “Continue in Work mode”在每个客户端版本中的底层迁移方式；
- “选中文字 → 更多详情”是否在所有版本中都等同于 Side Chat；
- 每次上下文检索具体选中了哪些聊天片段；
- 每项任务精确消耗多少 Token 或 credits 的统一固定算法。

遇到这些边界时采用三条保守原则：

1. 切换模式后先让 AI 复述上下文并由人确认；
2. 关键决定使用显式文档和 Project Sources；
3. 需要隔离时使用产品提供的明确控制，而不是依赖界面位置或推测。
