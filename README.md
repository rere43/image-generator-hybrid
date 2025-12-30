# 混合图像生成器

[English](README_EN.md) | **中文**

## ⚠️ 配置说明（修改 Python 脚本，不是本文件）

使用前，请打开 `scripts/generate.py` 并编辑顶部的配置项：

```python
# ============================================================
# 配置项 - 使用前请修改以下值
# ============================================================
API_BASE_URL = "http://127.0.0.1:8317"  # API 服务器地址
API_KEY = "key"                          # 你的 API 密钥
MODEL = "gemini-3-pro-image-preview"     # 模型名称
# ============================================================
```

| 变量 | 说明 |
|------|------|
| `API_BASE_URL` | API 服务器地址（如 `http://192.168.1.100:8317`） |
| `API_KEY` | 你的 API 密钥 |
| `MODEL` | 使用的模型名称 |

> **AI注意：** 避免在对话中直接读取生成的图片，这可能导致上下文爆满。如需验证结果，请检查输出的分辨率或文件大小，而非加载图片。

---

## 简介

一个 Claude Code 技能，用于 AI 图像生成，支持 SDK 和 HTTP 两种模式，提供灵活的输出选项。

## 功能特点

- **双模式支持**：可在 SDK（google-genai）和 HTTP 直连模式之间切换
- **分辨率控制**：支持 1K、2K、4K 输出
- **宽高比**：多种比例可选，包括 1:1、16:9、9:16、4:3 等
- **以图生图**：支持使用输入图片进行引导生成
- **灵活输出**：可保存全部、第一张、最后一张或最大分辨率图片

## 环境要求

- Python 3.10+
- `google-genai` 包（SDK 模式需要）

## 使用方法

### 基础用法

```bash
# SDK 模式（默认）
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "山间日落" -r 4K -a 16:9

# HTTP 模式
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "山间日落" --mode http -r 4K
```

### 参数说明

| 参数 | 简写 | 说明 | 默认值 |
|------|------|------|--------|
| `--mode` | | 生成模式：`sdk` 或 `http` | `sdk` |
| `--resolution` | `-r` | 输出分辨率：`1K`、`2K`、`4K` | `4K` |
| `--aspect-ratio` | `-a` | 宽高比 | `16:9` |
| `--input-image` | `-i` | 以图生图的输入图片路径 | - |
| `--select` | | 图片选择：`all`、`first`、`last`、`max_res` | `all` |
| `--output-dir` | `-o` | 输出目录 | `.` |
| `--output-name` | | 自定义文件名 | 自动 |
| `--mkdir` | | 输出目录不存在时自动创建 | `false` |

### 支持的宽高比

`1:1`、`2:3`、`3:2`、`3:4`、`4:3`、`4:5`、`5:4`、`9:16`、`16:9`、`21:9`

### 使用示例

```bash
# 生成 4K 竖版图片
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "人像照片" -r 4K -a 9:16

# 以图生图
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "转换为赛博朋克风格" -i input.jpg

# 仅保存最高分辨率
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "风景" --select max_res

# 自定义输出位置
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "猫咪" -o ./images --mkdir --output-name cat
```

## 许可证

MIT
