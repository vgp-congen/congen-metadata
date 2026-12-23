<!-- congen:begin body -->
# *Dryobates pubescens* · Downy woodpecker

**Reference assembly**  [GCA_014839835.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_014839835.1/) · **bDryPub1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**21 samples** · **19.2×** median depth (8.8–29.3×) · **40,940,451** sites · **20** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **8 of 20** default samples. Larger symbols indicate more samples at a site. **11** have only a place name. **1** has no reported location. The PCA uses **21 fitted samples** and 42,477 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 separates the western birds (Rocky Mountains, Montana and, less strongly, the Pacific Northwest) from the East and PC2 the Pacific Northwest, matching the clusters of Moreira et al.; PC3 is structure within the East.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| East | USA, unknown | 16 | 15 | 4 |
| Pacific Northwest | USA | 2 | 2 | 2 |
| Rocky Mountains | USA | 2 | 2 | 2 |
| Unassigned | USA | 1 | 1 | 0 |
| **Total** | | **21** | **20** | **8** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (12)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [BGI_N307](https://www.ncbi.nlm.nih.gov/biosample/SAMN02314405/) | USA: Montana, Powell County, Marcum Mountain | — |
| [Dpub_601435](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575279/) | USA: Virginia, Bath County | — |
| [Dpub_601512](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575280/) | USA: Virginia, Wise County | — |
| [Dpub_601603](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575281/) | USA: Virginia, Smyth County | — |
| [Dpub_602089](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575282/) | USA: Maryland, Prince George's County | The museum record gives the locality as the Patuxent Wildlife Research Center (Gabrielson Building); nothing suggests the bird was held there. |
| [Dpub_636213](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575283/) | USA: Maryland, Dorchester County | — |
| [Dpub_636216](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575284/) | USA: Maryland, Wicomico County | — |
| [Dpub_641490](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575285/) | USA: Virginia, Alleghany County | — |
| [Dpub_651003](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575286/) | USA: Maryland, Dorchester County | — |
| [Dpub_652991](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575287/) | USA: Maryland, Dorchester County | — |
| [Dpub_653015](https://www.ncbi.nlm.nih.gov/biosample/SAMN48575288/) | USA: Maryland, Dorchester County | — |
| [Dryobates_pubescens_15939](https://www.ncbi.nlm.nih.gov/biosample/SAMN09081280/) | Unknown | University of Kansas Biodiversity Institute tissue KU 15939; no collection locality was found. |

</details>

## Sample quality and selection

**21 of 21** pass sample QC. **20** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

**Excluded by design** · [SAMN12629497](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 21 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **20 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_014839835.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_014839835.1/vcfs/raw.vcf.gz.tbi) | 6.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_014839835.1/callable_sites/callable_sites.bed) | 3.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_014839835.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_014839835.1/qc/plink_input.vcf.gz.csi) | 17.0 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 20
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **10 samples** · [PRJNA1264660](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1264660)
  - Osipova E, Balakrishnan CN, Spottiswoode CN, Lund J, DaCosta JM, Hauber ME, Warren WC, Sorenson MD, Sackton TB (2026) Comparative population genomics reveals convergent adaptation across independent origins of avian obligate brood parasitism. Nature Ecology & Evolution 10(1):128-139 [doi:10.1038/s41559-025-02919-w](https://doi.org/10.1038/s41559-025-02919-w) · [evidence](sample_qc/papers.md#prjna1264660)
- **8 samples** · [PRJNA917637](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA917637)
  - Moreira LR, Smith BT (2023) Convergent genomic signatures of local adaptation across a continental-scale environmental gradient. Science Advances 9(20):eadd0560 [doi:10.1126/sciadv.add0560](https://doi.org/10.1126/sciadv.add0560) · [evidence](sample_qc/papers.md#prjna917637)
- **1 sample** · [PRJNA1462765](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1462765)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1462765)
- **1 sample** · [PRJNA212874](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA212874)
  - Zhang G, Li C, Li Q, Li B, Larkin DM, Lee C, et al. (2014) Comparative genomics reveals insights into avian genome evolution and adaptation. Science 346(6215):1311-1320 [doi:10.1126/science.1251385](https://doi.org/10.1126/science.1251385) · [evidence](sample_qc/papers.md#prjna212874)
- **1 sample** · [PRJNA464344](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA464344)
  - Manthey JD, Moyle RG, Boissinot S (2018) Multiple and independent phases of transposable element amplification in the genomes of Piciformes (woodpeckers and allies). Genome Biology and Evolution 10(6):1445-1456 [doi:10.1093/gbe/evy105](https://doi.org/10.1093/gbe/evy105) · [evidence](sample_qc/papers.md#prjna464344)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 118200](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=118200) |
| Reference | bDryPub1.pri · `GCA_014839835.1` · paired RefSeq `GCF_014839835.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 22 sheet rows · 21 samples · 181 contigs |
| Depth | Median and range across all 21 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
