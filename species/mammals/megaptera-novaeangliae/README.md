<!-- congen:begin body -->
# *Megaptera novaeangliae* · Humpback whale

**Reference assembly**  [GCA_041834305.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_041834305.1/) · **ASM4183430v1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**16 samples** · **12.8×** median depth (7.2–36.4×) · **277,458,713** sites · **3** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 3 samples are in the default cohort.

## Sampling and population structure

No default samples have coordinates. **1** has only a place name. **2** have no reported location.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| North Atlantic | Gulf of Maine, North Atlantic Ocean | 2 | 1 | 0 |
| Southern Ocean | Southern Ocean | 12 | 0 | 0 |
| Unassigned | Unknown | 2 | 2 | 0 |
| **Total** | | **16** | **3** | **0** |

**Place names without coordinates** · North Atlantic Ocean (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv)

## Sample quality and selection

**3 of 16** pass sample QC. **3** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (13)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Salt](sample_qc/README.md#choosing-samples) | North Atlantic | QC failure |
| [SG07](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG15](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG26](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG36](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG37](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG38](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG39](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG42](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG44](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG45](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG51](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |
| [SG54](sample_qc/decisions.md#dec2) | Southern Ocean | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 16 samples**. The [cohort table](unrelated.tsv) identifies the 3 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1/vcfs/filtered.vcf.gz.tbi) | 38.8 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1/vcfs/raw.vcf.gz.tbi) | 26.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1/callable_sites/callable_sites.bed) | 8.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1/qc/plink_input.vcf.gz.csi) | 11.8 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **38.8 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 3

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1
bcftools view -S default.txt -Oz -o megaptera-novaeangliae.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index megaptera-novaeangliae.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **425.4 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1
sample=SAMN07201759
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_041834305.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **12 samples** · [PRJNA1250286](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1250286)
  - Furni F, Bérubé M, Suárez-Menéndez M, Secchi ER, Reeves RR, Robbins J, Speller CF, Palsbøll PJ (2025). Humpback whale genomes reflect the increased efficiency of commercial whaling. Science Advances 11(51): eady7091. [doi:10.1126/sciadv.ady7091](https://doi.org/10.1126/sciadv.ady7091) · [evidence](sample_qc/papers.md#prjna1250286)
- **1 sample** · [PRJNA1018098](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1018098)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1018098)
- **1 sample** · [PRJNA389516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA389516)
  - Árnason Ú, Lammers F, Kumar V, Nilsson MA, Janke A (2018). Whole-genome sequencing of the blue whale and other rorquals finds signatures for introgressive gene flow. Science Advances 4(4): eaap9873. [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873) · [evidence](sample_qc/papers.md#prjna389516)
- **1 sample** · [PRJNA509641](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA509641)
  - Tollis M, Robbins J, Webb AE, Kuderna LFK, Caulin AF, Garcia JD, Bèrubè M, Pourmand N, Marques-Bonet T, O'Connell MJ, Palsbøll PJ, Maley CC (2019). Return to the Sea, Get Huge, Beat Cancer: An Analysis of Cetacean Genomes Including an Assembly for the Humpback Whale (Megaptera novaeangliae). Molecular Biology and Evolution 36(8): 1746-1763. [doi:10.1093/molbev/msz099](https://doi.org/10.1093/molbev/msz099) · [evidence](sample_qc/papers.md#prjna509641)
- **1 sample** · [PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna512907)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9773](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9773) |
| Reference | ASM4183430v1 · `GCA_041834305.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 57 sheet rows · 16 samples · 1355 contigs |
| Depth | Median and range across all 16 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
