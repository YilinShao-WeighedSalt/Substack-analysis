---
type: source
title: "The Everything Store Now Sells Annapurna Silicon"
tags: [custom-silicon, trainium, amazon, inference, graviton]
related: ["[[semianalysis]]", "[[AMZN]]", "[[ALAB]]", "[[CBRS]]", "[[NVDA]]", "[[custom-silicon-asic]]", "[[ai-accelerator-competition]]", "[[advanced-packaging]]"]
created: 2026-12-07
updated: 2026-12-07
authors: [semianalysis]
year: 2026
url: "https://newsletter.semianalysis.com/p/the-everything-store-now-sells-annapurna"
venue: SemiAnalysis
post_date: 2026-12-04
tickers: [AMZN, ALAB, CBRS, NVDA]
---

# The Everything Store Now Sells Annapurna Silicon

SemiAnalysis's re:Invent 2026 hardware teardown, and its most explicit AMZN long-side validation yet. The frame: Amazon has "finally proven itself" — Trainium3 is now on InferenceX showing **superior perf/$ vs GB300**, and Annapurna's ground-up-for-ML microarchitecture is validated. Timing matters: the Dec-2025 reorg put Annapurna under Peter DeSantis with a **distinct P&L reporting to CEO Jassy (not AWS's Garman)** — the structural setup for selling silicon on a **merchant basis** (Jassy confirmed external Trainium3 sales "next year" on the Q3 call). "Your margin is my opportunity" vs merchant competitors' huge markups.

## Key points
- **Amazon Ergo** — a 1.1T-param (55B active) open-weights MoE; conservative architecture (no innovations since DeepSeek R1) but ReLU² FFN (kernel-fusion/sparsity benefits) + a variance-preserving residual gate on Sandwich Norm. SemiAnalysis applauds the restraint/data-pipeline focus.
- **Trainium3SR** — new SRAM-based low-latency **decode** chip; **4 GB SRAM/package** (record ex-Cerebras; ~8× Nvidia Groq LP30's 500 MB) via 4 reticle-sized TSMC **N5** dies in an MCM, ~1 PF FP4 compute, ~400 TB/s SRAM BW. **No HBM/CoWoS** sidesteps the key supply bottlenecks → fast volume ramp; bottlenecked at system level by DDR5. Serves 1.1T Ergo at **2,200 tok/s/user** (5× Trn3 alone). Joins Cerebras and Nvidia-Groq in fast inference.
- **Prefill/decode split** — Trn3SR does decode only; prefill on HBM-based Trainium. Prefill shards KVCache by layer, pushes it over EFA into a per-sled **DDR5 pool** (2–4 TB/sled), chips pull into SRAM when free (push-not-pull, ms-scale user swap). Two modes: UltraSpeed (full decode) / UltraEfficient (attention-FFN disaggregation, AFD — like Nvidia Groq LPX + Rubin). One rack = 128 chips / 512 GB SRAM (just under a 1T model's weights → ≥2 racks).
- **vs Cerebras** — Amazon (a Cerebras CS-3 customer via the March Bedrock deal) now in-sources decode; "Amazon no longer needs Cerebras for fast decode." The same-day Nvidia-Cerebras partnership was a "nothingburger"; Trn3SR is the more impactful event for CBRS. **Bearish read-through [[CBRS]].**
- **vs Groq LPX** — far more SRAM/chip+rack; the DDR5 pool handles KVCache (Nvidia's design pushes customers to AFD); TCO edge (AWS pays BOM cost vs a 70%+ GM on the LPX).
- **Trainium4** — not yet taped out; FP4 compute raised to **10× Trn3** (from 6× preview — Annapurna used **Opus to find 30% better energy efficiency / PPA**); 5× mem BW, 2× capacity, PCIe-7 PHY; HBM4 12-hi (8 stacks) with an HBM4E 8-hi option. Systems: Teton Big Max (copper, NL72×2) then Teton Big Max Plus (NPO, NL1152, ~6 mo later). PCIe content from **[[ALAB|Astera Labs]]** (Aries 7 retimers/switches, Scorpio) — component win.
- **Graviton5** — expanded to 13 EC2 families; 192 Arm Neoverse V3 cores, TSMC N3; **X9gdz** targets EDA (chip design) — 29% faster logic sim vs AMD Turin-HF, but the baseline is last-gen Zen 5 (Zen 6 Venice will likely reclaim). Merchant Graviton opportunity behind the paywall.

## Calls
- **LONG [[AMZN]]** — Trainium3 proven on InferenceX (best perf/$ ex-Vera-Rubin); Trn3SR HBM-free decode + Trainium4 10× FP4 + Graviton5 merchant optionality; Annapurna's separate P&L is the external-sales setup. px@call $254.52.
- Read-through: bearish [[CBRS]] (Amazon drops Cerebras for in-house decode); positive component read [[ALAB]] (PCIe content); continued moat-erosion pressure on [[NVDA]] (no fresh call).
