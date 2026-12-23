<!-- congen:begin body -->
# *Arvicola amphibius* · Eurasian water vole

**Reference assembly**  [GCA_903992535.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_903992535.2/) · **mArvAmp1.2** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**29 samples** · **23.8×** median depth (17.9–27.8×) · **33,740,898** sites · **7** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 7 samples are in the default cohort.

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC6](sample_qc/decisions.md#dec6) · Were DG_Ash and DG_IOG wild-born (caught at Ashford and Isle of Grain, Kent) or bred at Coombeshead from stock of those places? *interim: captive (possible), type_basis judgement, notes captive facility and origin unknown: may be wild-born or captive-bred; location United Kingdom: England, Kent, Ashford and United Kingdom: England, Kent, Isle of Grain (record: wild origin of the animal or of its line); not default-cohort candidates. If the submitters confirm wild capture, both become wild with the same places and enter the candidate pool as the only English wild-origin animals (with a possible relationship check against each other: filtered KING -0.60).* (4 samples)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **7** have only a place name. The PCA uses **12 fitted samples** and 64,978 SNPs. The detailed report includes 2 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| England (south-east captive stocks) | United Kingdom, unknown | 5 | 0 | 0 |
| Scotland (Aberdeen) | United Kingdom | 10 | 7 | 0 |
| Unassigned | United Kingdom, unknown | 14 | 0 | 0 |
| **Total** | | **29** | **7** | **0** |

**Place names without coordinates** · United Kingdom: Scotland, Aberdeen (7). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 (46%) separates the Aberdeen wild voles from the English captive stocks, matching the Scottish and English lineages; PC2 separates the Ashford-origin Coombeshead vole from the other English animals. Two Aberdeen siblings are projected (hollow); the PRJEB94947 duplicate copies are not plotted. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**15 of 29** pass sample QC. **7** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (21)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Sample_1-WW_M](sample_qc/README.md#choosing-samples) | England (south-east captive stocks) | sample type |
| [Sample_10-WW_F](sample_qc/decisions.md#dec9) | England (south-east captive stocks) | sample type |
| [Sample_11-DG_IOG](sample_qc/README.md#choosing-samples) | England (south-east captive stocks) | sample type |
| [Sample_14-DG_Ash](sample_qc/README.md#choosing-samples) | England (south-east captive stocks) | sample type |
| [Sample_3-AV1853](sample_qc/decisions.md#dec14) | Scotland (Aberdeen) | DNA quality |
| [Sample_4-AV1846](sample_qc/decisions.md#dec7) | Scotland (Aberdeen) | relatedness |
| [Sample_8-AV1845](sample_qc/decisions.md#dec7) | Scotland (Aberdeen) | relatedness |
| [PRJEB94947-AV1822](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1830](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1838](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1844](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1845](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1846](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1848](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1849](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1852](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-AV1853](sample_qc/decisions.md#dec14) | Unassigned | QC failure |
| [PRJEB94947-DG_Ash](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-DG_IOG](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [PRJEB94947-WW_F](sample_qc/decisions.md#dec9) | Unassigned | QC failure |
| [PRJEB94947-WW_M](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

**Excluded by design** · [SAMEA994740](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 29 samples**. The [cohort table](unrelated.tsv) identifies the 7 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/vcfs/raw.vcf.gz.tbi) | 7.2 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/callable_sites.bed) | 4.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/plink_input.vcf.gz.csi) | 21.9 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 7
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **672.6 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2
sample=SAMEA117818189
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_903992535.2/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **14 samples** · [PRJEB86998](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB86998)
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb86998)
- **14 samples** · [PRJEB94947](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB94947)
  - *no publication found* · [evidence](sample_qc/papers.md#prjeb94947)
- **1 sample** · [PRJEB22206](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB22206)
  - Carpenter AI, Smith M, Corton C, Oliver K, Skelton J, Betteridge E, Doulcan J, Quail MA, McCarthy SA, Uliano Da Silva M, Howe K, Torrance J, Wood J, Pelan S, Sims Y, Tricomi FF, Challis R, Threlfall J, Mead D, Blaxter M (2021). The genome sequence of the European water vole, Arvicola amphibius Linnaeus 1758. Wellcome Open Research 6:162 [doi:10.12688/wellcomeopenres.16753.1](https://doi.org/10.12688/wellcomeopenres.16753.1) · [evidence](sample_qc/papers.md#prjeb22206)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 1047088](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=1047088) |
| Reference | mArvAmp1.2 · `GCA_903992535.2` · paired RefSeq `GCF_903992535.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 31 sheet rows · 29 samples · 215 contigs |
| Depth | Median and range across all 29 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
