# 配置翻译服务

在 VoiceScribe 里打开 **设置 › 翻译** 选择翻译服务。默认的 Google 翻译在中国大陆无法使用，可以改用下面任意一种。

| 服务 | 费用 | 需要注册 | 适合 |
| --- | --- | --- | --- |
| [系统翻译](#系统翻译推荐) | 免费 | 不需要 | 大多数人，实时字幕最快 |
| [本地 AI 模型](#本地-ai-模型) | 免费 | 不需要 | 离线翻译文字稿，macOS 14 也能用 |
| [智谱](#智谱) | 免费 | 需要 | 想要更自然的译文 |
| [DeepSeek](#deepseek) | 很便宜 | 需要 | 同上，速度更稳定 |
| [通义千问](#通义千问阿里云百炼) | 新用户有免费额度 | 需要 | 已有阿里云账号 |
| [硅基流动](#硅基流动) | 部分模型免费 | 需要 | 备用 |

费用、免费额度和模型名会变，以各家官方文档为准，每节末尾附了链接。

## 系统翻译（推荐）

macOS 自带的翻译，在本机完成，不联网，不需要 Key。需要 macOS 15 及以上、VoiceScribe 0.3.5 及以上。

1. **设置 › 翻译** 选 **系统翻译（离线，免费）**
2. 第一次翻译某种语言时，系统会提示下载语言包，点 **下载**
3. 下载完成后即可离线使用。语言包可在 **系统设置 › 通用 › 语言与地区 › 翻译语言** 里管理

实时字幕使用系统翻译时，句子还没说完译文就会跟着出来。日常对话的译文和 Google 相近；口语、术语多的内容，下面的 AI 服务译得更自然。

## 本地 AI 模型

用润色的本地模型（Qwen3-4B，约 2.3 GB）翻译，不联网、不需要 Key。只翻译文字稿；选它时实时字幕自动用系统翻译（macOS 14 用 Google）。

1. **设置 › 润色** 下载本地模型（已经下载过就不用）
2. **设置 › 翻译** 选 **本地 AI 模型（离线）**，或者在翻译面板里直接选

译文口语化，适合做字幕；偶尔意译较多，重要内容请对照原文。

## 智谱

`glm-4.7-flash` 免费调用。

1. 在 [bigmodel.cn](https://bigmodel.cn) 注册并登录
2. 打开 [API Keys](https://bigmodel.cn/usercenter/proj-mgmt/apikeys)，新建一个 Key 并复制
3. **设置 › 翻译** 选 **OpenAI 兼容接口**，**快速填写** 选 **智谱（免费）**，粘贴 API Key

| 接口地址 | 模型名 |
| --- | --- |
| `https://open.bigmodel.cn/api/paas/v4` | `glm-4.7-flash` |

免费模型的请求速度有限制，高峰期偶尔会慢。

官方文档：[快速开始](https://docs.bigmodel.cn/cn/guide/start/quick-start) · [GLM-4.7-Flash](https://docs.bigmodel.cn/cn/guide/models/free/glm-4.7-flash) · [价格](https://docs.bigmodel.cn/cn/guide/start/pricing)

## DeepSeek

按量付费，翻译一小时录音大约两三毛钱。

1. 在 [platform.deepseek.com](https://platform.deepseek.com) 注册，充值少量余额
2. 在「API Keys」里新建一个 Key 并复制
3. **设置 › 翻译** 选 **OpenAI 兼容接口**，**快速填写** 选 **DeepSeek**，粘贴 API Key

| 接口地址 | 模型名 |
| --- | --- |
| `https://api.deepseek.com` | `deepseek-flash` |

官方文档：[快速开始](https://api-docs.deepseek.com/) · [模型与价格](https://api-docs.deepseek.com/quick_start/pricing)

## 通义千问（阿里云百炼）

新用户实名认证后，每个模型通常有 100 万 Token 免费额度，90 天有效。

1. 登录 [阿里云百炼](https://bailian.console.aliyun.com)，开通服务
2. 在 [API Key 管理](https://bailian.console.aliyun.com/model/settings/api-key) 新建一个 Key 并复制
3. **设置 › 翻译** 选 **OpenAI 兼容接口**，**快速填写** 选 **通义千问**，粘贴 API Key

| 接口地址 | 模型名 |
| --- | --- |
| `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` |

上面的地址属于北京地域，Key 也要在北京地域创建。剩余免费额度在控制台「模型用量 › 免费额度」查看。

官方文档：[OpenAI 兼容接口](https://help.aliyun.com/zh/model-studio/compatibility-of-openai-with-dashscope) · [模型列表](https://help.aliyun.com/zh/model-studio/getting-started/models) · [新人免费额度](https://help.aliyun.com/zh/model-studio/new-free-quota)

## 硅基流动

实名认证后可用平台上的免费模型，名单会变。

1. 在 [siliconflow.cn](https://siliconflow.cn) 注册并实名认证
2. 在 [API 密钥](https://cloud.siliconflow.cn/account/ak) 页新建一个 Key 并复制
3. 在 [模型广场](https://cloud.siliconflow.cn/models) 找一个标「免费」的对话模型，复制模型名
4. **设置 › 翻译** 选 **OpenAI 兼容接口**，**快速填写** 选 **自定义**，填入：

| 接口地址 | 模型名 |
| --- | --- |
| `https://api.siliconflow.cn/v1` | 第 3 步复制的模型名 |

不要选名字带 R1、Z1、Thinking 的推理模型：它们会先输出一大段思考过程，翻译更慢。

官方文档：[快速开始](https://docs.siliconflow.cn/cn/userguide/quickstart) · [价格](https://siliconflow.cn/pricing) · [限速说明](https://docs.siliconflow.cn/cn/userguide/faqs/rate-limit-and-upgradation)

## 其他

- **DeepL**：选 **DeepL**，填 API Key。免费版 Key 以 `:fx` 结尾，每月 50 万字符。[获取 Key](https://www.deepl.com/pro-api)
- **本机模型**：装了 [Ollama](https://ollama.com) 或 [LM Studio](https://lmstudio.ai) 的，**快速填写** 选对应项即可，不需要 Key，文字不出本机

API Key 存在系统钥匙串中，只发给你选择的服务。**AI 润色** 的 API 方式和翻译共用同一套设置。

## 常见问题

**提示「翻译结果条数不一致，换个模型试试」**
模型没有按要求的格式返回。换一个更大的模型，或换一家服务。

**提示 401 或 Key 无效**
检查 Key 是否完整、接口地址和 Key 是否属于同一家服务。阿里云的 Key 要和接口地址在同一地域。

**实时翻译没有出字**
先用同一个服务翻译一段已保存的文字稿，确认配置正确。连续 3 句翻译失败后，本次录音会停止实时翻译。

**系统翻译提示「没有响应」**
macOS 15 上需要打开主窗口或字幕窗口，系统才能翻译和弹出下载提示。

---

## Translation services (English)

Open **Settings › Translate** and pick a service.

- **System translation** (macOS 15+, VoiceScribe 0.3.5+): on-device and free, no key. The first time a language is used, macOS asks to download it.
- **Local AI model**: the built-in polish model (Qwen3-4B) translates saved transcripts offline; live captions then use system translation.
- **Google** works without setup outside mainland China. **DeepL** needs an API key.
- **OpenAI-compatible API**: choose a **Preset**, or *Custom* and enter a base URL, model and key. Services that work from mainland China are listed above with their base URL and model name; Ollama and LM Studio run on your Mac.
