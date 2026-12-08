# 配置翻译服务

默认的 Google 翻译在中国大陆无法使用。可以改用下面的国内服务，注册后填进 VoiceScribe 即可。

## 怎么填

1. 打开 **设置 › 翻译**，选 **OpenAI 兼容接口**
2. **快速填写** 选「自定义」（DeepSeek、通义千问可直接选）
3. 按下表填 **接口地址**、**模型名**，粘贴 **API Key**

API Key 存在系统钥匙串中，只发给你填写的服务。

## 国内服务

| 服务 | 接口地址 | 模型名 | 费用 | 获取 API Key |
| --- | --- | --- | --- | --- |
| **智谱**（推荐） | `https://open.bigmodel.cn/api/paas/v4` | `glm-4.7-flash` | 免费 | [bigmodel.cn](https://bigmodel.cn/usercenter/proj-mgmt/apikeys) |
| DeepSeek | `https://api.deepseek.com` | `deepseek-flash` | 按量付费，翻译一小时录音大约两三毛钱 | [platform.deepseek.com](https://platform.deepseek.com/) |
| 通义千问（阿里云百炼） | `https://dashscope.aliyuncs.com/compatible-mode/v1` | `qwen-plus` | 新用户每个模型约 100 万 Token 免费额度，90 天有效 | [百炼控制台](https://bailian.console.aliyun.com/model/settings/api-key) |
| 硅基流动 | `https://api.siliconflow.cn/v1` | 在[模型广场](https://cloud.siliconflow.cn/models)里选标「免费」的对话模型 | 部分模型免费，实名认证后可用 | [cloud.siliconflow.cn](https://cloud.siliconflow.cn/account/ak) |

- 智谱：在 bigmodel.cn 注册后，到「API Keys」新建一个。`glm-4.7-flash` 不收费，但请求速度有限制，偶尔会慢。
- DeepSeek：快速填写选「DeepSeek」后，把模型名改成 `deepseek-flash`。需要先在账户里充值少量余额。
- 硅基流动：免费模型名单经常变。选普通对话模型，不要选名字里带 R1、Z1、Thinking 的推理模型，它们会先输出一大段思考过程，翻译反而更慢。

## 其他选项

- **DeepL**：选 **DeepL**，填 API Key。免费版 Key 以 `:fx` 结尾，每月 50 万字符，注册需要信用卡。
- **本机模型**：装了 [Ollama](https://ollama.com) 或 [LM Studio](https://lmstudio.ai) 的，快速填写选对应项即可，文字不出本机，不需要 Key。

## 常见问题

**提示「翻译结果条数不一致，换个模型试试」**
模型没有按格式返回。换一个更大的模型，或换一家服务。

**实时翻译很慢**
先确认上面填的服务能正常翻译一段已保存的文字稿。智谱免费模型高峰期可能较慢，可换 DeepSeek。

**提示 401 或 Key 无效**
检查 Key 是否完整粘贴、接口地址和 Key 是否属于同一家服务。阿里云的 Key 要和地域对应（上面的地址是北京地域）。

费用和免费额度以各服务官网为准。

---

## Translation services (English)

Google Translate is not reachable from mainland China. In **Settings › Translate**, choose **OpenAI-compatible API**, set **Preset** to *Custom*, then enter the base URL, model and API key from the table above. Outside China, Google, DeepL, OpenAI and local Ollama / LM Studio work as before.
