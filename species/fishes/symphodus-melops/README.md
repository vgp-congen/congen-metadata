<!-- congen:begin body -->
# *Symphodus melops* · Corkwing wrasse

**Reference assembly**  [GCA_947650265.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_947650265.1/) · **fSymMel2.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**15 wild samples** · **11.7×** median depth (9.4–18.5×) · **7,314,074** sites · **13** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **13 of 13** default samples. Larger symbols indicate more samples at a site. The PCA uses **13 fitted samples** and 37,674 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| British Isles | United Kingdom | 1 | 1 | 1 |
| Skagerrak (southern Scandinavia) | Sweden | 10 | 10 | 10 |
| Western Norway | Norway | 4 | 2 | 2 |
| **Total** | | **15** | **13** | **13** |

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 separates the single British Isles fish and PC2 the western Norwegian fish from the Skagerrak cluster; ST48 (failed) and ST41 (DNA quality concern) are not plotted. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**14 of 15** pass sample QC. **13** enter the default cohort. 10 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [ST41](sample_qc/decisions.md#dec6) | Western Norway | DNA quality |
| [ST48](sample_qc/decisions.md#dec5) | Western Norway | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 15 samples**. The [cohort table](unrelated.tsv) identifies the 13 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947650265.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947650265.1/vcfs/raw.vcf.gz.tbi) | 1,001.0 MiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947650265.1/callable_sites/callable_sites.bed) | 3.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947650265.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947650265.1/qc/plink_input.vcf.gz.csi) | 14.6 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 13
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **15 samples** · [PRJNA354496](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA354496)
  - Mattingsdal M, Jorde PE, Knutsen H, Jentoft S, Stenseth NC, Sodeland M, Robalo JI, Hansen MM, André C, Blanco Gonzalez E. 2020. Demographic history has shaped the strongly differentiated corkwing wrasse populations in Northern Europe. Molecular Ecology 29(1):160-171 [doi:10.1111/mec.15310](https://doi.org/10.1111/mec.15310) · [evidence](sample_qc/papers.md#prjna354496)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 171736](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=171736) |
| Reference | fSymMel2.1 · `GCA_947650265.1` · paired RefSeq `GCF_947650265.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 15 sheet rows · 15 samples · 395 contigs |
| Depth | Median and range across all 15 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
