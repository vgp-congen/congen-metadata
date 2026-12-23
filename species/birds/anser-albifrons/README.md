<!-- congen:begin body -->
# *Anser albifrons* · White-fronted goose

**Reference assembly**  [GCA_976913865.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_976913865.1/) · **bAnsAlb1.hap1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**11 wild samples** · **10** in the default cohort · **23.5×** median cohort depth (16.4–27.3×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **9** have only a place name. **1** has no reported location. The PCA uses **10 fitted samples** and 73,537 SNPs. The detailed report includes 1 additional projection. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

The first four axes each explain about 11% of the variance, with one or two birds driving each axis. AnAl01U02 (PRJEB20373) falls among the birds collected in the Netherlands. We see no clear population structure in this sample.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| A. albifrons, one unstructured group | Netherlands, unknown | 11 | 10 | 0 |
| **Total** | | **11** | **10** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (10)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [AnAl01F01](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262509/) | Netherlands: Maren-Kessel | Collection locality of a dead bird (G. Müskens collection). The paper gives no coordinates, collection date or breeding origin. |
| [AnAl01F02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262510/) | Netherlands: Lith | Collection locality of a dead bird (G. Müskens collection). The paper gives no coordinates, collection date or breeding origin. |
| [AnAl01F03](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262511/) | Netherlands: Kollumerland | Collection locality of a dead bird (G. Müskens collection). The paper gives no coordinates, collection date or breeding origin. |
| [AnAl01F04](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262512/) | Netherlands: Maren-Kessel | Collection locality of a dead bird (G. Müskens collection). The paper gives no coordinates, collection date or breeding origin. |
| [AnAl01F05](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262513/) | Netherlands: Maren-Kessel | Collection locality of a dead bird (G. Müskens collection). The paper gives no coordinates, collection date or breeding origin. |
| [AnAl01M02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262515/) | Netherlands: Lith | Collection locality of a dead bird (G. Müskens collection). The paper gives no coordinates, collection date or breeding origin. |
| [AnAl01M03](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262516/) | Netherlands: Kollumerland | Collection locality of a dead bird (G. Müskens collection). The paper gives no coordinates, collection date or breeding origin. |
| [AnAl01M04](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262517/) | Netherlands: Maren-Kessel | Collection locality of a dead bird (G. Müskens collection). The paper gives no coordinates, collection date or breeding origin. |
| [AnAl01M05](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262518/) | Netherlands: Maren-Kessel | Collection locality of a dead bird (G. Müskens collection). The paper gives no coordinates, collection date or breeding origin. |
| [AnAl01U02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104378305/) | Unknown | Blood sample of a wild bird provided via the Müskens collection. P2 and P3 give no sampling locality. |

</details>

## Sample quality and selection

**11 of 11** pass sample QC. **10** enter the default cohort. 7 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-23. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [AnAl01M01](sample_qc/decisions.md#dec5) | A. albifrons, one unstructured group | relatedness |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [Why do three birds lose more genotype calls?](sample_qc/notes.md#why-do-three-birds-lose-more-genotype-calls)
- [Why do apparent heterozygotes cluster near the end of Z?](sample_qc/notes.md#why-do-apparent-heterozygotes-cluster-near-the-end-of-z)

## Getting the data

The VCFs contain **all 11 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **10 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_976913865.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_976913865.1/vcfs/raw.vcf.gz.tbi) | 3.5 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_976913865.1/callable_sites/callable_sites.bed) | 9.6 MiB | BED mask |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 10
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **10 samples** · [PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788)
  - Ottenburghs J, Honka J, Heikkinen ME, Madsen J, Müskens GJDM, Ellegren H (2023). Highly differentiated loci resolve phylogenetic relationships in the Bean Goose complex. BMC Ecology and Evolution 23:2 [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3) · [evidence](sample_qc/papers.md#prjeb35788)
- **1 sample** · [PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373)
  - Ottenburghs J, Megens HJ, Kraus RHS, Madsen O, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2016). A tree of geese: A phylogenomic perspective on the evolutionary history of True Geese. Molecular Phylogenetics and Evolution 101:303-313 [doi:10.1016/j.ympev.2016.05.021](https://doi.org/10.1016/j.ympev.2016.05.021) · [evidence](sample_qc/papers.md#prjeb20373)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-09. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 50365](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=50365) |
| Reference | bAnsAlb1.hap1.1 · `GCA_976913865.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 13 sheet rows · 11 samples · 1337 contigs |
| Depth | Median and range of mean mapped read depth across 10 samples in the default cohort |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
