<picture><source media="(max-width: 767px) and (prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-ai-zh-phone-dark.webp"><source media="(max-width: 767px)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-ai-zh-phone-light.webp"><source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-ai-zh-dark.webp"><img src="https://raw.githubusercontent.com/wiki/LewisSwan24/resume-autofill/images/top-ai-zh-light.webp" width="880" alt="本机 AI。可选的写作帮手，只在你的电脑上跑。"></picture>

[English](Local-AI) · **简体中文**

AI 功能**全部可选**，默认不需要。字段识别和填写本身不用任何模型，靠词典、规则和站点适配器。

## 三层，从轻到重

| 层 | 是什么 | 需要什么 |
|---|---|---|
| 1. 本地检索 | 从你的简历和已有问答里找最相近的内容（BM25） | 什么都不用 |
| 2. Chrome 内置 AI | Chrome 自带的 Prompt API 模型 | Chrome 已下载内置模型 |
| 3. 本机 Ollama | 你自己电脑上运行的 Ollama | 安装 Ollama，并在设置里开启 |

在设置里三选一：「仅纯本地 BM25 记忆检索」只用第 1 层；「BM25 + Chrome 内置端侧 AI」用前两层；「启用本机回环 Ollama 服务」三层都用。前一层不够用时才往下一层走。Ollama 只能是 `http://127.0.0.1:11434` 或 `http://localhost:11434`，扩展的 CSP 也只放行这两个地址，填别的地址会被拒绝。

## 能做什么

- **开放问题起草**：“你为什么想加入我们”这类问题，在侧边栏生成一份草稿供你修改，不会自动写进表单。
- **按职位调整简历**：贴入职位描述，改写自我评价和经历要点。改写结果会经过“事实守卫”检查：草稿里出现简历没有的数字或年份，会被标出来，防止编造。
- **面试准备**：根据经历生成 STAR（情境、任务、行动、结果）提纲。

## 关掉它

在设置里选「仅纯本地 BM25 记忆检索」，就不会调用任何模型。不开启 Ollama 时，扩展不会访问网上或本机的任何地址。只有你自己发起同步时，才会直接连到你的另一台设备。
