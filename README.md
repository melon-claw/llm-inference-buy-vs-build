# LLM Inference: Buy vs. Build

An interactive calculator for a question that comes up in every engineering org now paying a serious frontier-model API bill:

> **Open-weight models are close enough on our tasks. Should we rent GPUs and serve one ourselves instead of paying per token?**

**Live site:** https://melon-claw.github.io/llm-inference-buy-vs-build/

> ### The headline result
> **For long-context agentic workloads there is no break-even. Not at any team size.**
>
> At the default settings, self-hosting costs **$306.66** per million output tokens against **$41.80** to buy — and even under the most generous possible reading, with perfectly flat load and no redundancy, **$122.66**. Because build is more expensive *per token*, more volume makes it worse, not better; the two lines never cross. Scale is the usual argument for self-hosting, and here it is not an argument at all.
>
> A single-variable sensitivity sweep confirms this is not balanced on one assumption: **no single input change flips it**. The baseline is 20× in favour of buying and the most build-favourable single move — collapsing the cache hit rate to 20%, or quadrupling input-heaviness — only reaches 5.4×.
>
> For short-context batch work the picture reverses completely, and building wins by 4.4×.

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
| Load shape | flat, 24/7 | 195 h/mo of traffic, peaks 2–3× the mean | [DigitalOcean](https://www.digitalocean.com/community/tutorials/llm-inference-cost) |
| Redundancy | none | N+1 is the production floor | — |
| Engineering headcount | $0 | ~$62K/month for 2 FTE | [levels.fyi](https://www.levels.fyi/2025/) + [BLS ECEC](https://www.bls.gov/news.release/ecec.nr0.htm) |

The errors point in **opposite directions and do not cancel**. Under-counting throughput makes self-hosting look ~21× worse than it is; ignoring input tokens, load shape, redundancy and headcount make it look far better. Getting a defensible answer means fixing all six — and once you do, the conclusion swings by two orders of magnitude depending on a variable the napkin calculation does not contain at all.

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

Aggregate throughput collapses as context grows — not because each token gets slower, but because concurrency has to be cut to hold the latency SLA. vLLM published five points on one 24×B300 run of GLM-5.2-NVFP4 with prefill/decode disaggregation, ISL 8192 / OSL 1000, held to mean TTFT ≤ 2.5 s and mean TPOT ≤ 20 ms:

| Input context | Aggregate output tok/s (24 GPUs) | Concurrency |
|---|---|---|
| 8K | **17,647** | ~700 |
| 256K | **219** | ~25 |

The curve uses **all five published points**, not a fit through the endpoints:

| Input context | Aggregate output tok/s (24 GPUs) | Concurrency | Local exponent | Provenance |
|---|---|---|---|---|
| 8K | 17,647 | ~700 | — | printed label |
| 16K | ~8,400 | ~300 | 1.07 | digitized, ±4% |
| 32K | ~4,250 | — | 0.98 | digitized, ±16% bracket |
| 64K | ~2,030 | — | 1.07 | digitized, ±16% bracket |
| 256K | 219 | ~25 | 1.61 | printed label |

The decay has **two regimes**, not one. From 8K to 64K the local exponent sits near 1.0 — total throughput barely moves (162K → 125K tok/s), so the output decline is mostly a near-fixed token budget being spent on more input. Past 64K it steepens to ~1.6, and that is the real cliff: total throughput halves while concurrency collapses to ~25.

> An earlier revision fitted a single power law through the two endpoints, producing an exponent of 1.27. That fit **understated node throughput by up to 60% in the 32–64K range** and masked the two-regime structure. It is gone. See the revision notes on the live page.

The mechanism, in the source's own words: *"Because prefill cost grows with context length, concurrency settles lower as input length rises."* Per-token speed actually *improves* slightly with context (TPOT 19.2 ms at 8K, 16.6 ms at 64K) precisely because concurrency is being cut to hold the SLA. This is a concurrency-collapse curve, not a per-token-slowdown curve — and it is specific to a mean-TPOT ≤ 20 ms target.

**The benchmark ran with no prefix-cache hits at all**, so the throughput figure is a compute-only worst case. A real vLLM deployment with automatic prefix caching would beat it on repeated prefixes, while the buy side here is credited with a 90% cache hit. That asymmetry is the largest known bias in the model, and it makes **every build number pessimistic** rather than optimistic.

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

## When building actually wins

Most of the above reads as an argument for buying. It isn't — it's an argument that the *usual* workload fails a test people don't know they're taking. There is a real regime where self-hosting wins by 3–4×. Three gates, ordered by how many workloads die at each. All three must pass.

### Gate 1 — the slope: is build cheaper *per token*?

If it isn't, no amount of volume rescues you; every additional token widens the gap.

```
tps_node × utilization  >  10⁶ × node_$/hr  ÷  ( 3600 × buy_$ per M output )
```

For an 8×B300 node on a 3-year Savings Plan ($53.55/hr), the right-hand side lands between **1,000 and 1,700 effective tok/s** across ordinary open-weight price points. Multiply your node's throughput *at your context length* by the utilization you can actually hold.

Because throughput falls as roughly `ctx^-1.27` while the buy price *rises* with context (more input tokens per call), this gate tightens from both ends at once:

| Workload | Context | Token mix | Node tok/s | Buy $/M-out | Min. utilization |
|---|---|---|---|---|---|
| Bulk classification / tagging, offline | 4K | 8:1, 20% cache | 12,358 | $13.78 | **9%** |
| Document extraction, queued overnight | 8K | 8:1, 20% cache | 5,882 | $13.78 | **18%** |
| Short-context chat, business hours | 8K | 5:1, 40% cache | 5,882 | $9.12 | **28%** |
| RAG Q&A, moderate context | 16K | 12:1, 50% cache | 2,800 | $14.36 | **37%** |
| Coding agents, long context | 84K | 100:1, 90% cache | 437 | $41.80 | **81%** |

Same hardware, same model, same price list in every row. Only context length and token mix change. **81% sustained utilization is not achievable for interactive traffic** arriving 195 hours a month with 2–3× peaks — the ceiling there is ~27% before burstiness, ~11% after.

### Gate 2 — the floor: is there enough volume to amortize it?

Passing gate 1 only means the *slope* is favourable. One node plus its team costs **~$100.8K/month** before serving a single token — $39.1K of GPU and $61.7K of people.

```
break-even output tokens/mo  ≈  ( node_$/mo + team_$/mo ) ÷ buy_$ per M output
```

At $13.78/M that is **~7.3B output tokens per month**, and it has to fit inside one node's ceiling — otherwise you buy a second node and the floor moves with you. That interaction separates the middle rows from the top ones:

- **Bulk 4K** — break-even 7.3B, one-node ceiling 32.5B. **Build wins**, with 4.4× headroom.
- **Extraction 8K** — break-even 7.3B, ceiling 15.5B. Works, with half the headroom.
- **RAG 16K** — slope only 1.3× better, so the floor doesn't clear until roughly **7 nodes / 25B output tokens a month**.
- **Chat 8K at 27%** — misses gate 1 by a hair. Treat as buy.

### Gate 3 — durability: can you hold it for the contract term?

The rates that make this work are 1–3 year commitments. AWS publishes no Reserved Instance option for H200 or Blackwell instances at all — only Savings Plans — and every neocloud gates committed Blackwell pricing behind "contact sales." On-demand at 2.66× the committed rate does not clear gate 1 for most workloads — though **scale-to-zero** is a real middle path: billing on-demand for only the ~195 hours a month you have traffic costs ~$27.8K/node against $39.1K committed, and beats idling a committed node.

So the question is not "is our utilization 85% today" but "will it still be 85% in month 30." Three things break that bet: volume that migrates to a different model, a reorg that redirects the traffic, and — most commonly — a better open-weight model shipping next quarter, which is a *good* outcome you now have to migrate to on your own schedule and your own downtime.

### The case that passes, in full

| Assumption | Value | Why |
|---|---|---|
| Workload | Offline batch classification | No interactive latency SLA — the enabling condition for everything below |
| Context per call | 4K tokens | Short prompt + one item. Keeps node throughput at 12,358 tok/s |
| Input : output | 8 : 1 | A label or short structured record out, not prose |
| Cache hit rate | 20% | Deliberately low — items are unique, only the system prompt repeats |
| Traffic hours | 730 / month | A queue that never drains, not a request stream |
| Peak : average | 1.0× | You control arrival, so you saturate batches. **This is the whole trick.** |
| Hardware | 8×B300, 3-yr Savings Plan | $53.55/hr. On-demand ($142.42/hr) does not clear gate 1 |
| Team | 2 FTE | ~$370K/yr fully loaded each. Not optional |
| Volume | ≥ 7.3B output tok/mo | ≈ 490K documents/day at 500 output tokens each |

Below 7.3B output tokens a month, buying wins. At the one-node ceiling of 32.5B — about 2.2M documents a day — building costs $100.8K/month against $447.4K to buy. **4.4× the other way.**

The shape of the winning case is consistent: **short prompts, high steady volume, no latency SLA, and a queue you control.** Batch enrichment, catalogue tagging, log and transaction classification, embedding-adjacent scoring, offline evaluation harnesses. Interactive traffic fails on utilization; long-context agentic traffic fails on throughput before utilization even matters.

### Reasons to build that this model can't price

Worth separating honestly, because in practice these are often the *actual* reason and the cost model gets recruited afterwards to justify a decision already made.

- **Data residency.** Prompts never leave your VPC. A compliance answer, not a cost answer — and legitimate on its own.
- **No rate limits.** A provider's per-account throughput ceiling is a real constraint on burst workloads.
- **Model permanence.** Nobody can deprecate a checkpoint on your own disk. Genuine option value if a workload is validated against one model's specific behaviour.
- **Custom weights.** Fine-tuning or RL-tuning on proprietary data changes the calculus — though providers sell that too, billed per GPU-hour, and at low utilization renting still beats owning.
- **Capability the market won't sell you.** Unusual quantization, a modified serving stack, speculative decoding tuned to your token distribution, or a model no provider hosts.

Each is a real reason to build. None is a reason to expect it to be *cheaper*. If a proposal claims both compliance benefits and cost savings, check that the cost half survives gates 1 and 2 on its own — usually it won't, and the honest pitch is "this costs 3× more and here is why it's worth it."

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
- The **32K and 64K points on the context curve are digitized from a chart** and carry a ±16% bracket; only 8K and 256K are printed labels. They are the least reliable numbers here.
- GPU and token prices move fast. Prices here are a 2 August 2026 snapshot; re-check before quoting them.
- No neocloud publishes 1–3 year committed Blackwell rates — every one is "contact sales." The committed-rate presets use AWS's published Savings Plan figures and vendors' stated discount ceilings ("up to 60%" CoreWeave, "up to 35%" Nebius) as proxies.
- Throughput figures come from vendor and framework blogs, which have an interest in the numbers looking good, and which sometimes splice two separate Pareto operating points into one sentence. Read them adversarially.

## Revision notes

**2 August 2026** — revised after an external review that recomputed the model independently. The review confirmed the arithmetic and raised nine substantive critiques. Changes:

- **The two-point power-law fit is gone.** Re-reading the source turned up **five** published points, not two. The old fit understated node throughput by up to **60% at 64K** and masked a two-regime decay. The default ratio moved 12.8× → 9.3× like-for-like, and the coding-agent gate-1 row moved from *"115% — impossible"* to **81%** — still unreachable for interactive traffic, but no longer a mathematical impossibility. This correction makes the build case *stronger* than previously claimed.
- **Load shape split into two controls.** The old single utilization slider conflated duty cycle with burstiness. Traffic hours and peak:average are now separate; the default carries a 2.5× peak factor, which *raises* default build cost $139.9K → $178.9K.
- **N+1 redundancy** added as a toggle, on by default for interactive presets.
- **Scale-to-zero billing** modelled — on-demand for traffic hours only.
- **No-break-even result promoted to the headline**, with a **sensitivity section** sweeping every input to its most build-favourable plausible value.
- **Benchmark configuration cited in full**, including that it ran with *zero prefix-cache hits* — which makes the build side conservative, not optimistic. Now documented as the model's largest known bias.
- **Cache-write premium investigated and found not to apply** to open-weight providers (Z.ai, Moonshot, Fireworks, Together, DeepInfra, Baseten, Novita all charge nothing to write). It is a frontier-lab convention.
- **Cheap-hardware preset added** and the GPU slider extended to $0.50/GPU-hr so the neocloud objection can be tested. It does not flip the default.

**Raised and deliberately not changed:** headcount still does not scale with fleet size (favours build, now documented); interactivity stays pinned to the benchmark's 20 ms TPOT, because no source publishes the throughput/latency Pareto for this model at these context lengths.
