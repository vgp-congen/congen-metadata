# *Sardina pilchardus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**8 of 43** samples in the default cohort across 3 populations. **8 of 43** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **43** |  |
| Individual WGS of this species | **9** | −34 pools, non-WGS or other species |
| Pass QC | **8** | −1 failed QC |
| Wild or possibly wild | **8** |  |
| Eligible for selection | **8** |  |
| Default cohort | **8** |  |
| Strict subset (also `dna_quality = pass`) | **7** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| West (Azores and Madeira) | 2 | 2 | 2 | 2 | 2 |
| Atlantic Iberia | 2 | 2 | 2 | 2 | 1 |
| Mediterranean | 4 | 4 | 4 | 4 | 4 |
| *Unassigned* | 35 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>35 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Bristol Channel_BRC_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401022/) (SAMN46401022) | — | **QC failure** | pool-seq |  |
| [Canary Islands_CAN_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401041/) (SAMN46401041) | — | **QC failure** | pool-seq |  |
| [Canary Islands_CAN_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401042/) (SAMN46401042) | — | **QC failure** | pool-seq |  |
| [Central France_CFR_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401028/) (SAMN46401028) | — | **QC failure** | pool-seq |  |
| [Central France_CFR_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401027/) (SAMN46401027) | — | **QC failure** | pool-seq |  |
| [Central Morocco_CMO_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401046/) (SAMN46401046) | — | **QC failure** | pool-seq |  |
| [Central Morocco_CMO_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401045/) (SAMN46401045) | — | **QC failure** | pool-seq |  |
| [Central Portugal_CPL_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401035/) (SAMN46401035) | — | **QC failure** | pool-seq |  |
| [English Channel_ENC_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401023/) (SAMN46401023) | — | **QC failure** | pool-seq |  |
| [English Channel_ENC_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401024/) (SAMN46401024) | — | **QC failure** | pool-seq |  |
| [France_Lyon Gulf_LYG_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401051/) (SAMN46401051) | — | **QC failure** | pool-seq |  |
| [Gulf of Cadiz_CAD1_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401038/) (SAMN46401038) | — | **QC failure** | pool-seq |  |
| [Gulf of Cadiz_CAD2_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401039/) (SAMN46401039) | — | **QC failure** | pool-seq |  |
| [Gulf of Cadiz_CAD3_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401040/) (SAMN46401040) | — | **QC failure** | pool-seq |  |
| [Ionian Sea_ION_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401053/) (SAMN46401053) | — | **QC failure** | pool-seq |  |
| [Mediterranean Morocco_MMO_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401048/) (SAMN46401048) | — | **QC failure** | pool-seq |  |
| [Northern Adriatic Sea_ADR_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401052/) (SAMN46401052) | — | **QC failure** | pool-seq |  |
| [Northern Aegean Sea_AEG_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401055/) (SAMN46401055) | — | **QC failure** | pool-seq |  |
| [Northern Aegean Sea_AEG_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401054/) (SAMN46401054) | — | **QC failure** | pool-seq |  |
| [Northern France_NFR_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401025/) (SAMN46401025) | — | **QC failure** | pool-seq |  |
| [Northern France_NFR_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401026/) (SAMN46401026) | — | **QC failure** | pool-seq |  |
| [Northern Morocco_NMO_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401043/) (SAMN46401043) | — | **QC failure** | pool-seq |  |
| [Northern Morocco_NMO_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401044/) (SAMN46401044) | — | **QC failure** | pool-seq |  |
| [Northern Portugal_NPO_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401034/) (SAMN46401034) | — | **QC failure** | pool-seq |  |
| [Northern Spain_NSA_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401030/) (SAMN46401030) | — | **QC failure** | pool-seq |  |
| [Northern Spain_NSB_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401031/) (SAMN46401031) | — | **QC failure** | pool-seq |  |
| [Northern Spain_NSC_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401032/) (SAMN46401032) | — | **QC failure** | pool-seq |  |
| [Northern Spain_NSR_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401029/) (SAMN46401029) | — | **QC failure** | pool-seq |  |
| [Northern Spain_NSS_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401033/) (SAMN46401033) | — | **QC failure** | pool-seq |  |
| [S1](https://www.ncbi.nlm.nih.gov/biosample/SAMN29996646/) (SAMN29996646) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.97); depth below 5× (0.1×) |  |
| [Southern Morocco_SMO_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401047/) (SAMN46401047) | — | **QC failure** | pool-seq |  |
| [Southern Portugal_SPA_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401037/) (SAMN46401037) | — | **QC failure** | pool-seq |  |
| [Southern Portugal_SPA_J](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401036/) (SAMN46401036) | — | **QC failure** | pool-seq |  |
| [Spain_Tarragona_TAR_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401050/) (SAMN46401050) | — | **QC failure** | pool-seq |  |
| [Spain_Torrevieja_TOR_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN46401049/) (SAMN46401049) | — | **QC failure** | pool-seq |  |

</details>

<details>
<summary>Samples in the default cohort (8)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Sardine Genome Raw Data](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4809152/) (SAMEA4809152) | Atlantic Iberia | pass with notes |
| [spilchardus-muscle](https://www.ncbi.nlm.nih.gov/biosample/SAMN09664902/) (SAMN09664902) | Atlantic Iberia | pass |
| [SPG5](https://www.ncbi.nlm.nih.gov/biosample/SAMN17179031/) (SAMN17179031) | Mediterranean | pass |
| [SPG8](https://www.ncbi.nlm.nih.gov/biosample/SAMN17179034/) (SAMN17179034) | Mediterranean | pass |
| [SPT1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17179057/) (SAMN17179057) | Mediterranean | pass |
| [SPT6](https://www.ncbi.nlm.nih.gov/biosample/SAMN17179062/) (SAMN17179062) | Mediterranean | pass |
| [SPA1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17179014/) (SAMN17179014) | West (Azores and Madeira) | pass |
| [SPM1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17179037/) (SAMN17179037) | West (Azores and Madeira) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 7 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **7 of 8** samples in the default cohort.

**Sardine Genome Raw Data** (SAMEA4809152) · pass with notes · in the default cohort  
10x; DNA quality note: only linked-read (10x) library, with the cohort's highest heterozygosity (filtered F -0.16, genome-wide) and broader allele balance than the standard libraries, so its heterozygosity may partly reflect the library as well as its southern Iberian origin

## Sampling locations

![Where the sequenced fish came from: the 8 usable fish are two Portuguese genome individuals and six market fish placed at their study sites; the 34 pool-seq collections fail as pools.](figures/map.png)

Where the sequenced fish came from: the 8 usable fish are two Portuguese genome individuals and six market fish placed at their study sites; the 34 pool-seq collections fail as pools.

Marker size shows the number of samples at a site.

## Population structure

![Genetic structure of the 8 usable fish, coloured by population (West, Atlantic Iberia, Mediterranean): PC3 separates the Azores and Madeira fish from the Mediterranean fish; with 8 fish, PC1 and PC2 each describe one deep Iberian fish.](figures/pca.png)

Genetic structure of the 8 usable fish, coloured by population (West, Atlantic Iberia, Mediterranean): PC3 separates the Azores and Madeira fish from the Mediterranean fish; with 8 fish, PC1 and PC2 each describe one deep Iberian fish.

8 fitted, 0 projected, 35 not in the PCA. 36,370 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![The linked-read genome fish SAMEA4809152 has the highest heterozygosity (lowest F); reviewed as pass with notes: mixture and damage checks are ordinary, but part of the excess sits in allele-imbalanced calls from its library.](figures/heterozygosity.png)

The linked-read genome fish SAMEA4809152 has the highest heterozygosity (lowest F); reviewed as pass with notes: mixture and damage checks are ordinary, but part of the excess sits in allele-imbalanced calls from its library.

8 of 43 samples have filtered estimates. Pipeline F is available for 8 of them.

## Depth and missingness

![Depth against missingness: SAMN29996646 fails (0.09x, 97% missing, 0.86% of reads mapped); all other individuals and pools clear both thresholds.](figures/qc.png)

Depth against missingness: SAMN29996646 fails (0.09x, 97% missing, 0.86% of reads mapped); all other individuals and pools clear both thresholds.

43 of 43 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### West (Azores and Madeira)

2 samples. Direct assignment by P3: its admixture, PCA and FST analyses support a "West" stock "which includes individuals from Azores and Madeira" [P3:4], set apart from Iberian and Mediterranean sardines, also in microsatellites and the mitogenome network [P3:4]; both fish are P3 samples (SPA1, SPM1) from sites P3 Table 1 labels West [P3:Table 1]. On our panel PC3 separates them from the Mediterranean fish (pca/pca.tsv). Residual structure: P3 finds "substructure separating these two archipelagos" [P3:Abstract]. Two market fish only (place by judgement, [DEC5](decisions.md#dec5)); P5 did not sample the archipelagos.

### Atlantic Iberia

2 samples. Extrapolated, not a study's direct assignment: neither fish was in P3 or P5. P3's "Central" stock "corresponds to Iberia (the center of the sampling distribution) and Northern Morocco" [P3:4] and its Center region includes the Gulf of Cadiz [P3:2.4]; P5's inversion-masked data place all its Atlantic mainland collections in one Atlantic cluster, apart from the Mediterranean and the Canary Islands [P5:Results]. The fish were caught off Olhao (Gulf of Cadiz) [P1:Genome sequencing] and Esposende (NW Portugal) [P2:2.1]; on our panel both lie between the West and Mediterranean fish on PC3 (pca/pca.tsv). Residual structure: P5's unmasked data separate NW Portugal-Galicia from a southern Iberian group "extending into northern Moroccan waters and the adjacent Mediterranean Sea" [P5:Discussion], and P3 sees admixed ancestry around Iberia [P3:3.1], so SAMEA4809152 (southern Iberia) may carry Mediterranean ancestry.

### Mediterranean

4 samples. Direct assignment by P3: its "East" stock "gathers the Mediterranean samples and those from the Canary Islands" [P3:4], and these four are P3 samples (SPG5, SPG8, SPT1, SPT6) from sites Table 1 labels East [P3:Table 1]. In P5's range-wide pool-seq "Atlantic samples differed from Mediterranean samples (average FST = 0.0942)", and the Mediterranean is one cluster once inversions are masked [P5:Results]. All four are from the eastern basin (Aegean, Adriatic), which P5's unmasked data separate from the western basin [P5:Results]; P3 reports some admixed ancestry in Aegean and Adriatic individuals [P3:3.1]. Market fish (place by judgement, [DEC5](decisions.md#dec5)).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
