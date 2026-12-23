<!-- congen:begin body -->
# *Thunnus albacares* · Yellowfin tuna

**Reference assembly**  [GCA_914725855.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_914725855.1/) · **fThuAlb1.1** · Chromosome level &nbsp; · &nbsp; ⚠️ [GenomeArk validation pass with notes](VALIDATION.md)

**11 wild samples** · **14.8×** median depth (10.7–134.7×) · **25,562,549** sites · **7** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!NOTE]
> **GenomeArk validation · PASS WITH NOTES**
> - [F025](../../../CHECKS.md#f025) · GCA_914725855.1 is on the older congen list but not the VGP ordinal list
> [Full report](VALIDATION.md)

> [!WARNING]
> Only 7 samples are in the default cohort.

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **7** have only a place name. The PCA uses **7 fitted samples** and 53,080 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Arabian Sea | Western Indian Ocean | 1 | 1 | 0 |
| Atlantic | Cabo Verde, Cote d'Ivoire, Northwest Atlantic Ocean, USA | 8 | 5 | 0 |
| Indo-Pacific | Australia, Japan | 2 | 1 | 0 |
| **Total** | | **11** | **7** | **0** |

**Place names without coordinates** · Cabo Verde: Mindelo (1) · Cote d'Ivoire: Abidjan (1) · Japan: Sagami Bay (1) · Northwest Atlantic Ocean (2) · USA: Gulf of Mexico (1) · Western Indian Ocean (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PCA of the seven passing fish without concerns: with one or two fish per site the axes mostly separate individuals, so read structure from the paper rather than these positions. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**8 of 11** pass sample QC. **7** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [CAP247](sample_qc/README.md#choosing-samples) | Atlantic | QC failure |
| [IVO014](sample_qc/README.md#choosing-samples) | Atlantic | QC failure |
| [YFTg_2](sample_qc/README.md#choosing-samples) | Atlantic | QC failure |

**Excluded by design** · [SAMEA8654761](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 11 samples**. The [cohort table](unrelated.tsv) identifies the 7 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/vcfs/raw.vcf.gz.tbi) | 2.9 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/callable_sites/callable_sites.bed) | 2.4 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/qc/plink_input.vcf.gz.csi) | 11.9 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 7
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **125.2 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1
sample=SAMEA4032485
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_914725855.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **8 samples** · [PRJEB14402](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB14402)
  - Barth JMI, Damerau M, Matschiner M, Jentoft S, Hanel R. 2017. Genomic differentiation and demographic histories of Atlantic and Indo-Pacific yellowfin tuna (Thunnus albacares) populations. Genome Biology and Evolution 9(4):1084-1098. Supplementary material (Figs S1-S4, Tables S1-S6) in evx067_Supp.pdf [doi:10.1093/gbe/evx067](https://doi.org/10.1093/gbe/evx067) · [evidence](sample_qc/papers.md#prjeb14402)
- **2 samples** · [PRJNA504596](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA504596)
  - Dimens PV, Jones KL, Margulies D, Scholey V, Cusatti S, McPeak B, Hildahl TE, Saillant EAE. 2024. Genomic resources for the yellowfin tuna Thunnus albacares. Molecular Biology Reports 51:232 [doi:10.1007/s11033-023-09117-6](https://doi.org/10.1007/s11033-023-09117-6) · [evidence](sample_qc/papers.md#prjna504596)
- **1 sample** · [PRJEB45133](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB45133)
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb45133)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · pass with notes on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8236](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8236) |
| Reference | fThuAlb1.1 · `GCA_914725855.1` · paired RefSeq `GCF_914725855.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 31 sheet rows · 11 samples · 69 contigs |
| Depth | Median and range across all 11 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
