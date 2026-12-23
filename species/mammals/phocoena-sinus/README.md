<!-- congen:begin body -->
# *Phocoena sinus* · Vaquita

**Reference assembly**  [GCA_008692025.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_008692025.1/) · **mPhoSin1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**20 wild samples** · **44.6×** median depth (8.3–53.0×) · **6,465,635** sites · **12** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **9 of 12** default samples. Larger symbols indicate more samples at a site. **3** have only a place name. The PCA uses **12 fitted samples** and 17,016 SNPs. The detailed report includes 2 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Report PCA of samples without DNA-quality problems: no population structure; positions reflect individuals and families rather than places or sampling periods.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Northern Gulf of California | Mexico | 20 | 12 | 9 |
| **Total** | | **20** | **12** | **9** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [SWFSC_1649](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563461/) | Mexico: Gulf of California | — |
| [SWFSC_186934](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563478/) | Mexico: Gulf of California | — |
| [SWFSC_703](https://www.ncbi.nlm.nih.gov/biosample/SAMN20563460/) | Mexico: Gulf of California | The BioSample coordinates (34.4167 N, 120.5 W) lie in the Pacific near Point Conception, California, outside the species' range and the recorded Gulf of California; they are not used. |

## Sample quality and selection

**15 of 20** pass sample QC. **12** enter the default cohort. 11 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [SWFSC_1654](sample_qc/README.md#choosing-samples) | Northern Gulf of California | DNA quality |
| [SWFSC_1663](sample_qc/decisions.md#dec13) | Northern Gulf of California | QC failure |
| [SWFSC_185383](sample_qc/decisions.md#dec13) | Northern Gulf of California | QC failure |
| [SWFSC_185384](sample_qc/README.md#choosing-samples) | Northern Gulf of California | QC failure |
| [SWFSC_4380](sample_qc/README.md#choosing-samples) | Northern Gulf of California | relatedness |
| [SWFSC_4382](sample_qc/README.md#choosing-samples) | Northern Gulf of California | QC failure |
| [SWFSC_4394](sample_qc/decisions.md#dec12) | Northern Gulf of California | relatedness |

**Excluded by design** · [SAMN12325353](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 20 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **12 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1/vcfs/filtered.vcf.gz.tbi) | 1.4 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1/vcfs/raw.vcf.gz.tbi) | 1.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1/callable_sites/callable_sites.bed) | 3.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1/qc/plink_input.vcf.gz.csi) | 17.9 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **1.4 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 12

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o phocoena-sinus.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index phocoena-sinus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **904.7 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1
sample=SAMN20563460
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_008692025.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **20 samples** · [PRJNA751981](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA751981)
  - Robinson JA, Kyriazis CC, Nigenda-Morales SF, Beichman AC, Rojas-Bracho L, Robertson KM, Fontaine MC, Wayne RK, Lohmueller KE, Taylor BL, Morin PA (2022). The critically endangered vaquita is not doomed to extinction by inbreeding depression. Science 376: 635-639 (PMC9881057, NIH author manuscript NIHMS1864134, PMID 35511971) [doi:10.1126/science.abm1742](https://doi.org/10.1126/science.abm1742) · 19 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna751981-1)
  - Morin PA, Archer FI, Avila CD, Balacco JR, Bukhman YV, Chow W, Fedrigo O, Formenti G, Fronczek JA, Fungtammasan A, Gulland FMD, Haase B, Heide-Jorgensen MP, Houck ML, Howe K, Misuraca AC, Mountcastle J, Musser W, Paez S, Pelan S, Phillippy A, Rhie A, Robinson J, Rojas-Bracho L, Rowles TK, Ryder OA, Smith CR, Stevenson S, Taylor BL, Teilmann J, Torrance J, Wells RS, Westgate AJ, Jarvis ED (2021). Reference genome and demographic history of the most endangered marine mammal, the vaquita. Molecular Ecology Resources 21: 1008-1020 (PMC8247363, PMID 33089966) [doi:10.1111/1755-0998.13284](https://doi.org/10.1111/1755-0998.13284) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna751981-2)
- **1 sample** · [PRJNA1008625](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008625)
  - Morin PA, Archer FI, Avila CD, Balacco JR, Bukhman YV, Chow W, Fedrigo O, Formenti G, Fronczek JA, Fungtammasan A, Gulland FMD, Haase B, Heide-Jorgensen MP, Houck ML, Howe K, Misuraca AC, Mountcastle J, Musser W, Paez S, Pelan S, Phillippy A, Rhie A, Robinson J, Rojas-Bracho L, Rowles TK, Ryder OA, Smith CR, Stevenson S, Taylor BL, Teilmann J, Torrance J, Wells RS, Westgate AJ, Jarvis ED (2021). Reference genome and demographic history of the most endangered marine mammal, the vaquita. Molecular Ecology Resources 21: 1008-1020 (PMC8247363, PMID 33089966) [doi:10.1111/1755-0998.13284](https://doi.org/10.1111/1755-0998.13284) · [evidence](sample_qc/papers.md#prjna1008625)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 42100](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=42100) |
| Reference | mPhoSin1.pri · `GCA_008692025.1` · paired RefSeq `GCF_008692025.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 21 sheet rows · 20 samples · 65 contigs |
| Depth | Median and range across all 20 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
