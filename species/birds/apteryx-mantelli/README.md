<!-- congen:begin body -->
# *Apteryx mantelli* · North Island brown kiwi

**Reference assembly**  [GCA_036417845.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_036417845.1/) · **bAptMan1.hap1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**19 samples** · **10.5×** median depth (8.4–18.4×) · **31,253,369** sites · **16** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **15 of 16** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. The PCA uses **16 fitted samples** and 30,981 SNPs.

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Coromandel | New Zealand | 3 | 3 | 3 |
| Eastern | New Zealand | 5 | 5 | 5 |
| Northland | New Zealand | 6 | 3 | 2 |
| Taranaki | New Zealand | 5 | 5 | 5 |
| **Total** | | **19** | **16** | **15** |

**Place names without coordinates** · New Zealand: North Island, far North (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

The four lineages form separate clusters: PC1 sets Eastern apart, PC2 Taranaki and PC3 Northland, and the Le Duc animal (240 bp) falls with the Northland birds. KW16 sits slightly toward the centre of the Taranaki cluster. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**16 of 19** pass sample QC. **16** enter the default cohort. 14 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [420 bp](sample_qc/README.md#choosing-samples) | Northland | QC failure |
| [KW04](sample_qc/README.md#choosing-samples) | Northland | QC failure |
| [KW05](sample_qc/README.md#choosing-samples) | Northland | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 19 samples**. The [cohort table](unrelated.tsv) identifies the 16 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417845.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417845.1/vcfs/raw.vcf.gz.tbi) | 4.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417845.1/callable_sites/callable_sites.bed) | 9.4 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417845.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_036417845.1/qc/plink_input.vcf.gz.csi) | 14.4 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 16
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **17 samples** · [PRJNA745563](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA745563)
  - Bemmels JB, Mikkelsen EK, Haddrath O, Colbourne RM, Robertson HA, Weir JT (2021). Demographic decline and lineage-specific adaptations characterize New Zealand kiwi. Proceedings of the Royal Society B 288(1965):20212362 [doi:10.1098/rspb.2021.2362](https://doi.org/10.1098/rspb.2021.2362) · [evidence](sample_qc/papers.md#prjna745563)
- **2 samples** · [PRJEB6383](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB6383)
  - Le Duc D, Renaud G, Krishnan A, Almen MS, Huynen L, Prohaska SJ, Ongyerth M, Bitarello BD, Schioth HB, Hofreiter M, Stadler PF, Prufer K, Lambert D, Kelso J, Schoneberg T (2015). Kiwi genome provides insights into evolution of a nocturnal lifestyle. Genome Biology 16:147 [doi:10.1186/s13059-015-0711-4](https://doi.org/10.1186/s13059-015-0711-4) · [evidence](sample_qc/papers.md#prjeb6383)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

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
| Depth | Median and range across all 19 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
