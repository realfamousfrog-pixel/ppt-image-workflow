# stage-04-initial-generation

适用阶段：第 4 步初版图生成

## 使用目的

基于已完成的完整风格包、结构文档和项目材料，生成整套 PPT 的初版页面图片。

该阶段只负责产出整套页面的初版图，供后续第 5 步逐页精修使用；不负责单页精修、不负责页级沉淀、不负责把初版图纳入风格包。

## 进入前检查

进入本阶段前，先确认：

- `workflow-current.md` 允许进入第 4 步
- 第 3 步风格包并入状态为 `completed`
- 第 1 步结构文档状态为 `approved`
- 第 2 步视觉方案状态为 `approved`
- `structure/structure.md` 已存在
- `style-pack/style-guide.md` 已存在
- `style-pack/reference-pages/` 下至少有一张有效参考图
- `style-pack/visual-board/` 下至少有一张有效视觉方案图
- `materials/project-materials/text/` 下至少有一份有效文字材料

若结构文档中存在需要项目图表或真实图片的页面，还应确认：

- `materials/project-materials/charts/` 中已有对应材料

若不满足：

- 不继续生成初版图
- 明确指出缺失的输入或未完成的前置步骤
- 给出下一步建议

## 读取输入

必须读取：

- `structure/structure.md`
- `style-pack/style-guide.md`
- `style-pack/reference-pages/`
- `style-pack/visual-board/`
- `materials/project-materials/text/`

按需读取：

- `materials/project-materials/charts/`
- `materials/background-source/`

读取原则：

- `structure/structure.md` 决定每一页的任务、证据需求、文字预算、版式骨架和背景策略
- `style-guide.md` 决定全局风格约束与禁止项
- `reference-pages/` 决定标题系统与标题气质来源
- `visual-board/` 决定页型风格锚点
- `charts/` 和真实项目素材只在结构文档明确要求的页面中使用，且必须保持前景主体地位
- `background-source/` 只用于真实背景边界约束，不得被用来虚构额外内容

## 输出目标

输出到：

- `initial-pages/`

输出内容是整套页面的初版图片，命名按页顺序排列。

建议命名方式：

- `page-01.png`
- `page-02.png`
- `page-03.png`

本阶段只保留当前认可的初版图，不保留中间重试版本，不按 agent 分文件夹。

## 生成要求

### 1. 生成目标

- 所有页面都必须使用 [$imagegen](C:\Users\86175\.codex\skills\.system\imagegen\SKILL.md)
- 产出的是整套 PPT 的初版图片，不是低保真草图
- 这些图片应尽量可用，但仍默认允许在第 5 步逐页精修
- 不允许使用本地脚本、手工拼图、其他出图路径或替代工具绕开 `$imagegen`

### 2. 风格约束

- 必须继承 `style-guide.md` 中的全局风格约束
- 标题系统必须直接参考 `reference-pages/`
- 页型风格必须直接参考 `visual-board/`
- 不得因分批生成而让不同页面出现明显的标题系统漂移、背景逻辑漂移或装饰语言漂移
- 封面标题、章节标题、目录标题与目录项文案必须保持简洁、正式、可扫读，不允许口语化、解释式或聊天式表达
- 主标题与副标题必须保持稳定比例，不允许主标题异常放大、也不允许副标题被压缩成接近装饰字
- 章节页编号只能作为辅助层级，不得明显压过章节标题；数字与文字尺寸差距必须受控

### 3. 内容约束

- 必须遵守 `structure/structure.md` 中每页的：
  - 页面任务
  - 页面标题草案
  - 一句话核心结论
  - 必须出现的证据/素材
  - 页面文字预算
  - 推荐版式骨架
  - 背景策略
  - 禁用项
- 不得擅自增删整页逻辑
- 不得把项目图表误用为背景

### 4. 背景约束

- 背景读取路径固定为 `materials/background-source/`
- 只能使用该目录中的项目真实背景图源
- 不允许虚构、补画、延展或脑补背景缺失区域
- 背景在页面中只允许以线稿化、线框化、轮廓化的低存在感方式出现，不允许直接摆放大面积原始照片式背景
- 若背景与内容冲突，优先削弱背景、留白、调整裁切或进一步线稿化减弱，不通过补画解决

### 5. 文字约束

- 所有文字必须尽可能清晰、可读、可辨识
- 不得为了背景氛围牺牲标题、正文和图表说明的清晰度
- 不得出现讲稿式话语
- 标题和目录文字应优先短语化、结论化，不写口语句、说明句或冗长问题句

### 6. 装饰约束

- 非必要不添加装饰元素
- 若确有表达需要，只允许极少量使用
- 不允许图标堆积、装饰噪音、模板化 AI 风装饰语言
- 不允许用过大的章节编号、装饰线或背景原图制造伪层级感

## 执行方式

本阶段默认要求使用 sub-agent 并行生成。

若当前消息未明确授权子代理并行，则不应开始本阶段；必须先拦截，并明确提示用户补一句授权，例如：`进入第4步，并使用 sub-agent 并行生成`。

采用 sub-agent 并行时：

- 父对话负责分工、交接、收口
- 子代理只负责按指定批次使用 [$imagegen](C:\Users\86175\.codex\skills\.system\imagegen\SKILL.md) 产出初版图

### 1. 父对话职责

- 父对话负责持有本阶段唯一有效输入包
- 父对话负责决定页型分组与锚点页优先级
- 父对话负责收集所有初版图
- 父对话负责统一人工审阅结果
- 父对话负责把统一的约束和输入路径传给每个子代理
- 父对话负责决定哪些页面先做锚点校准，哪些页面后续批量展开

### 2. 推荐并行顺序

- 先锚点页：
  - 封面页
  - 目录页
  - 章节页
  - 重点页
  - 结束页
- 再按页型分组生成其余内容页

推荐分组原则：

- 先独立处理锚点页，确保标题系统和背景逻辑统一
- 再按页型分组，而不是按页码平均切分
- 同一批子代理尽量处理同类页面，例如：
  - 图表分析页一组
  - 方法页一组
  - 普通内容页一组
- 不让一个子代理在同一批次里混做过多异质页型，避免风格逻辑混乱

### 3. 子代理边界

以下边界仅在采用 sub-agent 并行时适用：

子代理只负责：

- 接收指定页或指定页型分组
- 使用统一输入包调用 [$imagegen](C:\Users\86175\.codex\skills\.system\imagegen\SKILL.md)
- 返回该批次最终保留的初版图

子代理不得：

- 修改 `style-guide.md`
- 修改 `workflow-current.md`
- 把图片写入 `style-pack/`
- 进行页级沉淀

### 4. 父代理给子代理的统一输入包

以下输入包要求仅在采用 sub-agent 并行时适用：

每个子代理都必须收到同一套基础输入包：

- `structure/structure.md`
- `style-pack/style-guide.md`
- `style-pack/reference-pages/`
- `style-pack/visual-board/`
- `materials/project-materials/text/`
- 必要时的 `materials/project-materials/charts/`
- 必要时的 `materials/background-source/`

此外，父代理还必须明确传达：

- 当前子代理负责的页码或页型范围
- 本批次页面的输出命名要求
- 子代理不得修改状态与风格包

### 5. 父代理给子代理的交接模板

以下交接模板仅在采用 sub-agent 并行时适用：

父代理给子代理的交接 prompt 应至少包含以下内容：

```text
你负责本次 PPT 初版图生成中的以下页面：

- [页码/页型范围]

请严格使用 $imagegen 完成这些页面的初版图片生成。

必须读取：
- structure/structure.md
- style-pack/style-guide.md
- style-pack/reference-pages/
- style-pack/visual-board/
- materials/project-materials/text/

按需读取：
- materials/project-materials/charts/
- materials/background-source/

执行要求：
- 只生成分配给你的页面
- 严格遵守结构文档中的页面任务、证据需求、文字预算、版式骨架和禁用项
- 严格遵守 style-guide 中的标题系统、背景规则、图表前景规则和装饰限制
- 标题必须直接参考 reference-pages
- 页型风格必须直接参考 visual-board
- 背景只能使用 `materials/background-source/` 中的真实背景图源，不得虚构、补画、延展
- 项目图表只能作为前景主体，不得背景化
- 非必要不添加装饰元素；必要时也只能极少量使用

输出要求：
- 仅返回本批次最终保留的初版图
- 不保留中间重试版本
- 不修改 style-guide.md
- 不修改 workflow-current.md
- 不写入 style-pack/
- 不进行页级沉淀
```

## 人工审阅点

本阶段完成后，必须停下，等待人工审阅。

审阅重点至少包括：

- 标题系统是否在整套页面中保持一致
- 背景是否未虚构、未补画、未喧宾夺主
- 项目图表是否保持前景主体地位
- 是否存在明显页面失衡、空洞、堆字或 AI 化装饰问题
- 各页是否已基本符合结构文档中的页面任务和证据要求

## 不应做的事情

- 不把初版图写入 `style-pack/settled-pages/`
- 不把初版图写入 `accepted-pages/`
- 不生成页级沉淀
- 不跳过人工审阅直接进入第 5 步
- 不保留中间重试版本
- 不按 agent 建独立输出目录
- 不绕过 [$imagegen](C:\Users\86175\.codex\skills\.system\imagegen\SKILL.md)
- 不在未获得明确并行授权时自行开始第 4 步

## 完成后的处理

- 整套初版图生成完成后，当前阶段应进入“第 4 步待审阅”
- 必须停下，等待人工审阅
- 审阅通过后，下一步才是第 5 步：逐页单开新对话精修

## 交付口径

输出时应明确说明：

- 已生成整套初版图
- 当前输出只进入 `initial-pages/`
- 初版图尚未纳入风格包
- 下一步建议是“人工审阅初版图；若通过，再进入第 5 步逐页精修”
