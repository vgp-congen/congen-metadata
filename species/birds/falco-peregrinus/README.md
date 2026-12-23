<!-- congen:begin body -->
# *Falco peregrinus* · Peregrine falcon

**Reference assembly**  [GCA_023634155.1](https://www.ncbi.nlm.nih.gov/datasets/genome/GCA_023634155.1/) · **bFalPer1.pri** · Chromosome level &nbsp; · &nbsp; ✅ [GenomeArk validation passed](VALIDATION.md)

**91 wild samples** · **14.6×** median depth (2.4–74.3×) · **26,025,040** sites · **72** in the default cohort

[Download data](#getting-the-data) · [Sample metadata (TSV)](sample_metadata.tsv) · [Detailed QC report](sample_qc/README.md) · [Citations](#data-sources-and-citations)

## Sampling and population structure

[![Sampling locations and PCA](overview.png)](overview.png)

The map shows **31 of 72** default samples. Larger symbols indicate more samples at a site. **39** have only a place name. **2** have no reported location. The PCA uses **72 fitted samples** and 35,390 SNPs. The detailed report includes 3 additional projections. The PCA fit and default cohort differ. [PCA membership (TSV)](sample_qc/pca/pca_cohort.tsv)

Genetic structure among passing birds; the Eurasian Arctic birds cluster tightly while island subspecies spread far apart, so read positions with the strong population structure in mind.

[Full PCA and interpretation](sample_qc/README.md#population-structure) · [PCA scores (TSV)](sample_qc/pca/pca.tsv)

| Population | Recorded origins | Sequenced | Default cohort | Mapped in cohort |
|---|---|---:|---:|---:|
| Afrotropical | Cape Verde, Madagascar, South Africa, Zimbabwe | 6 | 5 | 1 |
| Australia | Australia | 5 | 5 | 0 |
| Fiji | Fiji | 2 | 2 | 0 |
| Mediterranean (brookei) | Spain, unknown | 3 | 3 | 0 |
| North America | Canada, Greenland, USA | 13 | 13 | 0 |
| Northern Palearctic | Japan, Mongolia, Russia, Sweden, United Kingdom | 41 | 35 | 29 |
| South America | Chile, Falkland Islands (Islas Malvinas) | 5 | 4 | 0 |
| South Asia (peregrinator) | Pakistan, Sri Lanka, unknown | 3 | 3 | 1 |
| Unassigned | Australia, China, India, Japan, Papua New Guinea | 11 | 0 | 0 |
| Vanuatu | Vanuatu | 2 | 2 | 0 |
| **Total** | | **91** | **72** | **31** |

[How populations were assigned](sample_qc/README.md#populations)

<details>
<summary>Samples without coordinates (41)</summary>

| Sample | Recorded origin | Location notes |
|---|---|---|
| [Black Shaheen](https://www.ncbi.nlm.nih.gov/biosample/SAMN24625194/) | Pakistan | Falconry bird sampled at the Dubai Falcon Center (UAE); the source gives Pakistan as the country it originated from. Capture site unknown. |
| [Draft genome sequence of Peregrine Falcon](https://www.ncbi.nlm.nih.gov/biosample/SAMD00156794/) | Japan: Gifu | Cells banked by the NIES Time Capsule (provider); the place is the record's locality for the killed bird. |
| [Fp_anatum_AK_TananaR_A42](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616017/) | USA: Alaska, Tanana River | — |
| [Fp_anatum_Alberta_JJ014](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616018/) | Canada: Alberta, Rosebud River | — |
| [Fp_anatum_CA_SanFran_JJ033](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616019/) | USA: California, San Francisco | — |
| [Fp_anatum_Oregon_JJ012](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616020/) | USA: Oregon, Curry County | — |
| [Fp_brookei_Spain_JJ016](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616025/) | Spain: Huelva | — |
| [Fp_brookei_Spain_JJ019](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616026/) | Spain: Cadiz | — |
| [Fp_brookei_unknown_Falco54](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616027/) | Unknown | Sampling locality not recorded (record and source both give it as unknown). |
| [Fp_cassini_Chile_PEFABA131](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616028/) | Chile: Straits of Magellan | — |
| [Fp_cassini_Chile_PEFABA72](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616029/) | Chile: Straits of Magellan | — |
| [Fp_cassini_Falkland_PEFA111](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616031/) | Falkland Islands (Islas Malvinas): East Falkland Island | — |
| [Fp_cassini_Falkland_PEFABA910](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616032/) | Falkland Islands (Islas Malvinas): East Falkland Island | — |
| [Fp_macropus_Australia_FALCO37](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674408/) | Australia | — |
| [Fp_macropus_Australia_PEFAVIC205](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674409/) | Australia: Victoria | — |
| [Fp_madens_CapeVerde_PEFACV4B](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674412/) | Cape Verde | — |
| [Fp_minor_SouthAfrica_JJ021](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674413/) | South Africa: Cape | — |
| [Fp_minor_Zimbabwe_JJ024](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674414/) | Zimbabwe: Harare | — |
| [Fp_minor_Zimbabwe_JJ025](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674415/) | Zimbabwe: Harare | — |
| [Fp_nesiotes_Fiji_PEFA102](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674416/) | Fiji | — |
| [Fp_nesiotes_Fiji_PEFAFP16](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674417/) | Fiji | — |
| [Fp_nesiotes_Vanuatu_PEFAFP14](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674418/) | Vanuatu: Tukutuku | — |
| [Fp_nesiotes_Vanuatu_PEFAVAN117](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674419/) | Vanuatu: Erromango | — |
| [Fp_pealei_Amchitka_PEFACMW21](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674420/) | USA: Alaska, Amchitka | — |
| [Fp_pealei_Buldir_PEFABUL2B](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674421/) | USA: Alaska, Buldir | — |
| [Fp_pealei_SAK_JJ037](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674422/) | USA: Alaska, Klokachef Island | — |
| [Fp_peregrinator_unknown_FALCO8](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674432/) | Unknown | Sampling locality not recorded (record and source both give it as unknown). |
| [Fp_peregrinus_NSweden_JJ003](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674433/) | Sweden: north | — |
| [Fp_peregrinus_NSweden_JJ007](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674434/) | Sweden: north | — |
| [Fp_peregrinus_SWSweden_JJ005](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674436/) | Sweden: southwest | — |
| [Fp_peregrinus_Scotland_Falco35](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674435/) | United Kingdom: Scotland | — |
| [Fp_submelanogenys_1.3_Aust](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674438/) | Australia: near Perth | — |
| [Fp_submelanogenys_2.3_Aust](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674439/) | Australia: near Perth | — |
| [Fp_submelanogenys_3.2_Aust](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674440/) | Australia: near Perth | — |
| [Fp_tundrius_AK_ColvilleR_1613](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674441/) | USA: Alaska, Colville River | — |
| [Fp_tundrius_GR_Kanger_JJ043](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674442/) | Greenland: Kangerlussuaq | — |
| [Fp_tundrius_GR_Thule_TPF183](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674443/) | Greenland: Thule, Pituffik | — |
| [Fp_tundrius_NWT_RankinInlet_JJ029](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674445/) | Canada: Northwest Territories, Rankin Inlet | — |
| [Fp_tundrius_Quebec_UngavaBay_JJ031](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674446/) | Canada: Quebec, Ungava Bay | — |
| [Fp_tundrius_m_Padre_migrant_JJ002](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674444/) | USA: Texas, South Padre Island | Trapped on migration at South Padre Island; breeding origin unknown (source: "unknown, migrant"). |
| [Peregrine](https://www.ncbi.nlm.nih.gov/biosample/SAMN24625190/) | Mongolia | Falconry bird sampled at the Al Aseefa Falcon Hospital (UAE); the source gives Mongolia as the country it originated from. Capture site unknown. |

</details>

## Sample quality and selection

**76 of 91** pass sample QC. **72** enter the default cohort. 69 remain with the strict DNA filter.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

**Review status** · AI review agents prepared sample selections and paper matches. **Unreviewed** · awaiting human review. [Review history](sample_qc/README.md#evidence-and-history)

<details>
<summary>Other exclusions (19)</summary>

| Sample | Population | Reason for exclusion |
|---|---|---|
| [Fp_madens_CapeVerde_PEFACV3B](sample_qc/decisions.md#dec8) | Afrotropical | relatedness |
| [Kola1](sample_qc/decisions.md#dec2) | Northern Palearctic | QC failure |
| [Kolyma-2](sample_qc/README.md#choosing-samples) | Northern Palearctic | QC failure |
| [Kolyma-3](sample_qc/README.md#choosing-samples) | Northern Palearctic | QC failure |
| [Yamal11](sample_qc/decisions.md#dec6) | Northern Palearctic | relatedness |
| [Yamal3](sample_qc/README.md#choosing-samples) | Northern Palearctic | QC failure |
| [Yamal4](sample_qc/README.md#choosing-samples) | Northern Palearctic | QC failure |
| [Fp_cassini_Chile_PEFABA82](sample_qc/decisions.md#dec7) | South America | relatedness |
| [Fp_ernesti_BN1-137](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_ernesti_BN140](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_ernesti_BN142](sample_qc/README.md#choosing-samples) | Unassigned | DNA quality |
| [Fp_furuitii_BN135](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_furuitii_BN136](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_macropus_Australia_PEFAVIC206](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_peregrinator_BN144](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_peregrinator_BN145](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fp_peregrinator_India_JJ-011](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fpj-4](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |
| [Fpj-5](sample_qc/README.md#choosing-samples) | Unassigned | QC failure |

</details>

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

[Individual QC results and plots](sample_qc/README.md) · [Kinship estimates (TSV)](sample_qc/kinship.tsv) · [How QC works](../../../SAMPLE_QC.md)

## Getting the data

The VCFs contain **all 91 samples**. Select `default_cohort = yes` in the [sample table (TSV)](sample_metadata.tsv) to get the **72 default samples**. The `sample_id` column matches the VCF.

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
| [Filtered VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/filtered.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/filtered.vcf.gz.tbi) | 16.5 GiB | Joint variant calls after site filtering |
| [Raw VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/raw.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/vcfs/raw.vcf.gz.tbi) | 11.7 GiB | Joint calls before site filtering |
| [Callable sites](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/callable_sites.bed) | 2.1 MiB | BED mask |
| [QC VCF](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/plink_input.vcf.gz) · [Index](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/plink_input.vcf.gz.csi) | 55.3 MiB | Thinned panel for sample QC |
| [Sample metadata (TSV)](sample_metadata.tsv) | TSV | Population, location, QC and cohort selection |

<details>
<summary><strong>Extract the default cohort across the whole genome with bcftools</strong></summary>

Run from this species directory with `sample_metadata.tsv` available locally. This reads the entire **16.5 GiB** filtered VCF and keeps every chromosome.

```bash
awk -F '\t' 'NR > 1 && $4 == "yes" {print $1}' sample_metadata.tsv > default.txt
wc -l default.txt   # expected 72

set -o pipefail
base=https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1
bcftools view -S default.txt -Ou "$base/vcfs/filtered.vcf.gz" | bcftools +fill-tags -Oz -o falco-peregrinus.default.vcf.gz -- -t AC,AN,AF,NS,F_MISSING
bcftools index falco-peregrinus.default.vcf.gz
```

</details>

<details>
<summary><strong>Download alignments and other files from GenomeArk</strong></summary>

Alignments and indexes total **1,179.3 GiB**. To download one sample, set `sample` to its BioSample accession.

```bash
prefix=s3://genomeark/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1
sample=SAMD00156794
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam" .
aws s3 cp --no-sign-request "$prefix/bams/$sample.bam.csi" .
```

[Coverage mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/coverage.bed) · [Mappability mask](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/callable_sites/mappability.bed) · [Pipeline QC (TSV)](https://genomeark.s3.amazonaws.com/downstream_analyses/conservation_genomics/variant_calling/GCA_023634155.1/qc/qc_report.tsv) · [File inventory (JSON)](dataset.json)

A recursive copy of `callable_sites/` can also download thousands of objects in large stores.

</details>

## Data sources and citations

The VGP Conservation Genomics project called variants from public reads and published them on GenomeArk. Please cite the studies that generated the reads you use.

- **53 samples** · [PRJNA979930](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA979930)
  - Johnson JA, Athrey G, Anderson CM, Bell DA, Dixon A, Kumazawa Y, Maechtle T, Meeks GW, Mindell D, Nakajima K, Novak B, Talbot S, White C, Zhan X. 2023. Whole-genome survey reveals extensive variation in genetic diversity and inbreeding levels among peregrine falcon subspecies. Ecology and Evolution 13: e10347 [doi:10.1002/ece3.10347](https://doi.org/10.1002/ece3.10347) · [evidence](sample_qc/papers.md#prjna979930)
- **35 samples** · [PRJNA686418](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA686418)
  - Gu Z, Pan S, Lin Z, Hu L, Dai X, Chang J, Xue Y, Su H, Long J, Sun M, Ganusevich S, Sokolov V, Sokolov A, Pokrovsky I, Ji F, Bruford MW, Dixon A, Zhan X. 2021. Climate-driven flyway changes and memory-based long-distance migration. Nature 591: 259-264 [doi:10.1038/s41586-021-03265-0](https://doi.org/10.1038/s41586-021-03265-0) · [evidence](sample_qc/papers.md#prjna686418)
- **2 samples** · [PRJNA794321](https://www.ncbi.nlm.nih.gov/bioproject/PRJNA794321)
  - Wilcox JJS, Arca-Ruibal B, Samour J, Mateuta V, Idaghdour Y, Boissinot S. 2022. Linked-read sequencing of eight falcons reveals a unique genomic architecture in flux. Genome Biology and Evolution 14: evac090 [doi:10.1093/gbe/evac090](https://doi.org/10.1093/gbe/evac090) · [evidence](sample_qc/papers.md#prjna794321)
- **1 sample** · [PRJDB7811](https://www.ncbi.nlm.nih.gov/bioproject/PRJDB7811)
  - *no publication found* · [evidence](sample_qc/papers.md#prjdb7811)

[Study matches and evidence](sample_qc/papers.md) · [Sequencing runs (CSV)](sample_sheet.csv)

Variants were called with snpArcher and GATK against a Vertebrate Genomes Project assembly. Citations for the pipeline and the reference assembly are not recorded yet (`references/tool_citations.yaml`).

## Technical details and validation

GenomeArk validation · passed on 2026-12-03. This checks consistency between metadata and published files. [Validation report](VALIDATION.md) · [Checks performed](../../../CHECKS.md)

<details>
<summary>Assembly, pipeline and review records</summary>

| Item | Details |
|---|---|
| Taxonomy | [NCBI Taxonomy 8954](https://www.ncbi.nlm.nih.gov/Taxonomy/Browser/wwwtax.cgi?id=8954) |
| Reference | bFalPer1.pri · `GCA_023634155.1` · paired RefSeq `GCF_023634155.1` |
| Pipeline | snpArcher · GATK 4.6.2.0 · ploidy 2 · heterozygosity prior 0.005 |
| Dataset | 109 sheet rows · 91 samples · 124 contigs |
| Depth | Median and range across all 91 samples of per-sample mean mapped read depth |
| Evidence | [Decisions](sample_qc/decisions.md) · [Pair reviews (TSV)](sample_qc/pairs.tsv) · [Working record](sample_qc/calls.md) · [Dataset description](README.txt) |

</details>
<!-- congen:end body -->
