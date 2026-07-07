# mimo-vision-analysis

Analyze, describe, and extract information from images using MiMo API.

MiMo-V2.5-Pro is a powerful reasoning model that doesn't natively see images.
This skill bridges that gap — add it to your agent and get structured image analysis
across 8 modes on 5 AI coding platforms (Claude Code, OpenCode, MiMo Code, OpenClaw, Hermes),
with automatic detection of Anthropic and OpenAI API formats.

[中文文档](README_zh.md)

## Highlights

- **Extends MiMo-V2.5-Pro with vision** — adds image understanding to a text-first model
- **8 analysis modes** — describe, OCR, UI review, chart data, object detection, image comparison, code generation, debug
- **5 platforms** — Claude Code, OpenCode, MiMo Code, OpenClaw, Hermes
- **Dual API format** — auto-detects Anthropic Messages API or OpenAI Chat Completions API from your endpoint URL
- **Zero external dependencies** — uses Python `urllib` (standard library), no curl required, no command-line length limits
- **Smart auto-mode** — selects the best analysis mode from your message context
- **Multi-image** — analyze up to 4 images per request
- **Language-agnostic output** — responds in whatever language you use
- **Debug mode** — troubleshoot connectivity with masked credentials and full logs

## Supported Platforms

| Platform | Skill Directory | API Key Variable |
|---|---|---|
| [Claude Code](https://claude.ai/claude-code) | `~/.claude/skills/` | `ANTHROPIC_AUTH_TOKEN` |
| [OpenCode](https://opencode.ai) | `~/.opencode/skills/` | `ANTHROPIC_API_KEY` |
| [MiMo Code](https://mimo.xiaomi.com/zh/mimocode) | `~/.micode/skills/` | `ANTHROPIC_AUTH_TOKEN` |
| [OpenClaw](https://openclaw.ai) | `~/.openclaw/skills/` | `ANTHROPIC_AUTH_TOKEN` |
| [Hermes](https://hermes-agent.nousresearch.com) | `~/.hermes/skills/` | `ANTHROPIC_AUTH_TOKEN` |

## Quick Start

### 1. Install

**One-line install (recommended)** — works with Claude Code, Cursor, Codex, OpenCode, Hermes, and 70+ agents:

```bash
npx skills add Harvey-Will/mimo-vision-analysis
```

**Manual install** — clone and copy to your agent's skill directory:

```bash
git clone https://github.com/Harvey-Will/mimo-vision-analysis.git

# Pick your platform:
cp -r mimo-vision-analysis/skills/mimo-vision-analysis ~/.claude/skills/    # Claude Code
cp -r mimo-vision-analysis/skills/mimo-vision-analysis ~/.opencode/skills/  # OpenCode
cp -r mimo-vision-analysis/skills/mimo-vision-analysis ~/.micode/skills/    # MiMo Code
cp -r mimo-vision-analysis/skills/mimo-vision-analysis ~/.openclaw/skills/  # OpenClaw
cp -r mimo-vision-analysis/skills/mimo-vision-analysis ~/.hermes/skills/    # Hermes
```

### 2. Configure API credentials

Set environment variables in your agent's configuration:

| Variable | Value |
|---|---|
| `ANTHROPIC_BASE_URL` | MiMo API endpoint (see table below) |
| `ANTHROPIC_AUTH_TOKEN` | Your MiMo API key (`sk-` or `tp-`) |

**Choose your API format:**

| Format | ANTHROPIC_BASE_URL | When to use |
|---|---|---|
| Anthropic Messages API | `https://api.xiaomimimo.com/anthropic` | Claude Code, MiMo Code, OpenClaw, Hermes |
| OpenAI Chat Completions API | `https://api.xiaomimimo.com/v1/chat/completions` | OpenCode, or any OpenAI-compatible provider |

The skill auto-detects the format from the URL — no extra configuration needed.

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

> Get your API key from [MiMo Platform](https://platform.xiaomimimo.com). See [official docs](https://mimo.mi.com/docs/zh-CN/tokenplan/integration/claudecode).

### 3. Use it

```
"Extract all text from this screenshot /path/to/screenshot.png"
"Review this UI design /path/to/mockup.png"
"What data is in this chart? /path/to/chart.png"
"Compare these two designs: old.png new.png"
"Generate HTML+CSS from this UI screenshot /path/to/ui.png"
"Debug the image analysis connection"
```

## Analysis Modes

| Mode | Use Case | Trigger Examples |
|---|---|---|
| **describe** | General image understanding | "看看这是什么图", "describe this image" |
| **ocr** | Text extraction | "提取文字", "OCR", "read this screenshot" |
| **ui-review** | Design critique | "UI 设计评审", "review this mockup" |
| **chart-data** | Data extraction from charts | "图表数据", "extract chart data" |
| **object-detect** | Object/scene identification | "找找图里有什么", "what's in this image" |
| **compare** | Side-by-side image comparison | "对比两张图", "what changed" |
| **code-gen** | Screenshot to HTML+CSS | "实现这个界面", "recreate this in code" |
| **debug** | API troubleshooting | "debug", "测试连接", "排查问题" |

## How It Works

```
Step 0  Environment probe
        ├─ Resolve API key (auto-detect variable name)
        ├─ Validate MiMo domain
        └─ Detect API format from URL path
            ↓
Step 1  Detect image → auto-select mode
            ↓
Step 2  Check file size → base64 encode
            ↓
Step 3  Call MiMo API (branch on API_FORMAT)
            ↓
Step 3.5 Validate response (format-aware)
            ↓
Step 4  Extract text → format by mode → present
```

API format is detected once in Step 0 from the URL path:
- URL contains `/anthropic` → Anthropic Messages API format
- URL contains `/v1/chat` → OpenAI Chat Completions API format

All subsequent steps consume the decision without re-detecting.

## Configuration Reference

| Variable | Required | Description |
|---|---|---|
| `ANTHROPIC_AUTH_TOKEN` | Yes* | MiMo API key for most platforms |
| `ANTHROPIC_API_KEY` | Yes* | MiMo API key for OpenCode |
| `ANTHROPIC_BASE_URL` | Yes | MiMo API endpoint URL |

*One of the two key variables is required. The skill checks both.

## Requirements

- An [agentskills.io](https://agentskills.io) compatible AI agent
- MiMo API key with vision capabilities
- Python 3.x (standard library only — uses `urllib`, `json`, `base64`)
- Supported image formats: JPEG, PNG, GIF, WebP, BMP

## Troubleshooting

| Problem | Solution |
|---|---|
| "No API key found" | Set `ANTHROPIC_AUTH_TOKEN` (most platforms) or `ANTHROPIC_API_KEY` (OpenCode) |
| "Cannot detect API format" | URL must contain `/anthropic` or `/v1/chat` |
| Images not triggering skill | File path must have supported extension (`.jpg`, `.png`, etc.) |
| API timeout | Resize image to <10MB, or use debug mode to diagnose |
| Wrong mode selected | State intent explicitly, e.g. "Use OCR mode to extract text from this image" |

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

## Acknowledgments

Inspired by [MiniMax vision-analysis](https://github.com/MiniMax-AI/skills/tree/main/skills/vision-analysis).
Core implementation, architecture, and platform support are original work.

## License

[MIT](LICENSE)
