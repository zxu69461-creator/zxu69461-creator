# Zhida Xu

**M.Sc. / M.Med. Candidate in Biomedical Engineering** · School of Biomedical Engineering, Hubei University of Medicine  
**Focus:** Computational Genomics · Functional Evidence Calibration · Biobank Genetics · Clinical Trial Safety

[![Academic Homepage](https://img.shields.io/badge/Homepage-zxu69461--creator.github.io-0F5C6E?style=flat-square)](https://zxu69461-creator.github.io/)
[![Variant–Trait Claim Atlas](https://img.shields.io/badge/Live%20Web%20Atlas-Variant--Trait%20Claim%20Atlas-9A4E22?style=flat-square)](https://zxu69461-creator.github.io/variant-claim-atlas/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--5277--7161-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0003-5277-7161)
[![Email](https://img.shields.io/badge/Email-xuzhida2026%40163.com-4A525D?style=flat-square)](mailto:xuzhida2026@163.com)

I build open-source analytical workflows, browser-native atlases, and reproducible benchmarks that calibrate published biomedical claims against genome-wide genetic, perturbation-screen, and randomized clinical trial data. Every repository linked below uses publicly accessible data with MIT or CC BY 4.0 licensing.

---

### Open-Source Tools & Interactive Atlases

| Resource | What It Does | Verified Scale / Access |
|---|---|---|
| **[Variant–Trait Claim Atlas](https://github.com/zxu69461-creator/variant-claim-atlas)** | Interactive, zero-tracking web tool, Zenodo archive ([`10.5281/zenodo.24314560`](https://doi.org/10.5281/zenodo.24314560)), and Python/R clients calibrating published variant–trait claims against the NHGRI-EBI GWAS Catalog and ClinVar | [**Live Web Tool ↗**](https://zxu69461-creator.github.io/variant-claim-atlas/) · 201,720 claims · 71,577 PubMed abstracts · 239 ClinVar risk variants |
| **[`flank129`](https://github.com/zxu69461-creator/flank129)** | Calls residual 129-strain donor DNA flanking a targeted gene directly from a knockout mouse study's own RNA-seq reads to flag strain-confounded differential expression | 4.46M GRCm38 & 4.46M GRCm39 SNP sites · 5 donor-strain & strain-private panels · MIT |
| **[`depclaims`](https://github.com/zxu69461-creator/depclaims)** | Installable Python package (CLI + `Atlas` API) and CC BY 4.0 atlas scoring published cancer gene-dependency claims against DepMap 26Q1 CRISPR (Chronos) & DEMETER2 RNAi screens | 13,610 scored claims · 17,920 statements · 18,530 CRISPR-screened genes · MIT |

---

### Public Preprints & Reproducible Research Archives

#### Genomics & Disease Genetics
- **[`hand-shoulder-genetic-axes`](https://github.com/zxu69461-creator/hand-shoulder-genetic-axes)** · [medRxiv `10.64898/2026.10.27.26366575`](https://doi.org/10.64898/2026.10.27.26366575) — Cross-biobank genomic SEM (>900k FinnGen R13 + UK Biobank), Mendelian randomisation, 58-trait LDSC, tendon/shoulder-capsule single-cell mapping (`GSE140731`, `E-MTAB-12304`), and 210 incretin receptor agonist trials.
- **[`ra-synovial-stroma-genetics`](https://github.com/zxu69461-creator/ra-synovial-stroma-genetics)** — Mapping RA GWAS polygenic risk across 54 + 76 synovial single-cell states (`E-MTAB-11791`, `GSE243917`), chromatin S-LDSC heritability, 492 synovial biopsies, Xenium spatial niches, and Open Targets drug targets (24 reproducible CSV tables + DuckDB provenance).
- **[`genetic-content-of-diagnostic-codes`](https://github.com/zxu69461-creator/genetic-content-of-diagnostic-codes)** — CI-verified, offline-reproducible archive (`SHA256.json` + GitHub Actions) quantifying an ankylosing spondylitis–related `HLA-B*27:05` signal in seronegative RA across 1,677 FinnGen endpoints and UK Biobank (43 supplementary tables).

#### Clinical Pharmacology & Trial Safety
- **[`placebo-adjusted-label-frequencies`](https://github.com/zxu69461-creator/placebo-adjusted-label-frequencies)** · [medRxiv `10.64898/2026.10.13.26365380`](https://doi.org/10.64898/2026.10.13.26365380) — Temporally validated hierarchical trial-arm model (`afstd` + DuckDB) linking 9,759 placebo-controlled ClinicalTrials.gov trials to 19,249 listed nonserious adverse reactions across 919 US FDA drug labels.
- **Joint Serious Adverse Events Across 881 Randomized Trials** · [medRxiv `10.64898/2026.10.13.26365377`](https://doi.org/10.64898/2026.10.13.26365377) — Meta-analysis of adverse event tables from 881 randomized trials (~1.75M participants; 9,408 serious osteoarthritis events) testing proposed joint-protective and joint-harming drugs against positive/negative trial controls.
- **[`drug-label-attributable-fractions`](https://github.com/zxu69461-creator/drug-label-attributable-fractions)** — Companion open-source `afstd` reference implementation (`pytest` conformance suite) and preregistered DuckDB pipeline for ClinicalTrials.gov, openFDA, SIDER 4.1, and ChEMBL.

---

### Core Stack

`Python` · `R` · `DuckDB / SQL` · `Bash` · `HISAT2 / samtools / bcftools` · `kallisto | bustools` · `Genomic SEM` · `LDSC / S-LDSC` · `MAGMA / scDRS` · `DepMap` · `ClinicalTrials.gov API v2` · `GitHub Actions CI`
