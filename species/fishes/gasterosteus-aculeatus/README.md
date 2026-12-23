<!-- congen:begin body -->
# *Gasterosteus aculeatus* · Three-spined stickleback

**Reference assembly**  [GCA_964276395.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_964276395.1/) · **fGasAcu3.hap1.1** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**31 samples** · **13.0×** median depth (7.5–56.1×) · **17,227,202** sites · **15** in the default cohort

[Download data](#getting-the-data) · [Sample metadata](sample_qc.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

> [!WARNING]
> **1 open decision.** It must be resolved before this species can be accepted; until then the interim decision applies.
>
> - [DEC6](sample_qc/decisions.md#dec6) · Which fish does run SRR9087176 (library A67643, registered to NID) come from, and what provenance should it carry? *interim: identity unresolved; the run probably belongs to one of the study's Vancouver Island fish (BAM, Bamfield Inlet, or BOT, Boot Lake) rather than the Swiss NID fish. Keep the sample ID and label, keep sample type wild (every plausible source was trapped in the wild), leave location and coordinates empty with both accounts in location_notes, flag identity uncertain, and assign no population. A human could confirm with the authors or by genotyping the other PRJNA525775 libraries.* (1 sample)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **4 of 15** default samples. Larger symbols indicate more samples at a site. **11** have only a place name. The PCA uses **24 fitted samples** and 28,236 SNPs. The detailed report includes 3 additional projections. The PCA fit and default cohort differ. [PCA membership](sample_qc/pca/pca_cohort.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| St. Lawrence Estuary | Canada | 8 | 8 | 1 |
| Unassigned | Canada, Greenland, Russia, USA, United Kingdom, unknown | 23 | 7 | 3 |
| **Total** | | **31** | **15** | **4** |

**Place names without coordinates** · Canada: Quebec, St. Lawrence Estuary, Betsiamites (1) · Canada: Quebec, St. Lawrence Estuary, Cap-Rouge (2) · Canada: Quebec, St. Lawrence Estuary, Isle-Verte (1) · Canada: Quebec, St. Lawrence Estuary, Lévis (2) · Canada: Quebec, St. Lawrence Estuary, Portneuf (1) · USA: Alaska (2) · USA: Washington, Kelsey Creek (1) · USA: Washington, Puget Sound (1). [Location notes](sample_qc.tsv)

[Population assignments and evidence](populations.tsv) · [PCA scores](sample_qc/pca/pca.tsv)

PC1 separates Pacific from Atlantic fish; PC2 separates the St. Lawrence cluster from the River Tyne lab families, which spread from marine to freshwater crosses; the Pacific fish are scattered, with only the two Alaskan fish together. [Full PCA and interpretation](sample_qc/README.md#population-structure)

## Sample quality and selection

**28 of 31** pass sample QC. **15** enter the default cohort. The strict DNA filter retains the same samples.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review record](sample_qc/provenance.json)

<details>
<summary>Other exclusions (16)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [FamilyX268_89](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX273_32](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX273_37](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX294_82](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX295a_30](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX295a_FamilyX296b_Tank532_25](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [FamilyX295b_88](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX296a_26](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX350_14](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX389_45](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX389_92](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX391_27](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [FamilyX800_37](sample_qc/decisions.md#dec13) | Unassigned | sample type |
| [Goluboy](sample_qc/decisions.md#dec3) | Unassigned | QC failure |
| [NID, Threespine Stickleback (Atlantic freshwater)](sample_qc/README.md#choosing-samples) | Unassigned | DNA quality |
| [RS-2009](sample_qc/decisions.md#dec3) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 31 samples**. The [cohort table](unrelated.tsv) identifies the 15 default samples by `sample_id`. The file inventory lists no filtered whole-genome VCF.

| File | Size | Contents |
|---|---:|---|
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/vcfs/raw.vcf.gz.tbi) | 3.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/callable_sites/callable_sites.bed) | 1.8 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/qc/plink_input.vcf.gz.csi) | 22.1 MiB | Thinned panel for sample QC |
| [Sample metadata and QC](sample_qc.tsv) · [Cohort](unrelated.tsv) · [Populations](populations.tsv) | TSV | Locations, QC and selection |

<details>
<summary><strong>List the default cohort</strong></summary>

Run from this species directory with `unrelated.tsv` available locally.

```bash
awk -F '\t' 'NR > 1 && $3 == "yes" {print $1}' unrelated.tsv > default.txt
wc -l default.txt   # expected 15
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **133.5 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1
sample=SAMD00813974
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/callable_sites/mappability.bed) · [Pipeline QC](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_964276395.1/qc/qc_report.tsv) · [File inventory](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

<details>
<summary><strong>Studies and source matches for 12 BioProjects</strong></summary>

- **13 samples** · [PRJNA1062151](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1062151)
  - Venu V, Harjunmaa E, Dreau A, Brady S, Absher D, Kingsley DM, Jones FC (2024) Fine-scale contemporary recombination variation and its fitness consequences in adaptively diverging stickleback fish. Nature Ecology & Evolution 8:1337-1352 [doi:10.1038/s41559-024-02434-4](https://doi.org/10.1038/s41559-024-02434-4) · [evidence](sample_qc/papers.md#prjna1062151)
- **7 samples** · [PRJNA1327819](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1327819)
  - Delaive S, Sylvestre F, Xuereb A, Lecomte L, Boyle B, Otis C, Bernatchez L, Derome N (2025) Population Genetic Structure of Three-Spined Sticklebacks in the St. Lawrence: A Gradient of Change. Ecology and Evolution 15:e71153 [doi:10.1002/ece3.71153](https://doi.org/10.1002/ece3.71153) · [evidence](sample_qc/papers.md#prjna1327819)
- **2 samples** · [PRJEB49185](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB49185)
  - Malinsky M, Talbi M, Zhou C, Maurer N, Sacco S, Shapiro B, Peichel CL, Seehausen O, et al. (2026) Hi-reComb: constructing recombination maps from bulk gamete Hi-C sequencing. Genetics iyaf150 [doi:10.1093/genetics/iyaf150](https://doi.org/10.1093/genetics/iyaf150) · [evidence](sample_qc/papers.md#prjeb49185)
- **1 sample** · [PRJDB18694](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB18694)
  - *no publication found* · [evidence](sample_qc/papers.md#prjdb18694)
- **1 sample** · [PRJEB15181](https://www.ncbi.nlm.nih.gov/bioproject/PRJEB15181)
  - Liu S, Hansen MM, Jacobsen MW (2016) Region-wide and ecotype-specific differences in demographic histories of threespine stickleback populations, estimated from whole genome sequences. Molecular Ecology 25:5187-5202 [doi:10.1111/mec.13827](https://doi.org/10.1111/mec.13827) · [evidence](sample_qc/papers.md#prjeb15181)
- **1 sample** · [PRJNA1218656](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1218656)
  - Baebler M, Haenel Q, Oke KB, Hendry AP, Berner D (2026) Hybridization but Minimal Introgression: Ecologically-Based Divergent Selection Maintains a Steep Hybrid Zone in Parapatric Stickleback Fish. Molecular Ecology 35:e70510 [doi:10.1111/mec.70510](https://doi.org/10.1111/mec.70510) · [evidence](sample_qc/papers.md#prjna1218656)
- **1 sample** · [PRJNA1329683](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA1329683)
  - Roesti M, Groh JS, Jones FC, Peichel CL, Schluter D (2025) A species interaction kick-starts ecological speciation in allopatry. PNAS 122:e2506625122 [doi:10.1073/pnas.2506625122](https://doi.org/10.1073/pnas.2506625122) · [evidence](sample_qc/papers.md#prjna1329683)
- **1 sample** · [PRJNA204958](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA204958)
  - Terekhanova NV, Logacheva MD, Penin AA, Neretina TV, Barmintseva AE, Bazykin GA, Kondrashov AS, Mugue NS (2014) Fast Evolution from Precast Bricks: Genomics of Young Freshwater Populations of Threespine Stickleback Gasterosteus aculeatus. PLoS Genetics 10:e1004696 [doi:10.1371/journal.pgen.1004696](https://doi.org/10.1371/journal.pgen.1004696) · [evidence](sample_qc/papers.md#prjna204958)
- **1 sample** · [PRJNA436966](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA436966)
  - Shanfelter AF, Archambeault SL, White MA (2019) Divergent Fine-Scale Recombination Landscapes between a Freshwater and Marine Population of Threespine Stickleback Fish. Genome Biology and Evolution 11:1552-1572 [doi:10.1093/gbe/evz090](https://doi.org/10.1093/gbe/evz090) · [evidence](sample_qc/papers.md#prjna436966)
- **1 sample** · [PRJNA525775](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA525775)
  - Berner D, Roesti M, Bilobram S, Chan SK, Kirk H, Pandoh P, Taylor GA, Zhao Y, Jones SJM, DeFaveri J (2019) De Novo Sequencing, Assembly, and Annotation of Four Threespine Stickleback Genomes Based on Microfluidic Partitioned DNA Libraries. Genes 10:426 [doi:10.3390/genes10060426](https://doi.org/10.3390/genes10060426) · [evidence](sample_qc/papers.md#prjna525775)
- **1 sample** · [PRJNA671824](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA671824)
  - Roberts Kingman GA, Vyas DN, Jones FC, Brady SD, Chen HI, Reid K, Milhaven M, Bertino TS, et al. (2021) Predicting future from past: The genomic basis of recurrent and rapid stickleback evolution. Science Advances 7:eabg5285 [doi:10.1126/sciadv.abg5285](https://doi.org/10.1126/sciadv.abg5285) · [evidence](sample_qc/papers.md#prjna671824)
- **1 sample** · [PRJNA935671](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA935671)
  - Sylvestre F, Merot C, Normandeau E, Bernatchez L (2023) Searching for intra-locus sexual conflicts in the three-spined stickleback (Gasterosteus aculeatus) genome. Evolution 77:1667-1681 [doi:10.1093/evolut/qpad075](https://doi.org/10.1093/evolut/qpad075) · [evidence](sample_qc/papers.md#prjna935671)

</details>

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 69293](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=69293) |
| Reference | fGasAcu3.hap1.1 · `GCA_964276395.1` · paired RefSeq `GCF_964276395.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 31 sheet rows · 31 samples · 130 contigs |
| Depth | Median and range across all 31 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
