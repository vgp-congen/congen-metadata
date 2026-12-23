<!-- congen:begin body -->
# *Sturnus vulgaris* · Common starling

**Reference assembly**  [GCA_052056855.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_052056855.1/) · **bStuVul1.hap1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**78 wild samples** · **14.3×** median depth (0.0–69.1×) · **41,268,775** sites · **56** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **54 of 56** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. **1** has no reported location. The PCA uses **56 fitted samples** and 53,484 SNPs.

PC1 separates the Munglinup range-edge birds from all others; PC2 separates Australia from New York and the UK, with New Zealand between; PC3 spreads the eastern to southern Australian sites with Hobart furthest. Bird 715 (unassigned, grey) sits with the UK birds.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Australia, eastern and southern range | Australia | 25 | 25 | 25 |
| New Zealand | New Zealand | 6 | 6 | 6 |
| North America (New York) | USA | 8 | 8 | 8 |
| UK native range | United Kingdom | 8 | 7 | 7 |
| Unassigned | Australia, unknown | 22 | 1 | 0 |
| Western Australia range edge (Munglinup) | Australia | 9 | 9 | 8 |
| **Total** | | **78** | **56** | **54** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [530690](https://www.ncbi.nlm.nih.gov/biosample/SAMN04029017/) | Unknown | Provided by the USDA APHIS National Wildlife Research Center, Fort Collins, Colorado; P4 says only that the bird was collected from North America. Collection place unknown. |
| [au31_mun](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331039/) | Australia: Western Australia, Munglinup | The recorded point (33.3839 S, 115.7437 E) lies about 470 km west of Munglinup, where the record ecotype and P1 Table S1 place this bird; no simple entry error explains it, so coordinates are left out. |

## Sample quality and selection

**57 of 78** pass sample QC. **56** enter the default cohort. 55 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (22)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [uk02_nwc](sample_qc/decisions.md#dec5) | UK native range | DNA quality |
| [sv009](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv035](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv039](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv047](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv050](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv264](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv272](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv274](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv295](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv571](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv573](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv578](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv584](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv600](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv601](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv606](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv630](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv635](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv655](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv666](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [sv671](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 78 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **56 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/vcfs/filtered.vcf.gz.tbi) | 21.5 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/vcfs/raw.vcf.gz.tbi) | 15.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/callable_sites/callable_sites.bed) | 5.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/qc/plink_input.vcf.gz.csi) | 44.2 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **21.5 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 56

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o sturnus-vulgaris.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index sturnus-vulgaris.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **806.2 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1
sample=SAMN04029017
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_052056855.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **25 samples** · [PRJNA935977](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA935977)
  - Stuart KC, Edwards RJ, Sherwin WB, Rollins LA (2023) Contrasting patterns of single nucleotide polymorphisms and structural variation across multiple invasions. Molecular Biology and Evolution 40(3): msad046 [doi:10.1093/molbev/msad046](https://doi.org/10.1093/molbev/msad046) · [evidence](sample_qc/papers.md#prjna935977)
- **24 samples** · [PRJNA938765](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA938765)
  - Hofmeister NR, Stuart KC, Warren WC, Werner SJ, Bateson M, Ball GF, Buchanan KL, Burt DW, Cardilini APA, Cassey P, De Meyer T, George J, Meddle SL, Rowland HM, Sherman CDH, Sherwin WB, Vanden Berghe W, Rollins LA, Clayton DF (2025) Concurrent invasions of European starlings in Australia and North America reveal population-specific differentiation in shared genomic regions. Molecular Ecology 34(14): e17195 (published online 2023) [doi:10.1111/mec.17195](https://doi.org/10.1111/mec.17195) · [evidence](sample_qc/papers.md#prjna938765)
- **21 samples** · [PRJNA214891](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA214891)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna214891)
- **6 samples** · [PRJNA1165315](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1165315)
  - Thompson B, Atsawawaranunt K, Nehmens MC, Pearman WS, Perkins EO, Pipek P, Rollins LA, Tan HZ, Whibley A, Santure AW, Stuart KC (2025) Population genetics and invasion history of the European starling across Aotearoa New Zealand. Molecular Ecology e17579 [doi:10.1111/mec.17579](https://doi.org/10.1111/mec.17579) · [evidence](sample_qc/papers.md#prjna1165315)
- **1 sample** · [PRJNA293892](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA293892)
  - Stuart KC, Edwards RJ, Cheng Y, Warren WC, Burt DW, Sherwin WB, Hofmeister NR, Werner SJ, Ball GF, Bateson M, Brandley MC, Buchanan KL, Cassey P, Clayton DF, De Meyer T, Meddle SL, Rollins LA (2022) Transcript- and annotation-guided genome assembly of the European starling. Molecular Ecology Resources 22(8): 3141-3160 [doi:10.1111/1755-0998.13679](https://doi.org/10.1111/1755-0998.13679) · [evidence](sample_qc/papers.md#prjna293892)
- **1 sample** · [PRJNA706841](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA706841)
  - Stuart KC, Edwards RJ, Cheng Y, Warren WC, Burt DW, Sherwin WB, Hofmeister NR, Werner SJ, Ball GF, Bateson M, Brandley MC, Buchanan KL, Cassey P, Clayton DF, De Meyer T, Meddle SL, Rollins LA (2022) Transcript- and annotation-guided genome assembly of the European starling. Molecular Ecology Resources 22(8): 3141-3160 [doi:10.1111/1755-0998.13679](https://doi.org/10.1111/1755-0998.13679) · [evidence](sample_qc/papers.md#prjna706841)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9172](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9172) |
| Reference | bStuVul1.hap1 · `GCA_052056855.1` · paired RefSeq `GCF_052056855.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 86 sheet rows · 78 samples · 1011 contigs |
| Depth | Median and range across all 78 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
