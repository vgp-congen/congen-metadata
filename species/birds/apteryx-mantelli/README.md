<!-- congen:begin body -->
# *Apteryx mantelli* · North Island brown kiwi

**Reference assembly**  [GCA_036417845.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_036417845.1/) · **bAptMan1.hap1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**19 samples** · **15** in the default cohort · **11.4×** median cohort depth (8.4–18.4×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **14 of 15** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. The PCA uses **15 fitted samples** and 30,149 SNPs.

The four lineages form separate clusters: PC1 sets Eastern apart, PC2 Taranaki and PC3 Northland, and the Le Duc animal (240 bp) falls with the Northland birds. KW16 passes with concern and is excluded from the PCA.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Coromandel | New Zealand | 3 | 3 | 3 |
| Eastern | New Zealand | 5 | 5 | 5 |
| Northland | New Zealand | 6 | 3 | 2 |
| Taranaki | New Zealand | 5 | 4 | 4 |
| **Total** | | **19** | **15** | **14** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [240 bp](https://www.ncbi.nlm.nih.gov/biosample/SAMEA2554516/) | New Zealand: North Island, far North | Kiwi 73. The reported far North origin may describe the parents. The paper dates the embryo to 1986, but Rainbow Springs in Rotorua joined Operation Nest Egg in 1995. The egg may have been laid in captivity. For a stricter cohort, omit SAMEA2554516. |

## Sample quality and selection

**16 of 19** pass sample QC. **15** enter the default cohort. 14 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-23. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [420 bp](sample_qc/README.md#choosing-samples) | Northland | QC failure |
| [KW04](sample_qc/README.md#choosing-samples) | Northland | QC failure |
| [KW05](sample_qc/README.md#choosing-samples) | Northland | QC failure |
| [KW16](sample_qc/decisions.md#dec12) | Taranaki | DNA quality |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [Three individuals share an unusual sequence signal](sample_qc/notes.md#three-individuals-share-an-unusual-sequence-signal)
- [Sex chromosome interpretation](sample_qc/notes.md#sex-chromosome-interpretation)
- [Kiwi 73 and the earlier genome assembly](sample_qc/notes.md#kiwi-73-and-the-earlier-genome-assembly)
- [Population structure and sampling](sample_qc/notes.md#population-structure-and-sampling)

## Getting the data

The VCFs contain **all 19 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **15 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417845.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417845.1/vcfs/raw.vcf.gz.tbi) | 4.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417845.1/callable_sites/callable_sites.bed) | 9.4 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417845.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417845.1/qc/plink_input.vcf.gz.csi) | 14.4 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 15
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **17 samples** · [PRJNA745563](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA745563)
  - Bemmels JB, Mikkelsen EK, Haddrath O, Colbourne RM, Robertson HA, Weir JT (2021). Demographic decline and lineage-specific adaptations characterize New Zealand kiwi. Proceedings of the Royal Society B 288(1965):20212362 [doi:10.1098/rspb.2021.2362](https://doi.org/10.1098/rspb.2021.2362) · [evidence](sample_qc/papers.md#prjna745563)
- **2 samples** · [PRJEB6383](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB6383)
  - Le Duc D, Renaud G, Krishnan A, Almen MS, Huynen L, Prohaska SJ, Ongyerth M, Bitarello BD, Schioth HB, Hofreiter M, Stadler PF, Prufer K, Lambert D, Kelso J, Schoneberg T (2015). Kiwi genome provides insights into evolution of a nocturnal lifestyle. Genome Biology 16:147 [doi:10.1186/s13059-015-0711-4](https://doi.org/10.1186/s13059-015-0711-4) · [evidence](sample_qc/papers.md#prjeb6383)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 2696672](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=2696672) |
| Reference | bAptMan1.hap1 · `GCA_036417845.1` · paired RefSeq `GCF_036417845.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 19 sheet rows · 19 samples · 409 contigs |
| Depth | Median and range of mean mapped read depth across 15 samples in the default cohort |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
