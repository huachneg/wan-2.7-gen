# Wan 2.7 Agent Skill

English | [中文](./README.zh-CN.md)

Wan 2.7 Agent Skill wraps Alibaba Cloud Model Studio / DashScope Wan 2.7 image and video generation APIs behind one consistent command-line workflow.

It supports:

- Image generation and editing via `image-edit`
- Text-to-video via `text-to-video`
- Image-to-video, first/last frame generation, and video continuation via `image-to-video`
- Reference-driven video generation via `reference-to-video`
- Video editing and video style transfer via `video-edit`

The implementation is based on the official API documentation checked on 2026-04-06:

- [Wan image generation and editing API reference](https://help.aliyun.com/zh/model-studio/wan-image-generation-and-editing-api-reference)
- [Wan image-to-video API reference](https://help.aliyun.com/zh/model-studio/image-to-video-general-api-reference)
- [Wan reference-to-video API reference](https://help.aliyun.com/zh/model-studio/wan-video-to-video-api-reference)
- [Wan text-to-video API reference](https://help.aliyun.com/zh/model-studio/text-to-video-api-reference)
- [Wan video editing API reference](https://help.aliyun.com/zh/model-studio/wan-video-editing-api-reference)

## Installation

### Option 1: One-line install

```bash
npx skills add https://github.com/huachneg/wan-2.7-gen --skill wan-2.7-gen
```

### Option 2: Ask your AI agent to install it

Send this to your AI agent:

> Help me install the `wan-2.7-gen` Agent skill. Please:
>
> 1. Make sure `~/.claude/skills/` exists, creating it if needed.
> 2. Run `git clone https://github.com/huachneg/wan-2.7-gen.git ~/.claude/skills/wan-2.7-gen`.
> 3. Verify that the directory contains `SKILL.md`, `scripts/`, `references/`, and `evals/`.
> 4. Tell me when installation is complete.

If your agent uses a different skills or plugins directory, replace `~/.claude/skills/` with that agent's configured directory.

### Option 3: Manual install

```bash
mkdir -p ~/.claude/skills
git clone https://github.com/huachneg/wan-2.7-gen.git ~/.claude/skills/wan-2.7-gen
```

## Requirements

- Node.js 18+
- `ffprobe`, required when local image, audio, or video files are passed to video modes for preflight validation
- An Alibaba Cloud Model Studio / DashScope API key

Set the API key with a dedicated environment variable:

```bash
export WAN_27_GEN_DASHSCOPE_API_KEY="sk-xxxxxxxx"
```

The skill can also read configuration from:

- `~/.zhc-skills/wan-2.7-gen.env`
- A project-local `.env` file, but only for variables prefixed with `WAN_27_GEN_`

Example:

```bash
WAN_27_GEN_DASHSCOPE_API_KEY=sk-xxxxxxxx
WAN_27_GEN_REGION=cn
# WAN_27_GEN_BASE_URL=https://dashscope.aliyuncs.com
```

Optional variables:

```bash
WAN_27_GEN_BASE_URL=https://dashscope.aliyuncs.com
WAN_27_GEN_REGION=cn
```

`WAN_27_GEN_REGION` supports:

- `cn` -> `https://dashscope.aliyuncs.com`
- `intl` -> `https://dashscope-intl.aliyuncs.com`

The skill intentionally reads only `WAN_27_GEN_*` configuration and does not fall back to shared DashScope keys.

## Repository Layout

```text
wan-2.7-gen/
├── SKILL.md
├── README.md
├── README.zh-CN.md
├── .env.example
├── .gitignore
├── references/
│   └── api-summary.md
├── scripts/
│   └── main.mjs
└── evals/
    └── evals.json
```

## Command

```bash
node scripts/main.mjs --mode <mode> [options]
```

Available modes:

- `image-edit`
- `text-to-video`
- `image-to-video`
- `reference-to-video`
- `video-edit`
- `status`

Run help:

```bash
node scripts/main.mjs --help
```

Use `--dry-run` to inspect a payload without calling the API or uploading local assets.

## Local Asset Handling

Local files are handled differently depending on the mode:

- `image-edit`: local `--image` / `--base-image` files are converted to Base64 data URLs. Without images, the same mode performs text-to-image generation.
- `text-to-video`: local `--audio-url` files are supported.
- `image-to-video`: local `--first-frame`, `--last-frame`, `--first-clip`, and `--audio-url` files are supported.
- `reference-to-video`: local `--reference-image`, `--reference-video`, `--reference-voice`, and `--first-frame` files are supported.
- `video-edit`: local `--video` and `--reference-image` files are supported.

For video modes, the script validates local media with `ffprobe`, requests a temporary upload policy from DashScope, uploads the file to a temporary `oss://` URL, and adds `X-DashScope-OssResourceResolve: enable` when calling the generation API.

## Examples

### Text to image

```bash
node scripts/main.mjs \
  --mode image-edit \
  --prompt "A cinematic mountain spirit beast standing on a snowy peak, rich detail, cool color palette" \
  --size 2K \
  --output ./outputs/text2image.png
```

### Image editing

```bash
node scripts/main.mjs \
  --mode image-edit \
  --image ./assets/source.png \
  --prompt "Change the background to a seaside sunset while preserving the subject pose and composition" \
  --output ./outputs/edit.png
```

### Multi-image reference edit

```bash
node scripts/main.mjs \
  --mode image-edit \
  --image ./assets/model.png \
  --image ./assets/cloth.png \
  --prompt "Dress the person in the clothing from the second image while keeping the face and pose unchanged" \
  --n 2 \
  --output ./outputs/cloth-edit.png
```

### Sequential image generation

```bash
node scripts/main.mjs \
  --mode image-edit \
  --prompt "The same white fox walks from a morning valley to a moonlit lake, four continuous cinematic shots" \
  --enable-sequential true \
  --n 4 \
  --output ./outputs/fox-seq.png
```

### Text to video

```bash
node scripts/main.mjs \
  --mode text-to-video \
  --prompt "A small cat runs under moonlight, cinematic and realistic" \
  --resolution 1080P \
  --ratio 16:9 \
  --duration 5 \
  --output ./outputs/cat.mp4
```

### Image to video

```bash
node scripts/main.mjs \
  --mode image-to-video \
  --prompt "The person walks toward the camera and gently waves" \
  --first-frame ./assets/first.png \
  --duration 5 \
  --output ./outputs/i2v.mp4
```

### Video continuation

```bash
node scripts/main.mjs \
  --mode image-to-video \
  --prompt "Continue the forward camera move and stop at center stage" \
  --first-clip "https://example.com/clip.mp4" \
  --duration 10 \
  --output ./outputs/continue.mp4
```

### Reference to video

```bash
node scripts/main.mjs \
  --mode reference-to-video \
  --prompt "Image 1 and video 1 meet by the sea while the camera pushes forward smoothly" \
  --reference-image ./assets/role-a.png \
  --reference-video ./assets/role-b.mp4 \
  --ratio 16:9 \
  --duration 5 \
  --output ./outputs/r2v.mp4
```

### Video editing

```bash
node scripts/main.mjs \
  --mode video-edit \
  --video ./assets/source.mp4 \
  --prompt "Convert the entire scene into a clay animation style" \
  --resolution 720P \
  --output ./outputs/style-change.mp4
```

### Submit only

```bash
node scripts/main.mjs \
  --mode text-to-video \
  --prompt "A white fox crossing snowy ground" \
  --no-wait \
  --json
```

### Check task status

```bash
node scripts/main.mjs \
  --mode status \
  --task-id 0385dc79-5ff8-4d82-bcb6-xxxxxx \
  --json
```

## Common Options

| Option | Description |
| --- | --- |
| `--mode` | `image-edit`, `text-to-video`, `image-to-video`, `reference-to-video`, `video-edit`, or `status` |
| `--model` | Override the default model |
| `--prompt` | Main prompt |
| `--negative-prompt` | Negative prompt |
| `--output` | Local output path. Video defaults to `.mp4`; images default to `.png` |
| `--region` | `cn` or `intl` |
| `--base-url` | Override the DashScope base URL |
| `--wait` / `--no-wait` | Wait for task completion or submit only |
| `--poll-interval` | Poll interval in seconds, default `15` |
| `--timeout` | Timeout in seconds, default `1800` |
| `--resolution` | Video resolution, `720P` or `1080P` |
| `--size` | Image size, such as `1K`, `2K`, `4K`, or `WIDTH*HEIGHT` |
| `--ratio` | Video aspect ratio, `16:9`, `9:16`, `1:1`, `4:3`, or `3:4` |
| `--duration` | Video duration in seconds |
| `--prompt-extend` | `true` or `false` |
| `--watermark` | `true` or `false` |
| `--seed` | Random seed |
| `--json` | Print JSON output |
| `--dry-run` | Print the request payload without calling the API |

## Mode Notes

- `image-edit` supports text-to-image and 1-9 input images. `--n` defaults to `1`; normal mode supports `1-4`; sequential mode supports `1-12`.
- `image-to-video` supports only the official media combinations: first frame, first frame plus audio, first frame plus last frame, first frame plus last frame plus audio, first clip, and first clip plus last frame.
- `reference-to-video` requires at least one `--reference-image` or `--reference-video`; image and video references together cannot exceed five items. Pass `--ratio` explicitly when the target aspect ratio matters.
- `video-edit` requires one input video and accepts up to three reference images.
- Task result URLs are temporary. Download generated videos and images promptly after completion.

## API Mapping

- Image generation and editing: `POST /api/v1/services/aigc/image-generation/generation`
- Video submission: `POST /api/v1/services/aigc/video-generation/video-synthesis`
- Task query: `GET /api/v1/tasks/{task_id}`

For detailed fields, model IDs, and limits, see [references/api-summary.md](./references/api-summary.md).
