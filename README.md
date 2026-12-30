# Zhida Xu

**M.S. Candidate in Medical Technology (Biomedical Engineering)** · School of Biomedical Engineering, Hubei University of Medicine  
**Focus:** Somatic Selection & Aging Genomics · Computational Genomics · Functional Evidence Calibration · Clinical Trial Safety · Protein Language Models

[![Academic Homepage](https://img.shields.io/badge/Homepage-zxu69461--creator.github.io-0F5C6E?style=flat-square)](https://zxu69461-creator.github.io/)
[![Academic CV (PDF)](https://img.shields.io/badge/CV-PDF%20Download-2B59C3?style=flat-square)](https://zxu69461-creator.github.io/assets/Zhida_Xu_CV.pdf)
[![Variant–Trait Claim Atlas](https://img.shields.io/badge/Live%20Web%20Atlas-Variant--Trait%20Claim%20Atlas-9A4E22?style=flat-square)](https://zxu69461-creator.github.io/variant-claim-atlas/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0003--5277--7161-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0003-5277-7161)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Zhida%20Xu-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/zhida-xu-313652459/)
[![Email](https://img.shields.io/badge/Email-xuzhida2026%40163.com-4A525D?style=flat-square)](mailto:xuzhida2026@163.com)

I build open-source analytical workflows, browser-native atlases, and reproducible statistical benchmarks across somatic selection in human aging, genome-wide functional evidence calibration, biobank genetics, randomized clinical trial safety, and protein language model interpretability. Every repository listed below uses publicly accessible data with MIT or CC BY 4.0 licensing.

---

### Open-Source Tools & Interactive Atlases

| Resource | What It Does | Verified Scale / Archival DOI |
|---|---|---|
| **[Variant–Trait Claim Atlas](https://github.com/zxu69461-creator/variant-claim-atlas)** | Interactive, zero-tracking web tool and Python/R clients calibrating published variant–trait claims against the NHGRI-EBI GWAS Catalog and ClinVar | [**Live Web Tool ↗**](https://zxu69461-creator.github.io/variant-claim-atlas/) · [Zenodo `10.5281/zenodo.24314560`](https://doi.org/10.5281/zenodo.24314560) · 201,720 claims · 71,577 abstracts |
| **[`flank129`](https://github.com/zxu69461-creator/flank129)** | Calls residual 129-strain donor DNA flanking a targeted gene directly from a knockout mouse study's own RNA-seq reads to flag strain-confounded differential expression | [Zenodo `10.5281/zenodo.24309333`](https://doi.org/10.5281/zenodo.24309333) · 4.46M GRCm38 & GRCm39 SNP sites · 5 donor-strain panels |
| **[`depclaims`](https://github.com/zxu69461-creator/depclaims)** | Installable Python package (CLI + `Atlas` API) and CC BY 4.0 atlas scoring published cancer gene-dependency claims against DepMap 26Q1 CRISPR (Chronos) & DEMETER2 RNAi screens | [Zenodo `10.5281/zenodo.24487218`](https://doi.org/10.5281/zenodo.24487218) · 13,610 scored claims · 18,530 CRISPR-screened genes |

---

### Public Preprints & Reproducible Research Archives

#### Protein Language Models, Somatic Selection & Disease Genetics
- **[`plm-frustration-inverse-scaling`](https://github.com/zxu69461-creator/plm-frustration-inverse-scaling)** · [Zenodo `10.5281/zenodo.25737502`](https://doi.org/10.5281/zenodo.25737502) *(Dec 2026)* — Mechanistic audit across **216** ProteinGym assays, **234** natural vs. *de novo* Tsuboyama domains, **346** Domainome human domains, and **4,385** calorimetry denaturation mutations showing that scaling evolutionary protein language models (ESM-2 150M–3B) inverts thermostabilizing mutation ranking on natural proteins via terminal FFN late-layer overwrite (`L31–36`), confirmed by live causal residual knockouts.
- **A Population-Wide Shift Along the Disease-Associated Microglia Programme Accompanies Alzheimer's Disease Pathology** · [Research Square `10.21203/rs.3.rs-11535428/v1`](https://doi.org/10.21203/rs.3.rs-11535428/v1) *(Dec 2026)* — Multi-region single-nucleus RNA-seq across **236,002** microglial nuclei (10 brain regions, 84 donors; replicated in **152,459** nuclei, 424 donors) showing **58% / 52%** of DAM-programme rise reflects a population-wide shift across all major microglial states, **3.1–3.4×** AD heritability enrichment, and **9** microglial eQTL-colocalised AD risk genes.
- **[`genetic-content-of-diagnostic-codes`](https://github.com/zxu69461-creator/genetic-content-of-diagnostic-codes)** · [Research Square `10.21203/rs.3.rs-11712209/v1`](https://doi.org/10.21203/rs.3.rs-11712209/v1) *(Dec 2026)* — Summary HLA allele-frequency decomposition across **1,677** FinnGen endpoints (**519,972** participants) into 7 anchor diseases (**636** signals in **442** codes; *r* = 0.93 registers, *r* = 0.83 non-MHC) quantifying a 1/6 ankylosing spondylitis signal in seronegative RA across four biobanks (FinnGen, Estonian Biobank, UK Biobank, MVP; open `hlacontent` package + CI-verified archive).
- **[`aging-blood-chromatin-selection`](https://github.com/zxu69461-creator/aging-blood-chromatin-selection)** — Genome-wide somatic selection scan across **13,705** genes in gnomAD v4.1 exomes/genomes, UK Biobank splits, and paired blood–tumor MSK-CH (`dNdScv`) showing aging human blood selects for heterozygous loss of developmental chromatin regulators (**45** FDR < 0.05 genes, **38** non-classical; **28** depth-robust; 15 TSV result tables).
- **[`hand-shoulder-genetic-axes`](https://github.com/zxu69461-creator/hand-shoulder-genetic-axes)** · [medRxiv `10.64898/2026.10.27.26366575`](https://doi.org/10.64898/2026.10.27.26366575) — Cross-biobank genomic SEM (>900k FinnGen R13 + UK Biobank), Mendelian randomisation, 58-trait LDSC, tendon/shoulder-capsule single-cell mapping (`GSE140731`, `E-MTAB-12304`), and 210 incretin receptor agonist trials.
- **[`ra-synovial-stroma-genetics`](https://github.com/zxu69461-creator/ra-synovial-stroma-genetics)** — Mapping RA GWAS polygenic risk across 54 + 76 synovial single-cell states (`E-MTAB-11791`, `GSE243917`), chromatin S-LDSC heritability, 492 synovial biopsies, Xenium spatial niches, and Open Targets drug targets (24 reproducible CSV tables + DuckDB provenance).

#### Clinical Pharmacology & Trial Safety
- **[`placebo-adjusted-label-frequencies`](https://github.com/zxu69461-creator/placebo-adjusted-label-frequencies)** · [medRxiv `10.64898/2026.10.13.26365380`](https://doi.org/10.64898/2026.10.13.26365380) — Temporally validated hierarchical trial-arm model (`afstd` + DuckDB) linking 9,759 placebo-controlled ClinicalTrials.gov trials to 19,249 listed nonserious adverse reactions across 919 US FDA drug labels.
- **Joint Serious Adverse Events Across 881 Randomized Trials** · [medRxiv `10.64898/2026.10.13.26365377`](https://doi.org/10.64898/2026.10.13.26365377) — Analysis of adverse event tables from 881 randomized trials (~1.75M participants; 9,408 serious osteoarthritis events) testing proposed joint-protective and joint-harming drugs against positive/negative trial controls.
- **[`drug-label-attributable-fractions`](https://github.com/zxu69461-creator/drug-label-attributable-fractions)** — Companion open-source `afstd` reference implementation (`pytest` conformance suite) and preregistered DuckDB pipeline for ClinicalTrials.gov, openFDA, SIDER 4.1, and ChEMBL.

---

### Selected Verified Credentials

| Credential | Issuer | Score / Verification |
|---|---|---|
| **Micro-Degree: Introduction to Machine Learning** | LMU Munich / MCML & AI Campus (KI-Campus) | 98.94% · [Verify ↗](https://moodle.ki-campus.org/mod/customcert/verify_certificate.php?code=ALgr0PK50C) |
| **Gemini Certified University Student** | Google for Education (Accredible) | 91.4% (Valid 3 yrs) · [Verify ↗](https://edu.google.accredible.com/38cdcce5-e6b1-47ee-bc2e-7498485035e2) |
| **AI Academy: Foundational Knowledge in Healthcare AI** | Stanford University School of Medicine | Completed (Dec 2026) |
| **AI, Justice, and the Rule of Law** | University of Oxford (Saïd Business School) & UNESCO | 100% · [Verify ↗](https://certify.sbs.ox.ac.uk/bf7242e3-726d-4abb-a1ff-3ea7ab4ca5aa) |
| **Introduction to AI Safety** | Center for AI Safety (CAIS) | 100% · [Verify ↗](https://credsverse.com/credentials/93a9e57a-e0de-4a1b-827d-2456d69f580b) |
| **Elements of AI: Introduction to AI (2 ECTS)** | University of Helsinki & MinnaLearn | Completed · [Verify ↗](https://certificates.mooc.fi/validate/f4icj4jfayh) |

---

### Core Stack

`Python` · `PyTorch` · `R` · `DuckDB / SQL` · `Bash` · `ESM-2 / pLMs` · `dNdScv` · `HISAT2 / samtools / bcftools` · `kallisto | bustools` · `Genomic SEM` · `LDSC / S-LDSC` · `MAGMA / scDRS` · `gnomAD v4.1` · `DepMap` · `ClinicalTrials.gov API v2` · `GitHub Actions CI`
