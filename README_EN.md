# Image Generator Hybrid

**English** | [中文](README.md)

## ⚠️ Configuration (Edit Python Script, NOT This File)

Before using, open `scripts/generate.py` and edit the configuration at the top:

```python
# ============================================================
# Configuration - Edit these values before use
# ============================================================
API_BASE_URL = "http://127.0.0.1:8317"  # API server address
API_KEY = "key"                          # Your API key
MODEL = "gemini-3-pro-image-preview"     # Model name
# ============================================================
```

| Variable | Description |
|----------|-------------|
| `API_BASE_URL` | Your API server address (e.g., `http://192.168.1.100:8317`) |
| `API_KEY` | Your API key |
| `MODEL` | Model name to use |

> **Note for AI:** Avoid reading generated images directly in conversation as this may overflow context. To verify results, check the output resolution or file size instead of loading the image.

---

## Introduction

A Claude Code skill for AI image generation, supporting both SDK and HTTP modes with flexible output options.

## Features

- **Dual Mode**: Switch between SDK (google-genai) and HTTP direct connection
- **Resolution Control**: Support 1K, 2K, 4K output
- **Aspect Ratio**: Multiple ratios including 1:1, 16:9, 9:16, 4:3, etc.
- **Image-to-Image**: Use input images for guided generation
- **Flexible Output**: Save all, first, last, or max resolution image

## Requirements

- Python 3.10+
- `google-genai` package (for SDK mode)

## Usage

### Basic Usage

```bash
# SDK mode (default)
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "A sunset over mountains" -r 4K -a 16:9

# HTTP mode
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "A sunset over mountains" --mode http -r 4K
```

### Parameters

| Parameter | Short | Description | Default |
|-----------|-------|-------------|---------|
| `--mode` | | Generation mode: `sdk` or `http` | `sdk` |
| `--resolution` | `-r` | Output resolution: `1K`, `2K`, `4K` | `4K` |
| `--aspect-ratio` | `-a` | Aspect ratio | `16:9` |
| `--input-image` | `-i` | Input image path for image-to-image | - |
| `--select` | | Image selection: `all`, `first`, `last`, `max_res` | `all` |
| `--output-dir` | `-o` | Output directory | `.` |
| `--output-name` | | Custom filename | auto |
| `--mkdir` | | Create output directory if not exists | `false` |

### Aspect Ratios

`1:1`, `2:3`, `3:2`, `3:4`, `4:3`, `4:5`, `5:4`, `9:16`, `16:9`, `21:9`

### Examples

```bash
# Generate 4K portrait image
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "Portrait photo" -r 4K -a 9:16

# Image-to-image generation
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "Make it cyberpunk style" -i input.jpg

# Save only the highest resolution
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "Landscape" --select max_res

# Custom output location
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "Cat" -o ./images --mkdir --output-name cat
```

## License

MIT
