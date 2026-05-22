# ppt-image-workflow

脚本很容易把风格、内容和流程边界写死；`ppt-image-workflow` 则通过在各阶段自行执行 prompt 来推进纯图片学术 PPT workflow，并用目录、状态文件和阶段门禁把整套流程管住。

开始使用前，先明确这类 workflow 的优势和代价。

优点：

- 产出流程化：把初始化、放材料、结构文档、视觉方案、初版图、逐页精修和沉淀收进同一套固定流程里，不容易在中途失控。
- 风格可随项目具体调整：视觉方案和风格包会结合你上传的参考页、背景图源和建筑语汇推进，而不是把 PPT 风格预先写死在脚本里。
- 避免单一长对话累积过深：通过 `workflow-current.md`、阶段门禁和页级接手，把长任务拆成可续接的阶段，降低上下文持续膨胀的问题。

代价与限制：

- 文字清晰度不是它的强项：最终产物是整图页面，和可编辑文字排版相比，文字可读性与放大后的清晰度更容易受限。
- 制作时间更长：它不是一次性脚本跑完，而是依赖多阶段生成、人工审阅停顿和逐页沉淀，整体周期会更长。
- 调整成本更高：最终产出是整图而不是可编辑组件，后期若要改单页结构、局部文字或细节元素，往往要回到图面层重新处理。

![ppt-image-workflow 流程总览](assets/readme/workflow-overview.png)

这张图是 skill 的流程总览图，不是完整操作手册。详细阶段规则、状态字段和操作语义以 [SKILL.md](SKILL.md) 与 [references/](references/) 下文档为准。

- `workflow-current.md` 驱动：用唯一动态入口记录当前阶段、当前页、允许进入的阶段和下一步建议。
- `人工审阅停顿`：在结构文档、视觉方案、初版图和页级沉淀等关键节点强制停下，避免无审阅跳步。
- `跨对话接手`：通过状态文件和阶段语义约束，让新对话能在不丢上下文的情况下继续当前项目。
- `风格包持续更新`：风格包不是一次性定稿；第 2 步生成候选视觉方案，第 3 步正式并入，第 5 步再把采纳页和页级结论持续沉淀回风格包。

## 完整使用流程

下面这条流程按真实项目中的使用顺序来写。每一步都对应“用户要做什么、skill 会做什么、该阶段完成后要不要停”。

### 0. 安装 skill

用户要做什么：

1. 将本目录放入本机 Codex skills 目录，例如 `C:\Users\<你的用户名>\.codex\skills\ppt-image-workflow`。
2. 在要制作 PPT 的项目目录里调用本 skill。

skill 会做什么：

- 识别当前项目里是否已有 `ppt-workflow/`。
- 根据你的表达判断是初始化、同步材料、继续当前项目，还是进入某个阶段。

该阶段完成后要不要停：

- 不涉及创作停顿，可以直接进入初始化。

### 1. 初始化项目

用户要做什么：

1. 在目标项目目录中调用：`使用 $ppt-image-workflow 初始化当前项目`。

skill 会做什么：

- 将 `assets/project-skeleton/ppt-workflow/` 复制进当前项目。
- 建立固定 workflow 目录、模板槽位和 `workflow-current.md`。
- 将 skeleton 中 `style-pack/reference-pages/` 下预置的所有参考图一并复制进新项目。

初始化后你会得到这些核心目录：

- `materials/`：放项目输入材料
- `structure/`：放结构文档
- `style-pack/`：放参考页、视觉方案、沉淀页和风格文档
- `initial-pages/`：放第 4 步初版图
- `accepted-pages/`：放最终采纳页
- `prompts/`：放各阶段 prompt 模板槽位
- `workflow-current.md`：项目实例唯一动态入口状态文件

该阶段完成后要不要停：

- 不需要人工审阅，但应先补齐材料，再进入下一步。

### 2. 放置材料并同步

用户要做什么：

1. 检查 `ppt-workflow/style-pack/reference-pages/` 中初始化时一并复制进来的默认参考图；若项目需要其他参考页，可替换或追加。
2. 将项目文字素材放入 `ppt-workflow/materials/project-materials/text/`。
3. 将项目图表素材放入 `ppt-workflow/materials/project-materials/charts/`。
4. 将背景图源放入 `ppt-workflow/materials/background-source/`。
5. 若材料补充、替换或更新过，再调用：`使用 $ppt-image-workflow 同步材料`。

skill 会做什么：

- 扫描这些固定目录，判断关键输入是否已存在。
- 更新 `workflow-current.md` 的输入状态和下一步建议。
- 判断当前是否具备进入第 1 步结构文档的基础条件。

建议你在这一步主动做的整理：

- 先把文字素材按章节或主题拆开，而不是把所有内容混成一整段长文。
- 把图表和背景图源整理成“可直接引用”的状态，避免后续阶段再临时翻找。
- 参考图至少放 1 张可作为视觉锚点的页面。

该阶段完成后要不要停：

- 不需要创作审阅；若关键材料仍缺失，应继续补齐后再次同步。

### 3. 第 1 步结构文档

用户要做什么：

1. 在项目文字素材已放好后调用：`使用 $ppt-image-workflow 进入第1步结构文档`。
2. 审阅生成结果，确认结构顺序、章节划分和内容取舍是否合理。
3. 若通过，再明确确认第 1 步人工审阅通过。

skill 会做什么：

- 读取 `materials/project-materials/text/`，必要时参考 `charts/`。
- 生成结构文档并写入 `ppt-workflow/structure/structure.md`。
- 将第 1 步状态写为待审阅，并给出下一步建议。

该阶段完成后要不要停：

- 要停。结构文档生成后必须先人工审阅，未通过不能进入第 2 步。

### 4. 第 2 步视觉方案

用户要做什么：

1. 确认第 1 步已经通过审阅。
2. 调用：`使用 $ppt-image-workflow 进入第2步视觉方案`。
3. 审阅生成出的候选视觉方案，重点看封面页、目录页、章节页、重点页和结束页是否建立了统一视觉方向。
4. 若通过，再明确确认第 2 步人工审阅通过。

skill 会做什么：

- 读取 `style-pack/reference-pages/`、`materials/background-source/`、`structure/structure.md`、`style-pack/style-guide.md`。
- 生成一张拼图式候选视觉方案图。
- 将结果落到 `ppt-workflow/style-pack/visual-board-draft/`。

这里要注意：

- 这一步产出的是候选视觉方案，不是正式风格包。
- 只要你使用的是“进入第2步视觉方案”“开始做视觉方案”“生成视觉方案”这类执行型表达，默认就是正式执行本步并出图，而不是只口头进入阶段。

该阶段完成后要不要停：

- 要停。视觉方案生成后必须人工审阅，未通过不能并入风格包，更不能进入第 4 步。

### 5. 第 3 步并入风格包

用户要做什么：

1. 在第 2 步视觉方案已通过人工审阅后，调用第 3 步并入风格包。

skill 会做什么：

- 把 `style-pack/visual-board-draft/` 中已通过的候选视觉方案转为正式视觉锚点。
- 将正式方案并入 `ppt-workflow/style-pack/visual-board/`。
- 更新 `workflow-current.md`，使第 4 步合法可进入。

这一步的意义：

- 它不是再生成一轮新图。
- 它的职责是把候选视觉方案正式纳入风格包，使后续初版图和页级精修有稳定的正式视觉锚点。

该阶段完成后要不要停：

- 本步本身不新增独立审阅点，但必须建立在第 2 步已通过的前提上。

### 6. 第 4 步初版图生成

用户要做什么：

1. 在第 3 步完成后，显式调用：`使用 $ppt-image-workflow 进入第4步，并使用 sub-agent 并行生成`。
2. 等待整套初版图生成完成。
3. 对整套初版图做一次人工审阅。
4. 若通过，再明确确认第 4 步人工审阅通过。

skill 会做什么：

- 读取完整 `style-pack/`、`structure/structure.md` 和 `materials/`。
- 使用 [$imagegen](C:\Users\86175\.codex\skills\.system\imagegen\SKILL.md) 生成整套初版图。
- 将结果落到 `ppt-workflow/initial-pages/`。

这里要注意：

- 第 4 步默认要求 `sub-agent` 并行。
- 即使前置条件都满足，只要你的消息里没有显式写出“使用 sub-agent 并行生成”，本 skill 也应拦截，而不是自动降级成顺序执行。

该阶段完成后要不要停：

- 要停。整套初版图生成后必须人工审阅，未通过不能进入第 5 步。

### 7. 第 5 步逐页精修

用户要做什么：

1. 在第 4 步通过后，从第一页开始进入第 5 步。
2. 按页处理，不要整套页面混在一个连续动作里无状态推进。
3. 对每一页都按下面顺序操作：
   - 先修图
   - 你明确确认“这页图面已定”
   - 请求当前页沉淀 prompt
   - 在当前页对话中正式执行沉淀
   - 你确认沉淀结果可接受
   - 再确认当前页完成并更新状态

skill 会做什么：

- 读取当前页初版图、当前最新版风格包和对应阶段接手 prompt。
- 推动当前页从 `editing` 到 `ready_for_settlement`，再到 `settlement_pending_confirmation`，最后到 `completed`。
- 在页面完成时执行双归档并沉淀回风格包。

第 5 步的落盘结果必须同时满足：

- 页面进入 `ppt-workflow/accepted-pages/`
- 同图进入 `ppt-workflow/style-pack/settled-pages/`
- 对应页级结论写入 `ppt-workflow/style-pack/style-guide.md`

该阶段完成后要不要停：

- 要停，而且要多次停。
- 每页图面定稿后要停一次。
- 每页沉淀结果生成后还要再停一次。

### 8. 全部页面完成

用户要做什么：

1. 确认所有页面都已经走完“修图 -> 沉淀 -> 完成”的闭环。
2. 检查是否所有采纳页都完成双归档和风格沉淀。

skill 会做什么：

- 将第 5 步整体状态收口为 `completed`。
- 将 workflow 收口到“全部页面完成”。

这一步的完成标准不是“图看起来差不多了”，而是三侧都完成收口：

- `accepted-pages/`
- `style-pack/settled-pages/`
- `style-pack/style-guide.md`

## 仓库结构

```text
.
├─ README.md
├─ SKILL.md
├─ agents/
├─ assets/
│  ├─ project-skeleton/
│  └─ readme/
└─ references/
```

其中 `assets/project-skeleton/ppt-workflow/` 是初始化项目时复制进目标项目的 workflow 骨架，不是 skill 自己运行时写回的工作目录。

## 仓库内各文件职责

- [SKILL.md](SKILL.md)：skill 主入口，定义何时触发、如何起手、默认先检查什么、如何读取 `workflow-current.md`。
- `agents/openai.yaml`：skill 的 UI 元数据。
- [references/workflow-rules.md](references/workflow-rules.md)：固定五阶段顺序、门禁、人工审阅停顿、跳步拦截和各检查点后的下一步建议。
- [references/workflow-current-spec.md](references/workflow-current-spec.md)：定义 `workflow-current.md` 的字段、状态枚举、更新时机和各检查点下的具体改写规则。
- [references/operation-semantics.md](references/operation-semantics.md)：定义 skill 可识别的用户操作语义。
- [references/style-pack-spec.md](references/style-pack-spec.md)：定义风格包组成、正式化规则、双归档和沉淀位置。
- [references/response-playbook.md](references/response-playbook.md)：约束各类 workflow 操作在实际调用时的用户可见输出口径。
- [references/manual-walkthrough.md](references/manual-walkthrough.md)：提供人工对照演练与走查用例，便于验证 skill 是否按预期运行。

## 常用调用示例

- 初始化项目：`使用 $ppt-image-workflow 初始化当前项目`
- 同步材料：`使用 $ppt-image-workflow 同步材料`
- 继续当前项目：`使用 $ppt-image-workflow 继续当前项目`
- 进入第 2 步并开始生成视觉方案：`使用 $ppt-image-workflow 进入第2步视觉方案`
- 进入第 4 步并行生成：`使用 $ppt-image-workflow 进入第4步，并使用 sub-agent 并行生成`
- 请求阶段交接模板：`使用 $ppt-image-workflow 给我第2步 prompt`
- 请求沉淀模板：`使用 $ppt-image-workflow 给我沉淀 prompt`
- 执行当前页沉淀：`使用 $ppt-image-workflow 请基于刚才那段沉淀 prompt 开始正式沉淀`

## 说明与边界

- 这是一个 workflow 管理 skill，不是把风格和内容写死在脚本里的固定程序。
- 项目私有素材、参考页、背景图源和页面产物应始终放在目标项目自己的 `ppt-workflow/` 目录内，而不是写回本 skill 仓库。
- 若用户只想预览某一步的交接模板，应显式请求对应 stage prompt；否则“进入某一步”默认就是正式执行该阶段。
- 第 4 步满足前置条件还不够，当前消息还必须显式写出“使用 sub-agent 并行生成”；缺少这层授权时应被拦截而不是自动降级顺序执行。
