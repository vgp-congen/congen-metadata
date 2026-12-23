<!-- congen:begin body -->
# *Poecile atricapillus* · Black-capped chickadee

**Reference assembly**  [GCA_030490865.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_030490865.1/) · **bPoeAtr1.hap1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**35 wild samples** · **11.3×** median depth (8.6–18.6×) · **45,171,309** sites · **29** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **14 of 29** default samples. Larger symbols indicate more samples at a site. **15** have only a place name. The PCA uses **29 fitted samples** and 37,423 SNPs. The detailed report includes 6 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

No population structure among the fitted birds: PC1 follows the 2830_31836 family and PC2 the 2830_31849-2830_31850 pair (about 4-5% of variance each); the New York bird falls among the Colorado birds at these common sites, and the projected hybrid and divergent bird sit at the centre because the fit uses black-capped polymorphisms.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Colorado Front Range (Boulder) | USA | 32 | 28 | 13 |
| Unassigned | USA | 3 | 1 | 1 |
| **Total** | | **35** | **29** | **14** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (15)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [2830_31804](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432627/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31805](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432628/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31806](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432629/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31838](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432705/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31840](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432707/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31851](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432717/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31853](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432719/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31856](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432722/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31857](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432723/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31858](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432724/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31860](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432726/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31861](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432727/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31863](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432729/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31864](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432730/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |
| [2830_31867](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432733/) | USA: Colorado, Boulder County | Placed in Boulder County from its band series (2830-318xx, the string used on the Boulder birds mist-netted in June-July 2018) and the Boulder County study; exact site and date unknown. |

</details>

## Sample quality and selection

**35 of 35** pass sample QC. **29** enter the default cohort. 28 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [2830_31836](sample_qc/README.md#choosing-samples) | Colorado Front Range (Boulder) | relatedness |
| [2830_31839](sample_qc/README.md#choosing-samples) | Colorado Front Range (Boulder) | relatedness |
| [2830_31841](sample_qc/README.md#choosing-samples) | Colorado Front Range (Boulder) | relatedness |
| [2830_31854](sample_qc/decisions.md#dec12) | Colorado Front Range (Boulder) | relatedness |
| [10_Hybrid_2130_17976](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [2018_47](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 35 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **29 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030490865.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030490865.1/vcfs/raw.vcf.gz.tbi) | 9.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030490865.1/callable_sites/callable_sites.bed) | 7.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030490865.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030490865.1/qc/plink_input.vcf.gz.csi) | 22.1 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 29
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **201.2 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_030490865.1
sample=SAMN12253993
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030490865.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030490865.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_030490865.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **34 samples** · [PRJNA893818](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA893818)
  - Grabenstein KC, Theodosopoulos AN, Semenov GA, Kenyon HL, Pravosudov VV, Taylor SA (2025). Extensive local introgression despite rare contemporary hybridization between two backyard songbirds. Evolution 79(12):2819-2833 [doi:10.1093/evolut/qpaf198](https://doi.org/10.1093/evolut/qpaf198) · [evidence](sample_qc/papers.md#prjna893818)
- **1 sample** · [PRJNA545868](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA545868)
  - Feng S, Stiller J, Deng Y, et al. (2020). Dense sampling of bird diversity increases power of comparative genomics. Nature 587(7833):252-257 [doi:10.1038/s41586-020-2873-9](https://doi.org/10.1038/s41586-020-2873-9) · [evidence](sample_qc/papers.md#prjna545868)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 48891](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=48891) |
| Reference | bPoeAtr1.hap1 · `GCA_030490865.1` · paired RefSeq `GCF_030490865.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 35 sheet rows · 35 samples · 306 contigs |
| Depth | Median and range across all 35 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
