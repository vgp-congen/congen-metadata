<!-- congen:begin body -->
# *Lemur catta* · Ring-tailed lemur

**Reference assembly**  [GCA_020740605.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_020740605.1/) · **mLemCat1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**12 samples** · **4** pass individual QC · **36.1×** median depth among samples passing QC (30.5–48.1×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** No passing sample is classified as wild or possibly wild.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sample composition

<details>
<summary>Samples without coordinates (12)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [0ef7b7cc-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533100/) | Unknown | Sampled at necropsy by the Zoological Society of London (zoo). Birthplace and wild origin unknown. |
| [0f31beae-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533102/) | Unknown | Sampled at necropsy by the Zoological Society of London (zoo). Birthplace and wild origin unknown. |
| [0f4e6572-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533103/) | Unknown | Sampled at necropsy by the Zoological Society of London (zoo). Birthplace and wild origin unknown. |
| [0f86a4b4-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533105/) | Unknown | Sampled at necropsy by the Zoological Society of London (zoo). Birthplace and wild origin unknown. |
| [1015d670-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533110/) | Unknown | Sampled at necropsy by the Zoological Society of London (zoo). Birthplace and wild origin unknown. |
| [112b4c0c-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533120/) | Unknown | Sampled at necropsy by the Zoological Society of London (zoo). Birthplace and wild origin unknown. |
| [11470910-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533121/) | Unknown | Sampled at necropsy by the Zoological Society of London (zoo). Birthplace and wild origin unknown. |
| [11629d92-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533122/) | Unknown | Sampled at necropsy by the Zoological Society of London (zoo). Birthplace and wild origin unknown. |
| [117d6ef6-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533123/) | Unknown | Sampled at necropsy by the Zoological Society of London (zoo). Birthplace and wild origin unknown. |
| [11d25a38-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533126/) | Unknown | Sampled at necropsy by the Zoological Society of London (zoo). Birthplace and wild origin unknown. |
| [PD_0620](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112483149/) | Unknown | Origin unknown: the source study's per-sample metadata (Kuderna et al. 2023, Data S1) was not obtained. |
| [Ring-tailed lemur sample for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12621102/) | Unknown | Born at Copenhagen Zoo (11 March 2015) and sampled there post-mortem; the record coordinates mark the zoo. Wild origin of its lineage unknown. |

</details>

No sample has coordinates for a map. The sample table includes location notes for 12 samples.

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

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 12 samples**. Select `qc = pass` in the [sample table (TSV)](sample_metadata.tsv) to obtain the 4 passing samples. This selection can include relatives and individuals with ancestry flags.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/vcfs/filtered.vcf.gz.tbi) | 3.4 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/vcfs/raw.vcf.gz.tbi) | 2.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/callable_sites/callable_sites.bed) | 7.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/qc/plink_input.vcf.gz.csi) | 13.7 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the samples passing QC across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **3.4 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $5 == "pass" {print $1}' sample_metadata.tsv > pass.txt
wc -l pass.txt   # expected 4

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1
bcftools view -S pass.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o lemur-catta.pass.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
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

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020740605.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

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

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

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
| Depth | Median and range of mean mapped read depth across 4 samples passing individual QC |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
