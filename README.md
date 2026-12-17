
<div align="center">
  
# MetaLM: A Specialized Large Language Model and Agentic System for Generating and Executing Metagenomic Pipelines


### From biological questions to executable science.
**A metagenomics-specialized language model and an execution-grounded agentic research framework.**

[![DOI:10.64898/2026.12.15.774124](https://zenodo.org/badge/DOI/10.64898/2026.12.15.774124.svg)](https://doi.org/10.64898/2026.12.15.774124)
![Release](https://img.shields.io/badge/RELEASE-IN_PREPARATION-64748B?style=flat-square) ![Research](https://img.shields.io/badge/RESEARCH-UM6P-2563EB?style=flat-square) ![Domain](https://img.shields.io/badge/DOMAIN-AGENTIC_METAGENOMICS-0F766E?style=flat-square)

<a href="https://genereux-akotenou.github.io/assets/images/metalm_demo_edited.mp4">
  <img src="assets/illustrations/metalm-demo-poster.png" alt="MetaLM - from biological questions to executable science" width="100%" />
</a>
<!-- <img src="assets/metalm-banner.svg" alt="MetaLM - from biological questions to executable science" width="100%" /> -->

<sub>RESEARCH AT UM6P · COLLEGE OF COMPUTING · BIOINFORMATICS LABORATORY</sub>

</div>
<br><br>

## A different way to approach metagenomic analysis

<img src="assets/metalm-at-glance2.png" alt="MetaLM at Glance" width="100%" />

A biological question rarely arrives with a ready-made pipeline. Between raw sequencing data and a scientific conclusion lie tool choices, parameter decisions, dependencies, execution failures, and interpretation. **MetaLM investigates whether specialized language models can help bridge that gap**, not simply by writing code, but by working within an agentic system that executes and inspects computational analyses.

**Our research question:** Can domain knowledge and execution feedback bring natural-language scientific intent closer to reproducible computational results?
<br><br>

## The research ecosystem

| Explore                            | Research component | What it is preparing                                          |
| :--------------------------------- | :----------------- | :------------------------------------------------------------ |
| [**01 · Dataset**](dataset/)       | **MetaGen-Inst**   | Curated metagenomics instruction data and curation resources. |
| [**02 · Model**](model/)           | **MetaLM**         | Specialized model adapters and inference resources.           |
| [**03 · Agent**](agent/)           | **MetaLM-Agent**   | Planning, execution, validation, and workflow orchestration.  |
| [**04 · Benchmarks**](benchmarks/) | **Evaluation**     | Model-level and publication-anchored evaluation materials.    |
| [**05 · Examples**](examples/)     | **Case studies**   | Reproducible analysis walkthroughs and example outputs.       |
| [**06 · Docs**](docs/)             | **Guides**         | Architecture, installation, and research documentation.       |
| [**07 · Scripts**](scripts/)       | **Utilities**      | Setup, validation, and reproducibility helpers.               |

<br>

## Three components, one scientific workflow

```mermaid
flowchart LR
    A[Biological question] --> B[MetaLM reasoning]
    B --> C[Agent planning]
    C --> D[Controlled execution]
    D --> E{Output checks}
    E -->|Revise| C
    E -->|Proceed| F[Results and provenance]
```

The dataset develops the knowledge base. The model learns domain-relevant patterns. The agent connects that reasoning to computational tools, while maintaining execution records and opportunities for inspection.

The underlying research examines **domain adaptation**, **scientific workflow execution**, and **reproducibility**. It evaluates the specialized model on metagenomics questions and explores the recovery of published findings across short-read resistome analysis, genome-resolved metagenomics, and long-read resistance-gene analysis.

## Release status

This repository is currently a **research preview**. The illustrated section pages explain the planned contents; they are not placeholders for downloadable model weights, datasets, or runnable software. Those materials will be added as they become ready for public release. Dates, licensing, and formal citation details will be announced with the corresponding artifacts.

See the [release roadmap](ROADMAP.md) for the planned repository structure.

## Follow the project

Star the repository to keep it on your radar, or use **Watch → Custom → Releases** on GitHub to follow future releases.

<!--
## Citation
If you have used MetaLM in your research, please kindly cite the following publication:
```bib
@article{10.1093/bib/bbaf311,
    author = {Akotenou, Genereux and El Allali, Achraf},
    title = {Genomic language models (gLMs) decode bacterial genomes for improved gene prediction and translation initiation site identification},
    journal = {Briefings in Bioinformatics},
    volume = {26},
    number = {4},
    pages = {bbaf311},
    year = {2025},
    month = {07},
    issn = {1477-4054},
    doi = {10.1093/bib/bbaf311},
    url = {https://doi.org/10.1093/bib/bbaf311},
    eprint = {https://academic.oup.com/bib/article-pdf/26/4/bbaf311/63649237/bbaf311.pdf},
}
```-->

<!-- Research team: **Genereux Akotenou · Youssef Lamrabi · Achraf El Allali** -->

<!-- --- -->

<!-- <div align="center">

**MetaLM** · *Built for metagenomics. Designed for reproducible research.*

</div> -->
