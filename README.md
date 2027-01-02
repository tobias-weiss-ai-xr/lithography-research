<h1 align="center">
  <strong>Lithography Research Corpus</strong>
</h1>
<h3 align="center">Semiconductor lithography: EUV, DUV, High-NA, equipment, manufacturing nodes, export controls, and market dynamics</h3>

### 🔗 Links

- **GitHub**: https://github.com/tobias-weiss-ai-xr/lithography-research
- **License**: https://github.com/tobias-weiss-ai-xr/lithography-research/blob/main/LICENSE
- **CI**: https://github.com/tobias-weiss-ai-xr/lithography-research/actions/workflows/validate.yml
- **Robotics**: https://github.com/tobias-weiss-ai-xr/robotics-research
- **DevOps**: https://github.com/tobias-weiss-ai-xr/devops-research


> 🔬 **Lithography research corpus:** EUV, DUV immersion, High-NA, nanoimprint,
> multi-patterning, equipment makers, manufacturing nodes, export controls,
> photoresists, optics, and market dynamics — analyzed with the same pipeline as
> the other `*-research` corpus repos.

<p align="center">
  <img src="https://raw.githubusercontent.com/tobias-weiss-ai-xr/lithography-research/main/assets/visualizations/category_distribution.png" alt="Teaser" width="600" />
</p>

---

## What you get

| Capability | How |
|------------|-----|
| 📄 **Curated corpus** | `papers.yaml` is the source of truth — one structured entry per paper |
| ✅ **Auto-validation** | `scripts/validate_papers.py` checks schema, duplicates, URL normalization, LaTeX artifacts |
| 🧾 **Auto-generated README** | `scripts/generate_readme.py` renders the paper list grouped by your taxonomy |
| 📊 **Statistics & trends** | `scripts/standard_stats.py` → `statistics.json` (momentum, gaps, bursts, venues, authors) |
| 🔍 **Literature review report** | `scripts/analysis/generate_reports.py` → `docs/research/literature_review.md` + `trends.md` |
| 🧭 **Topic planning** | `tools/topic_planner.py`, `tools/trend_scanner.py`, `tools/landscape_analyzer.py`, `tools/brief_generator.py` |
| 🔎 **New paper discovery** | `scripts/fetch/fetch_new_papers.py` (arXiv), `fetch_other_sources.py` (dblp/crossref/europepmc), `fetch_openalex_bulk.py` |
| 🐙 **GitHub repos discovery** | `scripts/fetch/fetch_github_repos.py` (config-driven via `github_queries` in taxonomy.yaml) |
| 🦊 **GitLab projects discovery** | `scripts/fetch/fetch_gitlab_repos.py` (config-driven via `gitlab_queries` in taxonomy.yaml) |
| 🏠 **Codeberg repos discovery** | `scripts/fetch/fetch_codeberg_repos.py` (config-driven via `codeberg_queries` in taxonomy.yaml) |
| 🖥️ **GitHub Pages site** | `docs/index.html` — searchable, filterable paper browser |
| 📰 **Manual facts & analysis** | `FACTS.md` — curated timeline, player tracking, and synthesis |

## 🚀 Quick Start

```bash
# 1. Clone
git clone https://github.com/tobias-weiss-ai-xr/lithography-research.git
cd lithography-research

# 2. Install dependencies
pip install -r requirements.txt

# 3. Validate + generate
python3 scripts/validate_papers.py
python3 scripts/generate_readme.py
python3 scripts/standard_stats.py
python3 scripts/analysis/generate_reports.py
```

## 📖 How it works

```
config/taxonomy.yaml ──► papers.yaml ──► validate_papers.py
                          │   ▲              │
                          ▼   └── fetch_* ───┘
                   generate_readme.py ──► README.md (auto)
                          │
                          ▼
                  standard_stats.py ──► statistics.json, docs/papers.json
                          │
                          ▼
              analysis/generate_reports.py ──► docs/research/*.md
```

- **Never edit README.md directly** — it is generated from `papers.yaml`.
- The **taxonomy lives in one place** (`config/taxonomy.yaml`); every script reads it via `scripts/research_config.py`.
- **CI (validate.yml)** runs on every push/PR and weekly to discover new papers.
- **Distributed fetching** via [research-runner](https://github.com/tobias-weiss-ai-xr/research-runner) spreads API load across 5 hosts with separate public IPs.

## 🧪 Local pipeline (all in one)

```bash
# Full pipeline (validate → README → stats → reports)
python3 scripts/validate_papers.py && \
python3 scripts/generate_readme.py && \
python3 scripts/standard_stats.py && \
python3 scripts/analysis/generate_reports.py
```

## 🤖 Agentic workflow (AGENTS.md)

This repo is designed to be driven by coding agents (OpenCode, Claude Code, …):

- **Spec-style guardrails** in `AGENTS.md` — agents know the pipeline, never edit README, always re-validate.
- **One config file** to change → one re-run to verify (low context cost for agents).
- **Auto-validation** gives agents an objective pass/fail signal.
- **Weekly discovery** keeps the corpus fresh without human babysitting.

## 📊 Corpus Statistics

**651 papers** across **7 categories**.  
Sources: **arXiv** 4 (0%) · **DOI** 634 (97%) · **Other** 13 (1%).  
Full paper list: [GitHub Pages site](https://tobias-weiss-ai-xr.github.io/lithography-research).

### Top categories

| Category | Papers | Recent | |
|----------|--------|--------|-|
| technology | **288** | 0 | ████████████ |
| materials | **144** | 0 | ██████░░░░░░ |
| manufacturing | **97** | 0 | ████░░░░░░░░ |
| survey | **56** | 0 | ██░░░░░░░░░░ |
| equipment | **47** | 0 | █░░░░░░░░░░░ |
| geopolitics | **18** | 0 | ░░░░░░░░░░░░ |
| market | **1** | 0 | ░░░░░░░░░░░░ |


### By year

| Year | Papers | |
|------|--------|-|
| 2024 | 218 | ██████████░░ |
| 2025 | 242 | ████████████ |
| 2026 | 115 | █████░░░░░░░ |


### Momentum (hottest categories)

| Category | Total | Rate | Recent | Score |
|----------|-------|------|--------|-------|
| Survey | 56 | 2.1/mo | 45% | 137 |
| Equipment | 47 | 1.9/mo | 49% | 113 |
| Geopolitics | 18 | 1.2/mo | 78% | 78 |
| Materials | 144 | 4.1/mo | 34% | 32 |
| Manufacturing | 97 | 2.0/mo | 25% | -14 |


### Trending keywords

| Keyword | Papers | Burst |
|---------|--------|-------|
| self-sufficiency | 2 | 3.21 |
| export control | 15 | 2.78 |
| immersion | 11 | 1.17 |
| photoresist | 149 | 1.10 |
| multi-patterning | 6 | 1.07 |
| line edge roughness | 64 | 1.00 |
| nanoimprint | 108 | 0.98 |
| optical proximity correction | 66 | 0.97 |


### Top venues

| Venue | Papers |
|-------|--------|
| Journal of Micro/Nanopatterning Materials and Metrology | 33 |
| Zenodo (CERN European Organization for Nuclear Research) | 16 |
| Micromachines | 12 |
| Japanese Journal of Applied Physics | 11 |
| Applied Optics | 8 |
| Journal of Photopolymer Science and Technology | 8 |
| SSRN Electronic Journal | 8 |
| Advanced Functional Materials | 7 |


### Research gaps (thinnest cells)

| Cell | Papers |
|------|--------|
| `equipment/multi-patterning` | 1 |
| `equipment/duv` | 1 |
| `manufacturing/multi-patterning` | 1 |
| `materials/multi-patterning` | 1 |
| `materials/nanoimprint` | 1 |



*Generated 2026-08 by `scripts/standard_stats.py`.*


<!-- BEGIN PAPER LIST -->

## 📚 Paper list

- [📚 Lithography Equipment](#lithography-equipment)
  - [EUV Lithography](#euv-lithography)
  - [DUV Lithography](#duv-lithography)
  - [Multi-Patterning](#multi-patterning)
  - [Nanoimprint Lithography](#nanoimprint-lithography)
  - [General](#general)
- [📚 Lithography Technology](#lithography-technology)
  - [EUV Lithography](#euv-lithography)
  - [DUV Lithography](#duv-lithography)
  - [High-NA EUV](#high-na-euv)
  - [Multi-Patterning](#multi-patterning)
  - [Nanoimprint Lithography](#nanoimprint-lithography)
  - [General](#general)
- [📚 Semiconductor Manufacturing](#semiconductor-manufacturing)
  - [EUV Lithography](#euv-lithography)
  - [DUV Lithography](#duv-lithography)
  - [Multi-Patterning](#multi-patterning)
  - [Nanoimprint Lithography](#nanoimprint-lithography)
  - [China-Specific](#china-specific)
  - [General](#general)
- [📚 Geopolitics & Export Controls](#geopolitics-&-export-controls)
  - [EUV Lithography](#euv-lithography)
  - [DUV Lithography](#duv-lithography)
  - [Nanoimprint Lithography](#nanoimprint-lithography)
  - [China-Specific](#china-specific)
  - [General](#general)
- [📚 Materials & Optics](#materials-&-optics)
  - [EUV Lithography](#euv-lithography)
  - [DUV Lithography](#duv-lithography)
  - [Multi-Patterning](#multi-patterning)
  - [Nanoimprint Lithography](#nanoimprint-lithography)
  - [General](#general)
- [📚 Market & Economics](#market-&-economics)
  - [EUV Lithography](#euv-lithography)
- [📚 Surveys & Reviews](#surveys-&-reviews)
  - [EUV Lithography](#euv-lithography)
  - [General](#general)

### Lithography Equipment

#### EUV Lithography

##### 2026

- [2026] **Mechanical Excitation of the Changbaishan/Paektu Magma System by Punggye-ri Underground Nuclear Testing and Systemic Risk Assessment for the Korean Semiconductor Mega-Cluster** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.22819197)]
- [2026] **Sub-Nanometer Lithography Alignment and Zero-Entropy Thermal Cancellation via 4D Spatiotemporal Phonon Phase Resonance** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21884869)]
- [2026] **Tecnología y Guerra: un apunte sobre la lucha del silicio** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21643329)]
- [2026] **World-First Realization of Dynamical Quasi-Superconductivity in Phase-Engineered Active Conductors Bypassing Ambient Thermal Dissipation Limits** *Research Square* [[paper](https://doi.org/10.21203/rs.3.rs-10741245/v1)]
- [2026] **Evolution of Photolithography in Semiconductor Manufacturing** *Wiley eBooks* [[paper](https://doi.org/10.1002/9781394406517.ch16)]
- [2026] **When the Light Source Is the Bottleneck: Subsystem Innovation and Production-Regime Readiness in EUV Lithography** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21272343)]
- [2026] **The Silicon Shield and Global Tech's Most Exploitable Slaves: Deconstructing Taiwan's Vanishing Discourse Power and the Delusion of Semiconductor Complacency** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21650250)]
- [2026] **Impedance Analyzer and Triggering System for Microfluidic Cell Sorting; The History of Photolithography** *Libra* [[paper](https://doi.org/10.18130/agqt-tr55)]
- [2026] **Tin and lead particle ejection in the presence of hydrogen radicals tin & lead cold spitting** *Illinois Digital Environment for Access to Learning and Scholarship (University of Illinois at Urbana-Champaign)* [[paper](https://hdl.handle.net/2142/134711)]
- [2026] **Sn-H2 diffusion and vapor transport from the fluid flow regime into the transition flow regime.** *Illinois Digital Environment for Access to Learning and Scholarship (University of Illinois at Urbana-Champaign)* [[paper](https://hdl.handle.net/2142/134705)]
- [2026] **LA RIVOLUZIONE HIGH-NA EUV Guida pratica ai sistemi ASML di nuova generazione** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.19914082)]
- [2026] **3-pitch cDBO a novel overlay mark with process robustness for advanced logic devices** [[paper](https://doi.org/10.1117/12.3088399)]
- [2026] **Time-resolved spectroscopic investigation of N2/H2 nanosecond pulsed discharges and EUV-induced low-temperature plasmas** *Institutional Research Information System (Università degli Studi di Trento)* [[paper](https://hdl.handle.net/11572/476010)]
- [2026] **U.S.-China Chip War: Export Controls, EUV Lithography, ASML, and China's "Manhattan Project"** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.6162626)]
- [2026] **Review of Evolution and Advances in Photolithography and Nanopatterning Using Free-Electron Lasers** *ASME Open Journal of Engineering* [[paper](https://doi.org/10.1115/1.4071362)]
- [2026] **Beyond the Picks and Shovels : Why ASML and TSMC Represent More Durable AI Infrastructure Investments Than Fabless Designers** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.6453478)]
- [2026] **EUV-lithography: Enabling high-precision chip manufacturing** *Tampere University Institutional Repository (Tampere University)* [[paper](https://trepo.tuni.fi/handle/10024/237179)]
- [2026] **Development of Photolithography for Semiconductor Manufacturing – A Review** *IEEE electron devices reviews.* [[paper](https://doi.org/10.1109/edr.2025.3650514)]

##### 2025

- [2025] **Priced for perfection: an equity research analysis of ASML amidst structural dominance and the limits of ai Euphoria - historical financial analysis, financial projections, multiple valuation & valuation aggregation** *New University of Lisbon's Repository (New University of Lisbon)* [[paper](https://hdl.handle.net/10362/203273)]
- [2025] **Pixelated source polarization optimization for hyper-NA EUV lithography** [[paper](https://doi.org/10.1117/12.3073013)]
- [2025] **Real-time observation of EUV-induced blister formation at various sample temperatures in pellicle-like materials** [[paper](https://doi.org/10.1117/12.3067954)]
- [2025] **Wafer alignment measurement in lithography systems based on vortex beam interference** *Optics Express* [[paper](https://doi.org/10.1364/oe.573583)]
- [2025] **The performance evaluation of at-resolution stitching on NXE** [[paper](https://doi.org/10.1117/12.3066067)]
- [2025] **Analysis of patent activity in the field of lithographic equipment manufacturing** *Proceedings of the Russian higher school Academy of sciences* [[paper](https://doi.org/10.17212/1727-2769-2025-3-62-75)]
- [2025] **The application advances of cordierite materials in photolithography** [[paper](https://doi.org/10.1117/12.3069977)]
- [2025] **EUV Lithography: Past, Present and Future** *Journal of Photopolymer Science and Technology* [[paper](https://doi.org/10.2494/photopolymer.38.263)]
- [2025] **Progress towards adoption of high-NA EUV lithography in pilot manufacturing** [[paper](https://doi.org/10.1117/12.3051022)]
- [2025] **Scaling EUV and holistic lithography to support Moore’s Law through the AI era** [[paper](https://doi.org/10.1117/12.3059296)]
- [2025] **EUV optics portfolio extended: first high-NA systems delivered and showing excellent imaging results** [[paper](https://doi.org/10.1117/12.3051098)]
- [2025] **The Era of High-NA EUV Lithography Has Arrived!** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.010101)]
- [2025] **光刻技术与光刻胶材料的进展与未来趋势** *Chinese Journal of Lasers* [[paper](https://doi.org/10.3788/cjl241363)]

##### 2024

- [2024] **Unveiling the individual impact of hydrogen radicals and vacuum EUV photons on pellicle-like materials under varying thermal conditions** [[paper](https://doi.org/10.1117/12.3034549)]
- [2024] **Addressing Moore's law challenges to unleash AI opportunities** [[paper](https://doi.org/10.1117/12.3039297)]
- [2024] **Substantial dose reduction using dry deposited underlayer for EUV lithography while maintaining roughness and minimizing defects** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3034575)]
- [2024] **Spin-on Metal Oxide Hard Mask as Underlayer for EUV Lithography with Chemically Amplified Resist** *Journal of Photopolymer Science and Technology* [[paper](https://doi.org/10.2494/photopolymer.37.327)]
- [2024] **EUV lithography: LER design, mask, and wafer impact** [[paper](https://dx.doi.org/10.1117/12.3011038)]
- [2024] **Robust Spare Parts Inventory Management with Emergency Shipments** *SSRN Electronic Journal* [[paper](https://dx.doi.org/10.2139/ssrn.4899665)]
- [2024] **超快极紫外光源产生及其在半导体检测中的应用（特邀）** *Acta Optica Sinica* [[paper](https://doi.org/10.3788/aos241119)]

##### 2023

- [2023] **EUV Energy Efficiency** [[paper](https://dx.doi.org/10.1109/iedm45741.2023.10413888)]
- [2023] **Research progress of laser lithography** *Journal of Physics Conference Series* [[paper](https://doi.org/10.1088/1742-6596/2608/1/012016)]
- [2023] **Mask absorber, mask tone, and wafer process impact on resist line-edge-roughness** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.22.4.044801)]

[⬆ Back to top](#paper-list)

#### DUV Lithography

##### 2025

- [2025] **Controlling Speckle Contrast Using Existing Lithographic Scanner Knobs to Explore the Impact on Line Width Roughness** *IEEE Transactions on Semiconductor Manufacturing* [[paper](https://doi.org/10.1109/tsm.2025.3530971)]

[⬆ Back to top](#paper-list)

#### Multi-Patterning

##### 2023

- [2023] **New patterned silicon wafer shape metrology system** [[paper](https://doi.org/10.1117/12.2678349)]

[⬆ Back to top](#paper-list)

#### Nanoimprint Lithography

##### 2026

- [2026] **Topography control using inkjet adaptive planarization: results and challenges** *SPIE Novel Patterning Technologies* [[paper](https://doi.org/10.1117/12.3092728)]

##### 2025

- [2025] **Nanoimprint Lithography Performance Advances for Nanofabrication** [[paper](https://doi.org/10.23919/moc65514.2025.11269294)]

##### 2024

- [2024] **NIL solutions using computational lithography for semiconductor device manufacturing** [[paper](https://doi.org/10.1117/12.3009839)]

[⬆ Back to top](#paper-list)

#### General

##### 2026

- [2026] **The Willow Quantum-Photonic Regime Shift and the CMOS Semiconductor CapEx Cliff: Structural Fragility of the Nikkei 225 at the 70,000-Yen Ceiling — Sub-Threshold AlphaQubit Scaling, Price-Weighted Index Concentration Contagion, and Deterministic QFS-zkVM Sovereign Portfolio Rebalancing** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23353508)]
- [2026] **Learning-to-Wait for Interpretable Dynamic Matching** *TU/e Research Portal* [[paper](https://research.tue.nl/en/studenttheses/162c81be-a5cf-4e40-8ea1-0b592f5ca996)]
- [2026] **Structure without a threat; ASML as the limiting case of Katz (1987)** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21461193)]
- [2026] **Lithography** *Synthesis lectures on engineering, science, and technology* [[paper](https://doi.org/10.1007/978-3-032-04000-8_5)]
- [2026] **Towards design space exploration of industrial distributed cyber-physical systems** *Leiden Repository (Leiden University)* [[paper](https://hdl.handle.net/1887/4310251)]
- [2026] **Chokepoint Analysis of the Global Semiconductor Supply Chain and Its Geopolitical Implications for Technology Security** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.7587480)]

##### 2025

- [2025] **Index** [[paper](https://doi.org/10.1002/9781394280490.index)]
- [2025] **Unraveling Parallelism in Automated Workload Modeling for Distributed Cyber-Physical Systems** [[paper](https://doi.org/10.1109/dsd67783.2025.00016)]
- [2025] **A non-standard, but competitive, lattice solution for a 4th generation light source with capabilities for metrology applications &amp; timing** *Journal of Physics Conference Series* [[paper](https://doi.org/10.1088/1742-6596/3010/1/012038)]
- [2025] **Leveraging AI and ML to transform Twinscan into an inline macro defect inspection system** [[paper](https://doi.org/10.1117/12.3050694)]
- [2025] **CompDSE: A Methodology for Design Space Exploration of Computing Subsystems Within Complex Cyber‐Physical Systems** *IET Cyber-Physical Systems Theory & Applications* [[paper](https://doi.org/10.1049/cps2.70019)]

##### 2024

- [2024] **Refactoring Legacy Code Using Cleaning Up Cycles: An Experience Report** [[paper](https://doi.org/10.1109/icsme58944.2024.00079)]
- [2024] **Ejection of molten tin in the presence of a hydrogen plasma** *Fusion Engineering and Design* [[paper](https://doi.org/10.1016/j.fusengdes.2024.114622)]
- [2024] **Automated Derivation of Application Workload Models for Design Space Exploration of Industrial Distributed Cyber-Physical Systems** [[paper](https://doi.org/10.1109/icps59941.2024.10639941)]

##### 2023

- [2023] **New wave front phase sensor used for 3D shape measurements of patterned silicon wafers** [[paper](https://dx.doi.org/10.1117/12.2675624)]

[⬆ Back to top](#paper-list)

### Lithography Technology

#### EUV Lithography

##### 2026

- [2026] **In situ extreme-ultraviolet pulse characterization via momentum-resolved Volkov sidebands** [[paper](https://arxiv.org/abs/2612.04115)]
- [2026] **An analytical fluid model and a semi-analytical extension for EUV-induced hydrogen plasma near a photoemitting mask** *arXiv* [[paper](https://arxiv.org/abs/2612.01003)]
- [2026] **3D Printing of Crystalline Silicon Nanostructures** [[paper](https://arxiv.org/abs/2612.05706)]
- [2026] **Maskless Spot-Direct-Projection EUV Lithography: Engineering Bottlenecks, Architectural Reconstruction and Patent Portfolio — A Review** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24776644)]
- [2026] **Reliability and Automation Engineering of Semiconductor Process Equipment** *International Journal of Recent Advances in Science and Technology* [[paper](https://ijrast.in/index.php/ijrast/article/view/200)]
- [2026] **Mirrorless EUV Exposure Using Seeded Superfluorescence: A Basic Concept of the "Mask-in-Amplifier" Lithography** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24831080)]
- [2026] **Glucose-embedded carbon-dot solid-state emitters coupled to periodically nanostructured indium tin oxide for narrowband violet emission** *Optics & Laser Technology* [[paper](https://doi.org/10.1016/j.optlastec.2026.117312)]
- [2026] **Photolithography Fundamentals: DUV, EUV & High-NA Scaling** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24989726)]
- [2026] **Proximal Siloxane Hybridization of Tin–Oxo Clusters for Improved Nanopatterning Performance in Electron-Beam and Extreme Ultraviolet Lithography** *Nano Letters* [[paper](https://doi.org/10.1021/acs.nanolett.6c05646)]
- [2026] **Metaoptics for extreme ultraviolet light** *TUGraz OPEN Library (Graz University of Technology)* [[paper](https://doi.org/10.3217/025zs-7zj50)]
- [2026] **Novel Photoresist Materials for Extreme Ultraviolet (EUV) Lithography: A Review of Metal Oxide Resists (MORs)** *Frontiers in Computing and Intelligent Systems* [[paper](https://doi.org/10.54097/a2tpye84)]
- [2026] **Mueller Matrix Decomposition for a General Rotating Compensator Ellipsometer** [[paper](https://arxiv.org/abs/2611.05545)]
- [2026] **Bringing Dark States to Light after Frustrated Tunneling Ionization** [[paper](https://arxiv.org/abs/2611.07764)]
- [2026] **BIC-Engineered Silicon Nitride Microring Resonators Enabled by an Etch-Free Laser-Writing Approach** [[paper](https://arxiv.org/abs/2611.06167)]
- [2026] **Unified design of short mode-evolution couplers** [[paper](https://arxiv.org/abs/2611.07729)]
- [2026] **Physical mechanisms and fundamental limits of high-NA EUV lithography: A multi-physics simulation framework at the 8 nm half-pitch node.** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23983147)]
- [2026] **A deformable wafer table for semiconductor lithography** *TU/e Research Portal* [[paper](https://research.tue.nl/en/publications/371f35e0-a07e-4bd3-ae33-24fed60a9534)]
- [2026] **Balancing DOF margin and stochastic failure in high-NA EUV process** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.26.1.011003)]
- [2026] **EUV reticle defect disposition in fab using comprehensive wafer SEM analysis** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3118178)]
- [2026] **Deep learning-augmented ADC: a hybrid approach to automatic defect classification for EUV masks inspected with DUV optics** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3116716)]
- [2026] **Fluorination enhanced lithographic performance of sulfonium-based molecular nonchemically-amplified resist** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.26.1.011203)]
- [2026] **Strict No-Learn Covenant (NLL-v1.0-2026) and EUV Semiconductor Chokepoints: Pre-Settlement IP Provenance (Omega_IP=1) and Hardware-Layer Interlock Mechanisms via PHOENIX_BRIDGE under RTO P2.0** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23872628)]
- [2026] **Advances in ultrafast laser-fabricated metasurfaces for light field and wavefront modulation: A review** *Optics and Lasers in Engineering* [[paper](https://doi.org/10.1016/j.optlaseng.2026.110220)]
- [2026] **Nonlinear thermoelastic contact between a rigid indenter and a wavy surface** *Journal of the Mechanics and Physics of Solids* [[paper](https://doi.org/10.1016/j.jmps.2026.106905)]
- [2026] **A novel compact and decoupled XY parallel nanopositioning stage integrated with capacitive displacement sensors** *Precision Engineering* [[paper](https://doi.org/10.1016/j.precisioneng.2026.11.003)]
- [2026] **Applications of Directed Self-Assembly Lithography in Advanced Semiconductor Devices** *Materials* [[paper](https://doi.org/10.3390/ma19214749)]
- [2026] **Nanoisland-decorated inverted pyramid nanocavities: a highly reproducible 3D SERS platform for trace biomarker detection** *Optics & Laser Technology* [[paper](https://doi.org/10.1016/j.optlastec.2026.116940)]
- [2026] **Nanostructuring Semiconductor Surfaces Using Self-Assembled Metal Nanoparticles for Optoelectronic Applications** [[paper](https://arxiv.org/abs/2611.14292)]
- [2026] **Additively manufactured ceramic platforms for miniaturized optical frequency references and robust atomic sensor systems** [[paper](https://arxiv.org/abs/2611.13800)]
- [2026] **Physics-informed Bayesian optimization of high-order harmonic generation in gases** [[paper](https://arxiv.org/abs/2611.14119)]
- [2026] **Structure–property relationships in molecular antimony photoresists for extreme ultraviolet lithography** *Chemical Engineering Journal* [[paper](https://doi.org/10.1016/j.cej.2026.184113)]
- [2026] **A Scalable 5 kW Microwave Discharge Plasma (MDPP) Source for Next-Generation EUV Lithography: Design, Thermal Management, and Spectral Purity Analysis** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24128821)]
- [2026] **TARANG: an open-source, cost-controlled design workflow for silicon nitride microcomb chips** [[paper](https://arxiv.org/abs/2611.16469)]
- [2026] **Quantum field lithography architecture specification EqX Architecture PoC Validation Report Update v.4** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24148853)]
- [2026] **Data-driven non-contiguous photon-energy groups for fast multigroup radiation transport in line-dominated plasmas** *arXiv (Cornell University)* [[paper](https://arxiv.org/abs/2611.15095)]
- [2026] **Optical Representation Neural Networks Enabled by Weakly Supervised Learning** [[paper](https://arxiv.org/abs/2611.18045)]
- [2026] **Breaking the kilowatt barrier: evidence for scalability beyond ASML’s 1 kW EUV power milestone** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.4.041808)]
- [2026] **Regularization of Quantum Leakage Anomalies in Nano-Scale Semiconductor Lithography via Trans-Planckian Horizon Lock Mechanics** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24285897)]
- [2026] **Gas-induced reversible spectral tuning of bound states in the continuum in perovskite metasurfaces** [[paper](https://arxiv.org/abs/2611.24096)]
- [2026] **Computational lithography for large-area stochastic hotspot prediction and improved detection performance** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.26.1.011006)]
- [2026] **Model Augmentation for thermo-mechanical hysteretic dynamics** *arXiv (Cornell University)* [[paper](https://arxiv.org/abs/2611.22413)]
- [2026] **Electron‐beam versus EUV resist sensitivity: Correlations, limitations, and implications for resist screening** *Bulletin of the Korean Chemical Society* [[paper](https://doi.org/10.1002/bkcs.70281)]
- [2026] **MCP-based EUV ptychography with physics-simulation-trained residual learning** [[paper](https://arxiv.org/abs/2611.28912)]
- [2026] **Parallel Two-Photon Lithography: From Optical Nonlinearities to Energy Limits, Dose Control and Throughput Benchmarks** [[paper](https://arxiv.org/abs/2611.29010)]
- [2026] **Dual‐Ligand Engineered Zr 6 Clusters With Regulated Radical Behavior for High‐Resolution Lithography** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.79863)]
- [2026] **Xhaïelūne: Phase-Holonomy Feasibility and Fourier-Certified Lithography - Exact Geometric Criteria, Odd-Junction Symmetry, Complementary Photon Information, and Finite-Dose Risk Certificates for High-NA EUV and Stitched Imaging** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24544093)]
- [2026] **Depth-Engineered Ag Ion Implantation in Pt-W Thin-Film Absorbers for Enhanced Etching and Optical Performance in EUV Masks** *Surfaces and Interfaces* [[paper](https://doi.org/10.1016/j.surfin.2026.111431)]
- [2026] **Feedforward and Sliding Mode Control of a Novel Precision 2‐DoF Reluctance Motion System** *Journal of Dynamic Systems Measurement and Control* [[paper](https://doi.org/10.1002/jdsm.70005)]
- [2026] **Fast and accurate source-mask optimization flow using a unified Abbe-Hopkins framework** *Optics Express* [[paper](https://doi.org/10.1364/oe.616234)]
- [2026] **Autonomous Semiconductor Fab & Lithography Thermal-Resilience OS (Vol. 1): Nanometer Thermal Drift Prediction, Reflexive Thermal Locking (G_lock), and Non-Invasive Shadow-Mode Yield Auditing for 2nm EUV Exposure Stages** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24590654)]
- [2026] **Digital twin for full field-of-view Fraunhofer holographic patterning** [[paper](https://arxiv.org/abs/2610.02518)]
- [2026] **Converting a superseded Raith electron beam pattern generator into an unattended Critical Dimension SEM** [[paper](https://arxiv.org/abs/2610.38203)]
- [2026] **Lithography-free, apodized thickness-shear LiNbO3 resonators for piezoelectric DC-DC power conversion** [[paper](https://arxiv.org/abs/2611.00889)]
- [2026] **Nanophotonic Extreme Ultraviolet Polarimeter** [[paper](https://arxiv.org/abs/2610.27705)]
- [2026] **Resonant dispersive wave emission: a route toward few-cycle, tunable strong-field drivers in the visible** [[paper](https://arxiv.org/abs/2610.15108)]
- [2026] **Entanglement certification of attosecond light fields with photoelectron interferometry** [[paper](https://arxiv.org/abs/2610.31187)]
- [2026] **Optical imaging with only the evanescent fields and without diffraction** [[paper](https://arxiv.org/abs/2610.33720)]
- [2026] **Photochemistry and mechanistic understanding of organometallic photoresists for extreme ultraviolet lithography** *Coordination Chemistry Reviews* [[paper](https://doi.org/10.1016/j.ccr.2026.218693)]
- [2026] **When Can Nanoimprint Compete? Process-Specific Total Cost, Yield Risk, and the Adoption of Canon Nanoimprint Lithography Relative to ASML Deep-Ultraviolet and Extreme-Ultraviolet Lithography** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23694873)]
- [2026] **Elitho: an open-source high-NA EUV lithography simulator** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3110686)]
- [2026] **Impact of mask absorber geometry on imaging stability in extreme-ultraviolet lithography with high numerical aperture** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.4.044401)]
- [2026] **Out-of-band DUV light and standing waves in EUV lithography** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3118425)]
- [2026] **EUV LITHOGRAPHY AND QUANTUM PHASE METROLOGY AT THE LIMIT This working research atlas investigates whether quantum-sensitive phase measurement could discriminate wavefront aberrations in reflective extreme-ultraviolet lithography beyond the information available from optimized classical optical metrology. Its central premise is deliberately conditional: theoretical quantum sensitivity does not imply useful performance in a high-loss EUV optical chain, and phase reconstruction is not equivalent to improved lithographic pattern fidelity. The proposed research program examines multilayer reflection physics, pupil amplitude-phase coupling, photon loss, imperfect detectors, wavefront inverse problems, contamination-film ambiguity, surrogate-to-actinic wavelength transfer, safe feedback, and independent terminal imaging validation. A selective DOI evidence ledger distinguishes previously published optical physics and quantum metrology from untested cross-technology proposals. Four earlier STARLI monographs provide an author-supplied research lineage rather than independent experimental verification.** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23445640)]
- [2026] **EUV holography: a new patterning mode for the PSI interference lithography facility** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3112167)]
- [2026] **Development of CNT-based EUV pellicle for high-power lithography systems** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3119196)]
- [2026] **EUV Lithography and Programmable Nanostructures at the Limit English Introduction and Research Abstract This monograph develops a falsifiable research program for using extreme-ultraviolet lithography to manufacture nanostructures with verified optical, electrical, mechanical, or quantum-sensitive functions. Its premise is deliberately stricter than "smaller features are better." A structure qualifies only when mask intent, exposure, resist chemistry, transferred geometry, and terminal function can be linked through traceable evidence on blind wafer locations. Scientific position The core candidate expression is Y_prog = P(G in Ω_G, F in Ω_F) − λ_D D_stoch − λ_C C_EUV. It treats success as probability mass inside a joint geometry–function acceptance region, discounted by stochastic-defect burden and EUV route cost. All variables, units, normalizations, uncertainty models, and domains must be preregistered. Safety, rights, irreversible harm, missing primary evidence, and terminal functional degradation are hard vetoes that cannot be compensated by a weighted score. Architecture and contents The book contains a scientific-boundary statement, a five-layer architecture, a reading guide, thirty distinct formula derivations, eighty-two chapters with five research sections each, two hundred Research Gates, thirty-three Phoenix Answer Embryos, and two hundred thirty-three Easter-Egg Equations. Every chapter moves from claim and mechanism to experiment, adversarial validation, transfer, and successor use. The single-section-per-page format keeps each decision object visually intact. Layer 01 · Functional grammar: Define geometric primitives, functions, and unacceptable defects before optimization. Layer 02 · Joint stochastic physics: Model source, mask, resist, development, and transfer with visible uncertainty. Layer 03 · Cross-field experiment: Randomize focus and dose across wafer positions and preserve evidence ancestry. Layer 04 · Functional closure: Close the loop on terminal function and distribution tails rather than CD alone. Layer 05 · Portability and succession: Require reconstruction on a second platform and preserve the authority to reject or retire the route. What makes the study testable The minimum prototype prints three parameterized structure families with explicit functional readouts on the same wafer, randomizes focus and dose, and holds out fields from model fitting. A mature design-rule-plus-OPC flow and an electron-beam small-batch route serve as strong comparators. The claim fails when gains disappear outside selected fields, when rare fatal defects are dominated by unmodeled stochasticity, when pattern transfer destroys the functional benefit, or when the cost ceiling is exceeded. Evidence and DOI strategy DOI-bearing sources anchor EUV image formation, stochastic resist physics, secondary-electron chemistry, mask three-dimensional effects, curvilinear inverse lithography, actinic inspection, and nanoscale metrology. Citations support known mechanisms and constraints; they do not convert proposed results into completed experiments. The companion workbook maps DOI records, chapter interfaces, equations, and all Research Gates. Central deliverable The final Phoenix Answer Embryo is the Programmable EUV Structure Atlas: a reconstructable evidence object binding layout grammar, process windows, stochastic defects, terminal functions, negative cases, and successor decisions. Its deepest criterion is not permanence. It is whether a later team can reproduce, refute, fork, or responsibly retire the work without needing the original authors. Selected DOI anchors R01 — Extreme ultraviolet lithography. Nature Reviews Methods Primers 4, 84 (2024). 10.1038/s43586-024-00361-z R02 — Lithography at EUV wavelengths. Nature Photonics 4, 809–811 (2010). 10.1038/nphoton.2010.277 R03 — Lithography gets extreme. Nature Photonics 4, 24–26 (2010). 10.1038/nphoton.2009.251 R04 — Pushing the limits of lithography. Nature 406, 1027–1031 (2000). 10.1038/35023233 R05 — Beyond EUV lithography: a comparative study of efficient photoresists' performance. Scientific Reports 5, 9235 (2015). 10.1038/srep09235 R06 — Key Role of Very Low Energy Electrons in Tin-Based Molecular Resists for EUV Nanolithography. ACS Applied Materials & Interfaces (2020). 10.1021/acsami.9b19004 R07 — Mean Free Path of Electrons in Organic Photoresists for EUV Lithography. ACS Applied Materials & Interfaces (2023). 10.1021/acsami.3c05884 R08 — Extreme Ultraviolet Lithographic Performance and Reaction Mechanism of Polymeric Resist. Chemistry of Materials (2024). 10.1021/acs.chemmater.3c02628 R09 — In Situ Analysis of Electron-Induced Chemical Transformations in Hybrid Thin Films. ACS Applied Materials & Interfaces (2025). 10.1021/acsami.4c19426 R10 — Effect of Networking Density on Molecular Layer Deposited Alucone Resists. ACS Applied Materials & Interfaces (2025). 10.1021/acsami.5c13361 R11 — Contribution of EUV resist counti** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23395509)]
- [2026] **Low-n/mid-k mask absorber process development for high-NA EUV lithography** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3118173)]
- [2026] **Screening of Deep Ultraviolet Plasmonic Materials for Enhanced High-Order Harmonic Generation in the Extreme Ultraviolet** *ACS Applied Optical Materials* [[paper](https://doi.org/10.1021/acsaom.6c00527)]
- [2026] **Analysis of pattern-dependent variation transfer in dry and wet metal oxide resist processes for EUV lithography** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3117432)]
- [2026] **Sequential functionalization of poly(4-hydroxystyrene) with trimethylstannoxy and tert-butoxycarbonyl groups as a design strategy for polymers with potential applicability in EUV lithography** *Polymer* [[paper](https://doi.org/10.1016/j.polymer.2026.131017)]
- [2026] **Imaging near the resolution limit: from Abbe’s theory on microscopy to high-NA EUV lithography** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3135538)]
- [2026] **Technology readiness of PFAS-free lithography materials: an anonymized survey of resist and ancillary material maturity** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.4.040901)]
- [2026] **Enhancements of EUV optics at ZEISS and future developments** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3111154)]
- [2026] **Enabling an accelerated pathway within the U.S. for learning on low-NA EUV and high-NA EUV, and what’s next** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3116236)]
- [2026] **Wafer topography effects on high-NA lithography with metal oxide resists: impact and rectification** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3119020)]
- [2026] **High-NA EUV capabilities for volume manufacturing** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3119664)]
- [2026] **Enhanced durability and optical performance of CNT-based EUV pellicles** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3118154)]
- [2026] **Design and evaluation of novel capping layers for advanced EUV masks** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3118005)]
- [2026] **Multilayer graphene EUV pellicle: plasma CVD synthesis, scalable transfer, and commercialization roadmap** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3118160)]
- [2026] **Effective medium optics for high-NA and large area EUV transmissive flat lenses** *Advances in X-Ray/EUV Sources, Optics, and Components* [[paper](https://doi.org/10.1117/12.3115559)]
- [2026] **Hydrogen plasma exposure methodology for accelerated durability evaluation of CNT EUV pellicles** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3117849)]
- [2026] **Plasma etching profile control of next-generation absorbers for high-NA EUV photomasks** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3118998)]
- [2026] **Accelerating EUV metal oxide resist development via physicochemical feature-enhanced machine learning** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3118009)]
- [2026] **EUV mask defectivity assessment through PDM characterization study (Part I)** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3111283)]
- [2026] **Systematic study of vector- and pixel-based MPC for curvature control in high-NA EUV masks** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3114380)]
- [2026] **Sub-Nanometer Patterning and Defect Healing of Post-Silicon Tensor Architectures via Phase-Squeezed Dynamical Casimir EUV and Phononic Annealing** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23678722)]
- [2026] **Realization of “Region Solar Cell” With 70% Theoretical Energy Conversion Efficiency** *Energy Science & Engineering* [[paper](https://doi.org/10.1002/ese3.70686)]
- [2026] **Atomic layer deposition approaches for future extremely scaled microelectronic devices** *Low-Dimensional Materials and Devices* [[paper](https://doi.org/10.1117/12.3114668)]
- [2026] **Exploring frequency doubling in EUVL: solutions and limitations** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3111063)]
- [2026] **Charged Boundaries** *IGI Global eBooks* [[paper](https://doi.org/10.4018/979-8-2600-0423-4.ch001)]
- [2026] **Optimization of positive-tone metal-oxide resist process for high-NA DRAM applications** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3118464)]
- [2026] **Precise calculations of atomic parameters for Xe VIII ions** *Atomic Data and Nuclear Data Tables* [[paper](https://doi.org/10.1016/j.adt.2026.101840)]
- [2026] **Resonant electron engineering for next-generation EUVL photoresists** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3118001)]
- [2026] **Optical Mirrors** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23551401)]
- [2026] **Investigation of anamorphic reductions in hyper-NA EUV** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3113607)]
- [2026] **Multi‑column e-beam inspection as a production solution for advanced EUV reticle manufacturing** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3117812)]
- [2026] **The particle removal tool: dry cleaning of advanced photomasks** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3114455)]
- [2026] **Progress in SADP technology for nanoimprint templates toward sub-10 nm patterning capability** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3118718)]
- [2026] **Three-dimensional nanogap substrate for metal-enhanced fluorescence-based ultra-sensitive detection of trace ammonia** *Spectrochimica Acta Part A Molecular and Biomolecular Spectroscopy* [[paper](https://doi.org/10.1016/j.saa.2026.128993)]
- [2026] **Hierarchical plasmonic nanodome-nanorod architectures for label-free SERS detection of cotinine with ELISA-validated tobacco exposure assessment in human biofluids** *Surfaces and Interfaces* [[paper](https://doi.org/10.1016/j.surfin.2026.111143)]
- [2026] **Feuille de Route pour l'Avènement d'une Civilisation Planétaire à Résonance Métrique-Affine et Inertie Nulle** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23690280)]
- [2026] **Development and performance of a university-scale extreme ultraviolet (EUV) lithography source** *Review of Scientific Instruments* [[paper](https://doi.org/10.1063/5.0314577)]
- [2026] **Irradiation-Source-Dependent Tone Conversion in Dry-Deposited Halogenated Amorphous Zeolitic Imidazolate Framework Resistsfor Electron-Beam and Extreme Ultraviolet Lithography** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.6c16414)]
- [2026] **Charged Boundaries: Semiconductor Plasma and Quantum Devices** *IGI Global eBooks* [[paper](https://doi.org/10.4018/979-8-2600-0423-4.ch001)]
- [2026] **High conversion efficiency of extreme ultraviolet light generation at 11 nm from a laser-produced Xe plasma** *Journal of Physics B Atomic Molecular and Optical Physics* [[paper](https://doi.org/10.1088/1361-6455/aeb082)]
- [2026] **A Two-Mirror Faceted Projection System for EUV Lithography** [[paper](https://arxiv.org/abs/2609.11299)]
- [2026] **Adaptive Substrate Support Based on Thin-Film Piezoelectric Actuators** [[paper](https://arxiv.org/abs/2609.18653)]
- [2026] **Quantitative Fabrication-Error Reduction in Optomechanical Crystal using Proximity Error Correction** [[paper](https://arxiv.org/abs/2609.10741)]
- [2026] **Topological Lithography via External Field: Creating Topological States Anywhere Beyond the Edge** [[paper](https://arxiv.org/abs/2609.02670)]
- [2026] **Optical design for implementing non-collinear circularly polarized high harmonic generation in an enhancement cavity** [[paper](https://arxiv.org/abs/2609.10235)]
- [2026] **Attosecond correlation interferometry** [[paper](https://arxiv.org/abs/2609.37838)]
- [2026] **Metaphotonics for High-Harmonic Generation** [[paper](https://arxiv.org/abs/2609.38727)]
- [2026] **Amorphous insulating MoS_x films deposited by magnetron sputtering as a low-index optical coating** [[paper](https://arxiv.org/abs/2609.24326)]
- [2026] **Reciprocal asymmetric transmission in self-shadowed metallized gratings** [[paper](https://arxiv.org/abs/2609.01755)]
- [2026] **Transient High-Harmonic Generation from Solids: From Spectroscopy and Control to Programmable Emission** [[paper](https://arxiv.org/abs/2609.20085)]
- [2026] **SHRAV: State-Hypothesis-Reason-Action-Verify Framework for Physical Modeling and Inverse Design** [[paper](https://arxiv.org/abs/2609.27621)]
- [2026] **3D scattered light imaging: extracting 3D fiber orientations from 1D line profiles in brain imaging** [[paper](https://arxiv.org/abs/2609.03764)]
- [2026] **A 0.35 mm Silicon Carbide Diffractive Waveguide with Dual Parameter Apodization for Full Color Augmented Reality** [[paper](https://arxiv.org/abs/2609.07648)]
- [2026] **Stitch-Free, Diamond-Scribed Silicon Nitride Photonic Integrated Circuits for the Visible Band** [[paper](https://arxiv.org/abs/2609.17480)]
- [2026] **Contact lens with stretchable distributed-feedback laser for intraocular pressure monitoring** [[paper](https://arxiv.org/abs/2609.34476)]
- [2026] **Conceptual design and component development of vacuum chamber for OIST-EUV lithography** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3118548)]
- [2026] **The ASML Monopoly: Platform and Ecosystem Leadership in EUV Lithography** *Communications of the ACM* [[paper](https://doi.org/10.1145/3838602)]
- [2026] **Optical components for lithography systems using cordierite ceramics** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3118544)]
- [2026] **Laboratory-scale dual-pulse laser-produced plasma extreme ultraviolet source with continuous target replenishment using a tin-coated rotating disk** *Vacuum* [[paper](https://doi.org/10.1016/j.vacuum.2026.115811)]
- [2026] **Advantages and challenges of actinic inspection systems in EUV mask technology** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3118583)]
- [2026] **Development of inspection conditions for phase-shift EUV masks and curvilinear patterns** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3118073)]
- [2026] **More is not always better: Dissociative photoionization limits the EUV absorbing photoacid generator pentafluorophenyl triflate in photolithography** *AIP Publishing* [[paper](https://doi.org/10.60893/figshare.jcp.c.8692498)]
- [2026] **A lab-scale EUV high-intensity exposure setup for small-spot exposures and angular-resolved photoelectron spectroscopy** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3119885)]
- [2026] **Development of a high-precision mirror positioning mechanism** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3118552)]
- [2026] **Development status and HVM progress of CNT pellicles** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3118592)]
- [2026] **Thermodynamic scaling laws and ionization kinetics of laser-produced tin plasmas at various pressures and irradiating laser energies** *Science China Physics Mechanics and Astronomy* [[paper](https://doi.org/10.1007/s11433-026-3073-9)]
- [2026] **Project Ouroboros: An Open-Source Systems Engineering Framework for Sterile, Neuromorphic Biostructures via Semiconductor-Biotech Lithographic Convergence** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.22824831)]
- [2026] **Ellipsometric Detection of Hydrogen Permeation Through Ultrathin Al2O3 and Y2O3 Layers** [[paper](https://doi.org/10.3990/1.9789036574396)]
- [2026] **Molecular dynamics simulations for atomic-scale surface engineering toward intelligent adaptive manufacturing** *Journal of Manufacturing Processes* [[paper](https://doi.org/10.1016/j.jmapro.2026.09.011)]
- [2026] **Tunable Positive/Negative Tone Switching in Sn-Based Extreme Ultraviolet Lithography Dry Resists: Mechanism and Sub-7 nm Patterning** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.6c17078)]
- [2026] **Parameter optimization of extreme ultraviolet radiation from lithium targets driven by short-wavelength solid-state lasers** *Chinese Physics B* [[paper](https://doi.org/10.1088/1674-1056/aeab59)]
- [2026] **Optimization of hydrogen buffer gas on tin transport for extreme ultraviolet lithography** *Physics of Fluids* [[paper](https://doi.org/10.1063/5.0323520)]
- [2026] **Revealing Structure-Driven Performance of Molecular-Atomic Layer Deposited Resists for Extreme Ultraviolet Lithography through In Situ Analysis** *ACS Nano* [[paper](https://doi.org/10.1021/acsnano.6c10856)]
- [2026] **Enhanced durability of carbon nanotube pellicles for EUV lithography** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3118212)]
- [2026] **Interpretable Grey Box AI for Plasma Deposited Thin Films in the Era of EUV Lithography** *IEEE International Conference Nanomaterials: Applications & Properties (NAP)* [[paper](https://doi.org/10.1109/nap71892.2026.11768698)]
- [2026] **Comprehensive patterning and correction assessments for high-NA EUV masks to meet next-generation technical needs** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3118022)]
- [2026] **Pulse-Duration Control of Subcycle Multiband Electron Dynamics Extends the High-Harmonic Cutoff in a Light-Driven Insulator** [[paper](https://arxiv.org/abs/2608.06129)]
- [2026] **Vertical Gallium Oxide Isolated Source Electrode Field Effect Transistors (ISEFET) Without Planarization or Mid-Gap Acceptor Blocking Layers** [[paper](https://arxiv.org/abs/2608.12797)]
- [2026] **A Passive Daytime Colored Radiative Cooler with DBR-Engineered Color Selectivity** [[paper](https://arxiv.org/abs/2608.15566)]
- [2026] **Active Control of Extreme Ultraviolet Photon Flux and Resolution with a Plane Ruled Reflection Grating Spectrometer that Measures Diverging High-Harmonics** [[paper](https://arxiv.org/abs/2608.07441)]
- [2026] **Micro- and nanoscale focusing across the XUV range of the ASTRID2 light source with a capillary optic** [[paper](https://arxiv.org/abs/2608.13128)]
- [2026] **Topologically Configurable Nonlinear Vortex Generation at van der Waals Heterostructures** [[paper](https://arxiv.org/abs/2608.16105)]
- [2026] **Freeform super-oscillatory optics for CMOS-integrated THz super-resolution imaging** [[paper](https://arxiv.org/abs/2608.04711)]
- [2026] **A high-Q Split Cavity Enabling Independent Electrical Tuning of two Quantum Dots** [[paper](https://arxiv.org/abs/2608.02388)]
- [2026] **Inverse mask design for interference lithography using automatic differentiable wave propagation** [[paper](https://arxiv.org/abs/2608.05488)] [[code](https://github.com/chuntian236/holography-optimization.git)]
- [2026] **Experimental verification of sub-resolution grating on a low-n mask using high-NA extreme ultraviolet lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.4.041803)]
- [2026] **Direct printing of metasurfaces using formulated optical materials** *Nature Protocols* [[paper](https://doi.org/10.1038/s41596-026-01407-0)]
- [2026] **Remarkable Enhancement of High Harmonic Generation from Superhard Material under High Pressure** [[paper](https://arxiv.org/abs/2608.18905)]
- [2026] **Electric-Field-Induced Second Harmonic Generation at a Reconfigurable LaAlO_3/SrTiO_3 Nanojunction** [[paper](https://arxiv.org/abs/2608.21065)]
- [2026] **Density-gradient effect in high-harmonic generation in gases** [[paper](https://arxiv.org/abs/2608.28032)]
- [2026] **Strong suppression of the photonic density of states in three-dimensional disordered silicon networks** [[paper](https://arxiv.org/abs/2609.00432)]
- [2026] **Metasurfaces for deep and extreme ultraviolet optics: a review** *Moore and More* [[paper](https://doi.org/10.1007/s44275-026-00050-x)]
- [2026] **Evaluation of next generation EUV lithography wavelengths from material property perspectives** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.4.041804)]
- [2026] **The High-NA EUV Lithography: Architecture and Operation in ASML TwinScan EXE:5000 Systems** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21485922)]
- [2026] **From Lithography to Nanoimprint: Physics-Based, Data-Driven, and Hybrid Frameworks for Defect Prediction in Advanced Patterning Technologies** *Electronics* [[paper](https://doi.org/10.3390/electronics15153355)]
- [2026] **Physics-Informed Neural Operator for Warm-Starting Background-Decomposed and Preconditioned PSFD: Enabling Scalable 3-D EUV Mask Simulation** [[paper](https://arxiv.org/abs/2607.25330)]
- [2026] **Weak-Strong Steady-State Microbunching Accelerator Light Source** [[paper](https://arxiv.org/abs/2607.09243)]
- [2026] **Transmissive extreme ultraviolet metagrating** [[paper](https://arxiv.org/abs/2607.06174)]
- [2026] **All-Optical Single-Shot Temporal Characterization of SASE FEL Pulses Using Double-Blind Holography** [[paper](https://arxiv.org/abs/2608.00153)]
- [2026] **Sequential Multi-Step Nanoimprint Lithography Fabrication of Zero-Mode Waveguide Nanoaperture Arrays to Enhance Single Molecule Fluorescence Detection** [[paper](https://arxiv.org/abs/2607.09141)]
- [2026] **Controlled generation of high-harmonic spatiotemporal optical vortices** [[paper](https://arxiv.org/abs/2608.00233)]
- [2026] **Asymmetric high-harmonic generation from subwavelength bianisotropic resonators** [[paper](https://arxiv.org/abs/2607.08715)]
- [2026] **Near single-cycle pulse generation using a cascaded all-bulk multi-pass cell compression system** [[paper](https://arxiv.org/abs/2607.29372)]
- [2026] **Inverse-designed photonic interfaces beyond eigenmode expansion limits** [[paper](https://arxiv.org/abs/2607.06243)]
- [2026] **Tellurium Metasurface Beam Splitter with Pulse Laser-Controlled Anisotropy** [[paper](https://arxiv.org/abs/2607.11265)]
- [2026] **Robust Fano-like Antiresonances in Large-Area Au-coated Ag-Nanoisland Ensembles** [[paper](https://arxiv.org/abs/2607.16525)]
- [2026] **Engineering Disordered Many-particle Plasmonic Nanoclusters for Wafer-scale Uniform and Giant Electromagnetic Field Enhancement** [[paper](https://arxiv.org/abs/2607.06003)]
- [2026] **Optical Fourier Surfaces for Free-Space Computer-Generated Holography** [[paper](https://arxiv.org/abs/2607.09307)]
- [2026] **Digitally Programmable Photochromic Hydrogel Contact Lenses as Light-Adaptive Artificial Irises** [[paper](https://arxiv.org/abs/2607.20770)]
- [2026] **SiMOS quantum-dot spin qubits enabled by extreme-ultraviolet lithography** *arXiv (Cornell University)* [[paper](https://arxiv.org/abs/2607.13121)]
- [2026] **Analytical synthesis of an aplanatic two-mirror objective for EUV lithography** *Optical Engineering* [[paper](https://doi.org/10.1117/1.oe.65.7.075105)]
- [2026] **Directed self-assembly of linear and Janus-type bottlebrush block copolymers for enhanced EUV lithography pattern quality** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.3.031608)]
- [2026] **Synergistic Tripartite Molecular Design of Halogen‐Engineered Organotin Clusters Enabling 10 mJ cm <sup>−2</sup> EUV Lithography** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.77153)]
- [2026] **Atomically Precise Ti–Zr Heterometallic Oxo Clusters for High‐Sensitivity and High‐Resolution Single‐Component Extreme Ultraviolet Photoresists** *Chemistry - A European Journal* [[paper](https://doi.org/10.1002/chem.71458)]
- [2026] **Top-profile-prior-constrained inversion for bottom-parameter reconstruction of extreme ultraviolet mask phase defects** *Applied Optics* [[paper](https://doi.org/10.1364/ao.609068)]
- [2026] **An exit transmission window for mirrorless EUV and soft-x-ray lithography: hermetically separating a dense superfluorescent gain medium from the vacuum while transmitting the amplified beam** [[paper](https://doi.org/10.31224/7628)]
- [2026] **Optical study of beyond EUV mask and mirrors** [[paper](https://doi.org/10.31224/7648)]
- [2026] **Tin-coordinated hybrid photoresists for dose-efficient EUV lithography** *Chemical Engineering Journal* [[paper](https://doi.org/10.1016/j.cej.2026.179809)]
- [2026] **High-NA EUV Lithography** [[paper](https://doi.org/10.31224/7350)]
- [2026] **Dynamic Topological Light Control in Reconfigurable Non-Hermitian Metastacks** [[paper](https://arxiv.org/abs/2606.29996)]
- [2026] **Precise one-dimensional nanochannels in transition metal dichalcogenides as building blocks for advanced nanophotonics** [[paper](https://arxiv.org/abs/2606.24252)]
- [2026] **Microfabricated Au and Au/graphene bilayer platelets for levitation experiments** [[paper](https://arxiv.org/abs/2606.30591)]
- [2026] **Co-optimization of Diffusive and Tomographic Blur in Computed Axial Lithography via Experimental Kernel Identification** [[paper](https://arxiv.org/abs/2606.04174)]
- [2026] **Stable, bidirectional electro-optic transduction in thin film lithium tantalate** [[paper](https://arxiv.org/abs/2606.12726)]
- [2026] **Low Distortion Fusion Bonding using Pneumatically Warped Wafers** [[paper](https://arxiv.org/abs/2606.04625)]
- [2026] **Gradient-based inverse lithography for EUV masks via the waveguide method and a physics-informed neural operator** [[paper](https://arxiv.org/abs/2606.25753)]
- [2026] **40% boost in extreme ultraviolet conversion efficiency via simultaneous dual-beam 2-μm laser irradiation** [[paper](https://arxiv.org/abs/2606.08045)]
- [2026] **Pseudo-spectral frequency-domain method with background field decomposition and Green's function preconditioner for electromagnetic scattering problem in EUV lithography** [[paper](https://arxiv.org/abs/2606.25541)]
- [2026] **Deterministic Single-Photon Emitter Arrays in Hexagonal Boron Nitride by Carbon-Assisted Focused Ion Beam Engineering** [[paper](https://arxiv.org/abs/2606.12304)]
- [2026] **Integration of diamond nanobeams with SnVs on Al2O3 waveguides for scalable quantum photonic chip application** [[paper](https://arxiv.org/abs/2606.18711)]
- [2026] **Extreme-ultraviolet optical response of atomically-thin molybdenum disulfide** [[paper](https://arxiv.org/abs/2606.14527)]
- [2026] **Emergence of Gaussian entanglement and non-Gaussianity in high-harmonic generation driven by bright squeezed light** [[paper](https://arxiv.org/abs/2606.22714)]
- [2026] **Enhancing Co-packaging Optics Enabled Silicon Photonics Security Assurance Hardware Fingerprinting** [[paper](https://arxiv.org/abs/2606.27612)]
- [2026] **Scalable Fabrication of Thermally Reconfigurable Ge Metasurfaces Using Stencil Lithography for Mid-Infrared Molecular Sensing** [[paper](https://arxiv.org/abs/2606.14595)]
- [2026] **Plasma Etch Process Optimization for Photonic-Grade Diamond-on-Insulator Substrates and Thickness Evaluation using Colorimetry** [[paper](https://arxiv.org/abs/2606.20412)]
- [2026] **Generation and characterization of Ho: YLF solid-state laser-driven tin plasma for EUV lithography** *Chip* [[paper](https://doi.org/10.1016/j.chip.2026.100213)]
- [2026] **FWave: a fast 3D resist model with dual-branch architecture for EUV lithography simulation** *Optics Express* [[paper](https://doi.org/10.1364/oe.603845)]
- [2026] **Illuminating the Challenges in Extreme Ultraviolet Patterning Materials** *Chemistry of Materials* [[paper](https://doi.org/10.1021/acs.chemmater.5c02771)]
- [2026] **Extreme value analysis of stochastic defects in extreme ultraviolet line-space patterns using the Gumbel distribution** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.2.024003)]
- [2026] **Active phase engineering of extreme ultraviolet masks for mitigating pitch-dependent image split** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.2.024402)]
- [2026] **Hydrogen Radical Permeation Dynamics through Ultrathin ALD Al <sub>2</sub> O <sub>3</sub> Layers Revealed by In Situ Ellipsometry** *The Journal of Physical Chemistry C* [[paper](https://doi.org/10.1021/acs.jpcc.6c00522)]
- [2026] **Illumination coherence-controlled power-spectral-density of roughness-induced scattering determines the detectability of phase defects in EUV lithography** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae8065)]
- [2026] **Shadow‐Free Back‐Contact Perovskite Thin‐Film Detectors for Direct Extreme‐Ultraviolet and Soft X‐Ray Sensing** *Advanced Materials Interfaces* [[paper](https://doi.org/10.1002/admi.70578)]
- [2026] **Impact of Laser Pulse Duration on EUV and BEUV Laser-Produced Plasma Sources for Lithography** *IEEE International Conference on Plasma Science (ICOPS)* [[paper](https://doi.org/10.1109/icops53334.2026.11660307)]
- [2026] **Wideband Balanced Photodetectors for Classical and Quantum Light Detection from Optical, EUV, to X-rays** [[paper](https://arxiv.org/abs/2605.24199)]
- [2026] **Holographic EUV Lithography at 40 nm Resolution** [[paper](https://arxiv.org/abs/2605.21430)]
- [2026] **Toroidal pulse enhanced XUV generation** [[paper](https://arxiv.org/abs/2605.31428)]
- [2026] **Design strategies for efficient, fabrication-feasible extreme-ultraviolet metalens** [[paper](https://arxiv.org/abs/2605.10532)]
- [2026] **Fully coherent short wavelength free-electron laser driven by a single sub-microjoule seed** [[paper](https://arxiv.org/abs/2605.27821)]
- [2026] **Deterministic positioning of circular Bragg gratings using atomic force lithography for high-performance quantum dot light sources** [[paper](https://arxiv.org/abs/2605.03672)]
- [2026] **Scalable Liquid-Crystal Integrated Silicon Nitride Photonic Circuits for Reconfigurable Quantum Interference** [[paper](https://arxiv.org/abs/2605.07281)]
- [2026] **Robustness of bound states in the continuum in metasurface based on Ge_2Sb_2Te_5 versus structural imperfections** [[paper](https://arxiv.org/abs/2605.05779)]
- [2026] **Nanoscopic Multiplexing Optical Data Storage via Chip Fabrication** [[paper](https://arxiv.org/abs/2605.29999)]
- [2026] **Data‐driven elemental descriptors for rational design of high‐sensitivity extreme ultraviolet photoresists** *Smart Molecules* [[paper](https://doi.org/10.1002/smo2.70056)]
- [2026] **Driver wavelength and intensity dependence of extreme ultraviolet emission from laser-produced tin microdroplet plasmas** *Optics Express* [[paper](https://doi.org/10.1364/oe.598783)]
- [2026] **Hydrophilicity-Tuned Iodine-Containing Quasi-Alternating Copolymers for Extreme Ultraviolet Lithography** *ACS Applied Polymer Materials* [[paper](https://doi.org/10.1021/acsapm.6c00652)]
- [2026] **The Helical Structure of Light and the Physical Limit of Extreme Ultraviolet Lithography — A Systematic Analysis Based on the Xu Ratio** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.20431805)]
- [2026] **Multi-diagnostic characterization of laser-produced tin plasmas for EUV lithography** *Journal of Applied Physics* [[paper](https://doi.org/10.1063/5.0325233)]
- [2026] **Focusing extreme ultraviolet metagrating for attosecond spectroscopy** [[paper](https://doi.org/10.1117/12.3099484)]
- [2026] **Source-position-dependent transmission cross coefficient formula including polarization and mask three-dimensional effects in high-numerical-aperture extreme ultraviolet lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.3.031604)]
- [2026] **High-sensitivity extreme ultraviolet photoresists based on heteroleptic Sn complexes** *Chemical Engineering Journal* [[paper](https://doi.org/10.1016/j.cej.2026.177523)]
- [2026] **Influence of the beam profile and spectral bandwidth on interference lithography system based on table-top HHG EUV source** *Optics & Laser Technology* [[paper](https://doi.org/10.1016/j.optlastec.2026.115449)]
- [2026] **Extreme Ultraviolet Light-Triggered Reaction Cascades in Hybrid Metal Halide Photoresists** *ChemRxiv* [[paper](https://doi.org/10.26434/chemrxiv.15003505/v1)]
- [2026] **Spatiotemporal pulse-shaping effects on 4-μm laser-driven Sn microdroplet plasmas for extreme ultraviolet emission** *Chinese Physics B* [[paper](https://doi.org/10.1088/1674-1056/ae74c1)]
- [2026] **Machine learning enhanced optical proximity correction modeling for high-NA EUV lithography** [[paper](https://doi.org/10.1117/12.3093470)]
- [2026] **Production high-NA EUV stitch coloring and physical verification for physical design and mask synthesis** [[paper](https://doi.org/10.1117/12.3089712)]
- [2026] **Optical proximity correction based on the direct use of rigorous electromagnetic simulation** [[paper](https://doi.org/10.1117/12.3091028)]
- [2026] **Submicrometer focusing of isolated attosecond XUV pulses approaching 10^{16} W/cm^2** [[paper](https://arxiv.org/abs/2604.25485)]
- [2026] **Nanoscale electrothermal-switch superconducting diode for electrically programmable superconducting circuits** [[paper](https://arxiv.org/abs/2604.12313)]
- [2026] **Probing of Core Excitons in Solid NaF with Polarization-Selective Attosecond Time-Resolved Four-Wave Mixing Spectroscopy** [[paper](https://arxiv.org/abs/2604.06112)]
- [2026] **Photon density of states engineering with generative inverse design for scalable 3D photonic metamaterials** [[paper](https://arxiv.org/abs/2604.07111)]
- [2026] **The 2D approximation quickly breaks down in reflection ptychography** [[paper](https://arxiv.org/abs/2604.05989)]
- [2026] **High intensity attosecond beamline for XUV pump XUV probe measurements with photon energies up to 150 eV** [[paper](https://arxiv.org/abs/2604.12602)]
- [2026] **Attosecond quantum spectroscopy with entangled photon pairs** [[paper](https://arxiv.org/abs/2604.06707)]
- [2026] **Generating intense attosecond pulses and vectorizing polarization states from laser-plasma interactions** [[paper](https://arxiv.org/abs/2604.00622)]
- [2026] **High-Integration multimode waveguide grating based CWDM4 MUX/DEMUX with Flat Wide Passband and Ultra-Low Crosstalk for 2xFR4 Module Applications** [[paper](https://arxiv.org/abs/2604.14954)]
- [2026] **Disentangling the Effect of Ionic Coupling and Multiple Interfering Terms in Attosecond Molecular Interferometry** [[paper](https://arxiv.org/abs/2604.23441)]
- [2026] **Deterministic Transferable Planar Dielectric Mirrors for Investigating Strong Light-Matter Coupling** [[paper](https://arxiv.org/abs/2604.23062)]
- [2026] **End-to-End Physical Design Automation Flow for Yield-Optimized Inverse-Designed Large-Scale Electronic-Photonic Integrated Circuits** [[paper](https://arxiv.org/abs/2604.15493)]
- [2026] **Stark-tunable O-band single-photon sources based on deterministically fabricated quantum dot--circular Bragg gratings on silicon** [[paper](https://arxiv.org/abs/2604.23422)]
- [2026] **Digital nanophotonic biosensing empowered by silicon Mie voids** [[paper](https://arxiv.org/abs/2604.01182)]
- [2026] **Transmission Electron Microscopy Unraveled Ionic Oxygen-Affinity Engineering of Metal Oxo Clusters with Extreme Ultraviolet Lithography Activity** *ACS Nano* [[paper](https://doi.org/10.1021/acsnano.6c02004)]
- [2026] **EUV mask modeling based on a wide-angle full-vector beam propagation method** *Optics Express* [[paper](https://doi.org/10.1364/oe.581617)]
- [2026] **Accelerated Hydrogen-Plasma Screening of Nanoscale Protective Layers for EUV Pellicle Reliability** *ACS Applied Nano Materials* [[paper](https://doi.org/10.1021/acsanm.6c00971)]
- [2026] **Three-Dimensional Nanopatterning Using Extreme Ultraviolet Colloidal Talbot Lithography** *Nano Letters* [[paper](https://doi.org/10.1021/acs.nanolett.6c01662)]
- [2026] **Thermal atomic layer deposition of SiNx protective coatings for hydrogen plasma-resistant carbon nanotube pellicles** *Applied Surface Science* [[paper](https://doi.org/10.1016/j.apsusc.2026.166963)]
- [2026] **Theoretical Investigation on Lithographic Properties of Zinc–Oxo and Cadmium–Oxo Clusters Ligated with Differently Substituted Benzoic Acids** *Langmuir* [[paper](https://doi.org/10.1021/acs.langmuir.5c05892)]
- [2026] **Free-standing hybrid Zr/NGF filter for high-power EUV purification in EUV lithography** *Diamond and Related Materials* [[paper](https://doi.org/10.1016/j.diamond.2026.113661)]
- [2026] **Benefits of mask3D effects in high-NA and hyper-NA EUV lithography** [[paper](https://doi.org/10.1117/12.3089937)]
- [2026] **Metal oxide dry resist precursor requirement and advantage towards high-NA EUV lithography** [[paper](https://doi.org/10.1117/12.3087005)]
- [2026] **Step-resolved outgassing behavior in EUV lithography: correlation with photoresist composition** [[paper](https://doi.org/10.1117/12.3088210)]
- [2026] **Sequence-defined polypeptoid resists for molecularly precise stochastic control and mechanistic innovation in EUV lithography** [[paper](https://doi.org/10.1117/12.3090186)]
- [2026] **Overcoming pattern collapse in metal oxide resists using a new rinse technology for EUV lithography** [[paper](https://doi.org/10.1117/12.3090741)]
- [2026] **Enabling next-generation logic scaling: advanced patterning strategies for high-NA EUV lithography at the 2nm threshold** [[paper](https://doi.org/10.1117/12.3089608)]
- [2026] **Holistic process strategies for high-resolution lithography of CARs: electron beam lithography study** [[paper](https://doi.org/10.1117/12.3091465)]
- [2026] **A High-Resolution EUV Zinc-Oximate Resist: Why Post-exposure Bake Fails to Improve Lithography Performance** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21406773)]
- [2026] **A High-ResolutionEUV Zinc-Oximate Resist: Why Post-exposureBake Fails to Improve Lithography Performance** *Figshare* [[paper](https://figshare.com/articles/journal_contribution/A_High-Resolution_EUV_Zinc-Oximate_Resist_Why_Post-exposure_Bake_Fails_to_Improve_Lithography_Performance/32127449)]
- [2026] **Design and performance of organic metal resists for next-generation EUV** [[paper](https://doi.org/10.1117/12.3090934)]
- [2026] **EUV mask patterning by using MBMW for memory** [[paper](https://doi.org/10.1117/12.3093360)]
- [2026] **Plasma‐Sequence‐Engineered Atomic Layer Deposition of Ultra‐Thin SiN <sub>x</sub> for Enhanced Etching Resistance in Extreme Ultraviolet Pellicles** *Advanced Materials Interfaces* [[paper](https://doi.org/10.1002/admi.202501045)]
- [2026] **From phase engineering to system implementation: A review on the design, fabrication, and applications of metalenses** *Sensors and Actuators A Physical* [[paper](https://doi.org/10.1016/j.sna.2026.117847)]
- [2026] **Characterizing underlayer properties for EUV lithography via resonant soft x-ray reflectivity** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3090179)]
- [2026] **Patterning technology for nanoimprint templates in the angstrom era** *SPIE Novel Patterning Technologies* [[paper](https://doi.org/10.1117/12.3093468)]
- [2026] **Physics-Informed Neural Systems for the Simulation of EUV Electromagnetic Wave Diffraction from a Lithography Mask** [[paper](https://arxiv.org/abs/2603.15584)]
- [2026] **A Dual-Sideband Attosecond Interferometry Setup** [[paper](https://arxiv.org/abs/2603.27477)]
- [2026] **Technical design report of a complete and compact broadband high-harmonics femtosecond beamline based on a modular hollow waveguide for photons generation centered on the upper region of the extreme ultraviolet spectral range** [[paper](https://arxiv.org/abs/2603.05431)]
- [2026] **Photonic nanojets as emergent free-space power flux funnels** [[paper](https://arxiv.org/abs/2603.10831)]
- [2026] **Reconfigurable and Recyclable Low-Threshold Quasi-BIC Lasers via a Tunable polymer Coating** [[paper](https://arxiv.org/abs/2603.16422)]
- [2026] **Manufacturable blazed metasurface gratings designed by 3D topology optimization model** [[paper](https://arxiv.org/abs/2603.14013)]
- [2026] **Quantum Sensing of Birefringence Beyond the Classical Limit with a Hyper-Squeezed SU(1,1) Interferometer** [[paper](https://arxiv.org/abs/2603.08857)]
- [2026] **Single-Step Grayscale Lithography of Multi-Depth Mie Void Metasurfaces** [[paper](https://arxiv.org/abs/2603.27574)]
- [2026] **Mie-lithography: self-guiding nonlinear laser printing for deep ultraviolet to near-infrared nano dispersion devices** [[paper](https://arxiv.org/abs/2603.22034)]
- [2026] **An Integrated Multimethod Simulation Framework for Tin Debris Control in Extreme Ultraviolet Lithography** *Journal of Visualized Experiments* [[paper](https://doi.org/10.3791/69818)]
- [2026] **Enabling Ion Milling Redeposition Nano‐Templates for Scalable Nanofabrication of Chemical‐Sensing Metamaterials with 10 nm‐Feature Size** *Advanced Optical Materials* [[paper](https://doi.org/10.1002/adom.202600012)]
- [2026] **Mask 3D Parameter Prediction in EUV Lithography by Convolutional Neural Network** *Tokyo Tech Research Repository (Tokyo Institute of Technology)* [[paper](https://t2r2.star.titech.ac.jp/cgi-bin/publicationinfo.cgi?q_publication_content_number=CTT100941179)]
- [2026] **Imaging Performance and Challenges of Hyper NA (0.75 NA) EUV Lithography for Sub-2 nm Nodes** [[paper](https://doi.org/10.1109/cstic68613.2026.11537813)]
- [2026] **Avoiding at-resolution stitching for logic and DRAM applications in high-NA EUV lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.2.021003)]
- [2026] **Effect of component of cinnamic acid-stabilized ZrO <sub>2</sub> nanoparticle resists on resist performance for EB and EUV lithography** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae4d53)]
- [2026] **Reaction Pathways Between SnH4 and SnH Relevant to EUV Lithography: A DFT and TST Study** *Plasma Chemistry and Plasma Processing* [[paper](https://doi.org/10.1007/s11090-025-10614-8)]
- [2026] **High Throughput Screening of Alucone and Zincone Extreme Ultraviolet Photoresists through Molecular Layer Deposition** *ChemRxiv* [[paper](https://doi.org/10.26434/chemrxiv.15000973/v1)]
- [2026] **Numerical investigation of laser pre-pulse effects on tin microdroplet targets and extreme ultraviolet emission** *AIP Advances* [[paper](https://doi.org/10.1063/5.0320685)]
- [2026] **A combined experimental and theoretical study on electron induced fragmentation of methyl acetate, a model compound for side chain fragmentation and decarboxylation as pathways to main chain scission of polymethyl methacrylate as EUV lithography resist material** *The Journal of Chemical Physics* [[paper](https://doi.org/10.1063/5.0315227)]
- [2026] **<strong>A combined experimental and theoretical study on electron induced fragmentation of methyl acetate, a model compound for side chain fragmentation and decarboxylation as pathways to main chain scission of poly methyl methacrylate as EUV lithography resist material.</strong>** *AIP Publishing* [[paper](https://doi.org/10.60893/figshare.jcp.c.8320999)]
- [2026] **Asymmetrical infrared metasurfaces for augmented marine microplastic detection** *Chemical Engineering Journal* [[paper](https://doi.org/10.1016/j.cej.2026.175346)]
- [2026] **Dynamic manipulation of Mid-IR Light with plasmonic metasurfaces through programmable nanostructures** *Applied Physics A* [[paper](https://doi.org/10.1007/s00339-026-09437-x)]
- [2026] **Dynamics of EUV-induced plasma adjacent to an electrostatic chuck** *Plasma Sources Science and Technology* [[paper](https://doi.org/10.1088/1361-6595/ae59b4)]
- [2026] **Characterizing tip-sample interaction dynamics on extreme ultraviolet nanostructures using atomic force microscopy with a high-aspect ratio tip** *Measurement Science and Technology* [[paper](https://doi.org/10.1088/1361-6501/ae59a3)]
- [2026] **Extreme-ultraviolet emission originating outside the focal spot of laser-induced discharge in a high-pressure xenon jet** *Physical Review Applied* [[paper](https://doi.org/10.1103/ppyp-rwns)]
- [2026] **Single-shot imaging with randomized structured illumination at a free electron laser** [[paper](https://arxiv.org/abs/2602.23873)]
- [2026] **Ligand Regulation and Mechanism Study of Organotin Carboxylate Resists in DUV Lithography** *Inorganic Chemistry* [[paper](https://doi.org/10.1021/acs.inorgchem.5c05912)]
- [2026] **Development and Outlook of Extr eme Ultraviolet (EUV) Lithography Technology** *Science and Technology of Engineering Chemistry and Environmental Protection* [[paper](https://doi.org/10.61173/vz229f32)]
- [2026] **Fundamental understanding of exposure and process chemistry of Sn-based metal oxide resists: effects of ambient environment during post-exposure delay and bake** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.1.014601)]
- [2026] **Quantum Simulations for Extreme Ultraviolet Photolithography** *arXiv (Cornell University)* [[paper](https://arxiv.org/abs/2602.20234)]
- [2026] **Hybrid fluid particle-in-cell simulations of extreme-ultraviolet induced discharge** *Journal of Applied Physics* [[paper](https://doi.org/10.1063/5.0309779)]
- [2026] **A bulk acoustic resonator with vertical electrodes for wideband filters** [[paper](https://arxiv.org/abs/2602.02782)]
- [2026] **Impact of interference between two infrared pulses driving high harmonic generation** [[paper](https://arxiv.org/abs/2602.02407)]
- [2026] **Enhancement of the two-dimensional corner sharpness in extreme ultraviolet lithography with rigorous imaging analysis** *Optics Express* [[paper](https://doi.org/10.1364/oe.579981)]
- [2026] **Three-dimensional cliff analysis method for defining patterning resolution in EUV lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.2.021203)]
- [2026] **Inverse Lithography Technology (ILT) Under Chip Manufacture Context** *Micromachines* [[paper](https://doi.org/10.3390/mi17010117)]
- [2026] **Interference-governed electromagnetic-thermal coupling and heat transport in pulse EUV-irradiated multilayer nanofilms** [[paper](https://arxiv.org/abs/2601.10069)]
- [2026] **Transforming Computational Lithography with AC and AI -- Faster, More Accurate, and Energy-efficient** [[paper](https://arxiv.org/abs/2602.15036)]
- [2026] **Ultra-shallow EUV and soft X-ray gratings fabricated by broad-beam nitrogen ion irradiation** [[paper](https://arxiv.org/abs/2601.04667)]
- [2026] **Solution-derived barium titanate waveguides for integrated electro-optic modulation** [[paper](https://arxiv.org/abs/2601.14938)]
- [2026] **Multilayer Q-BIC-like Optical Filters with High Throughput Direct-Write Multilayer Lithography** [[paper](https://arxiv.org/abs/2601.13241)]
- [2026] **Coherent Mode Decoupling: A Versatile Framework for High-Throughput Partially Coherent Light Transport** [[paper](https://arxiv.org/abs/2601.15776)]
- [2026] **Carrier-Envelope-Offset Frequency Stabilization of a High Peak and Average Power Thin-Disk Oscillator** [[paper](https://arxiv.org/abs/2601.13821)]
- [2026] **Tabletop extreme ultraviolet test platform for optical property evaluation of lithography materials** *Journal of Vacuum Science & Technology B Nanotechnology and Microelectronics Materials Processing Measurement and Phenomena* [[paper](https://doi.org/10.1116/6.0004988)]
- [2026] **Global warming impact assessment of abatement systems for extreme ultraviolet lithography in wafer production: effect of hydrogen recycling and electricity sourcing** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.3.031403)]
- [2026] **Limits on Resolution and Possibilities for Optimized Imaging of EUV Lithography in Connection with Advanced AI Chips** *International Journal of Engineering and Technology* [[paper](https://doi.org/10.7763/ijet.2026.v18.1370)]
- [2026] **Lithography at the end of scaling** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae361a)]
- [2026] **基于纳米压印和热调控转印的高分辨率量子点发光二极管** *Chinese Journal of Luminescence* [[paper](https://doi.org/10.37188/cjl.20260021)]

##### 2025

- [2025] **Positive Role of Iodine Atoms in Chemically Amplified Photoresists for Extreme Ultraviolet Lithography** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.5c22668)]
- [2025] **Dynamic Imaging of Periodic Structures using Extreme Ultraviolet Scatterometry** [[paper](https://arxiv.org/abs/2512.19940)]
- [2025] **Fabrication Optimization of Suspended Stencil Mask Lithography for Multi-Terminal Josephson Junctions** [[paper](https://arxiv.org/abs/2512.16690)]
- [2025] **Hyperbolic-enhanced Raman scattering in van der Waals MoOCl2: from Fano resonances to picomolar detection** [[paper](https://arxiv.org/abs/2512.17647)]
- [2025] **Phase Space Modeling of Extended Sources Based on Wigner Distribution and Hamiltonian Optics** [[paper](https://arxiv.org/abs/2512.07161)]
- [2025] **Microfluidic gratings for X-ray Phase Contrast Imaging** [[paper](https://arxiv.org/abs/2512.07598)]
- [2025] **Transient laser-induced periodic surface structures revealed by time-resolved EUV diffuse scattering** [[paper](https://arxiv.org/abs/2512.01696)]
- [2025] **Fabrication of Solid-State Nanopores with EUV Lithography** *Technical digest - International Electron Devices Meeting/Technical digest* [[paper](https://doi.org/10.1109/iedm50572.2025.11353639)]
- [2025] **Optimization of dynamic gas lock inlet channel for clean gas in extreme ultraviolet lithography machines** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.4.044601)]
- [2025] **Tin‐Oxo Nanocluster Extreme UV Photoresists Equipped with Chemical Features for Atmospheric Stability and High EUV Sensitivity** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.202525300)]
- [2025] **Impact of anamorphic scaling on orientational dependence of high-NA EUV lithography** [[paper](https://doi.org/10.1117/12.3072131)]
- [2025] **High-NA EUV optical proximity correction modeling flow: from data preparation to model validation** [[paper](https://doi.org/10.1117/12.3072706)]
- [2025] **Design enablement of low-cost stitching in high NA EUV patterning** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.4.041205)]
- [2025] **2D inner assist features for 0.55NA: mask and wafer data characterization** [[paper](https://doi.org/10.1117/12.3071997)]
- [2025] **Extending resolution limit of EB lithography through material process co-optimization for nanoimprint templates** [[paper](https://doi.org/10.1117/12.3072520)]
- [2025] **Multi-wavelength transparent microfluidics for UV-visible spectroscopy and X-ray scattering studies of photoactive systems** [[paper](https://arxiv.org/abs/2511.11441)]
- [2025] **Wafer-scale conformal metasurface optics** [[paper](https://arxiv.org/abs/2511.10447)]
- [2025] **Bayesian Optimization and Convolutional Neural Networks for Zernike-Based Wavefront Correction in High Harmonic Generation** [[paper](https://arxiv.org/abs/2512.05127)]
- [2025] **Video-rate gigapixel ptychography via space-time neural field representations** [[paper](https://arxiv.org/abs/2511.06126)]
- [2025] **Novel Organic-Inorganic Hybrid Photoresists Derived from Atomic Layer Deposition Techniques for Extreme Ultraviolet (EUV) Lithography** *ECS Meeting Abstracts* [[paper](https://doi.org/10.1149/ma2025-02311615mtgabs)]
- [2025] **Extreme ultraviolet interference lithography based on table-top HHG light source** *Asia Communications and Photonics Conference* [[paper](https://doi.org/10.1109/acp66871.2025.11350857)]
- [2025] **Optimization of EUV mask multilayers for high-NA and hyper-NA lithography** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3072115)]
- [2025] **Photoresist characterization using a tabletop extreme ultraviolet source at 30 nm wavelength** *Journal of Vacuum Science & Technology B Nanotechnology and Microelectronics Materials Processing Measurement and Phenomena* [[paper](https://doi.org/10.1116/6.0004950)]
- [2025] **Mitigation of pattern collapse in EUV lithography using SCREEN’s novel rinse technology for metal oxide resist** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3072132)]
- [2025] **Extreme Ultraviolet and Beyond Extreme Ultraviolet Lithography Using Amorphous Zeolitic Imidazolate Resists Deposited by Atomic/Molecular Layer Deposition** *Chemistry of Materials* [[paper](https://doi.org/10.1021/acs.chemmater.5c01476)]
- [2025] **Directed self-assembly of block copolymers for high-precision patterning in the era of extreme ultraviolet lithography** *MRS Communications* [[paper](https://doi.org/10.1557/s43579-025-00841-7)]
- [2025] **Halogenated Metal‐Organic Clusters for High‐Resolution Extreme Ultraviolet Lithography Resists <sup>†</sup>** *Chinese Journal of Chemistry* [[paper](https://doi.org/10.1002/cjoc.70264)]
- [2025] **Impact of Phase Defects on the Aerial Image in High NA Extreme Ultraviolet Lithography** *Micromachines* [[paper](https://doi.org/10.3390/mi16111210)]
- [2025] **Dose Constraints for High-Resolution Imaging of Biological Specimens with Extreme Ultraviolet and Soft X-ray radiation** [[paper](https://arxiv.org/abs/2510.21570)]
- [2025] **Deterministic nanofabrication of quantum dot-circular Bragg grating resonators with high process yield using in-situ electron beam lithography** [[paper](https://arxiv.org/abs/2510.16131)]
- [2025] **Controllable Domain Wall Memories with Magnetic Topological Insulator** [[paper](https://arxiv.org/abs/2510.10369)]
- [2025] **Development of a 10.8-eV Tabletop Femtosecond Laser with Tunable Polarization for High-Resolution Angle-Resolved Photoemission Spectroscopy** [[paper](https://arxiv.org/abs/2510.24158)]
- [2025] **Thermal scanning probe lithography for fabrication of perforated metallic films** [[paper](https://arxiv.org/abs/2510.12234)]
- [2025] **All-optical logic gates for extreme ultraviolet switching via attosecond four-wave mixing** [[paper](https://arxiv.org/abs/2510.00699)]
- [2025] **Wafer-Scale All-Dielectric quasi-BIC Metasurfaces: Bridging High-throughput Deep-UV Lithography with Nanophotonic Applications** [[paper](https://arxiv.org/abs/2510.15135)]
- [2025] **Spatial and temporal study of the post-compressed high-power laser pulses for coherent extreme ultraviolet source development** [[paper](https://arxiv.org/abs/2510.26472)]
- [2025] **Hydrogen Uptake in Extreme Ultraviolet Mirrors** *TU/e Research Portal* [[paper](https://research.tue.nl/en/publications/34a6efff-13fd-41f1-a18a-54b779590400)]
- [2025] **Transport and diffusion properties of tin–hydrogen plasmas in extreme ultraviolet lithography reactor** *Plasma Sources Science and Technology* [[paper](https://doi.org/10.1088/1361-6595/ae0660)]
- [2025] **Effect of Networking Density on the Patterning Performance of Molecular Layer Deposited Alucone Electron Beam/EUV Resists** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.5c13361)]
- [2025] **Patterning Fidelity Enhancement and Aberration Mitigation in EUV Lithography Through Source-Mask Optimization** *Preprints.org* [[paper](https://doi.org/10.20944/preprints202509.0754.v1)]
- [2025] **Surrogate-assisted genetic algorithm for efficient resist calibration** *Frontiers of Mechanical Engineering* [[paper](https://doi.org/10.1007/s11465-025-0850-6)]
- [2025] **Versatile, open-source program for simulating high-harmonic generation** [[paper](https://arxiv.org/abs/2509.02867)]
- [2025] **Attosecond Light Skyrmion Pulses via High Harmonic Generation** [[paper](https://arxiv.org/abs/2509.19113)]
- [2025] **Broadband femtosecond lasers enable efficient two-photon excitation of the ultranarrow linewidth singlet 1s2s state in helium** [[paper](https://arxiv.org/abs/2509.13619)]
- [2025] **Multiple distinct plasmas in extreme ultraviolet lithography sources** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.3.033801)]
- [2025] **Principles and implications of shadow effect in EUV lithography** *International Conference on Mechatronics and Artificial Intelligence (MAI)* [[paper](https://doi.org/10.1117/12.3086272)]
- [2025] **Binary pseudo random array standard for EUV lithography tool characterization** *Advances in X-Ray/EUV Sources, Optics, and Components* [[paper](https://doi.org/10.1117/12.3064672)]
- [2025] **Mechanistic Insights into Acid Generation from Nonionic Photoacid Generators for Extreme Ultraviolet and Electron Beam Lithography** *The Journal of Physical Chemistry A* [[paper](https://doi.org/10.1021/acs.jpca.5c05089)]
- [2025] **Numerical characterization of argon plasma under repetitive pulsed extreme ultraviolet irradiation** *Physica Scripta* [[paper](https://doi.org/10.1088/1402-4896/adfd93)]
- [2025] **Pt–W alloy absorbers for high-NA EUV lithography: tunable optical and etching performance** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/adf8f5)]
- [2025] **OPC and modeling solution to support 0.55 NA EUV stitching** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.4.041203)]
- [2025] **Extreme-ultraviolet laser generation at 118 nm via adaptive random additional periodic-phase engineering in a LiF crystal** [[paper](https://arxiv.org/abs/2508.05412)]
- [2025] **Gradient Electronic Landscapes in van der Waals Heterostructures** [[paper](https://arxiv.org/abs/2508.07896)]
- [2025] **Deterministic Integration of CsPbBr3 Quantum Dots with Plasmonic Ring Microcavities** [[paper](https://arxiv.org/abs/2508.07965)]
- [2025] **High-magnitude, spatially programmable, and sustained strain engineering of 2D semiconductors** [[paper](https://arxiv.org/abs/2508.00972)]
- [2025] **Enhancing Cutoff Energy of Solid High-Harmonic Generation from Bonding Length Perspective** [[paper](https://arxiv.org/abs/2508.12563)]
- [2025] **Ultrafast Nonequilibrium Enhancement of Electron-Phonon Interaction in 2H-MoTe_2** [[paper](https://arxiv.org/abs/2508.12239)]
- [2025] **Attosecond Transient Absorption Study of Coherent Hole Oscillation in Ar+** [[paper](https://arxiv.org/abs/2508.10261)]
- [2025] **Research and Applications of EUV Lithography in Silicon Photonics** *Transactions on Computer Science and Intelligent Systems Research* [[paper](https://doi.org/10.62051/9j6m2m55)]
- [2025] **Proposals of a two-mask stage scanner for high-numerical-aperture extreme ultraviolet lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.4.041202)]
- [2025] **Polytelluoxane as the ideal formulation for EUV photoresist** *Science Advances* [[paper](https://doi.org/10.1126/sciadv.adx1918)]
- [2025] **Thermal Control Systems in Projection Lithography Tools: A Comprehensive Review** *Micromachines* [[paper](https://doi.org/10.3390/mi16080880)]
- [2025] **A Review of Extreme Ultraviolet Lithography and Its Future Development Trends** *Advances in Engineering Technology Research* [[paper](https://doi.org/10.56028/aetr.14.1.1608.2025)]
- [2025] **Actinic defect inspection and characterization for extreme ultraviolet mask blanks** *Microelectronic Engineering* [[paper](https://doi.org/10.1016/j.mee.2025.112378)]
- [2025] **Intel is paving the way to state-of-the-art anamorphic high-NA EUV mask manufacturing and lithography** [[paper](https://doi.org/10.1117/12.3075863)]
- [2025] **High-NA EUV mask CD-SEM metrology matching, and contour-based comparison of simulation result and wafer print** [[paper](https://doi.org/10.1117/12.3072600)]
- [2025] **High-quality Blazed Gratings through Synergy between E-Beam lithography and Robust Characterisation Techniques** [[paper](https://arxiv.org/abs/2507.22697)]
- [2025] **Single attosecond XUV pulse source via light-wave controlled relativistic laser-plasma interaction: Thomson Back Scattering Scheme** [[paper](https://arxiv.org/abs/2507.16949)]
- [2025] **Phase mask fabrication for multi-plane light conversion using grayscale lithography** [[paper](https://arxiv.org/abs/2507.10405)]
- [2025] **Physics-informed neural networks and neural operators for a study of EUV electromagnetic wave diffraction from a lithography mask** [[paper](https://arxiv.org/abs/2507.04153)]
- [2025] **Aberration model in extreme ultraviolet lithography for device reliability** *Optics Express* [[paper](https://doi.org/10.1364/oe.569274)]
- [2025] **Optimizing dual-function underlayers for minimal defectivity of directed self-assembly rectified extreme ultraviolet lithography patterns** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.3.033001)]
- [2025] **Key Challenges and Opportunities for Advanced Extreme Ultraviolet Lithography Photoresist Materials** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.202420962)]
- [2025] **Trinuclear Tin Complexes for Advanced Lithography: Sensitivity Enhancement via the Synergistic Effect in Dual Cross-Linking Systems** *Inorganic Chemistry* [[paper](https://doi.org/10.1021/acs.inorgchem.5c00501)]
- [2025] **A high -quality and -throughput colloidal lithography by mechanical assembly and ice-based transfer** [[paper](https://arxiv.org/abs/2506.06385)]
- [2025] **Measurements, simulations, and models of the point-spread function of electron-beam lithography** [[paper](https://arxiv.org/abs/2506.21236)]
- [2025] **Simplified Aluminum Nitride Processing for Low-Loss Integrated Photonics and Nonlinear Optics** [[paper](https://arxiv.org/abs/2506.22595)]
- [2025] **Coherent Spin Waves in Curved Ferromagnetic Nanocaps of a 3D-printed Magnonic Crystal** [[paper](https://arxiv.org/abs/2506.16103)]
- [2025] **Mechanism of Conductivity Enhancement of Polymers Employing Microbubble Lithography** [[paper](https://arxiv.org/abs/2506.09957)]
- [2025] **Enhanced Absorption in Thin-Film Silicon Solar Cells Using a Broadband Plasmonic Nanostructure** [[paper](https://arxiv.org/abs/2506.16118)]
- [2025] **Design of an all-facet illuminator for high NA EUV lithography exposure tool based on deep reinforcement learning** [[paper](https://arxiv.org/abs/2506.15558)]
- [2025] **Multi-wavelength ghost imaging: a review** [[paper](https://arxiv.org/abs/2506.13423)]
- [2025] **Reaching extreme fields in laser-electron beam collisions with XUV laser light** [[paper](https://arxiv.org/abs/2506.01727)]
- [2025] **Isolated attosecond spatio-temporal optical vortices: Interplay between the topological charge and orbital angular momentum scaling in high harmonic generation** [[paper](https://arxiv.org/abs/2506.07465)]
- [2025] **University-Scale Extreme-Ultraviolet Lithography Source** *IEEE International Conference on Plasma Science (ICOPS)* [[paper](https://doi.org/10.1109/ppps56198.2025.11248659)]
- [2025] **Review of Directed Self-Assembly Material, Processing, and Application in Advanced Lithography and Patterning** *Micromachines* [[paper](https://doi.org/10.3390/mi16060667)]
- [2025] **Composition-dependent properties of ultra-thin MoSi<i> <sub>x</sub> </i> based extreme ultraviolet pellicle** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/add305)]
- [2025] **Rigorous electromagnetic simulator for extreme ultraviolet lithography and convolutional neural network reproducing electromagnetic simulations** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.2.024201)]
- [2025] **Efficient resist modeling and calibration using a Wiener–Padé formulation and convex optimizations** *Optics & Laser Technology* [[paper](https://doi.org/10.1016/j.optlastec.2025.113022)]
- [2025] **Directional Thermal Emission Across Both Polarizations in Planar Photonic Architectures** [[paper](https://arxiv.org/abs/2505.03905)]
- [2025] **Van der Waals devices for surface-sensitive experiments** [[paper](https://arxiv.org/abs/2505.14003)]
- [2025] **Direct integration of atomic precision advanced manufacturing into middle-of-line silicon fabrication** [[paper](https://arxiv.org/abs/2505.03622)]
- [2025] **Resonant Self-Diffraction of Femtosecond Extreme Ultraviolet Pulses in Cobalt** [[paper](https://arxiv.org/abs/2505.07168)]
- [2025] **Tabletop Lensless Imaging in the Extreme Ultraviolet with Reduced Radiation Dose** [[paper](https://arxiv.org/abs/2505.13075)]
- [2025] **Optimization of Alignment Model and Metrology During Backside EUV Lithography Patterning for CFET Technology** *IEEE Electronic Components and Technology Conference (ECTC)* [[paper](https://doi.org/10.1109/ectc51687.2025.00153)]
- [2025] **Vapor-phase metal infiltration for inorganic-organic hybrid extreme ultraviolet lithography resists** [[paper](https://doi.org/10.1117/12.3051154)]
- [2025] **Design of a grazing incidence illumination system for anamorphic extreme ultraviolet lithography** *Applied Optics* [[paper](https://doi.org/10.1364/ao.557104)]
- [2025] **Design enablement of low-cost stitching in high-NA EUV patterning** [[paper](https://doi.org/10.1117/12.3051566)]
- [2025] **Using programmed defect vehicle to understand printability of defect/2D structures and characterize it through EUV process impact** [[paper](https://doi.org/10.1117/12.3052510)]
- [2025] **Optimization of EUV patterning using computational lithography for large-area stochastic hot spot prediction** [[paper](https://doi.org/10.1117/12.3051180)]
- [2025] **Plasma lens for focusing attosecond pulses** [[paper](https://arxiv.org/abs/2504.11272)]
- [2025] **Active stabilization for ultralong acquisitions in an attosecond pump-probe beamline** [[paper](https://arxiv.org/abs/2504.08448)]
- [2025] **Impact of plasma vacuum ultraviolet photons on ultrathin resists for EUV lithography** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3048729)]
- [2025] **Extreme Ultraviolet Light Source Based on Xenon Plasma: Fundamentals, Recent Results, and Prospects for Lithography** *Radiophysics and Quantum Electronics* [[paper](https://doi.org/10.1007/s11141-025-10430-2)]
- [2025] **Resolution enhancement for high-NA extreme ultraviolet lithography using aperiodic multilayer masks** *SPIE Optical and EUV Nanolithography* [[paper](https://doi.org/10.1117/12.3051972)]
- [2025] **Tight-pitch contact-hole patterns in EUV lithography** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3050086)]
- [2025] **High-performance metal organic cluster resists for high-NA extreme ultraviolet lithography** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3052190)]
- [2025] **Positive-tone tin-oxo nanoclusters for extreme UV lithography** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3051213)]
- [2025] **Consideration on segregation behavior of the surface localization material and the pattern roughness degradation in EUV lithography** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3050962)]
- [2025] **Progress and Prospects of Extreme Ultraviolet Multilayer Film Research** *Applied and Computational Engineering* [[paper](https://doi.org/10.54254/2755-2721/2025.kl22350)]
- [2025] **Patterning optimization for single exposure BLP and SNLP DRAM layers with 0.33NA and 0.55NA EUV lithography** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3051494)]
- [2025] **Innovative design solutions for avoiding at-resolution field stitching in high-NA EUV lithography** *DTCO and Computational Patterning* [[paper](https://doi.org/10.1117/12.3051547)]
- [2025] **Advancements in Lithography Techniques and Emerging Molecular Strategies for Nanostructure Fabrication** *International Journal of Molecular Sciences* [[paper](https://doi.org/10.3390/ijms26073027)]
- [2025] **Cavity-based compact light source for extreme ultraviolet lithography** *Physical Review Accelerators and Beams* [[paper](https://doi.org/10.1103/physrevaccelbeams.28.030702)]
- [2025] **Computational metrology method of collector mirror for EUV lithography** *Optics and Lasers in Engineering* [[paper](https://doi.org/10.1016/j.optlaseng.2025.108946)]
- [2025] **Nanoscale Resist‐Free Patterning of Halogenated Zeolitic Imidazolate Frameworks by Extreme UV Lithography** *Advanced Science* [[paper](https://doi.org/10.1002/advs.202415804)]
- [2025] **Synthesis and Characterizations of a Nonalkyl Tin Oxo Cluster and its Application as High EUV Absorption Coefficient and Etch Resistant Inorganic Resist for EUV Lithography** *Inorganic Chemistry* [[paper](https://doi.org/10.1021/acs.inorgchem.5c00495)]
- [2025] **Impact of chemical stochastics in extreme ultraviolet photoresists on the pattern quality** *AIP Advances* [[paper](https://doi.org/10.1063/5.0259320)]
- [2025] **Performance Optimization of Sulfonium-Functionalized Molecular Resists for EUV and Electron Beam Lithography** *ACS Applied Electronic Materials* [[paper](https://doi.org/10.1021/acsaelm.5c00273)]
- [2025] **Soft X-ray imaging with coherence tomography in the water window spectral range using high-harmonic generation** [[paper](https://arxiv.org/abs/2503.04276)]
- [2025] **Low-Loss Integration of High-Density Polymer Waveguides with Silicon Photonics for Co-Packaged Optics** [[paper](https://arxiv.org/abs/2503.02712)]
- [2025] **Exploration of alternative resist materials for EUV lithography** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/adba6b)]
- [2025] **Laser discharge in a high-pressure jet of heavy noble gas: Expansion of emitting volume promises an efficient source of EUV light for lithography** *Physical Review Applied* [[paper](https://doi.org/10.1103/physrevapplied.23.024004)]
- [2025] **M3D Effects** *SPIE eBooks* [[paper](https://doi.org/10.1117/3.100284.ch11)]
- [2025] **Source optimization for DRAM critical layer with minimum optical proximity correction** [[paper](https://doi.org/10.1117/12.3054260)]
- [2025] **Optimizing EUV OPC runtime and pattern fidelity in DRAM manufacturing using memory OPC flow** [[paper](https://doi.org/10.1117/12.3051007)]
- [2025] **Ultralow-loss photonic integrated chips on 8-inch anomalous-dispersion Si_3N_4-SiO_2-Si Wafer** [[paper](https://arxiv.org/abs/2502.05997)]
- [2025] **Optical bound states in the continuum in subwavelength gratings made of an epitaxial van der Waals material** [[paper](https://arxiv.org/abs/2502.03121)]
- [2025] **Resolving Rydberg-Electron Recapture Dynamics via Laser-driven Frustrated Tunneling Ionization** [[paper](https://arxiv.org/abs/2502.19007)]
- [2025] **Extreme Ultraviolet High-Harmonic Interferometry of Excitation-Induced Bandgap Dynamics in Solids** [[paper](https://arxiv.org/abs/2502.20564)]
- [2025] **Spectroscopic probe of ultrafast magnetization dynamics in the extreme ultraviolet spectral range** [[paper](https://arxiv.org/abs/2502.18312)]
- [2025] **High energy and thermal transport of tin ions in an extreme ultraviolet lithography source** *SPIE Optical and EUV Nanolithography* [[paper](https://doi.org/10.1117/12.3049436)]
- [2025] **Performance evaluation of transparent materials for EUV lithography** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3050878)]
- [2025] **Improving developability for application of iodine-containing materials to EUV lithography** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3050974)]
- [2025] **Investigation of stannane (SnH4) decomposition and sticking coefficient on varied metal surfaces in EUV lithography environments** *SPIE Optical and EUV Nanolithography* [[paper](https://doi.org/10.1117/12.3051978)]
- [2025] **Accurate process window determination for EUV lithography using large field of view eBeam metrology and stochastic-aware modeling** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3051560)]
- [2025] **Single Rare-Earth Ion Doped Tin-Oxo Nanocluster Photoresists for High-Resolution Extreme Ultraviolet Lithography** *Nano Letters* [[paper](https://doi.org/10.1021/acs.nanolett.4c06140)]
- [2025] **Computational Study of Organotin Oxide Systems for Extreme Ultraviolet Photoresist** *The Journal of Physical Chemistry A* [[paper](https://doi.org/10.1021/acs.jpca.4c07585)]
- [2025] **Stitching insights towards high numerical aperture extreme ultraviolet lithography: an experimental study** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.011012)]
- [2025] **Design of a high transmission illumination optics for anamorphic EUV lithography optics using deep reinforcement learning** *Optics Express* [[paper](https://doi.org/10.1364/oe.547606)]
- [2025] **Reaction mechanisms of Sn-based polarity-change copolymer resists with different counter anions, designed for extreme ultraviolet lithography** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/adaefd)]
- [2025] **Sensitivity and contrast of indium nitrate hydrate resist evaluated by low-energy electron beam and extreme ultraviolet exposure** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.014601)]
- [2025] **Etchant‐Free Dry‐Developable Extreme Ultraviolet Photoresist Materials Utilizing N‐Heterocyclic Carbene–Metal Complexes** *Small* [[paper](https://doi.org/10.1002/smll.202407966)]
- [2025] **Stable stitching: impact and mitigation of environment on metal-oxide resist imaging** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.011011)]
- [2025] **30 years of nanoimprint: development, momentum and prospects** *Opto-Electronic Technology* [[paper](https://doi.org/10.29026/oet.2025.250001)]
- [2025] **Wafer-scale waveguide sidewall roughness scattering loss characterization by image processing** [[paper](https://arxiv.org/abs/2501.11590)]
- [2025] **Mitigation of Delamination of Epitaxial Large-Area Boron Nitride for Semiconductor Processing** [[paper](https://arxiv.org/abs/2501.18735)]
- [2025] **A reduced-temperature process for preparing atomically clean Si(100) and SiGe(100) surfaces with vapor HF** [[paper](https://arxiv.org/abs/2501.05620)]
- [2025] **Self-interfering high harmonic beam arrays driven by Hermite-Gaussian beams** [[paper](https://arxiv.org/abs/2501.09507)]
- [2025] **Efficiency enhancement in regenerative amplifier free-electron lasers using a tapered undulator** [[paper](https://arxiv.org/abs/2501.01911)]
- [2025] **Light Sources and Materials for EUV Lithography** *Desy Publications Database (Deutsches Elektronen-Synchrotron DESY)* [[paper](https://bib-pubdb1.desy.de/search?p=id:%22pubdb-2026-00537%22)]
- [2025] **물리 정보 기반 신경망을 활용한 고성능 리소그래피 시뮬레이션** *Seoul National University Open Repository (Seoul National University)* [[paper](https://dcollection.snu.ac.kr/common/orgview/000000191045)]
- [2025] **Analysis of EUV induced depolymerization and side reactions of polyphthalaldehydes for dry develop EUV resist applications** *Journal of Materials Chemistry C* [[paper](https://doi.org/10.1039/d4tc05250a)]
- [2025] **DESIGN AND SYNTHESIS OF SEQUENCE-DEFINED PEPTOID PHOTORESISTS AND PEPTOID-PMMA BLOCK COPOLYMERS FOR NEXT-GENERATION EUV LITHOGRAPHY** *eCommons (Cornell University)* [[paper](https://www.proquest.com/legacydocview/dissnum/32170174)]

##### 2024

- [2024] **Numerical simulation of state parameter distributions and extreme ultraviolet radiation in laser-produced tin plasma** *Acta Physica Sinica* [[paper](https://doi.org/10.7498/aps.74.20241321)]
- [2024] **Model-driven optical proximity correction via hypergraph convolutional neural networks and its experimental demonstration** *Optics & Laser Technology* [[paper](https://doi.org/10.1016/j.optlastec.2024.112199)]
- [2024] **Impact of Annealing and Nanostructuring on Properties of NV Centers Created by Different Techniques** [[paper](https://arxiv.org/abs/2412.07354)]
- [2024] **Fast inverse lithography based on a model-driven block stacking convolutional neural network** [[paper](https://arxiv.org/abs/2412.14599)]
- [2024] **Spatio-spectral light modulator of XUV high harmonics** [[paper](https://arxiv.org/abs/2412.05866)]
- [2024] **Interface and spectrum multiplexing ptychographic reflection microscopy** [[paper](https://arxiv.org/abs/2412.11247)]
- [2024] **Achromatic Talbot lithography with partially coherent extreme ultraviolet radiation: mask and illumination parameter optimization** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.23.4.043002)]
- [2024] **Zernike polynomial-based pupil wavefront optimization technology for extreme ultraviolet lithography** *International Workshop on Advanced Patterning Solutions (IWAPS)* [[paper](https://doi.org/10.1117/12.3055164)]
- [2024] **Extreme ultraviolet lithography** *Nature Reviews Methods Primers* [[paper](https://doi.org/10.1038/s43586-024-00361-z)]
- [2024] **Comparison of Al- and Hf-based hybrid photoresists grown by molecular layer deposition for extreme ultraviolet lithography** *Journal of Vacuum Science & Technology A Vacuum Surfaces and Films* [[paper](https://doi.org/10.1116/6.0003975)]
- [2024] **Development and optimization of metal silicide EUV pellicle for 400W EUV lithography** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/ad902d)]
- [2024] **Probability distribution-based method for aberration budgeting in EUV lithography** *Optics Express* [[paper](https://doi.org/10.1364/oe.528911)]
- [2024] **Comparison measurements of natural constants based on laser-focused atomic deposition and extreme ultraviolet interference lithography** *Measurement Science and Technology* [[paper](https://doi.org/10.1088/1361-6501/ad982d)]
- [2024] **Sub-resolution grating as an option for mask 3D effect mitigation in anamorphic imaging system** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.011007)]
- [2024] **Low-n absorber EUV masks: mask manufacturing assessment through process characterization and optimization with early look at EUV Low-NA and High-NA imaging performance** [[paper](https://doi.org/10.1117/12.3037087)]
- [2024] **OPC and modeling solution to support 0.55NA EUV stitching** [[paper](https://doi.org/10.1117/12.3034957)]
- [2024] **Design and process-friendly High-NA EUV stitching options** [[paper](https://dx.doi.org/10.1117/12.3034869)]
- [2024] **Fabrication of a 3D mode size converter for efficient edge coupling in photonic integrated circuits** [[paper](https://arxiv.org/abs/2411.16221)]
- [2024] **3D-architected gratings for polarization-sensitive, nature-inspired structural color** [[paper](https://arxiv.org/abs/2411.13803)]
- [2024] **Versatile Top-Down Patterning Technique for Perovskite On-Chip Integration** [[paper](https://arxiv.org/abs/2411.15286)]
- [2024] **Tunable transmissive metasurface based on thin-film lithium niobate** [[paper](https://arxiv.org/abs/2411.04937)]
- [2024] **Humidity-enhanced NO_2 gas sensing using atomically sharp edges in multilayer MoS_2** [[paper](https://arxiv.org/abs/2411.01043)]
- [2024] **Global Alignment Reference Strategy for Laser Interference Lithography Pattern Arrays** [[paper](https://arxiv.org/abs/2411.01976)]
- [2024] **Performance testing system for extreme ultraviolet lithography components** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://dx.doi.org/10.1117/12.3033688)]
- [2024] **Exploring the Physical Characteristics of Transition Metal Dichalcogenides Under Extreme Ultraviolet (EUV) Radiation** *ECS Meeting Abstracts* [[paper](https://doi.org/10.1149/ma2024-02352491mtgabs)]
- [2024] **Synthesis of Halide-Substituted Bismuth Compounds for Extreme Ultraviolet Photoresist** *ECS Meeting Abstracts* [[paper](https://doi.org/10.1149/ma2024-02705079mtgabs)]
- [2024] **Rectification of extreme ultraviolet lithography patterns by directed self-assembly: a roughness and defectivity study** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.23.4.043001)]
- [2024] **Challenges and limits to patterning using extreme ultraviolet lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.011005)]
- [2024] **Computing method for extreme ultraviolet lithography imaging with aberration consideration** [[paper](https://doi.org/10.1117/12.3036144)]
- [2024] **New Concept for the Development of High-Performance X-ray Lithography** *Russian Microelectronics* [[paper](https://doi.org/10.1134/s1063739724600511)]
- [2024] **Study of mask error enhancement factor improvement with low-n absorber extreme ultraviolet lithography mask** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.23.4.044401)]
- [2024] **Resolution enhancement for high-numerical aperture extreme ultraviolet lithography by split pupil exposures: a modeling perspective** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.011002)]
- [2024] **Lossless photon flux sensing methodology for EUV and Soft X-ray metrology systems** [[paper](https://arxiv.org/abs/2410.20479)]
- [2024] **Towards multi-petahertz all-optical electric field sampling** [[paper](https://arxiv.org/abs/2410.19196)]
- [2024] **Focused helium ion beam nanofabrication by near-surface swelling** [[paper](https://arxiv.org/abs/2410.04953)]
- [2024] **Cavity-Enhanced High-order Harmonic Generation for High-Performance Time-resolved Photoemission Experiments** [[paper](https://arxiv.org/abs/2410.11589)]
- [2024] **Contact-interference Hybrid lithography: Toward Scalable Fabrication of cross-scale periodic micro structure and demonstration on infrared micro polarizer array** [[paper](https://arxiv.org/abs/2410.12573)]
- [2024] **Formation and Controlling of Optical Hopfions in High Harmonic Generation** [[paper](https://arxiv.org/abs/2410.06032)]
- [2024] **Attosecond pulses from a solid driven by a synthesized two-color field at megahertz repetition rate** [[paper](https://arxiv.org/abs/2410.09178)]
- [2024] **Actinic mask inspection for the era of high-numerical aperture extreme ultraviolet lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.011006)]
- [2024] **Group design for the initial structure of an extreme ultraviolet lithography projection system** *Optical Design and Testing* [[paper](https://doi.org/10.1117/12.3035479)]
- [2024] **Simulation and analysis of multilayer film for EUV lithography** *Optical Design and Testing* [[paper](https://doi.org/10.1117/12.3036153)]
- [2024] **A novel wavefront modulation approach in the extreme ultraviolet** *Optoelectronic Imaging and Multimedia Technology* [[paper](https://doi.org/10.1117/12.3036286)]
- [2024] **Single‐Component High‐Resolution Dual‐Tone EUV Photoresists Based on Precision Self‐Immolative Polymers** *Angewandte Chemie International Edition* [[paper](https://doi.org/10.1002/anie.202415588)]
- [2024] **The impact of aberrations in extreme ultraviolet lithography systems on exposure results** [[paper](https://doi.org/10.1117/12.3034457)]
- [2024] **High-NA EUV mask pattern characterization using advanced mask CD-SEM metrology** [[paper](https://doi.org/10.1117/12.3029528)]
- [2024] **Source optimization for the whole arc slit with minimum optical proximity correction applied to contact hole patterns** [[paper](https://doi.org/10.1117/12.3036974)]
- [2024] **Through pitch line width difference minimization by pixel source optimization** [[paper](https://dx.doi.org/10.1117/12.3037354)]
- [2024] **Rapid Prototyping of 3D Microstructures: A Simplified Grayscale Lithography Encoding Method Using Blender** [[paper](https://arxiv.org/abs/2409.16749)]
- [2024] **Magnetic metamaterials by ion-implantation** [[paper](https://arxiv.org/abs/2409.10433)]
- [2024] **Controlling Raman enhancement in particle-aperture hybrid nanostructures by interlayer spacing** [[paper](https://arxiv.org/abs/2409.03848)]
- [2024] **Scalable Lithium Niobate Nanoimprinting for Nonlinear Metalenses** [[paper](https://arxiv.org/abs/2409.16379)]
- [2024] **Free-standing bilayer metasurfaces in the visible** [[paper](https://arxiv.org/abs/2409.16969)]
- [2024] **Bayer-type Vis-NIR Routing via Inverse Design for Submicron-pixel Image Sensing Chip** [[paper](https://arxiv.org/abs/2409.12459)]
- [2024] **Mid-IR chirality and chiral thermal emission through twisting** [[paper](https://arxiv.org/abs/2409.02641)]
- [2024] **Coherent Thermal Emission from Large-Scale Suspended Nanomechanical Membranes** [[paper](https://arxiv.org/abs/2409.03045)]
- [2024] **Dry extreme ultraviolet lithography via N-heterocyclic carbene-metal complexes and etchant-free thermal development** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://dx.doi.org/10.1117/12.3034450)]
- [2024] **Actinic inspection of the extreme ultraviolet optical parameters of lithographic materials enabled by a table-top, coherent extreme ultraviolet source** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://dx.doi.org/10.1117/1.jmm.23.4.041406)]
- [2024] **Nano-Meter Resolution Line-Offset Detector Arrays (LODAs) for Pattern Monitoring in EUV Lithography System** *IEEE Transactions on Electron Devices* [[paper](https://dx.doi.org/10.1109/ted.2024.3462670)]
- [2024] **Recent Advances in Metal-Oxide-Based Photoresists for EUV Lithography** *Micromachines* [[paper](https://doi.org/10.3390/mi15091122)]
- [2024] **Novel low-temperature and high-flux hydrogen plasma source for extreme-ultraviolet lithography applications** *Journal of Vacuum Science & Technology B Nanotechnology and Microelectronics Materials Processing Measurement and Phenomena* [[paper](https://doi.org/10.1116/6.0003701)]
- [2024] **Numerical investigation of flow and particles contamination in reticle mini environment for extreme ultraviolet lithography** *Journal of Vacuum Science & Technology B Nanotechnology and Microelectronics Materials Processing Measurement and Phenomena* [[paper](https://doi.org/10.1116/6.0003791)]
- [2024] **Lithography-free patterning of chalcogenide materials for integrated photonic devices** [[paper](https://arxiv.org/abs/2408.05099)]
- [2024] **A strategy for fabricating micro-scale freestanding single-crystalline complex oxide device arrays** [[paper](https://arxiv.org/abs/2408.10071)]
- [2024] **Squeezed states of light after high-harmonic generation in excited atomic systems** [[paper](https://arxiv.org/abs/2408.07577)]
- [2024] **Extreme Ultraviolet and Xray Applications of Carbon Nanotube Devices** *ScholarsArchive  (Brigham Young University)* [[paper](https://scholarsarchive.byu.edu/etd/10940)]
- [2024] **Electron-Induced Chemical Transformations in Polymer Films: Understanding the Role of Electrons in EUV Lithography** *San José State University ScholarWorks (San Jose State University)* [[paper](https://dx.doi.org/10.31979/etd.8rez-7jhf)]
- [2024] **Layer-Ordered Organooxotin Clusters for Extreme-Ultraviolet Photolithography** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.4c06009)]
- [2024] **Si-Containing Reverse-Gradient Block Copolymer for Inorganic Pattern Amplification in EUV Lithography** *ACS Macro Letters* [[paper](https://doi.org/10.1021/acsmacrolett.4c00285)]
- [2024] **Is the Future of Moore's Law in a Particle Accelerator?: Wiggling Electrons Could Turbocharge EUV Lithography** *IEEE Spectrum* [[paper](https://doi.org/10.1109/mspec.2024.10589684)]
- [2024] **Application of Optical Stochastic Cooling in Future Accelerator Light Sources** [[paper](https://arxiv.org/abs/2407.16098)]
- [2024] **Electrostatic interference control of a high-energy coherent electron beam using a three-element Boersch phase shifter** [[paper](https://arxiv.org/abs/2407.06554)]
- [2024] **Experimental Demonstration of Efficient and Polarization-Diversity Fiber-Chip Coupling by 2D Grating Couplers with 193-nm DUV Lithography** [[paper](https://arxiv.org/abs/2407.14432)]
- [2024] **Nanoscale ferroelectric programming of van der Waals heterostructures** [[paper](https://arxiv.org/abs/2407.12757)]
- [2024] **Tracing the Emergence of Extreme Ultraviolet Lithography** [[paper](https://doi.org/10.51593/20240003)]
- [2024] **Challenges of Application of ASME Pressure Vessels and Piping Codes for Semiconductor Applications for Extreme Ultraviolet Lithography** *ASME Pressure Vessels and Piping Conference (PVP)* [[paper](https://doi.org/10.1115/pvp2024-124942)]
- [2024] **Exploring the optimal combination of Ru/Ta bilayer mask stacks and illumination source shapes to mitigate mask 3D effects at high-NA extreme ultraviolet lithography** *Optics Express* [[paper](https://doi.org/10.1364/oe.522907)]
- [2024] **Weakly guiding approximation of a three-dimensional waveguide model for extreme ultraviolet lithography simulation** *Journal of the Optical Society of America A* [[paper](https://dx.doi.org/10.1364/josaa.516610)]
- [2024] **Analysis and Applications of a Heralded Electron Source** [[paper](https://arxiv.org/abs/2406.18755)]
- [2024] **Wafer-Scale Fabrication of InGaP-on-Insulator for Nonlinear and Quantum Photonic Applications** [[paper](https://arxiv.org/abs/2406.18788)]
- [2024] **Lightwave-controlled relativistic plasma mirrors** [[paper](https://arxiv.org/abs/2406.06396)]
- [2024] **Xenon plasma-focused ion beam milling as a method to deterministically fabricate bright and high-purity single-photon sources operating at C-band** [[paper](https://arxiv.org/abs/2406.04682)]
- [2024] **Zn-Ti oxo cluster photoresists for EUV Lithography: Cluster structure and lithographic performance** *Chemical Engineering Journal* [[paper](https://doi.org/10.1016/j.cej.2024.152315)]
- [2024] **Mask structure optimization for beyond EUV lithography** *Optics Letters* [[paper](https://doi.org/10.1364/ol.523596)]
- [2024] **Accurate and efficient evaluation of the ionization potentials of extreme ultraviolet photoresists using density functionals and semi-empirical methods** *Moore and More* [[paper](https://doi.org/10.1007/s44275-024-00002-3)]
- [2024] **Can we improve the energy efficiency of EUV lithography?** [[paper](https://arxiv.org/abs/2405.11717)]
- [2024] **Tailored Fabrication of 3D Nanopores with Dielectric Oxides for Multiple Nanoscale Applications** [[paper](https://arxiv.org/abs/2405.02632)]
- [2024] **Silicon nitride integrated photonics from visible to mid-infrared spectra** [[paper](https://arxiv.org/abs/2405.10038)]
- [2024] **GHz-rate optical phase shift in light matter interaction-engineered, silicon-ferroelectric nematic liquid crystals** [[paper](https://arxiv.org/abs/2405.08833)]
- [2024] **Relationship between Defect Risks and Effective Reaction Radius for Deprotection in Chemically Amplified Resist Process for Extreme Ultraviolet Lithography** *Journal of Photopolymer Science and Technology* [[paper](https://dx.doi.org/10.2494/photopolymer.37.129)]
- [2024] **Design strategy of extreme ultraviolet resists** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ad3a4c)]
- [2024] **Optimization strategy for epoxy cross-linked molecular glass photoresist in EUV lithography** *Journal of Photochemistry and Photobiology A Chemistry* [[paper](https://doi.org/10.1016/j.jphotochem.2024.115684)]
- [2024] **Material and process optimization for EUV pattern rectification by DSA** [[paper](https://doi.org/10.1117/12.3010817)]
- [2024] **Application of higher absorption materials to the underlayer of EUV lithography** [[paper](https://doi.org/10.1117/12.3012067)]
- [2024] **Advanced processes in metal-oxide resists for high-NA EUV lithography** [[paper](https://doi.org/10.1117/12.3010207)]
- [2024] **Genetic optimization of aperiodic multilayer masks for high and hyper-NA EUV lithography** [[paper](https://doi.org/10.1117/12.3010983)]
- [2024] **Actinic patterned mask inspection for high-NA EUV lithography** [[paper](https://doi.org/10.1117/12.3010550)]
- [2024] **OPC and modeling solution towards 0.55NA EUV stitching** [[paper](https://doi.org/10.1117/12.3010519)]
- [2024] **High-NA benefit assessment through Zeiss AIMS EUV for tip-to-tip patterning by EUVL** [[paper](https://doi.org/10.1117/12.3011615)]
- [2024] **Attosecond Rabi Oscillations in High Harmonic Generation Resonantly Driven by Extreme Ultraviolet Laser Fields** [[paper](https://arxiv.org/abs/2404.04053)]
- [2024] **EUV lithography reaches 5 nm half-pitch** *SPIE Optical and EUV Nanolithography* [[paper](https://doi.org/10.1117/12.3010388)]
- [2024] **Computational distortion prediction method considering characteristics of EUV lithography** *SPIE Optical and EUV Nanolithography* [[paper](https://doi.org/10.1117/12.3010639)]
- [2024] **Exposure Tool Development Toward Advanced EUV Lithography: A Journey of 40 Years Driving Moore’s Law** *IEEE Electron Devices Magazine* [[paper](https://doi.org/10.1109/med.2023.3337129)]
- [2024] **Experimental characterization of model extreme ultraviolet resist materials** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.23.1.014602)]
- [2024] **Mask innovations on the eve of high NA EUV lithography** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ad38c7)]
- [2024] **Non-Destructive, High-Resolution, Chemically Specific, 3D Nanostructure Characterization using Phase-Sensitive EUV Imaging Reflectometry** [[paper](https://arxiv.org/abs/2404.02170)]
- [2024] **3D printing of hierarchical structures made of inorganic silicon-rich glass featuring self-forming nanogratings** [[paper](https://arxiv.org/abs/2403.17102)]
- [2024] **Metasurface-based planar microlenses for SPAD pixels** [[paper](https://arxiv.org/abs/2403.13396)]
- [2024] **Experimental realisation of a universal inverse-design magnonic device** [[paper](https://arxiv.org/abs/2403.17724)]
- [2024] **Bessel-beam direct-write of the etch-mask in a nano-film of alumina for high-efficiency Si solar cells** [[paper](https://arxiv.org/abs/2403.14237)]
- [2024] **Lithographically Defined Zerogap Strain Sensors** [[paper](https://arxiv.org/abs/2403.08288)]
- [2024] **Generation of Spatially Coherent Light at Extreme Ultraviolet Wavelengths** [[paper](https://arxiv.org/abs/2403.19750)]
- [2024] **Structured illumination microscopy with extreme ultraviolet pulses** [[paper](https://arxiv.org/abs/2403.19382)]
- [2024] **Synthesizing extreme-ultraviolet vector beams in a chip** [[paper](https://arxiv.org/abs/2403.11006)]
- [2024] **Bright Coherent Ultrahigh Harmonics in the keV X-Ray Regime from Mid-Infrared Femtosecond Lasers** [[paper](https://arxiv.org/abs/2403.19535)]
- [2024] **Sub-wavelength coherent imaging of periodic samples using a 13.5 nm tabletop high harmonic light source** [[paper](https://arxiv.org/abs/2403.19766)]
- [2024] **Fast spectroscopic imaging using extreme ultraviolet interferometry** [[paper](https://arxiv.org/abs/2403.03620)]
- [2024] **Simulation of flow and debris migration in extreme ultraviolet source vessel** *Physics of Fluids* [[paper](https://doi.org/10.1063/5.0190136)]
- [2024] **Extreme Ultraviolet Lithographic Performance and Reaction Mechanism of Polymeric Resist─Utilizing Radical- and Acid-Amplified Cross-Linking** *Chemistry of Materials* [[paper](https://doi.org/10.1021/acs.chemmater.3c02628)]
- [2024] **Multi-beam mask writing opens up new fields of application, including curvilinear mask pattern for high numerical aperture extreme ultraviolet lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.23.1.011205)]
- [2024] **Enhancement of photosensitivity and stability of Sn-12 EUV resist by integrating photoactive nitrate anion** *Applied Surface Science* [[paper](https://doi.org/10.1016/j.apsusc.2024.159564)]
- [2024] **Design and simulation of an extreme ultraviolet metalens based on the Pancharatnam–Berry phase** *Applied Optics* [[paper](https://doi.org/10.1364/ao.511899)]
- [2024] **SCAPSM: attenuated phase-shift mask structure for EUV lithography** *Applied Optics* [[paper](https://doi.org/10.1364/ao.517264)]
- [2024] **Advances, Application and Challenges of Lithography Techniques** [[paper](https://doi.org/10.1109/icacs60934.2024.10473245)]
- [2024] **Polarization splitter rotator on thin film lithium niobate based on multimode interference** [[paper](https://arxiv.org/abs/2402.15203)]
- [2024] **Additively manufactured ceramics for compact quantum technologies** [[paper](https://arxiv.org/abs/2402.10274)]
- [2024] **Loading-effect-based 3-D microfabrication empowers on-chip Brillouin optomechanics** [[paper](https://arxiv.org/abs/2402.02409)]
- [2024] **Laser patterning of magnonic structure via local crystallization of Yittrium Iron Garnet** [[paper](https://arxiv.org/abs/2402.14444)]
- [2024] **High-resolution MHz time- and angle-resolved photoemission spectroscopy based on a tunable vacuum ultraviolet source** [[paper](https://arxiv.org/abs/2402.00784)]
- [2024] **Attosecond vortex pulse trains** [[paper](https://arxiv.org/abs/2402.15225)]
- [2024] **Wide-bandgap optical materials for high-harmonics generation at the nanoscale** [[paper](https://arxiv.org/abs/2402.00327)]
- [2024] **LNoS: Lithium Niobate on Silicon Spatial Light Modulator** [[paper](https://arxiv.org/abs/2402.14608)]
- [2024] **Elastic and inelastic cross section of tin ions in an extreme ultraviolet lithography source** *SPIE Optical and EUV Nanolithography* [[paper](https://doi.org/10.1117/12.3013047)]
- [2024] **Roughness improvement by post-development treatment of CAR for high-NA EUV lithography** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3010231)]
- [2024] **Understanding and improving performance of 14-nm HP EUV lithography via rational design of materials** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3010498)]
- [2024] **Enhancing process stability and defect control in advanced EUV lithography via innovative track systems** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3011129)]
- [2024] **Extreme ultraviolet lithography reaches 5 nm resolution** *Nanoscale* [[paper](https://doi.org/10.1039/d4nr01332h)]
- [2024] **Emerging trends in the chemistry of polymeric resists for extreme ultraviolet lithography** *Polymer Chemistry* [[paper](https://doi.org/10.1039/d4py00957f)]
- [2024] **Fast source mask co-optimization method for high-NA EUV lithography** *Opto-Electronic Advances* [[paper](https://doi.org/10.29026/oea.2024.230235)]
- [2024] **Mechanisms of acid generation from ionic photoacid generators for extreme ultraviolet and electron beam lithography** *Physical Chemistry Chemical Physics* [[paper](https://doi.org/10.1039/d4cp01814a)]
- [2024] **Simulation of multiwavelength achromatic metalens in the extreme ultraviolet** *Optics Communications* [[paper](https://doi.org/10.1016/j.optcom.2024.130345)]
- [2024] **EUV-induced hydrogen desorption as a step towards large-scale silicon quantum device patterning** *Nature Communications* [[paper](https://doi.org/10.1038/s41467-024-44790-6)]
- [2024] **Free light-shape focusing in extreme-ultraviolet radiation with self-evolutionary photon sieves** *Scientific Reports* [[paper](https://doi.org/10.1038/s41598-024-51902-1)]
- [2024] **Development of a dynamic gas lock inhibited model for EUV-induced carbon deposition** *The Journal of Chemical Physics* [[paper](https://doi.org/10.1063/5.0182717)]
- [2024] **Reactive additive capillary stamping with double network hydrogel-derived aerogel stamps under solvothermal conditions** [[paper](https://arxiv.org/abs/2401.15013)]
- [2024] **RHDLPP: A multigroup radiation hydrodynamics code for laser-produced plasmas** [[paper](https://arxiv.org/abs/2401.01718)]
- [2024] **Optimization Design Method of a 6‐DOF Micromanipulation Mechanism for Extreme Ultraviolet Projection Lithography Objective Lens** *Shock and Vibration* [[paper](https://doi.org/10.1155/2024/6168723)]
- [2024] **极紫外光刻中的边缘放置误差控制** *Chinese Journal of Lasers* [[paper](https://doi.org/10.3788/cjl231470)]

##### 2023

- [2023] **Evaluation of H<sub>2</sub> Plasma‐Induced Damage in Materials for EUV Lithography** *Advanced Materials Interfaces* [[paper](https://doi.org/10.1002/admi.202300867)]
- [2023] **Enhancing mask synthesis for curvilinear masks in full-chip extreme ultraviolet lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.22.4.041606)]
- [2023] **Production of 13.5 nm light with 5% conversion efficiency from 2 <b> <i>μ</i> </b>m laser-driven tin microdroplet plasma** *Applied Physics Letters* [[paper](https://doi.org/10.1063/5.0174149)]
- [2023] **Unlocking High Performance, Ultra-Low Power Van der Waals Transistors: Towards Back-End-of-Line In-Sensor Machine Vision Applications** [[paper](https://arxiv.org/abs/2312.08634)]
- [2023] **Scalable nanoimprint manufacturing of multi-layer hybrid metasurface device** [[paper](https://arxiv.org/abs/2312.14297)]
- [2023] **Pollutant inhibition in an extreme ultraviolet lithography machine by dynamic gas lock** *Journal of Cleaner Production* [[paper](https://doi.org/10.1016/j.jclepro.2023.139664)]
- [2023] **Hyper NA EUV lithography: an imaging perspective** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.22.4.043202)]
- [2023] **Molybdenum carbide pellicle for high-power EUV lithography** [[paper](https://doi.org/10.1117/12.2686314)]
- [2023] **Analysis of extreme ultraviolet mask defect inspection based on complex amplitudes of the aerial images** [[paper](https://doi.org/10.1117/12.3007756)]
- [2023] **NIST efforts in extreme-ultraviolet metrology** [[paper](https://doi.org/10.1117/12.2686832)]
- [2023] **A study of high NA EUV pattern stitching using rigorous stochastic lithography simulation** [[paper](https://doi.org/10.1117/12.2688230)]
- [2023] **Actinic pattern mask inspection for high-NA EUV lithography** [[paper](https://dx.doi.org/10.1117/12.2686350)]
- [2023] **Status and outlook of EUV optics at ZEISS** [[paper](https://dx.doi.org/10.1117/12.2687658)]
- [2023] **Effects of EUV multilayer roughness on attenuated phase shift mask design** [[paper](https://dx.doi.org/10.1117/12.2688231)]
- [2023] **Applying Machine Learning Models on Metrology Data for Predicting Device Electrical Performance** [[paper](https://arxiv.org/abs/2312.09462)]
- [2023] **High-efficiency edge couplers enabled by vertically tapering on lithium-niobate photonic chips** [[paper](https://arxiv.org/abs/2311.05837)]
- [2023] **Evaluation of X-ray/EUV Nanolithography Facility at AS Through Wavefront Propagation Simulations** [[paper](https://arxiv.org/abs/2311.16458)]
- [2023] **Efficient generation of intense spatial and spatiotemporal vortex harmonics using plasma mirrors** [[paper](https://arxiv.org/abs/2311.13907)]
- [2023] **Generation of squeezed high-order harmonics** [[paper](https://arxiv.org/abs/2311.11257)]
- [2023] **Stannane in extreme ultraviolet lithography and vacuum technology: Synthesis and characterization** *Journal of Vacuum Science & Technology A Vacuum Surfaces and Films* [[paper](https://doi.org/10.1116/6.0002980)]
- [2023] **Atomistic Modeling Approach for Predicting Association of Photoacid Generators in Extreme Ultraviolet Polymeric Photoresists** *Chemistry of Materials* [[paper](https://doi.org/10.1021/acs.chemmater.3c01750)]
- [2023] **Protective Free-Standing Films for Projection Lithography Installations in the Extreme UV Range** *Russian Microelectronics* [[paper](https://dx.doi.org/10.1134/s1063739723700622)]
- [2023] **Effects of underlayer absorption coefficient on bridging risk in chemically amplified resist process for extreme ultraviolet lithography** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ad05ff)]
- [2023] **Aerial imaging (AIMS) based computational lithography model calibration and mask metrology for high-NA EUV** [[paper](https://dx.doi.org/10.1117/12.2688109)]
- [2023] **Actinic EUV mask qualification for next generation lithography** [[paper](https://dx.doi.org/10.1117/12.2681647)]
- [2023] **Design of A Large Field of View High Numerical Aperture Extreme Ultraviolet Lithography Illumination System** [[paper](https://dx.doi.org/10.1109/iwaps60466.2023.10366157)]
- [2023] **Resistless EUV lithography: photon-induced oxide patterning on silicon** [[paper](https://arxiv.org/abs/2310.01268)]
- [2023] **Non-destructive depth reconstruction of Al-Al_2Cu layer structure with nanometer resolution using extreme ultraviolet coherence tomography** [[paper](https://arxiv.org/abs/2311.10743)]
- [2023] **Large-Scale Bottom-Up Fabricated 3D Nonlinear Photonic Crystals** [[paper](https://arxiv.org/abs/2310.03386)]
- [2023] **Time-resolved photoemission electron microscopy on a ZnO surface using an extreme ultraviolet attosecond pulse pair** [[paper](https://arxiv.org/abs/2310.09666)]
- [2023] **High-resolution ptychographic imaging at a seeded free-electron laser source using OAM beams** [[paper](https://arxiv.org/abs/2310.11773)]
- [2023] **Aberration budget analysis of EUV lithography from the imaging performance of a contact layer in a 5  nm technology node** *Applied Optics* [[paper](https://doi.org/10.1364/ao.496461)]
- [2023] **4K Detectors Array for On-Wafer EUV Imaging in Lithography Control Beyond 5-nm Node** *IEEE Transactions on Electron Devices* [[paper](https://dx.doi.org/10.1109/ted.2023.3311413)]
- [2023] **Actinic patterned mask inspection for EUV lithography** [[paper](https://dx.doi.org/10.1117/12.2685011)]
- [2023] **Inverse-designed broadband low-loss grating coupler on thick lithium-niobate-on-insulator platform** [[paper](https://arxiv.org/abs/2309.12976)]
- [2023] **Scalable and Robust Beam Shaping Using Apodized Fish-bone Grating Couplers** [[paper](https://arxiv.org/abs/2309.08791)]
- [2023] **Erbium-ytterbium co-doped lithium niobate single-mode microdisk laser with an ultralow threshold of 1 uW** [[paper](https://arxiv.org/abs/2309.10512)]
- [2023] **Neural Lithography: Close the Design-to-Manufacturing Gap in Computational Optics with a 'Real2Sim' Learned Photolithography Simulator** [[paper](https://arxiv.org/abs/2309.17343)]
- [2023] **A low repetition rate optical frequency comb** [[paper](https://arxiv.org/abs/2309.09616)]

##### 2020

- [2020] **Extending EUV Lithography** *Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/3.2581446.ch10)]
- [2020] **Metrology for EUV Lithography** *Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/3.2581446.ch8)]
- [2020] **EUV Lithography Costs** *Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/3.2581446.ch9)]
- [2020] **Computational Lithography for EUV** *Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/3.2581446.ch6)]
- [2020] **Process Control for EUV Lithography** *Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/3.2581446.ch7)]

##### 1996

- [1996] **Development of Extreme Ultraviolet Lithography along the European route** *Extreme Ultraviolet Lithography (TOPS)* [[paper](https://doi.org/10.1364/eul.1996.eww13)]
- [1996] **Reflectance coatings for the vacuum/extreme ultraviolet region** *Extreme Ultraviolet Lithography (TOPS)* [[paper](https://doi.org/10.1364/eul.1996.rmc173)]

[⬆ Back to top](#paper-list)

#### DUV Lithography

##### 2026

- [2026] **Nanotransferred plasmonic metasurface fiber sensor for in situ sulfide monitoring in marine environments** *Discover Nano* [[paper](https://doi.org/10.1186/s11671-026-05020-8)]
- [2026] **Nanoimprint Lithography Enabled Lubricant Infused Nano‐Fibrillar Slippery PVDF‐HFP for Enhanced Fog Harvesting, Anti‐Fouling and Transparency** *Small* [[paper](https://doi.org/10.1002/smll.75817)]

##### 2025

- [2025] **Enhancing lithographic resolution for via and metal layers in advanced semiconductor manufacturing: NTD-based multipatterning strategies** [[paper](https://doi.org/10.1117/12.3093046)]
- [2025] **Complex L/S and via patterning for damascene interconnects using nanoimprint lithography** [[paper](https://doi.org/10.1117/12.3051230)]

##### 2024

- [2024] **Electrical evaluation of copper damascene interconnects based on nanoimprint lithography compared with ArF immersion lithography for back-end-of-line process** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ad2416)]
- [2024] **Synthesis of micro-crosslinked adamantane-containing matrix resins designed for deep-UV lithography resists and their application in nanoimprint lithography** *Nanoscale* [[paper](https://doi.org/10.1039/d4nr00844h)]

[⬆ Back to top](#paper-list)

#### High-NA EUV

##### 2026

- [2026] **40% boost in extreme ultraviolet conversion efficiency via simultaneous dual-beam 2-μm laser irradiation.** *MED* [[paper](https://doi.org/10.1364/ol.607856)]
- [2026] **Editorial for the Special Issue on Recent Advances in Lithography.** *MED* [[paper](https://doi.org/10.3390/mi17090996)]
- [2026] **Evaluating an alternative Pt-W alloy as a low-n EUV mask absorber: Film properties and imaging performance.** *MED* [[paper](https://doi.org/10.1016/j.isci.2026.116912)]
- [2026] **High-numerical-aperture extreme ultraviolet flat optics via a cascaded momentum relay.** *MED* [[paper](https://doi.org/10.1038/s41467-026-78214-4)]
- [2026] **Extreme ultraviolet vortex light tubes by chromatic wavefront shaping of high harmonics** *PPR* [[paper](https://doi.org/10.21203/rs.3.rs-11010936/v1)]

##### 2025

- [2025] **Multi-NA Metalens Array for Compact High-NA Microscopy** [[paper](https://arxiv.org/abs/2510.07123)]
- [2025] **Compact vacuum levitation and control platform with a single 3D-printed fiber lens** [[paper](https://arxiv.org/abs/2504.15734)]
- [2025] **High Numerical Aperture Achromatic Meta-Devices through Dispersion Compensation** [[paper](https://arxiv.org/abs/2504.02535)]
- [2025] **High-efficiency EUV mask defect compensation method based on the pixelated absorber layer correction.** *MED* [[paper](https://doi.org/10.1364/oe.574817)]

##### 2024

- [2024] **FDTD-based Inverse Design enables f/0.27 flat Microlens Array for Integral Imaging** [[paper](https://arxiv.org/abs/2404.11573)]
- [2024] **High-temperature stability of ambient-cured one-part alkali-activated materials incorporating graphene for thermal energy storage** [[paper](https://arxiv.org/abs/2402.13543)]
- [2024] **Two-step focusing anamorphic catadioptric telescope and componentwise aberration compensations** [[paper](https://arxiv.org/abs/2401.10762)]

##### 2020

- [2020] **Dielectric Response Spectroscopy as Means to Investigate Interfacial Effects for Ultra-Thin Film Polymer-Based High NA EUV Lithography.** *MED* [[paper](https://doi.org/10.3390/polym12122971)]

[⬆ Back to top](#paper-list)

#### Multi-Patterning

##### 2026

- [2026] **Bright and Uniform Silicon Carbide Nanophotonic Arrays for Scalable Nanoscale Quantum Sensing** [[paper](https://arxiv.org/abs/2611.16252)]
- [2026] **Fabrication of nanoimprint templates for scalable and shape-flexible patterning** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3114439)]
- [2026] **Impact of Structural Design on Magneto-Mechanical Resonators: The Case of a Jewel Bearing Variant** [[paper](https://arxiv.org/abs/2607.29430)]
- [2026] **Wafer-Scale Self-Aligned Bilayer Hole Mold Fabrication and Pattern Replication via Nanoimprint Lithography** *Journal of Microelectromechanical Systems* [[paper](https://doi.org/10.1109/jmems.2026.3711122)]
- [2026] **Fast readout for large scale spin-based qubits** [[paper](https://arxiv.org/abs/2603.10696)]
- [2026] **High-Stress Si3N4 Reflective Membranes Monolithically Integrated with Cavity Bragg Mirrors** [[paper](https://arxiv.org/abs/2603.02490)]
- [2026] **Self-aligned optical microcomb emerging between octave separated lasers** [[paper](https://arxiv.org/abs/2602.05151)]

##### 2025

- [2025] **A New Alternative to Self-Aligned Double Patterning: Pitch Splitting by Atomic Layer Etching** *ECS Meeting Abstracts* [[paper](https://doi.org/10.1149/ma2025-02311614mtgabs)]

##### 2024

- [2024] **Nanoimprinting and backside ultraviolet lithography for fabricating metal nanostructures with higher aspect ratio** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/ad8bcb)]
- [2024] **NiOx/\b{eta}-Ga2O3 Heterojunction Diode Achieving Breakdown Voltage &gt;3 kV with Plasma Etch Field-Termination** [[paper](https://arxiv.org/abs/2409.17374)]
- [2024] **Complex-valued scatter compensation in nonlinear microscopy** [[paper](https://arxiv.org/abs/2406.19031)]
- [2024] **Nanoimprint lithography performance advances for new application spaces** [[paper](https://doi.org/10.1117/12.3012070)]
- [2024] **Development of nanoimprint templates by multiple patterning technology and its application** *SPIE Novel Patterning Technologies* [[paper](https://doi.org/10.1117/12.3010084)]
- [2024] **Low-loss liquid metal interconnects for superconducting quantum circuits** [[paper](https://arxiv.org/abs/2404.00770)]

##### 2023

- [2023] **Establishing a nanoimprint lithography ecosystem** [[paper](https://doi.org/10.1117/12.2687092)]

[⬆ Back to top](#paper-list)

#### Nanoimprint Lithography

##### 2026

- [2026] **Nano‐Negative‐Template Manufacturing for Scalable Hybrid Meta‐Optical Systems** *Advanced Science* [[paper](https://doi.org/10.1002/advs.79144)]
- [2026] **Colored Silicon/PEDOT:PSS Hybrid Solar Cells Enabled by Modified Grating-Structured Polymer Interfaces** *ACS Applied Energy Materials* [[paper](https://doi.org/10.1021/acsaem.6c02884)]
- [2026] **Kinetic and Interfacial Control of Pattern Fidelity in Nanoimprint Lithography** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.6c20342)]
- [2026] **Nanoimprint Lithography for Creating 2.5D Microoptical and Optoelectronic Elements** *Bulletin of the Russian Academy of Sciences: Physics* [[paper](https://doi.org/10.1134/s106287382670245x)]
- [2026] **Amino-functionalized dextran palmitate films for thermal nanoimprint lithography and topography-guided cell organization** *Carbohydrate Polymer Technologies and Applications* [[paper](https://doi.org/10.1016/j.carpta.2026.101307)]
- [2026] **ETCH-FREE & UV-FREE nanoimprint lithography for high-damage-threshold laser optics: coatings, moth-eye structures, and diffraction gratings** *SPIE Laser Damage Symposium: Laser-Induced Damage in Optical Materials* [[paper](https://doi.org/10.1117/12.3123200)]
- [2026] **Tape-assisted subtractive nanoimprint lithography of aluminum nanohole metasurfaces for chip-scale spectral sensing** *Sensors and Actuators B Chemical* [[paper](https://doi.org/10.1016/j.snb.2026.141174)]
- [2026] **Additional file 1 of Mid-IR diffraction gratings fabricated via nanoimprint lithography for chirped pulse amplification** *Figshare* [[paper](https://doi.org/10.6084/m9.figshare.34919600)]
- [2026] **Additive fabrication of nickel wire-grid polarizers by nanoimprint-guided electroforming** *Precision Engineering* [[paper](https://doi.org/10.1016/j.precisioneng.2026.10.033)]
- [2026] **Wavon Field-Based Generalized In-Memory Computing Chip Architecture** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23983918)]
- [2026] **Cicada wing-inspired antibacterial nanopatterned COP resin structure reduces HUVEC cell proliferation** *Scientific Reports* [[paper](https://doi.org/10.1038/s41598-026-78054-8)]
- [2026] **GUS - Static Skyrmion Array Electromagnetic Evanescent Wave General Unified Storage Architecture** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23985357)]
- [2026] **Nanoimprinted Infrared Metasurface Multispectral Filters for Neural‐Network‐Assisted Low‐Temperature Sensing** *Nanophotonics* [[paper](https://doi.org/10.1002/nap2.70345)]
- [2026] **FePt alloy nanoparticles for magnetic data recording and lanthanide-doped nanoparticles for biocompatibility study** *PolyU Institutional Research Archive (Hong Kong Polytechnic University)* [[paper](https://hdl.handle.net/10397/122260)]
- [2026] **Nanoimprint lithography for metasurfaces built from functional nanoparticles** *Matter* [[paper](https://doi.org/10.1016/j.matt.2026.103063)]
- [2026] **Mechanically Robust UV-Curable Nanoimprint Resists Enabled by Stable Crosslinked Polymer Networks for High-Fidelity Nanopattern Replication** *Polymer* [[paper](https://doi.org/10.1016/j.polymer.2026.131113)]
- [2026] **Enhancing the performance of perovskite photodetectors through template-imprinted biomimetic plasmonic nanostructures** *Applied Physics Letters* [[paper](https://doi.org/10.1063/5.0351553)]
- [2026] **Roll-to-Plate Fabrication of Gold Nanopillar SERS Chips for Phthalate Detection and Classification** *Research Square* [[paper](https://doi.org/10.21203/rs.3.rs-11571597/v1)]
- [2026] **Experimental demonstration of a large-scale polymer-based guided-mode resonant metagrating for trichromatic reflection** *Photonics Research* [[paper](https://doi.org/10.1364/prj.607747)]
- [2026] **Self-Limiting Diffusion Governs the Formation of Iridium Oxide Electrocatalysts** *Chemistry of Materials* [[paper](https://doi.org/10.1021/acs.chemmater.6c01690)]
- [2026] **Interpreting Mechano‐Virucidal Activity: Comment on “Designing Scalable Mechano‐Virucidal Nanostructured Acrylic Surfaces for Enhanced Viral Inactivation”** *Advanced Science* [[paper](https://doi.org/10.1002/advs.78946)]
- [2026] **Engineering performant SERS-active platforms: the evolution of thermal nanoimprint lithography in plasmonics** *Frontiers in Nanotechnology* [[paper](https://doi.org/10.3389/fnano.2026.2013827)]
- [2026] **Surrogate-driven end-to-end fabrication optimization for nanoimprinted free-form micro-optics in MicroLED HUDs** *Research Square* [[paper](https://doi.org/10.21203/rs.3.rs-11604421/v1)]
- [2026] **Template-Assisted Fabrication and Interfacial Nanowelding of 3D Silver Nanowire Networks for Tunable Polarization-Dependent Optical Response** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/aec608)]
- [2026] **Parameter Investigation for Stamp Manufacturing of Complex 3D Geometries Using Nanoimprint Lithography** *Advanced Materials Technologies* [[paper](https://doi.org/10.1002/admt.71426)]
- [2026] **Designing Stable Photoresists Using Polymers With Photoinduced Reversible Solid‐to‐Liquid Transitions for Nanoimprint Lithography** *Small* [[paper](https://doi.org/10.1002/smll.76466)]
- [2026] **Wavefront distortion in AR waveguide combiners induced by nanoimprint lithography surface relief grating deformation** *Industrial Optical Devices and Systems (ODS)* [[paper](https://doi.org/10.1117/12.3113111)]
- [2026] **An Exactly Constrained Machine Architecture for Overlay Improvement in Large-Area Roll-to-Plate UV Nanoimprint Lithography** *TU/e Research Portal* [[paper](https://research.tue.nl/en/studentTheses/868a7a2f-80b4-4aa7-bca5-6a8ff306c085)]
- [2026] **Quasi-2D perovskite photonic crystals for single-mode lasing via synergistic material and structural optimization by nanoimprint lithography** *Optics Express* [[paper](https://doi.org/10.1364/oe.618648)]
- [2026] **High Polarization‐Sensitivity Cs 2 AgBiBr 6 Lead‐Free Perovskite Vertically‐Architected Field‐Effect Phototransistors Fabricated via Optimal Nanoimprint Lithography** *Small* [[paper](https://doi.org/10.1002/smll.76394)]
- [2026] **Supplementary document for Quasi-2D Perovskite Photonic Crystals for Single-Mode Lasing via Synergistic Material and Structural Optimization by Nanoimprint Lithography - 8104054.pdf** *Figshare* [[paper](https://doi.org/10.6084/m9.figshare.34747350)]
- [2026] **Nonexclusive patent, know-how and technology license to use inventions, fabrication methods, including flat optics fabrication via nanoimprint lithography, to develop, make, have made, manufacture, distribute, market, import, export, sell and have sold industrial and consumer optics products and systems, flat optics and metalenses for imaging products via semiconductor process, including visible wavelengths metalenses on silicon substrate, glass and other wafer level hybrid metalenses, enhancements, hardware, software, accessories and manuals.** *RoyaltyStat Library* [[paper](https://doi.org/10.34675/l42945)]
- [2026] **High-fidelity fabrication of sub-millimeter thickness silica glass optical components via a synergistic suppression strategy in UV imprint lithography** *Optics & Laser Technology* [[paper](https://doi.org/10.1016/j.optlastec.2026.116670)]
- [2026] **Recent advances in nanofabrication strategies for biosensors: from precision nanopatterning to scalable, flexible, and AI-assisted manufacturing** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/aeb131)]
- [2026] **Sequential Dissolution Demolding for the Replication of Multifunctional High‐Aspect‐Ratio Copper Micropillar Arrays** *Small* [[paper](https://doi.org/10.1002/smll.76212)]
- [2026] **Fine silver wiring using replica mold with light shielding film** *Micro and Nano Engineering* [[paper](https://doi.org/10.1016/j.mne.2026.100404)]
- [2026] **Polarization-manipulating metasurfaces: A comprehensive review on design, manufacturing, and application** *Results in Engineering* [[paper](https://doi.org/10.1016/j.rineng.2026.113337)]
- [2026] **Toroidal Dipole‐Dominated High‐Performance Optical Sensors via Nanoimprinted Tetramer Architectures** *Nanophotonics* [[paper](https://doi.org/10.1002/nap2.70336)]
- [2026] **Novel, high refractive index materials systems for additive manufacturing of efficient metasurfaces in the visible and IR** *Current Developments in Lens Design and Optical Engineering* [[paper](https://doi.org/10.1117/12.3113997)]
- [2026] **Moiré Patterns-Based Low-Cost Flexible SERS Substrates for Multi-Analyte Detection of Biological and Chemical Molecules** *ACS Applied Nano Materials* [[paper](https://doi.org/10.1021/acsanm.6c02263)]
- [2026] **Road to Practical Manufacturing of Nanopattern‐Scaffolded Functional Devices: From Scalable Mechanical Nanopatterning to Multidimensional Integration With Functional Materials** *Small* [[paper](https://doi.org/10.1002/smll.76423)]
- [2026] **Amino acid-derived phosphoramidate vinyl esters enable surface-eroding photopolymers for additive manufacturing with tunable mechanics** *Journal of Materials Chemistry B* [[paper](https://doi.org/10.1039/d6tb01595f)]
- [2026] **Nanoimprint lithography for scalable electronic and photonic nanomanufacturing** *Discover Nano* [[paper](https://doi.org/10.1186/s11671-026-04870-6)]
- [2026] **Design and fabrication of micronano optical devices based on electrochemical nanoimprint lithography** *International Conference on Precision Instruments and Optical Engineering (PIOE)* [[paper](https://doi.org/10.1117/12.3122236)]
- [2026] **Master-based distortion correction method for wafer-scale nanoimprint lithography** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3118681)]
- [2026] **Rigid crosslinked hybrid silicone resists for nanoimprint lithography toward high-fidelity replication** *Nano Research* [[paper](https://doi.org/10.26599/nr.2026.94909205)]
- [2026] **A comparative study of air cushion and roll-to-plate pressing in wafer-level nanoimprint lithography** *Discover Nano* [[paper](https://doi.org/10.1186/s11671-026-04958-z)]
- [2026] **Nanoimprint Lithography-Derived Scalable Periodic Au Metasurfaces as Reproducible SERS Substrates for Cotinine Biomarker Detection in Real Biological Matrices** *ACS Applied Nano Materials* [[paper](https://doi.org/10.1021/acsanm.6c03123)]
- [2026] **Controlled Synthesis, Growth, and Assembly of Gold Nanostructures** *University of Notre Dame* [[paper](https://doi.org/10.7274/33438703)]
- [2026] **Enhanced Circular Dichroism in 3D Helical-Shaped Chiral Plasmonic Metamaterials Assembled from Colloidal Nanocrystals** *Nano Letters* [[paper](https://doi.org/10.1021/acs.nanolett.6c03346)]
- [2026] **Large‑area nanoimprinted metasurfaces for wide-angle broadband antireflection with refractory and laser durability** *AIP Publishing* [[paper](https://doi.org/10.60893/figshare.apl.c.8675685)]
- [2026] **Nanoscale Rear‐Interface Architecture Enables 36.2 mA cm −2 Photocurrent in Ultrathin and Bifacial ACIGS Solar Cells Through Light Management** *Laser & Photonics Review* [[paper](https://doi.org/10.1002/lpor.71899)]
- [2026] **Exploring the mechanical resilience of light-management nanostructures: Wear and degradation analysis of silicon moth-eye-inspired surfaces for photovoltaic applications** *Surfaces and Interfaces* [[paper](https://doi.org/10.1016/j.surfin.2026.110851)]
- [2026] **All-Dielectric Metasurfaces in Fundamentals, Materials, and Emerging Applications** *ChemRxiv* [[paper](https://doi.org/10.26434/chemrxiv.15008898/v2)]
- [2026] **Control of topography for scanner patterning using inkjet adaptive planarization** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.4.041805)]
- [2026] **Microfabrication Strategies for Silicon Anodes in On-Chip and Miniaturized Batteries** *Micromachines* [[paper](https://doi.org/10.3390/mi17091103)]
- [2026] **Thermal-Induced Morphological Evolution of Highly Ordered Gold Nanoarrays for Ultrasensitive Digital Biodetection** *ACS Nanoscience Au* [[paper](https://doi.org/10.1021/acsnanoscienceau.6c00110)]
- [2026] **Capillary-Driven Flow in Triangular Nanofluidic Channel Fabricated via Nanoimprint Lithography with Heterogeneous Semiconductor Materials** *ACS Omega* [[paper](https://doi.org/10.1021/acsomega.6c07925)]
- [2026] **A Defect-Tolerant Nano-Manufacturing Framework Toward Low-CapEx Functional Computing: Integrating Nanoimprint Lithography, Directed Self-Assembly, and Hardware–Software Co-Design** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21857914)]
- [2026] **Thermomechanical regulation of quasi-2D perovskite photonic structures via nanoimprint** *Science Advances* [[paper](https://doi.org/10.1126/sciadv.aef0259)]
- [2026] **Thermally driven air-lifted nanoparticle aggregation via Marangoni flow on organogel microgrids** *Applied Surface Science* [[paper](https://doi.org/10.1016/j.apsusc.2026.168008)]
- [2026] **Enhanced light extraction in flex-mold nanopatterned scintillators for TOF-PET** *Physics in Medicine and Biology* [[paper](https://doi.org/10.1088/1361-6560/ae97d1)]
- [2026] **Material-process coupling in nanoimprint lithography: stamp mechanics, resist behaviour and demolding energetics** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21996910)]
- [2026] **Polymer Ring Resonator Fabricated by Nanoimprint for Ultrasound Detection** *International Conference on Optical MEMS and Nanophotonics* [[paper](https://doi.org/10.1109/omn70392.2026.11646706)]
- [2026] **Topology-Directed Siloxane-Based Thiol–Ene Photoresists for Ultraviolet Nanoimprint Lithography** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.6c04362)]
- [2026] **Simulation-GuidedAtomic Layer Deposition EnablesDeterministic Interfacial Mechanics for Predictive Nanoimprint Lithography** *Figshare* [[paper](https://figshare.com/articles/journal_contribution/Simulation-Guided_Atomic_Layer_Deposition_Enables_Deterministic_Interfacial_Mechanics_for_Predictive_Nanoimprint_Lithography/32921706)]
- [2026] **Scalable fabrication of tunable phase-change metasurfaces via soft-nanoimprint lithography [Invited]** *Optical Materials Express* [[paper](https://doi.org/10.1364/ome.604052)]
- [2026] **SequentialMultistep Nanoimprint Lithography Fabricationof Zero-Mode Waveguide Nanoaperture Arrays to Enhance Single-MoleculeFluorescence Detection** *ACS Photonics* [[paper](https://doi.org/10.1021/acsphotonics.6c00788)]
- [2026] **Precision engineering of molecular orientation in amorphous polymer via thermal nanoimprint lithography: From flow mechanics to optical encryption** *Journal of Vacuum Science & Technology B Nanotechnology and Microelectronics Materials Processing Measurement and Phenomena* [[paper](https://doi.org/10.1116/6.0005562)]
- [2026] **<strong>Metallic Cicada Wing-Inspired Surfaces Fabricated via Nanoimprint Lithography Coupled with Pulse Electrodeposition for Enhanced Wetting and Thermal Functionality</strong>** *AIP Publishing* [[paper](https://doi.org/10.60893/figshare.apl.c.8517432)]
- [2026] **Nanoimprint on Silicon for Opto-Electronic Applications** *Micro* [[paper](https://doi.org/10.3390/micro6030055)]
- [2026] **A Scalable Large‐Area Fabrication Strategy for Transparent Polymeric Encapsulated Metagratings** *Nanophotonics* [[paper](https://doi.org/10.1002/nap2.70224)]
- [2026] **Resin‐Imprinted Metasurfaces With Dumbbell Resonances in the Visible** *Advanced Optical Materials* [[paper](https://doi.org/10.1002/adom.71465)]
- [2026] **A Sub-Micron Bidirectional Neural Interface With Integrated JFET Sensing, Stimulation, and Magnetic Spatial Self-Calibration** *Figshare* [[paper](https://figshare.com/articles/preprint/A_Sub-Micron_Bidirectional_Neural_Interface_With_Integrated_JFET_Sensing_Stimulation_and_Magnetic_Spatial_Self-Calibration/32872385)]
- [2026] **Moth-eye nanostructured surface with patterned superhydrophilic regions on a superhydrophobic background** *Journal of Photopolymer Science and Technology* [[paper](https://doi.org/10.2494/photopolymer.39.189)]
- [2026] **Multi-Channel Anti-CounterfeitingLabels via GuidedChiral Au Nanoparticle Arrays Derived from Self-Assembled Block Copolymers** *ACS Applied Nano Materials* [[paper](https://doi.org/10.1021/acsanm.6c00732)]
- [2026] **Simulation-Guided Atomic Layer Deposition Enables Deterministic Interfacial Mechanics for Predictive Nanoimprint Lithography** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.6c10450)]
- [2026] **Long Alkyl Tails Amplify Photoswitchable Glass Transition Temperatures of Azopolymers for Nanoimprint Lithography** *Chinese Journal of Polymer Science* [[paper](https://doi.org/10.1007/s10118-026-3637-2)]
- [2026] **Mid-IR diffraction gratings fabricated via nanoimprint lithography for chirped pulse amplification** *Research Square* [[paper](https://doi.org/10.21203/rs.3.rs-9581382/v1)]
- [2026] **Metallic cicada wing-inspired surfaces fabricated via nanoimprint lithography coupled with pulse electrodeposition for enhanced wetting and thermal functionality** *Applied Physics Letters* [[paper](https://doi.org/10.1063/5.0332491)]
- [2026] **Conformal, transparent, and efficient MXene grid antennas for flexible wireless electronics** *Science Advances* [[paper](https://doi.org/10.1126/sciadv.aee8104)]
- [2026] **Printable grayscale nano-template for full-colour organic light-emitting diode near-eye displays with 3D achromatic metalenses** *Nature Communications* [[paper](https://doi.org/10.1038/s41467-026-73940-1)]
- [2026] **High-precision nanoimprinting of anti-reflective subwavelength concave arrays** *Applied Optics* [[paper](https://doi.org/10.1364/ao.599345)]
- [2026] **Nano-Fabrication Techniques for All-Optical Sequential Logic Circuits: A Review** *Iraqi Journal of Natural Sciences and Nanotechnology* [[paper](https://doi.org/10.47758/ijnsn.v7i1.302)]
- [2026] **Mass-production of antireflection films via RTR-UV-NIL and their various applications** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/ae7c0c)]
- [2026] **UnclonableThree-Level Holograms for Two-Factor VisualAuthentication via One-Step Cascade-Nanostructure Imprinting** *Figshare* [[paper](https://figshare.com/articles/journal_contribution/Unclonable_Three-Level_Holograms_for_Two-Factor_Visual_Authentication_via_One-Step_Cascade-Nanostructure_Imprinting/32731714)]
- [2026] **Photoresponsive Cyanated Azopolymers With Enhanced Identifiability of Photopatterned and Nanoimprinted Structures for Orthogonal Dual‐Mode Encryption** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.76479)]
- [2026] **Automated design workflow for enhancing nanoplasmonic surface sensitivity: simulation-guided optimization validated by thin-film measurements** *Nano Express* [[paper](https://doi.org/10.1088/2632-959x/ae7e11)]
- [2026] **Near‐Unity Chiral Lasing Enabled by Quasi‐Bound States in the Continuum** *Advanced Materials* [[paper](https://doi.org/10.1002/adma.73740)]
- [2026] **Metamaterials and Negative Refraction: From Electromagnetic Theory to Emerging Photonic Devices** *Iconic Research and Engineering Journals* [[paper](https://doi.org/10.64388/irev9i11-1718174)]
- [2026] **Fabrication of fine metal patterns using solvent-soluble UV-curable resin** *Micro and Nano Engineering* [[paper](https://doi.org/10.1016/j.mne.2026.100365)]
- [2026] **A disordered nanostructured surface for ultra-transparent, self-cleaning and durable photovoltaic glass** *Nano Research* [[paper](https://doi.org/10.26599/nr.2026.94908912)]
- [2026] **Efficient and Tunable Narrowband Second‐Harmonic Generation by a Large‐Area Etchless Lithium Niobate Metasurface** *Laser & Photonics Review* [[paper](https://doi.org/10.1002/lpor.71456)]
- [2026] **PROJECT GENESIS: SOLAR GEOMETRY APPLIED DURING A CRISIS** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.20794935)]
- [2026] **Negligible Impact of UV-Curable Resist Shrinkage on NIL Pattern Fidelity** *Research Square* [[paper](https://doi.org/10.21203/rs.3.rs-9662800/v1)]
- [2026] **Expanded field of view light-field extended-reality displays with metalens array** *Light Science & Applications* [[paper](https://doi.org/10.1038/s41377-026-02266-w)]
- [2026] **An Integrated Physics-Based and Data-Driven Framework for Defect Prediction in Advanced Nanoimprint Lithography Toward Inorganic Semiconductor Patterning** *Micromachines* [[paper](https://doi.org/10.3390/mi17060674)]
- [2026] **Nanoimprint Lithography for Manufacturing of Semiconductor Device** *Seikei-Kakou* [[paper](https://doi.org/10.4325/seikeikakou.38.226)]
- [2026] **A Review on the Research Progress of Imprint Film Materials for Nanoimprint Lithography** *Micromachines* [[paper](https://doi.org/10.3390/mi17050596)]
- [2026] **UV-nanoimprint lithography for nanostructured surface enhanced Raman spectroscopy substrates** [[paper](https://doi.org/10.1117/12.3106361)]
- [2026] **Nanostructured sol-gel TiO₂ layers fabricated by nanoimprint lithography for enhanced light absorption in photocatalysis** [[paper](https://doi.org/10.1117/12.3099174)]
- [2026] **Direct nanoimprint lithography is a versatile, additive full-wafer manufacturing platform for all-inorganic metaoptics and AR waveguides** [[paper](https://doi.org/10.1117/12.3108621)]
- [2026] **Differentiable library-based inverse design of achromatic metalens for full-color near-eye displays** *Nature Communications* [[paper](https://doi.org/10.1038/s41467-026-73103-2)]
- [2026] **High‐Index, Low‐Loss Optical Material Platforms for Ultra‐Broadband Ultraviolet‐to‐Visible Achromatic Metalenses** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.75854)]
- [2026] **Inverse design method for large-scale metalenses in reflection employing innovative deep neural networks envisioning future virtual reality applications** [[paper](https://doi.org/10.1117/12.3098738)]
- [2026] **Sub–10-nm imprint lithography on elastomers by chain translocated crystallization in nanochannels** *Science Advances* [[paper](https://doi.org/10.1126/sciadv.aec3829)]
- [2026] **Visible light metalens collimator for automotive lighting** [[paper](https://doi.org/10.1117/12.3098700)]
- [2026] **Nanoimprinted electro-optic modulator with sol-gel barium titanate** [[paper](https://doi.org/10.1117/12.3099759)]
- [2026] **Solution‐Processed Submicron‐Channel Organic Ferroelectric Memristors with a Low Operation Voltage of 1 V** *Small Methods* [[paper](https://doi.org/10.1002/smtd.70740)]
- [2026] **Optical substrate switchable with transmission/cut-off depending on the direction of the incidence, by a high-aspect-ratio slanted grating structure** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae6c30)]
- [2026] **Extending the boundaries of ultraviolet-visible meta-optics via direct imprinting of tantalum pentoxide composite** *Microsystems & Nanoengineering* [[paper](https://doi.org/10.1038/s41378-026-01255-8)]
- [2026] **Flexible Metasurface Deposition Using Transferable Layer** *Photonics* [[paper](https://doi.org/10.3390/photonics13050453)]
- [2026] **Preparation of T-shaped hollow Au nanocylinder arrays for the detection of hydrazine based on a Schiff base reaction** *Chinese Journal of Analytical Chemistry* [[paper](https://doi.org/10.1016/j.cjac.2026.100751)]
- [2026] **A study of lithography process comparison for Co-Package Optics** *IEEE Electronic Components and Technology Conference (ECTC)* [[paper](https://doi.org/10.1109/ectc51846.2026.00371)]
- [2026] **Nanoimprint lithography progress in manufacturing and integration** [[paper](https://doi.org/10.1117/12.3091669)]
- [2026] **A Defect-Tolerant Nano-Manufacturing Framework for Ultra-Low-Cost Functional Computing: Integrating Nanoimprint Lithography, Directed Self-Assembly, and Hardware–Software Co-Design** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.19426128)]
- [2026] **Design for Functional Resin Filling Process for Direct Nanoimprint Lithography** [[paper](https://doi.org/10.23919/icep-hbs69241.2026.11550575)]
- [2026] **Fabrication of diffractive optical elements via electrochemical nanoimprint lithography** *Electrochimica Acta* [[paper](https://doi.org/10.1016/j.electacta.2026.148956)]
- [2026] **Nanostructure product development and volume manufacturing utilizing nanoimprint lithography** [[paper](https://doi.org/10.1117/12.3098009)]
- [2026] **Modelling Key Performance Indicators (KPIs) in the Optimisation of Nanoimprint Lithography (NIL) Processes** *Micromachines* [[paper](https://doi.org/10.3390/mi17040491)]
- [2026] **Atomic layer etching pitch splitting (APSTM) for nanoimprint lithography: combining simplicity, precision, and sustainability** [[paper](https://doi.org/10.1117/12.3090598)]
- [2026] **From coffee rings to slopes: solid content effects in inkjet coating for nanoimprint lithography** *Nano Express* [[paper](https://doi.org/10.1088/2632-959x/ae5c25)]
- [2026] **Breakthrough in 19 nm half-pitch W damascene interconnects using nanoimprint lithography and atomic-scale processing** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae5c12)]
- [2026] **Overcoming Debye Length Limitations in Electrolyte‐Gated Transistor Biosensors Using Nanoscale‐Grooved Oxide Semiconductors Fabricated by Thermal Nanoimprint Lithography (Adv. Funct. Mater. 30/2026)** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.75119)]
- [2026] **High‐Efficiency Nano‐Interdigitated Heterojunction Photovoltaics Through Aggregation‐Controlled Film Formation and Nanoimprint Engineering** *Small* [[paper](https://doi.org/10.1002/smll.73481)]
- [2026] **Multi-scale simulation of the full-scale demolding process for slanted gratings and optimization of demolding directions and mechanical properties of the working stamp** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae5aaa)]
- [2026] **Humidity-responsive Fmoc-peptide/PDMS nanocomposite films: Swelling-driven optical modulation** *Colloids and Surfaces A Physicochemical and Engineering Aspects* [[paper](https://doi.org/10.1016/j.colsurfa.2026.140473)]
- [2026] **Enhanced Green Photoluminescence of QDs in Color-Conversion Metasurfaces via Nanoimprinted High-Index Ultrathin Layers** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.6c03846)]
- [2026] **Large-area nanoimprinting for panel-level packaging** *SPIE Novel Patterning Technologies* [[paper](https://doi.org/10.1117/12.3090665)]
- [2026] **Hollow Au nanocylinder array prepared by UV-nanoimprint lithography combined with Glancing angle deposition of electron beam evaporation for SERS detection** *Colloids and Surfaces A Physicochemical and Engineering Aspects* [[paper](https://doi.org/10.1016/j.colsurfa.2026.140220)]
- [2026] **Reconfigurable, Temperature Resilient Phase‐Change Metasurfaces Fabricated via High Throughput Nanoimprinting Lithography** *Advanced Science* [[paper](https://doi.org/10.1002/advs.202521515)]
- [2026] **Zinc oxide nanorods modified thin film gold electrode designed by nanoimprint lithography technique for simultaneous electrochemical determination of two heavy metal ions** *Analytical Sciences* [[paper](https://doi.org/10.1007/s44211-026-00899-w)]
- [2026] **On the practical utility of nanoimprint lithography for a small research laboratory** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/ae4c97)]
- [2026] **Nanoimprint lithography for the fabrication of multimode waveguide-based out-of-plane optical interconnect** [[paper](https://doi.org/10.1117/12.3081251)]
- [2026] **Impact of nanoimprint lithography distortion-induced grating pitch variation on AR waveguide combiner image resolution** [[paper](https://doi.org/10.1117/12.3078791)]
- [2026] **Fabrication of Adhesive Polymer Films via Nanoimprint Lithography and Surface‐Initiated <scp>ATRP</scp> : Synergistic Effect of Vertically Aligned Pillars and Electrostatic Interactions** *Journal of Polymer Science* [[paper](https://doi.org/10.1002/pola.70113)]
- [2026] **Hyperspectral imaging of Si submicron-hole arrays fabricated by electron beam lithography and ultraviolet laser writing lithography** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae4d55)]
- [2026] **Micropatterned surfaces as biointerface to reduce platelet adhesion in cardiovascular devices** *Colloids and Interface Science Communications* [[paper](https://doi.org/10.1016/j.colcom.2026.100881)]
- [2026] **Unlocking high-throughput low-cost fabrication of AR waveguides via Cypris X600 nanoimprint platform** [[paper](https://doi.org/10.1117/12.3078460)]
- [2026] **A simplified guided-mode-resonant wavelength filter with ultra-low aspect ratio for polarization-insensitive performance at 45-degree incidence** [[paper](https://doi.org/10.1117/12.3078309)]
- [2026] **Polymer-Based Optical Gratings: Materials, Fabrication Technologies, Performance Analysis, and Emerging Applications – A Review** *INTERANTIONAL JOURNAL OF SCIENTIFIC RESEARCH IN ENGINEERING AND MANAGEMENT* [[paper](https://doi.org/10.55041/ijsrem57674)]
- [2026] **Micro/Nano Fabrication Processes: Utilizing Borrowed and Dedicated Fabrication Processes for 6G and Future Network Devices** *River Publishers eBooks* [[paper](https://doi.org/10.1201/9788743809197-3)]
- [2026] **Engineering n~2.0 nanomaterials for scalable reliable extended-reality applications** [[paper](https://doi.org/10.1117/12.3081245)]
- [2026] **Reconfigurable, Temperature Resilient Phase‐Change Metasurfaces Fabricated via High Throughput Nanoimprinting Lithography** *Advanced Science* [[paper](https://arxiv.org/abs/2509.17184)]
- [2026] **Nanoimprint Lithography Enabling High-Performance Organic Optoelectronics: Advances and Perspectives** *Nano-Micro Letters* [[paper](https://doi.org/10.1007/s40820-026-02093-z)]
- [2026] **A review of nanoimprint lithography for improving the optical performance of solar cells** *Microelectronic Engineering* [[paper](https://doi.org/10.1016/j.mee.2026.112455)]
- [2026] **Designing Resists for Nanoimprint Lithography Enabling Functional Patterning <sup>†</sup>** *Chinese Journal of Chemistry* [[paper](https://doi.org/10.1002/cjoc.70427)]
- [2026] **Radiative Cooling with Transparent Microstructured Hybrid Organic–Inorganic Polymer Film Fabricated by Nanoimprint Lithography** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.5c19843)]
- [2026] **Field-Programmable Mobile Magneto-Photonic Metaparticles for Active Light Manipulation and Steering** [[paper](https://arxiv.org/abs/2603.00310)]
- [2026] **Nanoimprinted topological laser in the visible** *中国科学通报：英文版* [[paper](https://arxiv.org/abs/2509.20879)]
- [2026] **Mastering the master: surface relief grating masters for AR, VR, and MR applications** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/ae490b)]
- [2026] **Starch bioplasmonic architectures by soft nanoimprint lithography** *Applied Nanoscience* [[paper](https://doi.org/10.1007/s13204-025-03143-5)]
- [2026] **Fabrication and performance study of subwavelength metallic grating via nanoimprint lithography** *Optics & Laser Technology* [[paper](https://doi.org/10.1016/j.optlastec.2026.114873)]
- [2026] **Overcoming Debye Length Limitations in Electrolyte‐Gated Transistor Biosensors Using Nanoscale‐Grooved Oxide Semiconductors Fabricated by Thermal Nanoimprint Lithography** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.202527955)]
- [2026] **1X nm half-pitch pattern transfer using a spin-on glass and amorphous carbon hard mask for nanoimprint lithography** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae38ec)]
- [2026] **Research progress and new applications of nanoimprint lithography** *Gongneng cailiao yu qijian xuebao* [[paper](https://doi.org/10.3724/jfmd.2509063)]
- [2026] **UV and EB nanoimprint lithography — the 3Dresyns NMF photoresist family** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21973720)]
- [2026] **Exploring Nanoimprint Lithography for Large-Scale Fabrication of Precision-Engineered Nonlocal Metasurfaces** *Conference on Lasers and Electro-Optics* [[paper](https://doi.org/10.1364/cleo_at.2026.jw1.150)]
- [2026] **Direct Release of Sombrero-Shaped Magnetite Nanoparticles via Nanoimprint Lithography** [[paper](https://doi.org/10.1201/9781003743019-14)]
- [2026] **Nanoimprint-Lithography Patterned Epitaxial Fe Nanowire Arrays with Misaligned Magnetocrystalline and Shape Anisotropies** [[paper](https://doi.org/10.1201/9781003743019-12)]
- [2026] **Wafer-scale fabrication of silicon passive components using UV-nanoimprint lithography** *SPIE Silicon Photonics* [[paper](https://doi.org/10.1117/12.3080361)]
- [2026] **Competing Anisotropies and Temperature Dependence of Exchange Bias in Co|IrMn Metallic Wire Arrays Fabricated by Nanoimprint Lithography** [[paper](https://doi.org/10.1201/9781003743019-26)]
- [2026] **Large-Area Patterning of Sub-100 nm Epitaxial L10 FePt Dots Array via Nanoimprint Lithography** [[paper](https://doi.org/10.1201/9781003743019-9)]
- [2026] **Precision top-down nanoengineering of vortex-state Fe-based nanodiscs via UV nanoimprint lithography** *Journal of Materials Chemistry C* [[paper](https://doi.org/10.1039/d6tc03092k)]
- [2026] **All‐Inorganic TiO 2 Nanoparticle‐Based Metalenses Manufactured by Direct Nanoimprint Lithography for High Energy Applications: Femtosecond Laser‐Induced Damage Threshold Testing (Advanced Optical Materials 2/2026)** *Advanced Optical Materials* [[paper](https://doi.org/10.1002/adom.70722)]
- [2026] **Fabrication of micro/nanostructures by roll-to-plate nanoimprint lithography for surface-enhanced Raman scattering** [[paper](https://doi.org/10.29026/eoe.2026.260005)]

##### 2025

- [2025] **Rapid Nanocellulose Wet Nanoimprint Lithography for Tunable Structural Color** *ACS Nano* [[paper](https://doi.org/10.1021/acsnano.5c15904)]
- [2025] **Diamond-Enhanced Nanoimprint Lithography for Fabrication of Micro/Nano-Optical Elements** *ACS Photonics* [[paper](https://doi.org/10.1021/acsphotonics.5c02422)]
- [2025] **Highly Stretchable and Free-Standing AgNWs/PDMS Three-Dimensional Structure Transparent Conductive Films for Nanoimprint Lithography** *Coatings* [[paper](https://doi.org/10.3390/coatings16010021)]
- [2025] **Scalable Metalens Fabrication via Nanoimprint Lithography** *Proceedings of the International Display Workshops* [[paper](https://doi.org/10.36463/idw.2025.0429)]
- [2025] **Scalable and precise diffractive optics via grayscale lithography and soft nanoimprinting** *Optifab* [[paper](https://doi.org/10.1117/12.3070201)]
- [2025] **Nanoimprint lithography for scalable manufacturing of optical metasurfaces** *Optics and Photonics Research* [[paper](https://doi.org/10.55092/opr20250001)]
- [2025] **Confinement-induced flow resistance in polystyrene thin films: A semi-empirical framework for nanoimprint lithography** *Polymer Testing* [[paper](https://doi.org/10.1016/j.polymertesting.2025.109039)]
- [2025] **Nanoimprint—Mo(o)re than Lithography** *Encyclopedia* [[paper](https://doi.org/10.3390/encyclopedia5040197)]
- [2025] **High‐Throughput Fabrication of Zero‐Mode Waveguide Nanoaperture Arrays with Sol‐Gel Nanoimprint Lithography for Enhanced Single Molecule Fluorescence Detection** *Small* [[paper](https://doi.org/10.1002/smll.202510587)]
- [2025] **Controlled Arrangement of Liquid Crystal Molecules on SiO 2 Film Nanopatterns Using UV Nanoimprint Lithography** *Surface and Interface Analysis* [[paper](https://doi.org/10.1002/sia.70028)]
- [2025] **Generation of Computer-Generated Holograms as Anti-Counterfeiting Tags via Hybrid Fabrication Using Additive Manufacturing and Nanoimprint Lithography** *Photonics* [[paper](https://doi.org/10.3390/photonics12111109)]
- [2025] **Combining Inkjet Printing and Nanoimprint Lithography for Nanopatterning with Uniform Residual Layer Thickness** [[paper](https://doi.org/10.1109/cas66707.2025.11222351)]
- [2025] **Fabrication of tunable Large-Area Moth-Eye nanostructures for antireflection and hydrophobicity via anodic aluminum oxide templates and nanoimprint lithography** *Discover Nano* [[paper](https://doi.org/10.1186/s11671-025-04373-w)]
- [2025] **Overlay detection for multiple nanoimprint lithography in optical microscopic fields of view using Mie resonator arrays** *Optics Continuum* [[paper](https://doi.org/10.1364/optcon.573373)]
- [2025] **All‐Inorganic TiO <sub>2</sub> Nanoparticle‐Based Metalenses Manufactured by Direct Nanoimprint Lithography for High Energy Applications: Femtosecond Laser‐Induced Damage Threshold Testing** *Advanced Optical Materials* [[paper](https://doi.org/10.1002/adom.202501769)]
- [2025] **Research on Critical Technologies of Nanoimprint Lithography Process in Semiconductor Manufacturing** *Applied and Computational Engineering* [[paper](https://doi.org/10.54254/2755-2721/2025.gl26701)]
- [2025] **Evaluation of 19 nm-Half-Pitch Patterning by Nanoimprint Lithography Through Electrical Test of W-Damascene Interconnects Using Atomic-Scale Dry -Etching and Deposition Process** [[paper](https://doi.org/10.7567/ssdm.2025.j-1-02)]
- [2025] **Two-photon polymerization lithography as a mastering tool for nanoimprint lithography** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3065994)]
- [2025] **Nanoimprint lithography for replicating focused ion beam structures: evaluation of structural fidelity** *SPIE Applied Optical Metrology* [[paper](https://doi.org/10.1117/12.3064364)]
- [2025] **Design and Fabrication of Grating Coupler with UV Nanoimprint Lithography for NIR Light-Propagating UCNPs Neural Probe for Deep Brain Stimulation** *International Conference on Solid State Devices and Materials (SSDM)* [[paper](https://doi.org/10.7567/ssdm.2025.ps-07-08)]
- [2025] **A step and repeat and roll-to-plate nanoimprint process for the fabrication of nanostructured substrates** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3061906)]
- [2025] **UV-based lithography and nano-imprint lithography for the fabrication of functionalized micro-nano sol-gel structures** *UV and Higher Energy Photonics: From Materials to Applications* [[paper](https://doi.org/10.1117/12.3066619)]
- [2025] **Demonstration of a freely positionable fibre-optic coupled probe for SERS-based sensing of an explosive analyte over a Ag nanopyramid substrate fabricated by nanoimprint lithography** *Bulletin of Materials Science* [[paper](https://doi.org/10.1007/s12034-025-03464-9)]
- [2025] **Nanoimprint Lithography-Based Bioelectronics** [[paper](https://doi.org/10.24834/isbn.9789178776641)]
- [2025] **BOARD #149: Nanoimprint lithography – a nanotechnology demonstration lab for STEM undergraduate instruction** *ASEE Annual Conference & Exposition* [[paper](https://doi.org/10.18260/1-2--55968)]
- [2025] **Scalable production of polymer-based high aspect ratio nanopillars using nanoimprint lithography for applications in photonics** *Metamaterials, Metadevices, and Metasystems* [[paper](https://doi.org/10.1117/12.3065909)]
- [2025] **Omnidirectional Light Harvesting Enhancement of Cu 2 ZnSnSe 4 Solar Cells Decorated With Periodic ZnO Subwavelength Structures by Nanoimprint Lithography** *Progress in Photovoltaics Research and Applications* [[paper](https://doi.org/10.1002/pip.3933)]
- [2025] **Enhanced nanoimprint lithography productivity using solvent-based resists** [[paper](https://doi.org/10.1117/12.3068124)]
- [2025] **Photo-Induced Tunable Nanoimprint Lithography Stamps: Proof of Concept** *International Conference on Optical MEMS and Nanophotonics* [[paper](https://doi.org/10.1109/omn65869.2025.11125934)]
- [2025] **Deep-CNN-Based Layout-to-SEM Image Reconstruction with Conformal Uncertainty Calibration for Nanoimprint Lithography in Semiconductor Manufacturing** *Electronics* [[paper](https://doi.org/10.3390/electronics14152973)]
- [2025] **Deep CNN-Based Layout-to-SEM Image Reconstruction with Conformal Uncertainty Calibration for Nanoimprint Lithography in Semiconductor Manufacturing** *Preprints.org* [[paper](https://doi.org/10.20944/preprints202506.2194.v1)]
- [2025] **TiO2-SiO2 Radical-Based Gas-Permeable Mold for High-Precision UV Nanoimprint Lithography** *Journal of Photopolymer Science and Technology* [[paper](https://doi.org/10.2494/photopolymer.38.303)]
- [2025] **Utilization of nanocellulose and nanoimprint lithography for the synthesis of novel nanocomposite polymeric materials with advanced properties** [[paper](https://doi.org/10.12681/eadd/59372)]
- [2025] **Lifetime prediction of nanoimprint molds** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/add742)]
- [2025] **Novel ultraflexible transparent self-heating composite films for nanoimprint lithography** *Materials & Design* [[paper](https://doi.org/10.1016/j.matdes.2025.114123)]
- [2025] **Advancements in fabricating polymer-based microring resonators by nanoimprint lithography** *Optics Continuum* [[paper](https://doi.org/10.1364/optcon.565010)]
- [2025] **Infrared Bound States in the Continuum Based on Nanoimprint Lithography with High Quality Factor** *Springer proceedings in physics* [[paper](https://doi.org/10.1007/978-981-96-4886-3_13)]
- [2025] **Translation of COVID-19 Serology Test on Foil-Based Lateral Flow Chips: A Journey from Injection Molding to Scalable Roll-to-Roll Nanoimprint Lithography** *Biosensors* [[paper](https://doi.org/10.3390/bios15040229)]
- [2025] **Photolithography and nanoimprint lithography-based SiNx membrane filters applied to the isolation of bovine milk exosomes via electrophoretic oscillation** *SPIE Novel Patterning Technologies* [[paper](https://doi.org/10.1117/12.3050749)]
- [2025] **Review of Industrialization Development of Nanoimprint Lithography Technology** *Chips* [[paper](https://doi.org/10.3390/chips4010010)]
- [2025] **Broadband high-performance terahertz polarizers by nanoimprint lithography for advanced applications** *Optics Express* [[paper](https://doi.org/10.1364/oe.558242)]
- [2025] **High-uniformity, low-cost, ultra-dense arrays of Au-capped plastic nanopillars fabricated via nanoimprint lithography as reliable SERS substrates** *Spectrochimica Acta Part A Molecular and Biomolecular Spectroscopy* [[paper](https://doi.org/10.1016/j.saa.2025.125989)]
- [2025] **Scalable manufacturing of polarization-insensitive metalenses with high-uniform focal arrays in the visible** [[paper](https://arxiv.org/abs/2503.09176)]
- [2025] **Nanoimprint lithography for scalable fabrication of nanoplasmonic devices** [[paper](https://doi.org/10.1117/12.3059301)]
- [2025] **Nanoimprint lithography: indispensable for AR glasses** *SPIE AR, VR, MR Invited Talks* [[paper](https://doi.org/10.1117/12.3063127)]
- [2025] **Highly Sensitive and Polarization Selective Au Serrate Nanogratings Fabricated by Nanoimprint Lithography** *IEEE Electron Devices Technology & Manufacturing Conference (EDTM)* [[paper](https://doi.org/10.1109/edtm61175.2025.11040194)]
- [2025] **Scaling the nanoimprint lithography process of inorganic-based materials for photonic metasurfaces** *Oxide-based Materials and Devices* [[paper](https://doi.org/10.1117/12.3052645)]
- [2025] **Tape‐Assisted Residual Layer‐Free One‐Step Nanoimprinting of High‐Index Hybrid Polymer for Optical Loss‐Suppressed Metasurfaces (Adv. Sci. 10/2025)** *Advanced Science* [[paper](https://doi.org/10.1002/advs.202570061)]
- [2025] **Pressure‐Controlled Nanoimprint Lithography Achieves over 20% Efficiency in Organic Solar Cells** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.202424327)]
- [2025] **The fabrication of nano-scale fin LEDs using nanoimprinting lithography** [[paper](https://doi.org/10.1117/12.3051226)]
- [2025] **Automated Nanomanipulation for Repairing Defects on Nanoimprint Lithography Masters** *IEEE Transactions on Automation Science and Engineering* [[paper](https://doi.org/10.1109/tase.2025.3564616)]
- [2025] **Nanoimprint lithography-assisted block copolymer self-assembly for hyperfine fabrication of magnetic patterns based on L10-FePt nanoparticles** *Science China Chemistry* [[paper](https://doi.org/10.1007/s11426-024-2333-x)]
- [2025] **Tolerable patterning in nanoimprint lithography by one-pass breakthrough etching of residual layer and spin-on-glass** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/adacf4)]
- [2025] **Hybrid Bonding With Polymeric Interlayer Dielectric Layers Patterned by Nanoimprint Lithography** *IEEE Access* [[paper](https://doi.org/10.1109/access.2025.3591107)]
- [2025] **Additive full-wafer fabrication of all-inorganic metalenses, waveguides, and diffractive optics for visible and IR applications via direct nanoimprint lithography** [[paper](https://doi.org/10.1117/12.3042476)]
- [2025] **Tape‐Assisted Residual Layer‐Free One‐Step Nanoimprinting of High‐Index Hybrid Polymer for Optical Loss‐Suppressed Metasurfaces** *Advanced Science* [[paper](https://doi.org/10.1002/advs.202409371)]
- [2025] **Is nanoimprint lithography applicable for creating 2.5D optics elements?** *CyberLeninK (CyberLeninka)* [[paper](https://cyberleninka.ru/article/n/is-nanoimprint-lithography-applicable-for-creating-2-5d-optics-elements)]
- [2025] **Inorganic Resins for the Fabrication of Optical Metasurfaces by Soft NanoImprint Lithography** *Optical Design and Fabrication Congress* [[paper](https://doi.org/10.1364/flatoptics.2025.fth2a.4)]
- [2025] **TP39 - Nanoimprint lithography for multiple cavity height Fabry-Perrot filter array from two-level master** [[paper](https://doi.org/10.5162/eurosensors2025/tp39)]

##### 2024

- [2024] **Optical metasurface fabricated using 3D nanoimprint lithography** *Journal of Vacuum Science & Technology B Nanotechnology and Microelectronics Materials Processing Measurement and Phenomena* [[paper](https://doi.org/10.1116/6.0004039)]
- [2024] **Polymer Films’ Residual Stress Attenuation from the Supramolecular Complexation with Ultra‐Small Nanoparticles for High Resolution Nanoimprint Lithography** *Angewandte Chemie International Edition* [[paper](https://doi.org/10.1002/anie.202416759)]
- [2024] **Nanoimprint Lithography for Solar Cell Applications** *Journal of Nanoelectronics and Optoelectronics* [[paper](https://doi.org/10.1166/jno.2024.3684)]
- [2024] **Nanoimprint lithography performance and applications** [[paper](https://doi.org/10.1117/12.3034540)]
- [2024] **An Improved Algorithm to Extract Moiré Fringe Phase for Wafer-Mask Alignment in Nanoimprint Lithography** *Micromachines* [[paper](https://doi.org/10.3390/mi15121408)]
- [2024] **Low volume shrinkage, alkaline degradable UV nanoimprint lithography resists based on acrylic anhydride** *Nanoscale* [[paper](https://doi.org/10.1039/d4nr03291h)]
- [2024] **Top-down fabrication of Si nanotube arrays using nanoimprint lithography and spacer patterning for electronic and optoelectronic applications** *Materials Today Nano* [[paper](https://doi.org/10.1016/j.mtnano.2024.100547)]
- [2024] **Pattern distortion in nanoimprint lithography using UV-curable polymer stamps** *Micro and Nano Engineering* [[paper](https://doi.org/10.1016/j.mne.2024.100293)]
- [2024] **Polarization-insensitive bifocal metalenses by combining nanoimprint lithography and atomic layer deposition in the visible spectrum** *Applied Physics Letters* [[paper](https://doi.org/10.1063/5.0231919)]
- [2024] **Inverse-designed polarization-insensitive metasurface holography fabricated by nanoimprint lithography** *Optics Letters* [[paper](https://doi.org/10.1364/ol.540140)]
- [2024] **Fabrication and characterization of zinc oxide nanorods-modified electrodes using nanoimprint lithography for electrochemical sensing of heavy metal ions** *Thin Solid Films* [[paper](https://doi.org/10.1016/j.tsf.2024.140550)]
- [2024] **High potential of nanoimprint lithography for LiDAR application** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3028758)]
- [2024] **Comparative Analysis of Positive Photoresist and Negative Photoresist in Nanoimprint Lithography Technology** *Materials Research and Development* [[paper](https://dx.doi.org/10.57237/j.mater.2024.04.002)]
- [2024] **Distortion pre-compensation in soft nanoimprint process for mix-and-match process with traditional UV lithography** *HAL* [[paper](https://hal.science/hal-04711025v1)]
- [2024] **Nondestructive Demolding of Structure-Designable High-Aspect-Ratio Nanoimprint Template** *Langmuir* [[paper](https://doi.org/10.1021/acs.langmuir.4c02293)]
- [2024] **Low-dispersive silicon nitride waveguide resonators by nanoimprint lithography** *APL Photonics* [[paper](https://doi.org/10.1063/5.0204857)]
- [2024] **UV-assisted nanoimprint lithography: the impact of loading effect in silicon on nanoscale pattern of metalens** *Plasmonics: Design, Materials, Fabrication, Characterization, and Applications* [[paper](https://dx.doi.org/10.1117/12.3029471)]
- [2024] **UV-Curing TiO2-SiO2 Gas-Permeable Mold Material for Nanofabrication by Nanoimprint Lithography-Injection Molding Hybrid Technology** *IEEE International Conference on Photonics* [[paper](https://doi.org/10.1109/icp60542.2024.10876923)]
- [2024] **Fabrication of Rose Petal Surface Using Release-Coated UV-Curable Resin via Ultraviolet Nanoimprint Lithography** *International Journal of Automation Technology* [[paper](https://doi.org/10.20965/ijat.2024.p0521)]
- [2024] **Nanoimprint Lithography for Next-Generation Carbon Nanotube-Based Devices** *Nanomaterials* [[paper](https://doi.org/10.3390/nano14121011)]
- [2024] **Reshapable bio-based thiol-ene vitrimers for nanoimprint lithography: Advanced covalent adaptability for tunable surface properties** *Reactive and Functional Polymers* [[paper](https://doi.org/10.1016/j.reactfunctpolym.2024.105972)]
- [2024] **Development of a broadband photodetector utilizing ZnO nanorods with grating structure fabricated via nanoimprint lithography** *Sensors and Actuators A Physical* [[paper](https://doi.org/10.1016/j.sna.2024.115530)]
- [2024] **Feature-size Control by Pattern Transfer Etching in Nanoimprint Lithography for Half-pitch 24 nm Damascene Interconnect** *Journal of Photopolymer Science and Technology* [[paper](https://doi.org/10.2494/photopolymer.37.449)]
- [2024] **Nanoimprint Lithography for Collagen Micropatterning at Low-Temperature 5℃ with TiO&lt;sub&gt;2&lt;/sub&gt;-SiO&lt;sub&gt;2&lt;/sub&gt; Gas-Permeable Porous Mold** *Journal of Photopolymer Science and Technology* [[paper](https://doi.org/10.2494/photopolymer.37.457)]
- [2024] **Scalable Nanoimprint Manufacturing of Functional Multilayer Metasurface Devices** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.202404852)]
- [2024] **Toward Defect‐Free Nanoimprinting** *Small* [[paper](https://doi.org/10.1002/smll.202312254)]
- [2024] **Nanoimprint Lithography Technique for the Planarized SU-8 Nanogratings Formation on Microstructured Surfaces** *International Siberian workshops and tutorials on electron devices and materials* [[paper](https://dx.doi.org/10.1109/edm61683.2024.10614986)]
- [2024] **Additive manufacturing of high performance metalenses, waveguides and metamaterials via direct nanoimprint lithography** *3D Printed Optics and Additive Photonic Manufacturing* [[paper](https://dx.doi.org/10.1117/12.3022468)]
- [2024] **Fabrication of Large-Area Nanostructures Using Cross-Nanoimprint Strategy** *Nanomaterials* [[paper](https://doi.org/10.3390/nano14120998)]
- [2024] **Printable Light-Emitting Metasurfaces with Enhanced Directional Photoluminescence** *Nano Letters* [[paper](https://doi.org/10.1021/acs.nanolett.4c00871)]
- [2024] **Model-based OPC Extension in OpenILT** [[paper](https://doi.org/10.1109/iseda62518.2024.10617951)]
- [2024] **Fabrication of PDMS soft stamps for nanoimprint lithography (NIL)** *Manufacturing Technology Today (MTT)* [[paper](https://doi.org/10.58368/mtt.23.5-6.2024.13-18)]
- [2024] **Flexible nanoimprint lithography enables high-throughput manufacturing of bioinspired microstructures on warped substrates for efficient III-nitride optoelectronic devices** *中国科学通报：英文版* [[paper](https://doi.org/10.1016/j.scib.2024.04.030)]
- [2024] **High-Q Silicon Nitride Waveguide Resonators by Nanoimprint Lithography** [[paper](https://doi.org/10.1109/siphotonics60897.2024.10543536)]
- [2024] **Nanoimprint lithography using novel optical materials for AR|MR devices** [[paper](https://doi.org/10.1117/12.3012982)]
- [2024] **Novel multi-layer nanoimprint lithography material system enabling nano-patterning of functional optical layers** [[paper](https://doi.org/10.1117/12.3010840)]
- [2024] **Preliminary qualification of 3D nanoimprint process for dual damascene wiring.** *SPIE Novel Patterning Technologies* [[paper](https://doi.org/10.1117/12.3010093)]
- [2024] **UV Nanoimprint Lithography—Impact of Coating Techniques on Pattern Quality** *Nanomanufacturing* [[paper](https://doi.org/10.3390/nanomanufacturing4010005)]
- [2024] **Nanoimprint lithography for grayscale pattern replication of MEMS mirrors in a 200 mm wafer** *Journal of Manufacturing Processes* [[paper](https://doi.org/10.1016/j.jmapro.2024.02.039)]
- [2024] **Antibacterial hierarchical surface fabricated using nanoimprint lithography** *Journal of Applied Polymer Science* [[paper](https://doi.org/10.1002/app.55392)]
- [2024] **Reduction of non-fill defects in nanoimprint lithography** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ad37c2)]
- [2024] **Nanoimprint lithography compatible high refractive index optical materials for photonic applications** [[paper](https://dx.doi.org/10.1117/12.3001765)]
- [2024] **Full-wafer fabrication of all-inorganic metalenses, waveguides and diffractive optics via nanoimprint lithography** [[paper](https://doi.org/10.1117/12.3000364)]
- [2024] **Manufacturing of phase gratings using nanoimprint lithography** *Advanced Fabrication Technologies for Micro/Nano Optics and Photonics* [[paper](https://doi.org/10.1117/12.3001400)]
- [2024] **Application Progress of Soft Film Nanoimprint Lithography Technology** *Science and Engineering* [[paper](https://dx.doi.org/10.57237/j.se.2024.02.001)]
- [2024] **Open/short-TEG evaluation of 24nm-half-pitch-W damascene interconnects based on nanoimprint lithography** [[paper](https://doi.org/10.1117/12.3008538)]
- [2024] **Combining thermal scanning probe lithography and dry etching for grayscale nanopattern amplification** *Microsystems & Nanoengineering* [[paper](https://doi.org/10.1038/s41378-024-00655-y)]
- [2024] **Balancing mask manufacturability and image quality with inverse lithography: a study on variable fracture sizes** [[paper](https://dx.doi.org/10.1117/12.3010071)]
- [2024] **UV-assisted nanoimprint lithography: the impact of the loading effect in silicon on nanoscale patterns of metalens** *Nanoscale Advances* [[paper](https://doi.org/10.1039/d4na00120f)]
- [2024] **High Q‐Factor Polymer Microring Resonators Realized by Versatile Damascene Soft Nanoimprinting Lithography** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.202312229)]
- [2024] **Nanoimprint Lithography** *Nanofabrication* [[paper](https://doi.org/10.1007/978-3-031-62546-6_6)]
- [2024] **Nanoimprint lithography guiding templates for advanced magnetic media fabrication** *Journal of Vacuum Science & Technology B Nanotechnology and Microelectronics Materials Processing Measurement and Phenomena* [[paper](https://doi.org/10.1116/6.0003210)]
- [2024] **Optical Fiber-Coupled Waveguide Grating Chip Sensor Fabricated by Ultraviolet Nanoimprint Lithography** *IEEE Transactions on Instrumentation and Measurement* [[paper](https://doi.org/10.1109/tim.2024.3485400)]
- [2024] **Revealing the Interaction of Anodized Nanoporous Characteristics and Their Surface Wettability and Lubricity: Toward Nanoimprinting Lithography Applications** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.4829270)]
- [2024] **Investigation of nanoimprint process for fabrication of nanoscale gel robots** *The Proceedings of JSME annual Conference on Robotics and Mechatronics (Robomec)* [[paper](https://doi.org/10.1299/jsmermd.2024.1a1-s04)]

##### 2023

- [2023] **Visible Metalenses with High Focusing Efficiency Fabricated Using Nanoimprint Lithography** *Advanced Optical Materials* [[paper](https://arxiv.org/abs/2312.13851)]
- [2023] **Deformation Mechanism of Aluminum, Copper, and Gold in Nanoimprint Lithography Using Molecular Dynamics Simulation** *Nanomaterials* [[paper](https://doi.org/10.3390/nano13243104)]
- [2023] **Chemically amplified molecular resins for shrinkage-controlled direct nanoimprint lithography of functional oxides: an application towards dark-light dual-mode antibacterial surfaces** *Materials Advances* [[paper](https://doi.org/10.1039/d3ma00666b)]
- [2023] **Combining optical and nanoimprint lithography: 2D photomask imaging to produce 3D nanostructures** [[paper](https://dx.doi.org/10.1117/12.2686219)]
- [2023] **Top-down fabrication of Ge nanowire arrays by nanoimprint lithography and hole gas accumulation in Ge/Si core–shell nanowires** *Applied Surface Science* [[paper](https://doi.org/10.1016/j.apsusc.2023.158656)]
- [2023] **3D resist master evaluation protocol for nanoimprint lithography** [[paper](https://doi.org/10.1117/12.2676111)]
- [2023] **Engineering inlet structures to enhance DNA capture into nanochannels in a polymer nanofluidic device produced via nanoimprint lithography** *Micro and Nano Engineering* [[paper](https://doi.org/10.1016/j.mne.2023.100230)]
- [2023] **The fabrication of high-performance diffraction gratings via vibration-assisted UV nanoimprinting lithography** *Colloids and Surfaces A Physicochemical and Engineering Aspects* [[paper](https://doi.org/10.1016/j.colsurfa.2023.132569)]
- [2023] **OpenILT: An Open Source Inverse Lithography Technique Framework (Invited Paper)** [[paper](https://doi.org/10.1109/asicon58565.2023.10396314)]
- [2023] **Bi-Layer nanoimprinting lithography for metal-assisted chemical etching with application on silicon mold replication** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/acf93c)]
- [2023] **TEL's patterning technologies for next generation lithography: using nanoimprint lithography** [[paper](https://dx.doi.org/10.1117/12.3012433)]

##### 2019

- [2019] **High Volume Semiconductor Manufacturing Using Nanoimprint Lithography** *2019 China Semiconductor Technology International Conference (CSTIC)* [[paper](https://doi.org/10.1109/cstic.2019.8755746)]

##### 2017

- [2017] **A review of nanoimprint lithography for high-volume semiconductor device manufacturing** *nano Online* [[paper](https://doi.org/10.1515/aot-2017-0020)]

##### 2016

- [2016] **Nanoimprint lithography and nanodefect management for semiconductor fabrication** *SPIE Newsroom* [[paper](https://doi.org/10.1117/2.1201603.006371)]

[⬆ Back to top](#paper-list)

#### General

##### 2026

- [2026] **LithoNet-OPC: A Lightweight Physics-Informed Neural Framework for Sub-Millisecond Lithography Hotspot Detection and Optical Proximity Correction** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.25051727)]
- [2026] **Curvilinear OPC via Diffeomorphic Deformation** *Asia and South Pacific Design Automation Conference (ASP-DAC)* [[paper](https://doi.org/10.1145/3840404.3848308)]
- [2026] **Plasmonic Lithography Optical Proximity Correction Method Based on Decomposed Machine Learning Fast Imaging Model** *Figshare* [[paper](https://doi.org/10.6084/m9.figshare.c.8764140)]
- [2026] **Efficient angle-aware differentiable Mask3D modeling for inverse lithography** *Optics Express* [[paper](https://doi.org/10.1364/oe.615526)]
- [2026] **36.5 W high-power 976 nm first-order DFB semiconductor diode** *Optics & Laser Technology* [[paper](https://doi.org/10.1016/j.optlastec.2026.116555)]
- [2026] **Plasmonic lithography optical proximity correction method based on a decomposed machine-learning fast imaging model** *Optics Express* [[paper](https://doi.org/10.1364/oe.611390)]
- [2026] **Inverse lithography via polar representation for curvilinear mask synthesis** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.3.031609)]
- [2026] **InGaAsP-on-Insulator Photonic Platforms: Process Development, Nonlinear Losses, and Frequency Comb Modeling** *uO Research (University of Ottawa)* [[paper](https://hdl.handle.net/10393/52161)]
- [2026] **AI-Enabled Computational Lithography for Automated EDA: A Survey** *International Conference on Electronic Information Engineering and Computer Science (EIECS)* [[paper](https://doi.org/10.1109/eiecs72464.2026.11805359)]
- [2026] **VPEvolve: A Self-Evolving Virtual Process Engineer for Computational Lithography** *arXiv (Cornell University)* [[paper](https://arxiv.org/abs/2609.32473)]
- [2026] **Physics-informed generative AI for semiconductor manufacturing: Enforcing hard physical constraints in generative models by construction** [[paper](https://arxiv.org/abs/2606.11247)]
- [2026] **Computational i-line proximity lithography approaching sub-micrometer resolution** *Figshare* [[paper](https://doi.org/10.6084/m9.figshare.c.8111975)]
- [2026] **IGNITE: sparking optimal OPC strategies through ML-guided site selection** [[paper](https://doi.org/10.1117/12.3090532)]
- [2026] **MorphOPC: Advancing Mask Optimization with Multi-scale Hierarchical Morphological Learning** [[paper](https://arxiv.org/abs/2605.12528)]
- [2026] **Adaptive reinforcement learning for lithography optimization: a scalable AI-driven solution for next-generation semiconductor manufacturing** *Scientific Reports* [[paper](https://doi.org/10.1038/s41598-026-43555-z)]
- [2026] **Plasmonic lithography fast imaging model based on the decomposition machine learning method under arbitrary illumination system** *Optics Express* [[paper](https://doi.org/10.1364/oe.590193)]
- [2026] **Optimized mask design for inverse lithography via level-set normalized gradient descent** *Optics Communications* [[paper](https://doi.org/10.1016/j.optcom.2026.133038)]
- [2026] **SegSEM: Enabling and Enhancing SAM2 for SEM Contour Extraction** [[paper](https://arxiv.org/abs/2602.20471)]
- [2026] **Hi-ILT: A hybrid End-to-End framework of lightweight hierarchical VAE and physics-Guided ILT for inverse lithography technology** *Optics and Lasers in Engineering* [[paper](https://doi.org/10.1016/j.optlaseng.2026.109621)]
- [2026] **Digital Micromirror Device (DMD)-based Maskless Lithography: From Fundamental Principles to Emerging Frontiers** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.7022910)]
- [2026] **BEAM: Bidirectional MEEF-Driven Mask Optimization for Curvilinear Photonic Design** [[paper](https://doi.org/10.1109/asp-dac66049.2026.11420526)]
- [2026] **Efficient fullwave-guided optical proximity correction** *AIP Advances* [[paper](https://doi.org/10.1063/5.0323336)]
- [2026] **Differentiable Optical Proximity Correction for Metasurfaces Using a Pitch-Conditioned Neural Operator Surrogate** *2026 International Symposium of Electronics Design Automation (ISEDA)* [[paper](https://doi.org/10.1109/ISEDA70083.2026.11751435)]
- [2026] **PrecisaRL: Precision-Aware Mixed-Precision Optimization for Inverse Lithography** *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems* [[paper](https://doi.org/10.1109/tcad.2026.3761075)]
- [2026] **Neural-Enhanced Mask-Wafer Co-Optimization of Curvilinear ILT for Circular E-beam Mask Writers** *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems* [[paper](https://doi.org/10.1109/tcad.2026.3719169)]

##### 2025

- [2025] **Fast and high-fidelity curvilinear optical proximity correction using boundary iterative optimization** *Applied Optics* [[paper](https://doi.org/10.1364/ao.578546)]
- [2025] **INN-ILT: Inverse Lithography Technique via Invertible Neural Network** *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems* [[paper](https://doi.org/10.1109/tcad.2025.3650094)]
- [2025] **High-fidelity curvilinear SRAF method adopting distance-versus-angle-signature** [[paper](https://doi.org/10.1117/12.3092729)]
- [2025] **MaskOpt: A Large-Scale Mask Optimization Dataset to Advance AI in Integrated Circuit Manufacturing** *arXiv (Cornell University)* [[paper](https://arxiv.org/abs/2512.20655)]
- [2025] **An Optimal Alignment-Driven Iterative Closed-Loop Convergence Framework for High-Performance Ultra-Large Scale Layout Pattern Clustering** [[paper](https://arxiv.org/abs/2512.13133)]
- [2025] **SwinTransILT: a physics-aware Swin Vision transformer for inverse lithographic mask optimization** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.4.044203)]
- [2025] **Implicit Wafer Plane Inspection of Masks Using a Lithography Aware End-to-End Neural Network** *IEEE Photonics Technology Letters* [[paper](https://doi.org/10.1109/lpt.2025.3636474)]
- [2025] **Physics-Constrained Adaptive Neural Networks Enable Real-Time Semiconductor Manufacturing Optimization with Minimal Training Data** [[paper](https://arxiv.org/abs/2511.12788)]
- [2025] **Proximity lithography simulation: from shadow printing to holographic lithography** [[paper](https://doi.org/10.1117/12.3087237)]
- [2025] **When Semi-Supervised LVM Meets Frequency-Based Critical Layout Pattern Selection** [[paper](https://doi.org/10.1109/iccad66269.2025.11240729)]
- [2025] **Coherence-length-constrained OPC for efficient mask segmentation in advanced lithography** *Optics Express* [[paper](https://doi.org/10.1364/oe.570968)]
- [2025] **Advancements and challenges in inverse lithography technology: a review of artificial intelligence-based approaches** *Light Science & Applications* [[paper](https://doi.org/10.1038/s41377-025-01923-w)]
- [2025] **BBDM-ILT: Brownian bridge diffusion model for inverse lithography technology** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.2.023202)]
- [2025] **Mask3D-compatible full-vectorial Hopkins imaging for lithographic modeling** *Optica* [[paper](https://doi.org/10.1364/optica.565511)]
- [2025] **PGR-DRC: Pre-Global Routing DRC Violation Prediction Using Unsupervised Learning** [[paper](https://arxiv.org/abs/2507.13355)]
- [2025] **High-fidelity curvilinear mask optical proximity correction using tangent angle-arc length curve** *Optics Express* [[paper](https://doi.org/10.1364/oe.557176)]
- [2025] **A Novel Fullwave-Guided Optical Proximity Correction System Based on Distorted Born Iterative Method** [[paper](https://doi.org/10.23919/aces66556.2025.11052524)]
- [2025] **ForgetMeNot: Understanding and Modeling the Impact of Forever Chemicals Toward Sustainable Large-Scale Computing** [[paper](https://arxiv.org/abs/2505.11236)]
- [2025] **Modeling PFAS in Semiconductor Manufacturing to Quantify Trade-offs in Energy Efficiency and Environmental Impact of Computing Systems** [[paper](https://arxiv.org/abs/2505.06727)]
- [2025] **Enhancing performance of Ti-Zn-oxo clusters for advanced lithography: effect of vertical ionization potential on sensitivity** *Science China Chemistry* [[paper](https://doi.org/10.1007/s11426-025-2632-y)]
- [2025] **Accurate optical proximity correction using convolutional neural network with feature aggregation** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.2.023201)]
- [2025] **Characterization and removal of contaminants in lithography** *Science China Physics Mechanics and Astronomy* [[paper](https://doi.org/10.1007/s11433-024-2538-9)]
- [2025] **Fast optical proximity correction method adopting an iterative threshold algorithm of log-sum regularization compressive sensing** *Applied Optics* [[paper](https://doi.org/10.1364/ao.553592)]
- [2025] **Computational Lithography for Full Chip** *SPIE eBooks* [[paper](https://doi.org/10.1117/3.100284.ch17)]
- [2025] **Enhancing lithographic process latitude: a powerful approach using inverse lithography technology for depth of focus improvement** [[paper](https://doi.org/10.1117/12.3050623)]
- [2025] **On the feature accuracy of deep learning mask topography effect models** *Microelectronic Engineering* [[paper](https://doi.org/10.1016/j.mee.2025.112332)]
- [2025] **Intelligent Proximity Correction Enabled Large-Area Metasurfaces by KrF Photolithography** *IEEE Access* [[paper](https://doi.org/10.1109/access.2025.3631947)]
- [2025] **UNeXt-ILT: fast and global context-aware inverse lithography solution** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.013201)]
- [2025] **Federated Knowledge Distillation for Multi-Model Architectures Lithography Hotspot Detection** [[paper](https://arxiv.org/abs/2501.04066)]
- [2025] **ML for Computational Lithography: Practical Recipes** *Asia and South Pacific Design Automation Conference (ASP-DAC)* [[paper](https://doi.org/10.1145/3658617.3703145)]
- [2025] **LithoSim: A Large, Holistic Lithography Simulation Benchmark for AI-Driven Semiconductor Manufacturing** *neural information processing systems* [[paper](https://doi.org/10.52202/085713-5259)]
- [2025] **基于模型的光学邻近效应修正应用技术（特邀）** *Acta Optica Sinica* [[paper](https://doi.org/10.3788/aos241775)]

##### 2024

- [2024] **Research on optical proximity correction with embedded coordinate convolution module** [[paper](https://doi.org/10.1117/12.3052204)]
- [2024] **Fast curvilinear optical proximity correction adopting quasi-uniform B-spline curves** [[paper](https://doi.org/10.1117/12.3052949)]
- [2024] **Efficient curvilinear optical proximity correction using non-uniform B-spline curves** *Applied Optics* [[paper](https://doi.org/10.1364/ao.537002)]
- [2024] **RuleLearner: OPC Rule Extraction From Inverse Lithography Technique Engine** *IEEE Transactions on Computer-Aided Design of Integrated Circuits and Systems* [[paper](https://doi.org/10.1109/tcad.2024.3499909)]
- [2024] **A System Level Performance Evaluation for Superconducting Digital Systems** [[paper](https://arxiv.org/abs/2411.08645)]
- [2024] **Feature Vector Effectiveness Evaluation for Pattern Selection in Computational Lithography** *Photonics* [[paper](https://doi.org/10.3390/photonics11100990)]
- [2024] **Enabling Robust Inverse Lithography with Rigorous Multi-Objective Optimization** [[paper](https://doi.org/10.1145/3676536.3676763)]
- [2024] **Optimization of lithography performance at different Manhattan levels of ILT and electron beam shot size** [[paper](https://doi.org/10.1117/12.3034463)]
- [2024] **Heterometallic Ti-Zr oxo nanocluster photoresists for advanced lithography** *Science China Materials* [[paper](https://doi.org/10.1007/s40843-024-3013-9)]
- [2024] **Intelligent OPC Engineer Assistant for Semiconductor Manufacturing** [[paper](https://arxiv.org/abs/2408.12775)]
- [2024] **Enhancing lithography printability through deep generative models for layout re-targeting** [[paper](https://doi.org/10.1117/12.3008955)]
- [2024] **CAMO: Correlation-Aware Mask Optimization with Modulated Reinforcement Learning** [[paper](https://arxiv.org/abs/2404.00980)]
- [2024] **Tackling data inconsistency and runtime issues in inverse lithography technology (ILT) with comparative convergence study** [[paper](https://doi.org/10.1117/12.3007748)]
- [2024] **Machine Learning-Enhanced Model-Based Optical Proximity Correction by Using Convolutional Neural Network-Based Variable Threshold Method** *IEEE Access* [[paper](https://doi.org/10.1109/access.2024.3517875)]
- [2024] **A self-training end-to-end mask optimization framework based on semantic segmentation network** *Integration* [[paper](https://doi.org/10.1016/j.vlsi.2024.102150)]
- [2024] **SwinT-ILT: Swin Transformer embedding end-to-end mask optimization model** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.23.1.013201)]
- [2024] **逆向光刻工艺进展** *Laser & Optoelectronics Progress* [[paper](https://doi.org/10.3788/lop241676)]

##### 2023

- [2023] **An Improved 3D OPC Method for the Fabrication of High-Fidelity Micro Fresnel Lenses** *Micromachines* [[paper](https://doi.org/10.3390/mi14122220)]
- [2023] **Opportunities, challenges, and applications of native curvilinear data representation in post-tape-out flows** [[paper](https://dx.doi.org/10.1117/12.2687645)]
- [2023] **Inverse lithography physics-informed deep neural level set for mask optimization** *Applied Optics* [[paper](https://doi.org/10.1364/ao.503332)]
- [2023] **Optical proximity correction with the conditional Wasserstein GAN** *Advanced Lithography* [[paper](https://doi.org/10.1117/12.2657584)]

##### 2022

- [2022] **Advanced Optical Proximity Correction (OPC) Techniques in Computational Lithography: Addressing the Challenges of Pattern Fidelity and Edge Placement Error** *Global Journal of Medical Case Reports* [[paper](https://doi.org/10.31586/gjmcr.2022.1292)]

##### 2020

- [2020] **Lithography-defect-driven source-mask optimization solution for full-chip optical proximity correction.** *Applied Optics* [[paper](https://doi.org/10.1364/ao.408405)]

[⬆ Back to top](#paper-list)

### Semiconductor Manufacturing

#### EUV Lithography

##### 2026

- [2026] **Underlying Physical Traceability of Breakthroughs in Two‑Dimensional Semiconductor Devices: A Comparative Analysis Based on Topological Constraints of FQ Atomic‑Flow‑Field Self‑Assembly** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24627638)]
- [2026] **Critical Minerals and AI Infrastructure: Global Reserves, Production, Processing and Country Shares** *Harvard Dataverse* [[paper](https://doi.org/10.7910/dvn/bo00tp)]
- [2026] **Autonomous AI for Electronic Design Automation (AI-EDA): Reinforcement Learning Floorplanning, Graph Neural Routing, and Sub-2nm PPA Optimization** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23416022)]
- [2026] **Current status and challenges of bright field mask technology for high-NA lithography** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3118578)]
- [2026] **Design of Heterogeneous Dual-Core (ACE/CDC) Analog Compute-in-Memory Systems Under Short Supply Chains in the Post-Globalization Era** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21943616)]
- [2026] **Advances and Challenges of GAA Structure Towards the 3 nm Era** *Lecture notes in electrical engineering* [[paper](https://doi.org/10.1007/978-981-95-9442-9_5)]
- [2026] **p-Type 2D transistors from contact physics to complementary integration** *Nature Reviews Electrical Engineering* [[paper](https://doi.org/10.1038/s44287-026-00297-4)]
- [2026] **Recent Trends in Semiconductor Manufacturing: Focus on 2nm and 3nm Chip Design** *International Journal on Advanced Electrical and Computer Engineering* [[paper](https://doi.org/10.65521/ijaece.v15i1.3138)]
- [2026] **Advanced Modeling Line Edge Roughness and Line Width Roughness in Semiconductor Nanofabrication** *Ural Symposium on Biomedical Engineering, Radioelectronics and Information Technology (USBEREIT)* [[paper](https://doi.org/10.1109/usbereit70063.2026.11581127)]
- [2026] **Laser absorption spectroscopy: a breakthrough in plasma etch endpoint detection for EUV and ALE patterning process** [[paper](https://doi.org/10.1117/12.3086739)]
- [2026] **The Geopolitics of Semiconductor Supply Chains: Structural Constraints on India's Strategic Autonomy** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.18838557)]
- [2026] **Perspective Chapter: A Synergistic Strategy for Sub-10 nm IC Manufacturing – From Post-CMP Cleaning with Biomimetic PVA Smart Brushes to Post-EUV Encapsulation with Advanced Polyimide** *IntechOpen eBooks* [[paper](https://doi.org/10.5772/intechopen.1013084)]
- [2026] **Automatic stitching solution for multipatterning compliant routing metal layers beyond 2 nm** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.2.021002)]
- [2026] **Application of Photolithography and Etching Processes in Digital Integrated Circuit Manufacturing** *Science and Technology of Engineering Chemistry and Environmental Protection* [[paper](https://doi.org/10.61173/55d1r117)]
- [2026] **A Scale-Invariant Geometric Threshold for Photochemical Lithography: Deriving the Exact Stochastic Defect Limit via Spatial Propagation Dynamics** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.18817887)]
- [2026] **The future of semiconductor manufacturing: EUV lithography** *K-State Research Exchange (Kansas State University)* [[paper](https://hdl.handle.net/2097/47295)]

##### 2025

- [2025] **Process and materials compatibility considerations for introducing novel extreme ultraviolet resists in a fab: a guide for academia and entrepreneurs** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.4.040801)]
- [2025] **Key Roles and Performance Optimization of Photoresist Materials in Semiconductor Manufacturing** *Journal of Technology Innovation and Engineering* [[paper](https://doi.org/10.63887/jtie.2025.1.8.4)]
- [2025] **Current Status and Trends in EUV and NIL Lithography Process Development** *Science and Technology of Engineering Chemistry and Environmental Protection* [[paper](https://doi.org/10.61173/qqmb3j39)]
- [2025] **Energy-efficient EUV lithography using PFAS-free, light-curable underlayers for advanced nodes** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3072177)]
- [2025] **Patterning Fidelity Enhancement and Aberration Mitigation in EUV Lithography Through Source–Mask Optimization** *Micromachines* [[paper](https://doi.org/10.3390/mi16101166)]
- [2025] **Design method for wafer alignment marks with low alignment position deviation under process-induced asymmetry** *Applied Optics* [[paper](https://doi.org/10.1364/ao.575552)]
- [2025] **Physical Design Challenges and Solutions in Advanced Technology Nodes: A Comprehensive Analysis** *Journal of Computer Science and Technology Studies* [[paper](https://doi.org/10.32996/jcsts.2025.7.7.8)]
- [2025] **Efficient defect repair methodology for N2 EUV masks by using a femto-pulse laser repair system** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3069289)]
- [2025] **ZEAL – A Framework for Zero-Shot Enhanced Analysis and Learning for SEM Image Defect Correction in ICs** *Microscopy and Microanalysis* [[paper](https://doi.org/10.1093/mam/ozaf048.253)]
- [2025] **Testing and fault tolerance techniques for carbon nanotube-based FPGAs** *Integration* [[paper](https://doi.org/10.1016/j.vlsi.2025.102444)]
- [2025] **Rapid Probe Microscope (RPM) Technology Advances High-Speed AFM Systems for Next-Generation Semiconductor Metrology** [[paper](https://doi.org/10.1109/asmc64512.2025.11010280)]
- [2025] **True metrology with reduced resist shrinkage effect for process window optimization and EUV stochastic effects analysis** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3050618)]
- [2025] **Semiconductor technology roadmaps and lithography implications** [[paper](https://doi.org/10.1117/12.3052298)]
- [2025] **Moore’s law meets high-NA EUV: random via patterning for next-generation nodes** [[paper](https://doi.org/10.1117/12.3050453)]
- [2025] **Metal oxide resist formulation and process advancements towards high-NA EUV lithography** [[paper](https://doi.org/10.1117/12.3051549)]
- [2025] **Advanced Process for Designing System on Chips** *Springer eBooks* [[paper](https://doi.org/10.1007/978-3-031-85044-8_1)]
- [2025] **Optimizing Extreme Ultraviolet Lithography Process Metrics and Aberrations in the Cut Layer Through Source Mask Co-Optimization(SMO)** *China Semiconductor Technology International Conference (CSTIC)* [[paper](https://doi.org/10.1109/cstic64481.2025.11017836)]
- [2025] **A critical review on improving and moving beyond the 2 nm horizon: Future directions and impacts in next-generation integrated circuit technologies** *Materials Science in Semiconductor Processing* [[paper](https://doi.org/10.1016/j.mssp.2025.109376)]
- [2025] **NTD CARs purity developments toward single-print capability in EUV scanners** [[paper](https://doi.org/10.1117/12.3050934)]
- [2025] **Performance Comparison of 4T SRAM Cell Using Different Techniques at 32nm and 22nm Nodes for Portable Electronic Devices** *Lecture notes of the Institute for Computer Sciences, Social Informatics and Telecommunications Engineering* [[paper](https://doi.org/10.1007/978-3-031-77081-4_25)]
- [2025] **Innovative optical crosslinking process on PFAS-free underlayers for enhanced sustainability in EUV lithography** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3051231)]
- [2025] **EUV resist modeling (PROLITH) for defect printability and stochastic behavior evaluation of 1Xnm DRAM technology node production** *DTCO and Computational Patterning* [[paper](https://doi.org/10.1117/12.3051235)]
- [2025] **The Next Wave of Moore’s Law** *Synthesis lectures on engineering, science, and technology* [[paper](https://doi.org/10.1007/978-3-031-88435-1_1)]

##### 2024

- [2024] **Next step in Moore’s law: high NA EUV system overview and first imaging and overlay performance** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.011009)]
- [2024] **Semiconductor Industry Outlook and New Technology Frontiers** [[paper](https://doi.org/10.1109/iedm50854.2024.10873484)]
- [2024] **(Keynote) Atomic Layer Processing in Semiconductor Research and Development** *ECS Meeting Abstracts* [[paper](https://doi.org/10.1149/ma2024-02302213mtgabs)]
- [2024] **Equipment and manufacturability issues in chemical vapor deposition processes** *Elsevier eBooks* [[paper](https://doi.org/10.1016/b978-0-443-13523-1.00006-5)]
- [2024] **Improving etchability of challenging materials through the ion implantation process** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3034605)]
- [2024] **(Invited) Advanced Compute Scaling: A New Era of Exciting, Sustainability-Aware Innovations with Nanosheet-Based Devices, Increased Interdisciplinary Synergies, and (R)Evolution Towards Higher Versatility** *ECS Meeting Abstracts* [[paper](https://doi.org/10.1149/ma2024-01211290mtgabs)]
- [2024] **Sustainable semiconductor manufacturing with a focus on lithography** [[paper](https://dx.doi.org/10.1117/12.3013557)]
- [2024] **Towards improved semiconductor defect inspection for high-NA EUVL based on SEMI-SuperYOLO-NAS** [[paper](https://doi.org/10.1117/12.3010940)]
- [2024] **EUV reflectometry and scatterometry for thin layer and periodic structure characterization** [[paper](https://doi.org/10.1117/12.3010875)]
- [2024] **Exploring the potential of EB lithography in EUV photomask manufacturing** *SPIE Optical and EUV Nanolithography* [[paper](https://dx.doi.org/10.1117/12.3013224)]
- [2024] **Machine Learning Techniques for VLSI Circuit Design: A Review** *Lecture notes in networks and systems* [[paper](https://doi.org/10.1007/978-3-031-64847-2_17)]

##### 2023

- [2023] **Classification of IC Products by Manufacturing Processes** [[paper](https://doi.org/10.1007/978-981-99-2836-1_12)]
- [2023] **New EUV mask blank for N3 technology node and beyond** [[paper](https://doi.org/10.1117/12.2688179)]
- [2023] **A Novel Physical Unclonable Function Based on Hybrid Current Mirror** *Journal of Hardware and Systems Security* [[paper](https://doi.org/10.1007/s41635-023-00138-y)]

[⬆ Back to top](#paper-list)

#### DUV Lithography

##### 2026

- [2026] **An Assessment of the Environment for China’s Semiconductor Equipment Industry in Light of US Controls on Semiconductor Manufacturing Equipment and China’s Countermeasures** *Korean-Chinese Social Science Studies* [[paper](https://doi.org/10.36527/kcsss.24.4.7)]
- [2026] **Multiphase flow challenges in immersion lithography** *Physics of Fluids* [[paper](https://doi.org/10.1063/5.0345090)]
- [2026] **Polarization ray tracing simulation framework for nanoscale high-precision wafer inspection objective systems** [[paper](https://doi.org/10.1117/12.3116304)]
- [2026] **AI-based enhanced detection algorithm for optical inspection of critical defects on 2nm and 1.4nm technology nodes** [[paper](https://doi.org/10.1117/12.3090867)]
- [2026] **Characterization and mitigation of wafer bonding-induced distortions to enable the post-bonding lithography requirements of advanced nodes** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3088567)]

[⬆ Back to top](#paper-list)

#### Multi-Patterning

##### 2025

- [2025] **Development of UV-NIL resist for semiconductor device manufacturing** *Novel Patterning Technologies 2025* [[paper](https://doi.org/10.1117/12.3049916)]
- [2025] **LLM-based overlay issue classification and solution optimization in semiconductor manufacturing** *DTCO and Computational Patterning IV* [[paper](https://doi.org/10.1117/12.3050976)]
- [2025] **Patterning Techniques** *Optical Lithography for Advanced Semiconductor Patterning* [[paper](https://doi.org/10.1117/3.100284.ch2)]

##### 2024

- [2024] **The application of multiple patterning solutions based on process window analysis in lithography** [[paper](https://doi.org/10.1117/12.3052935)]
- [2024] **Non-PFAS biomass EUV resist for sustainable semiconductor manufacturing** *Advances in Patterning Materials and Processes XLI* [[paper](https://doi.org/10.1117/12.3010636)]

##### 2007

- [2007] **Qualification of immersion double patterning** *2007 International Symposium on Semiconductor Manufacturing* [[paper](https://doi.org/10.1109/issm.2007.4446834)]

##### 2006

- [2006] **Manufacturing Challenges in Double Patterning Lithography** *2006 IEEE International Symposium on Semiconductor Manufacturing* [[paper](https://doi.org/10.1109/issm.2006.4493084)]
- [2006] **Enabling Double Patterning at the 32nm Node** *2006 IEEE International Symposium on Semiconductor Manufacturing* [[paper](https://doi.org/10.1109/issm.2006.4493040)]

##### 1995

- [1995] **Implementation of CMP-based design rules and patterning practices** *Proceedings of SEMI Advanced Semiconductor Manufacturing Conference and Workshop* [[paper](https://doi.org/10.1109/asmc.1995.484326)]

##### 1990

- [1990] **Performance analysis of multi-process semiconductor manufacturing equipment** *IEEE/SEMI Conference on Advanced Semiconductor Manufacturing Workshop* [[paper](https://doi.org/10.1109/asmc.1990.111237)]

[⬆ Back to top](#paper-list)

#### Nanoimprint Lithography

##### 2026

- [2026] **Modeling overlay–induced fading in imaging simulation for robust process control** *SPIE Optical and EUV Nanolithography* [[paper](https://doi.org/10.1117/12.3090579)]

##### 2025

- [2025] **Guidelines and Logistics for Manufacturing RISC-V Vanilla Silicon Chips Using SkyWater 130nm OpenPDK** *IEEE Region 10 Conference (TENCON)* [[paper](https://doi.org/10.1109/tencon66050.2025.11375089)]

##### 2024

- [2024] **A study of aerial image NILS and exposure energy as improvement factors for LER** *International Workshop on Advanced Patterning Solutions (IWAPS)* [[paper](https://doi.org/10.1117/12.3052903)]

[⬆ Back to top](#paper-list)

#### China-Specific

##### 2026

- [2026] **Anàlisi del rendiment de la capa física en sistemes 6G sota limitacions de hardware no ideal** *RECERCAT (Consorci de Serveis Universitaris de Catalunya)* [[paper](https://hdl.handle.net/2117/481977)]
- [2026] **Sovereignty Technological from the Scarcity: Optimization of Mature Nodes (28nm) and Prediction of Collapse Systemic in Companies of the BMV by Theory Γ (GAMA) and Public Data Open** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.19557513)]
- [2026] **Research on Rapid Cooling Technology and Efficiency Improvement of High-Temperature Furnace Tubes in Semiconductor Manufacturing** *Instrumentation and Equipments* [[paper](https://doi.org/10.12677/iae.2026.143051)]

##### 2025

- [2025] **Multi-layer patent citation networks: mapping technological trajectories and assessing lock-in risks through main path analysis** *Technology Analysis and Strategic Management* [[paper](https://doi.org/10.1080/09537325.2025.2562897)]
- [2025] **Atmospheric neutron inducing single event effects on AI chips manufacturing with 8 nm FinFET** *Nuclear Engineering and Technology* [[paper](https://doi.org/10.1016/j.net.2025.103785)]

##### 2024

- [2024] **China's Semiconductor Problem** *Wiley eBooks* [[paper](https://doi.org/10.1002/9781119766193.ch8)]
- [2024] **Recent Advances in Semiconductor Materials and Devices** *physica status solidi (RRL) - Rapid Research Letters* [[paper](https://doi.org/10.1002/pssr.202400198)]

[⬆ Back to top](#paper-list)

#### General

##### 2026

- [2026] **Beyond Transistor Scaling: Is System-Level Scaling the Next Semiconductor Paradigm?** *Exploring Science Academic Conference Series* [[paper](https://doi.org/10.70267/ic-ccet.2026.25.129135)]
- [2026] **Chiplets in Perspective: A Comprehensive Review of Emerging Trends, Challenges, and Innovations in Modular Semiconductor Design** *ARID ZONE JOURNAL OF ENGINEERING TECHNOLOGY AND ENVIRONMENT* [[paper](https://azojete.com.ng/index.php/azojete/article/view/1448)]
- [2026] **Beyond Node Shrinking: Cross-node modular semiconductor development across logic and memory** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.25740133)]
- [2026] **Why Is IC Manufacturing so Difficult?** *CRC Press eBooks* [[paper](https://doi.org/10.1201/9781003767091-3)]
- [2026] **Physics-informed simulation and attention-augmented deep learning for nanoscale defect detection in patterned wafer optical inspection** *Journal of Intelligent Manufacturing* [[paper](https://doi.org/10.1007/s10845-026-03007-x)]
- [2026] **A Comprehensive Review of Statistical Process Control in Semiconductor Manufacturing: From Classical Control Charts to AI-Enhanced Fab Monitoring** *Applied System Innovation* [[paper](https://doi.org/10.3390/asi9110240)]
- [2026] **Lithography Hotspot Detection with Spatial Frequency Feature Decomposition** *Integration* [[paper](https://doi.org/10.1016/j.vlsi.2026.102953)]
- [2026] **Root cause analysis model of chip yield influencing factors combining Swin Transformer and multimodal data fusion** *Engineering Research Express* [[paper](https://doi.org/10.1088/2631-8695/aec5ba)]
- [2026] **Architecture and Industrial Fabrication of a Non-Invasive Peripheral Neural-to-Speech Smart Ring Integrating 2nm Edge-AI Signal Decomposition (ICA-Wavelet), Bone Conduction Acoustic Feedback, and Hybrid Photovoltaic-Solid-State Power** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24579503)]
- [2026] **GaN Semiconductor Manufacturing Factory: AI-Controlled Fully Autonomous Architecture** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23268798)]
- [2026] **Semiconductor Protection Area: 2D Layout Designs with 3D Thermal-Mechanical Elasto-Plastic Simulations** *mediaTUM  (Technical University of Munich)* [[paper](https://doi.org/10.14459/2026mp1852689)]
- [2026] **Material degradation-induced dose shift in advanced lithography: the role of mask oxidation** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3110287)]
- [2026] **Water-Energy-Data nexus reveals sustainability gaps and priorities for AI infrastructure** *arXiv (Cornell University)* [[paper](https://arxiv.org/abs/2610.23614)]
- [2026] **Technical Bottlenecks and Process Optimization Pathways for AI Chip Wafer Manufacturing under Advanced Semiconductor Nodes** *International Journal of Advanced Engineering and Technology Research* [[paper](https://doi.org/10.54097/v1tq3e15)]
- [2026] **Hybrid photomask registration measurement system for high-precision and high-speed registration metrology** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3118513)]
- [2026] **SEM-Based Nanoprobing and Active Voltage Contrast in Advanced GAA Device FA** *Proceedings - International Symposium for Testing and Failure Analysis* [[paper](https://doi.org/10.31399/asm.cp.istfa2026p0406)]
- [2026] **Power optimization for dynamic CMOS tristate buffer using dual threshold voltage technique and keeper circuit with 18 nm FinFET** *CRC Press eBooks* [[paper](https://doi.org/10.1201/9781003644347-17)]
- [2026] **A Low-Ripple 100 kV High-Voltage Generator for Ion Implantation Applications** *Electronics* [[paper](https://doi.org/10.3390/electronics15184291)]
- [2026] **Toward ultimate mask fidelity: how aggressive MPC performs on MULTIGON curves** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3118483)]
- [2026] **Challenges and Strategic Drivers in 3D IC Failure Analysis: Closing the Critical Gaps using Designs for Analysis** *Journal of Failure Analysis and Prevention* [[paper](https://doi.org/10.1007/s11668-026-02506-6)]
- [2026] **Ruthenium Cannot Be Mined Into Existence: Recovery from PGM Refinery, Semiconductor and Catalyst Effluent by Deep-Vacuum Phase Separation** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21808819)]
- [2026] **Plasma Etching Profile Evolution Prediction based on Edge-Extended Long Short-Term Memory Network** *AIP Publishing* [[paper](https://doi.org/10.60893/figshare.jvb.c.8620895.v1)]
- [2026] **Implementation of agile die-level TSV formation and heterogeneous integration with standard multi-project wafer shuttle dies** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae9483)]
- [2026] **Eco-SoC: A Sustainable VLSI Architecture for Energy-Proportional Artificial Intelligence** *arXiv (Cornell University)* [[paper](https://arxiv.org/abs/2608.08761)]
- [2026] **Optimization of cigarette manufacturing equipment parameters based on big data mining technology** [[paper](https://doi.org/10.1117/12.3116434)]
- [2026] **A Comprehensive Failure Analysis Methodology to Effectively Characterize Complex Semiconductor Nano Device for Integration and Yield Learning at Wafer-Fab Technology Research and Development** *Microscopy and Microanalysis* [[paper](https://doi.org/10.1093/mam/ozag053.535)]
- [2026] **A Perspective on Workforce Development in CMP: Analysis of the Current Challenges and the Path Forward** *ECS Meeting Abstracts* [[paper](https://doi.org/10.1149/ma2026-01211213mtgabs)]
- [2026] **Polyvinylpyrrolidone‐Based Chemo‐Mechanical Synergy Strategy Achieves Atomic‐Scale Synchronous Removal of Co/Ti Interconnection Heterostructures** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.77306)]
- [2026] **Wafer-Scale MOCVD Integration of 2D Materials for CMOS Applications and Beyond** *ECS Meeting Abstracts* [[paper](https://doi.org/10.1149/ma2026-01171149mtgabs)]
- [2026] **STAMP: Semiconductor Tool-chain Attestation through Wafer-Level Machine Learning-based Process Monitoring** *ACM/IEEE Design Automation Conference (DAC)* [[paper](https://doi.org/10.1145/3770743.3804428)]
- [2026] **Advanced Transmission Electron Microscopy (TEM) Analysis for Semiconductors** *Microscopy and Microanalysis* [[paper](https://doi.org/10.1093/mam/ozag053.539)]
- [2026] **CPW-SMO: Generating Mask Sets and Common Source for Maximum Common Process Window** *ACM/IEEE Design Automation Conference (DAC)* [[paper](https://doi.org/10.1145/3770743.3804123)]
- [2026] **Weaving Intelligence: Thermally Drawn Multimaterial Fibers Toward AI‐Enabled Smart Textiles** *Advanced Materials* [[paper](https://doi.org/10.1002/adma.73574)]
- [2026] **Semiconductors and Artificial Intelligence: An Analysis of Global Power, Security, and Strategic Competition** *Iconic Research and Engineering Journals* [[paper](https://doi.org/10.64388/irev9i12-1718859)]
- [2026] **Scalable Quantum Current Source on Commercial CMOS Process Technology** *Nano Letters* [[paper](https://arxiv.org/abs/2506.15956)]
- [2026] **Conductive TiO₂ ceramic end-effectors for mitigating particle contamination in PECVD wafer handling** *Materials Today Communications* [[paper](https://doi.org/10.1016/j.mtcomm.2026.115621)]
- [2026] **Applications of Artificial Intelligence in Semiconductor Defect Detection and Process Control: Methods, Progress, and Prospects** *Lecture notes in electrical engineering* [[paper](https://doi.org/10.1007/978-981-95-9207-4_32)]
- [2026] **AI-Driven Data Engineering and Predictive Analytics Framework for Semiconductor Supply Chain Optimization and Digital Infrastructure Modernization** *International Conference on Intelligent Technologies (CONIT)* [[paper](https://doi.org/10.1109/conit69683.2026.11620653)]
- [2026] **Stepwise and selective missing-value imputation for machine learning-based process monitoring and diagnosis of high-speed DRAM peripheral devices** *Materials Today Electronics* [[paper](https://doi.org/10.1016/j.mtelec.2026.100223)]
- [2026] **Graph Attention-Based Virtual Metrology for Film Deposition Processes in Semiconductor Manufacturing** *arXiv (Cornell University)* [[paper](https://arxiv.org/abs/2606.00923)]
- [2026] **A Scalable 256-Antenna Distributed MIMO Testbed with Real-Time Fully Digital Beamforming** [[paper](https://arxiv.org/abs/2605.02388)]
- [2026] **Mitigating Occupational Risk in Nanoscale Semiconductor Manufacturing: Virtual Laboratories Outperform Video Modalities in Specialty Gas Safety Training** *ACS Applied Nano Materials* [[paper](https://doi.org/10.1021/acsanm.6c01105)]
- [2026] **AI/ML for Yield Learning and Test Optimization in Semiconductor Manufacturing: A Review of Adaptive Testing, Smarter Limits, and Diagnostic Preservation** *Research Square* [[paper](https://doi.org/10.21203/rs.3.rs-9464431/v1)]
- [2026] **Why Semiconductor Cleanrooms Exist: How Tiny Particles Destroy Computer Chips — And Why We Build Rooms to Stop Them** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.20105173)]
- [2026] **Conceptual Design Framework for a Continuous Vacuum-Assisted Conductive Nanofilament Manufacturing Platform** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.20370279)]
- [2026] **Ion implantation Ion Sources in Semiconductor Fabrication: source life, beam stability, defects, yield improvements and contamination control** *Journal of Physics Conference Series* [[paper](https://doi.org/10.1088/1742-6596/3237/1/012076)]
- [2026] **Substrate-Neutral Structural Foundation Laws (SNSFL): Condensed-Matter Characterization and Manufacturing Pathways for the Sulfur-Anchor Manifold Matrix (v1.051726)** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.20263517)]
- [2026] **A Scalable Platform for High Cooperativity and Multimode Ultrastrong Plasmon–Phonon Coupling** *ACS Photonics* [[paper](https://doi.org/10.1021/acsphotonics.6c00257)]
- [2026] **Smart Solutions for CMP Scratch Control** [[paper](https://doi.org/10.1109/asmc69324.2026.11551260)]
- [2026] **Multi-Scale Feature Refinement Network for Lithography Hotspot Detection** *ACM Transactions on Design Automation of Electronic Systems* [[paper](https://doi.org/10.1145/3815196)]
- [2026] **High-Precision Localization Algorithm for Target Symmetry Center in Image-Based Overlay Metrology** *Micromachines* [[paper](https://doi.org/10.3390/mi17050626)]
- [2026] **Advanced Verification Methodologies for Multi-Die Integrated Systems** *Computer Fraud & Security* [[paper](https://doi.org/10.52710/cfs.1075)]
- [2026] **An Introduction to the Universal Chiplet Interconnect Express® (UCIe®)** *ACM Computing Surveys* [[paper](https://doi.org/10.1145/3819235)]
- [2026] **Research on the Application of Visual Anomaly Detection Technology in Semiconductor Wafer Inspection** *International Conference on Computer, Control and Robotics (ICCCR)* [[paper](https://doi.org/10.1109/icccr69988.2026.11642647)]
- [2026] **Airborne molecular contaminants sensors for high-yield and high-quality semiconductor manufacturing** *Micro and Nano Systems Letters* [[paper](https://doi.org/10.1186/s40486-026-00257-5)]
- [2026] **Integration and process strategies for post-bond lithographic overlay control for advanced node** [[paper](https://doi.org/10.1117/12.3091227)]
- [2026] **Pushing the frontiers of design-technology co-optimization in the AI era** [[paper](https://doi.org/10.1117/12.3094228)]
- [2026] **An Overview of the Application of Modern Statistical Techniques in Semiconductor Manufacturing** *Applied System Innovation* [[paper](https://doi.org/10.3390/asi9040083)]
- [2026] **Deterministic EtherCAT-Based Control Architectures for High-Precision Semiconductor Manufacturing Systems** *International Journal of Engineering Science and Information Technology* [[paper](https://doi.org/10.52088/ijesty.v6i2.1821)]
- [2026] **Node2Node: Node Adaptation with Transformer for Cross-Node Hotspot Detection** [[paper](https://doi.org/10.23919/date69613.2026.11539589)]
- [2026] **[L] Semiconductor Chip Protection Area: 2D Engineering Designs with 3D Thermal-Mechanical Elasto-Plastic Simulations** *Harvard Dataverse* [[paper](https://doi.org/10.7910/dvn/ttnhko)]
- [2026] **Thesis Title The Complex Collision of Capital and Intellect Deconstructing Musk's Terafab Project and the Dynamic Gambit of Global Semiconductor Giants** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.19361233)]
- [2026] **Methodologies for advanced BEOL test structure design and synthetic layout pattern generation for sub-2nm nodes** [[paper](https://doi.org/10.1117/12.3093820)]
- [2026] **Guided dataset enrichment for robust process modeling: from random exploration to intelligent feature-aware pattern generation** [[paper](https://doi.org/10.1117/12.3092055)]
- [2026] **Integration of Submicron Ferroelectric Memory on Foundry Coupons: Process Demonstration, SPICE Model Development and Validation** *University of Notre Dame* [[paper](https://doi.org/10.7274/31975644)]
- [2026] **A novel purifier for acid-sensitive applications: suppressing dimerization and metal impurities in solvent system** [[paper](https://doi.org/10.1117/12.3090221)]
- [2026] **Parametric Assessment of Cu Pillar Microbump Interconnects Co-Design for Thermomechanical Reliability** [[paper](https://doi.org/10.1109/eurosime69483.2026.11511947)]
- [2026] **Multi-Partner Project: COIN-3D – Collaborative Innovation in 3D VLSI Reliability** [[paper](https://arxiv.org/abs/2601.14347)]
- [2026] **Challenges, development and future of silica abrasives in chemical mechanical polishing derived from past six decades** *Journal of Semiconductors* [[paper](https://doi.org/10.1088/1674-4926/25060003)]
- [2026] **Low-Power FinFET 7nm VLSI Design for High-Speed SerDes Applications with PVT Variability Analysis and SRAM Static Noise Margin Optimisation** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.19703422)]
- [2026] **Simulation-driven lithography innovation: honoring the legacy of Prof. Andrew R. Neureuther** [[paper](https://doi.org/10.1117/12.3098175)]
- [2026] **Characterization of Patterned Self-Assembled Electrets for Vibrational Energy Harvesters** *IEEE Transactions on Dielectrics and Electrical Insulation* [[paper](https://doi.org/10.1109/tdei.2026.3681253)]
- [2026] **Layout-based CMP modeling for surface topography prediction at advanced node technologies** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3089467)]
- [2026] **Optimizing Greenhouse Gas Emission Quantification and Assessing Mitigation Effectiveness in Semiconductor Manufacturing** *Environmental Science & Technology* [[paper](https://doi.org/10.1021/acs.est.5c18597)]
- [2026] **Atomic layer processing for Ångström-scale precision in 3D-integrated semiconductor manufacturing** *International Journal of Extreme Manufacturing* [[paper](https://doi.org/10.1088/2631-7990/ae536b)]
- [2026] **Reliability Risks of Advanced Processing Nodes From Plasma Processing-Induced Charging Damage (PID)** *IEEE Transactions on Electron Devices* [[paper](https://doi.org/10.1109/ted.2026.3669880)]
- [2026] **Predicting BEoL Metal Sheet Resistance at the 40 nm Node Using an AI Model** [[paper](https://doi.org/10.1109/edtm65772.2026.11496807)]
- [2026] **Kinetic Stability and Safety Management Protocols for High-Reactivity Precursors (Zr, Hf, and Si) in Semiconductor Manufacturing: Focusing on Thermal Runaway and Hydrolysis Risks** *ACS Chemical Health & Safety* [[paper](https://doi.org/10.1021/acs.chas.5c00219)]
- [2026] **A Synthetic CAD-to-SEM Pipeline for Design-Based Semiconductor Defect Detection Using Structural Similarity Analysis** [[paper](https://doi.org/10.9734/bpi/nhstc/v9/7212)]
- [2026] **High-Speed Functional Clocks Impact on Vmin (Minimum Operating Voltage) During Scan Testing and Methods to Reduce Vmin** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.19356378)]
- [2026] **Key technologies of a FOUP-integrated spectral confocal module for wafer warpage measurement** *Optics and Lasers in Engineering* [[paper](https://doi.org/10.1016/j.optlaseng.2026.109733)]
- [2026] **Comparative Analysis of Fully Convolutional Networks (FCN), SegNet, and U-Net for Semantic Segmentation of Synthetic Wafer Map Defect Patterns** *Asian Journal of Advanced Research and Reports* [[paper](https://doi.org/10.9734/ajarr/2026/v20i31302)]
- [2026] **All-digital cost-efficient CMOS pulse-expanded temperature sensor with digital set-point programming** *Review of Scientific Instruments* [[paper](https://doi.org/10.1063/5.0311311)]
- [2026] **AI-Driven Timing Closure Optimisation for Advanced Semiconductor Designs** *International Journal of Multidisciplinary Sciences and Technology* [[paper](https://doi.org/10.64137/31079911/ijmst-v2i1p107)]
- [2026] **Comparative Cradle-to-Gate Life Cycle Assessment of Planar and Vertical HZO-Based Ferroelectric Memories (FeRAM) on 22 nm FDSOI Node** [[paper](https://doi.org/10.3390/engproc2026127015)]
- [2026] **Carrier lifetime measurements** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.18802004)]
- [2026] **Carrier lifetime measurement** *Figshare* [[paper](https://doi.org/10.6084/m9.figshare.31430503)]
- [2026] **Integrating Real-Time KPI Dashboards with Monte Carlo Simulation for Optimizing Semiconductor Manufacturing Processes** *Journal of Intelligence and Engineering Technology* [[paper](https://doi.org/10.70393/6a696574.333837)]
- [2026] **Transformer Networks Enable Nanoscale Defect Detection at Advanced Semiconductor Nodes** *Frontiers in Business and Finance* [[paper](https://doi.org/10.71465/fbf697)]
- [2026] **Research on Advanced Photolithography Technology in Semiconductor Processes** *Advances in engineering research/Advances in Engineering Research* [[paper](https://doi.org/10.2991/978-94-6463-986-5_19)]
- [2026] **A Two-Stage Multi-Task Learning-Based Algorithm for Photo Lithography Quality Root Cause Analysis** *IEEE Applied Sensing Conference (APSCON)* [[paper](https://doi.org/10.1109/apscon68325.2026.11496888)]
- [2026] **X-ray metrology for advanced semiconductor manufacturing of next-generation logic devices** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.1.010901)]
- [2026] **Quality Engineering in Semiconductor Manufacturing** [[paper](https://doi.org/10.1007/978-3-032-23190-1_8)]
- [2026] **Heterogeneous Graph Learning for Quality Prediction in Multistage Semiconductor Manufacturing Processes** *IEEE Transactions on Semiconductor Manufacturing* [[paper](https://doi.org/10.1109/tsm.2026.3755106)]
- [2026] **Beyond Industry 4.0: Physics-Informed Autonomous Semiconductor Manufacturing and the Emergence of AI-Native Semiconductor Enterprises** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.6968960)]
- [2026] **Analytical Redundancy for False Alarm Suppression in Edge-based Semiconductor Process Control** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.7211483)]
- [2026] **A Comparative Study of Attention-Based Transformer and Deep CNN Architectures for Lithography Hotspot Detection in Advanced Process Nodes** *IEEE Access* [[paper](https://doi.org/10.1109/access.2026.3700846)]
- [2026] **Bio-Semiconductor Technologies: From Memristors to Neuromorphic sensing Networks** *Infoscience (Ecole Polytechnique Fédérale de Lausanne)* [[paper](https://infoscience.epfl.ch/handle/20.500.14299/261325)]
- [2026] **India's Semiconductor Strategy: A Quantitative Assessment of Fab Economics, Infrastructure Constraints, and the Global Supply Chain Window** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.7688084)]
- [2026] **3C Governance Framework (v1.1–r1): Reflexive Mapping of the Semiconductor WetChemical Industry** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.5812802)]
- [2026] **Architecture is Capital Allocation Why Semiconductor Investment Decisions Begin before the Capital Meeting** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.7369978)]
- [2026] **Virtual Fabrication for Semiconductor Sensor Development: Process Modeling and Design Optimization** *Journal of Sensor Science and Technology* [[paper](https://doi.org/10.46670/jsst.2026.35.1.53)]
- [2026] **Azimuth-guided image fusion method for sub-λ/18 defect inspection using a laser scattering darkfield imaging system** *Optics Express* [[paper](https://doi.org/10.1364/oe.581938)]

##### 2025

- [2025] **Deep learning-enabled fault diagnosis with vision transformers and domain-informed data augmentation for advanced quality control in semiconductor manufacturing** *Applied Soft Computing* [[paper](https://doi.org/10.1016/j.asoc.2025.114480)]
- [2025] **Reviews of the Static, Adoptive, and Dynamic Sampling in Wafer Manufacturing** *Applied System Innovation* [[paper](https://doi.org/10.3390/asi9010001)]
- [2025] **Comprehensive Modeling of Line Edge Roughness and Line Width Roughness in Semiconductor Nanofabrication** *Russian Microelectronics* [[paper](https://doi.org/10.1134/s1063739725602036)]
- [2025] **Novel Design of Low-power Double Node Upset Tolerant Latch Cell** *Sensors and Materials* [[paper](https://doi.org/10.18494/sam5783)]
- [2025] **Research on Fast Impedance Matching Networks for RF Plasma Based on Back-to-Back SiC MOSFETs** *International Conference on Electrical Engineering and Control Science (IC2ECS)* [[paper](https://doi.org/10.1109/ic2ecs68700.2025.11361731)]
- [2025] **An open KLayout-Python-based framework for automated AIM overlay mark generation** *International Workshop on Advanced Patterning Solutions (IWAPS)* [[paper](https://doi.org/10.1117/12.3093055)]
- [2025] **Review of Applications of Experimental Designs in Wafer Manufacturing** *Applied System Innovation* [[paper](https://doi.org/10.3390/asi8060183)]
- [2025] **Recent advances in computational lithography technology** *Moore and More* [[paper](https://doi.org/10.1007/s44275-025-00032-5)]
- [2025] **A hybrid kernel-CNN approach for SEM-contour-based etch bias modeling in advanced semiconductor nodes** *International Conference on Optical Communication and Optoelectronic Technology (OCOT)* [[paper](https://doi.org/10.1117/12.3078238)]
- [2025] **Analysis of Error Root Cause Identification Algorithms** *International Conference on Data Science and Intelligent Systems (DSIS)* [[paper](https://doi.org/10.1109/dsis67228.2025.11390655)]
- [2025] **Analyzing the Impact of Inclined Airflow Within the EFEM on the Lateral Flow Around the FOUP Using Flow Visualization Techniques** *IEEE Transactions on Semiconductor Manufacturing* [[paper](https://doi.org/10.1109/tsm.2025.3636948)]
- [2025] **ANALYSIS OF MODERN METHODS FOR PRODUCING INTEGRATED CIRCUITS FOR CREATION OF A CRYPTOCONTROLLER IN THE REPUBLIC OF KAZAKHSTAN** *Bulletin of Shakarim University. Technical Sciences* [[paper](https://doi.org/10.53360/2788-7995-2025-3(19)-4)]
- [2025] **Review of Applications of Regression and Predictive Modeling in Wafer Manufacturing** *Electronics* [[paper](https://doi.org/10.3390/electronics14204083)]
- [2025] **Non-destructive lateral cavity etch measurements of 8-superlattice layer nanowire test structures using optical Mueller matrix spectroscopic ellipsometry, x-ray diffraction, and x-ray fluorescence** *Journal of Applied Physics* [[paper](https://doi.org/10.1063/5.0285160)]
- [2025] **A Robust Proactive Communication Strategy for Distributed Active Noise Control Systems** [[paper](https://arxiv.org/abs/2510.00934)]
- [2025] **Manufacturing Process Root Cause Analysis With Graph Neural Networks** *IEEE International Conference on Device Technologies for Diversified Applications (DTDA)* [[paper](https://doi.org/10.1109/dtda64656.2025.11623111)]
- [2025] **Modeling Semiconductor Wafer Fabrication Water Quality and Quantity to Inform Treatment Approach Development** *Proceedings of the Water Environment Federation* [[paper](https://doi.org/10.2175/193864718825159952)]
- [2025] **Scanning Probe Microscopy based Subsurface Nano-Imaging for Non-destructive Semiconductor Metrological Applications:An Experimental Approach** *TU/e Research Portal* [[paper](https://research.tue.nl/en/publications/7d38c761-ace1-4e1d-ac72-5e5501a19d90)]
- [2025] **Transfer Learning for Minimum Operating Voltage Prediction in Advanced Technology Nodes: Leveraging Legacy Data and Silicon Odometer Sensing** [[paper](https://doi.org/10.1109/itc58126.2025.00042)]
- [2025] **Advancing IC Substrate Manufacturing: Overcoming Challenges and Exploring Opportunities with 10μm Line/Space Technology** [[paper](https://doi.org/10.23919/empc63132.2025.11222491)]
- [2025] **THE ROLE OF AI IN SEMICONDUCTOR MANUFACTURING: ENHANCING YIELD, QUALITY CONTROL, AND PROCESS AUTOMATION** *EPRA International Journal of Multidisciplinary Research (IJMR)* [[paper](https://doi.org/10.36713/epra23995)]
- [2025] **Advancements in Sensor Technologies for Semiconductor Robotics** *International Journal of Research Publication and Reviews* [[paper](https://doi.org/10.55248/gengpi.6.0925.35119)]
- [2025] **Oxide Redeposition Mechanism on Silicon Nitride Layers during Si 3 N 4 /SiO 2 Stack Structures Selective Etching Process in 3D DRAM Manufacture** *International Conference on Advanced Semiconductor Devices and Integration Technology (ASDIT)* [[paper](https://doi.org/10.1109/asdit66826.2025.11290764)]
- [2025] **Atomic-Level Monte Carlo Modeling of SiN Deposition by PECVD** *International Conference on Simulation of Semiconductor Processes and Devices* [[paper](https://doi.org/10.1109/sispad66650.2025.11186393)]
- [2025] **Inorganic acid and ammonia emission factors in semiconductor processes** *The Science of The Total Environment* [[paper](https://doi.org/10.1016/j.scitotenv.2025.180339)]
- [2025] **Silicon Whisperers: Improving Test Quality and Cost in the Age of Generative AI** [[paper](https://doi.org/10.1109/coins65080.2025.11125741)]
- [2025] **Over-the-Top Resource Broker System for Split Computing: An Approach to Distribute Cloud Computing Infrastructure** [[paper](https://arxiv.org/abs/2508.07744)]
- [2025] **Augmented physics-based virtual metrology for chemical–mechanical planarization in semiconductor manufacturing** *Manufacturing Letters* [[paper](https://doi.org/10.1016/j.mfglet.2025.06.173)]
- [2025] **Joint Optimization of Sequential Elements and Metal Layer Usage for Advanced Semiconductor Physical Design Using Artificial Intelligence and Machine Learning** *Journal of Computer Science and Technology Studies* [[paper](https://al-kindipublisher.com/index.php/jcsts/article/view/10756)]
- [2025] **Tool-to-Tool Matching Analysis Based Difference Score Computation Methods for Semiconductor Manufacturing** [[paper](https://arxiv.org/abs/2507.10564)]
- [2025] **Machine learning-enabled river water quality monitoring using lithography-free 3D-printed sensors** [[paper](https://arxiv.org/abs/2507.14152)]
- [2025] **Machine Learning-Driven Process Optimization in Semiconductor Manufacturing: A New Framework for Yield Enhancement and Defect Reduction** *International Journal of Research Publication and Reviews* [[paper](https://doi.org/10.55248/gengpi.6.0725.2579)]
- [2025] **AI-Driven Engineering Productivity in the Semiconductor Industry: A Technological Paradigm Shift** *Journal of Computer Science and Technology Studies* [[paper](https://al-kindipublisher.com/index.php/jcsts/article/view/10317)]
- [2025] **KMKFC-3σ: A Potential Clustering Algorithm for Addressable WAT Data Analysis** *International Symposium on Semiconductor and Electronic Technology (ISSET)* [[paper](https://doi.org/10.1109/isset66828.2025.11184964)]
- [2025] **Design and Implementation of a RISC-V SoC with Custom DSP Accelerators for Edge Computing** [[paper](https://arxiv.org/abs/2506.06693)]
- [2025] **Intelligent Logistics in Semiconductor Manufacturing: AGV Path Planning Driven by 3D Spatiotemporal A* Algorithm** *European Control Conference (ECC)* [[paper](https://doi.org/10.23919/ecc65951.2025.11186935)]
- [2025] **NAND Flash Memory Scaling and Process Technology Modeling** *ACM Great Lakes Symposium on VLSI (GLSVLSI)* [[paper](https://doi.org/10.1145/3716368.3735253)]
- [2025] **Low-Power Design for Test Techniques in Sub-7nm Technologies** *Journal of Computer Science and Technology Studies* [[paper](https://al-kindipublisher.com/index.php/jcsts/article/view/9916)]
- [2025] **Critical in-line OCD metrology for CFET manufacturing** [[paper](https://doi.org/10.1117/12.3051718)]
- [2025] **Study on polishing mechanisms of BEOL metal interconnects based on chemical and mechanical synergy** *Microsystems & Nanoengineering* [[paper](https://doi.org/10.1038/s41378-025-00883-w)]
- [2025] **Manufacturing and Reliability of Low Parasitic Capacitance Flip Chip SiC Power Module** [[paper](https://doi.org/10.1109/ecce-asia63110.2025.11112121)]
- [2025] **Design and Development of a Robust Tolerance Optimisation Framework for Automated Optical Inspection in Semiconductor Manufacturing** [[paper](https://arxiv.org/abs/2505.03576)]
- [2025] **Distributed Expectation Propagation for Multi-Object Tracking over Sensor Networks** [[paper](https://arxiv.org/abs/2505.18795)]
- [2025] **Innovations in advanced materials science for nano-scale semiconductor manufacturing and integration** [[paper](https://doi.org/10.70593/978-93-49910-47-8_4)]
- [2025] **FinFET Technology: A Comprehensive Review of Architecture, Fabrication, and Scaling Challenges** *TechRxiv* [[paper](https://doi.org/10.36227/techrxiv.174702022.23372174/v1)]
- [2025] **Guided random synthetic layout generation and machine-learning based defect prediction for leading edge technology node development** [[paper](https://doi.org/10.1117/12.3051134)]
- [2025] **Enhancing Metrology to E-test Correlation Model Accuracy through Process Expertise Integration** [[paper](https://doi.org/10.1109/vts65138.2025.11022777)]
- [2025] **Frequency-Decoupled Dual-Stage Inverse Lithography Optimization via Hierarchical Sampling and Morphological Enhancement** *Micromachines* [[paper](https://doi.org/10.3390/mi16050515)]
- [2025] **A High-Performance Passive Base System for Distributed AI/Media Acceleration** [[paper](https://doi.org/10.1109/cicc63670.2025.10983802)]
- [2025] **Via to line-end contact failures: the role of stochastics** [[paper](https://doi.org/10.1117/12.3050970)]
- [2025] **Vario: enhance pattern diversity with diffusion model** [[paper](https://doi.org/10.1117/12.3049792)]
- [2025] **An integration engineering approach to material design and development** [[paper](https://doi.org/10.1117/12.3051902)]
- [2025] **A High-Resolution Transmission Line Model with De-embedding Structure for Ultralow Contact Resistivity Extraction** [[paper](https://arxiv.org/abs/2504.20439)]
- [2025] **Leveraging AI for Optimal Design Margins in Modern Semiconductor Design** *International Journal on Science and Technology* [[paper](https://doi.org/10.71097/ijsat.v16.i2.3134)]
- [2025] **The revolutionary impact of cobalt gates in advanced semiconductor technology** *World Journal of Advanced Research and Reviews* [[paper](https://doi.org/10.30574/wjarr.2025.26.1.1176)]
- [2025] **Imagining the future of technology development in sub-nm process nodes with special focus on the role of the human engineer** *DTCO and Computational Patterning* [[paper](https://doi.org/10.1117/12.3056889)]
- [2025] **Investigation of Source/Drain Height Variation and Its Impacts on FinFET and GAA Nanosheet FET** *Electronics* [[paper](https://doi.org/10.3390/electronics14061091)]
- [2025] **3D ICs: The Near Future of Integrated Circuits** *International Journal of Advanced Research in Science Communication and Technology* [[paper](https://doi.org/10.48175/ijarsct-24439)]
- [2025] **Optimizing Base Layer Design Rule Checks in Chip Physical Design** *International Journal of Advanced Research in Science Communication and Technology* [[paper](https://doi.org/10.48175/ijarsct-24648)]
- [2025] **High-Resolution X-Ray Imaging of Controlled Microcrack Steering in BEoL Stacks (Invited)** *IEEE International Reliability Physics Symposium proceedings* [[paper](https://doi.org/10.1109/irps48204.2025.10983863)]
- [2025] **Review of Evolution and Rising Significance of Wafer-Level Electroplating Equipment in Semiconductor Manufacturing** *Electronics* [[paper](https://doi.org/10.3390/electronics14050894)]
- [2025] **High efficiency automation mask CD measurement flow** *DTCO and Computational Patterning* [[paper](https://doi.org/10.1117/12.3050670)]
- [2025] **Etching Technologies in Semiconductor Manufacturing: A Short Review** *Advances in Science, Technology & Innovation/Advances in science, technology & innovation* [[paper](https://doi.org/10.1007/978-3-031-73816-6_36)]
- [2025] **Sonocrystallization: Advancing CMP slurry technology for next-generation semiconductor manufacturing** *World Journal of Advanced Engineering Technology and Sciences* [[paper](https://doi.org/10.30574/wjaets.2025.15.1.0308)]
- [2025] **A fault tolerant CSA in QCA technology for IoT devices** *Scientific Reports* [[paper](https://doi.org/10.1038/s41598-025-85933-z)]
- [2025] **Digital twin applications in printed electronics and semiconductor manufacturing** *Digital Repository Service (Northeastern University)* [[paper](https://doi.org/10.17760/d20741534)]
- [2025] **New Challenges for the Semiconductor Ecosystem** *IEEE Electron Devices Reviews* [[paper](https://doi.org/10.1109/edr.2025.3638339)]
- [2025] **IMPORTANCE OF DEVELOPING ALTERNATE SUPPLIER AND QUALIFICATION STAGES IN SEMICONDUCTOR INDUSTRY** *INTERNATIONAL JOURNAL OF MANAGEMENT* [[paper](https://doi.org/10.34218/ijm_16_01_003)]
- [2025] **Project Silicon Genesis: The Complete Story. From Quantum Mechanics to Modern Semiconductor Supremacy** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.5729642)]
- [2025] **Back side power delivery: Revolutionizing chip design** *International Journal of Science and Research Archive* [[paper](https://doi.org/10.30574/ijsra.2025.14.1.0113)]

##### 2024

- [2024] **A mini review on contamination control in ultrapure liquids for semiconductor manufacturing – From the perspective of liquid-solid interfaces** *Flow Measurement and Instrumentation* [[paper](https://doi.org/10.1016/j.flowmeasinst.2024.102791)]
- [2024] **Investigation of mask thickness effects and their significance for the 28nm node and beyond** [[paper](https://doi.org/10.1117/12.3053135)]
- [2024] **Source-mask co-optimization study for 7 nm metal layer patterns with 80 nm minimum pitch** [[paper](https://doi.org/10.1117/12.3052968)]
- [2024] **Implementation of a versatile and efficient monitoring system in semiconductor high-volume manufacturing** *International Workshop on Advanced Patterning Solutions (IWAPS)* [[paper](https://doi.org/10.1117/12.3052961)]
- [2024] **AI/ML Deployment at the Edge for Run-by-Run and Real-Time Analysis** *IEEE International Symposium on Semiconductor Manufacturing conference proceedings* [[paper](https://doi.org/10.1109/issm64832.2024.10875005)]
- [2024] **AI-Driven DRC Routing Convergence in IC Design : A Paradigm Shift in Semiconductor Development** *International Journal of Scientific Research in Computer Science Engineering and Information Technology* [[paper](https://dx.doi.org/10.32628/cseit241051064)]
- [2024] **Translating e-beam lithography performance to optical specifications** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3034686)]
- [2024] **High-precision GaN surface defect detection based on quadriwave lateral shearing interferometry** *International Conference on Optics and Communication Technology (ICOCT)* [[paper](https://dx.doi.org/10.1117/12.3049706)]
- [2024] **Real time inferencing of semiconductor wafer probing process using Machine Learning** [[paper](https://doi.org/10.1109/iemt61324.2024.10875232)]
- [2024] **Fed-SEMI: A Federated Machine Learning Framework for Nano-Scale Defect Classification and Detection in Semiconductor Manufacturing with Decentralized and Private Data** [[paper](https://doi.org/10.1109/elmar62909.2024.10693967)]
- [2024] **Advancing SEM Based Nano-Scale Defect Analysis in Semiconductor Manufacturing for Advanced IC Nodes** *arXiv (Cornell University)* [[paper](https://arxiv.org/abs/2409.04310)]
- [2024] **Nonlinear Variation Decomposition of Neural Networks for Holistic Semiconductor Process Monitoring** *Advanced Intelligent Systems* [[paper](https://doi.org/10.1002/aisy.202300920)]
- [2024] **Innovative Circuit Level Methodology for FinFET based Low-Power 6T SRAM Cell Design** [[paper](https://doi.org/10.1109/vdat63601.2024.10705674)]
- [2024] **Energy-efficient optical crosslinking of underlayers for sustainable and low-power semiconductor manufacturing** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://dx.doi.org/10.1117/1.jmm.23.3.034602)]
- [2024] **Computational overlay as enabler for smarter sampling and enhanced process control** *European Mask and Lithography Conference (EMLC)* [[paper](https://dx.doi.org/10.1117/12.3027059)]
- [2024] **Investigation of Cu Corrosion Defects Induced by Humidity Imbalance in the Cu Damascene Process of Semiconductors** *ECS Meeting Abstracts* [[paper](https://doi.org/10.1149/ma2024-01181236mtgabs)]
- [2024] **A study on directional damaged defect in photomask manufacturing process** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://dx.doi.org/10.1117/12.3032447)]
- [2024] **Advantages, manufacturing processes and challenges of FinFET technology** *Journal of Physics Conference Series* [[paper](https://doi.org/10.1088/1742-6596/2798/1/012045)]
- [2024] **An Evaluation of Continual Learning for Advanced Node Semiconductor Defect Inspection** *arXiv* [[paper](https://arxiv.org/abs/2407.12724)]
- [2024] **Modeling the Energy Consumption of Integrated Circuit Fab Infrastructure** *IEEE Transactions on Semiconductor Manufacturing* [[paper](https://doi.org/10.1109/tsm.2024.3408926)]
- [2024] **High-Precision Control Systems in Semiconductor Manufacturing** *American Journal of Instrumentation and Control Engineering* [[paper](https://doi.org/10.71465/ajice2879)]
- [2024] **FCCSP Warpage Scope Evaluation for 5G Product with Advanced Wafer Node** [[paper](https://doi.org/10.1109/isse61612.2024.10604265)]
- [2024] **Chapter 4 Materials for micro- and nanofabrication** [[paper](https://doi.org/10.1515/9783111335537-004)]
- [2024] **Feed-Forward Run-to-Run Process Control Based on Device Array Density for LPCVD Furnace Processes** *ASMC proceedings* [[paper](https://dx.doi.org/10.1109/asmc61125.2024.10545496)]
- [2024] **Open-source differentiable lithography imaging framework** [[paper](https://doi.org/10.1117/12.3009980)]
- [2024] **Life cycle assessment of etching processes for FDSOI transistors technologies** [[paper](https://doi.org/10.1117/12.3009969)]
- [2024] **Design and Analysis of 4 Bit Multipliers Using Pass Transistor Logic and Gate Diffusion Input Technique Using 18nm FinFET Technology** [[paper](https://dx.doi.org/10.1109/icdcs59278.2024.10561038)]
- [2024] **A new era DFM solution for yield enhancement using machine learning (ML)** [[paper](https://doi.org/10.1117/12.3009798)]
- [2024] **Channel Performance Metrics and Evaluation for XR Head-Mounted Displays with mmWave Arrays** [[paper](https://arxiv.org/abs/2404.19297)]
- [2024] **Emerging Process and Assembly Challenges in Electronics Manufacturing** *IMAPSource Proceedings* [[paper](https://doi.org/10.4071/001c.116345)]
- [2024] **Wire-arc spray directed energy deposition: Correlation of chamber kits refurbishing and particle defects reduction in Ta/TaN thin-film physical deposition processes** *Journal of Materials Research and Technology* [[paper](https://doi.org/10.1016/j.jmrt.2024.03.180)]
- [2024] **Cross-evaluation of critical dimension measurement techniques** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.23.1.014002)]
- [2024] **Silicon Lifecycle Managements Addressing Reliability, Availability and Serviceability Requirements in HPC/Datacenter and Automotive Systems** *IEICE ESS FUNDAMENTALS REVIEW* [[paper](https://dx.doi.org/10.1587/essfr.17.4_257)]
- [2024] **Advanced process control by machine learning-based virtual metrology for high product mix manufacturing** [[paper](https://dx.doi.org/10.1117/12.3009796)]
- [2024] **Full-Custom 90 nm CNTFET Process Design Kit: Characterization, Modeling, and Implementation** *Electronics* [[paper](https://doi.org/10.3390/electronics13030605)]
- [2024] **Carbon nanotube integrated circuit technology: purification, assembly and integration** *International Journal of Extreme Manufacturing* [[paper](https://doi.org/10.1088/2631-7990/ad2e12)]
- [2024] **Enable in-die overlay measurement on DRAM storage node by line scan self-calibration method** [[paper](https://doi.org/10.1117/12.3009960)]
- [2024] **Efficient machine learning-assisted failure analysis method for circuit-level defect prediction** *Machine Learning with Applications* [[paper](https://doi.org/10.1016/j.mlwa.2024.100537)]
- [2024] **Impact of Variability on Novel Transistor Configurations in Adder Circuits at 7nm FinFET Technology** *Journal of Circuits Systems and Computers* [[paper](https://doi.org/10.1142/s0218126624502372)]
- [2024] **SCOL long wavelength measurements on DRAM thick layers** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3010159)]
- [2024] **Demystifying Defects: Federated Learning and Explainable AI for Semiconductor Fault Detection** *IEEE Access* [[paper](https://doi.org/10.1109/access.2024.3425226)]
- [2024] **FinFET Technology based Low Power SRAM Cell Design for Embedded Memory** *Advances in computer science research* [[paper](https://doi.org/10.2991/978-94-6463-471-6_106)]

##### 2023

- [2023] **Characteristics of inorganic acid emission from various generation semiconductor manufacturing factories** *Chemosphere* [[paper](https://doi.org/10.1016/j.chemosphere.2023.140745)]
- [2023] **A Copula network deconvolution-based direct correlation disentangling framework for explainable fault detection in semiconductor wafer fabrication** *Advanced Engineering Informatics* [[paper](https://doi.org/10.1016/j.aei.2023.102272)]
- [2023] **High-bandwidth density silicon photonic resonators for energy-efficient optical interconnects** *Applied Physics Reviews* [[paper](https://doi.org/10.1063/5.0160441)]
- [2023] **Gear-Ratio-Aware Standard Cell Layout Framework for DTCO Exploration** [[paper](https://doi.org/10.1145/3632409.3640475)]
- [2023] **Evaluation of the Environmental Impact within Semiconductor Packaging Materials** [[paper](https://doi.org/10.23919/empc55870.2023.10418417)]
- [2023] **Efficient Layered Parallel Architecture and Application for Large Matrix LDPC Decoder** *Electronics* [[paper](https://doi.org/10.3390/electronics12183784)]

[⬆ Back to top](#paper-list)

### Geopolitics & Export Controls

#### EUV Lithography

##### 2026

- [2026] **Wafer Fabrication & Lithography: From Silicon Ingots to Leading-Edge Chips** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24992940)]
- [2026] **Strategic Analysis of ASML Holding N.V.: An Exploratory Case Study of Semiconductor Lithography Innovation, Technological Monopoly, and Business Evolution** *Poornaprajna International Journal of Management Education & Social Science (PIJMESS)* [[paper](https://doi.org/10.64818/pijmess.3107.4626.0059)]
- [2026] **Chinese Advanced Chip‑Packaging Bypasses EUV Restrictions — E8 Intelligence Research** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.20436130)]
- [2026] **Technology under Fire** [[paper](https://doi.org/10.4324/9781003725756-12)]
- [2026] **RFE LITHO 001** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.19155035)]
- [2026] **Economic Warfare and Defense Industrial Base Disruption: Strategic Approaches to Degrading People's Republic of China Military Production and Supply Chain Capabilities** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.19244751)]
- [2026] **Government Restrictions on Artificial Intelligence Hardware: Export Controls, Extraterritoriality and Legal Fragmentation of the Value Chain (2018-2026)** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.6944518)]
- [2026] **Valuation of ASML Holding N.V.** *VBN Forskningsportal (Aalborg Universitet)* [[paper](https://vbn.aau.dk/ws/files/839430941/ASML_Word_MT_6_3.pdf)]
- [2026] **Geopolitics and Global Value Chain in East Asia (II)** *Routledge eBooks* [[paper](https://doi.org/10.4324/9781003674221-5)]
- [2026] **Resources, Nations and Laws in the Making of Artificial Intelligence (A Comprehensive Study of the Major Countries, Legal Frameworks, and Systems of Power Driving the Global Expansion of AI)** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.7281858)]

##### 2025

- [2025] **Research on Core Technology Breakthroughs of EUV Lithography Machines Based on the Cross-Scale Force Unification Theory** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.18066814)]

[⬆ Back to top](#paper-list)

#### DUV Lithography

##### 2026

- [2026] **Rare Gases** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23462691)]

[⬆ Back to top](#paper-list)

#### Nanoimprint Lithography

##### 2026

- [2026] **Strategic Technology Denial: Assessing the Effectiveness of Unilateral Export Controls on Advanced Technologies** *Digital Access to Scholarship at Harvard (DASH) (Harvard University)* [[paper](https://dash.harvard.edu/handle/1/42736349)]

[⬆ Back to top](#paper-list)

#### China-Specific

##### 2026

- [2026] **THE ALCHEMICAL ORIGINS OF EUROPEAN PORCELAIN FROM THE SEARCH FOR GOLD TO THE BIRTH OF AN INDUSTRIAL EMPIRE** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.24170140)]
- [2026] **The semiconductor “chip war” and the reconfiguration of technological sovereignty: financial, strategic, and regional implications for the United States, China, and the European Union (2020-2025)** *Simpozion Ştiinţific al Tinerilor Cercetători* [[paper](https://doi.org/10.53486/sstc2026.v3.68)]
- [2026] **Navigating Geopolitical Risk: A Multi- Objective Optimization Framework for Dual-Source Procurement of Advanced Lithography Equipment at SMIC** *Finance & Economics* [[paper](https://doi.org/10.61173/4tkzvx60)]
- [2026] **循环工程论——为什么必须循环:宇宙、地球与人类文明的同一张循环网络Circular Engineering Theory — Why We Must Cycle: The One Circulatory Network of the Universe, Earth, and Human Civilization** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.21851347)]
- [2026] **Structural Change in the Chinese Economy after Covid-19 A Macroeconomic Analysis of Property Deflation, Japanification and Technology-Led Growth** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.7733418)]

##### 2025

- [2025] **Semiconductor Equipment Export Controls —Did China's Imports Decline After October 2022? A Comtrade Count, 2019–2024** *Commentary and Critique* [[paper](https://doi.org/10.62432/appe.cc.2025.7.44)]

##### 2024

- [2024] **Investigating the Effect of the U.S. Semiconductor Export Controls on China** *SSRN Electronic Journal* [[paper](https://dx.doi.org/10.2139/ssrn.5033926)]
- [2024] **Tech War or Phony War? America’s Flimsy Controls on Semiconductor Fabrication Equipment and China’s Response** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.4704203)]

##### 2023

- [2023] **Tech War or Phony War?:America’s Porous Controls on Semiconductor Fabrication Equipment and China’s Response** *CBS Research Portal (Copenhagen Business School)* [[paper](https://research.cbs.dk/en/publications/4b036f9e-c4b4-4b12-98c9-205c72cfded8)]

[⬆ Back to top](#paper-list)

#### General

##### 2026

- [2026] **From Dirt to Data: How Empires Conquered the Cloud** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.19432367)]
- [2026] **Industrial Policy and Effective Availability in Strategic Supply Chains: Empirical Evidence from Semiconductor Trade** *Applied Economics and Finance* [[paper](https://doi.org/10.11114/aef.v13i1.8341)]
- [2026] **Soft Sovereignty: The Limits of Middle Power Leverage and the Semiconductor Supply Chain** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.6511318)]
- [2026] **Where Export Controls Bind: Law and Lead in the Semiconductor Supply Chain, 2018–2026** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.7668219)]
- [2026] **Semiconductors And Artificial Intelligence: Chips, Supply Chains and Strategic Power Why Advanced AI Depends on an Industrial Ecosystem No Single Firm or Country Fully Controls** *SSRN Electronic Journal* [[paper](https://doi.org/10.2139/ssrn.7301542)]

##### 2025

- [2025] **Impact of Geopolitical Risks on Global Supply Chain Strategies: Evidence from the Semiconductor Industry** *Journal of Emerging Business Innovation Management* [[paper](https://doi.org/10.65072/jebim.v1i1.3)]

##### 2024

- [2024] **Article: Japan’s Latest Export Regulations on Semiconductors: A Plurilateral Approach with Bite** *Global Trade and Customs Journal* [[paper](https://dx.doi.org/10.54648/gtcj2024017)]

[⬆ Back to top](#paper-list)

### Materials & Optics

#### EUV Lithography

##### 2026

- [2026] **Rectifying Tight-Pitch Patterns via Directed Self-Assembly of Block Copolymer Thin Films** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.6c14652)]
- [2026] **Effect of photoacid generator loading and quencher on development pathways in a model chemically amplified photoresist** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.26.1.011204)]
- [2026] **Atom-Economic Intramolecular Rearrangement Enables High-Film-Retention Non-chemically Amplified Resists for Advanced Lithography** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.6c17511)]
- [2026] **Investigating EUV-induced crosslinking using a model PFAS-free chemically amplified resist** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.26.1.011205)]
- [2026] **Understanding and counteracting the resist 3D effects in EUV lithography from aerial image and diffraction properties to directional defects in photoresist/etched patterns** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3118273)]
- [2026] **Ultimate thin underlayer ‘’FSTP’’ towards high-NA EUV enablement** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.3119006)]
- [2026] **Mask absorber considerations for low-k1 imaging using high-NA EUV lithography** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3118307)]
- [2026] **Enabling high-NA EUV masks for 18A and 14A with MBMW301 and MBMW401** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3117527)]
- [2026] **Master Equation 4.5 (ME-4.5) & Industry-Adapted Implementation (ME-4.5-Ind): A Unified Monograph Bridging Semiconductor Physics, Relativistic Mechanics, and Neural Decision Dynamics** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.23664811)]
- [2026] **A lab-scale EUV scatterometry setup for nanograting and latent image metrology** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3117045)]
- [2026] **Solvent-assisted transport of photo-acid generator in extreme ultraviolet photoresists and underlayers** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.3.034604)]
- [2026] **Selective Physisorption ALD-like Process and Selective PECVD Process for Smoothing MOR resist using SO2** *AIP Publishing* [[paper](https://doi.org/10.60893/figshare.jva.c.8646666)]
- [2026] **Selective physisorption ALD-like process and selective PECVD process for smoothing metal organic resist using SO2** *Journal of Vacuum Science & Technology A Vacuum Surfaces and Films* [[paper](https://doi.org/10.1116/6.0005554)]
- [2026] **Depth profiling chemical changes in chemically amplified resists for EUV lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.3.034603)]
- [2026] **Ligand‐Mediated Nuclearity Tuning of Tin Oxo Clusters for Advanced Lithography** *Small* [[paper](https://doi.org/10.1002/smll.75331)]
- [2026] **Tailoring the Lithography Performance of Trinuclear Zr-Oxo Clusters via Anionic Modulation Toward High-Resolution Dense Patterns** *CCS Chemistry* [[paper](https://doi.org/10.31635/ccschem.026.202607959)]
- [2026] **Recent advances in polymeric chemically amplified positive resists: Materials and design strategies** *Smart Molecules* [[paper](https://doi.org/10.1002/smo2.70077)]
- [2026] **Engineering the Future of EUV Lithography: A Collaborative Journey in Metal-Oxide Resist Innovation** *Journal of Photopolymer Science and Technology* [[paper](https://doi.org/10.2494/photopolymer.39.67)]
- [2026] **Improvements of Applying RAFT Polymerization in High-performance Photoresist Manufacture** *Journal of Photopolymer Science and Technology* [[paper](https://doi.org/10.2494/photopolymer.39.249)]
- [2026] **Patterning Materials for Lithography: Moving in New Directions** *Journal of Photopolymer Science and Technology* [[paper](https://doi.org/10.2494/photopolymer.39.29)]
- [2026] **The AI Capital-Infrastructure Barbell: A Supply-Side Risk Assessment** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.20586863)]
- [2026] **Alkenyl-fluorine synergy for enhanced resolution and reduced line-edge roughness in tin-oxo cluster photoresists** *Science China Chemistry* [[paper](https://doi.org/10.1007/s11426-026-3444-7)]
- [2026] **Improving the Sensitivityof Sulfonium-Based NonchemicallyAmplified Resists by Modulating the Bond Energy of the PhotosensitiveGroup** *ACS Applied Polymer Materials* [[paper](https://doi.org/10.1021/acsapm.6c00999)]
- [2026] **Azide-Functionalized Organotin Carboxylate Lithography Resist** *ACS Applied Nano Materials* [[paper](https://doi.org/10.1021/acsanm.6c01721)]
- [2026] **Azide-FunctionalizedOrganotin Carboxylate LithographyResist** *Figshare* [[paper](https://figshare.com/articles/journal_contribution/Azide-Functionalized_Organotin_Carboxylate_Lithography_Resist/32652856)]
- [2026] **Electron‐Induced C─F Bond Activation in Sn <sub>6</sub> ‐oxo Cluster Resist for Enhanced Sensitivity and Sub‐10‐nm Patterning** *Angewandte Chemie International Edition* [[paper](https://doi.org/10.1002/anie.7887240)]
- [2026] **Understanding the Role of Polymer Sequence and Chemistry on Lithographic Patterning** *eScholarship (California Digital Library)* [[paper](https://escholarship.org/uc/item/0v80p317)]
- [2026] **Electron‐Induced C─F Bond Activation in Sn 6 ‐oxo Cluster Resist for Enhanced Sensitivity and Sub‐10‐nm Patterning** *Angewandte Chemie* [[paper](https://doi.org/10.1002/ange.7887240)]
- [2026] **VUV/UV radiation-induced damage of extreme ultraviolet photoresist in atomic layer etching process** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae6d07)]
- [2026] **Physics-based dry metal–oxide–resist simulations** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.2.024601)]
- [2026] **Advancing EUV Patterning: Innovations in Resist Platforms, Patterning Strategies, and Computational Approaches** *Chemical Reviews* [[paper](https://doi.org/10.1021/acs.chemrev.5c01043)]
- [2026] **Acid lifetime measurements in chemically amplified EUV resists** [[paper](https://doi.org/10.1117/12.3087676)]
- [2026] **Solvent-assisted transport of PAG in EUV photoresists and underlayers** [[paper](https://doi.org/10.1117/12.3090881)]
- [2026] **Negative-tone EUV photoresist system for bridge technology between positive CAR and MOR** [[paper](https://doi.org/10.1117/12.3090984)]
- [2026] **Real-time characterization of EUV induced transformations in EUV patterning materials** [[paper](https://doi.org/10.1117/12.3091467)]
- [2026] **Positive-tone photoresists based on tin-oxo nanoclusters for electron-beam and extreme UV lithography** [[paper](https://doi.org/10.1117/12.3090249)]
- [2026] **Optimization of polymer for lithography performance improvement in EUV** [[paper](https://doi.org/10.1117/12.3091103)]
- [2026] **Metal-incorporated polymeric resists with tunable lithographic performance via complex-specific design** *Chinese Journal of Structural Chemistry* [[paper](https://doi.org/10.1016/j.cjsc.2026.100947)]
- [2026] **X-ray spectroscopy of EUV exposed SnOx nanocluster thin films yields insights towards radiolytic mechanism** [[paper](https://doi.org/10.1117/12.3089373)]
- [2026] **BSE grey level-based CD-SEM metrology for scumming quantification in high-NA EUV contact holes** [[paper](https://doi.org/10.1117/12.3089713)]
- [2026] **Hybrid metal-organic clusters resist for next-generation high-NA EUV lithography** [[paper](https://doi.org/10.1117/12.3091820)]
- [2026] **Systematic investigation of tin-based metal-organic cluster resists for high-resolution next generation lithography** [[paper](https://doi.org/10.1117/12.3091826)]
- [2026] **<scp>EUV</scp> Lithography Process of Semiconductor Devices** [[paper](https://doi.org/10.1002/9783527847990.ch3)]
- [2026] **Optimizing lithography conditions in 0.33 NA EUV SADP towards 14nm metal pitch patterning** [[paper](https://doi.org/10.1117/12.3091552)]
- [2026] **P20 High-NA enablement through pattern shaping technology: tip-to-tip engineering, roughness, and defectivity improvement** [[paper](https://doi.org/10.1117/12.3092550)]
- [2026] **Resist- and underlayer-specific sensitivity of unbiased LER to CD-SEM measurement conditions** [[paper](https://doi.org/10.1117/12.3091592)]
- [2026] **Metal-oxide resist develop method down-select and process optimization** [[paper](https://doi.org/10.1117/12.3091059)]
- [2026] **Unraveling crosslinking effects in EUV metal oxide photoresist performance via large-scale atomistic simulations** [[paper](https://doi.org/10.1117/12.3090801)]
- [2026] **Negative-tone organotin resists for EUV &amp; E-beam with alkenyl and alkynyl ligands** [[paper](https://doi.org/10.1117/12.3089812)]
- [2026] **Effect of processing environment on film morphology and resist characteristics of indium nitrate photoresists** [[paper](https://doi.org/10.1117/12.3090475)]
- [2026] **Unraveling a new dose reduction strategy for metal oxide resist by the atmospheric environment of the post exposure bake** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3091787)]
- [2026] **Imido-Based Non-Ionic Photoacid Generators Targeted for Double Amplification EUV Resists** *Chemistry of Materials* [[paper](https://doi.org/10.1021/acs.chemmater.5c03282)]
- [2026] **Gestuurde zelfassemblage van blokcopolymeren als aanvulling voor extreem ultraviolet lithografie** *Lirias* [[paper](https://lirias.kuleuven.be/handle/20.500.12942/783881)]
- [2026] **Molecular Weight and Polydispersity Effects on Electron Beam Lithography Performance of RAFT-Mediated PMMA** *ACS Applied Polymer Materials* [[paper](https://doi.org/10.1021/acsapm.6c00352)]
- [2026] **Atomically Precise Interfacial Engineering on Tin‐Silicon Oxo Clusters for Sub‐8 nm Lithography** *Angewandte Chemie International Edition* [[paper](https://doi.org/10.1002/anie.202524320)]
- [2026] **Molecular Diffusion in Chemically Amplified Resists for EUV Lithography** *Scholars Archive - University at Albany (University at Albany, State University of New York)* [[paper](https://doi.org/10.54014/7xbx-zhz5)]
- [2026] **High-Throughput Molecular Layer Deposition for Accelerated Development of Metalcone Extreme Ultraviolet Resists** *ResearchWorks at the University of Washington (University of Washington)* [[paper](https://digital.lib.washington.edu/researchworks/bitstreams/94528ffe-c658-48f4-9b9d-09e2e0609129/download)]

##### 2025

- [2025] **Multi-Trigger Resists: Modeling and Simulation Results** *Journal of Photopolymer Science and Technology* [[paper](https://doi.org/10.2494/photopolymer.38.409)]
- [2025] **EUV Resists** *SPIE eBooks* [[paper](https://doi.org/10.1117/3.100387.ch5)]
- [2025] **Application and advantage of RAFT polymerization in high-resolution lithography formulation** [[paper](https://doi.org/10.1117/12.3092948)]
- [2025] **Versatile Reactive Gradient Block Copolymer System for Highly Robust Nanopatterns With Spontaneous Vertical Orientation** *Small* [[paper](https://doi.org/10.1002/smll.202508418)]
- [2025] **Bismuth-oxo Clusters for Next Generation Extreme Ultraviolet Light Photolithography** *Chemistry of Materials* [[paper](https://doi.org/10.1021/acs.chemmater.5c01797)]
- [2025] **Bismuth-oxoClusters for Next Generation Extreme UltravioletLight Photolithography** *Figshare* [[paper](https://figshare.com/articles/journal_contribution/Bismuth-oxo_Clusters_for_Next_Generation_Extreme_Ultraviolet_Light_Photolithography/30572515)]
- [2025] **Inside Cover Picture** *Chinese Journal of Chemistry* [[paper](https://doi.org/10.1002/cjoc.70419)]
- [2025] **Resist level critical dimension SEM metrology: challenges and developments for EUV photomasks** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3073153)]
- [2025] **De rol van argon ets plasma samenstelling op ultradunne extreme ultraviolet resists** *Lirias* [[paper](https://lirias.kuleuven.be/handle/20.500.12942/773550)]
- [2025] **Multibenzyl Chloride Based Molecular Resists Enabling 13 nm Half-Pitch Lithography via Self-Cross-Linking** *ACS Applied Polymer Materials* [[paper](https://doi.org/10.1021/acsapm.5c02660)]
- [2025] **Norbornene and Epoxide-Substituted Silsesquioxane Photoresists with High-Sensitivity and Stability** *ACS Nano* [[paper](https://doi.org/10.1021/acsnano.5c06472)]
- [2025] **Comprehensive characterization of contact edge roughness using elliptic Fourier descriptor** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.4.044002)]
- [2025] **Formation of dissolution-resistant top layer in EUV-CAR resist and possible impact on line edge roughness** [[paper](https://doi.org/10.1117/12.3066035)]
- [2025] **Polymer Sequence Alters Sensitivity and Resolution in Chemically Amplified Polypeptoid Photoresists** *ACS Macro Letters* [[paper](https://doi.org/10.1021/acsmacrolett.5c00320)]
- [2025] **Polymer Sequence Alters Sensitivity and Resolutionin Chemically Amplified Polypeptoid Photoresists** *Figshare* [[paper](https://figshare.com/articles/journal_contribution/Polymer_Sequence_Alters_Sensitivity_and_Resolution_in_Chemically_Amplified_Polypeptoid_Photoresists/29533899)]
- [2025] **Physical optics study of mask roughness in EUV interference lithography** [[paper](https://doi.org/10.1117/12.3061918)]
- [2025] **Dose reduction strategies for low-n PSM absorber using pupil and mask bias optimization at 0.33NA EUV lithography** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3072227)]
- [2025] **Mask performance improvement by PLDC with n-CAR** *Photomask and next-generation lithography mask technology. Conference* [[paper](https://doi.org/10.1117/12.3072195)]
- [2025] **Enhanced etch characteristics of EUV PR masked SiON through the ion beam grid pulsing technique** *Scientific Reports* [[paper](https://doi.org/10.1038/s41598-025-04632-x)]
- [2025] **Developing Chemically Amplified Multilayer Hardmask Stacks with Tunable Crosslinking for Extreme Aspect Ratio Pattern Transfer** *International Journal of Computer Applications Technology and Research* [[paper](https://doi.org/10.7753/ijcatr1207.1015)]
- [2025] **Improvement of EUV contact hole pattern rectification using novel directed self-assembly materials** [[paper](https://doi.org/10.1117/12.3051492)]
- [2025] **Enhancing the PMMA Photoresist Film via Ozone Treatment and Vapor Phase Infiltration** *ACS Applied Polymer Materials* [[paper](https://doi.org/10.1021/acsapm.5c01036)]
- [2025] **Spirobixanthene surpasses spirobifluorene as key backbone for molecular negative photoresists** *Chinese Chemical Letters* [[paper](https://doi.org/10.1016/j.cclet.2025.111343)]
- [2025] **Biocompatible Porphyrin Derivatives Electron Beam and Extreme Ultraviolet Photoresists: High Resolution and High Etch Resistance** *Advanced Materials Interfaces* [[paper](https://doi.org/10.1002/admi.202500279)]
- [2025] **Roughness improvements with new high-chi block copolymers for EUV rectification directed self-assembly** *SPIE Novel Patterning Technologies* [[paper](https://doi.org/10.1117/12.3051517)]
- [2025] **Effect of composition uniformity in the polymer chain of EUV photoresist on lithographic performance** [[paper](https://doi.org/10.1117/12.3051237)]
- [2025] **A comprehensive analysis to quantify the performance evolution of EUV photoresists** [[paper](https://doi.org/10.1117/12.3052265)]
- [2025] **Next-generation EUV photoresists-based on chain-unzipping polymers** [[paper](https://doi.org/10.1117/12.3050849)]
- [2025] **Development of a negative-tone EUV photoresist system** [[paper](https://doi.org/10.1117/12.3054476)]
- [2025] **Patterning performance of perfluoroalkyl substances (PFAS) free EUV chemically amplified resists: a step towards environmentally friendly lithographic chemicals** [[paper](https://doi.org/10.1117/12.3052050)]
- [2025] **Polymer sequence alters sensitivity and resolution in chemically-amplified polypeptoid photoresists** [[paper](https://doi.org/10.1117/12.3051105)]
- [2025] **Efficient way of reducing contaminant induced by interactions between EUV photoresist and electron beam in CD-SEM: the route to carryover free SEM metrology** [[paper](https://doi.org/10.1117/12.3047636)]
- [2025] **Evaluation of a non-PFAS and non-fluorine KrF resist used in semi-conductor manufacturing** [[paper](https://doi.org/10.1117/12.3051263)]
- [2025] **Development of an OPC compact model integrating underlayer effects in metal oxide resists** [[paper](https://doi.org/10.1117/12.3050104)]
- [2025] **High volume manufacturing innovations for metal-oxide resist patterning** [[paper](https://doi.org/10.1117/12.3051567)]
- [2025] **Functional underlayers and primers improving dose and defectivity after lithography and after etching** [[paper](https://doi.org/10.1117/12.3051711)]
- [2025] **Challenges and Innovations in Multi-Patterning Lithography for Advanced Node Technologies: Addressing Line Edge Roughness and Critical Dimension Variability** *Journal of Clinical & Biomedical Research* [[paper](https://doi.org/10.47363/jcbr/icbr2025/2025(7)9)]
- [2025] **Three-Dimensional Modeling of BEOL TDDB: Variability Specs for Sub-20 nm Half-Pitch Interconnects** *IEEE Transactions on Electron Devices* [[paper](https://doi.org/10.1109/ted.2025.3554474)]
- [2025] **Patterning exploration of 16 nm pitch metal lines using spacer-is-dielectric EUV-based self-aligned double patterning** [[paper](https://doi.org/10.1117/12.3050569)]
- [2025] **Investigating crosslinking mechanisms in metal oxide photoresists for EUV lithography: a first principles study** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3050874)]
- [2025] **Zirconium-Oxo Clusters for High-Resolution Lithography: Influence of the Organic-Ligand Coordination Mode** *CCS Chemistry* [[paper](https://doi.org/10.31635/ccschem.025.202505425)]
- [2025] **New insights into high electron affinity photoacid generators and their impact on EUV chemically amplified resist performance** *Advances in Patterning Materials and Processes* [[paper](https://doi.org/10.1117/12.3051514)]
- [2025] **Pupil optimization of EUV low-n attenuated phase shift mask for improvement of random contact hole patterning proceedings** *SPIE Optical and EUV Nanolithography* [[paper](https://doi.org/10.1117/12.3050373)]
- [2025] **High-NA EUV defectivity inspection: overview and challenges** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3051293)]
- [2025] **Effect of pattern transfer process on roughness of block copolymer patterns from directed self-assembly** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.013002)]
- [2025] **Nonchemically‐Amplified Molecular Resists Based on Calixarene Derivatives Enabling 14 nm Half‐Pitch Nanolithography** *Chinese Journal of Chemistry* [[paper](https://doi.org/10.1002/cjoc.202500041)]
- [2025] **PAG distribution in EUV photoresist and underlayer by hybrid x-ray reflectivity and x-ray standing wave approach** [[paper](https://doi.org/10.1117/12.3050689)]
- [2025] **Exploration of UPE membrane technology in point-of-use EUV CAR photoresist filtration** [[paper](https://doi.org/10.1117/12.3051101)]
- [2025] **Novel PAG bound polymers for high resolution EUV applications** [[paper](https://doi.org/10.1117/12.3050504)]
- [2025] **Innovative approach for roughness characterization of arbitrary polygons** [[paper](https://doi.org/10.1117/12.3049944)]
- [2025] **Isolating the Role of Photoionization for Copolymer Present in Extreme Ultraviolet Photoresists by Gas Phase Electron–Ion Coincidence Experiments** *ACS Applied Polymer Materials* [[paper](https://doi.org/10.1021/acsapm.4c03223)]
- [2025] **Advanced Photoresist Materials for Microsystems** *Springer series in advanced microelectronics* [[paper](https://doi.org/10.1007/978-981-95-1606-3_4)]
- [2025] **π-conjugated and inorganic materials for bottom-up self-assembly and top-down lithographic fabrication of nanostructures** *UVic’s Research and Learning Repository (University of Victoria)* [[paper](https://dspace.library.uvic.ca/items/557b6527-66bd-490d-85d0-1c553bf8fb6c/request-a-copy?bitstream=3287b917-87da-4a3c-992d-a4853b6ab170)]
- [2025] **PFAS-FREE NON-IONIC PHOTOACID GENERATORS FOR SEMICONDUCTOR LITHOGRAPHY** *eCommons (Cornell University)* [[paper](https://ecommons.cornell.edu/items/84fd4ecb-dc09-40f3-9b1f-e5ee029e1760/request-a-copy?bitstream=5d57f880-f6b0-4b46-a852-0ee8dce2b86a)]
- [2025] **CGMD for Full Screen Semiconductor Process Simulation** *eCommons (Cornell University)* [[paper](https://www.proquest.com/legacydocview/dissnum/32166782)]

##### 2024

- [2024] **Absorption‐coefficient calculation of short‐wavelength photoresist materials: From EUV to BEUV and water window X‐ray** *Smart Molecules* [[paper](https://doi.org/10.1002/smo.20240043)]
- [2024] **EUV dose reduction for pitch 28nm line-space** [[paper](https://doi.org/10.1117/12.3034646)]
- [2024] **BEFORCE: a pathway to unravel metal oxide resist (MOR) reactions upon EUV exposure, bake, and environment** [[paper](https://doi.org/10.1117/12.3034708)]
- [2024] **Mask performance improvement by pixel level dose correction** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3034611)]
- [2024] **Requirements and strategies of High-NA EUV mask using MBMW** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3034574)]
- [2024] **Study of high contrast PCAR for lithographic performance improvement on EUV blanks** [[paper](https://doi.org/10.1117/12.3037191)]
- [2024] **Understanding molecular weight effects in polymer photoresists and how variations in molecular weight can affect dissolution rates** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://dx.doi.org/10.1117/12.3035361)]
- [2024] **The challenges and limits to patterning using EUV lithography** [[paper](https://dx.doi.org/10.1117/12.3029169)]
- [2024] **Solubility Change Behavior of Fluoroalkyl Ether-Tagged Dendritic Hexaphenol under Extreme UV Exposure** *ACS Omega* [[paper](https://doi.org/10.1021/acsomega.4c05535)]
- [2024] **Make a core engine ready to empower high quality multi-beam mask writer for N2 node and beyond** [[paper](https://doi.org/10.1117/12.3032467)]
- [2024] **Nonchemically amplified molecular resist based on multi-sulfonium modified triptycene for electron beam and extreme ultraviolet lithography** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.23.3.034601)]
- [2024] **Aqueous Developable and CO <sub>2</sub> ‐Sourced Chemical Amplification Photoresist with High Performance** *Angewandte Chemie International Edition* [[paper](https://doi.org/10.1002/anie.202401850)]
- [2024] **Aqueous Developable and CO<sub>2</sub>‐Sourced Chemical Amplification Photoresist with High Performance** *Angewandte Chemie* [[paper](https://doi.org/10.1002/ange.202401850)]
- [2024] **Tin-oxo nanoclusters for extreme ultraviolet photoresists: Effects of ligands, counterions, and doping** *The Journal of Chemical Physics* [[paper](https://doi.org/10.1063/5.0200630)]
- [2024] **Impact of increasing EUV absorption of CAR polymers on lithographic performance** [[paper](https://doi.org/10.1117/12.3010961)]
- [2024] **Controlling chemical segregation in EUV resists by varying viscosity and evaporation rate during the spin coating process** [[paper](https://doi.org/10.1117/12.3010930)]
- [2024] **Actinic photoemission spectroscopy of litho materials using a table-top ultrafast EUV source** [[paper](https://doi.org/10.1117/12.3010751)]
- [2024] **An update on the improvement in optimization of point-of-use filtration of metal oxide photoresists** [[paper](https://doi.org/10.1117/12.3009767)]
- [2024] **Advanced EUV CAR small molecule compounds design and its impact to etch performance** [[paper](https://doi.org/10.1117/12.3010931)]
- [2024] **Feasibility study of a positive tone organometal chemically amplified resist for high-resolution EUV single patterning** [[paper](https://dx.doi.org/10.1117/12.3010724)]
- [2024] **Updated UPE filter design for point-of-use EUV CAR photoresist filtration for defect improvement** [[paper](https://dx.doi.org/10.1117/12.3009768)]
- [2024] **Development of high contrast EUV photoresist for narrow pitch C/H patterning** [[paper](https://doi.org/10.1117/12.3009393)]
- [2024] **Single mask solution to pattern DRAM LILP layer at 42nm pitch using EUV CAR photoresist** [[paper](https://doi.org/10.1117/12.3011854)]
- [2024] **The interface study of photoresist/underlayer using hybrid x-ray reflectivity and x-ray standing wave approach** [[paper](https://dx.doi.org/10.1117/12.3010917)]
- [2024] **Sub-Nanometer Line Edge Roughness in Helium-ion Lithography** *Research Square* [[paper](https://dx.doi.org/10.21203/rs.3.rs-4252959/v1)]
- [2024] **EUV lithography patterning using multi-trigger resist** [[paper](https://dx.doi.org/10.1117/12.3010963)]
- [2024] **Vertically tailored hybrid multilayer EUV photoresist with vertical molecular wire structure** [[paper](https://doi.org/10.1117/12.3009753)]
- [2024] **The importance of less damaged and surface sensitive metrology to identify true EUV process monitoring** [[paper](https://doi.org/10.1117/12.3012913)]
- [2024] **EUV patterned gate variation reduction in next generation transistor architectures** [[paper](https://doi.org/10.1117/12.3012023)]
- [2024] **Characterization of chemical/structural information of latent image via critical-dimension resonant soft x-ray scattering** [[paper](https://doi.org/10.1117/12.3010967)]
- [2024] **Novel spin-on overcoat materials for EUV photoresist enhancement** *Advances in Patterning Materials and Processes* [[paper](https://dx.doi.org/10.1117/12.3010862)]
- [2024] **Practical LWR sampling approaches for advanced patterning** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3010906)]
- [2024] **Incorporating iodine into polypeptoid chemically-amplified resists for improved EUV sensitivity** [[paper](https://dx.doi.org/10.1117/12.3012454)]
- [2024] **Surface hardening of chemical amplified resist (CAR) type extreme ultraviolet (EUV) photoresist by CS2 plasma for highly selective and low damage patterning** [[paper](https://doi.org/10.1117/12.3009948)]
- [2024] **Effect of Free Radicals on Irradiation Chemistry of a Double-Coordination Organotin (Sn <sub>4</sub> ) Photoresist by Adjusting Alkyl Ligands** *CCS Chemistry* [[paper](https://doi.org/10.31635/ccschem.023.202303616)]
- [2024] **极紫外光刻的随机性问题及其研究进展** *Chinese Journal of Lasers* [[paper](https://doi.org/10.3788/cjl231499)]

##### 2023

- [2023] **Photosensitized Chemically Amplified Resist (Pscar) For Extreme Ultraviolet Lithography (Euvl)** [[paper](https://doi.org/10.54014/84eq-y032)]
- [2023] **Advancements in EUV photoresists for high-NA lithography** [[paper](https://doi.org/10.1117/12.2686250)]
- [2023] **Comparison of photoresist sensitivity between KrF, EB, and EUV exposure** [[paper](https://doi.org/10.1117/12.2691211)]
- [2023] **Functional underlayers for dose reduction and collapse mitigation in EUV lithography: a factorial analysis** [[paper](https://dx.doi.org/10.1117/12.2687546)]
- [2023] **Sequence-defined polypeptoids as DUV and EUV chemically amplified resists** [[paper](https://dx.doi.org/10.1117/12.2688477)]
- [2023] **Study of cross-linking influence on lithographic performance for EB resist** [[paper](https://dx.doi.org/10.1117/12.2685746)]
- [2023] **Rigorous 3D probabilistic computational lithography and chip-level inspection for EUV stochastic failure detection** [[paper](https://doi.org/10.1117/12.2687373)]
- [2023] **Nanoscale chemical metrology on latent EUV resist images** [[paper](https://dx.doi.org/10.1117/12.2686908)]
- [2023] **Emergence of next generation EUV optics: status, outlook and future** [[paper](https://dx.doi.org/10.1117/12.2673952)]
- [2023] **Deep learning denoiser assisted roughness measurements extraction from thin resists with low signal-to-noise-ratio (SNR) SEM Images: analysis with SMILE** [[paper](https://doi.org/10.1117/12.2687639)]
- [2023] **Efficient metrology for edge placement error and process window characterization using design for inspection methodology** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.22.4.041602)]
- [2023] **Study of EB resist dissolution contrast and chemical blur impact on the ultimate resolution** [[paper](https://dx.doi.org/10.1117/12.2685159)]
- [2023] **Nonchemically Amplified Molecular Resists Based on Sulfonium-Functionalized Sulfone Derivatives for Sub-13 nm Nanolithography** *ACS Applied Nano Materials* [[paper](https://doi.org/10.1021/acsanm.3c03900)]

[⬆ Back to top](#paper-list)

#### DUV Lithography

##### 2026

- [2026] **Immersion lithography process tuning for line edge roughness optimization: photonic waveguides applications** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3111239)]

##### 2025

- [2025] **Deep-Ultraviolet Beam Homogenizers: Phase-Modulated Metalens vs. Space-Modulated Chromium Thin-Film** *Photonics* [[paper](https://doi.org/10.3390/photonics12121192)]
- [2025] **Improvement of LWR/LER in ArFi lithography by optimization of resist formulation and laser E95** *SPIE Optical and EUV Nanolithography* [[paper](https://doi.org/10.1117/12.3050375)]
- [2025] **Define a measurement standard to monitor local variabilities of immersion lithography baseline for photonic devices** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3051034)]

##### 2024

- [2024] **基于飞秒激光直写技术的金属图案化研究（特邀）** *Chinese Journal of Lasers* [[paper](https://doi.org/10.3788/cjl231489)]

[⬆ Back to top](#paper-list)

#### Multi-Patterning

##### 2025

- [2025] **Faraday Lithography** *Nano Letters* [[paper](https://doi.org/10.1021/acs.nanolett.5c00563)]

[⬆ Back to top](#paper-list)

#### Nanoimprint Lithography

##### 2024

- [2024] **Recent progress in NIL system development and applications** [[paper](https://doi.org/10.1117/12.3030825)]

[⬆ Back to top](#paper-list)

#### General

##### 2026

- [2026] **Parallel stochastic reaction–diffusion simulation of post-exposure bake in chemically amplified resists: a GPU-based time-driven method** *Journal of Micro/Nanopatterning, Materials, and Metrology* [[paper](https://doi.org/10.1117/1.jmm.26.1.011209)]
- [2026] **Improving the laser-induced damage threshold of dielectric pulse compression gratings for fusion laser systems** *SPIE Laser Damage Symposium: Laser-Induced Damage in Optical Materials* [[paper](https://doi.org/10.1117/12.3121929)]
- [2026] **Molecular-Layer-Deposited Alucone Films as High-Resolution Dry Resists by Helium Ion Beam Lithography** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.6c21872)]
- [2026] **Minimizing line/space pattern defects and roughness of indium nitrate resists through environmental control** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.26.1.011202)]
- [2026] **Coordinating Photoacid Generators Enable Site-Defined Metal–Oxo Cluster Lithography** *ACS Nano* [[paper](https://doi.org/10.1021/acsnano.6c17157)]
- [2026] **Factors influencing the determination of molecular weight and its distribution of KrF photoresist resin by GPC** *International Conference on New Materials, Machinery, and Vehicle Engineering (NMMVE)* [[paper](https://doi.org/10.1117/12.3133879)]
- [2026] **Wafer-Scale Route to Quantum-Sensitive Graphene: Making Every CVD Graphene Surface an Ultrasensitive Quantum Sensor Without Cleaning or Nanostructuring** [[paper](https://arxiv.org/abs/2611.36273)]
- [2026] **Application of a new mask CD metrology approach to advanced DRAM scaling** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3117044)]
- [2026] **Photoresist-Free Lithography via Light-Induced Redox Patterning of Oxide Thin Films** [[paper](https://arxiv.org/abs/2609.22810)]
- [2026] **Nonionic Iminosulfonate Photoacid Generators for Photolithography: Synthesis, Properties, and Application in Positive Photoresists** *ChemistrySelect* [[paper](https://doi.org/10.1002/slct.74273)]
- [2026] **Photoresists for Miniaturization of Semiconductor Devices** *Springer eBooks* [[paper](https://doi.org/10.1007/978-981-92-0100-6_11)]
- [2026] **Hybrid HSQ Resist-Mask Lithography for Ultra-Low Line Edge Roughness 150-mm InP Wafer Scale Up** *IEEE Transactions on Semiconductor Manufacturing* [[paper](https://doi.org/10.1109/tsm.2026.3727003)]
- [2026] **Improvement of nanoscale line-edge roughness by conformal deposition** *Journal of Micromechanics and Microengineering* [[paper](https://doi.org/10.1088/1361-6439/ae8b88)]
- [2026] **Cycloalkyl Ligand-Engineered Zirconium–Oxo Clusters for Sub-9 nm Electron Beam Lithography with Ultralow Line Edge Roughness** *Journal of the American Chemical Society* [[paper](https://doi.org/10.1021/jacs.6c03438)]
- [2026] **Cycloalkyl Ligand-EngineeredZirconium–OxoClusters for Sub‑9 nm Electron Beam Lithography with UltralowLine Edge Roughness** *Figshare* [[paper](https://figshare.com/articles/journal_contribution/Cycloalkyl_Ligand-Engineered_Zirconium_Oxo_Clusters_for_Sub_9_nm_Electron_Beam_Lithography_with_Ultralow_Line_Edge_Roughness/32736364)]
- [2026] **Dry Development of Dry Coated Sn‐Based Inorganic Resist for Defect‐Suppressed and High‐Resolution Patterning Process** *Small Methods* [[paper](https://doi.org/10.1002/smtd.70794)]
- [2026] **Polarity‐engineered Sn‐Ti cluster photoresists for sub‐10‐nm high‐resolution lithography** *Smart Molecules* [[paper](https://doi.org/10.1002/smo2.70061)]
- [2026] **EngineeringAssembly Kinetics and Line Roughness inSolvent Vapor-Annealed Block Copolymer/Homopolymer Blends** *Langmuir* [[paper](https://doi.org/10.1021/acs.langmuir.6c00489)]
- [2026] **Atomic InOx motif-mediated cross-linking in PMMA via sequential infiltration synthesis for negative-tone lithography** *Applied Surface Science Advances* [[paper](https://doi.org/10.1016/j.apsadv.2026.101003)]
- [2026] **Optimization of Resist Performance in Deep UV Lithography for Sub-10 nm Feature Fabrication** *Lecture notes in networks and systems* [[paper](https://doi.org/10.1007/978-981-95-3309-1_27)]
- [2026] **Direct Laser Writing of Ferromagnetic Nickel Utilizing the Principle of Sensitized Triplet-Triplet Annihilation Upconversion** [[paper](https://arxiv.org/abs/2603.09871)]
- [2026] **Single-exposure holographic lithography of ultra-high aspect-ratio microstructures** [[paper](https://arxiv.org/abs/2602.11508)]
- [2026] **Reference-Free Quantitative Mass Spectrometry Enables Sequencing of Resist Copolymers and Reveals Sequence-Dependent Deprotection Sensitivity** *Macromolecules* [[paper](https://doi.org/10.1021/acs.macromol.5c03032)]
- [2026] **Transverse Photoresistivity from Photothermal Current Deflection in Metal Films** [[paper](https://arxiv.org/abs/2601.02340)]
- [2026] **Sustainable Materials Discovery in the Era of Artificial Intelligence** [[paper](https://arxiv.org/abs/2601.21527)]
- [2026] **Tunable Positive/Negative Tone Switching in Sn-Based Extreme Ultraviolet Lithography Dry Resists: Mechanism and Sub-7 nm Patterning.** *MED* [[paper](https://doi.org/10.1021/acsami.6c17078)]
- [2026] **Mitigating X-ray-Induced Damage in CD-SAXS Metrology of EUV Resists.** *MED* [[paper](https://doi.org/10.1021/acsami.6c15289)]
- [2026] **Synthesis, Characterization, and Electron-Beam Lithography of Tetakis(Triphenylstannyl) Orthosilicate and Tetrakis(Triacetoxystannyl) Orthosilicate for the Development of Inorganic Molecular EUV Resists.** *MED* [[paper](https://doi.org/10.1021/acs.inorgchem.6c00250)]
- [2026] **Competing Sn-O and Sn-C Bond Cleavage Pathways Control Cross-Linking in Tin-Oxo Clusters.** *MED* [[paper](https://doi.org/10.1021/acs.jpclett.6c01438)]
- [2026] **Dielectric Modulation of Ionization Energetics in Organotin Extreme Ultraviolet Photoresists.** *MED* [[paper](https://doi.org/10.1021/acsami.6c05410)]
- [2026] **Development and performance of a university-scale extreme ultraviolet (EUV) lithography source.** *MED* [[paper](https://doi.org/10.1063/5.0314577)]
- [2026] **Irradiation-Source-Dependent Tone Conversion in Dry-Deposited Halogenated Amorphous Zeolitic Imidazolate Framework Resistsfor Electron-Beam and Extreme Ultraviolet Lithography.** *MED* [[paper](https://doi.org/10.1021/acsami.6c16414)]
- [2026] **Comparative study of the negative resists AR-N 7520 and ma-N 2410 in electron beam lithography** *AIP conference proceedings* [[paper](https://doi.org/10.1063/5.0327396)]
- [2026] **A 3D energy deposition model guided by resist activation energy for helium ion beam lithography at its resolution limits** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/ae376c)]

##### 2025

- [2025] **Strategies for Managing Charge in Electron-Beam Lithography on Glass** *Photonics* [[paper](https://doi.org/10.3390/photonics13010043)]
- [2025] **Measurement methods for curvilinear patterns and application in lithography process development for silicon photonics** *International Workshop on Advanced Patterning Solutions (IWAPS)* [[paper](https://doi.org/10.1117/12.3095592)]
- [2025] **Analysis of the Causes of the LER Effect and Methods for Reducing Its Magnitude** *Russian Microelectronics* [[paper](https://doi.org/10.1134/s1063739725601651)]
- [2025] **Impact of Line Edge Roughness on Device Performance: A Review** [[paper](https://doi.org/10.1115/imece2025-167155)]
- [2025] **Comparative simulation analysis of displacement Talbot lithography and projection lithography for high-resolution periodic patterning** [[paper](https://doi.org/10.1117/12.3071500)]
- [2025] **Patterning perovskite colour converters for AR/VR microdisplays** [[paper](https://arxiv.org/abs/2511.22182)]
- [2025] **Impact of Oxygen Plasma Surface Treatment on Photoresist Adhesion in BaTiO3-Based Photonic Device Fabrication** [[paper](https://arxiv.org/abs/2511.00349)]
- [2025] **Direct Photochemical Patterning of Lithium Niobate Thin Films for Scalable Nonlinear Optical Metasurfaces** [[paper](https://arxiv.org/abs/2511.12357)]
- [2025] **Photocatalytic TiO2 surface combined with lithography defined area-selective deposition of Ru: Selectivity and defect formation mechanisms** *Surfaces and Interfaces* [[paper](https://doi.org/10.1016/j.surfin.2025.108196)]
- [2025] **Dissolution of Polypeptoids Photoresists Based on Critical Ionization Theory** *San José State University ScholarWorks (San Jose State University)* [[paper](https://doi.org/10.31979/etd.ttbj-szbv)]
- [2025] **Distribution measurement of line edge roughness using a noise correction based on height–height correlation function** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.4.044001)]
- [2025] **An effective method for low-contrast high-noise lithography SEM image contour extraction** [[paper](https://doi.org/10.1109/asicon66040.2025.11325917)]
- [2025] **Pioneering Carboxylated Zirconium Oxo Cluster Resist for Precision Nanoscale Patterning** *Advanced Materials Technologies* [[paper](https://doi.org/10.1002/admt.202501547)]
- [2025] **2.34 kV \b{eta}-Ga2O3 Vertical Trench RESURF Schottky Barrier Diode with sub-micron fin width** [[paper](https://arxiv.org/abs/2509.21857)]
- [2025] **Etching-free dual-lift-off for direct patterning of epitaxial oxide thin films** [[paper](https://arxiv.org/abs/2509.02618)]
- [2025] **Evaluation of HSQ resist Medusa 84 SiH regarding suitability for various process windows** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3066045)]
- [2025] **Real time observation of glass-like carbon formation from SU-8 using X-ray and ultraviolet photoelectron spectroscopy** [[paper](https://arxiv.org/abs/2507.14053)]
- [2025] **Fabrication of airbridges with gradient exposure** [[paper](https://arxiv.org/abs/2506.14565)]
- [2025] **AI-powered end-to-end product lifecycle: UX-centric human-in-the-loop system boosting reviewer productivity by 82% and accelerating decision-making via real-time anomaly detection and data refinement with GPU-accelerated computer vision, edge computing, and scalable cloud** [[paper](https://doi.org/10.1117/12.3052252)]
- [2025] **Unraveling the Reaction Mechanisms in a Chemically Amplified EUV Photoresist from a Combined Theoretical and Experimental Approach** [[paper](https://arxiv.org/abs/2505.07346)]
- [2025] **Reducing line edge roughness of laser heat-mode direct writing lithography using AOD scanning method** *Optics Communications* [[paper](https://doi.org/10.1016/j.optcom.2025.131823)]
- [2025] **Synergistic Enhancement Effects of Heterogeneous Isomorphism Clusters in Response to Irradiation: Sub-10 nm Nanolithography and Nanoscale Etching Transfer** *Nano Letters* [[paper](https://doi.org/10.1021/acs.nanolett.5c00583)]
- [2025] **Scalable High-Precision Microfabrication on Various Lithography-Incompatible Substrates and Materials Enabled by Wafer-Scale Transfer Lithography of Commercial Photoresists** [[paper](https://arxiv.org/abs/2504.15078)]
- [2025] **LER distribution measurement using HHCF-based noise correction** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3051341)]
- [2025] **Enhanced Lithography Performance with Imino/Imido Benzenesulfonate Photoacid Generator‐Bound Polymer Resists** *Small* [[paper](https://doi.org/10.1002/smll.202412297)]
- [2025] **Manipulate intrinsic light-matter interaction with bound state in the continuum in van der Waals metasurfaces by artificial etching** [[paper](https://arxiv.org/abs/2503.03694)]
- [2025] **Time-resolved radiative recombination in black silicon** [[paper](https://arxiv.org/abs/2503.12120)]
- [2025] **Line edge roughness of indium nitrate hydrate resist determined from electron beam lithography line-space patterns** [[paper](https://doi.org/10.1117/12.3051520)]
- [2025] **Enhancing Performance of Cross-Linking Negative-Tone Chemically Amplified Photoresists by Controlling Interfacial Interactions via Molecular Hydrophilicity Adjustment** *Chemistry of Materials* [[paper](https://doi.org/10.1021/acs.chemmater.4c03166)]
- [2025] **Impact of distributed Bragg reflectors on the intrinsic detection efficiency of superconducting nanowire single-photon detectors** *Superconductivity* [[paper](https://doi.org/10.1016/j.supcon.2025.100152)]
- [2025] **Study on modeling of resist heating effect correction in multi-beam mask writers** *SPIE Novel Patterning Technologies* [[paper](https://doi.org/10.1117/12.3050107)]

##### 2024

- [2024] **Constant period line gratings as a metric for patterning fidelity in electron beam lithography** *Journal of Vacuum Science & Technology B Nanotechnology and Microelectronics Materials Processing Measurement and Phenomena* [[paper](https://doi.org/10.1116/6.0003958)]
- [2024] **Polymerizable Nonionic Perfluorinated Photoacid Generators for High‐Resolution Lithography** *Small Methods* [[paper](https://doi.org/10.1002/smtd.202400112)]
- [2024] **Effect of Cl<sub>2</sub> Radical on Dry Development of Spin-Coated Metal Oxide Resist** *ACS Applied Materials & Interfaces* [[paper](https://doi.org/10.1021/acsami.4c10523)]
- [2024] **A Comparison of the Spatial Statistics of Random and Defined-Sequence Photoresist Films** [[paper](https://arxiv.org/abs/2409.15358)]
- [2024] **Operando Ultrafast Damage-free Diffraction-Enhanced X-ray Absorption Spectroscopy for Chemical Reactivity of Polymer in Solvents** [[paper](https://arxiv.org/abs/2410.00268)]
- [2024] **A Review of Literature on Memory Structures** *Wiley eBooks* [[paper](https://dx.doi.org/10.1002/9781394253975.ch9)]
- [2024] **Fabrication of low-loss lithium niobate on insulator waveguides on the wafer scale** [[paper](https://arxiv.org/abs/2407.09208)]
- [2024] **III-V Nanotexturing for Improved Light Trapping and Reduced Costs** *Conference record of the IEEE Photovoltaic Specialists Conference* [[paper](https://doi.org/10.1109/pvsc57443.2024.10749322)]
- [2024] **Photoemission Spectroscopy on photoresist materials: A protocol for analysis of radiation sensitive materials** [[paper](https://arxiv.org/abs/2406.05148)]
- [2024] **A Photoinitiator-Grafted Photoresist for Direct In Situ Lithography of Perovskite Quantum Dots** *ACS Applied Nano Materials* [[paper](https://doi.org/10.1021/acsanm.3c06297)]
- [2024] **A novel non-chemically amplified resist based on polystyrene-iodonium derivatives for electron beam lithography** *Nanotechnology* [[paper](https://doi.org/10.1088/1361-6528/ad3c4c)]
- [2024] **Mitigating waveguide loss in Ge–Sb–Se chalcogenide glass photonics** *Journal of Physics D Applied Physics* [[paper](https://doi.org/10.1088/1361-6463/ad43f5)]
- [2024] **Interlayer 3D-EPE analysis using contour distance from design with high landing energy SEM imaging on advanced logic devices** *Metrology, Inspection, and Process Control XXXVI* [[paper](https://doi.org/10.1117/12.3010831)]
- [2024] **7.4 nm linewidth Pt nanowires by electron-beam lithography using non-chemically amplified positive-tone resist and post-exposure bake** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ad369e)]
- [2024] **Line-edge-roughness characterization of photomask patterns and lithography-printed patterns** *Precision Engineering* [[paper](https://doi.org/10.1016/j.precisioneng.2024.02.006)]
- [2024] **Photoresist process simulation to study line edge roughness** [[paper](https://doi.org/10.1117/12.3010734)]
- [2024] **The resolution enhancement lithography assisted by chemical shrink based on KrF lithography technology** [[paper](https://dx.doi.org/10.1117/12.3010606)]
- [2024] **Enhancement of the Environmental Stability of Perovskite Thin Films via PMMA and AZ5214-Photoresist Coatings** [[paper](https://arxiv.org/abs/2402.16177)]
- [2024] **Roll-to-roll tomographic volumetric additive manufacturing** [[paper](https://arxiv.org/abs/2402.10955)]
- [2024] **Improvements in patterning quality and fidelity in plasmonic lithography incorporating optical proximity correction** *Optics & Laser Technology* [[paper](https://doi.org/10.1016/j.optlastec.2024.110653)]
- [2024] **Multi‐ and Gray‐Scale Thermal Lithography of Silk Fibroin as Water‐Developable Resist for Micro and Nanofabrication** *Advanced Science* [[paper](https://doi.org/10.1002/advs.202303518)]
- [2024] **Grayscale control of local magnetic properties with direct-write laser annealing** [[paper](https://arxiv.org/abs/2401.09314)]
- [2024] **Angle-Resolved XPS Depth Profiling for Extreme Ultraviolet (EUV) Lithography Optics Research – Monoatomic vs Cluster Ion Source** *TNO Repository* [[paper](https://api.openalex.org/works/W7132476863)]
- [2024] **基于相变薄膜高分辨激光直写光刻研究进展（特邀）** *Chinese Journal of Lasers* [[paper](https://doi.org/10.3788/cjl240577)]

##### 2023

- [2023] **Quantifying the performances of SU-8 microfluidic devices: high liquid water tightness, long-term stability, and vacuum compatibility** [[paper](https://arxiv.org/abs/2310.06472)]

##### 2020

- [2020] **High-NA EUV lithography optics becomes reality** *SPIE Conference on Extreme Ultraviolet (EUV) Lithography* [[paper](https://doi.org/10.1117/12.2543308)]

##### 2019

- [2019] **Advancing EUV lithography optics (Conference Presentation)** *International Conference on Extreme Ultraviolet Lithography* [[paper](https://doi.org/10.1117/12.2538927)]

##### 2015

- [2015] **EUV lithography optics for sub-9nm resolution** *Proceedings of SPIE, the International Society for Optical Engineering/Proceedings of SPIE* [[paper](https://doi.org/10.1117/12.2175488)]
- [2015] **Anamorphic high-NA EUV lithography optics** *Proceedings of SPIE, the International Society for Optical Engineering/Proceedings of SPIE* [[paper](https://doi.org/10.1117/12.2196393)]
- [2015] **Imaging performance of EUV lithography optics configuration for sub-9nm resolution** *Proceedings of SPIE, the International Society for Optical Engineering/Proceedings of SPIE* [[paper](https://doi.org/10.1117/12.2175658)]

##### 2012

- [2012] **BMBF Project for New Chip Fabrication Technology: Carl Zeiss delivers the first EUV lithography optics** *Optik & Photonik* [[paper](https://doi.org/10.1002/opph.201290113)]

##### 2010

- [2010] **EUV Lithography optics contamination and lifetime studies** *Bulletin of the Russian Academy of Sciences Physics* [[paper](https://doi.org/10.3103/s1062873810010089)]

##### 2007

- [2007] **High-Precision Multilayer Coatings and Reflectometry for EUV Lithography Optics** *AIP conference proceedings* [[paper](https://doi.org/10.1063/1.2436345)]

##### 2005

- [2005] **Use of nanocrystalline ceria in EUV lithography optics polishing** *Optifab* [[paper](https://doi.org/10.1117/12.606313)]

##### 2002

- [2002] **The use of undulator radiation for atto-wavelength interferometry of EUV lithography optics** *IEEE Lasers and Electro-Optics Society Annual Meeting (LEOS)* [[paper](https://doi.org/10.1109/leos.1997.630505)]
- [2002] **Optics for EUV lithography** *International Microprocesses and Nanotechnology Conference (MNC)* [[paper](https://doi.org/10.1109/imnc.2000.872750)]

##### 1998

- [1998] **Fabrication and testing of optics for EUV projection lithography** *Proceedings of SPIE, the International Society for Optical Engineering/Proceedings of SPIE* [[paper](https://doi.org/10.1117/12.309619)]

[⬆ Back to top](#paper-list)

### Market & Economics

#### EUV Lithography

##### 2025

- [2025] **Equity research report ASML holding N.V. - powering the next era of microchips** *New University of Lisbon's Repository (New University of Lisbon)* [[paper](https://hdl.handle.net/10362/187457)]

[⬆ Back to top](#paper-list)

### Surveys & Reviews

#### EUV Lithography

##### 2026

- [2026] **Low-Power Digital Circuits Architectures Based on GAA FETs for AI and ML Applications: A Review of Trends and Perspectives** *IEEE International Conference of Electron Devices Society Kolkata Chapter (EDKCON)* [[paper](https://doi.org/10.1109/edkcon70011.2026.11840319)]
- [2026] **AIMS AutoAnalysis: the highly utilized standard for automated defect review on aerial images** *European Mask and Lithography Conference (EMLC)* [[paper](https://doi.org/10.1117/12.3114536)]
- [2026] **Managing DCA Architectural Violations in Large-Scale Industrial Software** *Lecture notes in computer science* [[paper](https://doi.org/10.1007/978-3-032-39236-7_28)]
- [2026] **Contour-based metrology and feature classification of curvilinear EUV mask patterns for 0.55-NA lithography** *SPIE Photomask Technology Conference* [[paper](https://doi.org/10.1117/12.3125648)]
- [2026] **Mask-side Hyper-NA Fourier-Ptychographic EUV photomask imaging** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.25.4.041802)]
- [2026] **Nano-precision controllable manufacturing technology of fused silica for high-performance photonic and laser optical systems** *Optical and Quantum Electronics* [[paper](https://doi.org/10.1007/s11082-026-09043-4)]
- [2026] **The Evolution, Challenges, and Cutting-Edge Breakthroughs in Wafer Lithography Technology** *MATEC Web of Conferences* [[paper](https://doi.org/10.1051/matecconf/202642404016)]
- [2026] **In-situ non-thermal plasma cleaning for large-aperture optics: Mechanisms, challenges, and applications** *Surfaces and Interfaces* [[paper](https://doi.org/10.1016/j.surfin.2026.110300)]
- [2026] **Resists in modern lithography: from deep ultraviolet to X-rays** *Russian Chemical Reviews* [[paper](https://doi.org/10.59761/rcr5199)]
- [2026] **Beyond Resolution: Recent Progress and Industrial Challenges of Nanoimprint Lithography for Advanced Semiconductor Manufacturing** *X-Disciplinarity* [[paper](https://doi.org/10.63174/xdi.nzlb4235)]
- [2026] **Mechanisms of Film-Formation-Related Defects in EUV Photoresists for Sub-3 nm Nodes and Synergistic Materials–Process–Intelligence Co-Optimization** *Micromachines* [[paper](https://doi.org/10.3390/mi17070864)]
- [2026] **Standing-Wave X-ray Photoemission Spectroscopy (SW-XPS): A Methodological Overview for Non-Destructive Depth Characterization of Buried Interfaces †** *Photochemistry and Spectroscopy* [[paper](https://doi.org/10.53941/ps.2026.100020)]
- [2026] **Flow physics and modeling in extreme ultraviolet sources** *National Science Review* [[paper](https://doi.org/10.1093/nsr/nwag298)]
- [2026] **Future Directions in Semiconductor Processing: Scaling, Integration, and the Sustainability Imperative** *Applied Engineering, Innovation, and Technology* [[paper](https://doi.org/10.62777/aeit.v3i1.97)]
- [2026] **Recent Progress of Nonchemically‐Amplified Resists for High‐Resolution Lithography <sup>†</sup>** *Chinese Journal of Chemistry* [[paper](https://doi.org/10.1002/cjoc.70573)]
- [2026] **Computational lithography to overcome the challenges in memory devices** [[paper](https://doi.org/10.1117/12.3091590)]
- [2026] **Interface formation and optical design of EUV reflective multilayer mirrors** *Japanese Journal of Applied Physics* [[paper](https://doi.org/10.35848/1347-4065/ae4686)]
- [2026] **Vacuum-processed hybrid resists for advanced lithography: molecular layer deposition and sequential infiltration synthesis** *Nanoscale* [[paper](https://doi.org/10.1039/d5nr04721h)]
- [2026] **Recent efforts of vapour-phase strategies for EUV resist toward high- and hyper-NA extreme ultraviolet lithography** *Chemical Science* [[paper](https://doi.org/10.1039/d6sc02112c)]
- [2026] **Binary pseudo-random array standard for extreme ultraviolet lithography tool characterization** *Optical Engineering* [[paper](https://doi.org/10.1117/1.oe.65.1.014102)]
- [2026] **ADVANCED NANOMATERIALS FOR SEMICONDUCTOR DEVICES** [[paper](https://doi.org/10.64060/978-627-7898-01-4-2)]

##### 2025

- [2025] **Navigating the research landscape for hyper-NA EUV lithography and future patterning technologies** [[paper](https://doi.org/10.1117/12.3074981)]
- [2025] **Development of pellicle manufacturing technology for high-power EUV lithography** [[paper](https://doi.org/10.1117/12.3073457)]
- [2025] **Defectivity-aware EUV process window characterization for monolithic complementary FET HAR and 3D patterning** [[paper](https://doi.org/10.1117/12.3071887)]
- [2025] **On-Chip Extreme Ultraviolet Generation via Nanophotonic Field Enhancement** *Zenodo (CERN European Organization for Nuclear Research)* [[paper](https://doi.org/10.5281/zenodo.17751235)]
- [2025] **Gate-All-Around Transistors at 3nm: Device Physics, Fabrication Challenges, and Beyond FinFET Scaling** [[paper](https://doi.org/10.58445/rars.3111)]
- [2025] **Research on Fundamental Principles and Performance Optimization Strategies in Lithography Technology** *Applied and Computational Engineering* [[paper](https://doi.org/10.54254/2755-2721/2026.ka26665)]
- [2025] **Review for "Advances in Metal-based Photoresist Materials for EUV Lithography and Lithographic Mechanisms"** [[paper](https://doi.org/10.1039/d5ta04194e/v1/review1)]
- [2025] **EUV DRAM patterning historic overview and future assumption** [[paper](https://doi.org/10.1117/12.3052340)]
- [2025] **Lithography beyond EUV with transmissive diffractive optics** [[paper](https://doi.org/10.1117/12.3048941)]
- [2025] **Mask-side Hyper-NA EUV imaging on the SHARP microscope** *Journal of Micro/Nanopatterning Materials and Metrology* [[paper](https://doi.org/10.1117/1.jmm.24.1.014401)]
- [2025] **Research on the current research status and future development trend of extreme ultraviolet** *Advances in Engineering Innovation* [[paper](https://doi.org/10.54254/2977-3903/2025.21516)]
- [2025] **Christopher K. Ober: Skillfully Combining 1) Synthetic Chemistry, 2) Self‐Assembling and 3) Patterning to Achieve the Desired Material Properties for the Final Device and Applications** *Advanced Functional Materials* [[paper](https://doi.org/10.1002/adfm.202504279)]
- [2025] **Comprehensive Analysis on Complementary FET** *IEEE Access* [[paper](https://doi.org/10.1109/access.2025.3568134)]
- [2025] **Application of Photolithography in Integrated Circuits** *Applied and Computational Engineering* [[paper](https://doi.org/10.54254/2755-2721/2025.20005)]
- [2025] **Mask defects characterization techniques based on synchrotron radiation extreme ultraviolet light source** *Acta Physica Sinica* [[paper](https://doi.org/10.7498/aps.74.20250864)]
- [2025] **Advancing Semiconductor Nanofabrication through Self-Assembly** *Journal of The Adhesion Society of Japan* [[paper](https://doi.org/10.11618/adhesion.61.116)]
- [2025] **极紫外多层膜表面污染与清洗技术研究进展** *Laser & Optoelectronics Progress* [[paper](https://doi.org/10.3788/lop242093)]
- [2025] **基于类型差异的极紫外光刻胶曝光机理研究** *Laser & Optoelectronics Progress* [[paper](https://doi.org/10.3788/lop250506)]
- [2025] **极紫外光刻中动态气体锁污染物防控的研究进展** *Acta Optica Sinica (Online)* [[paper](https://doi.org/10.3788/aosol250508)]

##### 2024

- [2024] **Advanced absorber and compensation repair for EUV reticles utilizing a novel e-beam-based repair technique** [[paper](https://doi.org/10.1117/12.3038766)]
- [2024] **Comprehensive EUV fab data management solution bridging reticle and wafer inspections** [[paper](https://dx.doi.org/10.1117/12.3033686)]
- [2024] **Advancements and Challenges in Photomask Technologies for Semiconductor Lithography: A Comparative Review of Binary, PhaseShift, and EUV Masks** *Science and Technology of Engineering Chemistry and Environmental Protection* [[paper](https://doi.org/10.61173/yemhty34)]
- [2024] **Elastic scattering and transport of tin ions in hydrogen gas** *Illinois Digital Environment for Access to Learning and Scholarship (University of Illinois at Urbana-Champaign)* [[paper](https://hdl.handle.net/2142/125822)]
- [2024] **High-power EUV light sources (&gt;500w) for high throughput in next-generation EUV lithography tools** [[paper](https://doi.org/10.1117/12.3010463)]
- [2024] **Progress in resolving mask making challenges to enable HVM curvilinear patterning** [[paper](https://dx.doi.org/10.1117/12.3014935)]
- [2024] **Progress in Polyhedral Oligomeric Silsesquioxane (POSS) Photoresists: A Comprehensive Review across Lithographic Systems** *Polymers* [[paper](https://doi.org/10.3390/polym16060846)]
- [2024] **Past progress, current status, and future perspective of digital EUV lithography for high-resolution semiconductor manufacturing** [[paper](https://doi.org/10.1117/12.3010567)]
- [2024] **Coater/developer-based patterning techniques to improve tight pitches towards high-NA EUV** [[paper](https://dx.doi.org/10.1117/12.3010880)]
- [2024] **A Review of Emerging Technologies in Ultra-Smooth Surface Processing for Optical Components** *Micromachines* [[paper](https://doi.org/10.3390/mi15020178)]
- [2024] **High-NA EUV: Prospects and Challenges and Stochastic Defects Related Manufacturing Yield Loss** [[paper](https://doi.org/10.1007/978-981-99-6649-3_20)]
- [2024] **6.X nm下一代极紫外多层膜技术研究进展** *Chinese Journal of Lasers* [[paper](https://doi.org/10.3788/cjl231495)]
- [2024] **极紫外探测器的研究进展** *Chinese Journal of Lasers* [[paper](https://doi.org/10.3788/cjl231569)]

##### 2023

- [2023] **Photoresist Fabrication for High-NA EUV Lithography: Material and Mechanism** *Highlights in Science Engineering and Technology* [[paper](https://dx.doi.org/10.54097/0rggyz09)]
- [2023] **Actinic blank inspection for high-NA EUV lithography** [[paper](https://dx.doi.org/10.1117/12.2686239)]
- [2023] **Multi-column e-beam inspection system for advanced EUV reticles** [[paper](https://dx.doi.org/10.1117/12.3007916)]
- [2023] **Mask registration for high-NA EUV lithography** [[paper](https://dx.doi.org/10.1117/12.2688259)]
- [2023] **Coater/developer-based patterning techniques to achieve tight pitches with 0.33 NA single exposure** [[paper](https://dx.doi.org/10.1117/12.2687901)]
- [2023] **Breakthrough at the National Ignition Facility and retrospective on transformational collaborations between the inertial fusion and EUV lithography communities** [[paper](https://dx.doi.org/10.1117/12.2688400)]
- [2023] **EUV mask patterning process to enable opaque SRAFS for bright field EUV mask imaging** [[paper](https://dx.doi.org/10.1117/12.2689665)]
- [2023] **EUV mask defect inspection for the 3nm technology node** [[paper](https://dx.doi.org/10.1117/12.2678392)]
- [2023] **Solid State 2-mm Laser Drivers for EUV Lithography** *SPIE eBooks* [[paper](https://doi.org/10.1117/3.2638242.ch23)]
- [2023] **Irreversible Changes in Materials Exposed to Intense EUV Radiation** *SPIE eBooks* [[paper](https://doi.org/10.1117/3.2638242.ch15c)]

[⬆ Back to top](#paper-list)

#### General

##### 2026

- [2026] **Architecting the intelligent fab: Machine learning frameworks for next-generation semiconductor manufacturing** *Robotics and Computer-Integrated Manufacturing* [[paper](https://doi.org/10.1016/j.rcim.2026.103462)]
- [2026] **Recent Advances in Light‐Addressable Electrochemistry for Spatially Resolved Applications** *Advanced Materials Technologies* [[paper](https://doi.org/10.1002/admt.71358)]
- [2026] **Microscopy Society of America Sustaining Members** *Microscopy Today* [[paper](https://doi.org/10.1093/mictod/qaag082)]
- [2026] **GPU acceleration in computational lithography: Taxonomy, survey, and roadmap** *Cluster Computing* [[paper](https://doi.org/10.1007/s10586-026-06223-5)]
- [2026] **Recent advances in ultra-precision manufacturing of electronic, photonic and quantum devices** *npj Advanced Manufacturing* [[paper](https://doi.org/10.1038/s44334-026-00074-z)]
- [2026] **Dry development in lithography: Molecular design and chemical strategies** *Advances in Colloid and Interface Science* [[paper](https://doi.org/10.1016/j.cis.2026.103809)]

##### 2023

- [2023] **Lithography Equipment** [[paper](https://doi.org/10.1007/978-981-99-2836-1_65)]

[⬆ Back to top](#paper-list)

## 📖 Citation

If you use this corpus in your work, please cite:

```bibtex
@software{lithography_research,
  author = {Tobias Weiss},
  title = {Lithography Research Corpus},
  year = {2026},
  url = {https://github.com/tobias-weiss-ai-xr/lithography-research},
}
```

## 📄 License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
