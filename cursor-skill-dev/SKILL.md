---
name: cursor-skill-dev
description: 用于创建、优化、审查与从老项目/存量项目中提炼 Cursor 技能。帮助 AI 从陌生代码库、已有 SKILL.md、接口文档或架构文档中抽取模块边界、主链路、数据流、切入点、AI 开发 SOP 与核心示例，并通过验证与迭代提升技能质量与触发准确性。适用于「新建 skill」「优化 skill」「审查 skill」「从老项目提炼技能」「根据代码库沉淀开发规范」「快速定位改动点」「梳理业务流转」「优化 description 触发」等场景。
---

# Cursor Skill 开发与提炼指南

该技能同时承担三类任务：

1. 从零创建新技能
2. 优化和审查已有技能
3. 从老项目、陌生项目、存量代码库或文档中提炼可复用技能

默认交付标准是**五要素完整版技能**。若用户明确要做轻量技能，可以裁剪，但必须说明省略了什么、用什么替代，以及这样做不会损失哪些关键信息。

---

## AI 必读

- 先判断任务类型：`新建`、`优化`、`提炼`、`审查`、`description 优化`
- 默认产出五要素完整版：设计理念、流转图+数据流、切入点、AI 开发者使用 SOP、核心示例
- 先理解真实任务，再写结构；不要只根据标题机械套模板
- 主文件放高频、可扫读内容；细节放 `references/*.md`
- 对技能做了实质改动后，至少补 2～3 条真实测试提示并执行验证闭环

---

## 设计理念

| 理念 | 说明 | 约束 |
|------|------|------|
| 任务真实优先 | 技能要服务真实开发任务，而不是产出一份形式正确但无用的说明书 | 写技能前先确认对象是新建、优化还是从老项目提炼；不允许跳过任务识别直接套模板 |
| 默认完整，允许裁剪 | 五要素能同时解决一致性、定位、执行和校准问题；轻量技能只在确有必要时裁剪 | 若裁剪，必须在技能中写明省略项、替代物和适用边界 |
| 精确切入优于泛泛覆盖 | 用户真正需要的是“改哪、怎么改、如何验证”，不是模糊总览 | 切入点禁止写“服务层”“处理逻辑”；SOP 禁止写“理解业务”“熟悉代码” |
| 渐进式披露 | description 负责触发，SKILL 负责主规则，references 负责按需细节 | 引用仅一层：`SKILL.md -> references/*.md`；禁止深层嵌套 |
| 解释优于堆砌 MUST | 让模型理解为什么这样做，比密集罗列强制规则更稳定 | 需要强约束时，说明违反后果；避免无理由堆叠全大写 MUST/NEVER |
| 验证闭环 | 技能不是写完即结束，必须通过测试提示、用户反馈和迭代证明其有效 | 对主流程、切入点或 description 的重大修改，必须补验证，不允许只做格式检查 |

---

## 默认交付标准：五要素

| 要素 | 解决的问题 | 最低要求 |
|------|-----------|----------|
| 设计理念 | 统一实现和维护风格 | 至少 3 条理念，每条含“说明 + 约束” |
| 流转图 + 数据流 | 理解边界、主链路和数据去向 | 至少 1 张主流程 Mermaid 图 + 1 张数据流 Mermaid 图；必要时补少量文字说明 |
| 切入点 | 快速定位改动位置 | 有“场景 -> 类/方法/表/文件”表 |
| AI 开发者使用 SOP | 标准化执行顺序 | 至少覆盖 2 个真实场景，步骤必须可执行 |
| 核心示例 | 校准正确结果长什么样 | 至少 1 个完整场景，含具体名称与验证方式 |

### 裁剪矩阵

| 技能类型 | 默认要求 | 可裁剪项 | 裁剪条件 |
|----------|---------|---------|----------|
| 流程/业务类 | 五要素全部 | 不建议裁剪 | 主链路复杂，任何省略都会影响定位 |
| 对接类 | 五要素全部 + 时序图 + 字段映射 | 不建议裁剪 | 涉及外部系统、回调或字段映射 |
| 规范约定类 | 五要素优先 | 流转图可简化为“规则生效链” | 规则本身无明显运行链路 |
| 架构说明类 | 五要素优先 | 核心示例可放 `references` | 主文件只保留摘要和引用 |
| 轻量工具类 | 视任务而定 | 可合并“流转图 + SOP” | 必须说明为何合并后仍可执行 |

---

## 主流程与数据流

```mermaid
flowchart LR
    A[用户请求/现有技能/老项目代码库/接口文档] --> B[识别任务类型]
    B --> C[收集证据与素材]
    C --> D[起草 SKILL.md 与 references]
    D --> E[补五要素或裁剪说明]
    E --> F[执行验证闭环]
    F --> G[根据反馈迭代]
    G --> H[优化 description 触发]
```

数据流：用户请求或代码/文档证据 -> 任务识别 -> 项目元素提取 -> 技能草稿 -> 五要素成稿 -> 结构验证/效果验证/触发验证 -> 迭代后的最终技能

涉及外部系统、回调或多参与者协作时，按 [references/diagrams_guidelines.md](references/diagrams_guidelines.md) 补时序图与详细数据流。

---

## 切入点

| 需求场景 | 切入位置（文件/章节） | 说明 |
|----------|---------------------|------|
| 从零创建技能 | [references/creation_workflow.md](references/creation_workflow.md) | 走“意图确认 -> 草稿 -> 验证 -> 迭代” |
| 从老项目提炼技能 | [references/legacy_project_extraction.md](references/legacy_project_extraction.md) | 先找模块边界、入口、主链路、变化点 |
| 优化/审查已有技能 | [references/checklist.md](references/checklist.md) | 先做结构检查，再做效果和触发验证 |
| 提取项目素材 | [references/project_elements.md](references/project_elements.md) | 六类素材来源：分层、扩展点、SOP、触发词等 |
| 设计图表与数据流 | [references/diagrams_guidelines.md](references/diagrams_guidelines.md) | 对接类和复杂流程类优先读取 |
| 设计验证方案 | [references/eval_playbook.md](references/eval_playbook.md) | 生成测试提示、评分标准和迭代建议 |
| 识别通用结构特征 | [references/skill_characteristics.md](references/skill_characteristics.md) | 补“AI 必读”“关键词路由”“核心红线” |
| 校准设计原则 | [references/design_principles.md](references/design_principles.md) | 统一五要素、裁剪策略和反模式 |

---

## AI 开发者使用 SOP

### 场景：从零创建技能
1. 确认技能要解决的任务、触发场景和预期输出
2. 判断技能类型，默认采用五要素完整版
3. 收集已有范例、文档、脚本、模板和命名约定
4. 先起草 frontmatter 和五要素骨架，再填充正文
5. 将细节、长示例、字段映射拆入 `references`
6. 设计 2～3 条真实测试提示，按 [references/eval_playbook.md](references/eval_playbook.md) 执行验证

### 场景：从老项目或陌生代码库提炼技能
1. 按 [references/legacy_project_extraction.md](references/legacy_project_extraction.md) 识别模块边界、入口类型和主链路
2. 提取“新增/修改/对接/排查”四类高频场景
3. 将证据映射为五要素：规则 -> 设计理念，链路 -> 流转图，入口 -> 切入点，操作顺序 -> SOP，典型改动 -> 核心示例
4. 对细节多、篇幅长的内容拆分到 `references`
5. 检查切入点是否精确到类/方法/表/文件，而不是抽象分层
6. 用真实需求提示验证该技能能否帮助 AI 快速定位改动点

### 场景：优化或审查已有技能
1. 读取目标 `SKILL.md` 和已引用的 `references`
2. 按 [references/checklist.md](references/checklist.md) 检查结构问题、缺失要素和术语冲突
3. 优先修切入点和 SOP，再修流转图、示例和 description
4. 从共性问题重写规则，不为单一案例过拟合
5. 删除长期无效、无人遵循或与正文冲突的描述
6. 对重大修改执行测试提示和触发验证，再决定是否继续迭代

### 场景：优化 description 触发
1. 先写清 WHAT + WHEN + 关键词，不把触发信息放到正文里
2. 补足用户常见近义表达，不要求用户必须说出技能名
3. 设计 6～10 条 `should-trigger` 和 `should-not-trigger` 提示
4. 检查负例是否是“近似场景”，而不是明显无关的废样本
5. 根据误触发和漏触发结果改写 description

---

## 核心示例

### 示例一：从老项目提炼“支付回调处理”技能

**场景**：接手一个没有现成文档的支付系统，需要沉淀出可指导后续开发的技能。

**实现步骤**：
1. 从 `PaymentNotifyController.notify()` 追到 `PaymentNotifyService.handle()`，确认 HTTP 回调入口和主业务处理入口
2. 沿主链路继续追到 `PaymentOrderService.markPaid()`、`payment_notify_log` 表和异常处理分支，整理成流转图与数据流
3. 将“新增支付渠道”“修改验签逻辑”“排查重复回调”分别写入切入点表
4. 把“先验签再更新状态，终态禁止回退”提炼为设计理念
5. 把“查入口 -> 查验签 -> 查状态更新 -> 查日志表”整理成 SOP

**验证方式**：
- 给出“新增微信支付回调字段映射”这类需求，技能能定位到回调入口、验签逻辑和日志表
- 给出“排查重复通知”这类需求，技能能优先定位幂等判断和 `payment_notify_log`

### 示例二：优化已有技能的 description 与结构

**场景**：已有技能能覆盖主流程，但经常漏触发，且切入点写得过于抽象。

**实现步骤**：
1. 读取原 `description`，补全 WHAT + WHEN + 近义触发词
2. 将“修改服务层逻辑”改写为 `OrderRuleService.apply()` + `order_rule` 表
3. 增补 2 条真实测试提示和 2 条近似负例，检查是否仍然漏触发或误触发
4. 若主文件过长，将大段背景、字段映射和次级示例拆到 `references`

**验证方式**：
- 正例提示能触发技能，负例提示不误触发
- 新的切入点表能直接回答“改哪”“先看哪”

---

## 关键词 -> 文档路由

| 关键词 | 文档 |
|--------|------|
| 设计理念、裁剪策略、反模式 | [references/design_principles.md](references/design_principles.md) |
| 新建技能、创建 SKILL、从零起草 | [references/creation_workflow.md](references/creation_workflow.md) |
| 老项目、存量系统、陌生代码库、逆向梳理 | [references/legacy_project_extraction.md](references/legacy_project_extraction.md) |
| 检查清单、质量审查、验证标准 | [references/checklist.md](references/checklist.md) |
| 测试提示、触发验证、迭代优化 | [references/eval_playbook.md](references/eval_playbook.md) |
| 项目元素、技能素材、模块边界、扩展点 | [references/project_elements.md](references/project_elements.md) |
| 图表、时序图、数据流、回调链 | [references/diagrams_guidelines.md](references/diagrams_guidelines.md) |
| 通用结构、AI 必读、核心红线 | [references/skill_characteristics.md](references/skill_characteristics.md) |

---

## 核心红线

- 默认交付五要素完整版；若裁剪，必须明确写出“省略项 + 替代物 + 适用边界”
- 切入点必须精确到类/方法/表/文件/章节，不允许只写“服务层”“处理逻辑”
- SOP 每一步都必须可执行，使用“动词 + 宾语”，不允许虚词步骤
- 核心示例必须是完整场景，含具体符号名或等效文件名，不能全是占位符
- 重大修改后必须做验证闭环：结构检查 + 真实任务测试 + description 触发检查
- `description` 要略偏积极，覆盖近义场景，解决技能漏触发问题
- SKILL 主文件保持可扫读；大块细节放 `references`；所有路径使用相对路径
- 不要把项目秘密、凭据、环境专属路径写进技能
