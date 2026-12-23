<!-- congen:begin body -->
# *Dasypus novemcinctus* · Nine-banded armadillo

**Reference assembly**  [GCA_030445035.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_030445035.2/) · **mDasNov1.1.hap2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**11 samples** · **27.5×** median depth (16.4–32.7×) · **30,137,051** sites · **9** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 9 samples are in the default cohort.

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **5** have only a place name. **4** have no reported location. The PCA uses **9 fitted samples** and 63,531 SNPs.

The five quadruplet litters form one tight cluster; the Texas A&M animals each sit apart on their own axis, so most variation here is between scattered individuals of unknown origin.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Arkansas-Louisiana (USA) | USA | 5 | 5 | 0 |
| Unassigned | Unknown | 6 | 4 | 0 |
| **Total** | | **11** | **9** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (9)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [DNO0002](https://www.ncbi.nlm.nih.gov/biosample/SAMN51799585/) | Unknown | Origin not recorded; the source paper states that the origin of each sample was not known. |
| [DNO6](https://www.ncbi.nlm.nih.gov/biosample/SAMN51799587/) | Unknown | Origin not recorded; the source paper states that the origin of each sample was not known. |
| [H2316](https://www.ncbi.nlm.nih.gov/biosample/SAMN51799588/) | Unknown | Origin not recorded; the source paper states that the origin of each sample was not known. |
| [H2317](https://www.ncbi.nlm.nih.gov/biosample/SAMN51799589/) | Unknown | Origin not recorded; the source paper states that the origin of each sample was not known. |
| [Quadruplets 12-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN13390506/) | USA | Mother captured pregnant from the wild in 2012 at an unreported site, probably in Arkansas or Louisiana; litter born in outdoor pens at the University of the Ozarks holding facility (Clarksville, Arkansas) and later kept at the National Hansen's Disease Program colony (Baton Rouge, Louisiana). Neither facility is the origin. |
| [Quadruplets 15-50](https://www.ncbi.nlm.nih.gov/biosample/SAMN13390507/) | USA | Mother captured pregnant from the wild in 2015 at an unreported site, probably in Arkansas or Louisiana; litter born in outdoor pens at the University of the Ozarks holding facility (Clarksville, Arkansas) and later kept at the National Hansen's Disease Program colony (Baton Rouge, Louisiana). Neither facility is the origin. |
| [Quadruplets 16-20](https://www.ncbi.nlm.nih.gov/biosample/SAMN13390508/) | USA | Mother captured pregnant from the wild in 2016 at an unreported site, probably in Arkansas or Louisiana; litter born in outdoor pens at the University of the Ozarks holding facility (Clarksville, Arkansas) and later kept at the National Hansen's Disease Program colony (Baton Rouge, Louisiana). Neither facility is the origin. |
| [Quadruplets 16-30](https://www.ncbi.nlm.nih.gov/biosample/SAMN13390509/) | USA | Mother captured pregnant from the wild in 2016 at an unreported site, probably in Arkansas or Louisiana; litter born in outdoor pens at the University of the Ozarks holding facility (Clarksville, Arkansas) and later kept at the National Hansen's Disease Program colony (Baton Rouge, Louisiana). Neither facility is the origin. |
| [Quadruplets 16-90](https://www.ncbi.nlm.nih.gov/biosample/SAMN13390510/) | USA | Mother captured pregnant from the wild in 2016 at an unreported site, probably in Arkansas or Louisiana; litter born in outdoor pens at the University of the Ozarks holding facility (Clarksville, Arkansas) and later kept at the National Hansen's Disease Program colony (Baton Rouge, Louisiana). Neither facility is the origin. |

</details>

## Sample quality and selection

**10 of 11** pass sample QC. **9** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [DNO0001](sample_qc/decisions.md#dec10) | Unassigned | QC failure |
| [DNO0003](sample_qc/decisions.md#dec6) | Unassigned | DNA quality |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 11 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **9 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/vcfs/raw.vcf.gz.tbi) | 3.2 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/callable_sites/callable_sites.bed) | 13.5 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/qc/plink_input.vcf.gz.csi) | 12.5 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 9
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **406.7 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2
sample=SAMN13390506
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030445035.2/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **6 samples** · [PRJNA1333566](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1333566)
  - Foley NM, Rasulis RG, Wani Z, Mendoza Cerna MN, Figueiró HV, Koepfli KP, Raudsepp T, Murphy WJ (2026). An ancient recombination desert is a speciation supergene in placental mammals. Nature 649(8099):1228-1236 [doi:10.1038/s41586-025-09740-2](https://doi.org/10.1038/s41586-025-09740-2) · [evidence](sample_qc/papers.md#prjna1333566)
- **5 samples** · [PRJNA591897](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA591897)
  - Ballouz S, Kawaguchi RK, Pena MT, Fischer S, Crow M, French L, Knight FM, Adams LB, Gillis J (2023). The transcriptional legacy of developmental stochasticity. Nature Communications 14:7226 [doi:10.1038/s41467-023-43024-5](https://doi.org/10.1038/s41467-023-43024-5) · [evidence](sample_qc/papers.md#prjna591897)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9361](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9361) |
| Reference | mDasNov1.1.hap2 · `GCA_030445035.2` · paired RefSeq `GCF_030445035.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 11 sheet rows · 11 samples · 546 contigs |
| Depth | Median and range across all 11 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
