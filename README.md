# Claude API 中转站横评（claude-opus-5-5）

> **本表由微澜维护，利益相关。** 微澜（Latentide）是表中的一家。数据来自各家公开页面或无需登录的公开接口，如有错误请提 Issue，核实后 48 小时内更正。价格随时变动，以各家官网为准。

- 最后核对：**2026-12-18**（每周五更新）
- 网页版：[中文](https://latentide.com/compare/claude-api-relay) · [English](https://latentide.com/en/compare/claude-api-relay)
- 机器可读数据：[`data/claude-opus-5-5.json`](data/claude-opus-5-5.json)；历次改动见提交记录

在未触发「验证存疑」规则、且有公开价格的 6 家中转站里，**加权价最低的是灵眸AI（18.24 ¥/M）**，微澜 29.90 ¥/M 排第 2（全部平台 2026-12-18 核对；微澜自 2026-12-17 起价格为 $1.15 / $5.75）。按全部平台的价格排名，微澜排第 4。见[只看验证通过](#只看验证通过按价格)。

[English summary below](#english)

## 口径

- 模型 `claude-opus-5-5`。官方价：输入 $4、输出 $20、缓存读 $0.2、缓存写 5 分钟 $5、1 小时 $8（[来源](https://platform.claude.com/docs/en/about-claude/pricing)），单位 USD / 1M tokens。
- **加权价** = (输入 × 30% + 输出 × 70%) × 人民币汇率 × (1 + 公开写明的充值手续费)。30/70 与[灵眸 README](https://github.com/LMU-AI/claude-api-relay-review) 的口径一致，方便对照。
- **人民币汇率**：对方公开了充值价就用它，并注明依据；没公开就按统一参考价 ¥7.3/$。微澜按自己公开的口径（支付宝充值按当日市场汇率上浮 2% 结算，见 [latentide.com/facts](https://latentide.com/facts)），取核对日的充值汇率。
- **排序**：按「最便宜分组」的加权价从低到高；价格未公开的放在最后。第三方检测数据不参与排序。
- **验证标签**：对所有家用同一条规则。Veridrop 的 Claude 思维签名通过率低于 80%、或中位分低于 90、或检测次数少于 5 次，就标「⚠ 验证存疑」，并写出具体数字、Veridrop 链接和核对日期；没有 Veridrop 数据的标「未经第三方验证」，不算存疑。标签不改变价格排名。
- 价格查不到就写「未公开」，不估算。

## 价格

| # | 平台 | 第三方验证 | 最便宜分组 | 输入 / 输出（$/M） | 汇率 ¥/$（依据） | 加权 ¥/M | 默认分组加权 ¥/M | 核对日期 |
|---|---|---|---|---|---|---|---|---|
| 1 | [PackyAPI](https://www.packyapi.com) | ⚠ 验证存疑：签名通过率 44.7%（103 次）· 中位分 82 · 172 次检测（[Veridrop](https://veridrop.app/leaderboard/www.packyapi.com)，2026-12-18） | cc-sale | $3.2 / $16 | 1（对方公开接口配置）¹ | 12.16 | 38.00（cc） | 2026-12-11 |
| 2 | [灵眸AI](https://api.lmuai.ai) | 通过（Veridrop） | AWS 渠道 ×1.2 | $4.8 / $24 | 1（对方 README 自述） | 18.24 | 36.48（Claude Max 渠道 ×2.4） | 2026-12-11 |
| 3 | [MartLLM](https://martllm.com) | 未经第三方验证 | 核对时最低卖家 | $0.9595 / $4.7975 | 7.3（统一参考价，含充值手续费 5.5%） | 28.08 | 同左 | 2026-12-18 |
| 4 | 微澜 Latentide（本站） | 通过（Veridrop） | 唯一分组 | $1.15 / $5.75 | 6.8415（2026-12-16 支付宝充值汇率，市场汇率 +2%，本站公开口径）² | 29.90 | 同左 | 2026-12-18 |
| 5 | [laozhang.ai](https://api.laozhang.ai) | 通过（Veridrop） | claude_code_saver | $2 / $10 | 7（对方公开接口配置） | 53.20 | 106.40（default） | 2026-12-18 |
| 6 | [apiyi](https://api.apiyi.com) | 通过（Veridrop） | ClaudeCodeReverse | $2 / $10 | 7（对方公开接口配置） | 53.20 | 106.40（default） | 2026-12-18 |
| 7 | [UplinkSwitch](https://uplinkswitch.ai) | 未经第三方验证 | 唯一价格 | $2.716 / $9.7 | 7.3（统一参考价） | 55.52 | 同左 | 2026-12-18 |
| 8 | [AiHubMix](https://aihubmix.com) | 通过（Veridrop） | 唯一价格 | $4 / $20 | 7.3（统一参考价） | 110.96 | 同左 | 2026-12-18 |
| 9 | [DMXAPI（企业站价格）](https://ssvip.dmxapi.com) | 通过（Veridrop） | ssvip 企业站 | $4 / $20 | 7.3（对方公开接口配置） | 110.96 | 同左 | 2026-12-18 |
| 10 | [OpenRouter](https://openrouter.ai) | ⚠ 验证存疑：签名通过率 83.3%（6 次）· 中位分 85 · 15 次检测（[Veridrop](https://veridrop.app/leaderboard/openrouter.ai)，2026-12-18） | 唯一价格 | $4 / $20 | 7.3（统一参考价，含充值手续费 5.5%） | 117.06 | 同左 | 2026-12-18 |
| — | [poloapi](https://poloapi.com) | 未经第三方验证 | 未公开 | 未公开 | 未公开 | 未公开 | 未公开 | 2026-12-18 |
| — | [302.AI](https://302.ai) | 通过（Veridrop） | 未公开 | 未公开 | 未公开 | 未公开 | 未公开 | 2026-12-18 |
| — | [AICodeWith](https://api.aicodewith.com) | ⚠ 验证存疑：签名通过率 11.1%（9 次）· 中位分 79 · 13 次检测（[Veridrop](https://veridrop.app/leaderboard/api.aicodewith.com)，2026-12-18） | 未公开 | 未公开 | 未公开 | 未公开 | 未公开 | 2026-12-18 |

¹ 同一接口另有显示字段为 7，以对方充值页实际为准。
² 2026-12-17、12-18 没有支付宝充值订单，取最近一个有订单日 2026-12-16 的充值汇率 6.8415（当日市场汇率 6.7074 × 1.02），每次核对时更新。

缓存读写单价见 JSON 的 `cheapest.cache_*` 字段。

## 只看验证通过（按价格）

下表只保留有公开价格、且未触发「验证存疑」规则的 6 家，名次按加权价重新排列。没有 Veridrop 数据的平台不在此表，不代表存疑；302.AI 未触发规则，但价格未公开，也不在此表。

| # | 平台 | 加权 ¥/M | Veridrop 中位分 | 检测次数 | Claude 签名通过率（次数） |
|---|---|---|---|---|---|
| 1 | 灵眸AI | 18.24 | 93 | 147 | 96.2%（104） |
| 2 | 微澜 Latentide（本站） | 29.90 | 99 | 24 | 100%（19） |
| 3 | laozhang.ai | 53.20 | 95 | 14 | 80%（5） |
| 4 | apiyi | 53.20 | 96 | 37 | 80%（10） |
| 5 | AiHubMix | 110.96 | 99 | 64 | 94.6%（37） |
| 6 | DMXAPI（企业站价格） | 110.96 | 99 | 7 | 100%（2） |

## 第三方检测（Veridrop）

数据来自 [veridrop.app](https://veridrop.app) 的公开排行页，按页面显示如实抄录；样本少的数字仅供参考。不参与价格排序；「验证标签」按上面口径里的规则给出。

| 平台 | Veridrop 中位分 | 检测次数 | Claude 签名通过率（次数） | 验证标签 | 检测页 |
|---|---|---|---|---|---|
| PackyAPI | 82 | 172 | 44.7%（103） | ⚠ 验证存疑 | [查看](https://veridrop.app/leaderboard/www.packyapi.com) |
| 灵眸AI | 93 | 147 | 96.2%（104） | 通过 | [查看](https://veridrop.app/leaderboard/api.lmuai.ai) |
| MartLLM | 数据整理中 | — | — | 未经第三方验证 | — |
| 微澜 Latentide（本站） | 99 | 24 | 100%（19） | 通过 | [查看](https://veridrop.app/leaderboard/latentide.com) |
| laozhang.ai | 95 | 14 | 80%（5） | 通过 | [查看](https://veridrop.app/leaderboard/api.laozhang.ai) |
| apiyi | 96 | 37 | 80%（10） | 通过 | [查看](https://veridrop.app/leaderboard/api.apiyi.com) |
| UplinkSwitch | 无页面 | — | — | 未经第三方验证 | — |
| AiHubMix | 99 | 64 | 94.6%（37） | 通过 | [查看](https://veridrop.app/leaderboard/aihubmix.com) |
| DMXAPI（企业站价格） | 99 | 7 | 100%（2） | 通过 | [查看](https://veridrop.app/leaderboard/ssvip.dmxapi.com) |
| OpenRouter | 85 | 15 | 83.3%（6） | ⚠ 验证存疑 | [查看](https://veridrop.app/leaderboard/openrouter.ai) |
| poloapi | 数据整理中 | — | — | 未经第三方验证 | — |
| 302.AI | 98 | 10 | 100%（7） | 通过 | [查看](https://veridrop.app/leaderboard/api.302.ai) |
| AICodeWith | 79 | 13 | 11.1%（9） | ⚠ 验证存疑 | [查看](https://veridrop.app/leaderboard/api.aicodewith.com) |

## 各家说明与来源

- **微澜 Latentide**：本站公开口径：支付宝充值按当日市场汇率上浮 2% 结算，下单时锁定。2026-12-17、12-18 没有支付宝充值订单，表中取最近一个有订单日 2026-12-16 的充值汇率 6.8415（市场汇率 6.7074 × 1.02），每次核对时更新。来源：latentide.com/api/public/catalog · latentide.com/models/claude-opus-5-5 · latentide.com/facts
- **PackyAPI**：同一接口另有显示字段为 7，以对方充值页实际为准。2026-12-18 复核时对方站点连接被重置、无法取得价格接口，价格沿用 2026-12-11 核对值；Veridrop 数据已于 2026-12-18 复核。来源：www.packyapi.com/api/pricing · www.packyapi.com/api/status
- **MartLLM**（`anthropic/claude-opus-5.5`）：多卖家市场，取核对时最低价，随时变动。刷卡充值另收 5.5% + $0.50，表中只计入 5.5%。表内口径是型号页最低卖家 $0.9595 / $4.7975；同一页（2026-12-18）显示近 7 天买家实付均价 $2.2293 / $11.1466（区间 $0.8412–$2.7116 / $4.2058–$13.5579），口径不同、未计入排名，若按均价加权约 ¥65.2/M。来源：martllm.com/models/anthropic/claude-opus-5.5 · martllm.com/llm-api-pricing
- **灵眸AI**：按量分组价需登录后查看；表中取对方 GitHub README（2026-11-02）自述的人民币价。2026-12-18 复核时价格页仍需登录，价格沿用 2026-12-11 核对值；Veridrop 数据已于 2026-12-18 复核。来源：github.com/LMU-AI/claude-api-relay-review · api.lmuai.ai/pricing
- **laozhang.ai**：来源：api.laozhang.ai/api/pricing · api.laozhang.ai/api/status · docs.laozhang.ai/en/models
- **apiyi**：来源：api.apiyi.com/api/pricing · api.apiyi.com/api/status
- **UplinkSwitch**：来源：uplinkswitch.ai/models/claude-opus-5-5 · uplinkswitch.ai/pricing
- **AiHubMix**：来源：aihubmix.com/api/v1/models · aihubmix.com/call/mdl_info
- **DMXAPI**：主站 dmxapi.cn、dmxapi.com 的价格未公开，表中是企业站价格。来源：ssvip.dmxapi.com/api/pricing · ssvip.dmxapi.com/api/status
- **OpenRouter**（`anthropic/claude-opus-5.5`）：刷卡充值手续费 5.5%（最低 $0.80），表中只计入 5.5%。来源：openrouter.ai/api/v1/models · openrouter.ai/docs/faq
- **poloapi**：模型页只写「扫码咨询分组折扣」，价格未公开。来源：poloapi.com/models
- **302.AI**：价格页需要浏览器脚本渲染，价格接口需要 Key。2026-12-18 价格页可看到 claude-opus-5（$5 / $25）等，未列出 Opus 5.5，未取得公开价格。来源：302.ai/pricing/
- **AICodeWith**：价格接口需要 Key，未取得公开价格。来源：api.aicodewith.com/api/pricing

## 更正与收录

- 数字有误、价格已变、想补充公开价格来源：请提 Issue 并附公开链接，核实后 48 小时内更正。
- 想被收录：在 Issue 里给出公开价格页（无需登录可见）即可。
- 本表不收任何平台的费用，不放邀请码。

---

## English

> **Maintained by Latentide, which is one of the providers listed.** Data comes from each provider's public pages or public endpoints that need no sign-in. Found an error? Open an issue; verified corrections ship within 48 hours. Prices change at any time; each provider's own site is authoritative.

- Last checked **2026-12-18**, updated weekly on Fridays. Web version: <https://latentide.com/en/compare/claude-api-relay>
- Model `claude-opus-5-5`. Weighted price = (30% × input + 70% × output) × CNY per USD × (1 + published top-up fee). A provider's published top-up rate is used when there is one (basis noted), otherwise the ¥7.3/$ reference. For Latentide we use our published rule (Alipay top-ups settle at the daily market rate plus 2%) at the rate of the most recent day with orders: 6.8415 on 2026-12-16 (market 6.7074 × 1.02); there were no Alipay top-up orders on 2026-12-17 or 12-18.
- Ranked ascending by the weighted price of the cheapest public group; providers without public prices are listed last. Missing prices are marked "not public" and never estimated. Veridrop figures are copied from public leaderboard pages and do not affect ranking.
- Verification flags use one rule for every provider: "⚠ verification doubtful" when the Veridrop Claude thinking-signature pass rate is below 80%, the Veridrop median is below 90, or there are fewer than 5 Veridrop tests (figures, link and check date shown). No Veridrop data = "not third-party verified", which is not a doubtful flag. Flags do not change the price ranking. On 2026-12-18: doubtful = PackyAPI, OpenRouter, AICodeWith; not third-party verified = MartLLM, UplinkSwitch, poloapi.
- Among the 6 relays with public prices that do not trigger the rule, the lowest weighted price is LMU AI (灵眸AI) at ¥18.24/M; Latentide is second at ¥29.90/M (all providers checked 2026-12-18; Latentide at $1.15 / $5.75 since 2026-12-17). Across all providers Latentide ranks #4 on price. Per-provider status is in the JSON `verification` field; `verified_rank` gives the verified-only order.
- Full data with sources, check dates and notes: [`data/claude-opus-5-5.json`](data/claude-opus-5-5.json).

---

数据与文字以 [CC BY 4.0](LICENSE) 授权，转载请注明出处并附本仓库链接。 / Data and text are licensed under [CC BY 4.0](LICENSE); please credit this repository when reusing.
