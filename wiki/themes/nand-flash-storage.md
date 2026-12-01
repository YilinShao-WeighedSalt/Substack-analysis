---
type: theme
title: "NAND Flash & Storage"
tags: []
related: []
created: 2024-07-01
updated: 2026-12-01
status: maturing
first_seen: 2024-07-01
---
## Timeline
- 2024-07-01 — [[irrationalanalysis-2024-07-01-memory-is-still-commodity]] (irrationalanalysis)
- 2024-07-08 — [[irrationalanalysis-2024-07-08-nand-flash-hidden-ai-play]] (irrationalanalysis)
- 2024-07-08 — [[irrationalanalysis-2024-07-08-nand-flash-hidden-ai-play]] (irrationalanalysis)
- 2024-12-20 — [[irrationalanalysis-2024-12-20-marvell-broadcom-micron]] (irrationalanalysis)
- 2025-01-05 — [[irrationalanalysis-2025-01-05-long-mrdimm-short-nand-flash]] (irrationalanalysis)
- 2025-02-13 — [[irrationalanalysis-2025-02-13-high-bandwidth-flash-sandisk]] (irrationalanalysis)
- 2025-02-13 — [[irrationalanalysis-2025-02-13-high-bandwidth-flash-sandisk]] (irrationalanalysis)
- 2025-02-13 — [[irrationalanalysis-2025-02-13-high-bandwidth-flash-sandisk]] (irrationalanalysis)
- 2025-10-01 — [[irrationalanalysis-2025-10-01-partial-mea-culpa-sandisk-marvell]] (irrationalanalysis)
- 2026-01-13 — [[semianalysis-2026-01-13-interconnects-beyond-copper-cfet-nand]] (semianalysis)
- 2026-01-13 — [[semianalysis-2026-01-13-interconnects-beyond-copper-cfet-nand]] (semianalysis)
- 2026-03-05 — [[irrationalanalysis-2026-03-05-march-ms-tmt-madness]] (irrationalanalysis)
- 2026-03-05 — [[irrationalanalysis-2026-03-05-march-ms-tmt-madness]] (irrationalanalysis)
- 2026-05-04 — [[semidoped-2026-05-04-capex-memory-tax-deepseek-nand]] (semidoped)

- 2026-07-07 — [[globalsemiresearch-2026-07-07-molybdenum-vs-tungsten-nand]] (globalsemiresearch)
- 2026-08-17 — [[semidoped-2026-08-17-daily-update]] (semidoped)

## Narrative
IrrationalAnalysis originated the NAND-as-AI-play thesis in mid-2024, arguing that flash storage was a overlooked beneficiary of AI infrastructure build-out while the market fixated on HBM and compute. The narrative turned more cautious by early 2025 when IrrationalAnalysis flipped to a "long MrDIMM, short NAND flash" posture, citing oversupply risk and the lack of a near-term structural demand catalyst comparable to HBM. The High Bandwidth Flash angle — focused on SanDisk and the potential for NAND to serve as a lower-cost memory-adjacent layer — emerged in February 2025 as the bull case evolved, though IrrationalAnalysis later issued a partial mea culpa on that trade by October 2025. SemiAnalysis entered the theme in early 2026 through a process and device lens, covering NAND alongside CFETs and advanced interconnects, while SemiDoped framed NAND's outlook through the lens of AI capex discipline and the DeepSeek efficiency shock. The theme has attracted steady but never dominant coverage, driven almost entirely by IrrationalAnalysis, suggesting a maturing debate around NAND's role in AI infrastructure rather than a breakout consensus call.

## Materials note — the molybdenum-for-tungsten word-line transition (added 2026-07-10)

**Plain language:** 3D NAND stores data by stacking memory cells vertically (now past **300 layers**); horizontal wires called **word-lines** address each cell. For 20 years those wires were **tungsten**. Past ~300 layers tungsten hits a wall: as wires thin, its resistance climbs and it needs a titanium-nitride *barrier layer* that eats conductor space; and it is deposited using **WF6** gas, whose released **fluorine** corrodes the insulation (voids/leakage). **Molybdenum** fixes both: >50% lower resistance in ultra-thin lines, *no* barrier layer needed (thinner layers, less wafer warping), and its precursor (molybdenum dichloride dioxide, MoO2Cl2) is **fluorine-free** so the corrosion problem vanishes. Kioxia's VLSI-2024 data showed ~1/25th the leakage failures of tungsten. All three NAND makers (Micron, Samsung, SK Hynix; Kioxia leading) now have it on production roadmaps, converting first lines in 2026.

**Why it matters as a theme:** "molybdenum is what lets NAND makers keep stacking, and stacking is the whole business model." Unlike the 2026 WF6 shortage (a *time-limited* China-export supply squeeze, relief ~mid-2027), this is a *durable, physics-driven technology transition*. Global Semi's investable angle is upstream — molybdenum **precursor** suppliers, **delivery hardware**, and the **qualification moat** (once a fab certifies a chemistry, switching is slow) — though a clean listed pure-play did not surface (specialty-chemical divisions / private players dominate). See [[semiconductor-specialty-gases]] and [[globalsemiresearch-2026-07-07-molybdenum-vs-tungsten-nand]].

## Update 2026-08-06 — High Bandwidth Flash (HBF) gets its first OCP spec

**Plain language:** the memory shortage has made DRAM/HBM scarce and expensive, so the industry is building a **new tier between DRAM and a normal SSD** — **High Bandwidth Flash (HBF)**: NAND stacked and wired more like HBM to deliver high capacity *and* high bandwidth for AI **inference** (KV-cache, weights that don't need DRAM speed). At **FMS 2026** (Aug 3-6), **SK Hynix + SanDisk published the first OCP HBF spec** (up to 512 GB), backed by **Google + Tenstorrent** — giving third-party controller vendors a standard to build to ([[semidoped-2026-08-04-daily-update]], [[semidoped-2026-08-05-daily-update]]).

Second-source race + the real blocker (Austin's read): Samsung has the motive (behind on HBM), YMTC has bonding tech + a domestic market barred from HBM, Micron has the pieces but may prefer to point TSV capacity at HBM4. The bottleneck isn't NAND supply — it's **CoWoS/packaging allocation** (HBF sits on the accelerator interposer). **Intel EMIB-T** (power through the bridge) fits an HBM4-class stack; SK Hynix is already testing EMIB, and Google (an HBF backer) has reportedly booked Intel to package TPUs — so HBF could be built at Intel Foundry. Density also jumped at FMS: **Kioxia+SanDisk 332-layer QLC @ 4,800 MT/s** (claimed highest bit density), Kioxia **CM10** (PCIe Gen6, 61.44 TB), Samsung **zHBM/zNAND-O** concepts. Kioxia's 80% GM quarter came with a **slower-AI-NAND-growth** guide (see [[285A.T]]).

**2026-08-17 — shortage-to-2030 and a #3 reshuffle.** Semi Doped: **Phison CEO Khein-Seng Pua warns NAND supply won't catch demand until 2030** — a four-year shortfall keeping SSD prices structurally elevated ([[SNDK]] LONG). **YMTC overtook Kioxia for #3** in global NAND shipments for the first time. **SK Hynix is now Kioxia's largest shareholder** (via a record Japanese buyback wave, though short of operational control given cross-shareholdings) — Korea's grip on NAND tightens ([[285A.T]] NEUTRAL: buyback + top-holder support vs the lost #3 rank). Density milestones: Kioxia+SanDisk demoed a chip enabling the **first 1 PB SSD** and a PCIe Gen6 SSD at **10M IOPS**, fragmenting NAND into performance vs storage tiers (with HBF as the emerging capacity-tier bridge to AI memory).

### 2026-08-27 — Kioxia + SanDisk commit $31B against YMTC
- **[[SNDK|SanDisk]] + [[285A.T|Kioxia]] announced a joint >$31B NAND investment** in Japan, centered on a **new Fab3 at Kioxia's Kitakami plant** (third building at the complex). Framed explicitly by Korean press as a **response to [[YMTC]]** — the Chinese state-backed maker publicly targeting a **top-3 NAND position by 2027** (though still constrained on US-controlled equipment). Reads bullish-supply-discipline for SanDisk but defensive-catch-up for Kioxia (semidoped: SNDK LONG, 285A.T NEUTRAL).

**Update 2026-09-05 — worst-ever-2027 NAND shortage call + NAND-as-DRAM-substitute (Semi Doped, Sep 3-4).** Two reinforcing threads for the NAND bulls. (1) **Phison warns 2027 will be the worst NAND shortage the industry has seen** — and **SK Group is courting Kioxia** (Chey calls joint production "one option"; SK Hynix already holds ~18.6% of Kioxia), possibly with a Japan fab decision this year; would align the two largest non-Samsung NAND makers. *Vik notes the Phison CEO has cried shortage before — "bearish messaging from a controller maker."* (2) **NAND-as-DRAM substitution:** Kioxia (with Micron and YMTC closing on the same pitch) is positioning **high-speed NAND as a practical DRAM substitute** in AI memory hierarchies — specifically for **inference tiers where latency tolerance is loose and $/GB dominates**. *Austin's caveat: read "substitute for DRAM" as "in certain situations"; the workload heterogeneity means NAND takes a real slice of the inference stack alongside DRAM, not that it replaces it.* Net: commodity DRAM squeezed from both demand and substitution sides → [[285A.T]] LONG, [[SNDK]] LONG. YMTC also stepping toward a Hong Kong IPO.

### 2026-09 — CXL flash-for-DRAM: Kioxia XL1 (Semi Doped)
**Kioxia's XL1** is the first flash-for-DRAM product from a major NAND maker aimed at
*production* AI workloads (not just storage tiering). Plain-language: it puts NAND flash
on a **CXL** memory module and places it as a **third tier beneath** fast DRAM — cheap,
dense capacity for memory-expansion slots where you can tolerate lower bandwidth. It ties
to **Nvidia's CMX platform** and is backstopped by a reported Apple NAND LTA (volume to
keep fabs full). Synopsys shipped CXL 4.0 IP in parallel. This is another route "around"
the DRAM makers (see [[hbm-memory]] de-spec) — using NAND to substitute for a slice of
expensive DRAM in AI servers.


### 2026-09-20 update — Kioxia halts hikes; CXMT enters NAND; Solidigm weighs US fab
Two-sided NAND signals. **Kioxia halted further NAND price hikes** to protect demand after customer resistance ([[285A.T]]) — a near-term cap on the "shortage-to-2030" bull framing. **CXMT is standing up a Beijing NAND R&D line** to challenge YMTC on home turf, adding a second competitive axis across the full memory stack; Barron's argues the pressure falls harder on **SK Hynix than Micron** given segment mix. **Solidigm (SK Hynix's storage unit) is weighing a US NAND fab** amid onshoring pressure. The China-NAND supply question: if NAND demand is fully accretive, CXMT slots in on top; otherwise it takes share from an incumbent.

## Concept update — 2026-10-01 (Tape re-enters the stack; AMAT-Kioxia)

**Tape storage** returned as an AI-era theme via Irrational Analysis's QMCO add: magnetic tape is **cheaper and slower than HDD**, so historically niche — but the **AI data glut** generates enough spillover that tape makes sense for more use cases, and the kicker is **long-term + cyber-secure offline archival**. Properly stored tape lasts ~**30 years offline** vs **HDD/SSD bit-rot in 3–5 years** (air-gapped HDDs degrade mechanically). AI-driven cybersecurity chaos makes true air-gapped vaulting valuable again → [[QMCO]]. On the roadmap side, **Applied Materials + Kioxia** formalized a next-gen NAND/emerging-memory partnership at Applied's EPIC Center, underpinning the Kioxia/SanDisk **$31B** Japan expansion through 2032.

## 2026-10-14 — 3D XPoint / PCM revival (Irrational Analysis)
**3D XPoint (3DXP)** = Intel *Optane* / Micron *QuantX*, a **phase-change memory (PCM)**: performance sits **between NAND and DRAM** — byte-addressable, persistent (survives power-off), DRAM-like random latency. Its real niche was always **cheaper-than-DRAM with more capacity + persistence**, NOT competing with NAND on $/bit (fatal mistake). Died ~2022 for two reasons: scaling stalled at **4 layers** while NAND marched to 300+; and the **interface choked it** — most shipped as NVMe/PCIe SSDs (8µs latency, "supersonic jet for 100-mile hops") or CPU "Memory mode" (dumb DRAM cache). Only **App-direct mode** (3DXP in DRAM slots, persistence exposed to software; KV-cache/weights survive reboot; needs Optane-SKU CPU + BIOS striping) captured the value, but Intel's 10nm/Ice-Lake delays meant PMem cost DRAM bandwidth. **Revival angle:** CXL (protocol on PCIe) could be the *right* bus for PCM; Alibaba + Demingli reviving byte-addressable PCM at OCP 2026; IA's long-shot is **SpaceX/Terafab licensing 3DXP from Intel** and cracking >4-layer scaling. Too-early (pre-AI-persistence demand) and too-late (vs NAND cost) at once. (→ contrast with HBF, which IA still calls "a solution looking for a problem.")

**Update 2026-10-29 (HAMR clears its last hyperscale hurdle):** **Microsoft Azure formally qualified Seagate's HAMR-SMR drives paired with Broadcom host bus adapters** — HAMR (heat-assisted magnetic recording) + SMR (shingled) pushes density past PMR, and the combined validation removes the last compatibility hurdle to hyperscale deployment (a tested vendor-backed BOM vs a patchwork of vetted parts). It compresses $/TB for exabyte-scale AI storage tiers while keeping power/cost roughly flat. First tracked Seagate entry ([[STX]]). Separately, SK Hynix is monetizing its 2018 Kioxia (ex-Toshiba Memory) NAND stake into a ~$12B dividend / part of a $75B return.

### 2026-11-28 update (Nov 25-27 scan)
- **2026-11-25 — Samsung and SK hynix license YMTC's Xtacking wafer-bonding** (Nikkei). Xtacking builds the NAND array and its control circuits on separate wafers, then bonds them — the direction for high-layer NAND. The Koreans reportedly signed 'to avoid legal disputes'; YMTC (US Entity List) has filed >12,000 patents and its portfolio is now hard to design around. SK hynix is the new name (Samsung's hybrid-bonding deal was reported early 2025). The top-two memory makers licensing from a Chinese rival shows how fast 3D-NAND IP has shifted.
- **2026-11-26 — SSD-as-GPU-memory (Kioxia + Nvidia).** A GB200 NVL72 rack used Nvidia's SCADA software to treat 144 Kioxia SSDs (~1.1PB flash) as an extension of GPU memory, reading 512-byte chunks (single vectors for vector/graph DBs). The pitch: HBM is scarce, so an agent's lookup knowledge can live on flash if the GPU reaches it directly. Kioxia's GP2 (PCIe 6.0, XL-FLASH) is rated >18M random reads/s at 512B. A constant search to optimize away from HBM (strong since DeepSeek).

## 2026-12-01 update
**NAND: IA short vs US-fab expansion (Nov-30).** IA goes **SHORT [[SNDK]]** as the NAND leg of a long-MU/short-SNDK pair — 'many reasons bearish NAND flash (or at least neutral), cautiously bullish DRAM' — reversing his own Oct-2025 bullish SNDK pivot. Supply-side: **Solidigm (SK hynix) plans its first US NAND fab at Wolfspeed's Marcy, NY site** — capacity expansion into a weaker NAND market than DRAM.
