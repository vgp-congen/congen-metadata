<!-- congen:begin body -->
# *Pleuronectes platessa* · European plaice

**Reference assembly**  [GCA_947347685.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_947347685.1/) · **fPlePla1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**22 wild samples** · **9.1×** median depth (6.6–44.8×) · **29,972,689** sites · **22** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **13 of 22** default samples. Larger symbols indicate more samples at a site. **9** have only a place name. The PCA uses **22 fitted samples** and 36,971 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Continental shelf (North Sea to Baltic) | Belt Sea, Bornholm Basin, Gdansk Deep, Kattegat, North Sea | 13 | 13 | 13 |
| Iceland | Iceland | 9 | 9 | 0 |
| **Total** | | **22** | **22** | **13** |

**Place names without coordinates** · Iceland (9). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 separates the 9 Iceland fish from the 13 shelf fish. Within the shelf, PC2 follows sequencing depth (r = -0.89) and PC3 is driven by the lowest-depth fish (SAMEA6519833), so neither marks geography. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**22 of 22** pass sample QC. **22** enter the default cohort. 21 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 22 samples**. The [cohort table](unrelated.tsv) identifies the 22 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947347685.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947347685.1/vcfs/raw.vcf.gz.tbi) | 4.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947347685.1/callable_sites/callable_sites.bed) | 4.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947347685.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_947347685.1/qc/plink_input.vcf.gz.csi) | 17.1 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 22
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **21 samples** · [PRJEB36564](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB36564)
  - Weist P, Jentoft S, Tørresen OK, Schade FM, Pampoulie C, Krumme U, Hanel R (2022). The role of genomic signatures of directional selection and demographic history in the population structure of a marine teleost with high gene flow. Ecology and Evolution 12: e9602 (PMC9731920, PMID 36514551) [doi:10.1002/ece3.9602](https://doi.org/10.1002/ece3.9602) · [evidence](sample_qc/papers.md#prjeb36564)
- **1 sample** · [PRJEB36560](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB36560)
  - Weist P, Jentoft S, Tørresen OK, Schade FM, Pampoulie C, Krumme U, Hanel R (2022). The role of genomic signatures of directional selection and demographic history in the population structure of a marine teleost with high gene flow. Ecology and Evolution 12: e9602 (PMC9731920, PMID 36514551) [doi:10.1002/ece3.9602](https://doi.org/10.1002/ece3.9602) · [evidence](sample_qc/papers.md#prjeb36560)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8262](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8262) |
| Reference | fPlePla1.1 · `GCA_947347685.1` · paired RefSeq `GCF_947347685.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 53 sheet rows · 22 samples · 356 contigs |
| Depth | Median and range across all 22 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
