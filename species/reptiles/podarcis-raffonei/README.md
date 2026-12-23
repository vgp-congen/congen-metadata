<!-- congen:begin body -->
# *Podarcis raffonei* · Aeolian wall lizard

**Reference assembly**  [GCA_027172205.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_027172205.1/) · **rPodRaf1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**21 wild samples** · **17.3×** median depth (9.7–27.9×) · **9,439,207** sites · **18** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **18 of 18** default samples. Larger symbols indicate more samples at a site. The PCA uses **18 fitted samples** and 58,537 SNPs. The detailed report includes 2 additional projections.

Ten Strombolicchio and eight La Canna animals fit the axes; LC11 and LC13, the separate partners of LC08 and LC03, are projected and sit on the La Canna cluster, and ST03 is left out (DNA quality concern). PC1 (92%) is the islet split. The small remaining axes lie within Strombolicchio: PC2 sets the chromosome-10 carriers (DB26218, ST02, DB26087, DB26056) against the two ~10x animals ST04 and ST05.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| La Canna | Italy | 10 | 8 | 8 |
| Strombolicchio | Italy | 11 | 10 | 10 |
| **Total** | | **21** | **18** | **18** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**21 of 21** pass sample QC. **18** enter the default cohort. 17 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [LC11](sample_qc/decisions.md#dec12) | La Canna | relatedness |
| [LC13](sample_qc/decisions.md#dec12) | La Canna | relatedness |
| [ST03](sample_qc/README.md#choosing-samples) | Strombolicchio | DNA quality |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 21 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **18 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027172205.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027172205.1/vcfs/raw.vcf.gz.tbi) | 1.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027172205.1/callable_sites/callable_sites.bed) | 8.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027172205.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027172205.1/qc/plink_input.vcf.gz.csi) | 17.3 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 18
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **243.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_027172205.1
sample=SAMN18355762
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027172205.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027172205.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027172205.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **20 samples** · [PRJNA1089471](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1089471)
  - Gabrielli M, Benazzo A, Biello R, Iannucci A, Salvi D, Ficetola GF, Ciofi C, Trucchi E, Bertorelle G (2026) The relationship between genomic variation and genetic load: insights from small island populations. Heredity [doi:10.1038/s41437-026-00835-8](https://doi.org/10.1038/s41437-026-00835-8) · [evidence](sample_qc/papers.md#prjna1089471)
- **1 sample** · [PRJNA715201](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA715201)
  - Yang W, Feiner N, Pinho C, While GM, Kaliontzopoulou A, Harris DJ, Salvi D, Uller T (2021) Extensive introgression and mosaic genomes of Mediterranean endemic lizards. Nature Communications 12:2762 [doi:10.1038/s41467-021-22949-9](https://doi.org/10.1038/s41467-021-22949-9) · [evidence](sample_qc/papers.md#prjna715201)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 65483](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=65483) |
| Reference | rPodRaf1.pri · `GCA_027172205.1` · paired RefSeq `GCF_027172205.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 21 sheet rows · 21 samples · 27 contigs |
| Depth | Median and range across all 21 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
