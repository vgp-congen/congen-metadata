<!-- congen:begin body -->
# *Lateolabrax maculatus* · Spotted sea bass

**Reference assembly**  [GCA_031216445.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_031216445.1/) · **YSFRI_Lmacu_1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**105 samples** · **15.7×** median depth (8.2–105.1×) · **27,711,856** sites · **99** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **94 of 99** default samples. Larger symbols indicate more samples at a site. **5** have only a place name. The PCA uses **100 fitted samples** and 40,547 SNPs. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Beibu Gulf (BB) | China | 30 | 30 | 30 |
| Bohai (BH) | China, unknown | 37 | 35 | 30 |
| Intermediate (IM) | China | 34 | 34 | 34 |
| Unassigned | China, unknown | 4 | 0 | 0 |
| **Total** | | **105** | **99** | **94** |

**Place names without coordinates** · China (5). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Report PCA of passing fish: three clusters (Beibu Gulf, intermediate coast, Bohai); the Shenzhen fish, LY14 and the Shanghai testis fish fall with Bohai; YT15 is left out for a DNA quality concern. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**101 of 105** pass sample QC. **99** enter the default cohort. 96 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [YT15](sample_qc/decisions.md#dec10) | Bohai (BH) | DNA quality |
| [testis](sample_qc/decisions.md#dec13) | Bohai (BH) | sample type |
| [LM_0001](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [LM_OUC00001](sample_qc/decisions.md#dec14) | Unassigned | QC failure |
| [LN_1_clean.fq](sample_qc/decisions.md#dec19) | Unassigned | QC failure |
| [LY_1_clean.fq](sample_qc/decisions.md#dec19) | Unassigned | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 105 samples**. The [cohort table](unrelated.tsv) identifies the 99 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1/vcfs/filtered.vcf.gz.tbi) | 23.3 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1/vcfs/raw.vcf.gz.tbi) | 16.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1/callable_sites/callable_sites.bed) | 1.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1/qc/plink_input.vcf.gz.csi) | 62.3 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **23.3 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 99

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1
bcftools view -S default.txt -Oz -o lateolabrax-maculatus.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index lateolabrax-maculatus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **590.4 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1
sample=SAMN17882350
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_031216445.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **100 samples** · [PRJNA701455](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA701455)
  - Chen B, Zhou Z, Shi Y, Gong J, Li C, Zhou T, Li Y, Zhang D, Xu P (2023) Genome-wide evolutionary signatures of climate adaptation in spotted sea bass inhabiting different latitudinal regions. Evolutionary Applications 16:1029-1043 [doi:10.1111/eva.13551](https://doi.org/10.1111/eva.13551) · [evidence](sample_qc/papers.md#prjna701455)
- **2 samples** · [PRJNA625614](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA625614)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna625614)
- **1 sample** · [PRJNA320912](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA320912)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna320912)
- **1 sample** · [PRJNA407434](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA407434)
  - Chen B, Li Y, Peng W, Zhou Z, Shi Y, Pu F, Luo X, Chen L, Xu P (2019) Chromosome-level assembly of the Chinese seabass (Lateolabrax maculatus) genome. Frontiers in Genetics 10:275 [doi:10.3389/fgene.2019.00275](https://doi.org/10.3389/fgene.2019.00275) · [evidence](sample_qc/papers.md#prjna407434)
- **1 sample** · [PRJNA506801](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA506801)
  - Chen B, Li Y, Peng W, Zhou Z, Shi Y, Pu F, Luo X, Chen L, Xu P (2019) Chromosome-level assembly of the Chinese seabass (Lateolabrax maculatus) genome. Frontiers in Genetics 10:275 [doi:10.3389/fgene.2019.00275](https://doi.org/10.3389/fgene.2019.00275) · [evidence](sample_qc/papers.md#prjna506801)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 315492](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=315492) |
| Reference | YSFRI_Lmacu_1.1 · `GCA_031216445.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 106 sheet rows · 105 samples · 109 contigs |
| Depth | Median and range across all 105 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
