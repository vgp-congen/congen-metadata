<!-- congen:begin body -->
# *Cuculus canorus* · Common cuckoo

**Reference assembly**  [GCA_017976375.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_017976375.1/) · **bCucCan1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**323 samples** · **13.4×** median depth (5.2–90.2×) · **121,907,737** sites · **248** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **2 open decisions.** They must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC18](sample_qc/decisions.md#dec18) · Should first-degree relatives (likely offspring) of the genome individual be kept out of the default cohort like its parents? *interim: no; POLICY 38 names only the genome individual and its parents, so they stay eligible and ordinary sibling pruning keeps one (SAMN16824919).* (2 samples)
> - [DEC22](sample_qc/decisions.md#dec22) · May a same-genome pair whose records disagree on nest coordinates (13 km) keep one representative with provenance reduced to the shared detail, or are the records irreconcilable (drop both)? *interim: keep SAMN18520290 with country-only provenance (DEC17).* (2 samples)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **239 of 248** default samples. Larger symbols indicate more samples at a site. **9** have only a place name. The PCA uses **248 fitted samples** and 44,351 SNPs. The detailed report includes 55 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

PC1 splits western from eastern birds, with Ural-Yenisei and Xinjiang birds in between; PC2 sets apart the Guizhou bakeri and the Xinjiang birds, which PC3 separates. Hollow points are close relatives set aside from the fit.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Eastern Asia | China, Mongolia, Russia | 105 | 71 | 67 |
| Southwest China (bakeri) | China | 21 | 11 | 11 |
| Unassigned | China, Russia, Ukraine | 4 | 2 | 2 |
| Western Eurasia | Belarus, Bulgaria, China, Czechia, Denmark … | 193 | 164 | 159 |
| **Total** | | **323** | **248** | **239** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (9)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [001_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427322/) | China | Two accounts of the sampling point disagree by about 99 km (record 46.8 N 123.85 E; authors' metadata 47.5166, 124.6166); coordinates left blank. |
| [002_CC_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427323/) | China | Two accounts of the sampling point disagree by about 99 km (record 46.8 N 123.85 E; authors' metadata 47.5166, 124.6166); coordinates left blank. |
| [005_CB_ORW_CHN_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14427326/) | China | Two accounts of the sampling point disagree by about 16 km (record 31.42 N 121.83 E; authors' metadata 31.509501, 121.962126); coordinates left blank. |
| [060_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589821/) | Bulgaria | — |
| [068_CC_GRW_BGR_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589829/) | Bulgaria | — |
| [076_CC_MSH_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589837/) | Bulgaria | — |
| [077_CC_MSH_BGR_M](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589838/) | Bulgaria | — |
| [099_CC_ERW_POL_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN14589860/) | Poland | — |
| [209_CC_ORW_CHN_F](https://www.ncbi.nlm.nih.gov/biosample/SAMN18520290/) | China | Same genome as SAMN18520291, whose record gives a nest point 13 km away (47.6667 N, 124.65 E); a third sample with this genome (SAMN18521675, mixed) gives 47.4167 N, 124.4 E. Coordinates left blank; all three are Heilongjiang nestlings of 2019. |

</details>

## Sample quality and selection

**306 of 323** pass sample QC. **248** enter the default cohort. 230 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (75)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [106_CB_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [107_CB_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [109_CB_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [168_CC_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [170_CC_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [171_CC_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [172_CC_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [174_CC_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [176_CC_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [177_CC_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [178_CC_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [188_CC_ORW_CHN_F](sample_qc/decisions.md#dec15) | Eastern Asia | relatedness |
| [190_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [191_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [192_CC_ORW_CHN_F](sample_qc/decisions.md#dec15) | Eastern Asia | QC failure |
| [198_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [200_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [201_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [203_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [204_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [206_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [210_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | QC failure |
| [234_CC_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [237_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | QC failure |
| [238_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [239_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | QC failure |
| [241_CC_ORW_CHN_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [242_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [243_CC_ORW_CHN_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [265_CC_DRD_RUS_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [269_CC_TBW_RUS_F](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [272_CC_TBW_RUS_F](sample_qc/README.md#choosing-samples) | Eastern Asia | DNA quality |
| [292_CC_UNK_RUS_M](sample_qc/README.md#choosing-samples) | Eastern Asia | DNA quality |
| [394_CC_UNK_RUS_M](sample_qc/README.md#choosing-samples) | Eastern Asia | relatedness |
| [004_CB_ATP_CHN_F](sample_qc/README.md#choosing-samples) | Southwest China (bakeri) | relatedness |
| [179_CB_GBC_CHN_M](sample_qc/README.md#choosing-samples) | Southwest China (bakeri) | relatedness |
| [181_CB_GBC_CHN_M](sample_qc/README.md#choosing-samples) | Southwest China (bakeri) | relatedness |
| [211_CB_GBC_CHN_F](sample_qc/README.md#choosing-samples) | Southwest China (bakeri) | relatedness |
| [212_CB_GBC_CHN_F](sample_qc/README.md#choosing-samples) | Southwest China (bakeri) | relatedness |
| [214_CB_GBC_CHN_F](sample_qc/README.md#choosing-samples) | Southwest China (bakeri) | relatedness |
| [216_CB_GBC_CHN_F](sample_qc/README.md#choosing-samples) | Southwest China (bakeri) | relatedness |
| [228_CB_GBC_CHN_F](sample_qc/README.md#choosing-samples) | Southwest China (bakeri) | relatedness |
| [245_CB_OMR_CHN_F](sample_qc/README.md#choosing-samples) | Southwest China (bakeri) | relatedness |
| [246_CB_ASC_CHN_F](sample_qc/decisions.md#dec16) | Southwest China (bakeri) | QC failure |
| [023_CC_RED_FIN_F](sample_qc/README.md#choosing-samples) | Western Eurasia | QC failure |
| [027_CC_BRA_FIN_F](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [028_CC_BRA_FIN_F](sample_qc/README.md#choosing-samples) | Western Eurasia | QC failure |
| [040_CC_ERW_DNK_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [064_CC_GRW_BGR_M](sample_qc/decisions.md#dec14) | Western Eurasia | QC failure |
| [073_CC_MSH_BGR_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [075_CC_MSH_BGR_F](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [079_CC_MSH_BGR_F](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [088_CC_RED_FIN_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [090_CC_RED_FIN_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [091_CC_RED_FIN_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [092_CC_RED_FIN_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [093_CC_RED_FIN_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [101_CC_ERW_SPA_F](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [103_CC_ERW_SPA_F](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [115_CC_BTO_ENG_M](sample_qc/README.md#choosing-samples) | Western Eurasia | DNA quality |
| [117_CC_BTO_ENG_M](sample_qc/README.md#choosing-samples) | Western Eurasia | QC failure |
| [122_CC_BTO_ENG_M](sample_qc/README.md#choosing-samples) | Western Eurasia | QC failure |
| [128_CC_BTO_ENG_M](sample_qc/README.md#choosing-samples) | Western Eurasia | QC failure |
| [129_CC_BTO_ENG_M](sample_qc/README.md#choosing-samples) | Western Eurasia | QC failure |
| [137_CC_BTO_ENG_M](sample_qc/README.md#choosing-samples) | Western Eurasia | QC failure |
| [139_CC_BTO_BLR_M](sample_qc/README.md#choosing-samples) | Western Eurasia | QC failure |
| [146_CC_GRW_BGR_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [147_CC_GRW_BGR_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [148_CC_MSH_BGR_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [149_CC_GRW_BGR_M](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [152_CC_GRW_CZE_F](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [155_CC_GRW_CZE_F](sample_qc/README.md#choosing-samples) | Western Eurasia | relatedness |
| [BGI_N303](sample_qc/README.md#choosing-samples) | Western Eurasia | QC failure |
| [251_CC_BRA_RUS_F](sample_qc/decisions.md#dec5) | Unassigned | QC failure |
| [302_CC_UNK_RUS_F](sample_qc/decisions.md#dec4) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 323 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **248 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/vcfs/filtered.vcf.gz.tbi) | 249.5 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/vcfs/raw.vcf.gz.tbi) | 159.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/callable_sites/callable_sites.bed) | 1.3 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/qc/plink_input.vcf.gz.csi) | 158.9 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **249.5 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 248

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o cuculus-canorus.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index cuculus-canorus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **2,754.6 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1
sample=SAMN14427322
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_017976375.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **263 samples** · [PRJNA614488](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA614488)
  - Merondun J, Fossøy F, Meshcheryagina S, Atkinson P, Bachurin G, Bulyuk V, Fenchuk V, Golovatin M, Hewson C, Honza M, Markovets M, Moskát C, Owens GL, Procházka P, Red'kin Y, Rutila J, Šulc M, Thorup K, Stokke BG, Liang W, Wolf JBW (2025). Genomic architecture of egg mimicry and its consequences for speciation in parasitic cuckoos. Science 390(6772):527-532 [doi:10.1126/science.adt9355](https://doi.org/10.1126/science.adt9355) · 260 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna614488-1)
  - Merondun J (2024). Interplay of genetic and epigenetic variation in evolutionary processes. Dissertation, LMU München, Fakultät für Biologie (Chapter on cuckoo host specialization, an author version of the P1 study) [doi:10.5282/edoc.33681](https://doi.org/10.5282/edoc.33681) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna614488-2)
  - Merondun J, Fossøy F, Meshcheryagina S, Atkinson P, Bachurin G, Bulyuk V, Fenchuk V, Golovatin M, Hewson C, Honza M, Markovets M, Moskát C, Owens GL, Procházka P, Red'kin Y, Rutila J, Šulc M, Thorup K, Stokke BG, Liang W, Wolf JBW (2025). Genomic architecture of egg mimicry and its consequences for speciation in parasitic cuckoos. Science 390(6772):527-532 [doi:10.1126/science.adt9355](https://doi.org/10.1126/science.adt9355) · 2 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna614488-3)
- **52 samples** · [PRJNA973617](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA973617)
  - Merondun J, Marques CI, Andrade P, Meshcheryagina S, Galván I, Afonso S, Alves JM, Araújo PM, Bachurin G, Balacco J, Bán M, Fedrigo O, Formenti G, Fossøy F, Fülöp A, Golovatin M, Granja S, Hewson C, Honza M, Howe K, Larson G, Marton A, Moskát C, Mountcastle J, Procházka P, Red'kin Y, Sims Y, Šulc M, Tracey A, Wood JMD, Jarvis ED, Hauber ME, Carneiro M, Wolf JBW (2024). Evolution and genetic architecture of sex-limited polymorphism in cuckoos. Science Advances 10(17):eadl5255 [doi:10.1126/sciadv.adl5255](https://doi.org/10.1126/sciadv.adl5255) · 49 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna973617-1)
  - Merondun J, Fossøy F, Meshcheryagina S, Atkinson P, Bachurin G, Bulyuk V, Fenchuk V, Golovatin M, Hewson C, Honza M, Markovets M, Moskát C, Owens GL, Procházka P, Red'kin Y, Rutila J, Šulc M, Thorup K, Stokke BG, Liang W, Wolf JBW (2025). Genomic architecture of egg mimicry and its consequences for speciation in parasitic cuckoos. Science 390(6772):527-532 [doi:10.1126/science.adt9355](https://doi.org/10.1126/science.adt9355) · 3 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna973617-2)
- **7 samples** · [PRJNA1170948](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1170948)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1170948)
- **1 sample** · [PRJNA212870](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA212870)
  - Zhang G, Li B, Li C, Gilbert MTP, Jarvis ED, Wang J, Avian Genome Consortium (2014). Comparative genomic data of the Avian Phylogenomics Project. GigaScience 3:26 [doi:10.1186/2047-217X-3-26](https://doi.org/10.1186/2047-217X-3-26) · [evidence](sample_qc/papers.md#prjna212870)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 55661](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=55661) |
| Reference | bCucCan1.pri · `GCA_017976375.1` · paired RefSeq `GCF_017976375.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 530 sheet rows · 323 samples · 151 contigs |
| Depth | Median and range across all 323 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
