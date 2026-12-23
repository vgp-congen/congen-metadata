<!-- congen:begin body -->
# *Astyanax mexicanus* · Mexican tetra

**Reference assembly**  [GCA_023375975.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_023375975.1/) · **AstMex3_surface** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**149 samples** · **19.8×** median depth (6.4–45.6×) · **111,377,525** sites · **107** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![PCA](overview.png)](overview.png)

No default samples have coordinates. **107** have only a place name. The PCA uses **114 fitted samples** and 28,245 SNPs. The detailed report includes 8 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Chica-Toro caves | Mexico | 19 | 17 | 0 |
| El Abra caves | Mexico | 36 | 27 | 0 |
| Guatemala-region caves | Mexico | 22 | 16 | 0 |
| Japonés-Yerbaniz caves | Mexico | 10 | 9 | 0 |
| Lineage 1 surface | Mexico, unknown | 13 | 11 | 0 |
| Los Peroles surface | Mexico | 7 | 7 | 0 |
| Pachón cave | Mexico | 14 | 9 | 0 |
| Rascón-Gallinas surface | Mexico | 7 | 4 | 0 |
| Subterráneo cave | Mexico | 5 | 5 | 0 |
| Unassigned | Mexico, USA, unknown | 13 | 0 | 0 |
| Vasquez cave | Mexico | 3 | 2 | 0 |
| **Total** | | **149** | **107** | **0** |

**Place names without coordinates** · Mexico: Arroyo cave (7) · Mexico: Los Peroles (7) · Mexico: Mante (6) · Mexico: Micos region, Subterráneo cave (5) · Mexico: Río Choy (2) · Mexico: Río Gallinas (2) · Mexico: San Luis Potosí, Rascón (2) · Mexico: Sierra de El Abra, Chica cave (14) · Mexico: Sierra de El Abra, Japonés cave (2) · Mexico: Sierra de El Abra, Jos cave (5) · Mexico: Sierra de El Abra, Los Sabinos cave (1) · Mexico: Sierra de El Abra, Montecillos cave (6) · Mexico: Sierra de El Abra, Palma Seca cave (4) · Mexico: Sierra de El Abra, Tigre cave (2) · Mexico: Sierra de El Abra, Tinaja cave (5) · Mexico: Sierra de El Abra, Toro cave (3) · Mexico: Sierra de El Abra, Yerbaniz cave (7) · Mexico: Sierra de Guatemala, Escondido cave (7) · Mexico: Sierra de Guatemala, Jineo cave (4) · Mexico: Tamaulipas, Pachón cave (9) · Mexico: Tamaulipas, Sierra de Guatemala, Molino cave (5) · Mexico: Vasquez cave (2). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

Genetic structure of passing fish: cave and surface groups separate clearly; hollow points are projected fish (haploid-like until reviewed, relatives set aside). [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**123 of 149** pass sample QC. **107** enter the default cohort. 105 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (42)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Chica 1](sample_qc/decisions.md#dec9) | Chica-Toro caves | QC failure |
| [Chica 4](sample_qc/decisions.md#dec10) | Chica-Toro caves | QC failure |
| [T5879_Tigre](sample_qc/README.md#choosing-samples) | El Abra caves | QC failure |
| [T5882_Tigre](sample_qc/README.md#choosing-samples) | El Abra caves | QC failure |
| [T5885_Tigre_S28](sample_qc/README.md#choosing-samples) | El Abra caves | QC failure |
| [T5890_Tigre_S14](sample_qc/README.md#choosing-samples) | El Abra caves | QC failure |
| [Tigre2](sample_qc/README.md#choosing-samples) | El Abra caves | QC failure |
| [Tigre_T5891_S1](sample_qc/README.md#choosing-samples) | El Abra caves | QC failure |
| [Tigre_T5893_S2](sample_qc/decisions.md#dec14) | El Abra caves | QC failure |
| [Tinaja2B](sample_qc/README.md#choosing-samples) | El Abra caves | QC failure |
| [Tinaja3](sample_qc/README.md#choosing-samples) | El Abra caves | QC failure |
| [Escondido2](sample_qc/decisions.md#dec12) | Guatemala-region caves | QC failure |
| [Jineo_2](sample_qc/decisions.md#dec20) | Guatemala-region caves | relatedness |
| [Molino1B](sample_qc/README.md#choosing-samples) | Guatemala-region caves | QC failure |
| [Molino2B](sample_qc/README.md#choosing-samples) | Guatemala-region caves | QC failure |
| [Molino4B](sample_qc/README.md#choosing-samples) | Guatemala-region caves | QC failure |
| [Molino_F0_male_S8](sample_qc/README.md#choosing-samples) | Guatemala-region caves | sample type |
| [Japones3B](sample_qc/README.md#choosing-samples) | Japonés-Yerbaniz caves | QC failure |
| [900027](sample_qc/README.md#choosing-samples) | Lineage 1 surface | sample type |
| [Surface_F0_female_S10](sample_qc/README.md#choosing-samples) | Lineage 1 surface | sample type |
| [146567](sample_qc/decisions.md#dec11) | Pachón cave | QC failure |
| [146603](sample_qc/decisions.md#dec11) | Pachón cave | sample type |
| [Pachon2B](sample_qc/README.md#choosing-samples) | Pachón cave | QC failure |
| [Pachon_1Gross](sample_qc/README.md#choosing-samples) | Pachón cave | relatedness |
| [Pachon_F0_male_S7](sample_qc/README.md#choosing-samples) | Pachón cave | sample type |
| [Rascon2](sample_qc/README.md#choosing-samples) | Rascón-Gallinas surface | QC failure |
| [Rascon3B](sample_qc/README.md#choosing-samples) | Rascón-Gallinas surface | QC failure |
| [Rascon_15](sample_qc/decisions.md#dec6) | Rascón-Gallinas surface | DNA quality |
| [Vanquez3](sample_qc/README.md#choosing-samples) | Vasquez cave | QC failure |
| [0B_mex_LGI_01](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [1B_mex_LGI_01](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [2B_mex_LGI_01](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Japlin1](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Pachon_cave_FPool](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Pachon_cave_MPool](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [SurfacexMolino_F1_female_S4](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [SurfacexMolino_F1_male_S1](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [SurfacexPachon_F1_male_S3](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [SurfacexTinaja_F1_female_S5](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [SurfacexTinaja_F1_male_S2](sample_qc/README.md#choosing-samples) | Unassigned | sample type |
| [Texas_Surface](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Tinaja_E](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 149 samples**. The [cohort table](unrelated.tsv) identifies the 107 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/vcfs/raw.vcf.gz.tbi) | 82.6 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/callable_sites/callable_sites.bed) | 8.4 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/qc/plink_input.vcf.gz.csi) | 77.0 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 107
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **2,380.7 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1
sample=SAMN03024476
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023375975.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 8 BioProjects</strong></summary>

- **110 samples** · [PRJNA558458](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA558458)
  - Moran RL, Jaggard JB, Roback EY, Kenzior A, Rohner N, Kowalko JE, Ornelas-García CP, McGaugh SE, Keene AC (2022). Hybridization underlies localized trait evolution in cavefish. iScience 25(2):103778 [doi:10.1016/j.isci.2022.103778](https://doi.org/10.1016/j.isci.2022.103778) · 1 sample of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna558458-1)
  - Moran RL, Richards EJ, Ornelas-García CP, Gross JB, Donny A, Wiese J, Keene AC, Kowalko JE, Rohner N, McGaugh SE (2023). Selection-driven trait loss in independently evolved cavefish populations. Nature Communications 14:2557 [doi:10.1038/s41467-023-37909-8](https://doi.org/10.1038/s41467-023-37909-8) · 101 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna558458-2)
  - *no publication found* · 8 samples of this BioProject (matched by sample) · [evidence](sample_qc/papers.md#prjna558458-3)
- **15 samples** · [PRJNA260715](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA260715)
  - Herman A, Brandvain Y, Weagley J, Jeffery WR, Keene AC, Kono TJY, Bilandžija H, Borowsky R, Espinasa L, O'Quin K, Ornelas-García CP, Yoshizawa M, Carlson B, Maldonado E, Gross JB, Cartwright RA, Rohner N, Warren WC, McGaugh SE (2018). The role of gene flow in rapid and repeated evolution of cave-related traits in Mexican tetra, Astyanax mexicanus. Molecular Ecology 27(22):4397-4416 [doi:10.1111/mec.14877](https://doi.org/10.1111/mec.14877) · [evidence](sample_qc/papers.md#prjna260715)
- **11 samples** · [PRJNA339312](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA339312)
  - Moran RL, Jaggard JB, Roback EY, Kenzior A, Rohner N, Kowalko JE, Ornelas-García CP, McGaugh SE, Keene AC (2022). Hybridization underlies localized trait evolution in cavefish. iScience 25(2):103778 [doi:10.1016/j.isci.2022.103778](https://doi.org/10.1016/j.isci.2022.103778) · [evidence](sample_qc/papers.md#prjna339312)
- **5 samples** · [PRJNA899818](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA899818)
  - Garduño-Sánchez M, Hernández-Lozano J, Moran RL, Miranda-Gamboa R, Gross JB, Rohner N, Elliott WR, Miller J, Lozano-Vilano L, McGaugh SE, Ornelas-García CP (2023). Phylogeographic relationships and morphological evolution between cave and surface Astyanax mexicanus populations (De Filippi 1853) (Actinopterygii, Characidae). Molecular Ecology 32(20):5626-5644 [doi:10.1111/mec.17128](https://doi.org/10.1111/mec.17128) · [evidence](sample_qc/papers.md#prjna899818)
- **3 samples** · [PRJNA606808](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA606808)
  - Ahmad SF, Jehangir M, Cardoso AL, Wolf IR, Margarido VP, Cabral-de-Mello DC, O'Neill R, Valente GT, Martins C (2020). B chromosomes of multiple species have intense evolutionary dynamics and accumulated genes related to important biological processes. BMC Genomics 21:656 [doi:10.1186/s12864-020-07072-1](https://doi.org/10.1186/s12864-020-07072-1) · [evidence](sample_qc/papers.md#prjna606808)
- **2 samples** · [PRJNA533584](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA533584)
  - McGaugh SE, Gross JB, Aken B, Blin M, Borowsky R, Chalopin D, Hinaux H, Jeffery WR, Keene A, Ma L, Minx P, Murphy D, O'Quin KE, Rétaux S, Rohner N, Searle SMJ, Stahl BA, Tabin C, Volff JN, Yoshizawa M, Warren WC (2014). The cavefish genome reveals candidate genes for eye loss. Nature Communications 5:5307 [doi:10.1038/ncomms6307](https://doi.org/10.1038/ncomms6307) · [evidence](sample_qc/papers.md#prjna533584)
- **2 samples** · [PRJNA734455](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA734455)
  - Imarazene B, Du K, Beille S, Jouanno E, Feron R, Pan Q, Torres-Paz J, Lopez-Roques C, Castinel A, Gil L, Kuchly C, Donnadieu C, Parrinello H, Journot L, Cabau C, Zahm M, Klopp C, Pavlica T, Al-Rikabi A, Liehr T, Simanovsky SA, Bohlen J, Sember A, Perez J, Veyrunes F, Mueller TD, Postlethwait JH, Schartl M, Herpin A, Rétaux S, Guiguen Y (2021). A supernumerary "B-sex" chromosome drives male sex determination in the Pachón cavefish, Astyanax mexicanus. Current Biology 31(21):4800-4809.e9 [doi:10.1016/j.cub.2021.08.030](https://doi.org/10.1016/j.cub.2021.08.030) · [evidence](sample_qc/papers.md#prjna734455)
- **1 sample** · [PRJNA89115](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA89115)
  - Warren WC, Boggs TE, Borowsky R, Carlson BM, Ferrufino E, Gross JB, Hillier L, Hu Z, Keene AC, Kenzior A, Kowalko JE, Tomlinson C, Kremitzki M, Lemieux ME, Graves-Lindsay T, McGaugh SE, Miller JT, Mommersteeg MTM, Moran RL, Peuß R, Rice ES, Riddle MR, Sifuentes-Romero I, Stanhope BA, Tabin CJ, Thakur S, Yamamoto Y, Rohner N (2021). A chromosome-level genome of Astyanax mexicanus surface fish for comparing population-specific genetic differences contributing to trait evolution. Nature Communications 12:1447 [doi:10.1038/s41467-021-21733-z](https://doi.org/10.1038/s41467-021-21733-z) · [evidence](sample_qc/papers.md#prjna89115)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 7994](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=7994) |
| Reference | AstMex3_surface · `GCA_023375975.1` · paired RefSeq `GCF_023375975.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 170 sheet rows · 149 samples · 109 contigs |
| Depth | Median and range across all 149 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
