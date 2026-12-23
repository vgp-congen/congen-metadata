<!-- congen:begin body -->
# *Acridotheres tristis* · Common myna

**Reference assembly**  [GCA_027559615.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_027559615.1/) · **bAcrTri1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**84 wild samples** · **21.5×** median depth (11.4–68.1×) · **49,958,130** sites · **81** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **79 of 81** default samples. Larger symbols indicate more samples at a site. **2** have only a place name. The PCA uses **81 fitted samples** and 42,524 SNPs.

South Africa separates on PC1, Leigh and Great Barrier Island on PC2, and Cairns on PC3 and PC4. Napier stays in the broad Maharashtra A lineage with Melbourne, Fiji, AcTrisAU and J772. Separate founding histories matter for demographic analyses.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Cairns | Australia | 7 | 6 | 5 |
| Maharashtra A lineage | Australia, Fiji, India, New Zealand | 32 | 31 | 30 |
| Native India (excluding Maharashtra A) | India | 21 | 20 | 20 |
| New Zealand Other (Leigh, Great Barrier Island) | New Zealand | 16 | 16 | 16 |
| South Africa | South Africa | 8 | 8 | 8 |
| **Total** | | **84** | **81** | **79** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [J772](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980035/) | Australia | Recorded as Cairns (17.019024 S 145.7477 E), but the study could not confirm its origin and it does not cluster with the Cairns birds; only the country is kept. |
| [J774](https://www.ncbi.nlm.nih.gov/biosample/SAMN43980036/) | Australia: Cairns | Same genome as J775 (Australian Museum 11601); this record (11607) gives 17.019025 S 145.7477 E and the other a different Cairns point. Which label belongs to the bird is unknown, so only Cairns is kept. |

## Sample quality and selection

**82 of 84** pass sample QC. **81** enter the default cohort. 79 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-23. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [J775](sample_qc/decisions.md#dec6) | Cairns | QC failure |
| [J800](sample_qc/decisions.md#dec2) | Maharashtra A lineage | QC failure |
| [J749](sample_qc/decisions.md#dec3) | Native India (excluding Maharashtra A) | DNA quality |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings** · [Evidence of mixed DNA in the Fiji sample J800](sample_qc/notes.md)

## Getting the data

The VCFs contain **all 84 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **81 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/vcfs/filtered.vcf.gz.tbi) | 31.4 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/vcfs/raw.vcf.gz.tbi) | 21.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/callable_sites/callable_sites.bed) | 4.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/qc/plink_input.vcf.gz.csi) | 47.5 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **31.4 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 81

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o acridotheres-tristis.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index acridotheres-tristis.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **882.8 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1
sample=SAMN27737813
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_027559615.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **82 samples** · [PRJNA1054049](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1054049)
  - Stuart KC, Johnson RN, Major RE, Atsawawaranunt K, Ewart KM, Rollins LA, Santure AW, Whibley A (2024) The genome of a globally invasive passerine, the common myna, Acridotheres tristis. DNA Research 31(2):dsae005 [doi:10.1093/dnares/dsae005](https://doi.org/10.1093/dnares/dsae005) · 30 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna1054049-1)
  - Atsawawaranunt K, Stuart KC, Whibley A, Ewart KM, Major RE, Johnson RN, Santure AW (2025) Parallel signatures of diet adaptation in the invasive common myna genome. Molecular Ecology 34(2):e17607 [doi:10.1111/mec.17607](https://doi.org/10.1111/mec.17607) · 52 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna1054049-2)
- **1 sample** · [PRJNA830721](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA830721)
  - Ray SD, Dey P, Sarkar I, Sharma SK, Quadros G, Pramod P, Kochiganti VHS, Singh RP (2023) Complete mitogenome of common myna (Acridotheres tristis) - characterization and phylogenetic implications. Biologia 78:1079-1091 [doi:10.1007/s11756-023-01327-4](https://doi.org/10.1007/s11756-023-01327-4) · [evidence](sample_qc/papers.md#prjna830721)
- **1 sample** · [PRJNA928557](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA928557)
  - Stuart KC, Johnson RN, Major RE, Atsawawaranunt K, Ewart KM, Rollins LA, Santure AW, Whibley A (2024) The genome of a globally invasive passerine, the common myna, Acridotheres tristis. DNA Research 31(2):dsae005 [doi:10.1093/dnares/dsae005](https://doi.org/10.1093/dnares/dsae005) · [evidence](sample_qc/papers.md#prjna928557)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 279927](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=279927) |
| Reference | bAcrTri1.pri · `GCA_027559615.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 84 sheet rows · 84 samples · 455 contigs |
| Depth | Median and range across all 84 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
