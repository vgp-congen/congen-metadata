<!-- congen:begin body -->
# *Eubalaena glacialis* · North Atlantic right whale

**Reference assembly**  [GCA_028564815.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_028564815.2/) · **mEubGla1.1.hap2.+ XY** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**15 samples** · **32.2×** median depth (9.9–64.4×) · **13,909,137** sites · **9** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 9 samples are in the default cohort.

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **8 of 9** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. The PCA uses **10 fitted samples** and 24,329 SNPs. The detailed report includes 3 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Report PCA of passing right whales: each axis is driven by single individuals or families, not by feeding or calving area. The divergent cell culture is projected (hollow) near the centre because the fitted SNPs are right whale polymorphisms; its divergence shows in the heterozygosity panel.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Unassigned | Unknown | 1 | 0 | 0 |
| Western North Atlantic right whale | Atlantic Ocean, Canada, USA | 14 | 9 | 8 |
| **Total** | | **15** | **9** | **8** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [NA right whale](https://www.ncbi.nlm.nih.gov/biosample/SAMN37420687/) | Atlantic Ocean | — |

## Sample quality and selection

**14 of 15** pass sample QC. **9** enter the default cohort. 8 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Egl013-3qa](sample_qc/decisions.md#dec3) | Western North Atlantic right whale | DNA quality |
| [Egl140-1](sample_qc/decisions.md#dec9) | Western North Atlantic right whale | relatedness |
| [Egl276-1](sample_qc/README.md#choosing-samples) | Western North Atlantic right whale | relatedness |
| [Egl336_1b](sample_qc/README.md#choosing-samples) | Western North Atlantic right whale | QC failure |
| [Egl_F68](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |

**Excluded by design** · [SAMN14122067](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 15 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **9 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/vcfs/filtered.vcf.gz.tbi) | 2.1 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/vcfs/raw.vcf.gz.tbi) | 1.6 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/callable_sites/callable_sites.bed) | 18.3 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/qc/plink_input.vcf.gz.csi) | 12.6 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **2.1 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 9

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o eubalaena-glacialis.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index eubalaena-glacialis.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **495.4 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2
sample=SAMN32366527
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_028564815.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **12 samples** · [PRJNA914998](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA914998)
  - Crossman CA, Fontaine MC, Frasier TR (2024) A comparison of genomic diversity and demographic history of the North Atlantic and Southwest Atlantic southern right whales. Molecular Ecology 33(20): e17099 (published online 2023-08-14) [doi:10.1111/mec.17099](https://doi.org/10.1111/mec.17099) · [evidence](sample_qc/papers.md#prjna914998)
- **1 sample** · [PRJNA1018098](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1018098)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1018098)
- **1 sample** · [PRJNA389516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA389516)
  - Árnason U, Lammers F, Kumar V, Nilsson MA, Janke A (2018) Whole-genome sequencing of the blue whale and other rorquals finds signatures for introgressive gene flow. Science Advances 4(4): eaap9873 [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873) · [evidence](sample_qc/papers.md#prjna389516)
- **1 sample** · [PRJNA512907](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA512907)
  - DNA Zoo dataset description (README.json) for Eubalaena_glacialis: sample Sample2475, WGS library DNA550 and Hi-C library HIC10785, specimen notes and draft assembly reference text [JSON](https://dnazoo.s3.wasabisys.com/Eubalaena_glacialis/README.json) · [evidence](sample_qc/papers.md#prjna512907)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 27606](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=27606) |
| Reference | mEubGla1.1.hap2.+ XY · `GCA_028564815.2` · paired RefSeq `GCF_028564815.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 18 sheet rows · 15 samples · 788 contigs |
| Depth | Median and range across all 15 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
