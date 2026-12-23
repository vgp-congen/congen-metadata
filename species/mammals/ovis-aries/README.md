<!-- congen:begin body -->
# *Ovis aries* · Sheep

**Reference assembly**  [GCA_040805955.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_040805955.1/) · **T2T-sheep1.0** · Complete Genome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**26 samples** · **14.1×** median depth (4.0–40.7×) · **121,265,678** sites · **3** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 3 samples are in the default cohort.

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **3 of 3** default samples. Larger symbols indicate more samples at a site. The PCA uses **23 fitted samples** and 28,368 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

The three Säppi mouflon form their own cluster apart from the domestic breeds; X-471 (Tibetan sheep from an argali hybrid programme) sits with the domestic sheep.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Domestic sheep | Unknown | 22 | 0 | 0 |
| European mouflon (Säppi) | Finland | 3 | 3 | 3 |
| Unassigned | Unknown | 1 | 0 | 0 |
| **Total** | | **26** | **3** | **3** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**23 of 26** pass sample QC. **3** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (23)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [96_clean](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [AUBORM000000000020](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [CMCAMU000000000016](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [D](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [D](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [Dmilk11C](sample_qc/decisions.md#dec5) | Domestic sheep | QC failure |
| [ETARBU000000000100](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [EXS001](sample_qc/decisions.md#dec11) | Domestic sheep | sample type |
| [H36](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [H54](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [KH35A](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [NZCMPM100016647605](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [NZCPWM100017160543](sample_qc/README.md#choosing-samples) | Domestic sheep | QC failure |
| [OAR0496](sample_qc/decisions.md#dec17) | Domestic sheep | sample type |
| [OAR342](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [SFK1](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [TH-5](sample_qc/decisions.md#dec6) | Domestic sheep | sample type |
| [WZMQ_10](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [X-471](sample_qc/decisions.md#dec7) | Domestic sheep | sample type |
| [YNS_54](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [YNS_88](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [s63](sample_qc/README.md#choosing-samples) | Domestic sheep | sample type |
| [Ovis musimon](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 26 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **3 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1/vcfs/filtered.vcf.gz.tbi) | 24.1 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1/vcfs/raw.vcf.gz.tbi) | 17.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1/callable_sites/callable_sites.bed) | 7.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1/qc/plink_input.vcf.gz.csi) | 18.3 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **24.1 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 3

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o ovis-aries.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index ovis-aries.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **661.4 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1
sample=SAMN21500175
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_040805955.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 16 BioProjects</strong></summary>

- **3 samples** · [PRJEB30931](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB30931)
  - Jacinto J, Letko A, Gentile A, Otter A, Floyd T, Collins R et al. 2025. Exploring skeletal disorders in cattle and sheep: a WGS-based framework for diagnosis and classification. Genetics Selection Evolution 57:51 [doi:10.1186/s12711-025-01002-z](https://doi.org/10.1186/s12711-025-01002-z) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb30931-1)
  - *no publication found* · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb30931-2)
  - *no publication found* · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb30931-3)
- **3 samples** · [PRJNA764308](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA764308)
  - Chen ZH, Xu YX, Xie XL, Wang DF, Aguilar-Gómez D, Liu GJ et al. 2021. Whole-genome sequence analysis unveils different origins of European and Asiatic mouflon and domestication-related genes in sheep. Communications Biology 4:1307 [doi:10.1038/s42003-021-02817-4](https://doi.org/10.1038/s42003-021-02817-4) · [evidence](sample_qc/papers.md#prjna764308)
- **2 samples** · [PRJNA1159114](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1159114)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1159114)
- **2 samples** · [PRJNA1177205](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1177205)
  - Fang C, Druet T, Cao H, Liu W, Chen Q, Farnir F. 2025. Whole genome sequences of 297 Duolang sheep for litter size. Scientific Data 12:1086 [doi:10.1038/s41597-025-05448-0](https://doi.org/10.1038/s41597-025-05448-0) · [evidence](sample_qc/papers.md#prjna1177205)
- **2 samples** · [PRJNA509694](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA509694)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna509694)
- **2 samples** · [PRJNA523711](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA523711)
  - Wiener P, Friedrich J, Marr MM, Simo G, Tanya VN, Ballingall KT et al. 2025. Genomic analysis of hair sheep from West/Central Africa reveals unique genetic diversity and ancestral links to breed formation in the Caribbean. Molecular Ecology 34:e17796 [doi:10.1111/mec.17796](https://doi.org/10.1111/mec.17796) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna523711-1)
  - Wiener P, Robert C, Ahbara A, Salavati M, Abebe A, Kebede A et al. 2021. Whole-genome sequence data suggest environmental adaptation of Ethiopian sheep populations. Genome Biology and Evolution 13:evab014 [doi:10.1093/gbe/evab014](https://doi.org/10.1093/gbe/evab014) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna523711-2)
- **2 samples** · [PRJNA647051](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA647051)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna647051)
- **2 samples** · [PRJNA802268](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA802268)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna802268)
- **1 sample** · [PRJEB56589](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB56589)
  - Fonseca PAS, Suárez-Vega A, Esteban-Blanco C, Pelayo R, Marina H, Gutiérrez-Gil B et al. 2023. Epigenetic regulation of functional candidate genes for milk production traits in dairy sheep subjected to protein restriction in the prepubertal stage. BMC Genomics 24:511 [doi:10.1186/s12864-023-09611-y](https://doi.org/10.1186/s12864-023-09611-y) · [evidence](sample_qc/papers.md#prjeb56589)
- **1 sample** · [PRJNA1186817](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1186817)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1186817)
- **1 sample** · [PRJNA1250171](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1250171)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1250171)
- **1 sample** · [PRJNA325682](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA325682)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna325682)
- **1 sample** · [PRJNA385882](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA385882)
  - Su R, Qiao X, Gao Y, Li X, Jiang W, Chen W et al. 2020. Draft genome of the European mouflon (Ovis orientalis musimon). Frontiers in Genetics 11:533611 [doi:10.3389/fgene.2020.533611](https://doi.org/10.3389/fgene.2020.533611) · [evidence](sample_qc/papers.md#prjna385882)
- **1 sample** · [PRJNA784366](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA784366)
  - Li R, Gong M, Zhang X, Wang F, Liu Z, Zhang L et al. 2023. A sheep pangenome reveals the spectrum of structural variations and their effects on tail phenotypes. Genome Research 33:463-477 [doi:10.1101/gr.277372.122](https://doi.org/10.1101/gr.277372.122) · [evidence](sample_qc/papers.md#prjna784366)
- **1 sample** · [PRJNA827983](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA827983)
  - Liu T, Guo W, Zhang T, Zhang Y, Yang L, Xie J et al. 2022. Analysis of differences between different sheep breeds based on whole-genome resequencing technology. Research Square preprint rs.3.rs-1732438/v1 [doi:10.21203/rs.3.rs-1732438/v1](https://doi.org/10.21203/rs.3.rs-1732438/v1) · [evidence](sample_qc/papers.md#prjna827983)
- **1 sample** · [PRJNA835294](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA835294)
  - Li X, He SG, Li WR, Luo LY, Yan Z, Mo DX et al. 2022. Genomic analyses of wild argali, domestic sheep, and their hybrids provide insights into chromosome evolution, phenotypic variation, and germplasm innovation. Genome Research 32:1669-1684 [doi:10.1101/gr.276769.122](https://doi.org/10.1101/gr.276769.122) · [evidence](sample_qc/papers.md#prjna835294)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9940](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9940) |
| Reference | T2T-sheep1.0 · `GCA_040805955.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 31 sheet rows · 26 samples · 28 contigs |
| Depth | Median and range across all 26 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
