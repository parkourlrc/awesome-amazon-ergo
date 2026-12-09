English | [简体中文](README.zh-CN.md)

# Awesome Amazon Ergo

A curated list of official documentation, deployment paths, tools, benchmarks, and independent analysis for Amazon Ergo, Amazon's 1.1-trillion-parameter open-weight model for software engineering and agentic workflows.

Amazon Ergo was released on December 1, 2026. It is open-weight, not open source: the trained weights are downloadable under the Amazon Ergo Open-Weights License, but the training code and data are not released. Vendor benchmark claims are labeled as vendor claims; independent coverage is listed separately. The repository is named `awesome-amazon-ergo` because `awesome-ergo` already refers to the Ergo blockchain.

All links were checked on December 10, 2026.

## Contents

- [Promotion](#promotion)
- [What Ergo is](#what-ergo-is)
- [Model facts](#model-facts)
- [Core capabilities and limits](#core-capabilities-and-limits)
- [Official resources](#official-resources)
- [Deployment and serving](#deployment-and-serving)
- [Coding tools and integrations](#coding-tools-and-integrations)
- [Benchmarks](#benchmarks)
- [Articles and analysis](#articles-and-analysis)
- [Chinese coverage](#chinese-coverage)
- [Community projects](#community-projects)
- [Prompting and data notes](#prompting-and-data-notes)
- [Examples](#examples)
- [Contributing](#contributing)
- [License](#license)

## Promotion

[bestapi.fugue.pro](https://bestapi.fugue.pro) 是一个 AI API 中转站，服务方主打稳定、安全和低价，提供主流模型的统一接口，按量计费。

[bestapi.fugue.pro](https://bestapi.fugue.pro) is an API relay. The operator advertises it as stable, secure, and low-cost, with a unified endpoint for common models and usage-based billing.

本段为推广内容，不影响清单的收录标准。 / Promotional content. It does not affect the list's inclusion criteria.

第三方服务，使用前请自行确认可用性、密钥处理方式和计费规则。 / Third-party service. Check availability, key handling, and billing terms before use.

## What Ergo is

Amazon Ergo is a text-only mixture-of-experts model built by Amazon Frontier Model Research for software engineering and agentic work. It is positioned for long-running tasks: reading a repository, planning changes, calling tools, running commands, checking results, and iterating.

The model is available in two ways:

- As a managed model on Amazon Bedrock, including through Kiro, Codex, OpenCode, and Claude Code with a LiteLLM proxy.
- As downloadable weights on Hugging Face, served with vLLM or SGLang on datacenter GPUs.

Ergo is not a Nova upgrade and not a general-purpose multimodal model. Its release focuses on coding and agentic execution; Amazon's own model card warns that general knowledge and scientific reasoning are weaker areas.

## Model facts

| Item | Value |
| --- | --- |
| Developer | Amazon Frontier Model Research (FMR) |
| Release date | December 1, 2026 |
| Architecture | Mixture-of-experts transformer; 64 layers (1 dense + 63 MoE) per the vLLM launch post |
| Parameters | 1.1T total; 55B active per token |
| Experts | 256 routed experts, 8 active per token, plus 1 shared expert |
| Context window | 1M tokens (1,048,576) |
| Maximum output | 128K tokens (131,072) |
| Modality | Text input, text output; no image or audio input in this release |
| Knowledge cutoff | May 2026 in the Bedrock model card; June 2026 in the Hugging Face model card |
| License | Amazon Ergo Open-Weights License |
| Bedrock price | $1 input / $3 output per 1M tokens; $0.03 cached input. US cross-Region inference is $1.10 / $3.30 |
| Speed | 400+ output tokens per second on Bedrock with Trainium3; 2,200 tokens per second in Turbo limited preview |
| Weight sizes | MXFP4 626 GB; MXFP8 1.17 TB; BF16 2.22 TB |
| Self-hosting | Datacenter GPUs required; SGLang's launch recipe uses 4×GB300, while vLLM validates 8×H200 and 8×B300-class systems |
| Training code and data | Not released |

## Core capabilities and limits

- **Long-horizon coding.** Amazon positions Ergo for building features, refactoring and modernizing code, debugging, testing, and automating multi-step engineering work.
- **Agentic execution.** The model is trained to plan actions, call tools, inspect its own output, and continue until a task is complete.
- **Large context.** The 1M-token window is intended for large repositories, long issue threads, and multi-step traces. The 128K output limit matters for patch generation and test logs.
- **Speed and cost.** Amazon claims more than 400 output tokens per second on Bedrock and $1/$3 per million tokens. Turbo mode reaches 2,200 tokens per second in limited preview, with pricing still to be announced.
- **Harness support.** Bedrock documents Claude Code through a LiteLLM proxy, plus Codex, Kiro, and OpenCode. OpenRouter exposes the model as `amazon/ergo-1.0`.
- **Text only.** This release cannot read screenshots, diagrams, or images. Tools that depend on visual input are not applicable to Ergo 1.0.
- **Not consumer hardware.** The smallest checkpoint is 626 GB in MXFP4. Running it locally requires multiple datacenter GPUs, fast storage, and substantial memory bandwidth.
- **Open weights, not open source.** Commercial use is allowed under the Amazon Ergo Open-Weights License, but model-as-a-service providers above $20 million in combined annual revenue need a separate written agreement. The license also restricts modifying safety behavior to circumvent Amazon's alignment.
- **Benchmark caveat.** Most published scores are Amazon's own runs. Independent leaderboard coverage was limited at launch. Treat the numbers as a starting point for evaluation, not a procurement decision.
- **Knowledge cutoff discrepancy.** The Bedrock model card says May 2026; the Hugging Face card says June 2026. Check the current card before relying on either date.

## Official resources

- [Introducing Amazon Ergo](https://www.aboutamazon.com/amazon-ergo) — Amazon FMR's launch post with positioning, architecture, benchmark tables, and three worked examples.
- [Amazon Ergo product page](https://aws.amazon.com/products/ergo/) — AWS overview of specifications, pricing, supported coding tools, and deployment FAQs.
- [AWS builds for more ambitious agents](https://aws.amazon.com/blogs/aws/aws-builds-for-more-ambitious-agents/) — re:Invent announcement that places Ergo inside AWS's agent stack and states the speed and cost claims.
- [Amazon Ergo on Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-ergo-open-weight-foundation-model-amazon-bedrock/) — AWS What's New note covering regional availability, zero data retention, and SageMaker fine-tuning.
- [Bedrock model card: Amazon Ergo-1.0](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0.html) — model IDs, supported APIs, pricing, regional availability, quotas, and sample code.
- [Amazon Ergo license FAQ](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-license.html) — commercial-use terms, the $20 million MaaS threshold, and limits on safety modification.
- [Use Amazon Ergo-1.0 with coding tools](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-amazon-ergo-1-0-coding-tools.html) — AWS setup guide for Claude Code, Codex, Kiro, and OpenCode through Bedrock.
- [Hugging Face: Ergo (MXFP4)](https://huggingface.co/Amazon-FMR/Ergo) — the main 626 GB checkpoint, model card, architecture details, and self-hosting notes.
- [Hugging Face: Ergo-bf16](https://huggingface.co/Amazon-FMR/Ergo-bf16) — the 2.22 TB BF16 checkpoint for Transformers inference and fine-tuning.
- [Hugging Face: Ergo-mxfp8](https://huggingface.co/Amazon-FMR/Ergo-mxfp8) — the 1.17 TB MXFP8 checkpoint for higher-fidelity serving.
- [Hugging Face: Ergo-dspark](https://huggingface.co/Amazon-FMR/Ergo-dspark) — the 3B draft model used for speculative decoding.
- [Hugging Face collection: Amazon Ergo](https://huggingface.co/collections/Amazon-FMR/amazon-ergo) — all official checkpoints and the draft model in one place.
- [Amazon Ergo Open-Weights License](https://huggingface.co/Amazon-FMR/Ergo/blob/main/LICENSE.md) — the full license text; read it before commercial deployment.
- [Amazon AI Samples](https://github.com/aws-samples/amazon-ai-samples) — the AWS sample-code repository referenced by the Bedrock model card.
- [Amazon Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) — current per-token prices for Standard, Flex, and Batch tiers.
- [OpenRouter: amazon/ergo-1.0](https://openrouter.ai/amazon/ergo-1.0) — hosted API access with multiple providers, per-provider pricing, and availability data.
- [SGLang day-0 support for Amazon Ergo](https://www.sglang.io/blog/amazon-ergo-day0-support) — launch recipes for GB300, B300, GB200, and Vera Rubin, including MXFP4 serving.
- [vLLM day-0 support for Amazon Ergo](https://blog.vllm.ai/2026/12/01/amazon-ergo.html) — architecture notes and validated recipes for GB300, GB200, B300, and 8×H200.

## Deployment and serving

- [AWS Builder Center: Amazon Ergo](https://builder.aws.com/content/3MzA629kZYIj2ngCggYqxRPd11k/amazon-ergo) — community-written self-hosting walkthrough covering EC2, vLLM, storage sizing, and cost controls; not an AWS product document.
- [spark-ergo](https://github.com/mjjjjaazing/spark-ergo) — experimental vLLM + EXL3 stack for running Ergo on four DGX Spark nodes over RoCE.
- [Ergo on AMD MI350X](https://github.com/andyluo7/ergo) — ROCm port with AITER MXFP4 MoE patches, build scripts, and benchmark notes.
- [looped-ergo](https://github.com/jasontitus/looped-ergo) — vLLM plugin for recurrent-depth experiments on Ergo.
- [Amazon Ergo Desktop](https://github.com/Amazon-Ergo/amazon-ergo-1.0) — cross-platform chat and coding client for Bedrock or local endpoints; community project, not an Amazon release.

## Coding tools and integrations

- **Amazon Bedrock** — managed inference with Converse, Chat Completions, Responses, and InvokeModel APIs; model IDs are `amazon.ergo-1.0`, `us.amazon.ergo-1.0`, and `global.amazon.ergo-1.0`.
- **Kiro** — AWS's coding tool lists Ergo as an available model.
- **Codex and OpenCode** — Bedrock documents both as supported harnesses.
- **Claude Code** — supported through a LiteLLM proxy, not a direct native connection.
- **OpenRouter** — OpenAI-compatible endpoint with the model slug `amazon/ergo-1.0`.
- **vLLM and SGLang** — native day-0 serving paths for the downloaded weights.

## Benchmarks

Amazon reports the following numbers. Most are vendor runs; some cells in Amazon's table come from independently run leaderboards. The table is a summary, not a reproduction.

| Benchmark | Ergo | What the number means |
| --- | --- | --- |
| DeepSWE (pass@1) | 74.2 | Amazon says this is behind Kimi K3.1 Pro at 77.9 and ahead of Claude Opus 5.5 at 71.3. |
| FrontierSWE v2 | 31.5 | Amazon says Ergo ranks first among the open-weight models it compared. |
| Terminal-Bench 4.0 (pass@1) | 46.2 | Amazon says this is behind Kimi K3.1 Pro at 63.3. |
| ProgramBench (almost resolved) | 23.5 | Amazon says this is slightly behind Kimi K3.1 Pro at 24.1 and well behind closed models. |
| FMR-Bench AI SWE (pass@1) | 65.4 | Amazon's internal held-out engineering set; best open-weight score in Amazon's comparison. |
| FMR-Bench Ultra Long Horizon (pass@1) | 20.5 | Amazon's internal long-horizon set; best open-weight score, but far behind Claude Fable 5.2 at 72.6. |
| FMR-Bench Code Quality (rubric) | 32.1 | Amazon's internal code-quality rubric; best open-weight score in its comparison. |
| Terminal-Bench Science 0.1 (pass@1) | 21.3 | A weak spot; Amazon's model card says the release prioritizes coding and agentic work over general science reasoning. |

## Articles and analysis

- [InfoQ: Amazon Releases Ergo, a 1.1T-Parameter Open-Weight Agentic Model](https://www.infoq.com/news/2026/12/amazon-ergo/) — concise independent write-up covering the architecture, benchmarks, and license criticism.
- [DataCamp: Amazon Ergo — features, benchmarks, pricing, and access](https://www.datacamp.com/blog/amazon-ergo) — detailed comparison of vendor-reported scores and the gap to closed frontier models.
- [SFEIR: Amazon Ergo, open weights for agents](https://www.sfeir.com/articles/amazon-ergo-open-weights-agents-licence/) — French analysis of the license, deployment paths, and benchmark caveats.
- [AI/TLDR: Amazon Ergo](https://ai-tldr.dev/models/amazon-ergo/) — model reference page with specifications, benchmark table, and links to primary sources.
- [AI Wiki: Amazon Ergo](https://aiwiki.ai/wiki/amazon_ergo) — independent wiki entry covering the license, benchmark results, and third-party tests.
- [blog.eif.am: Why Amazon gave away a giant AI](https://blog.eif.am/amazon-ergo-open-weight-model/) — analysis of the release strategy, pricing, hardware requirements, and US-China open-weight competition.
- [ASCII.jp: Amazon announces Ergo](https://ascii.jp/en/elem/000/004/457/4457081/) — English-language Japanese tech coverage with specifications, pricing, and license details.
- [DEV: A 1.1 trillion parameter open-weights model at $1 per million tokens](https://dev.to/pmamidala/amazon-ergo-a-11-trillion-parameter-open-weights-model-at-1-per-million-tokens-3j4g) — developer overview of architecture, serving paths, and the hardware reality behind open weights.
- [DEV: Benchmarks, price, and license](https://dev.to/axrisi/amazon-ergo-open-weights-model-benchmarks-price-and-license-dj4) — focused breakdown of the $20 million MaaS clause and other license terms.
- [e/acc: Amazon releases Ergo](https://e-acc.ai/items/yxsglb5reu9e7jztjepmc9fz9) — English translation of a Chinese analysis with pricing comparisons and benchmark caveats.
- [36Kr: Amazon's agent stack](https://36kr.com/p/4094282029515267) — Chinese report on Ergo's launch, Trainium3SR, and AWS's broader agent ecosystem.
- [Cailian Press: Amazon adds AI software and hardware](https://m.cls.cn/detail/2550142) — Chinese coverage of Ergo, Trainium3SR, and the open-weight strategy.
- [EET-China: A model built to do work](https://www.eet-china.com/mp/a543569.html) — Chinese analysis of the speed claims, benchmark strengths, and science-reasoning gaps.

## Chinese coverage

The three Chinese-language pieces above are the most useful starting points. For primary facts, use Amazon's Chinese-language developer account or the official English pages; some Chinese articles repeat vendor claims without independent testing.

## Community projects

Community work is listed under [Deployment and serving](#deployment-and-serving). These projects are not audited by Amazon or by this list; check the code, license, and hardware assumptions before use.

## Prompting and data notes

- No official training dataset or prompt library is published. Treat datasets or prompt packs marketed as "official Ergo" as unverified.
- Amazon's model card recommends temperature 1.0 and top_p 0.99. Hosted providers may use different defaults.
- For coding agents, give explicit acceptance tests and a verification loop. Ergo is positioned for long tasks, not one-shot answers.
- Claude Code requires a LiteLLM proxy. Codex, Kiro, and OpenCode are documented as direct Bedrock harnesses.
- Do not use vendor benchmark numbers as the only procurement signal. Run a small task set with your own repository, tools, and cost limits.

## Examples

- **Chess game.** Amazon's launch post shows Ergo writing a complete chess game with a computer opponent from a single prompt.
- **Black hole render.** The same post shows a starlight-bending render produced from a single prompt.
- **Email triage.** Amazon also demonstrates a weekend's worth of customer-support email being triaged.

These are vendor demos, not reproducible benchmarks. No harness, seed, or evaluation script is published with them.

## Contributing

Open an issue or pull request with the URL, one sentence on why it matters, and whether the resource is official, partner, or community. Do not add affiliate links, SEO landing pages, or unverified benchmark claims. For changes to model facts, cite a primary source.

## License

List content is released under [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/). Amazon Ergo weights and model documentation remain under the Amazon Ergo Open-Weights License and AWS terms. This list does not grant rights to the model.
