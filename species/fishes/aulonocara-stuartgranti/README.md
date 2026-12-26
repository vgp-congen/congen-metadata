<!-- congen:begin body -->
# *Aulonocara stuartgranti* · Flavescent peacock cichlid

**Reference assembly**  [GCA_965226115.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_965226115.1/) · **fAulStu2.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**35 samples** · **4** in the default cohort · **15.0×** median cohort depth (13.7–15.5×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 4 samples are in the default cohort.

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **3 of 4** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. The PCA uses **11 fitted samples** and 38,216 SNPs. The detailed report includes 21 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Genetic structure of the passing, non-concern fish: the Cambridge lab stock, the Usisya lab strain, Nkhata Bay and Cape Maclear separate clearly; only the four wild fish form the default cohort.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Cambridge lab stock | Unknown | 24 | 0 | 0 |
| Cape Maclear (Thumbi West) | Malawi | 1 | 1 | 0 |
| Nkhata Bay | Malawi | 3 | 3 | 3 |
| Unassigned | Unknown | 1 | 0 | 0 |
| Usisya lab strain | Malawi | 6 | 0 | 0 |
| **Total** | | **35** | **4** | **3** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [ERS23795720](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806099/) | Malawi: Lake Malawi, Lake Malawi National Park, Thumbi West Rock Garden | — |

## Sample quality and selection

**34 of 35** pass sample QC. **4** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-26. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (31)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [90297](sample_qc/decisions.md#dec6) | Cambridge lab stock | QC failure |
| [90298](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90299](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90308](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90309](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90310](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90319](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90320](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90321](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90330](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90331](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90332](sample_qc/README.md#choosing-samples) | Cambridge lab stock | DNA quality |
| [90342](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90343](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90344](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90354](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90355](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90356](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90366](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90367](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90368](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90378](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [90379](sample_qc/decisions.md#dec17) | Cambridge lab stock | sample type |
| [90380](sample_qc/README.md#choosing-samples) | Cambridge lab stock | sample type |
| [A__stuartgranti_female_offspring_1-sc-2016623](sample_qc/README.md#choosing-samples) | Usisya lab strain | sample type |
| [A__stuartgranti_female_offspring_2-sc-2016625](sample_qc/README.md#choosing-samples) | Usisya lab strain | sample type |
| [Aulonocara_stuartgranti__Usisya___father_-sc-2013-01-28T12:01:21Z-1530727](sample_qc/decisions.md#dec10) | Usisya lab strain | sample type |
| [Aulonocara_stuartgranti__Usisya___mother_-sc-2013-01-28T12:01:22Z-1530728](sample_qc/README.md#choosing-samples) | Usisya lab strain | sample type |
| [Aulonocara_stuartgranti__Usisya___offspring_-sc-2013-01-28T12:01:23Z-1530729](sample_qc/README.md#choosing-samples) | Usisya lab strain | sample type |
| [ERS23795754](sample_qc/README.md#choosing-samples) | Usisya lab strain | sample type |
| [Aulonocara_stuartgranti__maisoni_-sc-2012-12-14T14:26:39Z-1512704](sample_qc/README.md#choosing-samples) | Unassigned | DNA quality |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [Population structure and taxonomic uncertainty](sample_qc/notes.md#population-structure-and-taxonomic-uncertainty)
- [Conflicting sex metadata](sample_qc/notes.md#conflicting-sex-metadata)

## Getting the data

The VCFs contain **all 35 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **4 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/vcfs/raw.vcf.gz.tbi) | 3.4 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/callable_sites/callable_sites.bed) | 10.0 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/qc/plink_input.vcf.gz.csi) | 24.4 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 4
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **305.7 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1
sample=SAMEA117805487
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965226115.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **24 samples** · [PRJEB48145](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48145)
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb48145)
- **6 samples** · [PRJEB1254](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB1254)
  - Malinsky M, Svardal H, Tyers AM, Miska EA, Genner MJ, Turner GF, Durbin R (2018). Whole genome sequences of Malawi cichlids reveal multiple radiations interconnected by gene flow. Nature Ecology & Evolution 2(12):1940-1955 [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x) · 3 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb1254-1)
  - Malinsky M, Svardal H, Tyers AM, Miska EA, Genner MJ, Turner GF, Durbin R (2018). Whole genome sequences of Malawi cichlids reveal multiple radiations interconnected by gene flow. Nature Ecology & Evolution 2(12):1940-1955 [doi:10.1038/s41559-018-0717-x](https://doi.org/10.1038/s41559-018-0717-x) · 3 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb1254-2)
- **5 samples** · [PRJEB21343](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB21343)
  - Blumer LM, Burskaia V, Artiushin I, Saha J, Camacho Garcia J, et al., Durbin R, Svardal H (2025). Introgression dynamics of sex-linked chromosomal inversions shape the Malawi cichlid radiation. Science 388(6752):eadr9961 [doi:10.1126/science.adr9961](https://doi.org/10.1126/science.adr9961) · [evidence](sample_qc/papers.md#prjeb21343)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 286572](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=286572) |
| Reference | fAulStu2.1 · `GCA_965226115.1` · paired RefSeq `GCF_965226115.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 54 sheet rows · 35 samples · 23 contigs |
| Depth | Median and range of mean mapped read depth across 4 samples in the default cohort |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
