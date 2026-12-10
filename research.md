# Research

<p class="hero-lead">
  We develop statistical and AI methods to understand cells: how to represent them, how to read their states from single-cell and spatial data, and how to draw reliable conclusions from those data.
</p>

Our lab works across statistics, machine learning, and genomics. Single-cell and spatial technologies now measure millions of cells across tissues, conditions, and diseases. We build models that learn from this scale, and we pair them with methods that keep the results interpretable and statistically sound. Close collaborations in aging, cancer, immunology, and neuroscience shape our research questions, and those projects are where we test our methods.

## Virtual cells and transcriptomics foundation models

We want to build a computational "virtual cell": a model that learns a general representation of cells from transcriptomic data. Such a model can place cells from different studies and platforms in one shared space. It can generate realistic synthetic cells and support <em>in silico</em> experiments, such as predicting how a cell might respond to a perturbation. A representation is only useful if it keeps real biological information. Careful evaluation is therefore a core part of this work: we measure how uncertainty, reference data, and model assumptions affect the conclusions.

- **xVERSE**: a transcriptomics-native foundation model for universal cell representation and virtual cell synthesis. *bioRxiv* preprint (2026). [Preprint](https://doi.org/10.64898/2026.04.12.718016)
- **xMINT**: a multimodal integration transformer that imputes genes in Xenium spatial transcriptomics data. *ICML 2024 Workshop*. [Paper](https://openreview.net/forum?id=hnYLq2lwOv)
- **HaploPerturb**: low-rank copula construction of haplotype perturbations that improves sequence-to-function analysis of Alzheimer's disease loci. It extends our work from detecting genetic associations to probing how models respond to structured genetic perturbations. *arXiv* preprint (2026). [Preprint](https://arxiv.org/abs/2608.05002)

## Interpretable single-cell and spatial omics

Single-cell data show differences among cells that tissue-averaged measurements hide. They also force difficult analytic choices. Different clustering methods can give different cell groupings, and a convincing embedding does not prove that a grouping is meaningful. Our methods address each step from data to biology:

- **CDI**: an internal measure to evaluate scRNA-seq clustering. *Genome Biology* (2022). [Paper](https://doi.org/10.1186/s13059-022-02825-5)
- **SifiNet**: uses gene co-expression network topology to identify feature gene sets and annotate cells. *Nucleic Acids Research* (2024). [Paper](https://doi.org/10.1093/nar/gkae307)
- **B-Lightning**: uses bait genes to find markers for subpopulations in data with complex heterogeneity. *Briefings in Bioinformatics* (2025). [Paper](https://doi.org/10.1093/bib/bbaf033)
- **xGATE**: scores pathway activity with topological fingerprints of gene co-expression graphs, not only gene-set membership. *Genome Biology* (2026). [Paper](https://doi.org/10.1186/s13059-026-04341-2)
- **DeepScence**: detects senescent cells in single-cell and spatial data. A Duke SenNet study led by Jason Ji's lab, in collaboration with Andrew Nixon. *Cell Genomics* (2025). [Paper](https://doi.org/10.1016/j.xgen.2025.101035)

## Reliable inference at scale

In many biomedical problems, the right unit of discovery is not known in advance. It might be a rare cell population, a subregion inside a gene, or a group of related microbial features. Testing every possible subset separately is neither efficient nor statistically sound. Our structured multiple-testing methods organize hypotheses on trees or distance structures. They find signals at the right resolution while controlling false discoveries.

- **TEAM**: tests on an aggregation tree to find differential cell populations in flow cytometry data. *Annals of Applied Statistics* (2023).
- **DART**: distance-assisted recursive testing, with applications to microbiome data. *Journal of Machine Learning Research* (2023).
- **DYNATE**: localizes the regions that carry disease-associated rare variants. *Genetic Epidemiology* (2024). Our NIH R01 (NHGRI) supports this rare-variant program.

This line of work builds on our earlier research on false discovery rate control, covariate-adjusted precision matrices (CAPME), and quantile association networks (SQUAC).

## Collaborations and applications

- **Aging and cellular senescence**: we are part of the NIH SenNet program through the Duke SCENT Mapping Center Data Analysis Core. We also co-authored the SenNet perspective on computational multiomics for cellular senescence (*Nature Genetics*, 2025).
- **Neuroscience**: we lead Core 1, Data Analyses and Pathway Modeling, of an NIMH P50 center. The core develops AI and pathway models for the center's data.
- **Cancer**: we develop pathway-centric AI to dissect colorectal cancer heterogeneity with single-cell and spatial omics. This project is led by lab postdoc Yuxia Xie through her NIH K99 career development award, with Jichun Xie as her primary mentor. We also work with the Duke Cancer Institute.
- **Immunology**: we collaborate on immune profiling and single-cell studies through the Duke Center for Human Systems Immunology.

## Looking ahead

Our next phase connects statistical inference more closely with learned representations of cells, pathways, and genetic variation. We aim to build virtual-cell models that work across studies and platforms and that report their uncertainty. We also want these models to support reliable perturbation predictions. Combined with single-cell and spatial measurements, these tools should help move from a list of associated features to a clear picture of which cells, pathways, and genomic regions carry a signal.

Our software is listed on the [Software](./software.html) page, and the full list of papers is on the [Publication](./publication.html) page.
