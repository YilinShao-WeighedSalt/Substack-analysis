---
type: theme
title: "Datacenter Power & Cooling"
tags: []
related: []
created: 2024-03-19
updated: 2026-11-07
status: maturing
first_seen: 2024-03-19
---
## Timeline
- 2024-03-19 — [[irrationalanalysis-2024-03-19-gtc-2024-keynote-recap]] (irrationalanalysis)
- 2024-07-17 — [[semianalysis-2024-07-17-gb200-hardware-component-supply-chain-bom]] (semianalysis)
- 2024-07-18 — [[irrationalanalysis-2024-07-18-electromigration-htol-aehr-vicr-intc]] (irrationalanalysis)
- 2024-08-04 — [[semianalysis-2024-08-04-blackwell-reworked-shipment-delays-gb200a]] (semianalysis)
- 2024-10-14 — [[semianalysis-2024-10-14-datacenter-electrical-systems]] (semianalysis)
- 2024-11-15 — [[irrationalanalysis-2024-11-15-switching-regulators-and-vrms]] (irrationalanalysis)
- 2025-02-05 — [[semianalysis-2025-02-05-tsmc-n2-intel-emib-cfet-2d]] (semianalysis)
- 2025-02-13 — [[semianalysis-2025-02-13-datacenter-cooling-systems]] (semianalysis)
- 2025-02-13 — [[semianalysis-2025-02-13-datacenter-cooling-systems]] (semianalysis)
- 2025-02-13 — [[semianalysis-2025-02-13-datacenter-cooling-systems]] (semianalysis)
- 2025-05-16 — [[semianalysis-2025-05-16-ai-middle-east-uae-ksa]] (semianalysis)
- 2025-05-16 — [[semianalysis-2025-05-16-ai-middle-east-uae-ksa]] (semianalysis)
- 2025-05-24 — [[irrationalanalysis-2025-05-24-navitas-dangerous-specialty-switching]] (irrationalanalysis)
- 2025-07-11 — [[semianalysis-2025-07-11-meta-superintelligence-leadership-compute-talent-data]] (semianalysis)
- 2025-09-16 — [[semianalysis-2025-09-16-xai-colossus-2-gigawatt]] (semianalysis)
- 2025-09-16 — [[semianalysis-2025-09-16-xai-colossus-2-gigawatt]] (semianalysis)
- 2025-10-09 — [[semianalysis-2025-10-09-inferencemax-open-source-inference-benchmarking]] (semianalysis)
- 2025-12-21 — [[irrationalanalysis-2025-12-21-2026-irrational-ideas]] (irrationalanalysis)
- 2025-12-30 — [[semianalysis-2025-12-30-ai-labs-onsite-gas-power-crisis]] (semianalysis)
- 2025-12-30 — [[semianalysis-2025-12-30-ai-labs-onsite-gas-power-crisis]] (semianalysis)
- 2025-12-30 — [[semianalysis-2025-12-30-ai-labs-onsite-gas-power-crisis]] (semianalysis)
- 2025-12-30 — [[semianalysis-2025-12-30-ai-labs-onsite-gas-power-crisis]] (semianalysis)
- 2026-01-15 — [[semianalysis-2026-01-15-tokens-burgers-water-footprint]] (semianalysis)
- 2026-01-15 — [[semianalysis-2026-01-15-tokens-burgers-water-footprint]] (semianalysis)
- 2026-02-25 — [[semianalysis-2026-02-25-vera-rubin-extreme-co-design]] (semianalysis)
- 2026-03-03 — [[semianalysis-2026-03-03-ai-datacenters-electric-bills]] (semianalysis)
- 2026-03-21 — [[globalsemiresearch-2026-03-21-power-crunch-playbook-neoclouds-ai-infrastructure]] (globalsemiresearch)
- 2026-04-21 — [[irrationalanalysis-2026-04-21-power-semis-800v-gan]] (irrationalanalysis)
- 2026-04-21 — [[irrationalanalysis-2026-04-21-power-semis-800v-gan]] (irrationalanalysis)
- 2026-05-08 — [[semidoped-2026-05-08-power-next-physics-wall-ai]] (semidoped)
- 2026-05-17 — [[irrationalanalysis-2026-05-17-high-voltage-low-competence]] (irrationalanalysis)
- 2026-05-26 — [[semianalysis-2026-05-26-800vdc-datacenter-revolution]] (semianalysis)
- 2026-05-26 — [[semianalysis-2026-05-26-800vdc-datacenter-revolution]] (semianalysis)
- 2026-06-03 — [[semianalysis-2026-06-03-case-for-space-datacenters]] (semianalysis)
- 2026-06-12 — [[semidoped-2026-06-12-computex-optics-power]] (semidoped)

## Narrative
The datacenter power and cooling theme surfaced in early 2024 as SemiAnalysis and IrrationalAnalysis began examining the electrical and thermal constraints imposed by increasingly dense GPU racks — SemiAnalysis leading with deep dives into datacenter electrical systems and the GB200 supply chain BOM, while IrrationalAnalysis contributed component-level analysis of VRMs, switching regulators, and electromigration concerns in power semiconductors. Coverage accelerated through 2025 as xAI's Colossus cluster and Middle East buildouts pushed the gigawatt-scale conversation into the open, and SemiAnalysis's December 2025 report on onsite gas generation marked a turning point where grid constraints were treated as a structural bottleneck rather than a near-term nuisance. In 2026 the theme sharpened around architecture: the 800VDC datacenter standard emerged as a specific debate (SemiAnalysis, IrrationalAnalysis), GlobalSemiResearch added neocloud power-crunch framing, and SemiDoped covered the physics limits of power delivery alongside Computex optics-and-power trends. The theme is maturing — the core problem (power is the binding constraint on AI buildout) is now consensus across all major publications, but the solutions layer (800V distribution, GaN power semis, liquid cooling architectures, onsite generation, even space datacenters) remains actively contested and investable.


## 2026-09-11 update — Behind-the-meter (BTM) power goes mainstream
SemiAnalysis's BTM deep dive (Part 1) is the definitive read: **behind-the-meter / off-grid / islanded** power (on-site generation bypassing the public grid) is now standard for every AI lab and hyperscaler. Their Energy Model tracks **75 GW of firm binding orders** (~20 GW in Q2 2026 alone). The economics — a ~1 GW islanded plant costs ~$5B but inference can yield ~$100B/GW/yr at 90%+ GM, so speed beats efficiency, and Anthropic can pay back a plant in ~20 days — make grid delay unacceptable. Plain-language mechanics: a *meter* is where the project's wires meet the grid; everything on the project side is "behind the meter." Configurations run grid-supplied → grid-parallel (grid-led / plant-led) → export-only → fully off-grid; "islanded" is an operating state, a "microgrid" a controllable boundary that can island. Many projects use BTM as a *bridge* until the grid connection arrives, then demote gensets to backup. **Winners:** not just turbine incumbents [[GEV]] & Siemens ([[ENR.DE]]) — the share-gainers are the ~22 **reciprocating-engine** OEMs (INNIO/Jenbacher, [[CAT|Caterpillar]] G3520, Cummins, Wartsila; 0.5-20 MW/unit) and **solid-oxide fuel cells** ([[BE|Bloom]], 3.8 GW of tracker orders vs 0.03 GW FuelCell). New service layer: **Energy-as-a-Service ("BTM utilities")** — VoltaGrid, Williams, Solaris — deliver guaranteed power, not just equipment. Six execution gates: contract/bankability (financing wall), permits (air-permit PTE thresholds; developers pick states like Texas or straddle borders), fuel, equipment, workforce, and grid-less physics.

## 800 VDC grid-to-chip + Bloom Power Connect (2026-09-11, [[semidoped]])

- **Eaton grid-to-chip 800 VDC:** [[ETN]] unveiled an architecture that **eliminates AC↔DC conversion stages** between grid and rack, cutting losses and rack space — the incumbent-scale answer to the 800V-DC standard (Google/MSFT/Nvidia) already tracked here. Priced [[ETN]] LONG.
- **Bloom Energy Power Connect:** [[BE]] launched an install system claiming **>40% faster fuel-cell deployment**, with order backlog at record — extends SemiAnalysis's behind-the-meter thesis that solid-oxide fuel cells are share-gainers vs turbine incumbents when speed-to-power is the prize. Priced [[BE]] LONG.
- **HD Hyundai** committed >₩1T to land-based generation engines + SMRs for AI DC power; **Core Scientific** ([[CORZ]]) won conditional ERCOT approval for up to 1,402 MW (grid-interconnect gate cleared).


### 2026-09-20 update — firm power procurement + 800V DC + the passives bottleneck
Hyperscalers are shifting from spot power to **committed multi-year firm procurement**, and the beneficiary set is widening below the turbine incumbents. **Generac +33%** on a multi-year Amazon backup-generator pact ($2.4B Reuters / $8B Bloomberg) — diesel/gas gensets as the fast, proven bridge tier ([[GNRC]]). **Bloom launches an 800V DC architecture** for AI datacenters (distributing high-voltage DC through the rack instead of AC → fewer conversion stages + less copper for dense GPU trays), on top of its fuel-cell order book ([[BE]]). Google/Nvidia/Emerald founded the **AI Energy Management Alliance** (grid demand-response). **New sub-bottleneck — passives/PCB:** **Doosan commits ₩968B to copper-clad laminate (CCL)** — the base of every server PCB, lead times now ~1 year — and **Samsung Electro-Mechanics** ships high-capacity **MLCCs** for AI-server power delivery ([[009150.KS]]). BTM demand is now the binding constraint (grid interconnect queues), and it is pulling in gensets, fuel cells, CCL, and MLCC alike.

### 2026-09-26 — force-majeure as a buildout governor (Oracle NM 'Jupiter')
Oracle sent a **force-majeure notice to Blue Owl** over its Stargate-affiliated Project Jupiter campus (New Mexico), citing construction setbacks — a mechanism that can suspend or void supplier delivery commitments, leaving power-equipment vendors holding contracted capacity with no install date. **Bloom Energy ([[BE]]) and GE Vernova ([[GEV]]) shares fell**; Barron's flagged GEV specifically (backlog depends on DC builds proceeding on time). This is the concrete instance of the running "local governments, not the labs, pace AI" thesis — permit freezes (TX/CA), water probes (Texas AG), and now a marquee campus slipping repriced power-build revenue visibility. Cuts against the otherwise-bullish BTM order book (SA's model still had Bloom carrying 3.8GW of firm fuel-cell orders). Also this window: **Amazon-Generac ([[GNRC]]) backup-power deal**; **Eaton ([[ETN]]) buys COL Group** for EMEA power distribution; ABB Infinitus DC-power portfolio; Schneider Motivair CDU.

**2026-10-08 (semidoped):** The power ceiling goes explicit — **Google signs a 3.6 GW nuclear PPA with Constellation** ([[CEG]]), the largest corporate clean-energy deal on record (5× the prior-week 690MW Amazon-Constellation pact); **Morgan Stanley reframes power availability — not silicon — as the binding constraint** on AI expansion (Nvidia/Broadcom relatively insulated, hyperscalers face the ceiling). Vik's near-term read: grid interconnection is still the choke, so **BTM = gas turbines, NOT solid-oxide fuel cells** (SOFC has raw-material-availability limits) — a caution on [[BE]] even as Bloom adds Silicon Valley SOFC capacity. Corroborating: **SpaceX commissions a 380MW Doosan gas turbine** straight to SpaceXAI (no hyperscaler), **Oracle lines up Point Beach nuclear**, **LG Electronics signs a 5 GW NA data-center cooling deal**, LS Power closes a $6B AI-power infra fund, Applied Digital adds 1GW in Finland.

## 2026-10-14 — Vertical power delivery / Vicor ITC Sec-337 (Semi Doped)
**Vertical power delivery (VPD)** = feeding current to a chip from **directly underneath** the package instead of from the side — the power-architecture shift that advanced packaging is pushing as rack densities climb past conventional voltage-regulator designs. **Vicor** licenses the IP and collects a **royalty regardless of which GPU vendor** fills a server slot (why VICR ran +300%+ YTD on the royalty model). This run it **expanded an ITC Section 337 complaint to ~20 respondents** — Foxconn, Luxshare, Quanta, Delta, plus Infineon and MPS — seeking **US import bans** on power hardware it says infringes the VPD patents. Luxshare says its parts aren't in mass production (limited near-term bite); Quanta PT cut to NT$427.84 on the overhang; an actual import ban "would get messy." Possible openings for IVR startups (PowerLattice, Ferric) or ADI's Empower. Also: **Bloom/LS Electric $138M order → cumulative >$500M** (BTM fuel-cell demand); Infineon 27kW + 800VDC hot-swap; SolarEdge/Infineon solid-state breakers; Wolfspeed up to $1.5B DoW loan.

**Update 2026-10-29 (GaN pushes to 800-900V; power is the deploy constraint):** **Infineon won a GaN design in Nvidia's 800 VDC rack** (intermediate bus converter; GaN near 1 MHz shrinks the magnetics as racks head to MW) — but Nvidia's 800V supplier list also names MPS, Navitas, onsemi, ROHM, ST, TI ("a seat at a long table"). Infineon also committed **€1.1B to a Villach 300mm GaN line** (Europe's first) and shipped the **world's first 900V GaN bidirectional switch** (collapses two devices into one for the solid-state transformer; Enphase design win) — pushing GaN into SiC's 900V turf, though 900V only cleared testing (650V the only part in the field). Demand-side: AWS reportedly has ~$5B of GB300 racks dark for lack of electricity — power, not silicon, gates deployment; Schneider launched a 2.5 MW modular power module for Vera Rubin. [[IFX]]

### 2026-11-07 update
****Behind-the-meter power is the backlash workaround.** As permitting/NIMBY risk spikes (Texas governor-elect ran on a datacenter moratorium; TCEQ permit freeze; Oregon air/water holds), operators route around the grid: **NTT Data agreed to 900MW of Bloom ([[BE]]) fuel cells** across global datacenters (Bloom's largest international, primary power, 2027). **Infineon+SOLUM** signed a HVDC MoU; Infineon+Nvidia 800VDC and Villach/300mm GaN continue the power-semi land-grab. Eaton ([[ETN]]) and GE Vernova ([[GEV]], $197B backlog) posted record quarters on AI electrical/turbine demand; onsemi ([[ON]]) AI-DC rev +175%, buys Ferric. SemiAnalysis's SpaceX piece: Colossus 2 orchestrating gas + a ~6GWh BESS (largest in the USA) with turbines cycling to charge it — the behind-the-meter playbook at the gigawatt scale.**

### 2026-11-10 update — China's vertically-integrated Stargate (SemiAnalysis field report)
**SemiAnalysis toured Envision's Galaxy campus (Ulanqab, Inner Mongolia; 800MW IT, ≈Abilene's core), China's answer to Stargate** — and the lesson is **vertical integration + owned power**. Three concepts to decode:
- **SGLS (source-grid-load-storage):** the DC builds its own wind/solar + battery + a dedicated private line instead of drawing public grid. Inner Mongolia holds ~57% of China's usable wind (Ulanqab capacity factor 35–40%). Galaxy aims to cover **>60% of load from its own wind** via windy siting, oversizing (420MW wind vs 240MW load), and 4-hr battery shifting.
- **800V DC / SST:** solid-state transformers convert 10kV AC → 800V DC straight to the rack, deleting the LV-transformer/UPS/rectifier stages — the **same architecture Nvidia pushes for 600kW+ Kyber racks**. China is ~20 years ahead on DC datacenters (~25% of its DCs run DC vs ~97% of US DCs still on AC UPS); Galaxy runs a live **5MW 800V-to-rack SST pilot** at a hyperscaler site.
- **Economics:** first 120MW delivered <12 months at **~1/5 US cost**; China DC rents ~halved in 5 yrs to ~$40/kW/mo, capex −25% to <$3mm/MW, power ~$0.055/kWh. Vertical integration (BYD-style) is how players differentiate in a brutal-IRR market.
Parallel template: **VNET–CATL–Zhongheng Electric** (CATL = VNET's largest shareholder + 49% of Zhongheng's controlling holder + top DeepSeek investor) — colocation + green power/storage + in-hall HVDC under one roof. [[VNET]] [[300750.SZ]]. Contrast: US routes around grid via behind-the-meter gas/fuel cells ([[BE]] NTT 900MW); China routes around it via owned wind + SGLS.

**Update 2026-11-16 (cooling becomes an M&A land-grab):** downstream of rising rack power density is **liquid/air cooling capacity**, and the big memory makers are now buying it outright. **Samsung** is in talks to acquire **Modine Manufacturing** (~$5.6B; shares +28% on the report) for a North-American DC-cooling base — following its 2025 purchase of Europe's **FläktGroup** (€1.5B). Modine's datacenter revenue rose ~95% YoY last quarter to ~$440M. The read: as power is "broadly solved" at the GW level via BTM, **cooling and the heat-rejection chain become the next scarce, acquirable asset** — a 2–3-year theme to watch. [[005930.KS]]

## 2026-12-10 update — cooling M&A + diamond heat-spreaders (via Semi Doped Dec-7/9 + Dec-8 Akash episode)
- **Samsung signed a $14.5B all-cash deal for Modexus (ex-Modine) data-center cooling** (close mid-2027) — its biggest acquisition ever, after buying Germany's FläktGroup last year; Modexus DC-cooling sales +95% YoY. SK hynix negotiating its own substrate-cost increases. The memory giants are building DC-cooling verticals.
- **Diamond cooling (Semi Doped "Akash Systems" episode, educational):** synthetic single-crystal/CVD diamond has the highest thermal conductivity of any bulk material (~5x copper), so a **GaN-on-diamond or diamond heat-spreader** pulls heat out directly beneath the hottest junctions — a pitch for cooling the densest AI GPU/rack hotspots where water/air struggle. Still a niche/early materials play (Akash is private; no priced ticker) but a concept to watch as rack power density climbs.
