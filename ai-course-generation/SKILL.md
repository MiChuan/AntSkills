---
name: ai-course-generation
description: 把主题或学习资料生成一节可交互的 AI 课程（互动课堂）。用户要做课、生成课程/课件/微课、把 PDF/笔记变成课程、设计多场景教学大纲，或用 OpenMAIC 生成多智能体互动课堂时使用。触发词：AI 生成课程、做课、互动课堂、OpenMAIC、生成课件、教学设计、课程大纲、测验、互动实验、PBL。
---

# AI 课程生成（OpenMAIC）

## 概述

OpenMAIC（Open Multi-Agent Interactive Classroom）是把主题或资料变成互动课堂的开源平台：一次生成一门由多个场景（页面）组成的课程，包含**幻灯片、测验、交互式模拟、项目制学习（PBL）**，配有 AI 教师与 AI 同学、语音讲解、聚光灯/激光笔/讨论等播放动作。生成流水线固定为：

> 资料解析 → 联网调研 → 大纲 → 角色（教师 + 同学）→ 逐场景「内容 → 动作编排 → 旁白配音」，并按大纲生成图片/视频。

本技能有两条用法：

1. **用 OpenMAIC 生成**（有部署或愿意本地安装）：按「标准流程」提交生成、确认大纲、验收并导出。
2. **没有 OpenMAIC 环境**：按「课程设计法则」直接手写课程大纲、页面脚本与口播稿，规则与 OpenMAIC 生成器一致。

本技能提炼自 [THU-MAIC/OpenMAIC](https://github.com/THU-MAIC/OpenMAIC)（MIT）的 `skills/` 与 `packages/@openmaic/generation` 提示词；字段级细节在 `references/` 中。

## 选择生成方式

| 方式 | 何时用 | 入口 |
|------|--------|------|
| 在线体验 | 快速出一门课，不想装环境 | `https://open.maic.chat`，访问码以 `Authorization: Bearer sk-...` 携带；每天 10 次生成 |
| 本地 CLI（推荐自托管） | 本机有仓库或可克隆 | 仓库内 `pnpm openmaic <命令>`（源码运行，不发 npm） |
| HTTP API | 已有部署，要集成进自己的系统 | `POST {url}/api/generate-classroom`，只接受 `requirement` 与 `materialIds` |
| 工作台对话 | 要边聊边改、多轮打磨课程 | `openmaic sessions new "<需求>" --follow`（需 `OPENMAIC_AGENT_RUNTIME_ENABLED=true`） |

## 标准流程（本地 CLI）

1. **准备环境**：Node.js ≥ 24、pnpm ≥ 10。`pnpm install`（macOS / Linux glibc / Windows x64 会自动装好本地 PostgreSQL，无需预装数据库）。
2. **配置模型**：`cp openmaic.example.yml openmaic.yml`，密钥写进 `.env.local`（如 `OPENAI_API_KEY=...`），`openmaic.yml` 里声明 `providers` 并把 `slots.llm` 指向 `provider:model`。可选槽位 `tts`、`image`、`video`、`webSearch` 等按需开启。**改完 `openmaic.yml` 要重启服务**；运行中可用 `openmaic models list` / `models set llm provider:model` / `models test` 调整。模型只在服务端配置，请求里不能传模型或密钥。
3. **启动并验活**：`pnpm openmaic serve`（或 `pnpm dev` / `pnpm build && pnpm start`），然后 `curl http://localhost:3000/api/health`。
4. **写需求（requirement）**：一句话到一段话，说清**主题 + 受众 + 时长 + 风格 + 期望产出 + 语言**。有资料时用 `--file <路径>`（读文件前先征得同意）或 `--material <id>`，最多 5 个。
5. **生成**：`pnpm openmaic generate "<需求>" --follow`。默认 `--outline-review wait`，大纲产出后等你确认：`pnpm openmaic runs confirm <id> --revision <n>`；想全程自动加 `--outline-review auto`；想先跑完自动确认前停一下看用 `countdown`。
6. **盯进度**：`runs follow <id>`、`runs show <id>`。任务失败暂停时用 `runs retry <id> [--media <element-id>]` 只重跑失败步骤，**不要重提需求**（会生成第二门课）。
7. **验收**：`courses show <id>` 核对页面清单与每页内容、旁白、媒体是否齐全。
8. **交付**：`pnpm openmaic export <id>` 默认导出课程包（`.maic.zip`）；`--format pptx | html | resource-pack | script-md | script-docx | video | subtitles-srt | subtitles-vtt`。课堂页面地址 `http://localhost:3000/classroom/<id>`。

> API 直调、材料上传、轮询与重试、错误码、在线体验差异、导出选项见 `references/generation-api.md`。

## 课程设计法则

无论谁来生成，下面六条决定课程质量；完整表格与示例见 `references/course-design.md`。

### 1. 大纲：先定结构，再写内容

- 顶层三件套：`courseTitle`（≤ 30 字的名词短语，不加引号、编号、emoji 或「课程」二字）、`languageDirective`、`outlines[]`。
- 每个场景：`id`（`scene_1`…）、`type`、`title`、`description`（1-2 句教学目的）、`keyPoints`（3-5 条，写命题不写标签）、`order`（从 1 起）。
- **语言**：用户明确要求优先；否则用需求的语言教；学外语用母语教（高级沉浸班除外）；跨语言资料以需求语言讲授；替家长/老师代写时考虑真实学习者。
- **默认值**：时长 15-20 分钟、通用学习者、互动风格、专业视觉；每场景约 1-3 分钟（PBL 15-30 分钟），通常每分钟 1-2 个场景。
- **类型配比**：`slide` 为主体；`quiz` 放在知识转折处作检查点；`interactive` 全课只给 1-2 个最值得动手的机制；`pbl` 全课最多 1 个。

### 2. 场景类型与必填配置

| 类型 | 用途 | 必填 |
|------|------|------|
| `slide` | 投影页：文字、图表、公式、图片、视频 | 无额外必填 |
| `quiz` | 单选、多选、简答测验 | `quizConfig`：`questionCount`、`difficulty`（easy/medium/hard）、`questionTypes`（single/multiple/short_answer） |
| `interactive` | iframe 内可动手的交互 HTML（模拟、图表、代码、游戏、3D） | `widgetType` + `widgetOutline` |
| `pbl` | 项目制学习：角色、议题、里程碑（15-30 分钟） | `pblConfig`：`projectTopic`、`projectDescription`、`targetSkills`（2-5 项）、`issueCount`（2-5） |

交互场景的 `widgetType` 选型：可调参数的物理/化学现象 → `simulation`（`concept`、`keyVariables`）；流程与因果 → `diagram`（`diagramType`）；编程概念 → `code`（`language`）；练习与游戏化测评 → `game`（`gameType`、`challenge`）；生物/几何/3D 结构 → `visualization3d`（`visualizationType`、`objects`）。角色扮演型 PBL 额外设 `scenarioRoleplay: true` 与 `scenarioBrief`。

### 3. 页面：幻灯片是视觉辅助，不是讲稿

- 幻灯片只放**关键词、短句、要点、数据、公式**；口播稿、过渡语、鼓励语一律放讲解。每条要点 ≤ 约 20 词 / 30 个汉字。页面不出现教师姓名或角色（写「要点」「小结」，不写「王老师的提示」）。
- 画布 **1000 × 562.5**，四边安全边距 50px；左对齐 `left=60` 或 `80`，居中 `left=(1000-width)/2`，右对齐 `left=1000-width-60`。
- 字号：主标题 32-36、副标题 24-28、要点 18-20、正文 16-18、注释 14-16；同级同字号，层级差 2-4px。
- 文本高度查表（行高 1.5，含上下各 10px 内边距），行宽按 `characters_per_line = (width - 20) / font_size` 算，只用到 75%；放不下先删字，再换行数，最后才加宽。
- 富文本只认 `<p>`：列表写成 `<p style="font-size:18px;">• 要点</p>`（`<ul>/<li>` 与 `<h1>`-`<h6>` 会被样式重置失效）；换行必须拆成多个 `<p>`；正文里的 `<` 后跟字母要转义。
- 每个元素都在画布内、互不重叠；文字与其背景成对检查对比度；居中、对齐、等距用精确数值而非估算。

### 4. 讲解与动作：一位教师，连续一堂课

- 每个口播 `text` 都是**教师独白**：不写学生/助教台词，不写「（助教）：…」这类说话人前缀，不写括号动作或情绪提示。想让同学发言，用 `discussion` 动作收尾。
- 首屏问候并交代路线，中间页承接（「刚才讲过」而不是「上一节课」），末页总结收束；中间页不重复问候。
- 口播必须可朗读：不写 LaTeX、公式记号或代码式数学（写「a 的平方」「E 等于 m c 平方」）；π、θ 等希腊字母保留符号，不写「派」这类谐音；数字、日期可保留。
- 动作：`spotlight`/`laser` 指向页内元素的 `elementId`，先照后讲；`play_video` 前用口播引入，播完才继续；`discussion` 必须是本页最后一个动作，整门课最多 1-2 次且多数页没有。每页约 5-10 个动作/口播对象，每个 spotlight 配一段对应口播。

### 5. 测验

- 每题必须有 `analysis`（解析）与 `points`（分值）；简答题另需 `commentPrompt` 评分细则（按要点给百分比）。
- 选项 `value` 只能是 A-Z 的单个字母（作答键），`label` 才是选项内容文本；`answer` 是 `value` 字母的数组，不能放选项内容。
- 干扰项与正确项长度相近、似是而非但明确错误；不用「以上都对 / 都不对」；正确项位置分散。
- 难度按 `easy`（记忆、直接应用）/ `medium`（理解、简单分析）/ `hard`（综合、评价、复杂推理）分级；考应用，不考背原话。

### 6. 角色与教学风格

- **角色**：恰好 1 位教师，至少 2 个角色（通常 3-5 个：教师 + 同学/助教）；每人 `persona` 用 2-3 句写清性格与教学/学习风格，与课程语言一致；绑定可用音色（`providerId::voiceId`），教师用旁白音色。角色必须在建页之前定好，否则早期页面的内容与旁白不会顾及它。
- **风格**（先选定一种再写内容）：大师讲授（密集论证、长口播、少量检查点）、互动工作坊（高频练习 + 结课小项目）、职业实训（真实工作任务 + 安全边界 + GO/STOP）、深度交互（多数页面可动手）、深度调研（真实来源 + 论点-来源账本）、费曼学习法、UbD 逆向设计、螺旋式课程、K12 核心素养、POE 探究课、最近发展区习题课等。各风格的页面结构与口播规范见 `references/course-design.md` 的「内置教学风格」一节。

## 常见错误

- 把幻灯片写成讲稿：整段句子、口播原文搬上页面，页面拥挤且没人听。
- 交互页贪多或残缺：超过 2 个 `interactive`；交互页缺 `widgetType`/`widgetOutline`；PBL 缺 `pblConfig`；一个课程多个 PBL。
- 口播里写公式、LaTeX 或「（好奇地）：……」式舞台提示，TTS 读不出来。
- 每页都加 `discussion`，或把它放在口播之后（它必须是本页最后一个动作）。
- 测验选项把内容写进 `value`、用内容当 `answer`、缺解析或分值、简答缺评分细则。
- 角色写晚或写空：没有教师、只有一个人、persona 空泛。
- 生成失败一次就重新提交需求，结果多出一门重复课程；正确做法是 `runs retry`。
- 试图在请求里传模型、密钥或开关；这些只在 `openmaic.yml` 或模型设置里配置。

## 参考文件

- [references/course-design.md](references/course-design.md) — 大纲字段表、交互/PBL 配置、页面几何与文本高度表、动作与口播规则、测验规则、角色规范、内置教学风格与技能地图、工作台建课顺序。
- [references/generation-api.md](references/generation-api.md) — CLI 命令、REST API、材料上传、轮询与重试、错误码、在线体验、导出格式、`openmaic.yml` 槽位。

## 完成前检查

- 大纲：场景数、类型配比、必填配置、语言、课名长度都合规。
- 页面：边距、字号、文本高度、无教师姓名、无溢出与重叠。
- 讲解：每页有口播、可朗读、首尾衔接、无多角色台词。
- 生成任务：状态为成功，`courses show` 页面齐全，导出文件能正常打开。
