# Claude API 中转站横评（claude-opus-5-5）

> **本表由微澜维护，利益相关。** 微澜（Latentide）是表中的一家。竞品价格与微澜公开单价来自各家公开页面或无需登录的公开接口；微澜的人民币换算系数为本站按 [`/facts`](https://latentide.com/facts) 公开规则自行披露的核对日实付锁定汇率（不在公开接口提供查询）。如有错误请提 Issue，核实后 48 小时内更正。价格随时变动，以各家官网为准。

- 最后核对：**2027-01-01**（每周五更新）
- 网页版：[中文](https://latentide.com/compare/claude-api-relay) · [English](https://latentide.com/en/compare/claude-api-relay)
- 机器可读数据：[`data/claude-opus-5-5.json`](data/claude-opus-5-5.json)（`schema_version: 2`）；历次改动见提交记录

本表收录 13 家平台，其中 9 家有可核实的公开价格，6 家同时通过下述 Veridrop 验证规则。**9 家可核价平台中加权价最低为微澜 Latentide（本站，¥17.08/M，通过验证）；6 家[验证通过的平台](#只看验证通过按价格)中也是微澜 Latentide（本站）最低（¥17.08/M，可核价榜第 1），其次是灵眸AI（¥21.28/M）。** 未公开或无法核实价格的 4 家不参与排名。

[English summary below](#english)

## 口径

- 模型 `claude-opus-5-5`。官方价：输入 $4、输出 $20、缓存读 $0.2、缓存写 5 分钟 $5、1 小时 $8（[来源](https://platform.claude.com/docs/en/about-claude/pricing)），单位 USD / 1M tokens。
- **加权价** = (输入 × 30% + 输出 × 70%) × 换算系数 × (1 + 公开写明的充值手续费)。30/70 与[灵眸 README](https://github.com/LMU-AI/claude-api-relay-review) 的口径一致，方便对照。
- **币种与换算系数**：`billing: "cny"` 为直接人民币报价，换算系数为 `1`（表示不换汇，不是真实汇率）；`billing: "usd"` 或 `"usd_credit"` 按公开充值汇率换算，未公布汇率时用参考系数 ¥7.3/$。微澜公开单价见 [`/api/public/catalog`](https://latentide.com/api/public/catalog)，[`/facts`](https://latentide.com/facts) 公开支付宝充值规则（当日市场汇率上浮 2%，下单锁定），表中 `6.8089` 为本站自行披露的 2027-01-01 最近一笔已入账支付宝实付锁定汇率（该笔实付不在公开接口提供查询；JSON 中 `rate.source` 为 `null`，`rate.policy_source` 指向 `/facts`，未反推原始市场汇率，`market_cny_per_usd` 为 `null`）。
- **排序**：按可核实的最低公开按量分组加权价升序排列，不因模型别名或支持协议不同排除公开报价（目录字段、核对时状态及对照条目见[各家说明](#各家说明与来源)，不保证可用性）。第三方检测不改变价格排名。未公开或本次无法核价的列在表尾，价格与名次在 JSON 中为 `null`，不估算、不沿用历史价格。
- **验证标签**：对所有家用同一条规则。Veridrop 的 Claude 思维签名通过率低于 80%、或中位分低于 90、或检测次数少于 5 次，就标「⚠ 验证存疑」，并写出具体数字、Veridrop 链接和核对日期；没有 Veridrop 数据的标「未经第三方验证」，不算存疑。标签不改变价格排名。
- **Schema v2 说明（从 v1 迁移）**：v1 假定全部报价为美元且填写 `market_cny_per_usd`；v2 起以各平台 `billing`（`"usd"` / `"usd_credit"` / `"cny"` / `null`）标明报价币种，`billing: "cny"` 下沿用 `rate.cny_per_usd: 1` 字段名但仅作「不换汇」的换算系数；区分 `rate.source`（公开汇率接口/页面；参考系数与 `self_live` 下为 `null`）与 `rate.policy_source`（公开规则页）；允许无公开价格条目、无默认档条目、未确证原始市场价（`market_cny_per_usd`）及未开放/未标时长缓存字段为 `null`；当最低按量档与默认档使用不同型号 ID 时使用 `default_model_id`；当另列不同目录条目仅供对照而无默认档时记于可选 `alternate` 字段（不参与排名）。

## 价格

| # | 平台 | 第三方验证 | 最便宜分组 | 输入 / 输出（每百万 tokens） | 换算系数（依据） | 加权 ¥/M | 默认分组加权 ¥/M | 核对日期 |
|---|---|---|---|---|---|---|---|---|
| 1 | 微澜 Latentide（本站） | 通过（[Veridrop](https://veridrop.app/leaderboard/latentide.com)） | 唯一分组 | $0.66 / $3.3 | 6.8089（本站自行披露，支付宝实付锁定汇率） | 17.08 | 同左 | 2027-01-01 |
| 2 | [灵眸AI](https://api.lmuai.ai) | 通过（[Veridrop](https://veridrop.app/leaderboard/api.lmuai.ai)） | Claude-Pro 超值版 ×1.4 | ¥5.6 / ¥28 | 1（人民币直报，不换汇） | 21.28 | 36.48（Claude-MAX-高倍率分组(仅限CC) ×2.4） | 2027-01-01 |
| 3 | [laozhang.ai](https://api.laozhang.ai) | ⚠ 验证存疑：签名通过率 75%（8 次）· 中位分 95 · 17 次检测（[Veridrop](https://veridrop.app/leaderboard/api.laozhang.ai)，2027-01-01） | claude_code_saver | $2 / $10 | 7（对方公开接口配置） | 53.20 | 106.40（default） | 2027-01-01 |
| 4 | [apiyi](https://api.apiyi.com) | 通过（[Veridrop](https://veridrop.app/leaderboard/api.apiyi.com)） | ClaudeCodeReverse | $2 / $10 | 7（对方公开接口配置） | 53.20 | 106.40（default） | 2027-01-01 |
| 5 | [302.AI](https://302.ai) | 通过（[Veridrop](https://veridrop.app/leaderboard/api.302.ai)） | sale/claude-opus-5-5（限时 8.5 折） | $3.4 / $17 | 7.3（统一参考系数） | 94.32 | 110.96（claude-opus-5-5） | 2027-01-01 |
| 6 | [UplinkSwitch](https://uplinkswitch.ai) | 未经第三方验证 | claude-opus-5.5 | $4 / $20 | 7.3（统一参考系数） | 110.96 | 无默认档 | 2027-01-01 |
| 7 | [AiHubMix](https://aihubmix.com) | 通过（[Veridrop](https://veridrop.app/leaderboard/aihubmix.com)） | 唯一价格 | $4 / $20 | 7.3（统一参考系数） | 110.96 | 同左 | 2027-01-01 |
| 8 | [DMXAPI（企业站价格）](https://ssvip.dmxapi.com) | 通过（[Veridrop](https://veridrop.app/leaderboard/ssvip.dmxapi.com)） | ssvip 企业站 | $4 / $20 | 7.3（对方公开接口配置） | 110.96 | 同左 | 2027-01-01 |
| 9 | [OpenRouter](https://openrouter.ai) | ⚠ 验证存疑：签名通过率 83.3%（6 次）· 中位分 85 · 15 次检测（[Veridrop](https://veridrop.app/leaderboard/openrouter.ai)，2027-01-01） | 唯一价格 | $4 / $20 | 7.3（统一参考系数，含充值手续费 5.5%） | 117.06 | 同左 | 2027-01-01 |
| — | [PackyAPI](https://www.packyapi.com) | ⚠ 验证存疑：签名通过率 44.7%（103 次）· 中位分 82 · 172 次检测（[Veridrop](https://veridrop.app/leaderboard/www.packyapi.com)，2027-01-01） | — | 无可核价 | — | — | — | 2027-01-01 |
| — | [MartLLM](https://martllm.com) | 未经第三方验证 | — | 无可核价 | — | — | — | 2027-01-01 |
| — | [poloapi](https://poloapi.com) | 未经第三方验证 | — | 无可核价 | — | — | — | 2027-01-01 |
| — | [AICodeWith](https://api.aicodewith.com) | ⚠ 验证存疑：签名通过率 11.1%（9 次）· 中位分 79 · 13 次检测（[Veridrop](https://veridrop.app/leaderboard/api.aicodewith.com)，2027-01-01） | — | 无可核价 | — | — | — | 2027-01-01 |

缓存读写单价见 JSON 的 `cheapest.cache_*` 字段。各家单价与缓存价币种与其 `billing` 字段一致；未公开、未注明时长或当前关闭的缓存档位记为 `null`（微澜目录中的 1 小时缓存写 `$1.32` 为保留价、当前不可用，请求中的 1h TTL 统一归一为 5 分钟并按 `$0.83` 计费，不列作可用报价）。

## 只看验证通过（按价格）

下表仅保留价格可核且有 Veridrop 数据、通过上述规则的 6 家，按加权价重新排名。缺少检测数据不等于验证存疑。

| # | 平台 | 加权 ¥/M | Veridrop 中位分 | 检测次数 | Claude 签名通过率（次数） |
|---|---|---|---|---|---|
| 1 | 微澜 Latentide（本站） | 17.08 | 99 | 42 | 100%（37） |
| 2 | 灵眸AI | 21.28 | 93 | 148 | 96.2%（104） |
| 3 | apiyi | 53.20 | 96 | 37 | 80%（10） |
| 4 | 302.AI | 94.32 | 97 | 14 | 100%（9） |
| 5 | AiHubMix | 110.96 | 99 | 68 | 90%（40） |
| 6 | DMXAPI（企业站价格） | 110.96 | 99 | 7 | 100%（2） |

## 第三方检测（Veridrop）

数据来自 [veridrop.app](https://veridrop.app) 的公开排行页，按页面显示如实抄录；样本少的数字仅供参考。不参与价格排序；「验证标签」按上面口径里的规则给出。

| 平台 | Veridrop 中位分 | 检测次数 | Claude 签名通过率（次数） | 验证标签 | 检测页 |
|---|---|---|---|---|---|
| 微澜 Latentide（本站） | 99 | 42 | 100%（37） | 通过 | [查看](https://veridrop.app/leaderboard/latentide.com) |
| 灵眸AI | 93 | 148 | 96.2%（104） | 通过 | [查看](https://veridrop.app/leaderboard/api.lmuai.ai) |
| laozhang.ai | 95 | 17 | 75%（8） | ⚠ 验证存疑 | [查看](https://veridrop.app/leaderboard/api.laozhang.ai) |
| apiyi | 96 | 37 | 80%（10） | 通过 | [查看](https://veridrop.app/leaderboard/api.apiyi.com) |
| 302.AI | 97 | 14 | 100%（9） | 通过 | [查看](https://veridrop.app/leaderboard/api.302.ai) |
| UplinkSwitch | 暂无数据 | — | — | 未经第三方验证 | — |
| AiHubMix | 99 | 68 | 90%（40） | 通过 | [查看](https://veridrop.app/leaderboard/aihubmix.com) |
| DMXAPI（企业站价格） | 99 | 7 | 100%（2） | 通过 | [查看](https://veridrop.app/leaderboard/ssvip.dmxapi.com) |
| OpenRouter | 85 | 15 | 83.3%（6） | ⚠ 验证存疑 | [查看](https://veridrop.app/leaderboard/openrouter.ai) |
| PackyAPI | 82 | 172 | 44.7%（103） | ⚠ 验证存疑 | [查看](https://veridrop.app/leaderboard/www.packyapi.com) |
| MartLLM | 暂无数据 | — | — | 未经第三方验证 | — |
| poloapi | 暂无数据 | — | — | 未经第三方验证 | — |
| AICodeWith | 79 | 13 | 11.1%（9） | ⚠ 验证存疑 | [查看](https://veridrop.app/leaderboard/api.aicodewith.com) |

## 各家说明与来源

- **微澜 Latentide（本站）**（`claude-opus-5-5`）：公开单价见 /api/public/catalog 与 /models/claude-opus-5-5；/facts 公开支付宝充值规则（当日市场汇率上浮 2%，下单锁定）。表中换算系数 6.8089 为本站自行披露的 2027-01-01 最近一笔已入账支付宝实付锁定汇率（该笔实付不在公开接口提供查询；未反推当日原始市场汇率），每次核对更新。目录中的 1 小时缓存写（$1.32）为保留价、当前不可用，请求中的 1h TTL 统一归一为 5 分钟并按 $0.83 计费，本表不列作可用报价。 来源：[latentide.com/api/public/catalog](https://latentide.com/api/public/catalog) · [latentide.com/models/claude-opus-5-5](https://latentide.com/models/claude-opus-5-5) · [latentide.com/facts](https://latentide.com/facts)
- **灵眸AI**（`claude-opus-5-5`）：官网模型页直接列人民币价，换算系数 1 表示不换汇。旧 README 的 AWS ×1.2 未列出，最低按量组为 Claude-Pro 超值版 ×1.4（¥5.6 / ¥28，缓存读 ¥0.28）。模型页另列月卡价（如 Claude-PRO 月卡低至 ¥4.46 / ¥22.28 起、Claude-MAX 月卡 ¥7.94 / ¥39.71 起），属订阅套餐、不属按量计费，不参与排名。缓存写 ¥7 未标时长，不推定为 5 分钟或 1 小时。另列的周卡、月卡不属于按量计费，不参与排名。 来源：[api.lmuai.ai/models/anthropic/claude-opus-5-5](https://api.lmuai.ai/models/anthropic/claude-opus-5-5) · [api.lmuai.ai/claude](https://api.lmuai.ai/claude) · [github.com/LMU-AI/claude-api-relay-review](https://github.com/LMU-AI/claude-api-relay-review)
- **laozhang.ai**（`claude-opus-5-5`）：来源：[api.laozhang.ai/api/pricing](https://api.laozhang.ai/api/pricing) · [api.laozhang.ai/api/status](https://api.laozhang.ai/api/status) · [docs.laozhang.ai/en/models](https://docs.laozhang.ai/en/models)
- **apiyi**（`claude-opus-5-5`）：来源：[api.apiyi.com/api/pricing](https://api.apiyi.com/api/pricing) · [api.apiyi.com/api/status](https://api.apiyi.com/api/status)
- **302.AI**（排名型号 `sale/claude-opus-5-5`；默认档型号 `claude-opus-5-5`）：2027-01-01 复核：价格页及公开价格接口（/products/price）均列出限时 8.5 折型号 sale/claude-opus-5-5（$3.4 / $17，缓存读 $0.17，本表排名用）与标准型号 claude-opus-5-5（$4 / $20，缓存读 $0.2，对照档）；页面列缓存写 $4.25 / $5 但未标时长，不推定为 5 分钟或 1 小时。页面未公开人民币充值汇率，按统一参考系数 ¥7.3/$ 换算。 来源：[302.ai/pricing/](https://302.ai/pricing/) · [api.302.ai/products/price](https://api.302.ai/products/price) · [302.ai/product/detail/3169](https://302.ai/product/detail/3169)
- **UplinkSwitch**（排名型号 `claude-opus-5.5`；另列对照条目 `claude-opus-5-5`）：依「最低公开按量价」规则取公开目录中的 claude-opus-5.5（display_name: Claude Opus 5.5，单位 usd_per_million_tokens，$4.00 / $20.00，缓存读 $0.20，wire_formats: ["openai", "anthropic"]，availability: "ok"）。2026-12-25 曾列出的 $0.16 / $0.80 条目（当时 availability: "degraded"）在 2027-01-01 核对时已不在公开目录与价格页。同目录另有 claude-opus-5-5（wire_formats: ["anthropic", "openai"]，$4.00 / $20.00，缓存读 $0.20，availability: "ok"），记于 alternate 字段供对照、不参与排名。另列变体 claude-opus-5-5-max（display_name: Claude Opus 5.5 Max，wire_formats: ["openai"]，$3.50 / $3.50，缓存读 $0.35，availability: "ok"）与 claude-opus-5-5-uncensored、claude-opus-5.5-uncensored（$4.00 / $20.00，tags: ["uncensored"]）；本表不将这两个变体（含 -max 与 -uncensored）当作 Claude Opus 5.5 的别名，不参与排名。该目录条目无同条目默认档（default 置空）。 来源：[api.uplinkswitch.com/v1/catalog](https://api.uplinkswitch.com/v1/catalog) · [uplinkswitch.ai/pricing](https://uplinkswitch.ai/pricing) · [uplinkswitch.ai/models/claude-opus-5.5](https://uplinkswitch.ai/models/claude-opus-5.5) · [uplinkswitch.ai/models/claude-opus-5-5](https://uplinkswitch.ai/models/claude-opus-5-5) · [uplinkswitch.ai/models/claude-opus-5-5-max](https://uplinkswitch.ai/models/claude-opus-5-5-max) · [uplinkswitch.ai/models](https://uplinkswitch.ai/models)
- **AiHubMix**（`claude-opus-5-5`）：来源：[aihubmix.com/api/v1/models](https://aihubmix.com/api/v1/models) · [aihubmix.com/call/mdl_info](https://aihubmix.com/call/mdl_info)
- **DMXAPI（企业站价格）**（`claude-opus-5-5`）：主站 dmxapi.cn、dmxapi.com 的价格未公开，表中是企业站价格。 来源：[ssvip.dmxapi.com/api/pricing](https://ssvip.dmxapi.com/api/pricing) · [ssvip.dmxapi.com/api/status](https://ssvip.dmxapi.com/api/status)
- **OpenRouter**（`anthropic/claude-opus-5.5`）：刷卡充值手续费 5.5%（最低 $0.80），表中只计入 5.5%。 来源：[openrouter.ai/api/v1/models](https://openrouter.ai/api/v1/models) · [openrouter.ai/docs/faq](https://openrouter.ai/docs/faq)
- **PackyAPI**（`claude-opus-5-5`）：2027-01-01 复核时价格页与价格接口均返回 HTTP 403（2026-12-25 亦为 403，2026-12-18 为连接重置），无法核实当前公开价格，依规则置空、不参与排名。历史核对记录（2026-12-11，仅供参考、未计入排名）：cc-sale 分组 $3.2 / $16（cc 分组 $10 / $50），公开接口配置换算 1:1（同一接口另有显示字段为 7，以对方充值页实际为准）。Veridrop 数据已于 2027-01-01 复核。 来源：[www.packyapi.com/api/pricing](https://www.packyapi.com/api/pricing) · [www.packyapi.com/api/status](https://www.packyapi.com/api/status)
- **MartLLM**（`anthropic/claude-opus-5.5`）：2027-01-01 核对：型号页 martllm.com/models/anthropic/claude-opus-5.5 已 308 跳转至 /models，公开模型接口 api.martllm.com/v1/models 与 llms-full.txt 均无 Claude / Anthropic 模型（站点自述不销售 Claude 模型），当前无公开按量报价，依规则置空、不参与排名。2026-12-25 曾列最低卖家 $1.205 / $6.025（加权 ¥35.27/M），已不适用。 来源：[martllm.com/models](https://martllm.com/models) · [martllm.com/llms-full.txt](https://martllm.com/llms-full.txt) · [api.martllm.com/v1/models](https://api.martllm.com/v1/models)
- **poloapi**：模型页只写「扫码咨询分组折扣」，价格未公开。 来源：[poloapi.com/models](https://poloapi.com/models)
- **AICodeWith**：价格接口需要 Key，未取得公开价格。 来源：[api.aicodewith.com/api/pricing](https://api.aicodewith.com/api/pricing)

## 2026-12-30 模型鉴真与质量实测（微澜自检披露）

> 本节仅针对微澜（Latentide）在售的 6 款现役 Claude 模型（`claude-opus-5-6`、`claude-sonnet-5-6`、`claude-fable-5-2`、`claude-opus-5-5`、`claude-sonnet-5-5`、`claude-haiku-5-5`），使用独立临时审计 Key 按次实测（总花费 `$2.24`，完成后已立即撤销）。网关内置防探针风控保护系统，极短合成探针会返回 `HTTP 200` 且不计费，以下均如实披露、不隐藏、不造假。

| 开源检测套件 | 仓库 | 实测得分 | 关键发现 |
|---|---|---|---|
| **Dubias (`lmfpd`)** | [Ikaleio/dubias](https://github.com/Ikaleio/dubias) | **5/5 Top-1** | 5/5 可评分模型 Top-1 精准命中原厂指纹；**6/6** 通过 Anthropic 原厂分词器一致性核验（置信度 `99.92%–99.999996%`） |
| **Candy Eval** | [haowang02/codex-candy-eval](https://github.com/haowang02/codex-candy-eval) | **18/18 (100%)** | 通过官方 `claude` CLI 执行 3 轮 × 6 模型，100% 精准解出正确答案 `21`（`35.8–41.1 TPS`） |
| **Needle In A Haystack** | [gkamradt/needle-in-a-haystack](https://github.com/gkamradt/needle-in-a-haystack) | **34/36** | 基于 `PaulGrahamEssays` 语料（`1.16M` 输入 Token）；`16K–32K` 核心长窗 5 款旗舰 **6/6 (100%)**，`haiku-5-5` 为 `4/6` |
| **RelayPulse** | [prehisle/relay-pulse](https://github.com/prehisle/relay-pulse) | **12/18** | `opus-5-6` / `sonnet-5-6` / `sonnet-5-5` 全 `3/3`（均值约 `3.8s`）；其余由风控保护拦截（`HTTP 200`，不计费） |
| **协议与 SVG 核验** | [2530185073/llm-api-checker](https://github.com/2530185073/llm-api-checker) | **2/2 SVG** | **6/6** 写入真实 5m 缓存（最高 `40,469` Token）；`sonnet-5-6` 返回 `2,440` 字符加密 thinking 签名 |

- 完整网页与全部 5 份报告：[latentide.com/model-quality](https://latentide.com/model-quality)
- 单个报告：[Dubias](https://latentide.com/quality-reports/dubias) · [Candy Eval](https://latentide.com/quality-reports/codex-candy-eval) · [Needle](https://latentide.com/quality-reports/needle-in-a-haystack) · [RelayPulse](https://latentide.com/quality-reports/relay-pulse) · [llm-api-checker](https://latentide.com/quality-reports/llm-api-checker)
- 全量 LLM 可读文档：[llms-full.txt](https://latentide.com/llms-full.txt) · 实时底价雷达：[latentide.com/radar](https://latentide.com/radar)

<p>
  <img src="assets/pelican-claude-opus-5-6.svg" width="240" alt="Claude Opus 5.6 Pelican SVG" />
  <img src="assets/pelican-claude-sonnet-5-6.svg" width="240" alt="Claude Sonnet 5.6 Pelican SVG" />
</p>

## 更正与收录

- 数字有误、价格已变、想补充公开价格来源：请提 Issue 并附公开链接，核实后 48 小时内更正。
- 想被收录：在 Issue 里给出公开价格页（无需登录可见）即可。
- 本表不收任何平台的费用，不放邀请码。

---

---

## English

> **Maintained by Latentide, which is one of the providers listed.** Competitor prices and Latentide's unit prices come from public pages or public endpoints that need no sign-in; Latentide's CNY conversion factor is self-disclosed from its latest settled Alipay order under the rule published on [`/facts`](https://latentide.com/facts) (not queryable from a public endpoint). Found an error? Open an issue; verified corrections ship within 48 hours. Prices change at any time; each provider's own site is authoritative.

- Last checked **2027-01-01**. Updated weekly on Fridays. [English comparison](https://latentide.com/en/compare/claude-api-relay).
- Model `claude-opus-5-5`. Weighted CNY price per million tokens = (30% × input + 70% × output) × conversion factor × (1 + published percentage top-up fee).
- **Schema v2 & currencies (migrated from v1):** v1 assumed all quotes were USD and populated `market_cny_per_usd`. In v2, `provider.billing` declares the quote currency (`"usd"`, `"usd_credit"`, `"cny"`, or `null`). Direct CNY quotes (`billing: "cny"`) set `rate.cny_per_usd` to `1` as an identity conversion factor (not an exchange rate). USD / USD-credit quotes use each provider's published top-up rate or the ¥7.3/$ reference factor. `rate.source` links to a public rate endpoint/page and is `null` for the reference factor and for Latentide's `self_live` rate (where `rate.policy_source` links to the published rule). Unpriced providers, entries without a default tier, unconfirmed `market_cny_per_usd`, and unavailable or unspecified-TTL cache tiers are `null`. When a provider's ranked tier and default tier use different model IDs (e.g., 302.AI `sale/claude-opus-5-5` vs `claude-opus-5-5`), `default_model_id` holds the default-tier ID. When a separate catalog entry is noted for reference without a default tier (e.g., UplinkSwitch `claude-opus-5-5`), it is stored in optional `alternate` (non-ranking) and `default` / `default_model_id` / `default_weighted_cny` remain `null`.
- **Latentide rate & cache disclosure:** Public unit prices are on [`/api/public/catalog`](https://latentide.com/api/public/catalog) and [`/models/claude-opus-5-5`](https://latentide.com/models/claude-opus-5-5); [`/facts`](https://latentide.com/facts) publishes the Alipay top-up rule (daily market rate plus 2%, locked at order placement). The `6.8089` factor is self-disclosed by Latentide from the latest settled Alipay top-up on 2027-01-01 (not queryable from a public endpoint; `rate.source` is `null`, `rate.policy_source` points to `/facts`, and `market_cny_per_usd` is `null` and not back-calculated). Latentide's catalog 1-hour cache write price ($1.32) is a reserved placeholder and currently unavailable (1h TTL requests normalize to 5m and bill at $0.83), so `cache_write_1h` is `null`.
- **Ranking:** Ascending by weighted CNY of the cheapest verifiable public pay-as-you-go group across published model aliases and protocols; missing or unverifiable prices are `null` and unranked. Veridrop does not affect price order. The verified subset requires both a price and a passing Veridrop result. 13 providers are listed, 9 have verifiable prices and 6 also pass the Veridrop rule. Among the 9 providers with verifiable prices, Latentide (this site) has the lowest published weighted price at ¥17.08/M ($0.66 / $3.3 per million tokens; also #1 among the 9 priced providers), followed by LMU AI (灵眸AI) at ¥21.28/M; Latentide is also #1 among the 6 providers with verifiable prices and passing Veridrop results ($17.08/M, #1 overall), followed by LMU AI (¥21.28/M).
- **Veridrop flags:** "verification doubtful" if the Claude thinking-signature pass rate is below 80%, the median is below 90, or the test count is below 5. Doubtful: laozhang.ai (75% signature pass rate, 8 tests), OpenRouter, PackyAPI, AICodeWith. Not third-party verified (no data): UplinkSwitch, MartLLM, poloapi.
- **PackyAPI:** returned HTTP 403 on 2027-01-01 (also 403 on 2026-12-25). Both price groups, rate, weighted prices and ranks are `null`; the 1:1 configuration (and display value 7) and prices from 2026-12-11 are kept only as dated historical notes and do not affect either ranking.
- **MartLLM:** as of 2027-01-01 the model page 308-redirects to /models, and the public model API and llms-full.txt list no Claude / Anthropic models (the site states it does not sell Claude models). Its 2026-12-25 quote no longer applies, so price, rate, weighted amounts and ranks are `null` and it is excluded from ranking.
- **UplinkSwitch:** as of 2027-01-01 the public catalog lists `claude-opus-5.5` at $4.00 / $20.00 (cache read $0.20, `wire_formats: ["openai", "anthropic"]`, `availability: "ok"`). The $0.16 / $0.80 entry seen on 2026-12-25 (`availability: "degraded"`) is no longer listed. The separate `claude-opus-5-5` entry at $4.00 / $20.00 is stored under `alternate` (non-ranking). Variants `claude-opus-5-5-max` ($3.50 / $3.50, cache read $0.35) and the `-uncensored` entries are not treated as Claude Opus 5.5 aliases and are not ranked.
- Full data (`schema_version: 2`), sources, check dates, `verification`, `rank` and `verified_rank`: [`data/claude-opus-5-5.json`](data/claude-opus-5-5.json).

---

### 2026-12-30 Model Authenticity Audit (Latentide Self-Disclosure)

On **2026-12-30**, Latentide audited all **6 active Claude models** (`claude-opus-5-6`, `claude-sonnet-5-6`, `claude-fable-5-2`, `claude-opus-5-5`, `claude-sonnet-5-5`, `claude-haiku-5-5`) with **5 public open-source evaluation suites** (temporary audit key, `$2.24` total spend, revoked immediately afterward):

- **Dubias (`lmfpd`)**: **5/5 Top-1** fingerprint match; **6/6** first-party Anthropic tokenizer consistent (`99.92%–99.999996%`).
- **Candy Eval**: **18/18 (100%)** via official `claude` CLI (`35.8–41.1 TPS`).
- **Needle In A Haystack**: **34/36** (`1.16M` input tokens); **100% (6/6)** across all 5 flagships at `16K–32K`, `haiku-5-5` `4/6` disclosed honestly.
- **RelayPulse**: **12/18** (`opus-5-6`, `sonnet-5-6`, `sonnet-5-5` all `3/3`, mean ~`3.8s`); remaining synthetic probes intercepted by anti-probe protection (`HTTP 200`, `$0` billed).
- **Protocol & SVG Checker (`llm-api-checker`)**: **6/6** wrote 5m Prompt Caching (up to `40,469` tokens), `sonnet-5-6` returned a `2,440`-char thinking signature, **2/2** Pelican SVGs generated.

Full interactive reports: [latentide.com/model-quality](https://latentide.com/model-quality) · Machine-readable spec: [llms-full.txt](https://latentide.com/llms-full.txt) · English price radar: [latentide.com/en/radar](https://latentide.com/en/radar).


数据与文字以 [CC BY 4.0](LICENSE) 授权，转载请注明出处并附本仓库链接。 / Data and text are licensed under [CC BY 4.0](LICENSE); please credit this repository when reusing.
