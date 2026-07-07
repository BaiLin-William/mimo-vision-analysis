---
name: mimo-vision-analysis
description: >
  Analyze, describe, and extract information from images using MiMo API.
  Supports 8 modes: describe, OCR, UI review, chart data, object detection,
  image comparison, code generation, and debug.
  Works with Claude Code, OpenCode, MiMo Code, OpenClaw, Hermes.
  Use when: user shares an image file path or URL (.jpg, .jpeg, .png,
  .gif, .webp, .bmp) or uses words like "analyze", "describe", "OCR",
  "extract text", "review", "explain this image" near an image.
license: MIT
metadata:
  version: "1.0.0"
  category: ai-vision
  sources:
    - MiMo Vision API (Xiaomi)
compatibility:
  tools: [Bash]
required_environment_variables:
  - name: ANTHROPIC_BASE_URL
    prompt: MiMo API base URL
    help: "https://api.xiaomimimo.com/anthropic (anthropic format) or https://api.xiaomimimo.com/v1/chat/completions (openai format)"
    required_for: API connection
  - name: ANTHROPIC_AUTH_TOKEN
    prompt: MiMo API key (most platforms)
    help: "Get from https://platform.xiaomimimo.com — keys start with sk- (pay-as-you-go) or tp- (token plan)"
    required_for: API authentication
  - name: ANTHROPIC_API_KEY
    prompt: MiMo API key (OpenCode)
    help: "Same key as above, but OpenCode reads from this variable name instead"
    required_for: API authentication (OpenCode only)
---

# mimo-vision-analysis

Analyze, describe, and extract information from images using MiMo API.
Supports Claude Code, OpenCode, MiMo Code, OpenClaw, Hermes, and any agent with Bash access.

## Prerequisites

Set these environment variables in your agent's configuration:

| Variable | Platform | Description |
|---|---|---|
| `ANTHROPIC_BASE_URL` | All | MiMo API endpoint (see table below) |
| `ANTHROPIC_AUTH_TOKEN` | Claude Code, MiMo Code, OpenClaw, Hermes | MiMo API key (`sk-` pay-as-you-go / `tp-` token plan) |
| `ANTHROPIC_API_KEY` | OpenCode | Same key, different variable name |

Set **one** of the two key variables depending on your platform. Step 0 checks both.

**Supported MiMo API endpoints:**

| Format | ANTHROPIC_BASE_URL |
|---|---|
| Anthropic | `https://api.xiaomimimo.com/anthropic` |
| OpenAI | `https://api.xiaomimimo.com/v1/chat/completions` |

> **OpenCode users:** OpenCode uses `ANTHROPIC_API_KEY` instead of `ANTHROPIC_AUTH_TOKEN`. Both are checked automatically in Step 0.

Get your API key from [MiMo Platform](https://platform.xiaomimimo.com). See [official docs](https://mimo.mi.com/docs/zh-CN/tokenplan/integration/claudecode) for setup guides.

## Analysis Modes

| Mode | Use case | max_tokens | Temperature |
|---|---|---|---|
| `describe` | General image understanding (default) | 1024 | 0.7 |
| `ocr` | Text extraction from screenshots, documents | 2048 | 0.0 |
| `ui-review` | UI mockups, wireframes, design files | 2048 | 0.5 |
| `chart-data` | Charts, graphs, data visualizations | 1536 | 0.0 |
| `object-detect` | Identify objects, people, activities | 1536 | 0.5 |
| `compare` | Compare two images side by side | 2048 | 0.5 |
| `code-gen` | Generate HTML+CSS from UI screenshots | 4096 | 0.3 |
| `debug` | Troubleshoot API connectivity | 1024 | 0.7 |

## Workflow

### Step 0: Environment probe (one-time)

Run this once at the start. It resolves three variables (`API_KEY`, `API_URL`, `API_FORMAT`) that all later steps consume.

```bash
# ── Layer 1: Resolve API Key ──
# Check both variable names to support all platforms
if [[ -n "$ANTHROPIC_AUTH_TOKEN" ]]; then
  API_KEY="$ANTHROPIC_AUTH_TOKEN"
elif [[ -n "$ANTHROPIC_API_KEY" ]]; then
  API_KEY="$ANTHROPIC_API_KEY"
else
  echo "ERROR: No API key found."
  echo "Set ANTHROPIC_AUTH_TOKEN (most platforms) or ANTHROPIC_API_KEY (OpenCode)."
  exit 1
fi

# ── Layer 2: Validate MiMo domain ──
if [[ "$ANTHROPIC_BASE_URL" != *"xiaomimimo.com"* ]]; then
  echo "ERROR: ANTHROPIC_BASE_URL does not point to MiMo API."
  echo "Expected: https://api.xiaomimimo.com/anthropic or https://api.xiaomimimo.com/v1/chat/completions"
  echo "Current:  $ANTHROPIC_BASE_URL"
  exit 1
fi

# ── Layer 3: Detect API format from URL path ──
if [[ "$ANTHROPIC_BASE_URL" == *"/anthropic"* ]]; then
  API_FORMAT="anthropic"
  API_URL="${ANTHROPIC_BASE_URL}/v1/messages"
elif [[ "$ANTHROPIC_BASE_URL" == *"/v1/chat"* ]]; then
  API_FORMAT="openai"
  API_URL="$ANTHROPIC_BASE_URL"
else
  echo "ERROR: Cannot detect API format from URL."
  echo "URL must contain '/anthropic' (Anthropic format) or '/v1/chat' (OpenAI format)."
  echo "Current: $ANTHROPIC_BASE_URL"
  exit 1
fi
```

After Step 0, three variables are available for all subsequent steps:
- `$API_KEY` — resolved MiMo API key
- `$API_URL` — full endpoint URL
- `$API_FORMAT` — `"anthropic"` or `"openai"`

### Step 1: Detect image and auto-select mode

Detect image from user message by file path or URL with extensions:
`.jpg`, `.jpeg`, `.png`, `.gif`, `.webp`, `.bmp`

Auto-select mode based on context:

| Signal | Mode |
|---|---|
| User says "看看"/"describe"/"这是什么" | `describe` |
| Screenshot / user says "文字"/"OCR"/"提取" | `ocr` |
| File name contains "wireframe"/"mockup"/"design", or user says "UI"/"设计" | `ui-review` |
| User says "图表"/"graph"/"chart"/"数据" | `chart-data` |
| User says "找找"/"detect"/"identify"/"有什么" | `object-detect` |
| User provides two images and says "对比"/"compare"/"区别" | `compare` |
| User says "代码"/"code"/"实现"/"recreate" with a UI image | `code-gen` |
| User says "debug"/"调试"/"排查"/"测试连接" | `debug` |
| Ambiguous / no clear signal | `describe` |

### Step 2: Check file size

```bash
FILE_SIZE=$(stat -c%s "$IMAGE_PATH" 2>/dev/null || stat -f%z "$IMAGE_PATH")
if [ "$FILE_SIZE" -gt 10485760 ]; then
  echo "WARNING: File is $((FILE_SIZE/1048576))MB. Consider resizing to <10MB."
fi
```

### Step 3: Call MiMo API

Use Python `urllib` (standard library, zero dependencies) to call the API. This avoids shell command-line length limits that break large base64 payloads when using curl.

Write a Python script to a temp file, then execute it. The script reads the image, builds the payload, calls the API, and writes the response — all in one process, no temp files, no shell variable expansion.

```python
import urllib.request, json, base64, ssl, sys

IMAGE_PATH = sys.argv[1]
API_URL    = sys.argv[2]
API_KEY    = sys.argv[3]
API_FORMAT = sys.argv[4]  # "anthropic" or "openai"
PROMPT     = sys.argv[5]
MAX_TOKENS = int(sys.argv[6])

# Read and encode image
with open(IMAGE_PATH, "rb") as f:
    b64 = base64.b64encode(f.read()).decode()

media_type = "image/" + IMAGE_PATH.rsplit(".", 1)[-1].replace("jpg", "jpeg")

# Build content block based on API format
if API_FORMAT == "anthropic":
    image_block = {"type": "image", "source": {"type": "base64", "media_type": media_type, "data": b64}}
    token_key = "max_tokens"
    headers = {"api-key": API_KEY, "Content-Type": "application/json"}
else:
    image_block = {"type": "image_url", "image_url": {"url": f"data:{media_type};base64,{b64}"}}
    token_key = "max_completion_tokens"
    headers = {"Authorization": f"Bearer {API_KEY}", "Content-Type": "application/json"}

payload = json.dumps({
    "model": "mimo-v2.5",
    token_key: MAX_TOKENS,
    "temperature": 0.7,
    "messages": [{"role": "user", "content": [image_block, {"type": "text", "text": PROMPT}]}]
}).encode()

req = urllib.request.Request(API_URL, data=payload, headers=headers)
resp = urllib.request.urlopen(req, context=ssl.create_default_context(), timeout=120)
result = json.loads(resp.read())

# Output response as JSON
print(json.dumps(result, ensure_ascii=False))
```

Invoke it like this:
```bash
python3 /tmp/mimo_call.py "$IMAGE_PATH" "$API_URL" "$API_KEY" "$API_FORMAT" "$PROMPT" "$MAX_TOKENS"
```

For **URL images** (not local files), replace the image content block:
- Anthropic: `{"type": "image", "source": {"type": "url", "url": "IMAGE_URL"}}`
- OpenAI: `{"type": "image_url", "image_url": {"url": "IMAGE_URL"}}`

For **multiple images** (up to 4), place all image blocks before the text block in the `content` array.

Extract the response text based on format:

| API_FORMAT | Extract from |
|---|---|
| `anthropic` | `response["content"][0]["text"]` |
| `openai` | `response["choices"][0]["message"]["content"]` |

### Step 3.5: Validate response

| Check | Anthropic | OpenAI |
|---|---|---|
| Success | HTTP 200 | HTTP 200 |
| Error field | `"error"` key present | `"error"` key present |
| Truncation | `stop_reason == "max_tokens"` | `finish_reason == "length"` |

If any check fails, report the error clearly and suggest: retry with smaller image, switch mode, or check credentials.

### Step 4: Present results

The Python script in Step 3 outputs the raw JSON response. Extract the text (already done by the script's format-aware logic) and format based on mode.

**Language rule:** Always output in the same language as the user's message. The templates below show the **structure** only — adapt all labels and content to the user's language.

Then format based on mode:

**describe:**
```markdown
## Image Description

**Subject:** ...
**Colors & Style:** ...
**Text:** ... (or "None")
**Details:** ...
**Composition:** ...
**Overall Impression:** ...
```

**ocr:**
```markdown
## Extracted Text

\```
[preserve original structure]
\```

Statistics: ~X lines, Y characters
```

**ui-review:**
```markdown
## UI Review

| Category | Finding | Suggestion |
|---|---|---|
| ✅ Strength | ... | — |
| ⚠️ Issue | ... | Specific fix |
| 🐛 Bug | ... | How to fix |

### Overall Score: X/10
```

**chart-data:**
```markdown
## Chart Data

**Title:** ...
**X-axis:** ... | **Y-axis:** ...

| Data Point | Value |
|---|---|
| ... | ... |

**Trend:** ...
```

**object-detect:**
```markdown
## Detected Elements

| # | Object | Location | Description |
|---|---|---|---|
| 1 | ... | top-left / center / bottom-right | ... |

Total: N elements
```

**compare:**
```markdown
## Image Comparison

| Aspect | Image 1 | Image 2 |
|---|---|---|
| Subject | ... | ... |
| Colors | ... | ... |
| Text | ... | ... |

### Key Differences
1. ...
2. ...

### Conclusion
...
```

**code-gen:**
```markdown
## Generated Code

### HTML + CSS

\```html
[code]
\```

### Notes
- Layout approach: ...
- Responsive considerations: ...
```

**debug:**
```markdown
## Debug Output

### Environment
- API Format: $API_FORMAT
- API URL: $API_URL
- API Key: `****XXXX` (masked)
- Model: mimo-v2.5
- Mode: <selected_mode>

### Request
\```bash
[curl command with -v, secrets masked]
\```

### Response
- HTTP Status: ...
- Latency: ...s

\```json
[full response body]
\```

### Diagnosis
- ✅/❌ Connection OK
- ✅/❌ Authentication OK
- ✅/❌ Response format OK
```

## Notes

- Uses Python `urllib` (standard library) for API calls — no external dependencies, no curl, no shell command-line length limits
- Supported formats: JPEG, PNG, GIF, WebP, BMP (SVG not supported)
- Images up to 10MB recommended; larger files will be flagged with a warning
- Multi-image: up to 4 images per request
- API format is auto-detected from `ANTHROPIC_BASE_URL` — no manual configuration needed
- Compatible with: Claude Code, OpenCode, MiMo Code, OpenClaw, Hermes, and any agent with Bash + Python
- Model: fixed to `mimo-v2.5`
- `temperature: 0` is used for OCR and chart-data to maximize accuracy
