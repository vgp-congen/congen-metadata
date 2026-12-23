<!-- congen:begin body -->
# *Betta splendens* · Siamese fighting fish

**Reference assembly**  [GCA_900634795.4](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_900634795.4/) · **fBetSpl5.4** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**150 samples** · **18.0×** median depth (6.8–161.0×) · **56,907,702** sites · **19** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC20](sample_qc/decisions.md#dec20) · Should the offspring of the genome individual stay out of the default cohort like its parents (POLICY 38)? *interim: include. POLICY 38 names the genome individual and its parents only; SAMEA5858261 carries one reference haplotype (filtered hom-ALT rate 0.0093, about a third of its peers), which is the oddity POLICY 38 avoids. A human should decide whether the ruling extends to offspring (proposals.md).* (1 sample)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **19** have only a place name. The PCA uses **107 fitted samples** and 9,206 SNPs. The detailed report includes 29 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 separates the Kanchanaburi wild fish (16 of the 19 selected) from domesticated ornamental betta; Chiang Mai, Phetchaburi and Bang Phlat wild fish and the Bangkok farm stock lie between, and the projected Wild betta fish of divergent lineages sit high on PC2.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Bang Phlat wild | Thailand | 2 | 1 | 0 |
| Bangkok farm wild-type stock | Unknown | 10 | 0 | 0 |
| Chiang Mai and Phetchaburi wild | Thailand | 4 | 2 | 0 |
| Kanchanaburi wild | Thailand | 16 | 16 | 0 |
| Unassigned | Thailand, unknown | 9 | 0 | 0 |
| domesticated ornamental betta | Unknown | 109 | 0 | 0 |
| **Total** | | **150** | **19** | **0** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (19)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [44e2aa60-b9b0-11e9-aebd-68b599768938](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5858261/) | Thailand: Bangkok, Bang Phlat | Collected from the wild as a juvenile in 2017 (P1). |
| [45338980-b9b0-11e9-aebd-68b599768938](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5858264/) | Thailand: Chiang Mai | Collected from the wild as a juvenile in 2017 (P1). |
| [82bf7246-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526510/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [82d172ac-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526511/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [82dae12a-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526513/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [82e3acec-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526514/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [82ed1156-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526515/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [82f61c24-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526517/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [83079bb6-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526516/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [83103582-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526520/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [8318ca94-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526519/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [832a0aac-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526522/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [8332a194-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526523/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [833b3836-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526524/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [8343fc32-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526526/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [8355ea5a-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526527/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [83675196-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526529/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [83707078-1ad8-11e8-9200-3c4a9275d6c8](https://www.ncbi.nlm.nih.gov/biosample/SAMEA6526530/) | Thailand: Kanchanaburi | Wild-caught and imported by the aquarium wholesaler Aquarium Glaser in 2017 (P1). No finer locality or coordinates are published. |
| [fBetSpl1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104381745/) | Thailand: Phetchaburi | — |

</details>

## Sample quality and selection

**137 of 150** pass sample QC. **19** enter the default cohort. 18 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (130)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [BSP1](sample_qc/README.md#choosing-samples) | Bangkok farm wild-type stock | sample type |
| [BSP10](sample_qc/README.md#choosing-samples) | Bangkok farm wild-type stock | sample type |
| [BSP2](sample_qc/README.md#choosing-samples) | Bangkok farm wild-type stock | sample type |
| [BSP3](sample_qc/README.md#choosing-samples) | Bangkok farm wild-type stock | sample type |
| [BSP4](sample_qc/README.md#choosing-samples) | Bangkok farm wild-type stock | sample type |
| [BSP5](sample_qc/README.md#choosing-samples) | Bangkok farm wild-type stock | sample type |
| [BSP6](sample_qc/README.md#choosing-samples) | Bangkok farm wild-type stock | sample type |
| [BSP7](sample_qc/README.md#choosing-samples) | Bangkok farm wild-type stock | sample type |
| [BSP8](sample_qc/decisions.md#dec14) | Bangkok farm wild-type stock | DNA quality |
| [BSP9](sample_qc/README.md#choosing-samples) | Bangkok farm wild-type stock | sample type |
| [44fe12fa-b9b0-11e9-aebd-68b599768938](sample_qc/decisions.md#dec17) | Chiang Mai and Phetchaburi wild | relatedness |
| [4518c50a-b9b0-11e9-aebd-68b599768938](sample_qc/decisions.md#dec17) | Chiang Mai and Phetchaburi wild | relatedness |
| [12-BS300](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [17-BS593](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [2-BS290](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [20-BS308](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [21-BS597](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [25-BS313](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [4-BS100](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [49-BS241](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [63-BS543](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [66-BS162](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [69-BS261](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS690](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS691](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS692](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS694](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS695](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS696](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS697](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS703](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS708](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS713](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS714](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS716](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS725](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS726](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS727](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS728](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS729](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS730](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS731](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS732](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS734](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS735](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS736](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS737](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS741](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS742](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS743](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS744](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS745](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS746](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS748](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS749](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BS751](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Betta splendens Fighter](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Betta splendens GIANT](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Betta splendens HalfMoon](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Betta splendens Halfmoon plakat](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [BettaSRF1.0](sample_qc/decisions.md#dec22) | domesticated ornamental betta | sample type |
| [BettaSRF1.0(2)](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [Giant betta sample 03](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Giant betta sample 04](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Giant betta sample 06](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [Giant betta sample 08](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [Giant betta sample 09](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [Giant betta sample 10](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [Giant betta sample 11](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [Orn0](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn10](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn11](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn12](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn13](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn14](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn16](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn19](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn2](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn20](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn21](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn22](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn23](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn24](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn25](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn27](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn29](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn3](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn30](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn32](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn33](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn35](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn37](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn38](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn39](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn4](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn6](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn7](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn8](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [Orn9](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [XX_female_reseq](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [YY_male_reseq](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_finspot](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_reseq_01](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [betta_reseq_02](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [betta_reseq_08](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [betta_reseq_10](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [betta_reseq_11](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [betta_reseq_12](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [betta_reseq_14](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_reseq_17](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_reseq_21](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | QC failure |
| [betta_reseq_22](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_reseq_23](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_reseq_25](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_reseq_26](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_reseq_28](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_reseq_29](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_reseq_30](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [betta_reseq_35](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [female_denovo](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [male_denovo](sample_qc/README.md#choosing-samples) | domesticated ornamental betta | sample type |
| [44c7b2e6-b9b0-11e9-aebd-68b599768938](sample_qc/decisions.md#dec18) | Unassigned | sample type |
| [betta_reseq_03](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [betta_reseq_04](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [betta_reseq_07](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |
| [betta_reseq_13](sample_qc/decisions.md#dec21) | Unassigned | sample type |
| [betta_reseq_27](sample_qc/decisions.md#dec28) | Unassigned | haploid-like |
| [betta_reseq_31](sample_qc/decisions.md#dec11) | Unassigned | ancestry |
| [betta_reseq_33](sample_qc/decisions.md#dec21) | Unassigned | sample type |
| [betta_reseq_36](sample_qc/README.md#choosing-samples) | Unassigned | ancestry |

</details>

**Excluded by design** · [SAMEA4843593](sample_qc/README.md#choosing-samples) · Reference individual. The default cohort always omits the reference individual and its identified parents. See [individual results (TSV)](sample_metadata.tsv).

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 150 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **19 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/vcfs/raw.vcf.gz.tbi) | 36.9 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/callable_sites/callable_sites.bed) | 1.5 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/qc/plink_input.vcf.gz.csi) | 76.4 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 19
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **750.8 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4
sample=SAMEA104381745
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_900634795.4/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 8 BioProjects</strong></summary>

- **44 samples** · [PRJNA689926](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA689926)
  - Zhang W, Wang H, Brandt DYC, Hu B, Sheng J, Wang M, Luo H, Li Y, Guo S, Sheng B, Zeng Q, Peng K, Zhao D, Jian S, Wu D, Wang J, Zhao G, Ren J, Shi W, van Esch JHM, Klingunga S, Nielsen R, Hong Y (2022). The genetic architecture of phenotypic diversity in the Betta fish (Betta splendens). Science Advances 8(38):eabm4955 [doi:10.1126/sciadv.abm4955](https://doi.org/10.1126/sciadv.abm4955) · [evidence](sample_qc/papers.md#prjna689926)
- **37 samples** · [PRJDB7253](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7253)
  - Wang L, Sun F, Wan ZY, Ye B, Wen Y, Liu H, Yang Z, Pang H, Meng Z, Fan B, Alfiko Y, Shen Y, Bai B, Lee MSQ, Piferrer F, Schartl M, Meyer A, Yue GH (2021). Genomic basis of striking fin shapes and colors in the fighting fish. Molecular Biology and Evolution 38(8):3383-3396 [doi:10.1093/molbev/msab110](https://doi.org/10.1093/molbev/msab110) · 30 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjdb7253-1)
  - Wang L, Sun F, Lee M, Yue GH (2022). Whole-genome resequencing infers genomic basis of giant phenotype in Siamese fighting fish (Betta splendens). Zoological Research 43(1):78-80 [doi:10.24272/j.issn.2095-8137.2021.266](https://doi.org/10.24272/j.issn.2095-8137.2021.266) · 7 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjdb7253-2)
- **30 samples** · [PRJNA778896](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA778896)
  - Kwon YM, Vranken N, Hoge C, Lichak MR, Norovich AL, Francis KX, Camacho-Garcia J, Bista I, Wood J, McCarthy S, Chow W, Tan HH, Howe K, Bandara S, von Lintig J, Rüber L, Durbin R, Svardal H, Bendesky A (2022). Genomic consequences of domestication of the Siamese fighting fish. Science Advances 8(10):eabm4950 [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950) · [evidence](sample_qc/papers.md#prjna778896)
- **16 samples** · [PRJEB25124](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB25124)
  - Kwon YM, Vranken N, Hoge C, Lichak MR, Norovich AL, Francis KX, Camacho-Garcia J, Bista I, Wood J, McCarthy S, Chow W, Tan HH, Howe K, Bandara S, von Lintig J, Rüber L, Durbin R, Svardal H, Bendesky A (2022). Genomic consequences of domestication of the Siamese fighting fish. Science Advances 8(10):eabm4950 [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950) · [evidence](sample_qc/papers.md#prjeb25124)
- **10 samples** · [PRJNA809835](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA809835)
  - Zhang W, Wang H, Brandt DYC, Hu B, Sheng J, Wang M, Luo H, Li Y, Guo S, Sheng B, Zeng Q, Peng K, Zhao D, Jian S, Wu D, Wang J, Zhao G, Ren J, Shi W, van Esch JHM, Klingunga S, Nielsen R, Hong Y (2022). The genetic architecture of phenotypic diversity in the Betta fish (Betta splendens). Science Advances 8(38):eabm4955 [doi:10.1126/sciadv.abm4955](https://doi.org/10.1126/sciadv.abm4955) · [evidence](sample_qc/papers.md#prjna809835)
- **7 samples** · [PRJEB19273](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB19273)
  - Kwon YM, Vranken N, Hoge C, Lichak MR, Norovich AL, Francis KX, Camacho-Garcia J, Bista I, Wood J, McCarthy S, Chow W, Tan HH, Howe K, Bandara S, von Lintig J, Rüber L, Durbin R, Svardal H, Bendesky A (2022). Genomic consequences of domestication of the Siamese fighting fish. Science Advances 8(10):eabm4950 [doi:10.1126/sciadv.abm4950](https://doi.org/10.1126/sciadv.abm4950) · [evidence](sample_qc/papers.md#prjeb19273)
- **4 samples** · [PRJNA416843](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA416843)
  - Fan G, Chan J, Ma K, Yang B, Zhang H, Yang X, Shi C, Law HC, Ren Z, Xu Q, Liu Q, Wang J, Chen W, Shao L, Gonçalves D, Ramos A, Cardoso SD, Guo M, Cai J, Xu X, Wang J, Yang H, Liu X, Wang Y (2018). Chromosome-level reference genome of the Siamese fighting fish Betta splendens, a model species for the study of aggression. GigaScience 7(11):giy087 [doi:10.1093/gigascience/giy087](https://doi.org/10.1093/gigascience/giy087) · [evidence](sample_qc/papers.md#prjna416843)
- **2 samples** · [PRJNA629633](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA629633)
  - Zhang W, Wang H, Brandt DYC, Hu B, Sheng J, Wang M, Luo H, Li Y, Guo S, Sheng B, Zeng Q, Peng K, Zhao D, Jian S, Wu D, Wang J, Zhao G, Ren J, Shi W, van Esch JHM, Klingunga S, Nielsen R, Hong Y (2022). The genetic architecture of phenotypic diversity in the Betta fish (Betta splendens). Science Advances 8(38):eabm4955 [doi:10.1126/sciadv.abm4955](https://doi.org/10.1126/sciadv.abm4955) · [evidence](sample_qc/papers.md#prjna629633)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 158456](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=158456) |
| Reference | fBetSpl5.4 · `GCA_900634795.4` · paired RefSeq `GCF_900634795.4` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 151 sheet rows · 150 samples · 35 contigs |
| Depth | Median and range across all 150 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
