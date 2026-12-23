<!-- congen:begin body -->
# *Myotis myotis*

**Reference assembly**  [GCA_014108235.2](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_014108235.2/) · **mMyoMyo1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**11 wild samples** · **13.3×** median depth (3.7–41.6×) · **47,765,561** sites · **7** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> Only 7 samples are in the default cohort.

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **7** have only a place name. The PCA uses **8 fitted samples** and 46,146 SNPs. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Moravia (Czech Republic) | Czech Republic | 7 | 7 | 0 |
| Unassigned | France | 4 | 0 | 0 |
| **Total** | | **11** | **7** | **0** |

**Place names without coordinates** · Czech Republic: Moravia, Simon a Juda Mine (7). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Eight passing bats fitted. PC1 separates the single French bat (US100, the genome individual) from the seven Czech bats; PC2 and further axes each isolate one Czech bat with near-equal variance, so the Czech hibernation-site sample has no internal structure. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**8 of 11** pass sample QC. **7** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [MMY243_Myotis_myotis](sample_qc/decisions.md#dec4) | Unassigned | QC failure |
| [MMY4_Myotis_myotis](sample_qc/decisions.md#dec5) | Unassigned | QC failure |

**Excluded by design** · [SAMN07678038](sample_qc/README.md#choosing-samples) · Reference individual · [SAMN14734277](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 11 samples**. The [cohort table](unrelated.tsv) identifies the 7 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_014108235.2/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_014108235.2/vcfs/raw.vcf.gz.tbi) | 4.5 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_014108235.2/callable_sites/callable_sites.bed) | 4.5 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_014108235.2/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_014108235.2/qc/plink_input.vcf.gz.csi) | 11.4 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 7
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **7 samples** · [PRJNA1051501](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1051501)
  - Twort VG, Laine VN, Field KA, Whiting-Fawcett F, Ito F, Reiman M, Bartonicka T, Fritze M, Ilyukha VA, Belkin VV, Khizhkin EA, Reeder DM, Fukui D, Jiang TL, Lilley TM (2024). Signals of positive selection in genomes of palearctic Myotis-bats coexisting with a fungal pathogen. BMC Genomics 25: 828 [doi:10.1186/s12864-024-10722-3](https://doi.org/10.1186/s12864-024-10722-3) · [evidence](sample_qc/papers.md#prjna1051501)
- **2 samples** · [PRJNA1031993](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1031993)
  - Foley NM, Harris AJ, Bredemeyer KR, Ruedi M, Puechmaille SJ, Teeling EC, Criscitiello MF, Murphy WJ (2024). Karyotypic stasis and swarming influenced the evolution of viral tolerance in a species-rich bat radiation. Cell Genomics 4(2): 100482 [doi:10.1016/j.xgen.2023.100482](https://doi.org/10.1016/j.xgen.2023.100482) · [evidence](sample_qc/papers.md#prjna1031993)
- **1 sample** · [PRJNA399444](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA399444)
  - Zoonomia Consortium: Genereux DP, Serres A, Armstrong J, Johnson J, Marinescu VD, Murén E, Juan D, Bejerano G, Casewell NR, Chemnick LG, et al. (2020). A comparative genomics multitool for scientific discovery and conservation. Nature 587(7833): 240-245 [doi:10.1038/s41586-020-2876-6](https://doi.org/10.1038/s41586-020-2876-6) · [evidence](sample_qc/papers.md#prjna399444)
- **1 sample** · [PRJNA628559](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA628559)
  - Jebb D, Huang Z, Pippel M, Hughes GM, Lavrichenko K, Devanna P, Winkler S, Jermiin LS, Skirmuntt EC, Katzourakis A, Burkitt-Gray L, Ray DA, Sullivan KAM, Roscito JG, Kirilenko BM, Dávalos LM, Corthals AP, Power ML, Jones G, Ransome RD, Dechmann DKN, Locatelli AG, Puechmaille SJ, Fedrigo O, Jarvis ED, Hiller M, Vernes SC, Myers EW, Teeling EC (2020). Six reference-quality genomes reveal evolution of bat adaptations. Nature 583(7817): 578-584 [doi:10.1038/s41586-020-2486-3](https://doi.org/10.1038/s41586-020-2486-3) · [evidence](sample_qc/papers.md#prjna628559)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 51298](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=51298) |
| Reference | mMyoMyo1.pri · `GCA_014108235.2` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 11 sheet rows · 11 samples · 51 contigs |
| Depth | Median and range across all 11 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
