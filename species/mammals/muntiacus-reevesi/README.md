<!-- congen:begin body -->
# *Muntiacus reevesi* · Reeves' muntjac

**Reference assembly**  [GCA_963930625.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963930625.2/) · **mMunRee1.2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**65 samples** · **13.8×** median depth (10.5–29.4×) · **103,751,405** sites · **61** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **59 of 61** default samples. Larger symbols indicate more samples at a site. **2** have only a place name. The PCA uses **63 fitted samples** and 54,206 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 separates the eastern (Dabieshan, WJW) from the western (Wulingshan, Dabashan, Qinling) lineage; PC2 is driven by the two inbred non-project samples; PC3 and PC4 split Wulingshan from Qinling and Dabieshan from WJW.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Dabashan (BA) | China | 9 | 9 | 9 |
| Dabieshan (DB) | China | 9 | 8 | 8 |
| Qinling (QL) | China | 9 | 9 | 9 |
| Unassigned | Unknown | 3 | 0 | 0 |
| Wannan-Jiulingshan-Wuyishan (WJW) | China | 27 | 27 | 26 |
| Wulingshan (WL) | China | 8 | 8 | 7 |
| **Total** | | **65** | **61** | **59** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [WL-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047287/) | China | The record names the Wulingshan population (sample WL-1) but its coordinates (33.53 N 107.92 E) lie in the Qinling Mountains, within 2 km of the Qinling samples (for example Qin-2 at 33.55 N 107.92 E) and about 400 km north of the other Wulingshan samples. The two accounts conflict and neither can be preferred from the records, so only the country is given. |
| [WN-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN38047295/) | China | The record names the Wannan population (sample WN-1) but its coordinates (30.21 N 109.56 E) lie in the Wuling Mountains, within 20 km of Wulingshan samples (for example WL-7 at 30.06 N 109.55 E) and about 830 km west of the other Wannan samples. The two accounts conflict and neither can be preferred from the records, so only the country is given. |

## Sample quality and selection

**63 of 65** pass sample QC. **61** enter the default cohort. 55 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [DB-4](sample_qc/decisions.md#dec13) | Dabieshan (DB) | QC failure |
| [Chinese muntjac](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Chinese muntjac](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Muntiacus reevesi fibroblast cell line](sample_qc/README.md#choosing-samples) | Unassigned | sample type |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 65 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **61 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2/vcfs/filtered.vcf.gz.tbi) | 52.5 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2/vcfs/raw.vcf.gz.tbi) | 36.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2/callable_sites/callable_sites.bed) | 6.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2/qc/plink_input.vcf.gz.csi) | 39.5 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **52.5 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 61

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o muntiacus-reevesi.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index muntiacus-reevesi.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,108.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2
sample=SAMN38047250
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963930625.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **62 samples** · [PRJNA1033834](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1033834)
  - Chen G-T, Sun Z-L, Shi W-B, Wang H, Shi G-H, Hu Y-B, Fan H-Z, Wu Q, Zhang B-W (2024) Climatic fluctuations, geographic features, and evolutionary forces: Shaping high genomic diversity and local adaptation in Muntiacus reevesi. Diversity and Distributions 30(9): e13904 [doi:10.1111/ddi.13904](https://doi.org/10.1111/ddi.13904) · [evidence](sample_qc/papers.md#prjna1033834)
- **1 sample** · [PRJNA438286](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA438286)
  - Chen L, Qiu Q, Jiang Y, Wang K, Lin Z, Li Z, Bibi F, Yang Y, Wang J, Nie W, et al. (2019) Large-scale ruminant genome sequencing provides insights into their evolution and distinct traits. Science 364(6446): eaav6202 [doi:10.1126/science.aav6202](https://doi.org/10.1126/science.aav6202) · [evidence](sample_qc/papers.md#prjna438286)
- **1 sample** · [PRJNA542137](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA542137)
  - Mudd AB, Bredeson JV, Baum R, Hockemeyer D, Rokhsar DS (2020) Analysis of muntjac deer genome and chromatin architecture reveals rapid karyotype evolution. Communications Biology 3: 480 [doi:10.1038/s42003-020-1096-9](https://doi.org/10.1038/s42003-020-1096-9) · [evidence](sample_qc/papers.md#prjna542137)
- **1 sample** · [PRJNA640966](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA640966)
  - Yin Y, Fan H, Zhou B, Hu Y, Fan G, Wang J, Zhou F, Nie W, Zhang C, Liu L, et al. (2021) Molecular mechanisms and topological consequences of drastic chromosomal rearrangements of muntjac deer. Nature Communications 12: 6858 [doi:10.1038/s41467-021-27091-0](https://doi.org/10.1038/s41467-021-27091-0) · [evidence](sample_qc/papers.md#prjna640966)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9886](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9886) |
| Reference | mMunRee1.2 · `GCA_963930625.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 71 sheet rows · 65 samples · 242 contigs |
| Depth | Median and range across all 65 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
