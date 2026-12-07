---
type: theme
title: "AI Cybersecurity — Labs Sell the Vaccine for the Disease"
tags: [cybersecurity, ai-labs, neoclouds]
related: ["[[semianalysis-2026-11-30-cybersecurity-monday-covid-moment]]", "[[semianalysis]]", "[[ai-software-models]]", "[[ai-infrastructure-capex]]"]
created: 2026-12-01
updated: 2026-12-01
status: emerging
first_seen: 2026-11-30
---
## What it is (plain language)
As AI models get cheap and capable at **finding and exploiting software bugs**, the same models become the only practical defense — so the frontier labs end up **"creating the disease and selling the vaccine."** SemiAnalysis frames this as a new, purely-incremental ARR stream: **$50B+ of cyber-defense revenue for the labs in 2027** (8/9-figure Fortune-500/Global-2000 deals via Anthropic's **Glasswing** / OpenAI's **Daybreak**), and argues "this time is different" after years of the effect being statistically invisible.

Key vocabulary:
- **CVE** — a catalogued software vulnerability. Disclosures rose **~4x Jan→Oct 2026** (9.0+ severity up 2.6x; >100k CVEs in 2026, 2x all of 2025) as cheap open/flash models rediscover decades-old bugs.
- **RSA / post-quantum (ML-KEM, ML-DSA)** — the public-key crypto behind TLS certs, code-signing, logins (OpenID), DNSSEC/DKIM and passport chips. If AI gets close to **factoring RSA** (rumors around 2048-bit; Claude already factored RSA-896 on 2k H100s), everything must migrate at once — frantically, AI-written, and risky. A MIT group formed a **Cryptography Incident Review Group (CIRG)**; SA thinks Anthropic (now public) is prepping a disclosure.
- **ZDR (Zero Data Retention)** — an inference provider's promise not to store prompts. Dragos's ~2M bait-prompt sweep found it failed three ways (forwarded unflagged, scraped, stolen); OpenRouter stripped ZDR from **125 endpoints** and offboarded 3 providers. "Sometimes Data Retention."
- **Distillation / API keys** — stolen frontier-model API keys are now "more valuable than cash" (anti-distillation push); neoclouds are the richest target (credentials, weights, PII/traces).
- **Bungled upgrades** — the NSA NSANet 4-day outage (rushed PHP2Shell patch) and the FAA departure ground-stop (mis-configured router) show "the cure can be worse than the disease"; **change-management / rollback speed** becomes the winning capability.

## Timeline
- **2026-08 (SA "Most Neoclouds Suck at Security"):** flagged lax neocloud security; CVE impact not yet statistically significant.
- **2026-11-30 (SA "Cybersecurity Monday"):** declares the inflection ("we're in January 2020 on this") — CVEs 4x, RSA-break rumors, ZDR exposed, cascading neocloud/supply-chain breaches (OpenCode, Railway→Cursor/Notion/Uber, LiteLLM, Microsoft agent-framework). Investment read: **$50B+ lab cyber ARR in 2027**; security now the #1 ClusterMAX line item. No priced ticker.

## Investment read
Thematic, no priced ticker yet. Beneficiaries: the frontier labs' incremental cyber ARR (Anthropic/OpenAI). Risk flag: neocloud security posture ([[CRWV]]/[[NBIS]] and the long tail). Sits in tension with IA's same-week **training-oversupply** bear ([[ai-infrastructure-capex]]) — SA sees a fresh demand leg, IA sees unproductive compute.

## Update 2026-12-07 — the RSA / quantum / AI-factoring backdrop (Semi Doped TIL)
Semi Doped's Dec-6 TIL "Why The Sky Isn't Falling. Yet?" (educational, no priced call) gives the plain-language backstory behind the "RSA-break rumor" from SA's Cybersecurity Monday:
- **RSA** (Rivest–Shamir–Adleman, 1977) secures data by publishing the product of two secret primes; security rests on factoring being hard. RSA-129 (129 digits) took ~17 years + 600 volunteers (1994) to crack ("the magic words are squeamish ossifrage").
- **Two threats converging:** (1) **Quantum** — Shor's algorithm (1994) factors efficiently on a fault-tolerant quantum computer; qubit estimates for RSA-2048 keep falling (20M in 2019 → ~22,593 "cat" qubits, Alice & Bob 2026); NIST finalized post-quantum standards in 2024. (2) **AI + GPUs** — Aug-2026, Cognition's Devin ported CADO-NFS to GPUs and factored **RSA-260** (~4,900 GPU-days, ~$400k, "good old performance engineering," no new algorithm); 16 days later an Anthropic engineer factored **RSA-896** on up to 2,048 GPUs.
- **Scale check:** neither threatens RSA-2048 (~1B× harder than RSA-1024); but **RSA-1024 ~$30M for a hyperscaler/frontier lab** — "the cost of computation is never a permanent number." Reinforces the [[ai-cybersecurity]] thesis (AI labs sell the vaccine for the disease they create).
