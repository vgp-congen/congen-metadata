<!-- congen:begin body -->
# *Rhamphochromis sp*

**Reference assembly**  [GCA_963969265.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_963969265.1/) · **fRhaChi2.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**11 samples** · **15.5×** median depth (8.7–16.0×) · **7,247,354** sites · **10** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **10 of 10** default samples. Larger symbols indicate more samples at a site. The PCA uses **11 fitted samples** and 49,342 SNPs. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Ten wild Lake Chilingali fish (2004 and 2009) and the one aquarium-strain fish (pink): look for whether the captive fish or either sequencing batch sits apart from the wild cluster.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Lake Chilingali | Malawi | 10 | 10 | 10 |
| Unassigned | Malawi | 1 | 0 | 0 |
| **Total** | | **11** | **10** | **10** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

**11 of 11** pass sample QC. **10** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [ERS23795918](sample_qc/README.md#choosing-samples) | Unassigned | sample type |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963969265.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963969265.1/vcfs/raw.vcf.gz.tbi) | 828.4 MiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963969265.1/callable_sites/callable_sites.bed) | 6.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963969265.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_963969265.1/qc/plink_input.vcf.gz.csi) | 11.3 MiB | Thinned panel for sample QC |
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

- **9 samples** · [PRJEB21343](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB21343)
  - Blumer LM, Burskaia V, Artiushin I, Saha J, ... Turner GF, Durbin R, Svardal H. 2025. Introgression dynamics of sex-linked chromosomal inversions shape the Malawi cichlid radiation. Science 388(6752):eadr9961. [doi:10.1126/science.adr9961](https://doi.org/10.1126/science.adr9961) · [evidence](sample_qc/papers.md#prjeb21343)
- **2 samples** · [PRJNA1241418](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1241418)
  - Yang L, Scott H, Ngatunga BP, Shechonge AH, Turner GF, Genner MJ. 2026. Dynamic body size evolution during speciation of predatory cichlid fishes in the Lake Malawi superradiation. Genome Research 36(5):949. [doi:10.1101/gr.281193.125](https://doi.org/10.1101/gr.281193.125) · [evidence](sample_qc/papers.md#prjna1241418)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 454631](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=454631) |
| Reference | fRhaChi2.1 · `GCA_963969265.1` · paired RefSeq `GCF_963969265.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 11 sheet rows · 11 samples · 82 contigs |
| Depth | Median and range across all 11 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
