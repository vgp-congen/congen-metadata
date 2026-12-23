<!-- congen:begin body -->
# *Scatophagus argus*

**Reference assembly**  [GCA_020382885.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_020382885.1/) · **fScaArg1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**12 samples** · **90.4×** median depth (11.0–119.3×) · **24,443,300** sites · **1** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 1 sample is in the default cohort.

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **1 of 1** default samples. Larger symbols indicate more samples at a site. The PCA uses **6 fitted samples** and 26,869 SNPs. The detailed report includes 4 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Six unrelated QC-passing South China fish fit the axes and their eigenvalues are nearly equal (PC1-PC4 20-21% each), so no shared structure appears: PC1 only sets the shallow wild Beibu Bay fish apart from the farm fish; full siblings and the divergent Singapore reference are projected, the reference near the centre because these axes are fitted within the cluster.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| South China | China, unknown | 10 | 1 | 1 |
| Unassigned | Unknown | 2 | 0 | 0 |
| **Total** | | **12** | **1** | **1** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**10 of 12** pass sample QC. **1** enters the default cohort. 0 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Scatophagus argus muscle for genome seqeuncing and Hic](sample_qc/README.md#choosing-samples) | South China | QC failure |
| [WGS of Scatophagus argus:adult female_1 blood Illumina](sample_qc/decisions.md#dec9) | South China | sample type |
| [WGS of Scatophagus argus:adult female_2 blood Illumina](sample_qc/decisions.md#dec9) | South China | sample type |
| [WGS of Scatophagus argus:adult female_3 blood Illumina](sample_qc/decisions.md#dec9) | South China | sample type |
| [WGS of Scatophagus argus:adult male_1 blood Illumina](sample_qc/README.md#choosing-samples) | South China | sample type |
| [WGS of Scatophagus argus:adult male_2 blood Illumina](sample_qc/decisions.md#dec9) | South China | sample type |
| [WGS of Scatophagus argus:adult male_3 blood Illumina](sample_qc/decisions.md#dec9) | South China | sample type |
| [female Scatophagus argus](sample_qc/decisions.md#dec10) | South China | sample type |
| [male Scatophagus argus](sample_qc/README.md#choosing-samples) | South China | sample type |
| [Scatophagus argus](sample_qc/decisions.md#dec14) | Unassigned | QC failure |

**Excluded by design** · [SAMN12623616](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 12 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **1 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020382885.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020382885.1/vcfs/raw.vcf.gz.tbi) | 3.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020382885.1/callable_sites/callable_sites.bed) | 0.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020382885.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020382885.1/qc/plink_input.vcf.gz.csi) | 13.1 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 1
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **226.1 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_020382885.1
sample=SAMN17189441
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020382885.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020382885.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020382885.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **7 samples** · [PRJNA637812](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA637812)
  - Huang Y, Mustapha UF, Huang Y, Tian C, Yang W, Chen H, Deng S, Zhu C, Jiang D, Li G (2021). A Chromosome-Level Genome Assembly of the Spotted Scat (Scatophagus argus). Genome Biology and Evolution 13(6):evab092 [doi:10.1093/gbe/evab092](https://doi.org/10.1093/gbe/evab092) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna637812-1)
  - *no publication found* · 6 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna637812-2)
- **2 samples** · [PRJNA559409](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA559409)
  - Huang Y, Jiang D, Li M, Mustapha UF, Tian C, Chen H, Huang Y, Deng S, Wu T, Zhu C, Li G (2019). Genome Survey of Male and Female Spotted Scat (Scatophagus argus). Animals 9(12):1117 [doi:10.3390/ani9121117](https://doi.org/10.3390/ani9121117) · [evidence](sample_qc/papers.md#prjna559409)
- **1 sample** · [PRJNA1008551](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008551)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1008551)
- **1 sample** · [PRJNA688809](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA688809)
  - Pan C, Gao C, Chen T, Yang C, Zeng D, Feng P, Jiang W, Chen X, Peng M (2021). The complete mitochondrial genome of Scatophagus argus (Perciformes, Scatophagidae) from Beibu Bay and phylogenetic analysis. Mitochondrial DNA Part B 6(9):2544-2545 [doi:10.1080/23802359.2021.1959445](https://doi.org/10.1080/23802359.2021.1959445) · [evidence](sample_qc/papers.md#prjna688809)
- **1 sample** · [PRJNA936574](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA936574)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna936574)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 75038](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=75038) |
| Reference | fScaArg1.pri · `GCA_020382885.1` · paired RefSeq `GCF_020382885.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 12 sheet rows · 12 samples · 48 contigs |
| Depth | Median and range across all 12 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
