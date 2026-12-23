<!-- congen:begin body -->
# *Archocentrus centrarchus* · Flier cichlid

**Reference assembly**  [GCA_007364275.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_007364275.2/) · **fArcCen1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**24 samples** · **21.3×** median depth (0.4–40.6×) · **10,490,150** sites · **20** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **20** have only a place name. The PCA uses **20 fitted samples** and 47,988 SNPs.

PC1 (11%) separates the Lake Managua and Lake Xiloá fish completely, as the published interlake divergence predicts; PC2 splits Managua five against five but is barely stronger than the noise axes (see calls.md). The F1 female is left out because of its DNA quality concern.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Lake Managua | Nicaragua | 10 | 10 | 0 |
| Lake Xiloá | Nicaragua | 10 | 10 | 0 |
| Unassigned | Nicaragua, unknown | 4 | 0 | 0 |
| **Total** | | **24** | **20** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (20)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [ArhcCentr_Managua_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993257/) | Nicaragua: Lake Managua | — |
| [ArhcCentr_Managua_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993258/) | Nicaragua: Lake Managua | — |
| [ArhcCentr_Managua_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993259/) | Nicaragua: Lake Managua | — |
| [ArhcCentr_Managua_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993260/) | Nicaragua: Lake Managua | — |
| [ArhcCentr_Managua_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993261/) | Nicaragua: Lake Managua | — |
| [ArhcCentr_Managua_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993262/) | Nicaragua: Lake Managua | — |
| [ArhcCentr_Managua_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993263/) | Nicaragua: Lake Managua | — |
| [ArhcCentr_Managua_08](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993264/) | Nicaragua: Lake Managua | — |
| [ArhcCentr_Managua_09](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993265/) | Nicaragua: Lake Managua | — |
| [ArhcCentr_Managua_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993266/) | Nicaragua: Lake Managua | — |
| [ArhcCentr_Xiloa_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993267/) | Nicaragua: Lake Xiloá | — |
| [ArhcCentr_Xiloa_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993268/) | Nicaragua: Lake Xiloá | — |
| [ArhcCentr_Xiloa_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993269/) | Nicaragua: Lake Xiloá | — |
| [ArhcCentr_Xiloa_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993270/) | Nicaragua: Lake Xiloá | — |
| [ArhcCentr_Xiloa_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993271/) | Nicaragua: Lake Xiloá | — |
| [ArhcCentr_Xiloa_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993272/) | Nicaragua: Lake Xiloá | — |
| [ArhcCentr_Xiloa_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993273/) | Nicaragua: Lake Xiloá | — |
| [ArhcCentr_Xiloa_08](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993274/) | Nicaragua: Lake Xiloá | — |
| [ArhcCentr_Xiloa_09](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993275/) | Nicaragua: Lake Xiloá | — |
| [ArhcCentr_Xiloa_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN16993276/) | Nicaragua: Lake Xiloá | — |

</details>

## Sample quality and selection

**21 of 24** pass sample QC. **20** enter the default cohort. 19 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Flyer cichlid](sample_qc/README.md#choosing-samples) | Unassigned | DNA quality |
| [pool_2](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [pool_4](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [pool_5](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 24 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **20 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

> [!WARNING]
> **Recalculate allele frequencies after changing samples or masking genotypes.** The original `INFO/AF` and other site statistics can still describe the full release. Run [bcftools +fill-tags](https://samtools.github.io/bcftools/howtos/plugin.fill-tags.html) on the final genotypes before filtering by frequency or missingness.
>
> For an existing subset, run
> ```bash
> bcftools +fill-tags subset.vcf.gz -Oz -o subset.updated.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
> bcftools index subset.updated.vcf.gz
> ```
>
> This updates allele counts, allele number, allele frequencies, called sample count and missing fraction. Other annotations such as `INFO/DP`, genotype likelihoods and site quality are unchanged. Check their meaning before reuse.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_007364275.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_007364275.2/vcfs/raw.vcf.gz.tbi) | 2.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_007364275.2/callable_sites/callable_sites.bed) | 5.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_007364275.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_007364275.2/qc/plink_input.vcf.gz.csi) | 20.0 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 20
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **249.3 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_007364275.2
sample=SAMN16993257
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_007364275.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_007364275.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_007364275.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **20 samples** · [PRJNA682530](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA682530)
  - Xiong P, Hulsey CD, Fruciano C, Wong WY, Nater A, Kautt AF, Simakov O, Pippel M, Kuraku S, Meyer A, Franchini P. 2021. The comparative genomic landscape of adaptive radiation in crater lake cichlid fishes. Molecular Ecology 30(4):955-972. Supporting information MEC-30-955-s002.xlsx (Tables S1-S15) cited as P1:Table S1 etc. [doi:10.1111/mec.15774](https://doi.org/10.1111/mec.15774) · [evidence](sample_qc/papers.md#prjna682530)
- **3 samples** · [PRJNA376394](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA376394)
  - Franchini P, Monné Parera D, Kautt AF, Meyer A. 2017. quaddRAD: a new high-multiplexing and PCR duplicate removal ddRAD protocol produces novel evolutionary insights in a nonradiating cichlid lineage. Molecular Ecology 26(10):2783-2795 [doi:10.1111/mec.14077](https://doi.org/10.1111/mec.14077) · [evidence](sample_qc/papers.md#prjna376394)
- **1 sample** · [PRJNA682377](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA682377)
  - Xiong P, Hulsey CD, Fruciano C, Wong WY, Nater A, Kautt AF, Simakov O, Pippel M, Kuraku S, Meyer A, Franchini P. 2021. The comparative genomic landscape of adaptive radiation in crater lake cichlid fishes. Molecular Ecology 30(4):955-972. Supporting information MEC-30-955-s002.xlsx (Tables S1-S15) cited as P1:Table S1 etc. [doi:10.1111/mec.15774](https://doi.org/10.1111/mec.15774) · [evidence](sample_qc/papers.md#prjna682377)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 63155](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=63155) |
| Reference | fArcCen1 · `GCA_007364275.2` · paired RefSeq `GCF_007364275.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 24 sheet rows · 24 samples · 189 contigs |
| Depth | Median and range across all 24 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
