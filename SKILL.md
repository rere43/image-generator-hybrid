---
name: image-generator-hybrid
description: 同时支持 SDK 与 HTTP 两种方式生成图片，可按需切换保存策略。
allowed-tools: Bash(python:*)
---

# Image Generator (Hybrid) Skill

一个脚本同时支持 SDK 与 HTTP 直连两种模式。

## 配置

- **API 端点**: `http://127.0.0.1:8317/v1beta/models/gemini-3-pro-image-preview:generateContent`
- **模型**: `gemini-3-pro-image-preview`
- **API Key**: `key`

可通过环境变量覆盖默认配置：
- `IMAGE_API_KEY`: API 密钥
- `IMAGE_MODEL`: 使用的模型名称
- `IMAGE_API_BASE_URL`: API 基础地址

## 参数

- `--mode`: `sdk|http`（默认 `sdk`）
- `-r/--resolution`: `1K|2K|4K`
- `-a/--aspect-ratio`: `1:1|2:3|3:2|3:4|4:3|4:5|5:4|9:16|16:9|21:9`
- `-i/--input-image`: 以图生图输入图片路径
- `--select`: `all|first|last|max_res`
  - `max_res` 会选择返回中“最大体积”的那张（通常是 4K）
- `-o/--output-dir`: 输出目录（默认当前目录）
- `--output-name`: 指定文件名（可选；若返回多张，自动追加 `_1/_2`）
- `--mkdir`: 当输出目录不存在时创建（默认 false）；否则回退到当前目录

## 使用

```bash
# SDK 模式（默认）
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "描述" -r 4K -a 16:9

# HTTP 模式（保存全部返回图片）
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "描述" --mode http -r 4K -a 1:1 --select all

# 仅保存最大尺寸
python ~/.claude/skills/image-generator-hybrid/scripts/generate.py "描述" --mode http -r 4K -a 1:1 --select max_res
```