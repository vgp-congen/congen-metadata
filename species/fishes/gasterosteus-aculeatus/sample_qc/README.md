# *Gasterosteus aculeatus* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**15 of 31** samples in the default cohort across 1 population. **28 of 31** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **31** |  |
| Individual WGS of this species | **29** | −2 pools, non-WGS or other species |
| Pass QC | **28** | −1 failed QC |
| Wild or possibly wild | **16** | −12 captive, bred line or unknown |
| Eligible for selection | **15** | −1 withheld (see below) |
| Default cohort | **15** |  |
| Strict subset (also `dna_quality = pass`) | **15** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| St. Lawrence Estuary | 8 | 8 | 8 | 8 | 8 |
| *Unassigned* | 23 | 20 | 8 | 7 | 7 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [FamilyX268_89](https://www.ncbi.nlm.nih.gov/biosample/SAMN39611302/) (SAMN39611302) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX273_32](https://www.ncbi.nlm.nih.gov/biosample/SAMN39623150/) (SAMN39623150) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX273_37](https://www.ncbi.nlm.nih.gov/biosample/SAMN39623155/) (SAMN39623155) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX294_82](https://www.ncbi.nlm.nih.gov/biosample/SAMN39611773/) (SAMN39611773) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX295a_30](https://www.ncbi.nlm.nih.gov/biosample/SAMN39622957/) (SAMN39622957) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX295a_FamilyX296b_Tank532_25](https://www.ncbi.nlm.nih.gov/biosample/SAMN39622932/) (SAMN39622932) | — | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygous calls | [DEC7](decisions.md#dec7), [DEC13](decisions.md#dec13) |
| [FamilyX295b_88](https://www.ncbi.nlm.nih.gov/biosample/SAMN39623020/) (SAMN39623020) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX296a_26](https://www.ncbi.nlm.nih.gov/biosample/SAMN39623047/) (SAMN39623047) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX350_14](https://www.ncbi.nlm.nih.gov/biosample/SAMN39611410/) (SAMN39611410) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX389_45](https://www.ncbi.nlm.nih.gov/biosample/SAMN39623543/) (SAMN39623543) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX389_92](https://www.ncbi.nlm.nih.gov/biosample/SAMN39623595/) (SAMN39623595) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX391_27](https://www.ncbi.nlm.nih.gov/biosample/SAMN39623619/) (SAMN39623619) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [FamilyX800_37](https://www.ncbi.nlm.nih.gov/biosample/SAMN39623347/) (SAMN39623347) | — | **Sample type** | type captive | [DEC13](decisions.md#dec13) |
| [Goluboy](https://www.ncbi.nlm.nih.gov/biosample/SAMN02169068/) (SAMN02169068) | — | **QC failure** | pool-seq | [DEC3](decisions.md#dec3) |
| [NID, Threespine Stickleback (Atlantic freshwater)](https://www.ncbi.nlm.nih.gov/biosample/SAMN11077409/) (SAMN11077409) | — | **DNA quality** | flag: DNA quality concern (allele-balance distortion and low effective depth in a 10x linked-read library). Check genotypes called from all three runs of the library (SRR9087172, SRR9087175, SRR9087176) with barcode-aware duplicate marking | [DEC4](decisions.md#dec4), [DEC5](decisions.md#dec5), [DEC6](decisions.md#dec6) |
| [RS-2009](https://www.ncbi.nlm.nih.gov/biosample/SAMN16552250/) (SAMN16552250) | — | **QC failure** | pool-seq | [DEC3](decisions.md#dec3) |

<details>
<summary>Samples in the default cohort (15)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Adulte_39](https://www.ncbi.nlm.nih.gov/biosample/SAMN33323026/) (SAMN33323026) | St. Lawrence Estuary | pass |
| [BET_23](https://www.ncbi.nlm.nih.gov/biosample/SAMN51294073/) (SAMN51294073) | St. Lawrence Estuary | pass |
| [CR_24](https://www.ncbi.nlm.nih.gov/biosample/SAMN51294185/) (SAMN51294185) | St. Lawrence Estuary | pass |
| [CR_39](https://www.ncbi.nlm.nih.gov/biosample/SAMN51294198/) (SAMN51294198) | St. Lawrence Estuary | pass |
| [IV_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN51294250/) (SAMN51294250) | St. Lawrence Estuary | pass |
| [LEV_27](https://www.ncbi.nlm.nih.gov/biosample/SAMN51294340/) (SAMN51294340) | St. Lawrence Estuary | pass |
| [LEV_28](https://www.ncbi.nlm.nih.gov/biosample/SAMN51294341/) (SAMN51294341) | St. Lawrence Estuary | pass |
| [PNF_27](https://www.ncbi.nlm.nih.gov/biosample/SAMN51294378/) (SAMN51294378) | St. Lawrence Estuary | pass |
| [MIC4_P21](https://www.ncbi.nlm.nih.gov/biosample/SAMN46527619/) (SAMN46527619) | — | pass |
| [PS4](https://www.ncbi.nlm.nih.gov/biosample/SAMN08636013/) (SAMN08636013) | — | pass |
| [Qar_L33](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4385625/) (SAMEA4385625) | — | pass |
| [SculpinLake-NorthLake_BC.NOR-6](https://www.ncbi.nlm.nih.gov/biosample/SAMN51430865/) (SAMN51430865) | — | pass |
| [e9c9d9aa-511a-11ec-9d53-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110143466/) (SAMEA110143466) | — | pass |
| [ea11d87c-511a-11ec-9d53-fa163eac3af7](https://www.ncbi.nlm.nih.gov/biosample/SAMEA110143491/) (SAMEA110143491) | — | pass |
| [kelsey07-1](https://www.ncbi.nlm.nih.gov/biosample/SAMD00813974/) (SAMD00813974) | — | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC6](decisions.md#dec6) | Which fish does run SRR9087176 (library A67643, registered to NID) come from, and what provenance should it carry? | interim: identity unresolved; the run probably belongs to one of the study's Vancouver Island fish (BAM, Bamfield Inlet, or BOT, Boot Lake) rather than the Swiss NID fish. Keep the sample ID and label, keep sample type wild (every plausible source was trapped in the wild), leave location and coordinates empty with both accounts in location_notes, flag identity uncertain, and assign no population. A human could confirm with the authors or by genotyping the other PRJNA525775 libraries | 1 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 27 pass · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **15 of 15** samples in the default cohort.

**NID, Threespine Stickleback (Atlantic freshwater)** (SAMN11077409) · pass with concern · outside the cohort  
10x; flag: anomalous pattern in QC review (missingness high for depth); flag: DNA quality concern (allele-balance distortion and low effective depth in a 10x linked-read library). Check genotypes called from all three runs of the library (SRR9087172, SRR9087175, SRR9087176) with barcode-aware duplicate marking; flag: identity uncertain (genotypes and library volumes point to a Pacific fish of the same study, not the recorded Swiss NID)

## Sampling locations

![Where the wild fish come from: one St. Lawrence cluster, single fish from Greenland and Pacific sites; the River Tyne lab stock has no coordinates and the 10x sample has no provenance (DEC6).](figures/map.png)

Where the wild fish come from: one St. Lawrence cluster, single fish from Greenland and Pacific sites; the River Tyne lab stock has no coordinates and the 10x sample has no provenance ([DEC6](decisions.md#dec6)).

25 of 31 samples have no coordinates and are not shown (River Tyne lab families: offspring 12, St. Lawrence Estuary 2021 7, Alaskan lakes (population genetic data) 2, Four-genome Chromium study 1, Kelsey Creek 2007 1, Puget Sound marine 1 and 1 more groups). Marker size shows the number of samples at a site.

## Population structure

![PC1 separates Pacific from Atlantic fish; PC2 separates the St. Lawrence cluster from the River Tyne lab families, which spread from marine to freshwater crosses; the Pacific fish are scattered, with only the two Alaskan fish together.](figures/pca.png)

PC1 separates Pacific from Atlantic fish; PC2 separates the St. Lawrence cluster from the River Tyne lab families, which spread from marine to freshwater crosses; the Pacific fish are scattered, with only the two Alaskan fish together.

24 fitted, 3 projected, 4 not in the PCA. 28,236 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Depth and missingness

![Depth against missingness: only the 10x sample (circled flag) stands out on missingness; the two pools and the River Tyne female parent fail for reasons other than these axes.](figures/qc.png)

Depth against missingness: only the 10x sample (circled flag) stands out on missingness; the two pools and the River Tyne female parent fail for reasons other than these axes.

31 of 31 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F is low for Pacific fish and high for Atlantic fish because allele frequencies come from a mixed-basin cohort; the River Tyne female parent stands out with excess heterozygosity against her own families.](figures/heterozygosity.png)

Filtered F is low for Pacific fish and high for Atlantic fish because allele frequencies come from a mixed-basin cohort; the River Tyne female parent stands out with excess heterozygosity against her own families.

29 of 31 samples have filtered estimates. Pipeline F is available for 29 of them.

## Kinship

![Close relatives are confined to the captive River Tyne families; no pair of wild fish is related (highest wild KING 0.005).](figures/relatedness.png)

Close relatives are confined to the captive River Tyne families; no pair of wild fish is related (highest wild KING 0.005).

406 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 21 measured samples are assigned to no population; their pairs are shown separately.

[406 of 406 possible pairs (TSV)](kinship.tsv) among 29 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### St. Lawrence Estuary

8 samples. Anadromous and estuarine stickleback of one connected estuary: P2 sampled 12 sites along the St. Lawrence Estuary and found fluvial and saltwater groups that are only weakly differentiated ("F ST fluvial—marine = 0.018" against 0.0005-0.0025 within zones) with "secondary contact with recent and weak gene flow" [P2:Results]; P13 describes the Isle-Verte fish as "a single panmictic population" [P13:Sample collection and sequencing]. Kept as one population with internal structure: fluvial sites Lévis, Portneuf and Cap-Rouge (SAMN51294185, SAMN51294198, SAMN51294340, SAMN51294341, SAMN51294378) and saltwater sites Betsiamites and Isle-Verte (SAMN51294073, SAMN51294250, SAMN33323026). In our data the eight fish form one tight cluster in the diagnostic PCA and pairwise KING among them is about 0 (pairs.tsv). SAMN33323026 is assigned by extrapolation from its site (Isle-Verte, sampled by P2) and study region, not by P2 directly. Other wild fish are single representatives of distinct, strongly differentiated Pacific or Greenland populations and are left unassigned.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
