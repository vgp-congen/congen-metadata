<!-- congen:begin body -->
# *Balaenoptera acutorostrata* · Minke whale

**Reference assembly**  [GCA_949987535.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_949987535.1/) · **mBalAcu1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**10 samples** · **26.3×** median depth (10.6–41.9×) · **12,657,686** sites · **8** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 8 samples are in the default cohort.

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC5](sample_qc/decisions.md#dec5) · With no record, collection entry or paper giving its origin, is the minke whale genome Z 30011 wild (possible) or unknown? *interim: wild (possible), type_basis judgement. Nothing documents how the tissue was obtained, but a minke whale tissue held for a five-species mysticete comparative study is expected to come from a stranded, bycaught, biopsied or harvested wild animal, and no captive origin is credible. A literal reading of POLICY 54 (a provider with no documented context gives unknown) would make it unknown and remove it from the default subset (selected 8 would become 7).* (1 sample)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **7** have only a place name. **1** has no reported location. The PCA uses **8 fitted samples** and 48,706 SNPs.

All eight individual genomes are North Pacific minke whales; PC axes separate the unpapered Z 30011 genome (PRJNA1018098) from the seven Korean bycatch whales, which show weaker substructure among themselves.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| North Pacific | South Korea, unknown | 8 | 8 | 0 |
| Unassigned | Atlantic Ocean, Pacific Ocean | 2 | 0 | 0 |
| **Total** | | **10** | **8** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (8)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [Common minke](https://www.ncbi.nlm.nih.gov/biosample/SAMN37420689/) | Unknown | — |
| [MW30](https://www.ncbi.nlm.nih.gov/biosample/SAMN03339797/) | South Korea: east coast | Bycaught in fishing nets at Hupo, Ganggu, Pohang or elsewhere off the east coast of Korea; the paper does not say which whale came from which place. |
| [MW34](https://www.ncbi.nlm.nih.gov/biosample/SAMN03339798/) | South Korea: east coast | Bycaught in fishing nets at Hupo, Ganggu, Pohang or elsewhere off the east coast of Korea; the paper does not say which whale came from which place. |
| [MW35](https://www.ncbi.nlm.nih.gov/biosample/SAMN03339799/) | South Korea: east coast | Bycaught in fishing nets at Hupo, Ganggu, Pohang or elsewhere off the east coast of Korea; the paper does not say which whale came from which place. |
| [MW37](https://www.ncbi.nlm.nih.gov/biosample/SAMN03339800/) | South Korea: east coast | Bycaught in fishing nets at Hupo, Ganggu, Pohang or elsewhere off the east coast of Korea; the paper does not say which whale came from which place. |
| [MinkeWhale-00](https://www.ncbi.nlm.nih.gov/biosample/SAMN02192642/) | South Korea: east coast | Accidentally killed (bycatch) off the east coast of Korea; the exact site is not given. |
| [MinkeWhale-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN02192644/) | South Korea: east coast | Accidentally killed (bycatch) off the east coast of Korea; the exact site is not given. |
| [MinkeWhale-04](https://www.ncbi.nlm.nih.gov/biosample/SAMN02192670/) | South Korea: east coast | Accidentally killed (bycatch) off the east coast of Korea; the exact site is not given. |

</details>

## Sample quality and selection

**8 of 10** pass sample QC. **8** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [AT](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PA](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/vcfs/raw.vcf.gz.tbi) | 1.3 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/callable_sites/callable_sites.bed) | 22.6 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949987535.1/qc/plink_input.vcf.gz.csi) | 11.3 MiB | Thinned panel for sample QC |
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

- **4 samples** · [PRJNA274879](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA274879)
  - Park JY, An YR, Kanda N, An CM, An HS, Kang JH, et al. (2015). Cetaceans evolution: insights from the genome sequences of common minke whales. BMC Genomics 16:13 [doi:10.1186/s12864-015-1213-1](https://doi.org/10.1186/s12864-015-1213-1) · [evidence](sample_qc/papers.md#prjna274879)
- **3 samples** · [PRJNA72723](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA72723)
  - Yim HS, Cho YS, Guang X, Kang SG, Jeong JY, Cha SS, et al. (2014). Minke whale genome and aquatic adaptation in cetaceans. Nature Genetics 46(1):88-92 [doi:10.1038/ng.2835](https://doi.org/10.1038/ng.2835) · [evidence](sample_qc/papers.md#prjna72723)
- **2 samples** · [PRJNA335553](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA335553)
  - Malde K, Seliussen BB, Quintela M, Dahle G, Besnier F, Skaug HJ, et al. (2017). Whole genome resequencing reveals diagnostic markers for investigating global migration and hybridization between minke whale species. BMC Genomics 18:76 [doi:10.1186/s12864-016-3416-5](https://doi.org/10.1186/s12864-016-3416-5) · [evidence](sample_qc/papers.md#prjna335553)
- **1 sample** · [PRJNA1018098](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1018098)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1018098)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9767](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9767) |
| Reference | mBalAcu1.1 · `GCA_949987535.1` · paired RefSeq `GCF_949987535.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 13 sheet rows · 10 samples · 1375 contigs |
| Depth | Median and range across all 10 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
