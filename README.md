
<div align="center">
  
# MetaLM: A Specialized Large Language Model and Agentic System for Generating and Executing Metagenomic Pipelines

<!-- <a href="https://docs.google.com/forms/d/e/1FAIpQLSebY473lqvadLjL4tpBm38YoxBc_K4ZiYgY54Dl5OrR24KADA/viewform"><img src="assets/request-access-metalm.svg" alt="Request access to try MetaLM" height="44" /></a> -->

### From biological questions to executable science.
**A metagenomics-specialized language model and an execution-grounded agentic research framework.**

[![DOI:10.64898/2026.12.15.774124](https://zenodo.org/badge/DOI/10.64898/2026.12.15.774124.svg)](https://doi.org/10.64898/2026.12.15.774124)
![Release](https://img.shields.io/badge/RELEASE-IN_PREPARATION-64748B?style=flat-square) ![Domain](https://img.shields.io/badge/DOMAIN-EXPERT_BIO--INFORMED_LLM_&_AGENTIC_METAGENOMICS-0F766E?style=flat-square)


<a href="https://genereux-akotenou.github.io/assets/images/metalm_demo_edited.mp4">
  <img src="assets/illustrations/metalm-demo-poster.png" alt="MetaLM - from biological questions to executable science" width="100%" />
</a>


<sub>RESEARCH AT UM6P · COLLEGE OF COMPUTING · BIOINFORMATICS LABORATORY</sub>

</div>
<br><br>

<div align="center">
<a href="https://docs.google.com/forms/d/e/1FAIpQLSebY473lqvadLjL4tpBm38YoxBc_K4ZiYgY54Dl5OrR24KADA/viewform"><img src="assets/request-access-metalm.svg" alt="Request access to try MetaLM" height="44" /></a>
</div>

## A different way to approach metagenomic analysis

<img src="assets/metalm-at-glance2.png" alt="MetaLM at Glance" width="100%" />

A biological question rarely arrives with a ready-made pipeline. Between raw sequencing data and a scientific conclusion lie tool choices, parameter decisions, dependencies, execution failures, and interpretation. **MetaLM investigates whether specialized language models can help bridge that gap**, not simply by writing code, but by working within an agentic system that executes and inspects computational analyses.

**Our research question:** Can domain knowledge and execution feedback bring natural-language scientific intent closer to reproducible computational results?
<br><br>

## The research ecosystem

| Component      | Name         | What it will provide                                          | Status      |
| :------------- | :----------- | :------------------------------------------------------------ | :---------- |
| **Dataset**    | MetaGen-Inst | Curated metagenomics instruction data and curation resources. | Coming soon |
| **Model**      | MetaLM       | Specialized model adapters and inference resources.           | Coming soon |
| **Agent**      | MetaLM-Agent | Planning, execution, validation, and workflow orchestration.  | Coming soon |
| **Benchmarks** | Evaluation   | Model-level and publication-anchored evaluation materials.    | Coming soon |
| **Examples**   | Case studies | Reproducible analysis walkthroughs and example outputs.       | Coming soon |
| **Docs**       | Guides       | Architecture, installation, and research documentation.       | Coming soon |
| **Scripts**    | Utilities    | Setup, validation, and reproducibility helpers.               | Coming soon |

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

## Try MetaLM

<a href="https://docs.google.com/forms/d/e/1FAIpQLSebY473lqvadLjL4tpBm38YoxBc_K4ZiYgY54Dl5OrR24KADA/viewform"><img src="assets/request-access-metalm.svg" alt="Request access to try MetaLM" height="44" /></a>

**Requirements:** Linux · Docker + [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) · NVIDIA GPU (Ampere or newer, ~19 GiB free) · 8 GB RAM (16 GB recommended) · 33 GB disk · Internet

**1.** [Request access](https://docs.google.com/forms/d/e/1FAIpQLSebY473lqvadLjL4tpBm38YoxBc_K4ZiYgY54Dl5OrR24KADA/viewform) and sign in with the command you receive by email.

**2.** Run:

```bash
sudo docker run --rm --pull always youssef121415/metalm:launcher > metalm
chmod +x metalm
sudo ./metalm check   # checks GPU, RAM and disk before any large download
sudo ./metalm start   # first start downloads the image and model (~22 GB), then waits until READY
```

**3.** Open http://127.0.0.1:8080 in your browser.

If Docker works without `sudo` on your machine (`docker ps` runs), you can drop `sudo` from every command, including `docker login`.

## Release status

This repository is currently a **research preview**. A test version is available on request (see [Try MetaLM](#try-metalm)). Source code, datasets, and benchmarks are not yet public; they will be added as they become ready for release. Dates and licensing will be announced with the corresponding artifacts.

See the [release roadmap](ROADMAP.md) for the planned components.
Star the repository to keep it on your radar, or use **Watch → Custom → Releases** on GitHub to follow future releases.

## Citation

If you use MetaLM in your research, please cite our preprint:

> Akotenou G., Lamrabi Y., El Allali A. **MetaLM: A Specialized Large Language Model and Agentic System for Generating and Executing Metagenomic Pipelines.** *bioRxiv* (2026). [doi:10.64898/2026.12.15.774124](https://doi.org/10.64898/2026.12.15.774124)

```bib
@article{Akotenou2026.12.15.774124,
  author        = {Akotenou, Genereux and Lamrabi, Youssef and El Allali, Achraf},
  title         = {MetaLM: A Specialized Large Language Model and Agentic System for Generating and Executing Metagenomic Pipelines},
  elocation-id  = {2026.12.15.774124},
  year          = {2026},
  doi           = {10.64898/2026.12.15.774124},
  publisher     = {Cold Spring Harbor Laboratory},
  URL           = {https://www.biorxiv.org/content/early/2026/12/16/2026.12.15.774124},
  eprint        = {https://www.biorxiv.org/content/early/2026/12/16/2026.12.15.774124.full.pdf},
  journal       = {bioRxiv}
}
```

<!-- Research team: **Genereux Akotenou · Youssef Lamrabi · Achraf El Allali** -->

<!-- --- -->

<!-- <div align="center">

**MetaLM** · *Built for metagenomics. Designed for reproducible research.*

</div> -->
