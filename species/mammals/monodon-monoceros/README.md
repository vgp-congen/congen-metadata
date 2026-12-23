<!-- congen:begin body -->
# *Monodon monoceros* · Narwhal

**Reference assembly**  [GCA_005190385.4](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_005190385.4/) · **mMonMon2.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**65 wild samples** · **19.2×** median depth (1.6–61.1×) · **15,785,487** sites · **60** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **58 of 60** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. **1** has no reported location. The PCA uses **60 fitted samples** and 49,400 SNPs. The detailed report includes 1 additional projection. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Structure is weak (about 2% of variance per axis): PC1 separates northern Hudson Bay from Baffin Bay animals and the unassigned Zoonomia genome is pinned at the edge.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Baffin Bay | Canada | 51 | 48 | 48 |
| Northern Hudson Bay | Canada | 11 | 11 | 10 |
| Unassigned | Canada, Greenland, unknown | 3 | 1 | 0 |
| **Total** | | **65** | **60** | **58** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [MonMon_3_DISCOVAR](https://www.ncbi.nlm.nih.gov/biosample/SAMN07678023/) | Unknown | No collection locality recorded. Provider: Ocean Genome Legacy (Northeastern University). P6 illustrates collecting tissue from a narwhal taken in an Inuit hunt between Pond Inlet and Bylot Island but does not say which of its two narwhal genomes that was. |
| [S_20_00708](https://www.ncbi.nlm.nih.gov/biosample/SAMN33394077/) | Canada: Repulse Bay | Harvested in northern Hudson Bay at Repulse Bay (Naujaat) in 2001. |

## Sample quality and selection

**61 of 65** pass sample QC. **60** enter the default cohort. 57 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [94_RAHM_IQ_162](sample_qc/decisions.md#dec2) | Baffin Bay | QC failure |
| [B96_393_SB](sample_qc/decisions.md#dec3) | Baffin Bay | relatedness |
| [RA_HM_IQ_121](sample_qc/decisions.md#dec2) | Baffin Bay | QC failure |
| [Narwhal](sample_qc/decisions.md#dec5) | Unassigned | QC failure |

**Excluded by design** · [SAMN10872456](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 65 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **60 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4/vcfs/filtered.vcf.gz.tbi) | 8.7 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4/vcfs/raw.vcf.gz.tbi) | 6.2 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4/callable_sites/callable_sites.bed) | 2.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4/qc/plink_input.vcf.gz.csi) | 42.3 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **8.7 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 60

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o monodon-monoceros.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index monodon-monoceros.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,083.8 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4
sample=SAMN07678023
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_005190385.4/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **60 samples** · [PRJNA1026538](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1026538)
  - de Greef E, Müller C, Thorstensen MJ, Ferguson SH, Watt CA, Marcoux M, Petersen SD, Garroway CJ. 2024. Unraveling the Genetic Legacy of Commercial Whaling and Population Dynamics in Arctic Bowhead Whales and Narwhals. Global Change Biology 30(10): e17528. [doi:10.1111/gcb.17528](https://doi.org/10.1111/gcb.17528) · [evidence](sample_qc/papers.md#prjna1026538)
- **2 samples** · [PRJNA520934](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA520934)
  - *no publication found* · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna520934-1)
  - *no publication found* · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna520934-2)
- **1 sample** · [PRJNA399349](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399349)
  - Zoonomia Consortium. 2020. A comparative genomics multitool for scientific discovery and conservation. Nature 587: 240-245. [doi:10.1038/s41586-020-2876-6](https://doi.org/10.1038/s41586-020-2876-6) · [evidence](sample_qc/papers.md#prjna399349)
- **1 sample** · [PRJNA508363](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA508363)
  - Westbury MV, Petersen B, Garde E, Heide-Jørgensen MP, Lorenzen ED. 2019. Narwhal Genome Reveals Long-Term Low Genetic Diversity despite Current Large Abundance Size. iScience 15: 592-599. [doi:10.1016/j.isci.2019.03.023](https://doi.org/10.1016/j.isci.2019.03.023) · [evidence](sample_qc/papers.md#prjna508363)
- **1 sample** · [PRJNA925093](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA925093)
  - Bringloe TT, Parent GJ. 2023. Contrasting new and available reference genomes to highlight uncertainties in assemblies and areas for future improvement: an example with monodontid species. BMC Genomics 24: 693. [doi:10.1186/s12864-023-09779-3](https://doi.org/10.1186/s12864-023-09779-3) · [evidence](sample_qc/papers.md#prjna925093)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 40151](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=40151) |
| Reference | mMonMon2.pri · `GCA_005190385.4` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 67 sheet rows · 65 samples · 91 contigs |
| Depth | Median and range across all 65 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
