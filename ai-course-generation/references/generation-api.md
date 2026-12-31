# 生成接口与命令参考（OpenMAIC）

本文件是 `ai-course-generation` 的操作参考：三种接入方式、CLI 命令、REST 契约、轮询重试、导出与模型配置。内容对应 OpenMAIC v1.8.x。

## 1. 先选接入方式

| 方式 | 适用 | 关键点 |
|------|------|--------|
| 在线体验（Live Demo） | 不想装环境 | 基址 `https://open.maic.chat`；每个请求带 `Authorization: Bearer <访问码>`（`sk-` 开头）；每天 10 次生成 |
| 本地（源码 / CLI） | 自己部署或本机使用 | Node ≥ 24、pnpm ≥ 10；`pnpm install` 后自动带本地 PostgreSQL（macOS / Linux glibc / Windows x64） |
| 自建 HTTP API | 集成进别的系统 | `POST {url}/api/generate-classroom`，只接受 `requirement` 与 `materialIds` |
| 工作台对话 | 多轮打磨、边聊边改 | `openmaic sessions ...`，需 `OPENMAIC_AGENT_RUNTIME_ENABLED=true` |

在线体验的访问码在 https://open.maic.chat 登录后，右上角账号 → 「访问码设置」生成。`GET {url}/api/health` 验活。

## 2. 本地 CLI

CLI 是源码的一部分，不发布到 npm：

```bash
pnpm install
pnpm openmaic --help
# 或从任意目录：
alias openmaic="$PWD/cli/openmaic.mjs"
```

`pnpm` 会把执行的命令打到 stdout，程序读输出时用 `pnpm -s openmaic` 或直接调 `cli/openmaic.mjs`。

### 2.1 启动与生成

```bash
openmaic serve                                     # 前台运行 runtime（读 .env.local，需要一个模型）
openmaic generate "Teach photosynthesis" --follow  # 另开终端提交生成
openmaic runs confirm <id> --revision <n>          # 确认等待中的大纲
```

`generate` 选项：

| 选项 | 作用 |
|------|------|
| `--follow` | 跟随进度直到结束 |
| `--outline-review wait` | 默认：大纲产出后等待 `runs confirm` |
| `--outline-review countdown` | 短暂停顿后自动确认 |
| `--outline-review auto` | 立即自动确认 |
| `--interactive` | 规划深度交互课程 |
| `--task-engine` | 用任务引擎规划 |
| `--agent <id>` | 指定讲课角色（可重复） |
| `--file <path>` | 上传并据此讲授（可重复） |
| `--material <id>` | 使用资料库已有资料（可重复） |

- `generate` 立即返回生成 id，课程在服务端生成：关终端、Ctrl-C、断线都不会中断。
- `serve` 已有 runtime 在运行时直接打印其地址并退出；`pnpm dev`、`pnpm start` 也会带起 runtime，此时不需要 `serve`。

### 2.2 生成任务管理

```bash
openmaic runs list                      # 进行中 / 等大纲 / 已暂停的生成
openmaic runs show <id>                 # 状态、大纲、当前步骤
openmaic runs follow <id> [--after <n>] # 从头或从第 n 个事件后跟随，runtime 重启会自动重连
openmaic runs confirm <id> --revision <n>  # 确认大纲（只在该修订号仍是当前时生效）
openmaic runs retry <id> [--media <element-id>]  # 只重跑暂停的失败步骤（或某张失败的图/视频）
openmaic runs cancel <id>               # 取消尚未产出课程的生成
```

### 2.3 课程、文件夹、资料、模型

```bash
openmaic courses list | show <id> | create "<名称>" | rename <id> "<名称>" | delete <id> --yes
openmaic courses move <id> --folder <id> | --no-folder
openmaic folders list | create "<名称>" | rename <id> "<名称>" | delete <id>

openmaic materials upload "<文件>"      # 上传并打印 id
openmaic materials list | show <id> | download <id> <新文件> | retry <id> | stop <id> | delete <id> --yes

openmaic models list                    # 服务商、槽位与锁定项
openmaic models set llm deepseek:deepseek-v4-pro
openmaic models set video off
openmaic models test deepseek [--model deepseek-v4-pro]
```

- 已删除的课程不可恢复；不加 `--yes` 时 `courses delete` 只打印课程信息并以 2 退出，不会交互提问。
- 正在生成的课程在生成结束前不能修改；标记 `(read-only)` 的课程只能看。
- 以 `-` 开头的 id 或名称前加 `--`。

### 2.4 工作台对话、技能、档案

```bash
openmaic sessions new "<需求>" --follow      # 开对话并打印 id；--course <id> 在已有课程上继续
openmaic sessions send <id> "<消息>" --follow
openmaic sessions answer <id> --option=<option-id> --follow   # 或 --text="..."；多项可选时 --option 可重复
openmaic sessions list | show <id> | follow <id> | stop <id> | rename <id> "<标题>" | delete <id> --yes

openmaic skills list | add ./my-notes | add my-notes.zip | remove my-notes
openmaic profile show | set --nickname "Ada" --bio "八年级，喜欢例题"
```

- `sessions` 要 runtime 开启 `OPENMAIC_AGENT_RUNTIME_ENABLED=true`。
- 对话向用户提问时不会自动作答：`follow` 会打印选项 id 与作答命令并以退出码 6 结束；`--question <n>` 可确保答案对应那道题。
- `new` / `send` 同样接受 `--file`、`--material` 附件；`sessions new --skill <id>` 指定技能。
- `skills add` 只保留 `SKILL.md` 的文本（文件 ≤ 1 MB、正文 ≤ 64 KB），其他文件不入库；同名技能需先 `remove`；内置技能不可删。
- `profile` 影响新课程里教师与助教对你的了解；`generate` 在启动时读取当时昵称与简介。

### 2.5 导出

```bash
openmaic export <course-id>                               # 默认：课程包 <名称>.maic.zip
openmaic export <course-id> -o backup.maic.zip            # 不覆盖已有文件
openmaic export <course-id> --format pptx                  # 或 resource-pack / html
openmaic export <course-id> --format script-md             # 或 script-docx
openmaic export <course-id> --format html --narration
openmaic export <course-id> --format pptx --slides-only
openmaic export <course-id> --format subtitles-srt         # 或 subtitles-vtt
openmaic export <course-id> --format video --resolution 1080p --fps 30 --quality standard --burn-in-subtitles
openmaic export <course-id> --format video-project
```

| 格式 | 产物 | 说明 |
|------|------|------|
| `course-package`（默认） | `.maic.zip` | 整门课与媒体，可在网页首页「Import Classroom」重新导入 |
| `pptx` | PowerPoint | 默认为测验、项目、交互页各留一页占位；加 `--slides-only` 只导幻灯片 |
| `resource-pack` | ZIP | 幻灯片 + 每个交互场景的独立网页 |
| `html` | 单文件网页 | 离线播放整门课；默认无旁白，加 `--narration` 包含旁白与视频；超过 400 MB 时自动改存 ZIP（解压后打开 `classroom.html`） |
| `script-md` / `script-docx` | Markdown / Word | 教师口播稿 |
| `video` / `video-project` | MP4 / Hyperframes ZIP | 需要渲染服务；`--resolution 720p|1080p|4k`、`--fps 24|30|60`、`--quality draft|standard|high` |
| `subtitles-srt` / `subtitles-vtt` | 字幕 | 无渲染服务时按媒体头信息与测验估算计时 |

导出内容与语言（`--language <tag>`，或终端语言）由 runtime 生成；缺失的媒体或交互页联网依赖会在 stderr 或 `--json` 的 `notices` 里提示。同一课程一次只导出一个。

## 3. REST API（自建部署与在线体验通用部分）

### 3.1 能力探测

```text
GET {url}/api/generate-classroom/capabilities
```

```json
{
  "success": true,
  "capabilities": { "webSearch": true, "imageGeneration": false, "videoGeneration": false, "tts": true },
  "materials": {
    "formats": [{ "id": "pdf", "mime": "application/pdf", "extensions": [".pdf"] }],
    "maxCount": 5,
    "maxTotalBytes": 157286400,
    "maxDocumentBytes": 52428800,
    "maxMediaBytes": 52428800
  }
}
```

`capabilities` 只反映服务端配置（Web 搜索、生图、生视频、TTS 是否有可用服务商），不需要回传。搜索失败会继续生成；图片/视频失败不会失败整门课（用占位并记入 `result.warning`）；旁白失败重试仍不成功会让作业失败。`materials.formats` 列出当前服务能解析的上传类型（纯文本、Markdown、PDF 始终支持；Office、图片、音视频需配置对应解析服务或本地媒体管线）。

### 3.2 提交生成（服务端自动确认大纲）

```text
POST {url}/api/generate-classroom
Content-Type: application/json

{ "requirement": "为高中生做一节量子力学入门课" }
```

- 请求体**只有**两个字段：`requirement`（字符串，必填，课程语言随需求与资料推断）与 `materialIds`（字符串数组，可选，最多 5 个，按顺序作为资料）。`pdfContent` 等旧字段会被 400 `INVALID_REQUEST` 拒绝；模型、服务商、密钥、功能开关不能随请求传。
- 响应：`jobId`、`runId`、`status: "queued"`、`step: "queued"`、`pollUrl`、`pollIntervalMs`。`jobId` 就是 run id。
- 这个接口的作业是经典生成流水线：服务端生成大纲、自行确认，再生成角色、逐场景内容与旁白、以及大纲要求的图片与视频。
- 提交前直接拒绝的情况：
  - `400 MISSING_MODEL` / `MISSING_API_KEY` / `INVALID_URL` / `MODEL_CONFIG_INVALID`：服务端模型配置缺失或非法，让用户去改 `openmaic.yml` 或模型设置；
  - `429 ACTIVE_RUN_LIMIT`：同一 owner 进行中的生成已达上限（默认 2，可用 `OPENMAIC_MAX_ACTIVE_RUNS_PER_OWNER` 调整）；
  - `503 RUNTIME_UNAVAILABLE`（带 `Retry-After`）：生成进程不在或正在重启。响应可能丢失但作业已创建，先查 `GET {url}/api/v1/generations` 再决定是否重提。

### 3.3 上传本地资料（三步）

先确认可以读本地文件，再按 `materials.formats` 检查类型：

```bash
# 1) 登记（返回 resource.id，即材料 id）
POST {url}/api/v1/materials
Content-Type: application/json
Idempotency-Key: <uuid>
{ "name": "lecture-notes.pdf", "bytes": 1048576, "mimeType": "application/pdf" }

# 2) 分片上传原始字节，每片 8 MiB（8388608 字节），从 1 编号，最后一片装剩余
PUT {url}/api/v1/materials/{id}/parts/{number}

# 3) 完成
POST {url}/api/v1/materials/{id}/complete
Content-Type: application/json
Idempotency-Key: <uuid>
```

- 登记与完成必须带 `Content-Type: application/json` 与 `Idempotency-Key`（每次新动作换新值；重试丢失响应的请求时沿用同一个）。
- 完成后服务端后台解析：`GET {url}/api/v1/materials/{id}/snapshot` 的 `processing` 为 `pending` / `running` / `done` / `failed` / `idle`；`done` 时的 `textChars`、`pageCount`、`images` 说明提取结果；`parsedLocally: true` 表示解析服务不可用、内置解析器兜底（扫描页与公式可能缺失），要告知用户；`failed` 的 `failure.reasonCode` 给出原因（如 `service_unreachable`、`service_credentials`、`service_unavailable`、`file_unreadable`、`too_complex`、`too_many_pages`、`no_text_extracted`、`storage_full`、`refused` 等），可用 `POST {url}/api/v1/materials/{id}/process` 重试，或删掉重传。
- 常见上传错误：`413 INVALID_SIZE`、`415 UNSUPPORTED_TYPE`、`429 MATERIAL_QUOTA_EXCEEDED`（默认每 owner 100 个文件、2 GiB）、`507 ASSET_QUOTA_EXCEEDED`、`409 UPLOAD_INCOMPLETE`、`409 CONTENT_MISMATCH`。
- 提交时把材料 id 放进 `materialIds`。作业会等待仍在解析的材料；材料解析失败会让作业失败而不是忽略。结束后清理不再需要的上传：`POST {url}/api/v1/materials/{id}/delete`（带 `Idempotency-Key`）。作业运行中删除材料会导致失败。已有资料可用 `GET {url}/api/v1/materials` 列出（新到旧，分页用 `nextCursor`/`cursor`）。
- **不接受 URL**：服务端不会抓取调用方给的链接，先下载到本地再上传字节。

### 3.4 轮询、步骤与重试

提交后轮询 `GET {pollUrl}`（返回 `status`、`step`、`scenesGenerated`、`totalScenes`、`error` 等）：

- `step` 取值：`queued` → `initializing`（解析材料）→ `researching` → `generating_outlines` → `generating_scenes` → `generating_media`（场景已好，图片视频收尾中）→ `completed` / `failed`。
- `status`：`queued`、`running` 为进行中；`succeeded` 或 `failed` 时停止轮询。
- **节奏**：约每 60 秒轮询一次，即使 `pollIntervalMs` 更短；单个回合最多持续轮询约 10 分钟，超时就告诉用户仍在进行并给出 `jobId` 与 `pollUrl`，下一回合继续查而不是重提。
- 可靠性：单次网络错误或 5xx 不要重启作业，等约 60 秒重试同一 `pollUrl`；拿到 404 视为终态（先确认请求带了提交时的 cookie/凭证），报告 `jobId` 并停止；不要在上一作业仍 `queued`/`running` 时提交新作业。
- 失败分两类：
  - **可重试**（`retryable: true`、`runState: "paused"`）：已生成的场景都在，课程在完成前只读。经用户确认后只重跑失败步骤：

    ```text
    POST {url}/api/v1/generations/{runId}/retry
    Content-Type: application/json
    Idempotency-Key: <uuid>
    {}
    ```

    返回 `202` 后原 `pollUrl` 继续轮询。不要改提需求，否则会多出一门课。`error` 会标明失败步骤（如 `scene:2:content: ...`）。
  - **不可重试**：课程被删或 run 被丢弃，`error` 会说明。
- 直接观察 run：`GET {url}/api/v1/generations/{runId}/snapshot`（状态、失败步骤、媒体与 `seq`）；`GET {url}/api/v1/generations/{runId}/events?afterSeq={seq}`（SSE 事件流）。
- **需要自己确认大纲的变体**：`POST {url}/api/v1/generations` 创建的生成会在 `state: "awaiting_outline_confirmation"` 等待，调用 `POST {url}/api/v1/generations/{runId}/confirm-outline`，body 为 `{ "outlineRevision": <snapshot 里 outline.revision> }`（带与 retry 相同的幂等头）。`/api/generate-classroom` 提交的作业不走这一步。

### 3.5 owner 一致性

- 读取/写入课程、材料、会话等都属于某个 owner：固定 owner 模式（`OWNER_SINGLE_USER=true`、`PERSISTENCE_SHARED_OWNER_ID` 或 host 认证）下所有请求自动同一 owner。
- 否则服务端用匿名 owner cookie 识别调用方：**上传、提交、轮询、删除全过程复用同一个 cookie jar**（如 curl 每次带 `-c cookies.txt -b cookies.txt`），否则上传的材料对提交不可见、轮询 404。
- 匿名模式下生成的课堂在浏览器里打开是只读的（浏览器是另一个匿名 owner）；需要可编辑要使用固定 owner。

### 3.6 站点访问码（自托管 `ACCESS_CODE`）

自建实例设置了 `ACCESS_CODE` 时，除 `/api/health` 外所有接口都需要 `openmaic_access` cookie：

```bash
curl -c cookies.txt -b cookies.txt -X POST {url}/api/access-code/verify \
  -H 'Content-Type: application/json' -d '{"code":"<ACCESS_CODE>"}'
```

cookie 有效期 7 天；生产环境它是 `Secure` 的，纯 HTTP（非 localhost）下需设 `COOKIE_SECURE=0`，否则客户端不会回传。

## 4. 在线体验（Live Demo）的差异

- 基址固定为 `https://open.maic.chat`；所有请求都带 `Authorization: Bearer <访问码>`。
- 生成走同样的 `POST /api/generate-classroom` → 轮询流程；课堂地址 `https://open.maic.chat/classroom/{id}`。
- 本地文件用另一种上传方式（非分片）：原始请求体直接发字节：

  ```bash
  curl -sS -H 'Authorization: Bearer <访问码>' \
    -H 'Content-Type: application/pdf' \
    -H 'X-Material-Filename: lecture-notes.pdf' \
    --data-binary @/path/to/lecture-notes.pdf \
    {url}/api/materials
  ```

  成功返回 `201` 与 `materialId`；`413` 过大、`415` 类型不支持、`429` 资料库已满。可选查询 `GET /api/materials/{materialId}` 等到 `material.extraction.status` 为 `ready`；失败可用 `POST /api/materials/{materialId}/extraction` 重试。作业成功后 `DELETE /api/materials/{materialId}` 清理。
- 配额：每天 10 次生成（与网页端额度独立）；超限返回 `403 Daily quota exhausted`，额度每天零点重置。
- `401` 访问码无效；`500` 服务端错误（建议稍后重试或改本地模式）。在线实例更新节奏可能滞后，接口与本地文档不一致时以它返回的 `error` 为准。

## 5. 模型配置（`openmaic.yml` 与 `.env.local`）

三个概念：**服务商（provider）** = 一个可调用的账号（id、`preset`、`apiKey: ${VAR}`）；**槽位（slot）** = 一种 AI 用途；**分配** = `slot: <provider id>:<model id>`，或只写服务商 id（搜索、文档、媒体类用其默认模型），或 `null` 关闭。

最小配置：

```yaml
# openmaic.yml
providers:
  openai:
    preset: openai
    apiKey: ${OPENAI_API_KEY}
    models: [gpt-5.5]

slots:
  llm: openai:gpt-5.5
```

```bash
# .env.local
OPENAI_API_KEY=sk-...
```

```bash
cp .env.example .env.local
cp openmaic.example.yml openmaic.yml
```

- 可以不建 `openmaic.yml`，启动后在网页「设置 → Token Plan」「设置 → 模型服务」里填服务商与密钥。
- 文件里写了但环境变量没设的 `${VAR}`、未知 preset、未知槽位或未声明的服务商，都会在启动时报错并指出位置。`openmaic.yml` 只在启动时读取，**修改后需要重启**。
- 常用槽位：`llm`（默认对话模型，其他文字槽位未单独指派时跟随它）、`course.outline`（大纲，可写对象并带 `fallback`）、`course.content`、`course.content.slide`（按题型细分）、`agent`（工作台智能体，需要工具调用）、`classroom`、`material.chapters`、`tts`、`asr`、`image`、`video`、`webSearch`、`document`。可选项用 `null` 关闭。
- 回退模型（仅文字槽位生效，主模型自身重试后仍失败时试一次）：

  ```yaml
  slots:
    course.outline:
      model: anthropic:claude-sonnet-4-6
      fallback: openai:gpt-5.4-mini
  ```

- `lock` 可把槽位固定为服务端默认、用户不可在网页修改（`lock: all` 锁定全部）。
- 请求里不能传模型、密钥、base URL（旧请求头自 1.6.0 起返回 400）。生成失败的模型/认证类错误一律回到这里修配置。

## 6. 部署与验证

- 本地：`pnpm dev`（开发）或 `pnpm build && pnpm start`（近似生产）。
- Docker：`docker compose up --build` 启动应用 + PostgreSQL，单用户模式，只发布到 `127.0.0.1:3000`；跨机访问先在 `.env.local` 设 `ACCESS_CODE` 并用 `OPENMAIC_PUBLISH_ADDRESS=0.0.0.0` 启动。
- 健康检查：`curl -fsS http://localhost:3000/api/health`。
- 用 CLI 或 API 生成后，用 `openmaic courses show <id>` 查看课程页面列表，用网页 `http://localhost:3000/classroom/<id>` 实际打开验收，再导出交付。
