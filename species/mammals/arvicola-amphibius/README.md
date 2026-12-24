<!-- congen:begin body -->
# *Arvicola amphibius* · Eurasian water vole

**Reference assembly**  [GCA_903992535.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_903992535.2/) · **mArvAmp1.2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**29 samples** · **9** in the default cohort · **25.3×** median cohort depth (18.0–27.4×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 9 samples are in the default cohort.

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **9** have only a place name. The PCA uses **12 fitted samples** and 64,978 SNPs. The detailed report includes 2 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 (46%) separates Aberdeen from the English animals. PC2 distinguishes DG_Ash from the Wildwood animals. Two Aberdeen siblings are projected (hollow). AV1853 and the PRJEB94947 duplicates are omitted.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| England (south-east) | United Kingdom, unknown | 5 | 2 | 0 |
| Scotland (Aberdeen) | United Kingdom | 10 | 7 | 0 |
| Unassigned | United Kingdom, unknown | 14 | 0 | 0 |
| **Total** | | **29** | **9** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (9)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [Sample_11-DG_IOG](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818198/) | United Kingdom: England, Kent, Isle of Grain | Held at Coombeshead Rewilding, Devon. The record says it was originally from Isle of Grain, Kent: the wild origin of the animal or of its captive line. |
| [Sample_12-AV1848](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818199/) | United Kingdom: Scotland, Aberdeen | — |
| [Sample_13-AV1844](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818200/) | United Kingdom: Scotland, Aberdeen | — |
| [Sample_14-DG_Ash](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818201/) | United Kingdom: England, Kent, Ashford | Held at Coombeshead Rewilding, Devon. The record says it was originally from Ashford, Kent: the wild origin of the animal or of its captive line. |
| [Sample_2-AV1849](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818189/) | United Kingdom: Scotland, Aberdeen | — |
| [Sample_5-AV1852](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818192/) | United Kingdom: Scotland, Aberdeen | — |
| [Sample_6-AV1838](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818193/) | United Kingdom: Scotland, Aberdeen | — |
| [Sample_7-AV1830](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818194/) | United Kingdom: Scotland, Aberdeen | — |
| [Sample_9-AV1822](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818196/) | United Kingdom: Scotland, Aberdeen | — |

</details>

## Sample quality and selection

**15 of 29** pass sample QC. **9** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-24. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (19)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Sample_1-WW_M](sample_qc/README.md#choosing-samples) | England (south-east) | sample type |
| [Sample_10-WW_F](sample_qc/decisions.md#dec9) | England (south-east) | sample type |
| [Sample_3-AV1853](sample_qc/decisions.md#dec19) | Scotland (Aberdeen) | DNA quality |
| [Sample_4-AV1846](sample_qc/decisions.md#dec7) | Scotland (Aberdeen) | relatedness |
| [Sample_8-AV1845](sample_qc/decisions.md#dec7) | Scotland (Aberdeen) | relatedness |
| [PRJEB94947-AV1822](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1830](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1838](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1844](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1845](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1846](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1848](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1849](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1852](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1853](sample_qc/decisions.md#dec19) | Unassigned | QC failure |
| [PRJEB94947-DG_Ash](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-DG_IOG](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-WW_F](sample_qc/decisions.md#dec9) | Unassigned | QC failure |
| [PRJEB94947-WW_M](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

**Excluded by design** · [SAMEA994740](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [English water voles and conservation breeding](sample_qc/notes.md#english-water-voles-and-conservation-breeding)
- [Evidence of low-level cross-sample contamination in AV1853](sample_qc/notes.md#evidence-of-low-level-cross-sample-contamination-in-av1853)
- [Relatedness within the Aberdeen population](sample_qc/notes.md#relatedness-within-the-aberdeen-population)
- [Duplicate sequencing submissions](sample_qc/notes.md#duplicate-sequencing-submissions)
- [Reference individual and sex chromosomes](sample_qc/notes.md#reference-individual-and-sex-chromosomes)

## Getting the data

The VCFs contain **all 29 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **9 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/vcfs/raw.vcf.gz.tbi) | 7.2 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/callable_sites.bed) | 4.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/plink_input.vcf.gz.csi) | 21.9 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 9
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **672.6 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2
sample=SAMEA117818189
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **14 samples** · [PRJEB86998](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB86998)
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb86998)
- **14 samples** · [PRJEB94947](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB94947)
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb94947)
- **1 sample** · [PRJEB22206](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB22206)
  - Carpenter AI, Smith M, Corton C, Oliver K, Skelton J, Betteridge E, Doulcan J, Quail MA, McCarthy SA, Uliano Da Silva M, Howe K, Torrance J, Wood J, Pelan S, Sims Y, Tricomi FF, Challis R, Threlfall J, Mead D, Blaxter M (2021). The genome sequence of the European water vole, Arvicola amphibius Linnaeus 1758. Wellcome Open Research 6:162 [doi:10.12688/wellcomeopenres.16753.1](https://doi.org/10.12688/wellcomeopenres.16753.1) · [evidence](sample_qc/papers.md#prjeb22206)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 1047088](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=1047088) |
| Reference | mArvAmp1.2 · `GCA_903992535.2` · paired RefSeq `GCF_903992535.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 31 sheet rows · 29 samples · 215 contigs |
| Depth | Median and range of mean mapped read depth across 9 samples in the default cohort |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
