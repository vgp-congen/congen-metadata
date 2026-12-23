<!-- congen:begin body -->
# *Sminthopsis crassicaudata* · Fat-tailed dunnart

**Reference assembly**  [GCA_048593235.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_048593235.1/) · **ASM4859323v1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**13 samples** · **11.9×** median depth (8.2–49.5×) · **620,289,024** sites · **1** passes individual QC

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** No passing sample is classified as wild or possibly wild.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sample composition

<details>
<summary>Samples without coordinates (13)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519483/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E10 pooled embryos, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519484/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519485/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E12 pooled embryos, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519486/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519487/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E13 pooled embryos, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519488/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519489/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) E9 pooled embryos, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519490/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519481/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) adult female liver, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519482/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519491/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [E-MTAB-16076:Enzymatic methyl-seq of fat-tailed dunnart (Sminthopsis crassicaudata) sperm, biological replicate 2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA120519492/) | Unknown | Macquarie University breeding colony; the wild origin of the colony's founders is not documented. |
| [Scras1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26430055/) | Unknown | University of Melbourne research colony; the record's coordinates and country describe the colony's location, not a wild origin. The wild origin of the colony's founders is not documented. |

</details>

No sample has coordinates for a map. The sample table includes location notes for 13 samples.

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| captive | 13 | 1 |

DNA quality among samples passing QC · **1** pass with notes

**12 samples failed QC.** [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 13 samples**. Select `qc = pass` in the [sample table (TSV)](sample_metadata.tsv) to obtain the 1 passing samples. This selection can include relatives and individuals with ancestry flags.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048593235.1/vcfs/filtered.vcf.gz) | 50.7 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048593235.1/vcfs/raw.vcf.gz) | 50.5 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048593235.1/callable_sites/callable_sites.bed) | 13.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048593235.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048593235.1/qc/plink_input.vcf.gz.csi) | 13.5 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the samples passing QC across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **50.7 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $5 == "pass" {print $1}' sample_metadata.tsv > pass.txt
wc -l pass.txt   # expected 1

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048593235.1
bcftools view -S pass.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o sminthopsis-crassicaudata.pass.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index sminthopsis-crassicaudata.pass.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **563.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_048593235.1
sample=SAMN26430055
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048593235.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048593235.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_048593235.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **12 samples** · [PRJEB102787](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB102787)
  - Angeloni A, Hammond JM, Peters TJ, Reis ALM, Kemp L, Amos TG, Gamaarachchi H, Humphries S, Wilmott LA, Pal S, Masamsetti VP, Weatherstone M, Ip CK, Pazaky K, Steel A, Lyons R, Walters ED, Liu N, Tam P, Polo JM, Waters PD, Clark SJ, Richards LJ, Smith AD, Lee HJ, Deveson IW, Griffith OW, Skvortsova K (2026). DNA methylation reprogramming in marsupial embryos is restricted to the extraembryonic lineage. Nature Communications 17:7538 [doi:10.1038/s41467-026-73847-x](https://doi.org/10.1038/s41467-026-73847-x) · [evidence](sample_qc/papers.md#prjeb102787)
- **1 sample** · [PRJNA812859](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA812859)
  - Feigin C, Frankenberg S, Pask A (2022). A chromosome-scale hybrid genome assembly of the extinct Tasmanian tiger (Thylacinus cynocephalus). Genome Biology and Evolution 14(4):evac048 [doi:10.1093/gbe/evac048](https://doi.org/10.1093/gbe/evac048) · [evidence](sample_qc/papers.md#prjna812859)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9301](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9301) |
| Reference | ASM4859323v1 · `GCA_048593235.1` · paired RefSeq `GCF_048593235.1` |
| Pipeline | snpArcher ·  · ploidy None · heterozygosity prior None |
| Dataset | 48 sheet rows · 13 samples · 7 contigs |
| Depth | Median and range across all 13 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
