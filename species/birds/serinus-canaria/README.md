<!-- congen:begin body -->
# *Serinus canaria* · Common canary

**Reference assembly**  [GCA_055764355.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_055764355.1/) · **bSerCaa1.mat** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**15 samples** · **6** pass individual QC · **11.3×** median depth among samples passing QC (9.9–62.7×)

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!IMPORTANT]
> **No default wild cohort.** No passing sample is classified as wild or possibly wild.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

## Sampling and genetic structure

[![Genetic structure by assigned population. Open symbols indicate projections.](genetic-structure.png)](genetic-structure.png)

6 fitted, 0 projected, 9 not in the PCA. 38,496 SNPs on the autosomal panel. Percentages show variance in the fit. [PCA scores (TSV)](sample_qc/pca/pca.tsv) · [Sample roles (TSV)](sample_qc/pca/pca_cohort.tsv)

Report PCA of the six individually sequenced (all bred line) birds: PC1 separates the Belgian Waterslager breed from the two bird-farm trio parents; no wild individual is available to fit.

<details>
<summary>Samples without coordinates (15)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [BRI](https://www.ncbi.nlm.nih.gov/biosample/SAMN04225734/) | Unknown | Domestic breed pool from aviaries not named in the sources read; wild founding origin not documented |
| [GIB](https://www.ncbi.nlm.nih.gov/biosample/SAMN04225736/) | Unknown | Domestic breed pool from aviaries not named in the sources read; wild founding origin not documented |
| [RED](https://www.ncbi.nlm.nih.gov/biosample/SAMN04225732/) | Unknown | Domestic red factor canaries from aviaries not named in the sources read; wild founding origin not documented |
| [SerCan_Pearl](https://www.ncbi.nlm.nih.gov/biosample/SAMN40544623/) | Unknown | Blood of 10 Pearl canaries collected in Coimbra, Portugal, in November 2022 (record); the aviaries are not named; domestic breed, wild founding origin not documented |
| [Urucum_pool_wgs](https://www.ncbi.nlm.nih.gov/biosample/SAMN12532845/) | Unknown | Domestic urucum canaries supplied with the help of breeders in Brazil and Spain (P4 acknowledgements); wild founding origin not documented |
| [W23-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911125/) | Unknown | Belgian Waterslager birds sampled by the University of Maryland College Park (blood, 2018-06-06); the breeder or colony is not documented; domestic breed, wild founding origin not documented |
| [W41-10](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911128/) | Unknown | Belgian Waterslager birds sampled by the University of Maryland College Park (blood, 2018-06-06); the breeder or colony is not documented; domestic breed, wild founding origin not documented |
| [W53-7](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911127/) | Unknown | Belgian Waterslager birds sampled by the University of Maryland College Park (blood, 2018-06-06); the breeder or colony is not documented; domestic breed, wild founding origin not documented |
| [W85-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN13911126/) | Unknown | Belgian Waterslager birds sampled by the University of Maryland College Park (blood, 2018-06-06); the breeder or colony is not documented; domestic breed, wild founding origin not documented |
| [WGS_MosaicRed](https://www.ncbi.nlm.nih.gov/biosample/SAMN13380175/) | Unknown | Domestic mosaic canaries from aviaries not named in the records read; wild founding origin not documented |
| [WGS_MosaicYellow](https://www.ncbi.nlm.nih.gov/biosample/SAMN13380176/) | Unknown | Domestic mosaic canaries from aviaries not named in the records read; wild founding origin not documented |
| [WILD](https://www.ncbi.nlm.nih.gov/biosample/SAMN04225733/) | Spain: Canary Islands, La Palma | Island inferred from the La Palma collecting licence named in P1. Table S1, which may give the sampling sites, was not obtained |
| [WR](https://www.ncbi.nlm.nih.gov/biosample/SAMN04225737/) | Unknown | Domestic breed pool from aviaries not named in the sources read; wild founding origin not documented |
| [bSerCaa1](https://www.ncbi.nlm.nih.gov/biosample/SAMN55378694/) | Unknown | Supplied by Stewarts Bird Farms, Harleysville, Pennsylvania, USA, and held at the Rockefeller University Field Research Center, Millbrook, New York; the record coordinates fall near Millbrook, not at the farm. Domestic canary, wild founding origin not documented |
| [bSerCaa2](https://www.ncbi.nlm.nih.gov/biosample/SAMN55378695/) | Unknown | Supplied by Stewarts Bird Farms, Harleysville, Pennsylvania, USA, and held at the Rockefeller University Field Research Center, Millbrook, New York; the record coordinates fall near Millbrook, not at the farm. Domestic canary, wild founding origin not documented |

</details>

No sample has coordinates for a map. 1 sample has a recorded place name. The sample table includes location notes for 15 samples.

| Population | Sequenced | Pass QC |
|---|---:|---:|
| Belgian Waterslager (domestic breed) | 4 | 4 |
| Unassigned | 11 | 2 |
| **Total** | **15** | **6** |

[How populations were assigned](sample_qc/README.md#populations)

## Sample quality and selection

| Sample type | Sequenced | Pass QC |
|---|---:|---:|
| bred line | 14 | 6 |
| wild | 1 | 0 |

DNA quality among samples passing QC · **6** pass

**9 samples failed QC.** [Sample-level reasons](sample_qc/README.md#choosing-samples)

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

[Detailed QC report](sample_qc/README.md) · [Review decisions](sample_qc/decisions.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 15 samples**. Select `qc = pass` in the [sample table (TSV)](sample_metadata.tsv) to obtain the 6 passing samples. This selection can include relatives and individuals with ancestry flags. The file inventory lists no filtered whole-genome VCF.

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
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_055764355.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_055764355.1/vcfs/raw.vcf.gz.tbi) | 2.2 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_055764355.1/callable_sites/callable_sites.bed) | 5.7 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_055764355.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_055764355.1/qc/plink_input.vcf.gz.csi) | 14.9 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>List the samples passing QC</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $5 == "pass" {print $1}' sample_metadata.tsv > pass.txt
wc -l pass.txt   # expected 6
```

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 7 BioProjects</strong></summary>

- **5 samples** · [PRJNA300534](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA300534)
  - Lopes RJ, Johnson JD, Toomey MB, Ferreira MS, Araujo PM, Melo-Ferreira J, Andersson L, Hill GE, Corbo JC, Carneiro M. 2016. Genetic basis for red coloration in birds. Current Biology 26(11):1427-1434 [doi:10.1016/j.cub.2016.03.076](https://doi.org/10.1016/j.cub.2016.03.076) · [evidence](sample_qc/papers.md#prjna300534)
- **4 samples** · [PRJNA602931](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA602931)
  - Madison FN, Conte MA, Brown JA, Carleton KL, Dooling RJ. 2025. Whole genome sequencing identifies genetic candidates for high-frequency hearing loss in canaries (Serinus canaria). Journal of the Acoustical Society of America 157(4):2330-2335 [doi:10.1121/10.0036218](https://doi.org/10.1121/10.0036218) · [evidence](sample_qc/papers.md#prjna602931)
- **2 samples** · [PRJNA591356](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA591356)
  - Gazda MA, Araujo PM, Lopes RJ, Toomey MB, Andrade P, Afonso S, Marques C, Nunes L, Pereira P, Trigo S, Hill GE, Corbo JC, Carneiro M. 2020. A genetic mechanism for sexual dichromatism in birds. Science 368(6496):1270-1274 [doi:10.1126/science.aba0803](https://doi.org/10.1126/science.aba0803) · [evidence](sample_qc/papers.md#prjna591356)
- **1 sample** · [PRJNA1089087](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1089087)
  - Guimaraes-Moreira M, Marques CI, Afonso S, Lacerda B, Carneiro M, Araujo PM. 2024. A missense mutation in the tyrosinase gene explains acromelanism in domesticated canaries. Animal Genetics 55(6):838-842 [doi:10.1111/age.13481](https://doi.org/10.1111/age.13481) · [evidence](sample_qc/papers.md#prjna1089087)
- **1 sample** · [PRJNA1435549](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1435549)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1435549)
- **1 sample** · [PRJNA1435550](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1435550)
  - *no publication found* · [evidence](sample_qc/papers.md#prjna1435550)
- **1 sample** · [PRJNA559291](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA559291)
  - Gazda MA, Toomey MB, Araujo PM, Lopes RJ, Afonso S, Myers CA, Serres K, Kiser PD, Hill GE, Corbo JC, Carneiro M. 2020. Genetic basis of de novo appearance of carotenoid ornamentation in bare parts of canaries. Molecular Biology and Evolution 37(5):1317-1328 [doi:10.1093/molbev/msaa006](https://doi.org/10.1093/molbev/msaa006) · [evidence](sample_qc/papers.md#prjna559291)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 9135](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=9135) |
| Reference | bSerCaa1.mat · `GCA_055764355.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 15 sheet rows · 15 samples · 300 contigs |
| Depth | Median and range of mean mapped read depth across 6 samples passing individual QC |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
