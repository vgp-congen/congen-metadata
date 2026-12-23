<!-- congen:begin body -->
# *Hemiscyllium ocellatum* · Epaulette shark

**Reference assembly**  [GCA_020745735.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_020745735.1/) · **sHemOce1.pat.X.cur.** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**12 samples** · **20.8×** median depth (11.3–48.6×) · **29,143,742** sites · **12** pass individual QC

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default cohort.** Wild or possibly wild samples passing QC were excluded for the following reasons.
> - 2 samples · parent of the genome individual (trio parent)
>
> [Review exclusions](sample_qc/README.md#choosing-samples)

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sample composition

No sample has coordinates for a map. 12 samples have a recorded place name. The [sample table](sample_qc.tsv) includes location notes for 12 samples.

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| captive | 10 | 10 |
| wild | 2 | 2 |

DNA quality among samples passing QC · **2** pass · **10** pass with notes

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 12 samples**. Select `qc = pass` in [sample_qc.tsv](sample_qc.tsv) to obtain the 12 passing samples. This selection can include relatives and individuals with ancestry flags.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1/vcfs/filtered.vcf.gz.tbi) | 4.4 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1/vcfs/raw.vcf.gz.tbi) | 3.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1/callable_sites/callable_sites.bed) | 33.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1/qc/plink_input.vcf.gz.csi) | 14.4 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the samples passing QC across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_qc.tsv` available locally. This reads the entire **4.4 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $2 == "pass" {print $1}' sample_qc.tsv > pass.txt
wc -l pass.txt   # expected 12

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1
bcftools view -S pass.txt -Oz -o hemiscyllium-ocellatum.pass.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index hemiscyllium-ocellatum.pass.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **733.9 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1
sample=SAMN22550098
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_020745735.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **11 samples** · [PRJNA900175](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA900175)
  - Sendell-Price AT, Tulenko FJ, Pettersson M, Kang D, Montandon M, Winkler S, et al., Currie PD, Burgess SM, Simakov O, Andersson L (2023). Low mutation rate in epaulette sharks is consistent with a slow rate of evolution in sharks. Nature Communications 14:6628 [doi:10.1038/s41467-023-42238-x](https://doi.org/10.1038/s41467-023-42238-x) · [evidence](sample_qc/papers.md#prjna900175)
- **1 sample** · [PRJNA1008657](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008657)
  - Sendell-Price AT, Tulenko FJ, Pettersson M, Kang D, Montandon M, Winkler S, et al., Currie PD, Burgess SM, Simakov O, Andersson L (2023). Low mutation rate in epaulette sharks is consistent with a slow rate of evolution in sharks. Nature Communications 14:6628 [doi:10.1038/s41467-023-42238-x](https://doi.org/10.1038/s41467-023-42238-x) · [evidence](sample_qc/papers.md#prjna1008657)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 170820](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=170820) |
| Reference | sHemOce1.pat.X.cur. · `GCA_020745735.1` · paired RefSeq `GCF_020745735.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 41 sheet rows · 12 samples · 1963 contigs |
| Depth | Median and range across all 12 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
