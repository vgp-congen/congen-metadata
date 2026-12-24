<!-- congen:begin body -->
# *Astatotilapia calliptera* · Eastern happy

**Reference assembly**  [GCA_964374335.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964374335.1/) · **fAstCal68.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**149 samples** · **122** in the default cohort · **14.5×** median cohort depth (10.7–26.5×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **113 of 122** default samples. Larger symbols indicate more samples at a site. **9** have only a place name. The PCA uses **139 fitted samples** and 24,184 SNPs. The detailed report includes 7 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 separates the 103 plotted Lake Masoko fish from the other wild groups (three Masoko DNA quality concerns omitted); PC2 orders the Lake Malawi catchment fish from Lake Malombe and Luwawa in the south to Mbaka and Itupi in the north; PC3 separates Lake Kingiri and the Tanzanian group of unknown locality (PRJEB48921). Grey points are laboratory fish (Masoko-like founders and juveniles, a southern-like family and F1 siblings); hollow points are relatives projected after fitting.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Lake Kingiri | Tanzania | 5 | 5 | 5 |
| Lake Malawi catchment | Malawi, Songwe River, site 81, Tanzania, unknown | 12 | 11 | 5 |
| Lake Masoko | Tanzania | 106 | 103 | 103 |
| PRJEB48921 Tanzanian group | Tanzania | 3 | 3 | 0 |
| Unassigned | Unknown | 23 | 0 | 0 |
| **Total** | | **149** | **122** | **113** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (9)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [Astatotilapia_calliptera__Itupi_-sc-2288191](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3388877/) | Tanzania: Itupi River, Lower Itupi | If this fish came from the laboratory Itupi strain, the place is the strain's source river rather than its own capture site. |
| [Astatotilapia_calliptera__Itupi_-sc-2288192](https://www.ncbi.nlm.nih.gov/biosample/SAMEA3388878/) | Tanzania: Itupi River, Upper Itupi | If this fish came from the laboratory Itupi strain, the place is the strain's source river rather than its own capture site. |
| [ERS23795664](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806043/) | Malawi: Lake Malombe, Chimwala | — |
| [ERS23795665](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806044/) | Malawi: Lake Malombe, Chimwala | — |
| [ERS23795667](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806046/) | Malawi: Lake Malombe, Chimwala | — |
| [ERS23795668](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117806047/) | Malawi: Lake Malombe, Chimwala | — |
| [e8f96d48-84e0-11ec-a703-fa163eea3084](https://www.ncbi.nlm.nih.gov/biosample/SAMEA12814437/) | Tanzania | From the BioProject title and the record subject ID; either a crater lake (black/yellow study) or Lake Rukwa and its inflowing rivers; the site is not recorded. |
| [e9454a38-84e0-11ec-a703-fa163eea3084](https://www.ncbi.nlm.nih.gov/biosample/SAMEA12814442/) | Tanzania | From the BioProject title and the record subject ID; either a crater lake (black/yellow study) or Lake Rukwa and its inflowing rivers; the site is not recorded. |
| [e95470f8-84e0-11ec-a703-fa163eea3084](https://www.ncbi.nlm.nih.gov/biosample/SAMEA12814443/) | Tanzania | From the BioProject title and the record subject ID; either a crater lake (black/yellow study) or Lake Rukwa and its inflowing rivers; the site is not recorded. |

</details>

## Sample quality and selection

**149 of 149** pass sample QC. **122** enter the default cohort. 121 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-24. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (27)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [A__calliptera_Salima_female_offspring-sc-2016626](sample_qc/decisions.md#dec8) | Lake Malawi catchment | sample type |
| [de8cad5c-89c6-11e8-a3e4-3c4a9275d6c8](sample_qc/README.md#choosing-samples) | Lake Masoko | DNA quality |
| [df574fee-89c6-11e8-a3e4-3c4a9275d6c8](sample_qc/README.md#choosing-samples) | Lake Masoko | DNA quality |
| [eb42103c-89c6-11e8-a3e4-3c4a9275d6c8](sample_qc/README.md#choosing-samples) | Lake Masoko | DNA quality |
| [16179](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [16182](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [16189](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [16194](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [16195](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [16197](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [16202](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [16265](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [16266](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [16267](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [16270](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [58733](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [58734](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [58735](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [58738](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [58740](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [58755](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [58771](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [58773](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [58774](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [90300](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [90311](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [90312](sample_qc/README.md#choosing-samples) | Unassigned | sample type |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

**Additional findings**

- [Evidence of low-level cross-sample contamination](sample_qc/notes.md#evidence-of-low-level-cross-sample-contamination)
- [Population structure within Lake Masoko](sample_qc/notes.md#population-structure-within-lake-masoko)
- [Other population and provenance considerations](sample_qc/notes.md#other-population-and-provenance-considerations)
- [Chromosome-specific considerations](sample_qc/notes.md#chromosome-specific-considerations)

## Getting the data

The VCFs contain **all 149 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **122 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/vcfs/raw.vcf.gz.tbi) | 15.5 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/callable_sites/callable_sites.bed) | 6.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964374335.1/qc/plink_input.vcf.gz.csi) | 75.2 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 122
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **106 samples** · [PRJEB27804](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB27804)
  - Munby H, Linderoth T, Fischer B, Du M, Vernaz G, Tyers AM, Ngatunga BP, Shechonge A, Denise H, McCarthy SA, Bista I, Miska EA, Santos ME, Genner MJ, Turner GF, Durbin R (2021). Differential use of multiple genetic sex determination systems in divergent ecomorphs of an African crater lake cichlid. bioRxiv 2021.08.05.455235, version 4 (2021-10-05) [doi:10.1101/2021.08.05.455235](https://doi.org/10.1101/2021.08.05.455235) · [evidence](sample_qc/papers.md#prjeb27804)
- **23 samples** · [PRJEB48145](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48145)
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb48145)
- **9 samples** · [PRJEB21343](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB21343)
  - Blumer LM, Burskaia V, Artiushin I, Saha J, Camacho Garcia J, Campuzano Jimenez F, Hooft van Huysduynen A, Elkin J, Fischer B, Van Houtte N, Zhou C, Gresham S, Malinsky M, Linderoth T, et al. (Svardal H and Durbin R corresponding) (2025). Introgression dynamics of sex-linked chromosomal inversions shape the Malawi cichlid radiation. Science 388(6752):eadr9961 [doi:10.1126/science.adr9961](https://doi.org/10.1126/science.adr9961) · [evidence](sample_qc/papers.md#prjeb21343)
- **8 samples** · [PRJEB1254](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB1254)
  - Malinsky M, Challis RJ, Tyers AM, Schiffels S, Terai Y, Ngatunga BP, Miska EA, Durbin R, Genner MJ, Turner GF (2015). Genomic islands of speciation separate cichlid ecomorphs in an East African crater lake. Science 350(6267):1493-1498 [doi:10.1126/science.aac9927](https://doi.org/10.1126/science.aac9927) · 5 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb1254-1)
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · 3 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb1254-2)
- **3 samples** · [PRJEB48921](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB48921)
  - *unpublished: the BioProject describes the data as unpublished, and no paper was found* · [evidence](sample_qc/papers.md#prjeb48921)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8154](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8154) |
| Reference | fAstCal68.1 · `GCA_964374335.1` · paired RefSeq `GCF_964374335.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 151 sheet rows · 149 samples · 31 contigs |
| Depth | Median and range of mean mapped read depth across 122 samples in the default cohort |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
