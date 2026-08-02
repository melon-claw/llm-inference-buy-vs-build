# LLM Inference: Buy vs. Build

An interactive calculator for a question that comes up in every engineering org now paying a serious frontier-model API bill:

> **Open-weight models are close enough on our tasks. Should we rent GPUs and serve one ourselves instead of paying per token?**

**Live site:** https://melon-claw.github.io/llm-inference-buy-vs-build/

Every default value on the page traces to a primary source, quoted verbatim, with the retrieval date. Where a number is a derivation rather than a citation, it says so.

---

## The napkin calculation, and why it fails

The arithmetic that usually settles this takes about ninety seconds:

```
published throughput × seconds in a month   =  tokens we could produce
GPU box hourly rate  × hours in a month     =  what it costs us
tokens × provider's per-token price         =  what buying costs
```

Worked with real numbers for a trillion-parameter sparse MoE on an 8-GPU node, it says self-hosting costs about **7× more** than buying — an answer confident enough to end the discussion.

That answer happens to be right. Every step used to reach it is wrong.

| Assumption | Napkin math | Corrected | Source |
|---|---|---|---|
| Throughput of one 8-GPU node | 280 tok/s | **~5,900 tok/s** at 8K context | [vLLM](https://vllm.ai/blog/2026-07-23-glm-5.2-nvfp4-b300-pd) |
| GPU price basis | $23.19/hr spot | $63.30 on-demand / $23.80 3-yr commit | [AWS Price List API](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/region_index.json) |
| Tokens counted | output only | **input is ~90% of the bill** | [arXiv 2605.26297](https://arxiv.org/html/2605.26297v1), [Requesty](https://www.requesty.ai/coding-agent-economy) |
| Utilization | 100% implied | ~20–30% for a single team | [DigitalOcean](https://www.digitalocean.com/community/tutorials/llm-inference-cost) |
| Engineering headcount | $0 | ~$62K/month for 2 FTE | [levels.fyi](https://www.levels.fyi/2025/) + [BLS ECEC](https://www.bls.gov/news.release/ecec.nr0.htm) |

The errors point in **opposite directions and do not cancel**. Under-counting throughput makes self-hosting look ~21× worse than it is; ignoring input tokens, utilization and headcount make it look far better. Getting a defensible answer means fixing all five — and once you do, the conclusion swings by two orders of magnitude depending on a variable the napkin calculation does not contain at all.

### 1. Published throughput is a per-request number

The single most common error, and it is confirmable rather than arguable. Artificial Analysis's methodology page states it outright:

> "Output Speed: The average number of tokens received per second, after the first token is received."

Per request. Their **separate** hardware benchmark defines the other metric explicitly:

> "The average aggregate output tokens per second across all concurrent requests over the benchmarking phase."

Two different products, measuring two different things, roughly 20–120× apart. NVIDIA's own DeepSeek R1 figures bracket the gap on identical hardware: *"over 250 tokens per second per user"* at concurrency 1, versus *"over 30,000 tokens per second on a single NVIDIA DGX system with eight NVIDIA Blackwell GPUs"* at max concurrency.

A production GPU never runs batch-1. Continuous batching amortizes each weight-loading pass across dozens of concurrent sequences: per-request speed drops, aggregate throughput rises by an order of magnitude or two. Leaderboards publish the per-request number because that is what a human *feels* while watching tokens stream — it is the right metric for choosing a provider and the wrong one for sizing a fleet.

### 2. The cheap Bedrock price is usually an older model

Worth checking before it anchors a whole analysis. AWS Bedrock does not carry GLM 5.2 at all — [its pricing page](https://aws.amazon.com/bedrock/pricing/) lists GLM **5** at $1.00 / $3.20. GLM 5.2's actual list price is **$1.40 input / $4.40 output / $0.26 cache-read** per million tokens, consistent across Z.ai first-party, Together, Novita, Baseten, Fireworks and Cloudflare. Quoting the older model's rate understates the buy side by ~27%.

The cheap routes on aggregators are misleading in the other direction: StreamLake at $0.28/M input carries an 80.2% `discount` flag, and Novita, Decart, Baidu, GMICloud, AkashML, SiliconFlow and AtlasCloud are all running promotions. A model with a horizon longer than the promo should use list price.

### 3. Output tokens are the small end of the bill

The napkin calculation compares output tokens only — the most expensive token type, chosen to be conservative. For agentic workloads that inverts the analysis entirely.

Measured input-to-output ratios for agentic workloads [range from 53.9× to 559.8×](https://arxiv.org/html/2605.26297v1). Average input per call for coding agents [rose from ~50,000 tokens in May 2025 to ~84,000 by April 2026](https://www.requesty.ai/coding-agent-economy). At a 100:1 ratio with a 90% cache hit rate, **input accounts for ~89% of the provider bill**.

Which reframes what the cost lever actually is. When [Coinbase reported cutting AI spend 50%](https://www.techtimes.com/articles/319248/20260628/coinbase-cuts-ai-spend-50-chinese-models-legal-risk-its-ceo-didnt-lead.htm), it came from three things — cheaper model defaults, per-prompt routing, and raising the prompt cache hit rate **from 5% to 60%**. Two of the three require no GPUs at all, and the cache lever is the one with the most headroom in most orgs.

### 4. Utilization is the entire business model

The term the napkin calculation omits. You provision for **peak** concurrent load, you rent by the **hour** whether or not anyone is typing, and you consume at the **average**.

A single US engineering team working 9 hours × 5 days has a duty cycle of ~27% before accounting for spikiness within the day. Published figures put un-optimized enterprise fleets [under 5%](https://www.digitalocean.com/community/tutorials/llm-inference-cost) and tuned dedicated inference stacks at 60–70%.

A provider pools thousands of customers across timezones, workload types, and batch-versus-interactive traffic. They convert your idle GPU-hours into someone else's billable tokens. **You pay per token (variable); they pay per GPU-hour (fixed).** That spread is the product — structurally the same trade as public cloud versus your own datacenter, or an airline versus a private jet. It is also why the resulting business runs at [~50% gross margin, targeting 60%](https://sacra.com/c/fireworks-ai/), rather than the 70%+ of a software company. Real, but not a software business.

## The variable that actually decides it: context length

Aggregate throughput collapses as context grows. KV cache consumes the HBM that concurrency needs, and attention cost scales with the full sequence whether or not the prefix was cached. vLLM published two points on the same 24×B300 cluster running GLM-5.2-NVFP4 with prefill/decode disaggregation:

| Input context | Aggregate output tok/s (24 GPUs) | Concurrency |
|---|---|---|
| 8K | **17,647** | ~700 |
| 256K | **219** | ~25 |

Fitting a power law to those two points gives roughly `context^-1.27`, which puts a single 8-GPU node at:

| Context length | Output tok/s per 8-GPU node |
|---|---|
| 4K | ~14,200 |
| 8K | ~5,900 |
| 32K | ~1,000 |
| 84K (real coding-agent context) | **~300** |
| 256K | ~73 |

> **This exponent is fitted from exactly two published data points.** It is the least reliable number in the project and it is labelled as such on the page. Treat it as an order-of-magnitude guide; the calculator lets you override the underlying throughput directly if you have your own benchmarks.

The same hardware is roughly **20× less productive** on a long-context agentic workload than on short-context bulk inference. A break-even that looks trivially clearable at 8K is unreachable at 84K.

## What the answer actually is

For a 200-engineer organisation running coding agents (84K context, ~1,550 calls/engineer/month, 90% cache hit, GLM 5.2 at list price, 8×B300 on a 3-year AWS Savings Plan, 27% utilization, 2 FTE):

| | Monthly |
|---|---|
| **Buy** — provider API | **~$10.9K** (89% of it input tokens) |
| **Build** — self-hosted | **~$140K** (2 nodes + 2 FTE) |
| **Ratio** | **Buying wins by ~13×** |

And the break-even never arrives, because at that context length the *marginal* build cost per token also exceeds the buy price — more volume makes it worse, not better.

Flip the context slider to 4K — bulk classification, summarisation, extraction — and the answer inverts. Break-even lands near 3,000 engineers, and past that self-hosting genuinely wins.

**So the useful question is not "is self-hosting cheaper." It is "how long are our prompts, and can we hold utilization above ~50%."**

## The model

**Buy** is three metered lines. Output tokens are never cached, so they always bill at full rate:

```
buy = [ out × P_out  +  in × (1 − h) × P_in  +  in × h × P_cache ] / 10⁶
```

**Build** is a staircase with a floor:

```
tps_node(c) = tps_8K × 8 × (c / 8192)^−1.27
peak_tps    = out / (730 × 3600) ÷ utilization
nodes       = ceil( peak_tps / tps_node )
build       = nodes × 8 × $/GPU-hr × 730  +  FTE × loaded_cost / 12
```

Three terms do all the work: the **context exponent** (throughput collapse), the **division by utilization** (the provider's entire margin), and the **`ceil()` plus FTE term** (build has a hard floor you pay at 10 engineers and at 10,000; buy has none).

### What the model leaves out

**Favouring buy**, and therefore understating its advantage: networking and storage egress, model-swap downtime when a better open-weight model ships next quarter, on-call burden, the multi-week ramp before an in-house stack matches a provider's, and capacity risk if the team doubles.

**Favouring build**, and therefore understating *its* case: data residency, freedom from provider rate limits, no per-token markup on a workload you fully control, and the option value of a model nobody can deprecate out from under you.

**Not modelled at all:** compliance. If the open-weight model under consideration is Chinese, that is a procurement and legal conversation before it is an engineering one — the U.S. Commerce Department sanctioned Zhipu AI in January 2025, and Congress opened investigations into both Zhipu and Moonshot in May 2026. At a public company it will outrank this spreadsheet. Note also that Coinbase's stated reason for self-hosting is *data routing*, not cost.

## Sources

All figures retrieved **2 August 2026**. Anything that could not be traced to a real page is marked NOT FOUND on the page and is not used as a default.

| # | What | Source |
|---|---|---|
| 1 | AWS p5en.48xlarge (8×H200) on-demand $63.296/hr | [AWS Price List API](https://pricing.us-east-1.amazonaws.com/offers/v1.0/aws/AmazonEC2/current/region_index.json) |
| 2 | AWS p5en 3-yr Savings Plan $23.799/hr | [AWS Savings Plan price list](https://pricing.us-east-1.amazonaws.com/savingsPlan/v1.0/aws/AWSComputeSavingsPlan/current/region_index.json) |
| 3 | AWS p6-b300 (8×B300) $142.416/hr on-demand, $53.548/hr 3-yr | [AWS Capacity Blocks](https://aws.amazon.com/ec2/capacityblocks/pricing/) |
| 4 | Neocloud rates — Nebius B300 $7.85/GPU-hr, CoreWeave, Lambda, Together | [Nebius](https://nebius.com/prices), [CoreWeave](https://www.coreweave.com/pricing), [Together](https://www.together.ai/pricing) |
| 5 | Fully loaded senior infra engineer ~$370K/yr | [levels.fyi 2025](https://www.levels.fyi/2025/) + [BLS ECEC](https://www.bls.gov/news.release/ecec.nr0.htm) |
| 6 | Artificial Analysis "Output Speed" is per-request | [AA methodology](https://artificialanalysis.ai/methodology/performance-benchmarking) |
| 7 | GLM-5.2 NVFP4 aggregate: 17,647 tok/s @ 8K, 219 @ 256K | [vLLM](https://vllm.ai/blog/2026-07-23-glm-5.2-nvfp4-b300-pd) |
| 8 | GLM 5.2 list pricing $1.40 / $4.40 / $0.26 | [Z.ai docs](https://docs.z.ai/guides/overview/pricing), [Fireworks](https://docs.fireworks.ai/serverless/pricing) |
| 9 | Bedrock carries GLM 5 ($1.00/$3.20), not GLM 5.2 | [AWS Bedrock pricing](https://aws.amazon.com/bedrock/pricing/) |
| 10 | Cache-read convention: 10–25% of input price | [OpenRouter](https://openrouter.ai/docs/features/prompt-caching) |
| 11 | Agentic input:output ratio 53.9×–559.8× | [arXiv 2605.26297](https://arxiv.org/html/2605.26297v1) |
| 12 | Coding-agent shape: 84K tok/call, 1,549 calls/mo, 86% cache hit | [The Coding Agent Economy](https://www.requesty.ai/coding-agent-economy) |
| 13 | GPU utilization: <5% enterprise average, 60–70% tuned | [DigitalOcean](https://www.digitalocean.com/community/tutorials/llm-inference-cost) |
| 14 | Coinbase's three cost levers, and the legal caveats | [Tech Times](https://www.techtimes.com/articles/319248/20260628/coinbase-cuts-ai-spend-50-chinese-models-legal-risk-its-ceo-didnt-lead.htm) |
| 15 | Provider gross margin ~50%, targeting 60% | [Sacra](https://sacra.com/c/fireworks-ai/) |
| 16 | Fireworks dedicated $/GPU-hr — H200 $7.00, B300 $12.00 | [Fireworks pricing](https://fireworks.ai/pricing) |

## Tech

- **`index.html`** — one self-contained file. No build step, no backend, no dependencies, no CDN. Inline CSS and JS only.
- Chart is hand-drawn SVG with a crosshair-and-tooltip hover layer and a table view for accessibility.
- Colour palette validated for colour-vision-deficiency separation (OKLab ΔE ≥ 8 adjacent) in both light and dark mode.
- Hosted on **GitHub Pages**.

## Caveats

- This is a cost model, not procurement or investment advice.
- The **context-scaling exponent is a two-point fit**, not a benchmark. It is the single number most likely to be wrong, and it drives the conclusion. Override it with your own measurements before making a decision.
- GPU and token prices move fast. Prices here are a 2 August 2026 snapshot; re-check before quoting them.
- No neocloud publishes 1–3 year committed Blackwell rates — every one is "contact sales." The committed-rate presets use AWS's published Savings Plan figures and vendors' stated discount ceilings ("up to 60%" CoreWeave, "up to 35%" Nebius) as proxies.
- Throughput figures come from vendor and framework blogs, which have an interest in the numbers looking good, and which sometimes splice two separate Pareto operating points into one sentence. Read them adversarially.
