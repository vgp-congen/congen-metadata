<!-- congen:begin body -->
# *Anser fabalis* · Taiga bean goose

**Reference assembly**  [GCA_965250395.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_965250395.1/) · **bAnsFab1.1** · Chromosome level &nbsp; · &nbsp; ⚠️ [GenomeArk validation pass with notes](VALIDATION.md)

**10 samples** · **8** in the default cohort · **24.7×** median cohort depth (20.9–28.3×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!NOTE]
> **GenomeArk validation · PASS WITH NOTES**
> - [F025](../../../CHECKS.md#f025) · GCA_965250395.1 is on the older congen list but not the VGP ordinal list
> [Full report](VALIDATION.md)

> [!WARNING]
> Only 8 samples are in the default cohort.

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **7** have only a place name. **1** has no reported location. The PCA uses **10 fitted samples** and 72,722 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 separates the captive Tundra Bean Goose (AnSe01U01) and PC2 separates the inbred captive Taiga Bean Goose (AnFa01U01). The eight remaining birds form no clear subgroups.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Taiga Bean Goose, Fennoscandian migrants | Finland, unknown | 8 | 8 | 0 |
| Unassigned | Unknown | 2 | 0 | 0 |
| **Total** | | **10** | **8** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (8)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [AnFa01U02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505024/) | Unknown | Museum specimen NRM 20006268, collected December 1996; the museum record gives no locality or country and the study lists locality NA. Wild origin unknown. |
| [AnFa01U03](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505025/) | Finland: Lokka Tekoallas | Hunted on migration; breeding origin unknown. |
| [AnFa01U04](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505026/) | Finland: Liminka | Hunted on migration; breeding origin unknown. |
| [AnFa01U05](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505027/) | Finland: Selänpää | Hunted on migration; breeding origin unknown. |
| [AnFa01U06](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505028/) | Finland: Kankaanpää | Hunted on migration; breeding origin unknown. |
| [AnFa01U07](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505029/) | Finland: Pudasjärvi | Hunted on migration; breeding origin unknown. |
| [AnFa01U08](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505030/) | Finland: Vaala | Hunted on migration; breeding origin unknown. |
| [AnFa01U09](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6505031/) | Finland: Toholampi | Hunted on migration; breeding origin unknown. |

</details>

## Sample quality and selection

**10 of 10** pass sample QC. **8** enter the default cohort. 5 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-23. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [AnFa01U01](sample_qc/decisions.md#dec3) | Unassigned | sample type |
| [AnSe01U01](sample_qc/README.md#choosing-samples) | Unassigned | sample type |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [Uneven sequencing coverage](sample_qc/notes.md#uneven-sequencing-coverage)
- [Sex chromosome interpretation](sample_qc/notes.md#sex-chromosome-interpretation)
- [Sample identity and the captive taiga bean goose](sample_qc/notes.md#sample-identity-and-the-captive-taiga-bean-goose)
- [Population and sampling considerations](sample_qc/notes.md#population-and-sampling-considerations)

## Getting the data

The VCFs contain **all 10 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **8 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965250395.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965250395.1/vcfs/raw.vcf.gz.tbi) | 2.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965250395.1/callable_sites/callable_sites.bed) | 9.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965250395.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965250395.1/qc/plink_input.vcf.gz.csi) | 11.0 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 8
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **8 samples** · [PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788)
  - Ottenburghs J, Honka J, Müskens GJDM, Ellegren H (2020). Recent introgression between Taiga Bean Goose and Tundra Bean Goose results in a largely homogeneous landscape of genetic differentiation. Heredity 125:73-84 [doi:10.1038/s41437-020-0322-z](https://doi.org/10.1038/s41437-020-0322-z) · [evidence](sample_qc/papers.md#prjeb35788)
- **2 samples** · [PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373)
  - Ottenburghs J, Megens HJ, Kraus RHS, Madsen O, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2016). A tree of geese: A phylogenomic perspective on the evolutionary history of True Geese. Molecular Phylogenetics and Evolution 101:303-313 [doi:10.1016/j.ympev.2016.05.021](https://doi.org/10.1016/j.ympev.2016.05.021) · [evidence](sample_qc/papers.md#prjeb20373)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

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
| Depth | Median and range of mean mapped read depth across 8 samples in the default cohort |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
