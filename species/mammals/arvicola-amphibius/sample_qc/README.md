# *Arvicola amphibius* · Sample QC

Prepared by AI review agents on 2026-12-24 · **Reviewed by Tim on 2026-12-24** · [Provenance (JSON)](provenance.json)

**9 of 29** samples in the default cohort across 2 populations. **15 of 29** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **29** |  |
| Individual WGS of this species | **29** |  |
| Pass QC | **15** | −14 failed QC |
| Wild or possibly wild | **12** | −3 captive, bred line or unknown |
| Eligible for selection | **11** | −1 withheld (see below) |
| Default cohort | **9** | −2 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **9** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Scotland (Aberdeen) | 10 | 10 | 10 | 7 | 7 |
| England (south-east) | 5 | 5 | 2 | 2 | 2 |
| *Unassigned* | 14 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Sample_1-WW_M](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818188/) (SAMEA117818188) | England (south-east) | **Sample type** | type captive (possible) |  |
| [Sample_10-WW_F](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818197/) (SAMEA117818197) | England (south-east) | **Sample type** | type captive (possible) | [DEC9](decisions.md#dec9) |
| [mArvAmp1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA994740/) (SAMEA994740) | England (south-east) | **Sample type** | type captive (possible) | [DEC3](decisions.md#dec3), [DEC9](decisions.md#dec9), [DEC10](decisions.md#dec10) |
| [Sample_3-AV1853](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818190/) (SAMEA117818190) | Scotland (Aberdeen) | **DNA quality** | flag: DNA quality concern (low-level reads matching DG_IOG). Check for contamination in the BAM before reuse, especially for rare alleles or admixture | [DEC19](decisions.md#dec19) |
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
| [PRJEB94947-AV1853](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840312/) (SAMEA118840312) | — | **QC failure** | duplicate of SAMEA117818190 | [DEC19](decisions.md#dec19) |
| [PRJEB94947-DG_Ash](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840310/) (SAMEA118840310) | — | **QC failure** | duplicate of SAMEA117818201 |  |
| [PRJEB94947-DG_IOG](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840318/) (SAMEA118840318) | — | **QC failure** | duplicate of SAMEA117818198 |  |
| [PRJEB94947-WW_F](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840311/) (SAMEA118840311) | — | **QC failure** | duplicate of SAMEA117818197 | [DEC9](decisions.md#dec9) |
| [PRJEB94947-WW_M](https://www.ncbi.nlm.nih.gov/biosample/SAMEA118840313/) (SAMEA118840313) | — | **QC failure** | duplicate of SAMEA117818188 |  |

<details>
<summary>Samples in the default cohort (9)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Sample_11-DG_IOG](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818198/) (SAMEA117818198) | England (south-east) | pass |
| [Sample_14-DG_Ash](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818201/) (SAMEA117818201) | England (south-east) | pass |
| [Sample_12-AV1848](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818199/) (SAMEA117818199) | Scotland (Aberdeen) | pass |
| [Sample_13-AV1844](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818200/) (SAMEA117818200) | Scotland (Aberdeen) | pass |
| [Sample_2-AV1849](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818189/) (SAMEA117818189) | Scotland (Aberdeen) | pass |
| [Sample_5-AV1852](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818192/) (SAMEA117818192) | Scotland (Aberdeen) | pass |
| [Sample_6-AV1838](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818193/) (SAMEA117818193) | Scotland (Aberdeen) | pass |
| [Sample_7-AV1830](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818194/) (SAMEA117818194) | Scotland (Aberdeen) | pass |
| [Sample_9-AV1822](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117818196/) (SAMEA117818196) | Scotland (Aberdeen) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 13 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **9 of 9** samples in the default cohort.

**Sample_3-AV1853** (SAMEA117818190) · pass with concern · outside the cohort  
flag: DNA quality concern (low-level reads matching DG_IOG). Check for contamination in the BAM before reuse, especially for rare alleles or admixture

**mArvAmp1** (SAMEA994740) · pass with notes · outside the cohort  
10x; genome sample; captive breeding programme; origin unknown: may be wild-born or captive-bred; DNA quality note: 10x linked-read library whose missing calls (missingness 0.16) fall mostly at homozygous sites, so its heterozygosity rate is inflated (filtered F -0.41) while its heterozygote count matches the other Wildwood animals, so compare heterozygosity within protocol; flag: anomalous pattern in QC review (missingness high for depth)

## Population structure

![PC1 (46%) separates Aberdeen from the English animals. PC2 distinguishes DG_Ash from the Wildwood animals. Two Aberdeen siblings are projected (hollow). AV1853 and the PRJEB94947 duplicates are omitted.](figures/pca.png)

PC1 (46%) separates Aberdeen from the English animals. PC2 distinguishes DG_Ash from the Wildwood animals. Two Aberdeen siblings are projected (hollow). AV1853 and the PRJEB94947 duplicates are omitted.

12 fitted, 2 projected, 15 not in the PCA. 64,978 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Each PRJEB94947 copy is the same genome as its PRJEB86998 copy (KING near 0.5); among the Aberdeen animals one sibship of three (AV1845, AV1846, AV1848) is pruned to one, and weaker second-degree ties are recorded but kept.](figures/relatedness.png)

Each PRJEB94947 copy is the same genome as its PRJEB86998 copy (KING near 0.5); among the Aberdeen animals one sibship of three (AV1845, AV1846, AV1848) is pruned to one, and weaker second-degree ties are recorded but kept.

406 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 14 measured samples are assigned to no population; their pairs are shown separately. 4 within-population pairs with KING below -0.5 are drawn at -0.5.

[406 of 406 possible pairs (TSV)](kinship.tsv) among 29 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![High filtered F in Aberdeen reflects the pooled English and Scottish allele frequencies as well as individual homozygosity. The reference has a low call rate and a high fraction of heterozygotes among called sites. Interpret its 10x library separately.](figures/heterozygosity.png)

High filtered F in Aberdeen reflects the pooled English and Scottish allele frequencies as well as individual homozygosity. The reference has a low call rate and a high fraction of heterozygotes among called sites. Interpret its 10x library separately.

29 of 29 samples have filtered estimates. Pipeline F is available for 29 of them.

## Coombeshead

![Coombeshead](figures/coombeshead.png)

## Family

![Family](figures/family.png)

## Filtered hets

![Filtered hets](figures/filtered-hets.png)

## Matching reads

![Matching reads](figures/matching-reads.png)

## Populations

### Scotland (Aberdeen)

10 samples. The ten Aberdeen animals form one genetic cluster: filtered KING among them -0.20 to 0.21 (median -0.03 with Aberdeen frequencies) against -1.5 to -2.0 to every English animal (kinship/pairs_stats.tsv), and they separate from the English animals on PC1 of the report PCA. British water voles fall into a Scottish and an English/Welsh mtDNA clade from two colonisations [P2:Introduction]. Internal structure: AV1822 is the most differentiated Aberdeen animal, and six animals form an extended family ([DEC7](decisions.md#dec7), [DEC15](decisions.md#dec15)). Retained copies only; the PRJEB94947 copies are the same animals

### England (south-east)

5 samples. PC1 separates the five English genomes from Aberdeen, consistent with the broader Scottish versus English/Welsh split [P2:Introduction]. Wildwood animals and the two from Coombeshead are closer to each other than to Aberdeen. DG_Ash separates on PC2 and has long homozygous intervals. This broad ancestry group includes distinct sources and only two default representatives, both of uncertain birth history. Retained copies only ([DEC17](decisions.md#dec17), [DEC18](decisions.md#dec18)).

[Sample provenance, relatedness and DNA quality in European water voles](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
