# *Poecile atricapillus* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**29 of 35** samples in the default cohort across 1 population. **35 of 35** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **35** |  |
| Individual WGS of this species | **35** |  |
| Pass QC | **35** |  |
| Wild or possibly wild | **35** |  |
| Eligible for selection | **33** | −2 withheld (see below) |
| Default cohort | **29** | −4 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **28** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Colorado Front Range (Boulder) | 32 | 32 | 32 | 28 | 28 |
| *Unassigned* | 3 | 3 | 3 | 1 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [2830_31836](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432703/) (SAMN31432703) | Colorado Front Range (Boulder) | **Relatedness** | Close relative of 2830_31820 (high confidence). 2830_31820 was kept (and 1 more kept relatives) | [DEC12](decisions.md#dec12), [DEC13](decisions.md#dec13) |
| [2830_31839](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432706/) (SAMN31432706) | Colorado Front Range (Boulder) | **Relatedness** | Close relative of 2830_31840 (high confidence). 2830_31840 was kept | [DEC12](decisions.md#dec12), [DEC13](decisions.md#dec13) |
| [2830_31841](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432708/) (SAMN31432708) | Colorado Front Range (Boulder) | **Relatedness** | Close relative of 2830_31840 (moderate confidence). 2830_31840 was kept | [DEC12](decisions.md#dec12), [DEC13](decisions.md#dec13) |
| [2830_31854](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432720/) (SAMN31432720) | Colorado Front Range (Boulder) | **Relatedness** | Close relative of 2830_31861 (high confidence). 2830_31861 was kept | [DEC12](decisions.md#dec12) |
| [10_Hybrid_2130_17976](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432734/) (SAMN31432734) | — | **Ancestry** | flag: hybrid between Poecile atricapillus and Poecile gambeli | [DEC7](decisions.md#dec7), [DEC9](decisions.md#dec9) |
| [2018_47](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432735/) (SAMN31432735) | — | **Ancestry** | flag: genetically divergent (another species or a highly structured population) | [DEC7](decisions.md#dec7), [DEC10](decisions.md#dec10) |

<details>
<summary>Samples in the default cohort (29)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [2830_31804](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432627/) (SAMN31432627) | Colorado Front Range (Boulder) | pass |
| [2830_31805](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432628/) (SAMN31432628) | Colorado Front Range (Boulder) | pass |
| [2830_31806](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432629/) (SAMN31432629) | Colorado Front Range (Boulder) | pass |
| [2830_31820](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432630/) (SAMN31432630) | Colorado Front Range (Boulder) | pass |
| [2830_31838](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432705/) (SAMN31432705) | Colorado Front Range (Boulder) | pass |
| [2830_31840](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432707/) (SAMN31432707) | Colorado Front Range (Boulder) | pass |
| [2830_31843](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432709/) (SAMN31432709) | Colorado Front Range (Boulder) | pass |
| [2830_31844](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432710/) (SAMN31432710) | Colorado Front Range (Boulder) | pass |
| [2830_31845](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432711/) (SAMN31432711) | Colorado Front Range (Boulder) | pass |
| [2830_31846](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432712/) (SAMN31432712) | Colorado Front Range (Boulder) | pass |
| [2830_31847](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432713/) (SAMN31432713) | Colorado Front Range (Boulder) | pass |
| [2830_31848](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432714/) (SAMN31432714) | Colorado Front Range (Boulder) | pass |
| [2830_31849](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432715/) (SAMN31432715) | Colorado Front Range (Boulder) | pass |
| [2830_31850](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432716/) (SAMN31432716) | Colorado Front Range (Boulder) | pass |
| [2830_31851](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432717/) (SAMN31432717) | Colorado Front Range (Boulder) | pass |
| [2830_31852](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432718/) (SAMN31432718) | Colorado Front Range (Boulder) | pass |
| [2830_31853](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432719/) (SAMN31432719) | Colorado Front Range (Boulder) | pass |
| [2830_31855](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432721/) (SAMN31432721) | Colorado Front Range (Boulder) | pass |
| [2830_31856](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432722/) (SAMN31432722) | Colorado Front Range (Boulder) | pass |
| [2830_31857](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432723/) (SAMN31432723) | Colorado Front Range (Boulder) | pass |
| [2830_31858](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432724/) (SAMN31432724) | Colorado Front Range (Boulder) | pass |
| [2830_31859](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432725/) (SAMN31432725) | Colorado Front Range (Boulder) | pass |
| [2830_31860](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432726/) (SAMN31432726) | Colorado Front Range (Boulder) | pass |
| [2830_31861](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432727/) (SAMN31432727) | Colorado Front Range (Boulder) | pass |
| [2830_31862](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432728/) (SAMN31432728) | Colorado Front Range (Boulder) | pass |
| [2830_31863](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432729/) (SAMN31432729) | Colorado Front Range (Boulder) | pass |
| [2830_31864](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432730/) (SAMN31432730) | Colorado Front Range (Boulder) | pass |
| [2830_31867](https://www.ncbi.nlm.nih.gov/biosample/SAMN31432733/) (SAMN31432733) | Colorado Front Range (Boulder) | pass |
| [OUT-0023](https://www.ncbi.nlm.nih.gov/biosample/SAMN12253993/) (SAMN12253993) | — | pass with notes |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 34 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **28 of 29** samples in the default cohort.

**OUT-0023** (SAMN12253993) · pass with notes · in the default cohort  
mate pair; DNA quality note: raw missingness higher than in the other birds (the only sample from a 3-kb mate-pair library on HiSeq 2500), with ordinary filtered call count, allele balance and substitution spectrum

## Sampling locations

![The Colorado birds come from Boulder (one town-level point for the 15 tabulated birds; the other 17 are placed in Boulder County without coordinates); the only eastern bird was collected at Ithaca, New York.](figures/map.png)

The Colorado birds come from Boulder (one town-level point for the 15 tabulated birds; the other 17 are placed in Boulder County without coordinates); the only eastern bird was collected at Ithaca, New York.

19 of 35 samples have no coordinates and are not shown (Boulder County hybridization study birds (P1) 19). Marker size shows the number of samples at a site.

## Population structure

![No population structure among the fitted birds: PC1 follows the 2830_31836 family and PC2 the 2830_31849-2830_31850 pair (about 4-5% of variance each); the New York bird falls among the Colorado birds at these common sites, and the projected hybrid and divergent bird sit at the centre because the fit uses black-capped polymorphisms.](figures/pca.png)

No population structure among the fitted birds: PC1 follows the 2830_31836 family and PC2 the 2830_31849-2830_31850 pair (about 4-5% of variance each); the New York bird falls among the Colorado birds at these common sites, and the projected hybrid and divergent bird sit at the centre because the fit uses black-capped polymorphisms.

29 fitted, 6 projected, 0 not in the PCA. 37,423 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![One Boulder family (a father, three daughters and a half-sibling or grandparent) and one parent-offspring pair stand out from an otherwise unrelated cohort; four birds are left out of the default subset.](figures/relatedness.png)

One Boulder family (a father, three daughters and a half-sibling or grandparent) and one parent-offspring pair stand out from an otherwise unrelated cohort; four birds are left out of the default subset.

595 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 3 measured samples are assigned to no population; their pairs are shown separately.

[595 of 595 possible pairs (TSV)](kinship.tsv) among 35 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![The hybrid has far more heterozygous calls than any black-capped bird and the divergent bird fewer; the New York bird is higher than the Colorado birds because of its own population variation; depth does not drive the pattern.](figures/heterozygosity.png)

The hybrid has far more heterozygous calls than any black-capped bird and the divergent bird fewer; the New York bird is higher than the Colorado birds because of its own population variation; depth does not drive the pattern.

35 of 35 samples have filtered estimates. Pipeline F is available for 35 of them.

## Populations

### Colorado Front Range (Boulder)

32 samples. The 32 birds of federal band series 2830-318xx form one genetic cluster (pipeline PCA: the first three axes separate only the divergent bird, the hybrid and the New York bird; in the report PCA the leading axes follow families, not geography; within-cluster filtered KING median -0.028) and come from one study area: 15 are listed by P3 as Boulder birds mist-netted in June-July 2018, which P3 uses as its single western black-capped reference population [P3:Supplementary Table S1], and the rest share the band series ([DEC6](decisions.md#dec6)). Residual structure: one family (2830_31836 and kin) shifts PC4. P3 found Colorado and New York black-capped chickadees "genetically very similar with mean whole genome F ST = 0.052" [P3:Discussion]; the single New York bird OUT-0023 is left unassigned rather than extrapolating a population from one bird. Not assigned: the hybrid SAMN31432734 and the genetically divergent SAMN31432735. Whether these birds carry mountain chickadee ancestry like the sympatric Boulder County birds of P1 (D1 abstract) could not be checked without P1

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
