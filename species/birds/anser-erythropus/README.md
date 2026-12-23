<!-- congen:begin body -->
# *Anser erythropus* · Lesser white-fronted goose

**Reference assembly**  [GCA_965277985.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_965277985.1/) · **bAnsEry1.hap1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**24 samples** · **13.9×** median depth (8.6–29.7×) · **30,801,496** sites · **18** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC8](sample_qc/decisions.md#dec8) · Is NRM 20036732 (AnEr01U01b), a Swedish museum specimen with no locality, date or captive label, a wild bird? *interim: unknown (type_basis paper), no location; out of the default cohort. Alternative: wild (possible), which would add one Swedish candidate. An enquiry to the Swedish Museum of Natural History about the specimen history could settle it.* (1 sample)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **18** have only a place name. The PCA uses **21 fitted samples** and 49,016 SNPs. The detailed report includes 2 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Russian and Norwegian (Western Main and Norwegian Fennoscandian) | Norway, Russia | 9 | 8 | 0 |
| Swedish (Fennoscandian, Swedish breeding population) | Sweden | 11 | 10 | 0 |
| Unassigned | Sweden, unknown | 4 | 0 | 0 |
| **Total** | | **24** | **18** | **0** |

**Place names without coordinates** · Norway: Finnmark (4) · Russia: Nenets Autonomous Okrug (4) · Sweden: Hudiksvall (9) · Sweden: Hälsingland, Hudiksvall (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 separates the Swedish birds from the Russian and Norwegian birds, which form one cluster; captive and unknown-origin birds and the Swedish sibling pair SWE01-SWE06 lie between them. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**23 of 24** pass sample QC. **18** enter the default cohort. 16 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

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

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 24 samples**. The [cohort table](unrelated.tsv) identifies the 18 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/vcfs/raw.vcf.gz.tbi) | 5.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/callable_sites/callable_sites.bed) | 4.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_965277985.1/qc/plink_input.vcf.gz.csi) | 19.5 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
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

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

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
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
