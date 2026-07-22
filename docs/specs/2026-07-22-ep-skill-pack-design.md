# EP Skill Pack — 设计文档

- **日期**:2026-07-22
- **状态**:Draft(待用户审阅)
- **项目名**:ep-skill-pack
- **用途**:个人自用,不发布

---

## 1. 背景与动机

此前审查了第三方 skill 包 `mega-models-skill-pack`:其工具代码本身干净(无后门、无数据外泄),但所有请求都经第三方中转网关 `api.cursorai.art`,带来数据与凭证风险,且其"多账号池防封号"模式违反各模型官方 ToS。

本项目**复用其规范的 skill 结构**,但把所有调用改为走各模型的**官方 API endpoint**、使用**自有的官方 key**、仅供自用——从根源上消除第三方中转的风险。

## 2. 目标与非目标

**目标**
- 在 Claude Code 中用自然语言调用官方 AI 生成能力(图像 / 视频 / 语音)
- 纯官方 endpoint + 自有 key,不经过任何第三方
- 结构规范完整(便于自用维护与扩展)

**非目标**
- 不发布、不分发
- 不做对话 / 推理 skill(Claude Code 本身已具备)
- 不覆盖无标准官方 API 的服务(Midjourney / Suno / Grok 等)
- 不做多用户、计费、Web 界面

## 3. 需求与约束

| 维度 | 决策 |
|---|---|
| 能力范围 | 图像生成/编辑、视频生成、语音(TTS + STT) |
| 服务商 | OpenAI + Google(两家官方 key 已备齐) |
| 网络访问 | 系统代理直连官方 endpoint |
| 形态 | 完整版,每个能力一个独立 skill(照搬原 pack 结构) |
| 脚本实现 | 官方 SDK(`openai` + `google-genai`)+ 小共享工具 |
| 安装位置 | 全局 `~/.claude/skills/` |

## 4. 架构总览

```
ep-skill-pack/
├── image-openai/     # gpt-image-1 文生图 + 编辑
├── image-gemini/     # Gemini Image(nano banana 等)
├── video-veo/        # Veo 3 / 3.1 视频生成(异步轮询)
└── audio-openai/     # TTS 配音 + Whisper 转录
```

- 每个 skill = `SKILL.md` + `references/` + `scripts/`,结构与原 pack 一致
- 脚本用官方 SDK 调用(走官方 endpoint,SDK 主场)
- 每个 skill 内置一份 `_common.py` 小工具,处理读 key / 落盘 / base_url 覆盖
- 默认 `--dry-run`(打印请求不联网),`--live` 才真调用,避免误花钱

## 5. 详细设计

### 5.1 Skill 清单

| skill | 服务商 | 官方 base_url | 模型 | 鉴权 env |
|---|---|---|---|---|
| `image-openai` | OpenAI | `api.openai.com/v1` | gpt-image-1 | `OPENAI_API_KEY` |
| `image-gemini` | Google | `generativelanguage.googleapis.com` | gemini-2.5-flash-image、gemini-3-pro-image | `GEMINI_API_KEY` |
| `video-veo` | Google | 同上 | veo-3.0-generate-001、veo-3.1 | `GEMINI_API_KEY` |
| `audio-openai` | OpenAI | `api.openai.com/v1` | gpt-4o-mini-tts、tts-1、whisper-1 | `OPENAI_API_KEY` |

### 5.2 单个 skill 的文件结构

```
<skill-name>/
├── SKILL.md
├── references/
│   ├── api-summary.md      # 模型清单、鉴权、工作流
│   └── endpoint-index.md   # 每个 endpoint 详解
└── scripts/
    ├── healthcheck.py      # 连通性检查 --dry-run / --live
    ├── example_call.py     # 可运行示例 --dry-run / --live
    └── _common.py          # 共享小工具
```

`video-veo` 额外有 `scripts/poll_task.py`(轮询 long-running operation)。

### 5.3 共享工具 `_common.py`(每个 skill 一份,内容相同)

只做三件每个 skill 都要做的事,几十行,不引外部依赖:

1. **读 key**:从环境变量读取,缺失时打印"请设置哪个变量"的清晰提示并退出
2. **落盘**:把生成的图片 / 视频 / 音频 bytes 写到 `./outputs/`,文件名带时间戳,返回路径
3. **base_url 覆盖**:支持用环境变量覆盖默认官方 base_url(留反代口子,默认走官方)

### 5.4 Key 管理

- 两个环境变量:`OPENAI_API_KEY`、`GEMINI_API_KEY`
- Windows 推荐用 `setx` 设成用户级环境变量(脚本 `os.getenv` 读取);也可放 `.env`,脚本用标准库手读(不引 python-dotenv)
- 脚本**永远不打印** key 明文(dry-run 时 Authorization 头 redact)

### 5.5 依赖

- Python 3.10+
- `pip install openai google-genai`
- SDK 自带 httpx,不再需要 requests

### 5.6 各能力的官方关键处理点

| 能力 | 官方调用要点 |
|---|---|
| gpt-image-1 | SDK `images.generate` / `images.edit`;返回 `b64_json` → 解码落盘;edit 支持 mask + 参考图 |
| Gemini Image | SDK `generate_content`;从响应取 `inlineData` 的 b64;支持参考图改图 |
| Veo 视频 | SDK `generate_videos` 返回 long-running operation;`poll_task.py` 轮询 `operations.get` 至 `done`,再取 video bytes;支持图生视频(传参考图) |
| TTS | SDK `audio.speech.create`;返回 bytes 落盘为 mp3 |
| Whisper | SDK `audio.transcriptions.create`(multipart file)→ 返回 text |

### 5.7 SKILL.md 规范(给 agent 看,是 skill 真正生效的关键)

沿用原 pack 的 frontmatter + 章节结构:

- frontmatter:`name` / `description` / `version` / `metadata{provider, base_url, category, required_env, models}`
- 章节:Overview / When to Use / Authentication / Endpoint 表 / 请求响应示例 / 参数选择 / 错误码 / dry-run 与 live 用法 / Verification Checklist
- **关键补充**(原 pack 没明说):明确告诉 agent "生成完成后把结果保存到 `outputs/`,并把本地文件路径告诉用户"——这一步是 agent 容易漏的最后一公里

### 5.8 错误处理

- 沿用原 pack 的错误码表风格(400 / 401 / 403 / 404 / 429 / 5xx),语义换成官方
- 401:key 缺失或无效 → 提示设置对应环境变量
- 网络超时 / 连接失败 → 提示检查系统代理
- 脚本以退出码区分:0 成功 / 1 网络或 API 失败 / 2 配置缺失

## 6. 安装与验证

1. 把 4 个 skill 目录复制进 `~/.claude/skills/`
2. 每个 `python scripts/healthcheck.py --dry-run` 校验配置
3. 配好 key 后 `--live` 跑 `example_call.py` 验证打通
4. 在 Claude Code 中用自然语言测试,例如"用 gpt-image-1 画一张……"

## 7. 安全与合规

- **纯官方直连**:无第三方中转,请求与数据只发往官方域名
- **key 本地**:仅在本地环境变量,不出本机,不进生成产物
- **合规**:使用自有官方账号,不涉及账号池 / 防封号等违反 ToS 的行为
- **默认 dry-run**:避免误触发付费调用

## 8. 验收标准

- 4 个 skill 目录结构完整,每个文件齐备
- 所有 `*.py` 通过 `python -m py_compile` 语法检查
- 配好 key 后,4 个 skill 的 `example_call.py --live` 各跑通一次,产物正确落盘到 `outputs/`
- 在 Claude Code 中,对每类能力各发一条自然语言指令,agent 能正确选中 skill 并完成调用、回报本地文件路径

## 9. 前置条件与开放问题

- **前置**:本机已装 Python 3.10+ 与 pip;OpenAI 与 Google 官方 key 已备齐;系统代理可用
- **开放**:Veo / Gemini 模型版本号以实现时官方最新可用为准(spec 中列出的是当前已知版本)
