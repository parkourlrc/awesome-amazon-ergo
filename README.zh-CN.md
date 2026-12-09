[English](README.md) | 简体中文

# Awesome Amazon Ergo

Amazon Ergo 资源清单：官方文档、部署路径、工具、基准测试和独立分析。Ergo 是 Amazon 在 2026 年 12 月 1 日发布的 1.1 万亿参数开放权重模型，主要面向软件工程和智能体工作流。

它是“开放权重”，不是“开源”：训练好的权重可以按 Amazon Ergo Open-Weights License 下载，但训练代码和数据没有公开。下面把厂商自报的基准数字单独标注，独立报道另列一节。仓库名用 `awesome-amazon-ergo`，是因为 `awesome-ergo` 已经被 Ergo 区块链占用。

所有链接在 2026 年 12 月 10 日核对过。

## 目录

- [推广](#推广)
- [Ergo 是什么](#ergo-是什么)
- [模型事实](#模型事实)
- [核心能力与限制](#核心能力与限制)
- [官方资源](#官方资源)
- [部署与推理](#部署与推理)
- [编程工具与集成](#编程工具与集成)
- [基准测试](#基准测试)
- [文章与评测](#文章与评测)
- [中文报道](#中文报道)
- [社区项目](#社区项目)
- [提示词与数据说明](#提示词与数据说明)
- [示例](#示例)
- [参与贡献](#参与贡献)
- [许可证](#许可证)

## 推广

[bestapi.fugue.pro](https://bestapi.fugue.pro) 是一个 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

[bestapi.fugue.pro](https://bestapi.fugue.pro) is an API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

本段为推广内容，不影响清单的收录标准。 / Promotional content. It does not affect the list's inclusion criteria.

第三方服务，使用前请自行确认可用性、密钥处理方式和计费规则。 / Third-party service. Check availability, key handling, and billing terms before use.

## Ergo 是什么

Amazon Ergo 是 Amazon Frontier Model Research 做的纯文本混合专家模型，目标场景是软件工程和智能体任务。它适合长任务：读仓库、规划改动、调用工具、执行命令、检查结果，再继续迭代。

目前有两种用法：

- 在 Amazon Bedrock 上按量调用，也可以通过 Kiro、Codex、OpenCode，以及配 LiteLLM 代理的 Claude Code 接入。
- 从 Hugging Face 下载权重，用 vLLM 或 SGLang 在数据中心 GPU 上自托管。

Ergo 不是 Nova 的升级版，也不是通用多模态模型。这一版重点放在编程和智能体执行；Amazon 自己的模型卡也写明，通用知识和科学推理是相对弱项。

## 模型事实

| 项目 | 内容 |
| --- | --- |
| 开发者 | Amazon Frontier Model Research（FMR） |
| 发布时间 | 2026 年 12 月 1 日 |
| 架构 | 混合专家 Transformer；按 vLLM 发布文为 64 层（1 层 dense + 63 层 MoE） |
| 参数量 | 总参数 1.1T；每个 token 激活 55B |
| 专家 | 256 个路由专家，每个 token 激活 8 个，另有 1 个共享专家 |
| 上下文 | 1M token（1,048,576） |
| 最大输出 | 128K token（131,072） |
| 模态 | 文本输入、文本输出；这一版不支持图像或音频输入 |
| 知识截止 | Bedrock 模型卡写 2026 年 5 月；Hugging Face 模型卡写 2026 年 6 月 |
| 许可证 | Amazon Ergo Open-Weights License |
| Bedrock 价格 | 每百万 token 输入 $1、输出 $3；缓存输入 $0.03。美国跨区域为 $1.10 / $3.30 |
| 速度 | Bedrock + Trainium3 上 400+ 输出 token/秒；Turbo 限量预览 2,200 token/秒 |
| 权重体积 | MXFP4 626 GB；MXFP8 1.17 TB；BF16 2.22 TB |
| 自托管 | 需要数据中心 GPU；SGLang 配方用 4×GB300，vLLM 验证了 8×H200 和 8×B300 级系统 |
| 训练代码与数据 | 未公开 |

## 核心能力与限制

- **长程编程。** Amazon 把 Ergo 定位为能做新功能、重构和现代化改造、调试、测试、自动化多步工程任务的模型。
- **智能体执行。** 模型被训练成先规划、再调工具、检查自己的输出，然后继续执行直到任务完成。
- **大上下文。** 1M token 窗口面向大仓库、长 issue 和多步执行记录；128K 输出上限对生成补丁和测试日志很重要。
- **速度与成本。** Amazon 声称 Bedrock 上输出 400+ token/秒，价格 $1/$3 每百万 token。Turbo 模式 2,200 token/秒，仍是限量预览，价格未公布。
- **工具兼容。** Bedrock 文档写明 Claude Code 需要 LiteLLM 代理，另支持 Codex、Kiro、OpenCode。OpenRouter 上的模型 ID 是 `amazon/ergo-1.0`。
- **纯文本。** 这一版不能读截图、图表或图片；依赖视觉输入的工具不适用于 Ergo 1.0。
- **不是消费级硬件。** 最小的 MXFP4 权重也有 626 GB。本地跑需要多张数据中心 GPU、快速存储和足够的显存带宽。
- **开放权重不等于开源。** 许可证允许商用，但提供模型即服务（MaaS）且合并年营收超过 2,000 万美元时，需要和 Amazon 另签书面协议；也不得通过修改安全行为来绕过 Amazon 的对齐限制。
- **基准口径要小心。** 公开分数大多是 Amazon 自己跑的。发布时独立榜单覆盖有限。这些数字适合当“值得试”的信号，不适合直接当采购结论。
- **知识截止日期不一致。** Bedrock 模型卡写 2026 年 5 月，Hugging Face 模型卡写 2026 年 6 月。依赖这个日期前，先看当前模型卡。

## 官方资源

- [Amazon Ergo 发布公告](https://www.aboutamazon.com/amazon-ergo) — Amazon FMR 的发布文，含定位、架构、基准表和三个示例。
- [Amazon Ergo 产品页](https://aws.amazon.com/products/ergo/) — AWS 的产品概览，含规格、价格、支持的编程工具和部署 FAQ。
- [AWS 为更复杂的智能体做准备](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/) — re:Invent 发布文，交代 Ergo 在 AWS 智能体体系中的位置，以及速度和成本口径。
- [Amazon Bedrock 上的 Ergo](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) — AWS What's New，说明区域可用性、零数据留存和 SageMaker 微调。
- [Bedrock 模型卡：Amazon Ergo-1.0](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) — 模型 ID、支持的 API、价格、区域、配额和示例代码。
- [Ergo 许可证 FAQ](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html) — 商用条款、2,000 万美元 MaaS 门槛和安全修改限制。
- [在编程工具中使用 Ergo](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html) — AWS 的 Claude Code、Codex、Kiro、OpenCode 接入说明。
- [Hugging Face：Ergo（MXFP4）](https://huggingface.co/Amazon-FMR/Ergo) — 626 GB 主权重、模型卡、架构和自托管说明。
- [Hugging Face：Ergo-bf16](https://huggingface.co/Amazon-FMR/Ergo-bf16) — 2.22 TB BF16 权重，适合 Transformers 推理和微调。
- [Hugging Face：Ergo-mxfp8](https://huggingface.co/Amazon-FMR/Ergo-mxfp8) — 1.17 TB MXFP8 权重，适合更高精度推理。
- [Hugging Face：Ergo-dspark](https://huggingface.co/Amazon-FMR/Ergo-dspark) — 3B 投机解码草稿模型。
- [Hugging Face 合集：Amazon Ergo](https://huggingface.co/collections/Amazon-FMR/amazon-ergo) — 官方权重和草稿模型汇总。
- [Amazon Ergo 开放权重许可证](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md) — 完整许可证文本，商用部署前先读。
- [Amazon AI Samples](https://github.com/aws-samples/amazon-ai-samples) — Bedrock 模型卡引用的 AWS 示例代码库。
- [Amazon Bedrock 价格](https://aws.amazon.com/bedrock/pricing/) — Standard、Flex、Batch 的按 token 价格。
- [OpenRouter：amazon/ergo-1.0](https://openrouter.ai/amazon/ergo-1.0) — 多供应商托管 API、价格和可用性。
- [SGLang 对 Ergo 的 day-0 支持](https://www.sglang.io/blog/amazon-ergo-day0-support) — GB300、B300、GB200、Vera Rubin 的启动配方，含 MXFP4 服务。
- [vLLM 对 Ergo 的 day-0 支持](https://blog.vllm.ai/2026/12/01/amazon-ergo.html) — 架构说明和 GB300、GB200、B300、8×H200 的验证配方。

## 部署与推理

- [AWS Builder Center：Amazon Ergo](https://builder.aws.com/content/3MzA629kZYIj2ngCggYqxRPd11k/amazon-ergo) — 社区作者写的 EC2 + vLLM 自托管教程，含存储和成本控制；不是 AWS 官方产品文档。
- [spark-ergo](https://github.com/mjjjjaazing/spark-ergo) — 在四台 DGX Spark 上通过 RoCE 跑 Ergo 的实验性 vLLM + EXL3 方案。
- [AMD MI350X 上的 Ergo](https://github.com/andyluo7/ergo) — ROCm 移植，含 AITER MXFP4 MoE 补丁、构建脚本和基准记录。
- [looped-ergo](https://github.com/jasontitus/looped-ergo) — 面向 Ergo 的 recurrent-depth vLLM 插件。
- [Amazon Ergo Desktop](https://github.com/Amazon-Ergo/amazon-ergo-1.0) — 连接 Bedrock 或本地端点的跨平台聊天/编程客户端；社区项目，不是 Amazon 官方发布。

## 编程工具与集成

- **Amazon Bedrock** — 托管推理，支持 Converse、Chat Completions、Responses 和 InvokeModel；模型 ID 为 `amazon.ergo-1.0`、`us.amazon.ergo-1.0`、`global.amazon.ergo-1.0`。
- **Kiro** — AWS 的编程工具，模型列表里有 Ergo。
- **Codex 和 OpenCode** — Bedrock 文档写明两者都支持。
- **Claude Code** — 通过 LiteLLM 代理接入，不是原生直连。
- **OpenRouter** — OpenAI 兼容端点，模型 slug 为 `amazon/ergo-1.0`。
- **vLLM 和 SGLang** — 下载权重后的原生 day-0 推理路径。

## 基准测试

下面是 Amazon 公布的数字。大部分是厂商自己跑的；Amazon 表格里少数格子来自独立榜单。这张表是摘要，不是复现实验。

| 基准 | Ergo | 数字含义 |
| --- | --- | --- |
| DeepSWE（pass@1） | 74.2 | Amazon 称低于 Kimi K3.1 Pro 的 77.9，高于 Claude Opus 5.5 的 71.3。 |
| FrontierSWE v2 | 31.5 | Amazon 称在其比较的开放权重模型中排第一。 |
| Terminal-Bench 4.0（pass@1） | 46.2 | Amazon 称低于 Kimi K3.1 Pro 的 63.3。 |
| ProgramBench（almost resolved） | 23.5 | Amazon 称略低于 Kimi K3.1 Pro 的 24.1，明显低于闭源模型。 |
| FMR-Bench AI SWE（pass@1） | 65.4 | Amazon 内部留出工程任务集；Amazon 比较中的开放权重最高分。 |
| FMR-Bench Ultra Long Horizon（pass@1） | 20.5 | Amazon 内部长任务集；开放权重最高，但远低于 Claude Fable 5.2 的 72.6。 |
| FMR-Bench Code Quality（rubric） | 32.1 | Amazon 内部代码质量评分；其比较中的开放权重最高分。 |
| Terminal-Bench Science 0.1（pass@1） | 21.3 | 明显短板；Amazon 模型卡说这一版优先编程和智能体，不优先通用科学推理。 |

## 文章与评测

- [InfoQ：Amazon 发布 1.1T 参数开放权重智能体模型 Ergo](https://www.infoq.com/news/2026/12/amazon-ergo/) — 独立简报，覆盖架构、基准和许可证争议。
- [DataCamp：Amazon Ergo 的功能、基准、价格和接入](https://www.datacamp.com/blog/amazon-ergo) — 详细对比厂商自报分数和闭源前沿模型的差距。
- [SFEIR：面向智能体的开放权重 Ergo](https://www.sfeir.com/articles/amazon-ergo-open-weights-agents-licence/) — 法语分析，讲许可证、部署路径和基准口径。
- [AI/TLDR：Amazon Ergo](https://ai-tldr.dev/models/amazon-ergo/) — 模型资料页，含规格、基准表和一手来源链接。
- [AI Wiki：Amazon Ergo](https://aiwiki.ai/wiki/amazon_ergo) — 独立百科条目，含许可证、基准结果和第三方测试。
- [blog.eif.am：Amazon 为什么送出巨型模型](https://blog.eif.am/amazon-ergo-open-weight-model/) — 分析发布策略、定价、硬件要求和美中开放权重竞争。
- [ASCII.jp：Amazon 发布 Ergo](https://ascii.jp/en/elem/000/004/457/4457081/) — 日文科技媒体的英文报道，含规格、价格和许可证。
- [DEV：1.1 万亿参数开放权重模型，每百万 token 1 美元](https://dev.to/pmamidala/amazon-ergo-a-11-trillion-parameter-open-weights-model-at-1-per-million-tokens-3j4g) — 开发者视角，讲架构、部署路径和开放权重背后的硬件现实。
- [DEV：基准、价格和许可证](https://dev.to/axrisi/amazon-ergo-open-weights-model-benchmarks-price-and-license-dj4) — 专门拆 2,000 万美元 MaaS 条款和其他许可证条件。
- [e/acc：Amazon 发布 Ergo](https://e-acc.ai/items/yxsglb5reu9e7jztjepmc9fz9) — 中文分析的英文翻译，含价格对比和基准提醒。
- [36Kr：Amazon 的智能体全家桶](https://36kr.com/p/4094282029515267) — 中文报道，讲 Ergo、Trainium3SR 和 AWS 智能体生态。
- [财联社：Amazon 加码 AI 软硬件](https://m.cls.cn/detail/2550142) — 中文报道，讲 Ergo、Trainium3SR 和开放权重策略。
- [EET-China：一台为“干活”造的模型](https://www.eet-china.com/mp/a543569.html) — 中文分析，讲速度口径、基准强项和科学推理短板。

## 中文报道

上面三篇中文报道是最有用的入口。一手事实仍以 AWS 和 Hugging Face 的页面为准；部分中文文章直接转述厂商口径，没有独立测试。

## 社区项目

社区项目列在[部署与推理](#部署与推理)一节。Amazon 和本清单都没有审计过这些项目；使用前先看代码、许可证和硬件假设。

## 提示词与数据说明

- 官方没有发布训练数据或提示词库。自称“官方 Ergo 数据集/提示词包”的，先当未经验证。
- Amazon 模型卡建议 temperature 1.0、top_p 0.99。托管商的默认值可能不同。
- 编程智能体要给明确验收测试和验证循环。Ergo 面向长任务，不是一次性问答。
- Claude Code 需要 LiteLLM 代理；Codex、Kiro、OpenCode 是 Bedrock 文档里的直接工具。
- 不要只看厂商基准。用你自己的仓库、工具和成本上限跑一小套任务。

## 示例

- **国际象棋。** Amazon 发布文展示了 Ergo 用单条提示写出带电脑对手的完整棋局。
- **黑洞渲染。** 同一篇发布文展示了单条提示生成的光线弯曲画面。
- **客服邮件分诊。** Amazon 还演示了把周末积压的客服邮件做分诊。

这些都是厂商演示，不是可复现基准。发布方没有公开 harness、随机种子或评测脚本。

## 参与贡献

提交 issue 或 PR 时给出链接、一句话说明价值，并注明是官方、合作方还是社区资源。不要加返利链接、SEO 落地页或未经验证的基准结论。修改模型事实必须给一手来源。

## 许可证

清单内容采用 [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/)。Amazon Ergo 权重和模型文档仍受 Amazon Ergo Open-Weights License 与 AWS 条款约束；本清单不授予模型权利。
