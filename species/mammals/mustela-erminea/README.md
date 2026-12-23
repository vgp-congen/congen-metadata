<!-- congen:begin body -->
# *Mustela erminea* · Ermine

**Reference assembly**  [GCA_009829155.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_009829155.1/) · **mMusErm1.Pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**13 wild samples** · **16.6×** median depth (8.9–62.4×) · **58,586,370** sites · **3** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 3 samples are in the default cohort.

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC1](sample_qc/decisions.md#dec1) · Should this review follow the split of Mustela erminea sensu lato into M. erminea, M. richardsonii and M. haidarum, failing the North American samples identified as the latter two as other species? *interim: yes. BC, REV, VT, ANN, KUP and NM fail as other species: Mustela richardsonii and POW as other species: Mustela haidarum (direct identification by voucher-matched GenBank records and P2, NCBI Taxonomy names, genome-wide separation from the Eurasian M. erminea); SYT and YTAK, admixed between the East and Beringian lineages, pass QC with the named hybrid flag (DEC2) and stay out of the default cohort. If the dataset is meant as M. erminea sensu lato, all nine would pass with lineage notes and the default cohort would be rebuilt.* (9 samples)

## Sampling and population structure

[![Sampling locations](overview.png)](overview.png)

The map shows **1 of 3** default samples. Larger symbols indicate more samples at a site. **2** have only a place name.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Asian M. erminea (Beringian lineage) | Mongolia, Russia | 3 | 3 | 1 |
| East lineage (M. richardsonii under DEC1) | Canada, USA | 5 | 0 | 0 |
| North Pacific Coast island lineage (M. haidarum under DEC1) | USA | 1 | 0 | 0 |
| Unassigned | Canada, New Zealand | 3 | 0 | 0 |
| West lineage (M. richardsonii under DEC1) | USA | 1 | 0 | 0 |
| **Total** | | **13** | **3** | **1** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [Mustela erminea (E26) from Republic of Sakha, Russia](https://www.ncbi.nlm.nih.gov/biosample/SAMN43185092/) | Russia: Republic of Sakha | — |
| [Mustela erminea (T136) from Khandyga, Republic of Sakha, Russia](https://www.ncbi.nlm.nih.gov/biosample/SAMN43185091/) | Russia: Republic of Sakha, Khandyga | — |

## Sample quality and selection

**6 of 13** pass sample QC. **3** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [MSB148962](sample_qc/README.md#choosing-samples) | East lineage (M. richardsonii under DEC1) | QC failure |
| [MSB149365](sample_qc/README.md#choosing-samples) | East lineage (M. richardsonii under DEC1) | QC failure |
| [MSB152905](sample_qc/README.md#choosing-samples) | East lineage (M. richardsonii under DEC1) | QC failure |
| [MSB199855](sample_qc/decisions.md#dec7) | East lineage (M. richardsonii under DEC1) | QC failure |
| [MSB43333](sample_qc/README.md#choosing-samples) | East lineage (M. richardsonii under DEC1) | QC failure |
| [MSB221783](sample_qc/README.md#choosing-samples) | North Pacific Coast island lineage (M. haidarum under DEC1) | QC failure |
| [MSB144524](sample_qc/README.md#choosing-samples) | West lineage (M. richardsonii under DEC1) | QC failure |
| [MSB145234](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [MSB215111](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |

**Excluded by design** · [SAMN12611999](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 13 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **3 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/vcfs/raw.vcf.gz.tbi) | 7.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/callable_sites/callable_sites.bed) | 4.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/qc/plink_input.vcf.gz.csi) | 12.4 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 3
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **513.3 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1
sample=SAMN08874303
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009829155.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **10 samples** · [PRJNA448954](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA448954)
  - Colella JP, Lan T, Schuster SC, Talbot SL, Cook JA, Lindqvist C (2018). Whole-genome analysis of Mustela erminea finds that pulsed hybridization impacts evolution at high-latitudes. Communications Biology 1:51 [doi:10.1038/s42003-018-0058-y](https://doi.org/10.1038/s42003-018-0058-y) · [evidence](sample_qc/papers.md#prjna448954)
- **2 samples** · [PRJNA1146985](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1146985)
  - Totikov A, Tomarovsky A, Perelman P, et al. (2026). Comparative Genomics and Phylogenomics of the Mustelinae Lineage (Mustelidae, Carnivora). Genome Biology and Evolution 18(3):evag014 [doi:10.1093/gbe/evag014](https://doi.org/10.1093/gbe/evag014) · [evidence](sample_qc/papers.md#prjna1146985)
- **1 sample** · [PRJNA1008644](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008644)
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjna1008644)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 36723](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=36723) |
| Reference | mMusErm1.Pri · `GCA_009829155.1` · paired RefSeq `GCF_009829155.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 14 sheet rows · 13 samples · 94 contigs |
| Depth | Median and range across all 13 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
