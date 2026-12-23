<!-- congen:begin body -->
# *Gadus morhua* · Atlantic cod

**Reference assembly**  [GCA_902167405.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_902167405.1/) · **gadMor3.0** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**473 samples** · **10.9×** median depth (8.0–40.9×) · **89,931,898** sites · **286** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **153 of 286** default samples. Larger symbols indicate more samples at a site. **133** have only a place name. The PCA uses **346 fitted samples** and 19,883 SNPs. The detailed report includes 44 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Northeast Atlantic | Iceland, North Sea, Norway, Oresund | 335 | 253 | 134 |
| Northwest Atlantic | Canada | 34 | 33 | 19 |
| Unassigned | Norway | 104 | 0 | 0 |
| **Total** | | **473** | **286** | **153** |

**Place names without coordinates** · Canada: Gulf of Maine (14) · Iceland: South and south-east coast (75) · Norway: Lofoten (44). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Report PCA of QC-passing fish on 18 autosomes without the inversion chromosomes: PC1 separates the Northwest Atlantic (Newfoundland, Gulf of Maine, Labrador) from the east; PC2 is a gradient from Iceland and Lofoten to Skagerrak coastal and fjord cod; PC3 and PC4 pick out breeding-programme families (hollow points are projected close relatives). [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**393 of 473** pass sample QC. **286** enter the default cohort. 283 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (187)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [122855Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122858Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122860Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122862Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122865Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122867Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122872Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122874Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122875Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122877Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122879Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122881Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122882Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122883Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122886Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122887Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122889Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122892Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122894Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122896Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122902Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122907Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122908Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122913Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122914Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122915Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122916Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122920Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122922Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122923Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [122924Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126562Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126564Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126566Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126572Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126582Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126583Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126584Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126586Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126587Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126588Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126591Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126593Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126598Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126601Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126604Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126611Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126624Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126625Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126626Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126628Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126629Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126631Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126635Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [126641Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3781Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3782Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3783Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3784Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3785Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3788Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3796Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3800Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3804Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3806Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3810Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3813Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3815Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3816Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3819Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3821Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3822Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3826Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3827Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3831Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3832Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3839Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3844Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [3848Ice.bam](sample_qc/README.md#choosing-samples) | Northeast Atlantic | QC failure |
| [RIS_27](sample_qc/decisions.md#dec4) | Northeast Atlantic | QC failure |
| [RIS_28](sample_qc/decisions.md#dec5) | Northeast Atlantic | DNA quality |
| [TVE1105170101](sample_qc/decisions.md#dec5) | Northeast Atlantic | DNA quality |
| [GOM0907020](sample_qc/decisions.md#dec6) | Northwest Atlantic | DNA quality |
| [Sample_1](sample_qc/decisions.md#dec10) | Unassigned | sample type |
| [Sample_108_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_132_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_133_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_134_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_138_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_13_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_140_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_151_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_152_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_153_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_155_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_15_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_162_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_164_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_168_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_172_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_173_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_199_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_1_NEAC](sample_qc/decisions.md#dec10) | Unassigned | sample type |
| [Sample_200_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_201_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_205_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_214_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_215_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_223_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_224_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_230_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_249_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_251_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_253_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_256_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_258_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_267_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_271_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_272_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_274_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_276_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_27_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_280_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_283_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_285_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_286_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_28_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_291_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_303_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_304_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_310_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_312_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_328_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_329_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_338_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_33_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_347_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_349_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_350_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_35_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_363_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_364_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_365_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_36_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_37_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_387_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_389_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_3_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_400_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_402_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_403_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_405_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_408_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_40_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_41_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_422_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_424_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_433_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_436_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_437_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_43_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_448_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_449_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_456_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_458_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_46_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_477_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_47_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_494_NEAC](sample_qc/decisions.md#dec7) | Unassigned | sample type |
| [Sample_496_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_497_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_500_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_501_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_510_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_511_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_63_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_69_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_72_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_73_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_75_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_79_NCC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_80_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_84_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_85_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_87_CROSS](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_88_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Sample_89_NEAC](sample_qc/README.md#choosing-samples) | Unassigned | sample type |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 473 samples**. The [cohort table](unrelated.tsv) identifies the 286 default samples by `sample_id`.

| File | Size | Contents |
|---|---:|---|
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1/vcfs/filtered.vcf.gz.tbi) | 261.6 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1/vcfs/raw.vcf.gz.tbi) | 164.8 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1/callable_sites/callable_sites.bed) | 4.3 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1/qc/plink_input.vcf.gz.csi) | 218.6 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `unrelated.tsv` available locally. This reads the entire **261.6 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 286

base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1
bcftools view -S default.txt -Oz -o gadus-morhua.default.vcf.gz \
  "$base/vcfs/filtered.vcf.gz"
bcftools index gadus-morhua.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **2,306.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1
sample=SAMEA117628901
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_902167405.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 7 BioProjects</strong></summary>

- **154 samples** · [PRJNA663624](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA663624)
  - Árnason E, Koskela J, Halldórsdóttir K, Eldon B (2023) Sweepstakes reproductive success via pervasive and recurrent selective sweeps. eLife 12:e80781 [doi:10.7554/eLife.80781](https://doi.org/10.7554/eLife.80781) · [evidence](sample_qc/papers.md#prjna663624)
- **104 samples** · [PRJEB12803](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB12803)
  - Kirubakaran TG, Grove H, Kent MP, Sandve SR, Baranski M, Nome T, De Rosa MC, Righino B, Johansen T, Otterå H, Sonesson A, Lien S, Andersen Ø (2016) Two adjacent inversions maintain genomic differentiation between migratory and stationary ecotypes of Atlantic cod. Molecular Ecology 25:2130-2143 [doi:10.1111/mec.13592](https://doi.org/10.1111/mec.13592) · [evidence](sample_qc/papers.md#prjeb12803)
- **98 samples** · [PRJEB29231](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB29231)
  - Barth JMI, Villegas-Ríos D, Freitas C, Moland E, Star B, André C, Knutsen H, Bradbury I, Dierking J, Petereit C, Righton D, Metcalfe J, Jakobsen KS, Olsen EM, Jentoft S (2019) Disentangling structural genomic and behavioural barriers in a sea of connectivity. Molecular Ecology 28:1394-1411 [doi:10.1111/mec.15010](https://doi.org/10.1111/mec.15010) · [evidence](sample_qc/papers.md#prjeb29231)
- **52 samples** · [PRJEB83307](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB83307)
  - Helmerson C, Durant JM, Hoff SNK, Brieuc MSO, Berg PR, Jorde PE, Maurstad MF, Bradbury I, Kjesbu OS, Godiksen JA, Stenseth NC, Star B, Jakobsen KS, Jentoft S (2025) A century of anthropogenic perturbations impact genomic signatures of the iconic migratory Atlantic cod. Science Advances 11:eadp3342 [doi:10.1126/sciadv.adp3342](https://doi.org/10.1126/sciadv.adp3342) · [evidence](sample_qc/papers.md#prjeb83307)
- **37 samples** · [PRJEB41431](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB41431)
  - Pinsky ML, Eikeset AM, Helmerson C, Bradbury IR, Bentzen P, Morris C, Gondek-Wyrozemska AT, Baalsrud HT, Brieuc MSO, Kjesbu OS, Godiksen JA, Barth JMI, Matschiner M, Stenseth NC, Jakobsen KS, Jentoft S, Star B (2021) Genomic stability through time despite decades of exploitation in cod on both sides of the Atlantic. PNAS 118:e2025453118 [doi:10.1073/pnas.2025453118](https://doi.org/10.1073/pnas.2025453118) · [evidence](sample_qc/papers.md#prjeb41431)
- **19 samples** · [PRJNA689357](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA689357)
  - Sodeland M, Jentoft S, Jorde PE, Mattingsdal M, Albretsen J, Kleiven AR, Synnes AEW, Espeland SH, Olsen EM, André C, Stenseth NC, Knutsen H (2022) Stabilizing selection on Atlantic cod supergenes through a millennium of extensive exploitation. PNAS 119:e2114904119 [doi:10.1073/pnas.2114904119](https://doi.org/10.1073/pnas.2114904119) · [evidence](sample_qc/papers.md#prjna689357)
- **9 samples** · [PRJEB43149](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB43149)
  - Matschiner M, Barth JMI, Tørresen OK, Star B, Baalsrud HT, Brieuc MSO, Pampoulie C, Bradbury I, Jakobsen KS, Jentoft S (2022) Supergene origin and maintenance in Atlantic cod. Nature Ecology & Evolution 6:469-481 [doi:10.1038/s41559-022-01661-x](https://doi.org/10.1038/s41559-022-01661-x) · [evidence](sample_qc/papers.md#prjeb43149)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8049](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8049) |
| Reference | gadMor3.0 · `GCA_902167405.1` · paired RefSeq `GCF_902167405.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 473 sheet rows · 473 samples · 226 contigs |
| Depth | Median and range across all 473 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
