<!-- congen:begin body -->
# *Balaenoptera musculus* · Blue whale

**Reference assembly**  [GCA_009873245.3](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_009873245.3/) · **mBalMus1.pri.v3** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**22 wild samples** · **20** in the default cohort · **17.8×** median cohort depth (9.8–38.4×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **18 of 20** default samples. Larger symbols indicate more samples at a site. **2** have only a place name. The PCA uses **21 fitted samples** and 61,094 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Three populations: Western Australian pygmy blue whales split on PC1, the single North Atlantic whale on PC2/PC3; the Pacific animals form one cloud, with the three Peru/Ecuador biopsies at one edge.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Eastern Pacific | Ecuador, Mexico, Pacific Ocean, Peru, USA | 15 | 14 | 14 |
| North Atlantic | North Atlantic Ocean | 1 | 1 | 0 |
| Western Australia | Australia | 6 | 5 | 4 |
| **Total** | | **22** | **20** | **18** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [23984](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171318/) | Australia: Western Australia | No coordinates were published or recorded for this biopsy. |
| [Bmu_8065](https://www.ncbi.nlm.nih.gov/biosample/SAMN07201754/) | North Atlantic Ocean | A later reanalysis gives Iceland, without stating a source; the generating study gives no locality. DNA came from a cell culture established 1969-1974. |

## Sample quality and selection

**22 of 22** pass sample QC. **20** enter the default cohort. 17 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-26. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [23982](sample_qc/decisions.md#dec5) | Western Australia | DNA quality |

**Excluded by design** · [SAMN12287136](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [Unusual heterozygosity in four individuals](sample_qc/notes.md#unusual-heterozygosity-in-four-individuals)
- [Population structure in the eastern Pacific](sample_qc/notes.md#population-structure-in-the-eastern-pacific)

## Getting the data

The VCFs contain **all 22 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **20 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3/vcfs/filtered.vcf.gz.tbi) | 7.1 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3/vcfs/raw.vcf.gz.tbi) | 5.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3/callable_sites/callable_sites.bed) | 4.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3/qc/plink_input.vcf.gz.csi) | 18.8 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **7.1 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 20

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o balaenoptera-musculus.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index balaenoptera-musculus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **470.0 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3
sample=SAMN07201754
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009873245.3/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **20 samples** · [PRJNA955240](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA955240)
  - Wolf M, de Jong MJ, Janke A (2025). Ocean-Wide Conservation Genomics of Blue Whales Suggest New Northern Hemisphere Subspecies. Molecular Ecology 34(2):e17619 [doi:10.1111/mec.17619](https://doi.org/10.1111/mec.17619) · [evidence](sample_qc/papers.md#prjna955240)
- **1 sample** · [PRJNA1008646](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008646)
  - Bukhman YV, Morin PA, Meyer S, Chu LF, Jacobsen JK, Antosiewicz-Bourget J, et al. (2024). A High-Quality Blue Whale Genome, Segmental Duplications, and Historical Demography. Molecular Biology and Evolution 41(3):msae036 [doi:10.1093/molbev/msae036](https://doi.org/10.1093/molbev/msae036) · [evidence](sample_qc/papers.md#prjna1008646)
- **1 sample** · [PRJNA389516](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA389516)
  - Árnason Ú, Lammers F, Kumar V, Nilsson MA, Janke A (2018). Whole-genome sequencing of the blue whale and other rorquals finds signatures for introgressive gene flow. Science Advances 4(4):eaap9873 [doi:10.1126/sciadv.aap9873](https://doi.org/10.1126/sciadv.aap9873) · [evidence](sample_qc/papers.md#prjna389516)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9771](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9771) |
| Reference | mBalMus1.pri.v3 · `GCA_009873245.3` · paired RefSeq `GCF_009873245.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 22 sheet rows · 22 samples · 106 contigs |
| Depth | Median and range of mean mapped read depth across 20 samples in the default cohort |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
