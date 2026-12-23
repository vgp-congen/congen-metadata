<!-- congen:begin body -->
# *Catharus ustulatus* · Swainson's thrush

**Reference assembly**  [GCA_009819885.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_009819885.2/) · **bCatUst1.pri.v2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**50 wild samples** · **8.4×** median depth (1.1–35.5×) · **89,797,357** sites · **33** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **24 of 33** default samples. Larger symbols indicate more samples at a site. **8** have only a place name. **1** has no reported location. The PCA uses **34 fitted samples** and 14,947 SNPs. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Coast Mountains hybrid zone (admixed) | Canada, USA, unknown | 30 | 24 | 15 |
| Unassigned | Unknown | 2 | 0 | 0 |
| coastal subspecies group | Canada, Costa Rica | 9 | 5 | 5 |
| inland subspecies group | Canada, USA | 9 | 4 | 4 |
| **Total** | | **50** | **33** | **24** |

**Place names without coordinates** · Canada: British Columbia (8). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 separates coastal from inland ancestry, with hybrid-zone birds spread between the parental samples. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**36 of 50** pass sample QC. **33** enter the default cohort. 31 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (16)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [CH31H07_S81_L001](sample_qc/README.md#choosing-samples) | Coast Mountains hybrid zone (admixed) | QC failure |
| [CI04H03_S91_L001](sample_qc/README.md#choosing-samples) | Coast Mountains hybrid zone (admixed) | QC failure |
| [DH27H05](sample_qc/README.md#choosing-samples) | Coast Mountains hybrid zone (admixed) | QC failure |
| [DH28H09](sample_qc/README.md#choosing-samples) | Coast Mountains hybrid zone (admixed) | QC failure |
| [JF05K04](sample_qc/README.md#choosing-samples) | Coast Mountains hybrid zone (admixed) | QC failure |
| [KF22K02](sample_qc/README.md#choosing-samples) | Coast Mountains hybrid zone (admixed) | QC failure |
| [KF08K03](sample_qc/decisions.md#dec7) | coastal subspecies group | QC failure |
| [coastal_1](sample_qc/decisions.md#dec1) | coastal subspecies group | QC failure |
| [coastal_2](sample_qc/decisions.md#dec1) | coastal subspecies group | QC failure |
| [genome_reads](sample_qc/README.md#choosing-samples) | coastal subspecies group | QC failure |
| [KF14K01](sample_qc/decisions.md#dec8) | inland subspecies group | DNA quality |
| [KF16K01](sample_qc/decisions.md#dec8) | inland subspecies group | DNA quality |
| [inland_1](sample_qc/decisions.md#dec1) | inland subspecies group | QC failure |
| [inland_2](sample_qc/decisions.md#dec1) | inland subspecies group | QC failure |
| [GBS Lane 1](sample_qc/decisions.md#dec2) | Unassigned | QC failure |
| [GBS Lane 2](sample_qc/decisions.md#dec2) | Unassigned | QC failure |

</details>

**Excluded by design** · [SAMN12618602](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 50 samples**. The [cohort table](unrelated.tsv) identifies the 33 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819885.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819885.2/vcfs/raw.vcf.gz.tbi) | 21.0 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819885.2/callable_sites/callable_sites.bed) | 3.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819885.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_009819885.2/qc/plink_input.vcf.gz.csi) | 27.0 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 33
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 7 BioProjects</strong></summary>

- **22 samples** · [PRJNA979932](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA979932)
  - Justen HC, Easton WE, Delmore KE (2024). Mapping seasonal migration in a songbird hybrid zone -- heritability, genetic correlations, and genomic patterns linked to speciation. Proceedings of the National Academy of Sciences USA 121(18):e2313442121 [doi:10.1073/pnas.2313442121](https://doi.org/10.1073/pnas.2313442121) · [evidence](sample_qc/papers.md#prjna979932)
- **17 samples** · [PRJNA1024534](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1024534)
  - Blain SA, Justen HC, Easton W, Delmore KE (2024). Reduced hybrid survival in a migratory divide between songbirds. Ecology Letters 27(4):e14420 [doi:10.1111/ele.14420](https://doi.org/10.1111/ele.14420) · [evidence](sample_qc/papers.md#prjna1024534)
- **5 samples** · [PRJNA275819](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA275819)
  - Delmore KE, Hübner S, Kane NC, Schuster R, Andrew RL, Câmara F, Guigó R, Irwin DE (2015). Genomic analysis of a migratory divide reveals candidate genes for migration and implicates selective sweeps in generating islands of differentiation. Molecular Ecology 24(8):1873-1888 [doi:10.1111/mec.13150](https://doi.org/10.1111/mec.13150) · [evidence](sample_qc/papers.md#prjna275819)
- **2 samples** · [PRJNA321499](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA321499)
  - Delmore KE, Toews DPL, Germain RR, Owens GL, Irwin DE (2016). The genetics of seasonal migration and plumage color. Current Biology 26(16):2167-2173 [doi:10.1016/j.cub.2016.06.015](https://doi.org/10.1016/j.cub.2016.06.015) · [evidence](sample_qc/papers.md#prjna321499)
- **2 samples** · [PRJNA761298](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA761298)
  - Termignoni-Garcia F, Kirchman JJ, Clark J, Edwards SV (2022). Comparative population genomics of cryptic speciation and adaptive divergence in Bicknell's and Gray-cheeked thrushes (Aves: Catharus bicknelli and Catharus minimus). Genome Biology and Evolution 14(1):evab255 [doi:10.1093/gbe/evab255](https://doi.org/10.1093/gbe/evab255) · [evidence](sample_qc/papers.md#prjna761298)
- **1 sample** · [PRJNA1008127](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1008127)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1008127)
- **1 sample** · [PRJNA1130443](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1130443)
  - Pegan TM, Kimmitt AA, Benz BW, Weeks BC, Aubry Y, Burg TM, Hudon J, Jones AW, Kirchman JJ, Ruegg KC, Winger BM (2025). Long-distance seasonal migration to the tropics promotes genetic diversity but not gene flow in boreal birds. Nature Ecology & Evolution [doi:10.1038/s41559-025-02699-3](https://doi.org/10.1038/s41559-025-02699-3) · 1 sample of this BioProject (matched by run) · [evidence](sample_qc/papers.md#prjna1130443-1)
  - *no publication found* · 1 sample of this BioProject (matched by run) · [evidence](sample_qc/papers.md#prjna1130443-2)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 91951](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=91951) |
| Reference | bCatUst1.pri.v2 · `GCA_009819885.2` · paired RefSeq `GCF_009819885.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 55 sheet rows · 50 samples · 161 contigs |
| Depth | Median and range across all 50 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
