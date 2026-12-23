<!-- congen:begin body -->
# *Pungitius pungitius* · Ninespine stickleback

**Reference assembly**  [GCA_949316345.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_949316345.1/) · **fPunPun2.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**150 samples** · **10.9×** median depth (7.9–54.6×) · **33,773,354** sites · **141** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC14](sample_qc/decisions.md#dec14) · Should the deeply divergent non-European lineages, especially the Canadian lakes, carry flag: genetically divergent and leave the default cohort? *interim: No flag. The sources identify all of them as P. pungitius lineages (P1 ancestral populations, P5 North America, Alaska and Far East lineages); their distance from the European fish is documented phylogeographic structure. Populations.tsv keeps each lineage separate. The independent reviewer leaned to the divergent flag for CAN-FLO (IBS0 0.24-0.32 to every other population) and called CAN-TEM borderline.* (17 samples)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **140 of 141** default samples. Larger symbols indicate more samples at a site. **1** has only a place name. The PCA uses **142 fitted samples** and 22,036 SNPs. The detailed report includes 6 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 runs from the western European lineage through the Baltic admixture zone to the eastern lineage; PC2 sets the non-European lineages apart, so the default cohort spans deeply divergent groups and should be split by population.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Alaska, Hawks Lane | USA | 6 | 6 | 6 |
| Baltic and Skagerrak admixture zone (WL x EL) | Denmark, Estonia, Finland, Finland (Baltic Sea), Germany (Baltic Sea) … | 46 | 42 | 42 |
| Central Canada, Floatingstone Lake | Canada | 2 | 2 | 2 |
| Eastern Canada, Lac Témiscouata | Canada | 1 | 1 | 1 |
| Eastern European lineage (EL) | Finland, Russia, Russia (White Sea), Sweden | 61 | 58 | 58 |
| Japan, Hokkaido | Japan | 5 | 5 | 4 |
| Lena River, Siberia | Russia | 3 | 3 | 3 |
| Unassigned | Norway | 1 | 0 | 0 |
| Western European lineage (WL) | Belgium, Denmark (North Sea), France, Norway, United Kingdom | 25 | 24 | 24 |
| **Total** | | **150** | **141** | **140** |

[How populations were assigned](sample_qc/README.md#populations)

**Samples without coordinates**

| Sample | Recorded origin | Location notes |
|---|---|---|
| [GD11DE03pun](https://www.ncbi.nlm.nih.gov/biosample/SAMD00197000/) | Japan: Hokkaido, Akkeshi, Shiomi River | P8 gives 42°34'04"N, 141°57'23"E for this fish (PP-JPN-SHR-02), which does not fit Akkeshi in eastern Hokkaido as stated by the record and BioProject; coordinates left blank. |

## Sample quality and selection

**149 of 150** pass sample QC. **141** enter the default cohort. 138 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Pungitius pungitius TVA16](sample_qc/README.md#choosing-samples) | Baltic and Skagerrak admixture zone (WL x EL) | sample type |
| [Pungitius pungitius TVA17](sample_qc/README.md#choosing-samples) | Baltic and Skagerrak admixture zone (WL x EL) | sample type |
| [Pungitius pungitius TVA18](sample_qc/README.md#choosing-samples) | Baltic and Skagerrak admixture zone (WL x EL) | sample type |
| [Pungitius pungitius TVA25](sample_qc/README.md#choosing-samples) | Baltic and Skagerrak admixture zone (WL x EL) | sample type |
| [sam_FIN-UKO-24](sample_qc/decisions.md#dec10) | Eastern European lineage (EL) | DNA quality |
| [sam_SWE-ABB-446](sample_qc/decisions.md#dec6) | Eastern European lineage (EL) | relatedness |
| [sam_SWE-BYN-10](sample_qc/decisions.md#dec5) | Eastern European lineage (EL) | relatedness |
| [sam_DEN-NOR-31](sample_qc/decisions.md#dec4) | Western European lineage (WL) | relatedness |
| [NOR-UGE-20](sample_qc/decisions.md#dec2) | Unassigned | QC failure |

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 150 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **141 default samples**. The `sample_id` column matches the VCF. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/vcfs/raw.vcf.gz.tbi) | 23.6 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/callable_sites/callable_sites.bed) | 1.2 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/qc/plink_input.vcf.gz.csi) | 74.8 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 141
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **461.9 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1
sample=SAMD00197000
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_949316345.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 6 BioProjects</strong></summary>

- **130 samples** · [PRJEB39599](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB39599)
  - Kivikoski M, Rastas P, Löytynoja A, Merilä J (2021) Automated improvement of stickleback reference genome assemblies with Lep-Anchor software. Molecular Ecology Resources 21:2166-2176 [doi:10.1111/1755-0998.13404](https://doi.org/10.1111/1755-0998.13404) · 5 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb39599-1)
  - Feng X, Merilä J, Löytynoja A (2022) Complex population history affects admixture analyses in nine-spined sticklebacks. Molecular Ecology 31:5386-5401 [doi:10.1111/mec.16651](https://doi.org/10.1111/mec.16651) · 125 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjeb39599-2)
- **11 samples** · [PRJNA672863](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA672863)
  - Fang B, Kemppainen P, Momigliano P, Merilä J (2021) Population structure limits parallel evolution in sticklebacks. Molecular Biology and Evolution 38:4205-4221 [doi:10.1093/molbev/msab144](https://doi.org/10.1093/molbev/msab144) · [evidence](sample_qc/papers.md#prjna672863)
- **4 samples** · [PRJEB60682](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB60682)
  - Zhang C, Reid K, Sands AF, Fraimout A, Schierup MH, Merilä J (2023) De novo mutation rates in sticklebacks. Molecular Biology and Evolution 40:msad192 [doi:10.1093/molbev/msad192](https://doi.org/10.1093/molbev/msad192) · [evidence](sample_qc/papers.md#prjeb60682)
- **3 samples** · [PRJEB39736](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB39736)
  - Kivikoski M, Rastas P, Löytynoja A, Merilä J (2021) Automated improvement of stickleback reference genome assemblies with Lep-Anchor software. Molecular Ecology Resources 21:2166-2176 [doi:10.1111/1755-0998.13404](https://doi.org/10.1111/1755-0998.13404) · [evidence](sample_qc/papers.md#prjeb39736)
- **1 sample** · [PRJDB9073](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB9073)
  - Yamasaki YY, Kakioka R, Takahashi H, Toyoda A, Nagano AJ, Machida Y, Møller PR, Kitano J (2020) Genome-wide patterns of divergence and introgression after secondary contact between Pungitius sticklebacks. Philosophical Transactions of the Royal Society B 375:20190548 [doi:10.1098/rstb.2019.0548](https://doi.org/10.1098/rstb.2019.0548) · [evidence](sample_qc/papers.md#prjdb9073)
- **1 sample** · [PRJNA913262](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA913262)
  - Wang Y, Wang Y, Cheng X, Ding Y, Wang C, Merilä J, Guo B (2023) Prevalent introgression underlies convergent evolution in the diversification of Pungitius sticklebacks. Molecular Biology and Evolution 40:msad026 [doi:10.1093/molbev/msad026](https://doi.org/10.1093/molbev/msad026) · [evidence](sample_qc/papers.md#prjna913262)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 134920](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=134920) |
| Reference | fPunPun2.1 · `GCA_949316345.1` · paired RefSeq `GCF_949316345.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 150 sheet rows · 150 samples · 175 contigs |
| Depth | Median and range across all 150 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
