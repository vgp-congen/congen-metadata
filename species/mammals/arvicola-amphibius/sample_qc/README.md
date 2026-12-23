# *Arvicola amphibius* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**7 of 29** samples in the default cohort across 2 populations. **15 of 29** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **29** |  |
| Individual WGS of this species | **29** |  |
| Pass QC | **15** | −14 failed QC |
| Wild or possibly wild | **10** | −5 captive, bred line or unknown |
| Eligible for selection | **9** | −1 withheld (see below) |
| Default cohort | **7** | −2 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **7** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Scotland (Aberdeen) | 10 | 10 | 10 | 7 | 7 |
| England (south-east captive stocks) | 5 | 5 | 0 | 0 | 0 |
| *Unassigned* | 14 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Sample_1-WW_M](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818188/) (SAMEA117818188) | England (south-east captive stocks) | **Sample type** | type captive (possible) |  |
| [Sample_10-WW_F](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818197/) (SAMEA117818197) | England (south-east captive stocks) | **Sample type** | type captive (possible) | [DEC9](decisions.md#dec9) |
| [Sample_11-DG_IOG](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818198/) (SAMEA117818198) | England (south-east captive stocks) | **Sample type** | type captive (possible) |  |
| [Sample_14-DG_Ash](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818201/) (SAMEA117818201) | England (south-east captive stocks) | **Sample type** | type captive (possible) |  |
| [mArvAmp1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA994740/) (SAMEA994740) | England (south-east captive stocks) | **Sample type** | type captive (possible) | [DEC3](decisions.md#dec3), [DEC9](decisions.md#dec9), [DEC10](decisions.md#dec10) |
| [Sample_3-AV1853](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818190/) (SAMEA117818190) | Scotland (Aberdeen) | **DNA quality** | flag: DNA quality concern (low-level reads carrying alleles otherwise seen only in the English animals). Check a contamination estimate from the BAM, or recompute heterozygosity and F without allele-imbalanced heterozygotes | [DEC14](decisions.md#dec14) |
| [Sample_4-AV1846](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818191/) (SAMEA117818191) | Scotland (Aberdeen) | **Relatedness** | Close relative of Sample_12-AV1848 (moderate confidence). Sample_12-AV1848 was kept | [DEC7](decisions.md#dec7) |
| [Sample_8-AV1845](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818195/) (SAMEA117818195) | Scotland (Aberdeen) | **Relatedness** | Close relative of Sample_12-AV1848 (high confidence). Sample_12-AV1848 was kept | [DEC7](decisions.md#dec7) |
| [PRJEB94947-AV1822](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840308/) (SAMEA118840308) | — | **QC failure** | duplicate of SAMEA117818196 |  |
| [PRJEB94947-AV1830](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840316/) (SAMEA118840316) | — | **QC failure** | duplicate of SAMEA117818194 |  |
| [PRJEB94947-AV1838](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840314/) (SAMEA118840314) | — | **QC failure** | duplicate of SAMEA117818193 |  |
| [PRJEB94947-AV1844](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840309/) (SAMEA118840309) | — | **QC failure** | duplicate of SAMEA117818200 |  |
| [PRJEB94947-AV1845](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840315/) (SAMEA118840315) | — | **QC failure** | duplicate of SAMEA117818195 |  |
| [PRJEB94947-AV1846](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840320/) (SAMEA118840320) | — | **QC failure** | duplicate of SAMEA117818191 |  |
| [PRJEB94947-AV1848](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840319/) (SAMEA118840319) | — | **QC failure** | duplicate of SAMEA117818199 |  |
| [PRJEB94947-AV1849](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840307/) (SAMEA118840307) | — | **QC failure** | duplicate of SAMEA117818189 |  |
| [PRJEB94947-AV1852](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840317/) (SAMEA118840317) | — | **QC failure** | duplicate of SAMEA117818192 |  |
| [PRJEB94947-AV1853](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840312/) (SAMEA118840312) | — | **QC failure** | duplicate of SAMEA117818190 | [DEC14](decisions.md#dec14) |
| [PRJEB94947-DG_Ash](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840310/) (SAMEA118840310) | — | **QC failure** | duplicate of SAMEA117818201 |  |
| [PRJEB94947-DG_IOG](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840318/) (SAMEA118840318) | — | **QC failure** | duplicate of SAMEA117818198 |  |
| [PRJEB94947-WW_F](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840311/) (SAMEA118840311) | — | **QC failure** | duplicate of SAMEA117818197 | [DEC9](decisions.md#dec9) |
| [PRJEB94947-WW_M](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840313/) (SAMEA118840313) | — | **QC failure** | duplicate of SAMEA117818188 |  |

<details>
<summary>Samples in the default cohort (7)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Sample_12-AV1848](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818199/) (SAMEA117818199) | Scotland (Aberdeen) | pass |
| [Sample_13-AV1844](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818200/) (SAMEA117818200) | Scotland (Aberdeen) | pass |
| [Sample_2-AV1849](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818189/) (SAMEA117818189) | Scotland (Aberdeen) | pass |
| [Sample_5-AV1852](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818192/) (SAMEA117818192) | Scotland (Aberdeen) | pass |
| [Sample_6-AV1838](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818193/) (SAMEA117818193) | Scotland (Aberdeen) | pass |
| [Sample_7-AV1830](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818194/) (SAMEA117818194) | Scotland (Aberdeen) | pass |
| [Sample_9-AV1822](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818196/) (SAMEA117818196) | Scotland (Aberdeen) | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC6](decisions.md#dec6) | Were DG_Ash and DG_IOG wild-born (caught at Ashford and Isle of Grain, Kent) or bred at Coombeshead from stock of those places? | interim: captive (possible), type_basis judgement, notes captive facility and origin unknown: may be wild-born or captive-bred; location United Kingdom: England, Kent, Ashford and United Kingdom: England, Kent, Isle of Grain (record: wild origin of the animal or of its line); not default-cohort candidates. If the submitters confirm wild capture, both become wild with the same places and enter the candidate pool as the only English wild-origin animals (with a possible relationship check against each other: filtered KING -0.60) | 4 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 13 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **7 of 7** samples in the default cohort.

**Sample_3-AV1853** (SAMEA117818190) · pass with concern · outside the cohort  
flag: DNA quality concern (low-level reads carrying alleles otherwise seen only in the English animals). Check a contamination estimate from the BAM, or recompute heterozygosity and F without allele-imbalanced heterozygotes

**mArvAmp1** (SAMEA994740) · pass with notes · outside the cohort  
10x; genome sample; captive breeding programme; origin unknown: may be wild-born or captive-bred; DNA quality note: 10x linked-read library whose missing calls (missingness 0.16) fall mostly at homozygous sites, so its heterozygosity rate is inflated (filtered F -0.41) while its heterozygote count matches the other Wildwood animals, so compare heterozygosity within protocol; flag: anomalous pattern in QC review (missingness high for depth)

## Population structure

![PC1 (46%) separates the Aberdeen wild voles from the English captive stocks, matching the Scottish and English lineages; PC2 separates the Ashford-origin Coombeshead vole from the other English animals. Two Aberdeen siblings are projected (hollow); the PRJEB94947 duplicate copies are not plotted.](figures/pca.png)

PC1 (46%) separates the Aberdeen wild voles from the English captive stocks, matching the Scottish and English lineages; PC2 separates the Ashford-origin Coombeshead vole from the other English animals. Two Aberdeen siblings are projected (hollow); the PRJEB94947 duplicate copies are not plotted.

12 fitted, 2 projected, 15 not in the PCA. 64,978 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Each PRJEB94947 copy is the same genome as its PRJEB86998 copy (KING near 0.5); among the Aberdeen animals one sibship of three (AV1845, AV1846, AV1848) is pruned to one, and weaker second-degree ties are recorded but kept.](figures/relatedness.png)

Each PRJEB94947 copy is the same genome as its PRJEB86998 copy (KING near 0.5); among the Aberdeen animals one sibship of three (AV1845, AV1846, AV1848) is pruned to one, and weaker second-degree ties are recorded but kept.

406 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 14 measured samples are assigned to no population; their pairs are shown separately. 4 within-population pairs with KING below -0.5 are drawn at -0.5.

[406 of 406 possible pairs (TSV)](kinship.tsv) among 29 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![The Aberdeen animals look homozygous (filtered F about 0.43-0.56) only because F is measured against allele frequencies pooled with the divergent English animals; the genome individual's negative F comes from missing homozygous calls in its 10x library, not from extra heterozygotes.](figures/heterozygosity.png)

The Aberdeen animals look homozygous (filtered F about 0.43-0.56) only because F is measured against allele frequencies pooled with the divergent English animals; the genome individual's negative F comes from missing homozygous calls in its 10x library, not from extra heterozygotes.

29 of 29 samples have filtered estimates. Pipeline F is available for 29 of them.

## Populations

### Scotland (Aberdeen)

10 samples. The ten Aberdeen animals form one genetic cluster: filtered KING among them -0.20 to 0.21 (median -0.03 with Aberdeen frequencies) against -1.5 to -2.0 to every English animal (kinship/pairs_stats.tsv), and they separate from the English animals on PC1 of the report PCA. British water voles fall into a Scottish and an English/Welsh mtDNA clade from two colonisations [P2:Introduction]. Internal structure: AV1822 is the most differentiated Aberdeen animal, and six animals form an extended family ([DEC7](decisions.md#dec7), [DEC15](decisions.md#dec15)). Retained copies only; the PRJEB94947 copies are the same animals

### England (south-east captive stocks)

5 samples. The five English genomes (Wildwood Trust WW_M, WW_F and the genome individual; Coombeshead stock of Ashford and Isle of Grain, Kent, origin) are all far from Aberdeen (filtered KING -1.5 to -2.0) and nearer each other, the English and Welsh lineage to which all Wildwood captive voles belong [P2:Discussion]. Strong substructure: DG_Ash (Ashford) is distant from the rest (KING -0.5 to -0.65) and less heterozygous (filtered F 0.30), likely a small, separately founded line; captive origins limit how far this group stands for wild English water voles. Retained copies only

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
