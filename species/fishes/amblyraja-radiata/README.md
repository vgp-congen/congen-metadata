<!-- congen:begin body -->
# *Amblyraja radiata* · Thorny skate

**Reference assembly**  [GCA_010909765.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_010909765.2/) · **sAmbRad1.1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**50 wild samples** · **23.4×** median depth (16.5–48.6×) · **195,960,383** sites · **47** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **44 of 47** default samples. Larger symbols indicate more samples at a site. **3** have only a place name. The PCA uses **47 fitted samples** and 31,898 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Northeast Atlantic | Greenland, Iceland, Norway | 28 | 27 | 26 |
| Northwest Atlantic | Canada, USA | 22 | 20 | 18 |
| **Total** | | **50** | **47** | **44** |

**Place names without coordinates** · Norway: Western Norway (1) · USA: Gulf of Maine (2). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 (14%) separates the Northeast and Northwest Atlantic clusters with no sample between; GN21823, recorded as Gulf of Maine, falls with the Northeast Atlantic. PC2 splits Northwest Atlantic samples, possibly by the chromosome 2 supergene (untested). [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**49 of 50** pass sample QC. **47** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [GN17945](sample_qc/decisions.md#dec5) | Northeast Atlantic | QC failure |
| [GN19413](sample_qc/decisions.md#dec6) | Northwest Atlantic | DNA quality |

**Excluded by design** · [SAMN09948523](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 50 samples**. The [cohort table](unrelated.tsv) identifies the 47 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/vcfs/filtered.vcf.gz.tbi) | 83.9 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/vcfs/raw.vcf.gz.tbi) | 59.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/callable_sites/callable_sites.bed) | 25.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/qc/plink_input.vcf.gz.csi) | 32.5 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **83.9 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 47

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2
bcftools view -S default.txt -Oz -o amblyraja-radiata.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index amblyraja-radiata.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,701.9 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2
sample=SAMN44979945
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **49 samples** · [PRJNA1189519](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1189519)
  - Lesturgie P, Denton JSS, Yang L, Corrigan S, Kneebone J, Laso-Jadart R, Lynghammar A, Fedrigo O, Mona S, Naylor GJP (2025). Short-term evolutionary implications of an introgressed size-determining supergene in a vulnerable population. Nature Communications 16:1096 [doi:10.1038/s41467-025-56126-z](https://doi.org/10.1038/s41467-025-56126-z) · [evidence](sample_qc/papers.md#prjna1189519)
- **1 sample** · [PRJNA1008113](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008113)
  - Rhie A, McCarthy SA, Fedrigo O, Damas J, Formenti G, Koren S et al. (2021). Towards complete and error-free genome assemblies of all vertebrate species. Nature 592:737-746 [doi:10.1038/s41586-021-03451-0](https://doi.org/10.1038/s41586-021-03451-0) · [evidence](sample_qc/papers.md#prjna1008113)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 386614](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=386614) |
| Reference | sAmbRad1.1.pri · `GCA_010909765.2` · paired RefSeq `GCF_010909765.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 55 sheet rows · 50 samples · 958 contigs |
| Depth | Median and range across all 50 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
