<!-- congen:begin body -->
# *Trachurus trachurus* · Atlantic horse mackerel

**Reference assembly**  [GCA_905171665.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_905171665.2/) · **fTraTra1.2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**12 wild samples** · **91.4×** median depth (19.3–122.5×) · **42,076,196** sites · **1** passes individual QC

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default cohort.** Wild or possibly wild samples passing QC were excluded for the following reasons.
> - 1 sample · genome individual (mapped assembly animal)
>
> [Review exclusions](sample_qc/README.md#choosing-samples)

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sample composition

[![Sampling locations by population](overview.png)](overview.png)

The map covers **12 of 12 sequenced samples**, including samples outside QC. Larger symbols indicate more samples at a site.

| Population | Sequenced | Pass QC |
|---|---:|---:|
| Atlantic | 10 | 0 |
| Western Mediterranean (Alboran Sea) | 1 | 0 |
| Unassigned | 1 | 1 |
| **Total** | **12** | **1** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| wild | 12 | 1 |

DNA quality among samples passing QC · **1** pass

**11 samples failed QC.** [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 12 samples**. Select `qc = pass` in the [sample table (TSV)](sample_metadata.tsv) to obtain the 1 passing samples. This selection can include relatives and individuals with ancestry flags. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_905171665.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_905171665.2/vcfs/raw.vcf.gz.tbi) | 6.6 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_905171665.2/callable_sites/callable_sites.bed) | 6.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_905171665.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_905171665.2/qc/plink_input.vcf.gz.csi) | 15.6 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the samples passing QC</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $5 == "pass" {print $1}' sample_metadata.tsv > pass.txt
wc -l pass.txt   # expected 1
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **398.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_905171665.2
sample=SAMEA7524436
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_905171665.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_905171665.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_905171665.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **11 samples** · [PRJNA957442](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA957442)
  - Fuentes-Pardo AP, Farrell ED, Pettersson ME, Sprehn CG, Andersson L (2023) The genomic basis and environmental correlates of local adaptation in the Atlantic horse mackerel (Trachurus trachurus). Evolutionary Applications 16(6):1201-1219 [doi:10.1111/eva.13559](https://doi.org/10.1111/eva.13559) · [evidence](sample_qc/papers.md#prjna957442)
- **1 sample** · [PRJEB42236](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB42236)
  - Genner M, Collins R, Wellcome Sanger Institute Tree of Life programme, Wellcome Sanger Institute Scientific Operations: DNA Pipelines collective, Tree of Life Core Informatics collective, Darwin Tree of Life Consortium (2022) The genome sequence of the Atlantic horse mackerel, Trachurus trachurus (Linnaeus 1758). Wellcome Open Research 7:118 [doi:10.12688/wellcomeopenres.17813.1](https://doi.org/10.12688/wellcomeopenres.17813.1) · [evidence](sample_qc/papers.md#prjeb42236)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 36212](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=36212) |
| Reference | fTraTra1.2 · `GCA_905171665.2` · paired RefSeq `GCF_905171665.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 12 sheet rows · 12 samples · 153 contigs |
| Depth | Median and range across all 12 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
