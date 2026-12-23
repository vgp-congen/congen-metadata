<!-- congen:begin body -->
# *Amblyraja radiata* · Thorny skate

**Reference assembly**  [GCA_010909765.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_010909765.2/) · **sAmbRad1.1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**50 wild samples** · **23.4×** median depth (16.5–48.6×) · **195,960,383** sites · **47** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **Autosome filtering for GCA_010909765.2** — Exclude chromosome 46 (`CM021411.1`), the X chromosome in thorny skate. The sequence labelled X (`CM021409.1`, SUPER_44) is autosomal. Keeping all numbered chromosomes would retain the X and drop an autosome. [Evidence](sample_qc/notes.md)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **44 of 47** default samples. Larger symbols indicate more samples at a site. **3** have only a place name. The PCA uses **47 fitted samples** and 31,898 SNPs.

PC1 (14%) separates the Northeast and Northwest Atlantic clusters with no sample between; GN21823, recorded as Gulf of Maine, falls with the Northeast Atlantic. Within the Northwest Atlantic, PC2 tracks the chromosome 2 supergene (r = 0.977 with local PC1 in 20 fitted skates). The publication notes show the result after removing this interval.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Northeast Atlantic | Greenland, Iceland, Norway | 28 | 27 | 26 |
| Northwest Atlantic | Canada, USA | 22 | 20 | 18 |
| **Total** | | **50** | **47** | **44** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [GN21821](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979991/) | USA: Gulf of Maine | The BioSample point (42.4343 N, 70.4812 W) is not used: the same point and place were submitted for GN21823, which the paper places in Western Norway, so the block is unreliable for each of the three. Gulf of Maine is supported by the record and the paper's sample counts. |
| [GN21822](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979992/) | USA: Gulf of Maine | The BioSample point (42.4343 N, 70.4812 W) is not used: the same point and place were submitted for GN21823, which the paper places in Western Norway, so the block is unreliable for each of the three. Gulf of Maine is supported by the record and the paper's sample counts. |
| [GN21823](https://www.ncbi.nlm.nih.gov/biosample/SAMN44979993/) | Norway: Western Norway | Inferred correction. The BioSample gives Gulf of Maine (42.4343 N, 70.4812 W), the same block as GN21821 and GN21822. Lesturgie et al. 2025 sequenced one Western Norway animal that their tables do not name; sample counts, sequencing volumes and this animal's Northeast Atlantic genetic cluster identify GN21823 as that animal. No coordinates are published for it. |

## Sample quality and selection

**49 of 50** pass sample QC. **47** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-23. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [GN17945](sample_qc/decisions.md#dec5) | Northeast Atlantic | QC failure |
| [GN19413](sample_qc/decisions.md#dec6) | Northwest Atlantic | DNA quality |

**Excluded by design** · [SAMN09948523](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [Which chromosome should I exclude?](sample_qc/notes.md#which-chromosome-should-i-exclude)
- [Why does PC2 split the Northwest Atlantic skates?](sample_qc/notes.md#why-does-pc2-split-the-northwest-atlantic-skates)
- [Inferred supergene genotypes](sample_qc/notes.md#inferred-supergene-genotypes)

## Getting the data

The VCFs contain **all 50 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **47 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/vcfs/filtered.vcf.gz.tbi) | 83.9 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/vcfs/raw.vcf.gz.tbi) | 59.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/callable_sites/callable_sites.bed) | 25.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/qc/plink_input.vcf.gz.csi) | 32.5 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **83.9 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 47

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o amblyraja-radiata.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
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

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_010909765.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **49 samples** · [PRJNA1189519](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1189519)
  - Lesturgie P, Denton JSS, Yang L, Corrigan S, Kneebone J, Laso-Jadart R, Lynghammar A, Fedrigo O, Mona S, Naylor GJP (2025). Short-term evolutionary implications of an introgressed size-determining supergene in a vulnerable population. Nature Communications 16:1096 [doi:10.1038/s41467-025-56126-z](https://doi.org/10.1038/s41467-025-56126-z) · [evidence](sample_qc/papers.md#prjna1189519)
- **1 sample** · [PRJNA1008113](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008113)
  - Rhie A, McCarthy SA, Fedrigo O, Damas J, Formenti G, Koren S et al. (2021). Towards complete and error-free genome assemblies of all vertebrate species. Nature 592:737-746 [doi:10.1038/s41586-021-03451-0](https://doi.org/10.1038/s41586-021-03451-0) · [evidence](sample_qc/papers.md#prjna1008113)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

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
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
