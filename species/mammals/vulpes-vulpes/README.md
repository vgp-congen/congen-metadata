<!-- congen:begin body -->
# *Vulpes vulpes* · Red fox

**Reference assembly**  [GCA_964106825.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964106825.2/) · **mVulVul1.hap1.2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**43 samples** · **18.0×** median depth (7.9–64.0×) · **52,036,066** sites · **23** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **23 of 23** default samples. Larger symbols indicate more samples at a site. The PCA uses **36 fitted samples** and 45,534 SNPs. The detailed report includes 3 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 splits Old World from North American foxes; PC2 and PC3 separate the farm-bred stock, eastern lineage, Oregon Cascades and the other montane foxes. Lassen samples with a DNA quality concern are left out.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Alaska (northern refugial lineage) | USA | 1 | 1 | 1 |
| Eastern North American lineage | Canada, USA | 4 | 4 | 4 |
| Eurasia | Russia, unknown | 9 | 1 | 1 |
| North Africa | Morocco | 1 | 1 | 1 |
| North American farm-bred stock | Unknown | 5 | 0 | 0 |
| Western North American montane lineage | USA | 23 | 16 | 16 |
| **Total** | | **43** | **23** | **23** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**43 of 43** pass sample QC. **23** enter the default cohort. 22 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (20)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [VVUL000007](sample_qc/README.md#choosing-samples) | Eurasia | sample type |
| [VVUL000008](sample_qc/README.md#choosing-samples) | Eurasia | sample type |
| [VVULXX000001](sample_qc/README.md#choosing-samples) | Eurasia | sample type |
| [VVULXX000002](sample_qc/README.md#choosing-samples) | Eurasia | sample type |
| [VVULXX000003](sample_qc/README.md#choosing-samples) | Eurasia | sample type |
| [VVULXX000004](sample_qc/README.md#choosing-samples) | Eurasia | sample type |
| [VVULXX000005](sample_qc/README.md#choosing-samples) | Eurasia | sample type |
| [VVULXX000006](sample_qc/README.md#choosing-samples) | Eurasia | sample type |
| [Red fox (Vulpes vulpes) color morph (gold)](sample_qc/README.md#choosing-samples) | North American farm-bred stock | sample type |
| [Red fox (Vulpes vulpes) color morph (marble)](sample_qc/README.md#choosing-samples) | North American farm-bred stock | sample type |
| [Red fox (Vulpes vulpes) color morph (pearl cross)](sample_qc/README.md#choosing-samples) | North American farm-bred stock | sample type |
| [Red fox (Vulpes vulpes) color morph (silver white mark)](sample_qc/README.md#choosing-samples) | North American farm-bred stock | sample type |
| [Reef](sample_qc/README.md#choosing-samples) | North American farm-bred stock | sample type |
| [LAS_F02](sample_qc/README.md#choosing-samples) | Western North American montane lineage | DNA quality |
| [LAS_F03](sample_qc/README.md#choosing-samples) | Western North American montane lineage | DNA quality |
| [LAS_F05](sample_qc/README.md#choosing-samples) | Western North American montane lineage | DNA quality |
| [LAS_M01](sample_qc/decisions.md#dec10) | Western North American montane lineage | DNA quality |
| [ORC_S18-2062](sample_qc/decisions.md#dec13) | Western North American montane lineage | relatedness |
| [WAC_S10-0583](sample_qc/decisions.md#dec12) | Western North American montane lineage | relatedness |
| [WAC_S11-0716](sample_qc/decisions.md#dec12) | Western North American montane lineage | relatedness |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 43 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **23 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/vcfs/filtered.vcf.gz.tbi) | 22.1 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/vcfs/raw.vcf.gz.tbi) | 16.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/callable_sites/callable_sites.bed) | 3.3 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/qc/plink_input.vcf.gz.csi) | 30.7 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **22.1 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 23

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o vulpes-vulpes.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index vulpes-vulpes.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,022.8 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2
sample=SAMN34035552
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964106825.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **29 samples** · [PRJNA1158265](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1158265)
  - Quinn CB, Preckler-Quisquater S, Buchalski MR, Sacks BN (2024) Whole genomes inform genetic rescue strategy for montane red foxes in North America. Molecular Biology and Evolution 41(9): msae193 [doi:10.1093/molbev/msae193](https://doi.org/10.1093/molbev/msae193) · [evidence](sample_qc/papers.md#prjna1158265)
- **8 samples** · [PRJNA648123](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA648123)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna648123)
- **4 samples** · [PRJNA1222369](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1222369)
  - Gedman GL, Morrill Pirovich K, Oppenheimer J, Hyseni C, Cassatt-Johnstone M, et al., Shapiro B (2026) On the ancestry and evolution of the extinct dire wolf. Cell Genomics 6(8): 101306 [doi:10.1016/j.xgen.2026.101306](https://doi.org/10.1016/j.xgen.2026.101306) · [evidence](sample_qc/papers.md#prjna1222369)
- **1 sample** · [PRJNA378561](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA378561)
  - Kukekova AV, Johnson JL, Xiang X, Feng S, Liu S, Rando HM, Kharlamova AV, Herbeck Y, Serdyukova NA, Xiong Z, et al. (2018) Red fox genome assembly identifies genomic regions associated with tame and aggressive behaviours. Nature Ecology & Evolution 2(9): 1479-1491 [doi:10.1038/s41559-018-0611-6](https://doi.org/10.1038/s41559-018-0611-6) · [evidence](sample_qc/papers.md#prjna378561)
- **1 sample** · [PRJNA951250](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA951250)
  - Rocha JL, Silva P, Santos N, Nakamura M, Afonso S, Qninba A, Boratynski Z, Sudmant PH, Brito JC, Nielsen R, Godinho R (2023) North African fox genomes show signatures of repeated introgression and adaptation to life in deserts. Nature Ecology & Evolution 7: 1267-1286 [doi:10.1038/s41559-023-02094-w](https://doi.org/10.1038/s41559-023-02094-w) · [evidence](sample_qc/papers.md#prjna951250)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9627](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9627) |
| Reference | mVulVul1.hap1.2 · `GCA_964106825.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 69 sheet rows · 43 samples · 461 contigs |
| Depth | Median and range across all 43 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
