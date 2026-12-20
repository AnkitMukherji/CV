# Ankit Mukherjee, MSc
### Computational biology · Human genetic variation · Disease transcriptomics

I work at the intersection of population genomics, pharmacogenomics, and transcriptomics, connecting computational analyses with biological questions and careful interpretation.

My CV records my role as **Project Research Scientist I at CSIR–Institute of Genomics and Integrative Biology**, following work as Project Associate I. My research spans GenomeIndia population variation and pharmacogenomics, Friedreich ataxia blood and cardiomyocyte transcriptomics, and SCA12-associated transcript regulation.

[View CV (PDF)](CV.pdf) · [LaTeX source](CV.tex) · [Google Scholar](https://scholar.google.com/citations?user=2D5kUnQAAAAJ&hl=en) · [ORCID](https://orcid.org/0009-0005-5847-5986) · [LinkedIn](https://www.linkedin.com/in/ankit-mukherjee-647ab81ba/)

## Current transcriptomics work

I investigate **PPP2R2B promoter usage and alternative 5′ transcript ends in SCA12**, combining targeted 5′ RACE long reads with short-read splice-junction support. I am also studying **FXN isoform diversity across blood, cardiac and neural datasets in FRDA**. These are ongoing research questions; the linked repositories describe the code currently available.

## Selected publication

**GI-DB: a comprehensive variant database for exploring the extensive genetic diversity of the Indian population.** Uppili B, Mukherjee A, et al. *Nucleic Acids Research*, gkag1179. Published online 19 November 2026. **Joint first author.** [Journal article](https://doi.org/10.1093/nar/gkag1179)

My contributions included data curation, formal analysis, methodology, visualization and writing the original draft.

## Research portfolio

| Research area | Evidence and code |
| --- | --- |
| Population pharmacogenomics and medical variation | [Medical_Relevance_GI](https://github.com/AnkitMukherji/Medical_Relevance_GI): annotation harmonization, population frequencies, star alleles, and scientific figures |
| Consortium-scale genomics | [Flagship-Paper-Codes](https://github.com/AnkitMukherji/Flagship-Paper-Codes): a fork of GenomeIndia consortium analysis code, with upstream provenance |
| FRDA disease biology | [Cardiac maturation](https://github.com/AnkitMukherji/FRDA_Cardiomyopathy_Analysis): cardiomyocyte expression and phenotype-aware analysis. [Blood biomarker study](https://github.com/AnkitMukherji/FRDA_Biomarker_Study_From_Blood_Transcriptomics) is initialized; [isoform analysis](https://github.com/AnkitMukherji/Isoform-level-analysis-of-Friedreich-Ataxia) is a scaffold. Their current branches do not contain analysis implementations. |
| SCA12 clinical genetics | [SCA12_Analysis](https://github.com/AnkitMukherji/SCA12_Analysis): repeat-size and phenotype analysis, short- and long-read PPP2R2B transcript reconstruction, and exploratory organoid single-cell analysis |
| Statistical genetics | [statistical_genetics](https://github.com/AnkitMukherji/statistical_genetics): colocalisation, fine-mapping concepts, prior sensitivity, and LD alignment |
| Haplotype methods | [Phasing_Imputation](https://github.com/AnkitMukherji/Phasing_Imputation): SHAPEIT5 and Beagle workflow |
| Single-cell methods | [single_cell_analysis](https://github.com/AnkitMukherji/single_cell_analysis) and [Paper_Replication](https://github.com/AnkitMukherji/Paper_Replication): Python/R workflows and methodological comparison |
| Viral protein evolution | [mutations_virus](https://github.com/AnkitMukherji/mutations_virus): MSc dissertation work on substitution matrices and sequence variation |

## Technical and interpretive strengths

- **Programming:** Python, R/Bioconductor, Bash, and Perl, supported by [algorithm implementations](https://github.com/AnkitMukherji/Bioinformatics-Algorithms), [sequence programming](https://github.com/AnkitMukherji/Python-for-Genomics), and [structural calculations](https://github.com/AnkitMukherji/Perl-Codes).
- **Genomics:** variant processing, annotation, population comparisons, pharmacogenomic evidence integration, and haplotype analysis.
- **Transcriptomics:** bulk and single-cell analysis, differential expression, pathway enrichment, WGCNA, and clinical associations.
- **Scientific reasoning:** inspect confounding and model assumptions, distinguish exploratory associations from mechanisms, and connect numerical outputs to biological context.
- **Research practice:** HPC/SLURM, Git, environment management, scientific visualization, and mentorship, as documented in the CV.

## Education and professional record

MSc Bioinformatics, Savitribai Phule Pune University (2022–2024; CGPA 9.93/10), following a BSc in Microbiology at the University of Calcutta. The CV provides publication details, research experience, conference presentations, awards, and mentorship.

## Build the CV

Use a TeX distribution with `latexmk` and the packages declared in [CV.tex](CV.tex):

```bash
latexmk -pdf CV.tex
```

Edit the source and regenerate the PDF together. This README summarizes the committed CV; consult the source for the full dated record.

**Contact:** [ankit0204.am@gmail.com](mailto:ankit0204.am@gmail.com).
