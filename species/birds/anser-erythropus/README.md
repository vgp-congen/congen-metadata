<!-- congen:begin body -->
# *Anser erythropus* · Lesser white-fronted goose

**Reference assembly**  [GCA_965277985.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_965277985.1/) · **bAnsEry1.hap1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**24 samples** · **13.9×** median depth (8.6–29.7×) · **30,801,496** sites · **18** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC8](sample_qc/decisions.md#dec8) · Is NRM 20036732 (AnEr01U01b), a Swedish museum specimen with no locality, date or captive label, a wild bird? *interim: unknown (type_basis paper), no location; out of the default cohort. Alternative: wild (possible), which would add one Swedish candidate. An enquiry to the Swedish Museum of Natural History about the specimen history could settle it.* (1 sample)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **18** have only a place name. The PCA uses **21 fitted samples** and 49,016 SNPs. The detailed report includes 2 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 separates the Swedish birds from the Russian and Norwegian birds, which form one cluster; captive and unknown-origin birds and the Swedish sibling pair SWE01-SWE06 lie between them.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Russian and Norwegian (Western Main and Norwegian Fennoscandian) | Norway, Russia | 9 | 8 | 0 |
| Swedish (Fennoscandian, Swedish breeding population) | Sweden | 11 | 10 | 0 |
| Unassigned | Sweden, unknown | 4 | 0 | 0 |
| **Total** | | **24** | **18** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (18)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [AnEr01U03](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262534/) | Sweden: Hälsingland, Hudiksvall | Museum specimen collected at Hudiksvall, a moulting and staging site of the Swedish breeding population. |
| [P7752_101](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456484/) | Sweden: Hudiksvall | Caught and ringed at Hudiksvall, a moulting and staging site of the Swedish breeding population; breeding site not recorded. |
| [P7752_102](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456485/) | Sweden: Hudiksvall | Caught and ringed at Hudiksvall, a moulting and staging site of the Swedish breeding population; breeding site not recorded. |
| [P7752_103](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456486/) | Sweden: Hudiksvall | Caught and ringed at Hudiksvall, a moulting and staging site of the Swedish breeding population; breeding site not recorded. |
| [P7752_104](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456487/) | Sweden: Hudiksvall | Caught and ringed at Hudiksvall, a moulting and staging site of the Swedish breeding population; breeding site not recorded. |
| [P7752_105](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456488/) | Sweden: Hudiksvall | Caught and ringed at Hudiksvall, a moulting and staging site of the Swedish breeding population; breeding site not recorded. |
| [P7752_107](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456490/) | Sweden: Hudiksvall | Caught and ringed at Hudiksvall, a moulting and staging site of the Swedish breeding population; breeding site not recorded. |
| [P7752_108](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456491/) | Sweden: Hudiksvall | Caught and ringed at Hudiksvall, a moulting and staging site of the Swedish breeding population; breeding site not recorded. |
| [P7752_109](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456492/) | Sweden: Hudiksvall | Caught and ringed at Hudiksvall, a moulting and staging site of the Swedish breeding population; breeding site not recorded. |
| [P7752_111](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456494/) | Sweden: Hudiksvall | Caught and ringed at Hudiksvall, a moulting and staging site of the Swedish breeding population; breeding site not recorded. |
| [P7752_113](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456496/) | Russia: Nenets Autonomous Okrug | Captured as a gosling on the breeding grounds; later held at Moscow Zoo and exported to Sweden as a founder of the captive breeding programme. |
| [P7752_114](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456497/) | Russia: Nenets Autonomous Okrug | Captured as a gosling on the breeding grounds; later held at Moscow Zoo and exported to Sweden as a founder of the captive breeding programme. |
| [P7752_115](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456498/) | Russia: Nenets Autonomous Okrug | Captured as a gosling on the breeding grounds; later held at Moscow Zoo and exported to Sweden as a founder of the captive breeding programme. |
| [P7752_116](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456499/) | Russia: Nenets Autonomous Okrug | Captured as a gosling on the breeding grounds; later held at Moscow Zoo and exported to Sweden as a founder of the captive breeding programme. |
| [P7752_117](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456500/) | Norway: Finnmark | BirdLife Norway collection sample of 2000; P1 describes the birds as local nesting birds except one caught at a spring stopover, not identified by row. Submitted under lab ID P7752_117 (RUS17, Russia: Nenets Autonomous Okrug), but its run is the file of P7752_119 (NOR19); origin follows the file (DEC3). |
| [P7752_119](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456501/) | Norway: Finnmark | BirdLife Norway collection sample of 2000; P1 describes the birds as local nesting birds except one caught at a spring stopover, not identified by row. |
| [P7752_120](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456502/) | Norway: Finnmark | BirdLife Norway collection sample of 2000; P1 describes the birds as local nesting birds except one caught at a spring stopover, not identified by row. |
| [P7752_121](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7456503/) | Norway: Finnmark | BirdLife Norway collection sample of 2000; P1 describes the birds as local nesting birds except one caught at a spring stopover, not identified by row. |

</details>

## Sample quality and selection

**23 of 24** pass sample QC. **18** enter the default cohort. 16 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [P7752_112](sample_qc/README.md#choosing-samples) | Russian and Norwegian (Western Main and Norwegian Fennoscandian) | relatedness |
| [P7752_106](sample_qc/decisions.md#dec11) | Swedish (Fennoscandian, Swedish breeding population) | relatedness |
| [AnEr01U01](sample_qc/decisions.md#dec10) | Unassigned | sample type |
| [AnEr01U01b](sample_qc/decisions.md#dec8) | Unassigned | sample type |
| [AnEr01U02](sample_qc/decisions.md#dec9) | Unassigned | sample type |
| [P7752_110](sample_qc/decisions.md#dec4) | Unassigned | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 24 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **18 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/vcfs/raw.vcf.gz.tbi) | 5.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/callable_sites/callable_sites.bed) | 4.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/plink_input.vcf.gz.csi) | 19.5 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 18
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **20 samples** · [PRJEB40857](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB40857)
  - Díez-del-Molino D, von Seth J, Gyllenstrand N, Widemo F, Liljebäck N, Svensson M, Sjögren-Gulve P, Dalén L (2020). Population genomics reveals lack of greater white-fronted introgression into the Swedish lesser white-fronted goose. Scientific Reports 10:18347 [doi:10.1038/s41598-020-75315-y](https://doi.org/10.1038/s41598-020-75315-y) · [evidence](sample_qc/papers.md#prjeb40857)
- **3 samples** · [PRJEB35788](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB35788)
  - Ottenburghs J, Honka J, Heikkinen ME, Madsen J, Müskens GJDM, Ellegren H (2023). Highly differentiated loci resolve phylogenetic relationships in the Bean Goose complex. BMC Ecology and Evolution 23:2 [doi:10.1186/s12862-023-02103-3](https://doi.org/10.1186/s12862-023-02103-3) · [evidence](sample_qc/papers.md#prjeb35788)
- **1 sample** · [PRJEB20373](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB20373)
  - Ottenburghs J, Megens HJ, Kraus RHS, van Hooft P, van Wieren SE, Crooijmans RPMA, Ydenberg RC, Groenen MAM, Prins HHT (2017). A history of hybrids? Genomic patterns of introgression in the True Geese. BMC Evolutionary Biology 17:201 [doi:10.1186/s12862-017-1048-2](https://doi.org/10.1186/s12862-017-1048-2) · [evidence](sample_qc/papers.md#prjeb20373)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 132586](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=132586) |
| Reference | bAnsEry1.hap1.1 · `GCA_965277985.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 26 sheet rows · 24 samples · 926 contigs |
| Depth | Median and range across all 24 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
