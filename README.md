# VoiceScribe

在 Mac 上把说话、会议、视频变成文字和字幕。识别在本机完成，录音不会上传。

Local speech-to-text and subtitles for macOS. Recognition runs on your Mac; audio never leaves it.

**[⬇ 下载最新版 · Download](../../releases/latest)**　·　**[官网 · Website](https://voicescribe.mcslab.net)**

Apple Silicon · macOS 14+

> **关于源码**　VoiceScribe 仍在快速迭代，源码暂未公开，这个仓库目前用来发布版本、收集反馈。等功能和结构稳定下来，开放源码会是我们认真考虑的方向。如果你也期待这一天，欢迎点个 Star。
>
> **About the source**　VoiceScribe is still changing quickly, so the source isn't public yet; for now this repository hosts releases and feedback. Once things settle, opening it up is something we'll seriously consider. If you'd like to see that, a Star helps.

---

## 能做什么

- **实时转写**：边说边出文字。三种模式：
  - 麦克风：口述、采访、课堂
  - 电脑声音：视频、网课、播客
  - 会议：麦克风 + 电脑声音，「我」和「对方」分两轨识别，自动去掉扬声器漏进麦克风的回声
- **实时字幕**：置顶小窗，看视频、开会时随时显示字幕；可只转录不录音，也可实时翻译成另一种语言
- **转写文件**：视频、音频、语音备忘录，拖进来就行
- **批量转写**：一次选多个文件或整个文件夹，排队处理，显示剩余时间；转过的自动跳过
- **说话人区分**：自动分出谁在说话，可指定人数、改名字
- **回放校对**：点一句就播放那一句，可调速
- **翻译**：支持双语字幕
- **AI 润色**（可选）：去口头禅、改错字、补标点
- **导出**：TXT / SRT / VTT / LRC / ASS / JSON
- 识别语言：中文、English、粤语、日本語，或自动识别
- 界面：中文 / English

## 安装

1. 在 [Releases](../../releases/latest) 下载 `VoiceScribe-x.y.z.pkg`，双击安装。
2. 第一次打开时，macOS 会提示「无法验证开发者」：打开 **系统设置 › 隐私与安全性**，在底部点 **仍要打开**。
3. 首次启动会下载识别模型（约 3.7–6.5 GB），界面上有进度。下载完即可使用。
4. 按提示允许 **麦克风** 和 **录制电脑声音** 权限。

之后的版本在 App 内自动更新（设置 › 通用 › 更新）。

**系统要求**：Apple Silicon（M1 及以后）· macOS 14 及以上 · 建议 16 GB 内存

## 使用

### 录音转写

选择模式（麦克风 / 电脑声音 / 会议），按 ⌘R 开始。录音和文字稿自动保存到 `文稿/VoiceScribe`。

### 转写文件

按 ⌘O 选文件，⌘⇧O 导入语音备忘录，⌘⇧B 批量转写。批量转写的文字稿和字幕存到你指定的文件夹。

mkv、webm 等格式需要先安装 [ffmpeg](https://formulae.brew.sh/formula/ffmpeg)（`brew install ffmpeg`）。

### 提高准确率

- 在 **设置 › 通用 › 热词** 里填人名、术语，用逗号分隔
- 识别模型可选 **1.7B（高精度）** 或 **0.6B（省资源）**
- 知道是什么语言时，手动选语言比自动识别更准

### 翻译

在 **设置 › 翻译** 里选服务：

| 服务 | 说明 |
| --- | --- |
| Google | 免费，无需配置 |
| DeepL | 填 API Key（以 `:fx` 结尾的是免费版） |
| OpenAI 兼容接口 | 内置 OpenAI、DeepSeek、通义千问、Ollama、LM Studio；也可自定义 |

API Key 存在系统钥匙串中。导出字幕时可选原文、译文或双语。

在中国大陆，Google 翻译无法使用，请按 [翻译服务配置教程](docs/translation.md) 改用智谱（免费）、DeepSeek、通义千问等国内服务。

### AI 润色

默认关闭。开启后可选：

- **本地模型**：Qwen3-4B，约 2.3 GB，开启后才下载，完全离线
- **API**：和翻译共用同一个接口

### 快捷键

| 操作 | 快捷键 |
| --- | --- |
| 开始 / 停止录音 | ⌘R |
| 回放 | ⌘⇧P |
| 打开文件 | ⌘O |
| 导入语音备忘录 | ⌘⇧O |
| 批量转写 | ⌘⇧B |
| 导出 | ⌘E |
| 翻译 | ⌘⇧T |
| 复制全文 | ⌘⇧C |

### 导出格式

| 格式 | 用途 |
| --- | --- |
| TXT | 分段，带时间和说话人，适合阅读 |
| TXT（逐句） | 每句一行，带时间 |
| SRT / VTT | 通用视频字幕 |
| LRC | 歌词格式 |
| ASS | 带样式的字幕 |
| JSON | 完整数据，供程序处理 |

自动保存的只有录音和 TXT，其他格式按 ⌘E 导出。

## 隐私

- 语音识别、说话人区分全部在本机完成，录音不会上传。
- 只有你主动使用 **翻译** 或 **API 润色** 时，文字（不是音频）会发送到你选择的服务。使用本地润色或 Ollama / LM Studio 时不会离开本机。

## 常见问题

**打不开，提示无法验证开发者**
系统设置 › 隐私与安全性，底部点「仍要打开」。只需一次。

**录不到电脑声音 / 麦克风没反应**
系统设置 › 隐私与安全性 › 麦克风 / 录屏与系统录音，确认 VoiceScribe 已开启，然后重启 App。

**模型下载失败或很慢**
检查网络后重启 App，会重新开始下载。

**某些视频格式打不开**
安装 ffmpeg：`brew install ffmpeg`。

**遇到问题**
在 [Issues](../../issues) 反馈，附上日志：设置 › 通用 › 查看后台日志。

---

## English

**[Download the latest release](../../releases/latest)** · Apple silicon · macOS 14+

- Live transcription from microphone, system audio, or both (meetings, recorded as two tracks with echo cancellation)
- Floating live captions, with optional live translation
- Transcribe video/audio files and Voice Memos, one at a time or in batches
- Speaker labels, click-to-play review, translation (Google, DeepL, OpenAI-compatible), optional AI cleanup
- Export TXT / SRT / VTT / LRC / ASS / JSON
- Languages: Chinese, English, Cantonese, Japanese, or auto-detect

**Install**: open the `.pkg`. On first launch macOS says it can't verify the developer: go to System Settings › Privacy & Security and click "Open Anyway". The app downloads 3.7–6.5 GB of speech models on first run, then updates itself.

**Privacy**: speech recognition runs locally. Text is sent out only when you use translation or API-based cleanup.

---

## 技术说明

<details>
<summary>工作原理、文件位置、开源组件</summary>

**工作原理**

SwiftUI 界面负责采集音频，交给本机的 Python 后端（WebSocket）处理：Silero VAD 切分语音 → Qwen3-ASR 识别（MLX 推理）→ ForcedAligner 对齐时间 → CAM++ 区分说话人。文件解码用 AVFoundation，不支持的格式交给 ffmpeg。

**文件位置**

| 内容 | 位置 |
| --- | --- |
| 录音与文字稿 | `~/Documents/VoiceScribe` |
| 后台日志 | `~/Library/Logs/VoiceScribe/backend.log` |
| API Key | 系统钥匙串 |

识别模型不打进安装包，首次启动下载。本地润色模型闲置 3 分钟后释放内存，可在设置里删除。

**开源组件**

| 组件 | 用途 | 许可 |
| --- | --- | --- |
| Qwen3-ASR · ForcedAligner | 语音识别 | Apache-2.0 |
| MLX · mlx-qwen3-asr | 推理 | MIT |
| Silero VAD | 语音检测 | MIT |
| CAM++ · sherpa-onnx | 说话人区分 | Apache-2.0 |
| Qwen3-4B-Instruct | 本地润色（可选） | Apache-2.0 |

</details>

© 2026 Michael Chen
