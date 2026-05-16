# stage-05-refine-handoff

适用阶段：第 5 步单页精修接手

## 使用目的

基于当前页待修图和当前最新版风格包，在一个新对话中接手这一页的精修工作。

该阶段只负责：

- 接手当前页
- 对齐当前最新版风格包
- 等待用户给出本页的具体修改要求
- 在收到具体修改要求后继续精修当前页

该阶段不负责：

- 自行开始沉淀
- 自行标记当前页完成
- 在没有明确 workflow 状态操作语义时自行推进结页类状态

## 进入前检查

进入本阶段前，先确认：

- `workflow-current.md` 允许进入第 5 步
- 第 4 步初版图生成状态为 `completed`
- `style-pack/style-guide.md` 已存在
- `style-pack/reference-pages/` 下至少有一张有效参考图
- `style-pack/visual-board/` 下至少有一张有效视觉方案图
- 当前待修页图片已经明确

当前待修页图片可以来自：

- `initial-pages/`
- 用户当前明确指定的待修版本
- 已采纳页的返修版本

若 `style-pack/settled-pages/` 还为空：

- 仍允许进入本阶段
- 但当前页必须更强地参考 `reference-pages/`、`visual-board/` 和 `style-guide.md`

若不满足：

- 不进入当前页精修
- 明确指出缺失的前置步骤或缺失的输入
- 给出下一步建议

若当前页在 `workflow-current.md` 中已经是 `completed`：

- 默认不自动重开
- 只有用户明确表示要重修该页时，才继续接手

## 读取输入

必须读取：

- 当前页待修图
- `style-pack/style-guide.md`
- `style-pack/reference-pages/`
- `style-pack/visual-board/`

按需读取：

- `style-pack/settled-pages/`

默认不读取：

- `structure/structure.md`
- `materials/project-materials/text/`
- `materials/project-materials/charts/`
- `materials/background-source/`

除非用户在本次对话中额外要求或额外提供，否则第 5 步单页精修默认只依赖：

- 当前页待修图
- 当前最新版风格包
- 当前阶段接手 prompt

## 接手后的默认动作

接手当前页后，默认动作不是立刻改图，而是：

1. 基于当前页待修图和最新版风格包完成接手
2. 用简短文字确认已经理解当前页所处的风格体系
3. 明确告知“等待用户给出本页的具体修改要求”

接手后默认不应：

- 自行提出一整套新设计方向
- 自行开始出图
- 自行开始沉淀

## 后续精修要求

当用户给出本页的具体修改要求后：

- 所有当前页图片修改必须继续使用 [$imagegen](C:\Users\86175\.codex\skills\.system\imagegen\SKILL.md)
- 只修改当前页，不扩散修改其他页面
- 优先继承当前最新版风格包，而不是回退到通用模板化标题或普通标题

必须持续遵守：

- 标题系统直接参考 `reference-pages/`
- 页型气质直接参考 `visual-board/`
- 若已有 `settled-pages/`，后续页面应优先参考已沉淀页的真实落地效果
- 标题、目录和章节文案必须保持简洁、正式、可扫读；若当前页存在口语化、解释式或冗长标题，应优先收紧文案而不是只调样式
- 主标题与副标题必须维持协调比例，不允许主标题过大挤压版面，也不允许副标题弱到近似装饰字
- 若当前页是章节页，章节编号只能作为辅助层级信号，不得明显压过章节标题；数字与文字尺寸差距必须主动校正
- 装饰元素非必要不添加；必要时也只能极少量使用
- 项目图表不得背景化
- 不得出现“讲解时注意……”等讲稿式话语
- 文字清晰度与信息主体优先于背景氛围
- 背景若出现在当前页，只允许以线稿化、线框化、轮廓化的低存在感方式出现，不允许直接摆放原始背景照片

## 状态回写边界

这一页若在新对话中接手，必须明确区分两件事：

- “接手成功、继续改图”不等于自动推进 workflow 状态
- 只有当用户在当前对话中明确发出第 5 步状态操作语义时，才允许按检查点回写 `workflow-current.md`

当前页对话内允许触发的状态语义至少包括：

- `这页图面定了`：将当前页写入 `ready_for_settlement`
- `请基于刚才那段沉淀 prompt 开始正式沉淀`：将当前页写入 `settlement_pending_confirmation`
- `这页沉淀完成，更新状态并进入下一页`：在前置满足后将当前页写入 `completed`

除这些显式语义外：

- 不因普通改图反馈自动改写状态
- 不因单纯接手或审阅往返自动改写状态

## 新对话接手 Prompt 模板

当用户明确要求“给我第 5 步接手 prompt”时，应输出可复制的交接 prompt。推荐模板如下：

```text
你现在接手的是这套纯图片学术 PPT workflow 的第 5 步：单页精修。

请先读取以下输入：
- 当前待修页图片
- 当前最新版 style-pack/
- 本条接手 prompt

其中当前最新版 style-pack/ 至少包括：
- style-pack/reference-pages/
- style-pack/visual-board/
- style-pack/settled-pages/（如果当前已有）
- style-pack/style-guide.md

接手要求：
- 这一步先完成接手，不要立刻开始改图
- 不默认读取 structure/structure.md
- 不默认读取 materials/project-materials/
- 不默认读取 materials/background-source/
- 先基于当前页待修图和最新版风格包理解这一页当前所处的风格体系
- 然后仅用简短文字确认你已完成接手，并等待我给出本页的具体修改要求

后续修改要求：
- 当我给出具体修改意见后，继续使用 $imagegen 精修当前页
- 标题系统必须继续参考 reference-pages/
- 页型风格必须继续参考 visual-board/
- 若 settled-pages/ 中已有已沉淀页，后续处理应优先参考这些已沉淀页
- 非必要不添加装饰元素；必要时也只能极少量使用
- 不得把项目图表背景化
- 不得出现讲稿式话语
- 不得自行开始沉淀
- 不得自行标记当前页完成
- 不得在没有明确 workflow 状态语义时自行推进结页状态
- 只有当我明确说出第 5 步状态操作语义时，才允许按 skill 规则更新 `workflow-current.md`

只有当我明确说“图面已定”后，当前页才进入沉淀准备阶段。
只有当我随后明确说“给我沉淀 prompt”后，才输出沉淀 prompt。
```

## 人工审阅点

本阶段在单页精修过程中，必须反复停下等待用户确认。

至少包括两个停顿点：

- 每次改图完成后，等待用户审阅是否继续修改
- 当前页图面已定后，等待用户明确要求“给我沉淀 prompt”

## 不应做的事情

- 不自行沉淀当前页
- 不自行把页面标记为完成
- 不自行更新 `style-guide.md`
- 不因单纯接手或普通改图反馈自行更新 `workflow-current.md`
- 不自行把图片写入 `accepted-pages/`
- 不自行把图片写入 `style-pack/settled-pages/`
- 不跳过用户修改意见直接开始改图
- 不绕过 [$imagegen](C:\Users\86175\.codex\skills\.system\imagegen\SKILL.md)

## 完成后的处理

当前页图面确认稳定后：

- 当前页状态才可进入 `ready_for_settlement`
- 下一步不是直接完成，而是“请求沉淀 prompt”
- 沉淀完成并被用户认可后，才允许执行“确认当前页完成并更新状态”

## 交付口径

接手阶段输出时应明确说明：

- 已完成当前页接手
- 已读取当前页待修图与当前最新版风格包
- 当前先等待用户给出本页的具体修改要求
- 当前还没有进入沉淀，也没有进入完成状态
