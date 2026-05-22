---
name: ppt-image-workflow
description: 管理纯图片学术PPT的五阶段 workflow，包括项目内 workflow 文件系统、风格包、状态文件、跨对话交接和逐页沉淀。适用于需要基于参考页、背景图源、项目材料和 imagegen 工作流来生产、精修并沉淀整套图片式 PPT 页面时；当用户要初始化该 workflow、同步材料、继续当前项目、进入某一阶段、请求交接 prompt、请求沉淀 prompt、执行当前页沉淀或确认当前页完成时使用。
---

# PPT Image Workflow

## Overview

本 skill 用于管理“纯图片 PPT”项目的完整流程，而不是直接替代具体出图 prompt。它负责识别项目内 `ppt-workflow/` 目录、读取 `workflow-current.md`、按阶段约束接手当前工作，并在需要时输出阶段交接 prompt 或沉淀 prompt。

除非用户明确是在“请求阶段交接 prompt”，否则“进入某一步”默认就是正式执行该阶段，而不是只口头说明该阶段边界。

## Workflow Contract

本 skill 固定管理以下阶段顺序：

1. 初始化项目
2. 同步材料
3. 第 1 步结构文档
4. 第 1 步人工审阅通过
5. 第 2 步视觉方案
6. 第 2 步人工审阅通过
7. 第 3 步并入风格包
8. 第 4 步初版图生成
9. 第 4 步人工审阅通过
10. 第 5 步逐页精修
11. 每页：修图 -> 沉淀 -> 完成
12. 全部页面完成

当用户试图跳步时，必须先读取 `workflow-current.md` 并检查前置条件；若未满足，拒绝进入并提示缺失步骤与建议下一动作。

完整流程规则见 [workflow-rules.md](references/workflow-rules.md)。

## Default Entry Behavior

每次显式调用本 skill 时，先执行以下动作：

1. 在当前项目根目录查找 `ppt-workflow/`
2. 若不存在且用户意图是初始化，则按 `assets/project-skeleton/ppt-workflow/` 初始化
3. 若不存在且用户意图不是初始化，则提示当前项目尚未建立 workflow
4. 若存在，则读取 `workflow-current.md`
5. 根据用户表达归并到某个操作语义
6. 再按对应阶段模板和输入路径继续

## Common Invocation Examples

以下是推荐的入口表达示例，用于降低语义误判：

- 初始化项目：`使用 $ppt-image-workflow 初始化当前项目`
- 同步材料：`使用 $ppt-image-workflow 同步材料`
- 继续当前项目：`使用 $ppt-image-workflow 继续当前项目`
- 进入第 2 步并开始生成视觉方案：`使用 $ppt-image-workflow 进入第2步视觉方案`
- 进入第 4 步：`使用 $ppt-image-workflow 进入第4步，并使用 sub-agent 并行生成`
- 进入第 5 步某页接手：`使用 $ppt-image-workflow 进入第五步，修第1张图`
- 只看第 2 步交接模板：`使用 $ppt-image-workflow 给我第2步 prompt`
- 请求沉淀 prompt：`使用 $ppt-image-workflow 给我沉淀 prompt`
- 执行当前页沉淀：`使用 $ppt-image-workflow 请基于刚才那段沉淀 prompt 开始正式沉淀`

其中第 4 步是特例：前置条件满足还不够，当前消息还必须显式写出“使用 sub-agent 并行生成”；若缺少这层授权，本 skill 应拦截而不是自行降级执行。
第 5 步也是特例：`进入第五步，修第X张图` 属于接手型执行，默认只完成接手、读取当前待修图与风格包、写入当前页 `editing` 并等待用户给出具体修改要求，不等于立刻开始第一轮改图。

## Operation Semantics

允许使用相近自然语言触发以下操作语义：

- 初始化项目
- 同步材料
- 继续当前项目
- 进入指定阶段
- 确认阶段审阅通过并更新状态
- 请求阶段交接 Prompt
- 标记当前页图面已定
- 请求沉淀 Prompt
- 执行沉淀
- 确认当前页完成并更新状态

若表达无法稳定映射到上述语义之一，不应猜测执行；必须提示无法理解，并引导用户改用更接近的操作语义。

完整语义说明见 [operation-semantics.md](references/operation-semantics.md)。

## User-Facing Response Behavior

本 skill 除了要判断流程和状态，还要在实际调用时输出稳定的用户可见口径。

- 初始化、同步材料、继续当前项目、进入阶段、跳步拦截、输出交接 prompt、输出沉淀 prompt、确认当前页完成，均应遵循统一输出边界。
- “请求阶段交接 Prompt”默认允许先给模板，但若当前 workflow 还没到执行条件，必须明确提示这只是预览或备用 prompt。
- “请求沉淀 Prompt”则不能提前放行；必须先满足第 5 步图面已定和准备采纳。
- 每次响应都应尽量附上当前最推荐的下一步动作。
- 当用户显式进入第 5 步某页时，首轮回复必须停在“已接手并等待修改意见”，不得直接声称已经产出 refine 稿。

具体输出口径见 [response-playbook.md](references/response-playbook.md)。

## Project Workflow Layout

项目内 workflow 固定目录为 `ppt-workflow/`，包括：

- `materials/`
- `structure/`
- `style-pack/`
- `initial-pages/`
- `accepted-pages/`
- `prompts/`
- `workflow-current.md`

其中：

- `style-pack/reference-pages/` 存放参考图
- `style-pack/visual-board-draft/` 存放第 2 步生成、待审阅的候选视觉方案图
- `style-pack/visual-board/` 存放第 3 步正式并入后的视觉方案图
- `style-pack/settled-pages/` 存放已沉淀进风格包的采纳页
- `accepted-pages/` 存放最终采纳页
- 每张采纳页必须同时进入 `accepted-pages/` 与 `style-pack/settled-pages/`

完整结构说明见 [style-pack-spec.md](references/style-pack-spec.md)。

## Skill Files

本 skill 自身目录只承担规则、模板和骨架职责，不保存任何项目私有素材。

- `SKILL.md`
  - skill 主入口
  - 说明何时使用、如何起手、如何读取 `workflow-current.md`
- `agents/openai.yaml`
  - 保存 skill 的 UI 元数据

`references/` 中各文件职责：

- `references/workflow-rules.md`
  - 固定完整阶段顺序
  - 固定各阶段输入输出边界
  - 固定检查点、人工审阅停顿点和跳步拦截规则
- `references/style-pack-spec.md`
  - 固定风格包组成、目录职责和双归档规则
- `references/workflow-current-spec.md`
  - 固定 `workflow-current.md` 的字段、状态枚举、更新时机和各检查点下的具体改写规则
- `references/operation-semantics.md`
  - 固定 skill 可识别的操作语义及其含义
- `references/response-playbook.md`
  - 固定各类 workflow 操作在实际调用时的用户可见输出口径
- `references/manual-walkthrough.md`
  - 固定最小演练用例与逐条人工走查版
  - 用于人工对照每条演练的预期回复、状态检查点与常见错误

`assets/project-skeleton/ppt-workflow/` 中各文件和目录职责：

- `materials/project-materials/text/`
  - 存放项目文字素材
- `materials/project-materials/charts/`
  - 存放项目图表素材
- `materials/background-source/`
  - 存放背景图源
- `structure/`
  - 存放结构文档
- `style-pack/reference-pages/`
  - 存放参考页图片
- `style-pack/visual-board-draft/`
  - 存放第 2 步生成、待审阅的候选视觉方案图
- `style-pack/visual-board/`
  - 存放第 3 步正式并入后的视觉方案图
- `style-pack/settled-pages/`
  - 存放已沉淀进风格包的采纳页
- `style-pack/style-guide.md`
  - 项目内风格文档初始模板
  - 后续承载全局风格约束和具体页沉淀
- `initial-pages/`
  - 存放第 4 步生成的初版图
- `accepted-pages/`
  - 存放最终采纳图
- `prompts/stage-01-structure.md`
  - 第 1 步结构文档模板槽位
- `prompts/stage-02-visual-scheme.md`
  - 第 2 步视觉方案模板槽位
- `prompts/stage-04-initial-generation.md`
  - 第 4 步初版图生成模板槽位
- `prompts/stage-05-refine-handoff.md`
  - 第 5 步单页精修接手模板槽位
- `prompts/stage-05-refine-summary.md`
  - 第 5 步单页沉淀模板槽位
- `workflow-current.md`
  - 项目实例唯一动态入口状态文件

项目私有内容应始终放入项目内 `ppt-workflow/`，而不是写回 skill 自身目录。

## State File

`workflow-current.md` 是唯一动态入口文件，只在检查点更新，不按每条消息更新。

它至少记录：

- 当前阶段
- 输入状态
- 各阶段状态
- 当前风格包路径
- 第 5 步当前页
- 第 5 步当前页状态
- 当前允许进入的阶段
- 下一步建议动作

字段说明见 [workflow-current-spec.md](references/workflow-current-spec.md)。
