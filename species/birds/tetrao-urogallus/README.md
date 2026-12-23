<!-- congen:begin body -->
# *Tetrao urogallus* · Western capercaillie

**Reference assembly**  [GCA_951394365.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_951394365.1/) · **bTetUro1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**15 samples** · **47.0×** median depth (34.2–50.1×) · **6,456,550** sites · **13** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **12 of 13** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. The PCA uses **15 fitted samples** and 50,984 SNPs. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Alps | Austria | 5 | 5 | 4 |
| Balkans (Rhodope) | Bulgaria | 5 | 5 | 5 |
| Unassigned | Unknown | 2 | 0 | 0 |
| Western Carpathians | Slovakia | 2 | 2 | 2 |
| Western boreal (Sweden) | Sweden | 1 | 1 | 1 |
| **Total** | | **15** | **13** | **12** |

**Place names without coordinates** · Austria: Alps (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Genetic structure: Bulgaria separates on PC1; PC2 separates the Austrian from the Slovak birds, with hatching-station juvenile SAMEA111437141 between them; PC3 isolates the strongly inbred Austrian SAMEA111437135. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**15 of 15** pass sample QC. **13** enter the default cohort. 12 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [26786](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [26796](sample_qc/README.md#choosing-samples) | Unassigned | sample type |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 15 samples**. The [cohort table](unrelated.tsv) identifies the 13 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_951394365.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_951394365.1/vcfs/raw.vcf.gz.tbi) | 933.7 MiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_951394365.1/callable_sites/callable_sites.bed) | 1.3 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_951394365.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_951394365.1/qc/plink_input.vcf.gz.csi) | 14.5 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 13
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **236.4 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_951394365.1
sample=SAMEA111437128
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_951394365.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_951394365.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_951394365.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **15 samples** · [PRJEB58761](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB58761)
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb58761)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 100830](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=100830) |
| Reference | bTetUro1.1 · `GCA_951394365.1` · paired RefSeq `GCF_951394365.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 15 sheet rows · 15 samples · 318 contigs |
| Depth | Median and range across all 15 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
