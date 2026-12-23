<!-- congen:begin body -->
# *Anser fabalis* · Taiga bean goose

**Reference assembly**  [GCA_965250395.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_965250395.1/) · **bAnsFab1.1** · Chromosome level &nbsp; · &nbsp; ⚠️ [GenomeArk validation pass with notes](VALIDATION.md)

**10 samples** · **24.4×** median depth (18.7–28.3×) · **27,098,403** sites · **7** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!NOTE]
> **GenomeArk validation · PASS WITH NOTES**
> - [F025](../../../CHECKS.md#f025) · GCA_965250395.1 is on the older congen list but not the VGP ordinal list
> [Full report](VALIDATION.md)

> [!WARNING]
> Only 7 samples are in the default cohort.

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **6** have only a place name. **1** has no reported location. The PCA uses **9 fitted samples** and 66,185 SNPs. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Taiga Bean Goose, Fennoscandian migrants | Finland, unknown | 8 | 7 | 0 |
| Unassigned | Unknown | 2 | 0 | 0 |
| **Total** | | **10** | **7** | **0** |

**Place names without coordinates** · Finland: Kankaanpää (1) · Finland: Liminka (1) · Finland: Pudasjärvi (1) · Finland: Selänpää (1) · Finland: Toholampi (1) · Finland: Vaala (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Report PCA of passing birds: no structure among the wild Taiga Bean Geese; each axis isolates a single bird, and the captive Tundra Bean Goose (AnSe01U01) and the inbred captive AnFa01U01 sit apart from the wild birds. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**9 of 10** pass sample QC. **7** enter the default cohort. 5 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [AnFa01U03](sample_qc/decisions.md#dec8) | Taiga Bean Goose, Fennoscandian migrants | QC failure |
| [AnFa01U01](sample_qc/decisions.md#dec3) | Unassigned | sample type |
| [AnSe01U01](sample_qc/README.md#choosing-samples) | Unassigned | sample type |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 10 samples**. The [cohort table](unrelated.tsv) identifies the 7 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965250395.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965250395.1/vcfs/raw.vcf.gz.tbi) | 2.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965250395.1/callable_sites/callable_sites.bed) | 9.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965250395.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965250395.1/qc/plink_input.vcf.gz.csi) | 11.0 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 7
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **8 samples** · [PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788)
  - Ottenburghs J, Honka J, Müskens GJDM, Ellegren H (2020). Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation. Heredity 125:73-84 [doi:10.1038/s41437-020-0322-z](https://doi.org/10.1038/s41437-020-0322-z) · [evidence](sample_qc/papers.md#prjeb35788)
- **2 samples** · [PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373)
  - Ottenburghs J, Megens HJ, Kraus RHS, Madsen O, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2016). A tree of geese: A phylogenomic perspective on the evolutionary history of True Geese. Molecular Phylogenetics and Evolution 101:303-313 [doi:10.1016/j.ympev.2016.05.021](https://doi.org/10.1016/j.ympev.2016.05.021) · [evidence](sample_qc/papers.md#prjeb20373)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · pass with notes on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 132587](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=132587) |
| Reference | bAnsFab1.1 · `GCA_965250395.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 14 sheet rows · 10 samples · 879 contigs |
| Depth | Median and range across all 10 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
