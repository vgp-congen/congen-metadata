<!-- congen:begin body -->
# *Lemur catta* · Ring-tailed lemur

**Reference assembly**  [GCA_020740605.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_020740605.1/) · **mLemCat1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**12 samples** · **25.0×** median depth (21.3–48.1×) · **21,229,036** sites · **4** pass individual QC

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** No passing sample is classified as wild or possibly wild.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sample composition

No sample has coordinates for a map. The [sample table](sample_qc.tsv) includes location notes for 12 samples.

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| captive | 1 | 1 |
| captive (possible) | 10 | 2 |
| unknown | 1 | 1 |

DNA quality among samples passing QC · **3** pass · **1** pass with notes

**8 samples failed QC.** These include 8 duplicate records. [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 12 samples**. Select `qc = pass` in [sample_qc.tsv](sample_qc.tsv) to obtain the 4 passing samples. This selection can include relatives and individuals with ancestry flags.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/vcfs/filtered.vcf.gz.tbi) | 3.4 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/vcfs/raw.vcf.gz.tbi) | 2.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/callable_sites/callable_sites.bed) | 7.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/qc/plink_input.vcf.gz.csi) | 13.7 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the samples passing QC across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_qc.tsv` available locally. This reads the entire **3.4 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $2 == "pass" {print $1}' sample_qc.tsv > pass.txt
wc -l pass.txt   # expected 4

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1
bcftools view -S pass.txt -Oz -o lemur-catta.pass.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index lemur-catta.pass.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **405.4 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1
sample=SAMEA112483149
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **10 samples** · [PRJEB32376](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB32376)
  - Cagan A, Baez-Ortega A, Brzozowska N, et al. (2022) Somatic mutation rates scale with lifespan across mammals. Nature 604:517-524 [doi:10.1038/s41586-022-04618-z](https://doi.org/10.1038/s41586-022-04618-z) · [evidence](sample_qc/papers.md#prjeb32376)
- **1 sample** · [PRJEB59576](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB59576)
  - Kuderna LFK, Gao H, Janiak MC, et al. (2023) A global catalog of whole-genome diversity from 233 primate species. Science 380:906-913 [doi:10.1126/science.abn7829](https://doi.org/10.1126/science.abn7829) · [evidence](sample_qc/papers.md#prjeb59576)
- **1 sample** · [PRJNA1008634](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008634)
  - Palmada-Flores M, Orkin JD, Haase B, et al. (2022) A high-quality, long-read genome assembly of the endangered ring-tailed lemur (Lemur catta). GigaScience 11:giac026 [doi:10.1093/gigascience/giac026](https://doi.org/10.1093/gigascience/giac026) · [evidence](sample_qc/papers.md#prjna1008634)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9447](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9447) |
| Reference | mLemCat1.pri · `GCA_020740605.1` · paired RefSeq `GCF_020740605.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 35 sheet rows · 12 samples · 185 contigs |
| Depth | Median and range across all 12 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
