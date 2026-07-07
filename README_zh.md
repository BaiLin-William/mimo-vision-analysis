# mimo-vision-analysis

[English](README.md)

使用 MiMo API 分析、描述和提取图片信息。

MiMo-V2.5-Pro 是强大的推理模型，但原生不具备视觉能力。本技能为其补上这块短板——安装后即可在 Claude Code、OpenCode、MiMo Code、OpenClaw、Hermes 五个 AI 编程平台上以 8 种模式进行结构化图片分析，并自动适配 Anthropic Messages API 和 OpenAI Chat Completions API 两种接口格式。

## 亮点

- **为 MiMo-V2.5-Pro 补上视觉能力** — 让纯文本模型也能"看懂"图片
- **8 种分析模式** — 描述、OCR、UI 评审、图表提取、物体检测、图片对比、代码生成、调试
- **5 个平台** — Claude Code、OpenCode、MiMo Code、OpenClaw、Hermes
- **双 API 格式** — 从 URL 自动检测 Anthropic Messages API 或 OpenAI Chat Completions API，无需额外配置
- **零外部依赖** — 使用 Python 标准库 `urllib`，无需 curl，不受命令行长度限制
- **智能模式选择** — 根据消息上下文自动选择最佳分析模式
- **多图支持** — 单次请求最多分析 4 张图片
- **语言跟随** — 自动使用用户消息的语言输出
- **调试模式** — 凭证脱敏，输出完整请求/响应日志，快速排查连接问题

## 支持平台

| 平台 | 技能目录 | API Key 变量名 |
|---|---|---|
| [Claude Code](https://claude.ai/claude-code) | `~/.claude/skills/` | `ANTHROPIC_AUTH_TOKEN` |
| [OpenCode](https://opencode.ai) | `~/.opencode/skills/` | `ANTHROPIC_API_KEY` |
| [MiMo Code](https://mimo.xiaomi.com/zh/mimocode) | `~/.micode/skills/` | `ANTHROPIC_AUTH_TOKEN` |
| [OpenClaw](https://openclaw.ai) | `~/.openclaw/skills/` | `ANTHROPIC_AUTH_TOKEN` |
| [Hermes](https://hermes-agent.nousresearch.com) | `~/.hermes/skills/` | `ANTHROPIC_AUTH_TOKEN` |

## 快速开始

### 1. 安装

**一行命令安装（推荐）** — 支持 Claude Code、Cursor、Codex、OpenCode、Hermes 等 70+ Agent：

```bash
npx skills add Harvey-Will/mimo-vision-analysis
```

**手动安装** — 克隆仓库并复制到你的 Agent 技能目录：

```bash
git clone https://github.com/Harvey-Will/mimo-vision-analysis.git

# 复制到你的平台目录：
cp -r mimo-vision-analysis/skills/mimo-vision-analysis ~/.claude/skills/    # Claude Code
cp -r mimo-vision-analysis/skills/mimo-vision-analysis ~/.opencode/skills/  # OpenCode
cp -r mimo-vision-analysis/skills/mimo-vision-analysis ~/.micode/skills/    # MiMo Code
cp -r mimo-vision-analysis/skills/mimo-vision-analysis ~/.openclaw/skills/  # OpenClaw
cp -r mimo-vision-analysis/skills/mimo-vision-analysis ~/.hermes/skills/    # Hermes
```

### 2. 配置 API 凭证

在你所用 Agent 的配置文件中设置环境变量：

| 变量 | 说明 |
|---|---|
| `ANTHROPIC_BASE_URL` | MiMo API 端点地址（见下表） |
| `ANTHROPIC_AUTH_TOKEN` | MiMo API Key（`sk-` 按量付费 / `tp-` 订阅制） |

**选择 API 格式：**

| 格式 | ANTHROPIC_BASE_URL | 适用场景 |
|---|---|---|
| Anthropic Messages API | `https://api.xiaomimimo.com/anthropic` | Claude Code、MiMo Code、OpenClaw、Hermes |
| OpenAI Chat Completions API | `https://api.xiaomimimo.com/v1/chat/completions` | OpenCode 或其他 OpenAI 兼容平台 |

技能会从 URL 路径自动检测格式，无需额外配置。

<details>
<summary>Claude Code — ~/.claude/settings.json</summary>

```json
{
  "env": {
    "ANTHROPIC_AUTH_TOKEN": "sk-your-mimo-key",
    "ANTHROPIC_BASE_URL": "https://api.xiaomimimo.com/anthropic"
  }
}
```
</details>

<details>
<summary>OpenCode — ~/.opencode/settings.json</summary>

```json
{
  "env": {
    "ANTHROPIC_API_KEY": "sk-your-mimo-key",
    "ANTHROPIC_BASE_URL": "https://api.xiaomimimo.com/v1/chat/completions"
  }
}
```
</details>

<details>
<summary>Hermes — ~/.hermes/.env</summary>

```
ANTHROPIC_AUTH_TOKEN=sk-your-mimo-key
ANTHROPIC_BASE_URL=https://api.xiaomimimo.com/anthropic
```
</details>

> 在 [MiMo 平台](https://platform.xiaomimimo.com) 获取 API Key。详见[官方文档](https://mimo.mi.com/docs/zh-CN/tokenplan/integration/claudecode)。

### 3. 开始使用

```
"帮我提取这张截图里的文字 /path/to/screenshot.png"
"Review this UI design /path/to/mockup.png"
"这张图表里的数据是什么？/path/to/chart.png"
"对比一下 design-v1.png 和 design-v2.png"
"帮我把这个界面实现成代码 /path/to/ui.png"
"debug 一下图片分析的连接"
```

## 分析模式

| 模式 | 用途 | 触发示例 |
|---|---|---|
| **describe** | 通用图片理解 | "看看这是什么图", "describe this image" |
| **ocr** | 文字提取 | "提取文字", "OCR", "read this screenshot" |
| **ui-review** | UI/UX 设计评审 | "UI 设计评审", "review this mockup" |
| **chart-data** | 图表数据提取 | "图表数据", "extract chart data" |
| **object-detect** | 物体/场景识别 | "找找图里有什么", "what's in this image" |
| **compare** | 双图对比 | "对比两张图", "what changed" |
| **code-gen** | 截图转 HTML+CSS | "实现这个界面", "recreate this in code" |
| **debug** | API 连接排查 | "debug", "测试连接", "排查问题" |

## 工作原理

```
Step 0  环境探测（一次性完成）
        ├─ 解析 API Key（自动识别变量名）
        ├─ 校验 MiMo 域名
        └─ 从 URL 路径检测 API 格式
            ↓
Step 1  检测图片 → 自动选择分析模式
            ↓
Step 2  检查文件大小 → base64 编码
            ↓
Step 3  调用 MiMo API（按 API_FORMAT 分支）
            ↓
Step 3.5 验证响应（格式感知）
            ↓
Step 4  提取文本 → 按模式格式化 → 输出
```

API 格式在 Step 0 从 URL 路径一次性检测：
- URL 包含 `/anthropic` → Anthropic Messages API 格式
- URL 包含 `/v1/chat` → OpenAI Chat Completions API 格式

后续所有步骤消费决策结果，不再重复检测。

## 配置参考

| 变量 | 必填 | 说明 |
|---|---|---|
| `ANTHROPIC_AUTH_TOKEN` | 是* | 大多数平台使用的 MiMo API Key |
| `ANTHROPIC_API_KEY` | 是* | OpenCode 使用的 MiMo API Key |
| `ANTHROPIC_BASE_URL` | 是 | MiMo API 端点 URL |

*两个 Key 变量填一个即可，技能会同时检查两者。

## 运行环境要求

- 兼容 [agentskills.io](https://agentskills.io) 规范的 AI Agent
- 具备视觉能力的 MiMo API Key
- Python 3.x（仅使用标准库：`urllib`、`json`、`base64`）
- 支持的图片格式：JPEG、PNG、GIF、WebP、BMP

## 常见问题

| 问题 | 解决方法 |
|---|---|
| "No API key found" | 设置 `ANTHROPIC_AUTH_TOKEN`（大多数平台）或 `ANTHROPIC_API_KEY`（OpenCode） |
| "Cannot detect API format" | URL 须包含 `/anthropic` 或 `/v1/chat` |
| 图片未触发技能 | 文件路径须有支持的扩展名（`.jpg`、`.png` 等） |
| API 超时 | 将图片缩至 10MB 以下，或使用 debug 模式诊断 |
| 模式选择错误 | 明确表达意图："用 OCR 模式提取这张图" |

## 参与贡献

详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 致谢

灵感来源于 [MiniMax vision-analysis](https://github.com/MiniMax-AI/skills/tree/main/skills/vision-analysis)。
核心实现、架构设计和平台支持均为原创。

## 许可证

[MIT](LICENSE)
