<!-- congen:begin body -->
# *Acanthopagrus latus* · Yellowfin seabream

**Reference assembly**  [GCA_904848185.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_904848185.1/) · **fAcaLat1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**142 samples** · **8.1×** median depth (5.2–45.5×) · **83,057,266** sites · **115** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **54 of 115** default samples. Larger symbols indicate more samples at a site. **61** have only a place name. The PCA uses **116 fitted samples** and 10,944 SNPs. The detailed report includes 18 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| South China coast | China | 123 | 115 | 54 |
| Unassigned | China, unknown | 19 | 0 | 0 |
| **Total** | | **142** | **115** | **54** |

**Place names without coordinates** · China (21) · China: Fujian, Xiamen–Wuyu coastal area (1) · China: Guangdong, Chaozhou (20) · China: Guangdong, Zhuhai (19). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

## Species notes

Report PCA of passing A. latus: no geographic structure (each axis about 1.1% of variance); outlying points are relative pairs, not populations. The divergent ZH_01 and 17 ZJ_ fish (projected, not fitted) fall near the centre only because projection onto A. latus axes cannot show their divergence. [Full PCA and interpretation](sample_qc/README.md#population-structure)

[Read the species notes](sample_qc/notes.md)

## Sample quality and selection

**137 of 142** pass sample QC. **115** enter the default cohort. 112 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Reviewed** by Tim on 2026-12-23. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (26)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Whole Genome Resequencing of Acanthopagrus latus](sample_qc/decisions.md#dec8) | South China coast | QC failure |
| [Whole Genome Resequencing of Acanthopagrus latus](sample_qc/decisions.md#dec8) | South China coast | QC failure |
| [Whole Genome Resequencing of Acanthopagrus latus](sample_qc/decisions.md#dec8) | South China coast | QC failure |
| [XM3](sample_qc/README.md#choosing-samples) | South China coast | QC failure |
| [ZH_03](sample_qc/decisions.md#dec13) | South China coast | QC failure |
| [ZJ3](sample_qc/README.md#choosing-samples) | South China coast | DNA quality |
| [ZJ4](sample_qc/README.md#choosing-samples) | South China coast | DNA quality |
| [ZH_01](sample_qc/decisions.md#dec11) | Unassigned | reviewed exclusion |
| [ZJ_01](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_02](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_03](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_04](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_05](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_06](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_07](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_08](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_09](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_10](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_11](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_12](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_13](sample_qc/decisions.md#dec23) | Unassigned | DNA quality |
| [ZJ_14](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_15](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_16](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_17](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [ZJ_18](sample_qc/README.md#choosing-samples) | Unassigned | sample type |

</details>

**Excluded by design** · [SAMN15589920](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. Their individual QC results remain in the [sample table](sample_qc.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 142 samples**. The [cohort table](unrelated.tsv) identifies the 115 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_904848185.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_904848185.1/vcfs/raw.vcf.gz.tbi) | 42.1 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_904848185.1/callable_sites/callable_sites.bed) | 0.9 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_904848185.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_904848185.1/qc/plink_input.vcf.gz.csi) | 55.6 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 115
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **80 samples** · [PRJNA1380438](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1380438)
  - Hu Y, Wang W, Wang H, Gao Z, Zhu X, Yang Y, Lu J (2026). The pangenome of Acanthopagrus provides genomic variation evidence for genetic diversity. iScience 115539 [doi:10.1016/j.isci.2026.115539](https://doi.org/10.1016/j.isci.2026.115539) · [evidence](sample_qc/papers.md#prjna1380438)
- **50 samples** · [PRJNA1149977](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1149977)
  - Li Y, Yang J, Fang Y, Zhang R, Cai Z, Shan B, Miao X, Lin L, Song P, Zhang J (2025). Genomic Insights into the Population Genetics and Adaptive Evolution of Yellow Seabream (Acanthopagrus latus) with Whole-Genome Resequencing. Animals 15(5):745 [doi:10.3390/ani15050745](https://doi.org/10.3390/ani15050745) · [evidence](sample_qc/papers.md#prjna1149977)
- **10 samples** · [PRJNA1141615](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1141615)
  - Yang J, Cai Z, Fang Y, Shan B, Zhang R, Lin L, Li Y, Zhang J (2024). Whole-Genome Resequencing Reveals Signatures of Adaptive Evolution in Acanthopagrus latus and Rhabdosargus sarba. Animals 14(16):2339 [doi:10.3390/ani14162339](https://doi.org/10.3390/ani14162339) · [evidence](sample_qc/papers.md#prjna1141615)
- **1 sample** · [PRJNA647536](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA647536)
  - Lu J, Gao D, Sims Y, Fang W, Collins J, Torrance J, Lin G, Xie J, Liu J, Howe K (2022). Chromosome-level Genome Assembly of Acanthopagrus latus Provides Insights into Salinity Stress Adaptation of Sparidae. Marine Biotechnology 24:655-660 [doi:10.1007/s10126-022-10119-x](https://doi.org/10.1007/s10126-022-10119-x) · [evidence](sample_qc/papers.md#prjna647536)
- **1 sample** · [PRJNA688781](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA688781)
  - Pan C, Gao C, Chen T, Chen X, Yang C, Zeng D, Feng P, Jiang W, Peng M (2021). The complete mitochondrial genome of yellowfin seabream, Acanthopagrus latus (Percoiformes, Sparidae) from Beibu Bay. Mitochondrial DNA Part B 6(4) [doi:10.1080/23802359.2021.1907804](https://doi.org/10.1080/23802359.2021.1907804) · [evidence](sample_qc/papers.md#prjna688781)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8177](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8177) |
| Reference | fAcaLat1.1 · `GCA_904848185.1` · paired RefSeq `GCF_904848185.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 142 sheet rows · 142 samples · 65 contigs |
| Depth | Median and range across all 142 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
