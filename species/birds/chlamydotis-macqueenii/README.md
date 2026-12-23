<!-- congen:begin body -->
# *Chlamydotis macqueenii* · Macqueen's bustard

**Reference assembly**  [GCA_036417535.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_036417535.1/) · **bChlMac1.mat** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**33 samples** · **18.8×** median depth (15.1–67.5×) · **25,692,823** sites · **31** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **30 of 31** default samples. Larger symbols indicate more samples at a site. **1** has no reported location. The PCA uses **33 fitted samples** and 42,656 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Genetic structure of passing birds: Israel, Eastern Kazakhstan and Mongolia separate on PC1 and PC2. All 33 are fitted; the two recorded second-degree pairs (P3744-P3800, N12078-N12108) sit at the ends of PC2, which shows family structure rather than populations, and the captive trio parents sit apart on PC3.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Eastern Kazakhstan | Kazakhstan | 11 | 11 | 11 |
| Israel | Israel | 5 | 5 | 5 |
| Mongolia | Mongolia | 14 | 14 | 14 |
| Unassigned | Unknown | 3 | 1 | 0 |
| **Total** | | **33** | **31** | **30** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [BGI_N324](https://www.ncbi.nlm.nih.gov/biosample/SAMN02324157/) | Unknown | Blood taken at Dubai Falcon Hospital, United Arab Emirates, from a privately held male stated to be originally wild caught. Capture locality not recorded. |

## Sample quality and selection

**33 of 33** pass sample QC. **31** enter the default cohort. 28 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

**Excluded by design** · [SAMN39296384](sample_qc/README.md#choosing-samples) · Parent of the reference individual · [SAMN39296385](sample_qc/README.md#choosing-samples) · Parent of the reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 33 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **31 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417535.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417535.1/vcfs/raw.vcf.gz.tbi) | 6.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417535.1/callable_sites/callable_sites.bed) | 2.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417535.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417535.1/qc/plink_input.vcf.gz.csi) | 24.7 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 31
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **446.0 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_036417535.1
sample=SAMN02324157
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417535.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417535.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417535.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **30 samples** · [PRJNA1338100](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1338100)
  - Hoareau TB, Collier KA, Miller MJ, Hingrat Y, Le Nuz E, Batbayar N, Hatzofe O, Mayrose A, Lesobre L (2026). Genome wide data recover hierarchical genetic structure and help define conservation units for the threatened Asian Houbara. Scientific Reports 16:3691 [doi:10.1038/s41598-025-33691-3](https://doi.org/10.1038/s41598-025-33691-3) · [evidence](sample_qc/papers.md#prjna1338100)
- **1 sample** · [PRJNA1140157](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1140157)
  - Formenti G, Absolon DE, Abueg LAL, Ackerman F, Al-Ajli FO, et al. (2026). The Vertebrate Genomes Project Phase I: A global reference genome resource. bioRxiv (preprint) [doi:10.64898/2026.06.24.732306](https://doi.org/10.64898/2026.06.24.732306) · [evidence](sample_qc/papers.md#prjna1140157)
- **1 sample** · [PRJNA1140158](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1140158)
  - Formenti G, Absolon DE, Abueg LAL, Ackerman F, Al-Ajli FO, et al. (2026). The Vertebrate Genomes Project Phase I: A global reference genome resource. bioRxiv (preprint) [doi:10.64898/2026.06.24.732306](https://doi.org/10.64898/2026.06.24.732306) · [evidence](sample_qc/papers.md#prjna1140158)
- **1 sample** · [PRJNA212891](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA212891)
  - Zhang G, Li B, Li C, Gilbert MTP, Jarvis ED, Wang J, The Avian Genome Consortium (2014). Comparative genomic data of the Avian Phylogenomics Project. GigaScience 3:26 [doi:10.1186/2047-217X-3-26](https://doi.org/10.1186/2047-217X-3-26) · [evidence](sample_qc/papers.md#prjna212891)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 187382](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=187382) |
| Reference | bChlMac1.mat · `GCA_036417535.1` · paired RefSeq `GCF_036417535.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 34 sheet rows · 33 samples · 329 contigs |
| Depth | Median and range across all 33 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
