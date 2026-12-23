# *Pogoniulus pusillus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**20 of 21** samples in the default cohort across 2 populations. **21 of 21** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **21** |  |
| Individual WGS of this species | **21** |  |
| Pass QC | **21** |  |
| Wild or possibly wild | **21** |  |
| Eligible for selection | **20** | −1 withheld (see below) |
| Default cohort | **20** |  |
| Strict subset (also `dna_quality = pass`) | **20** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Southern Africa (P. p. pusillus) | 10 | 10 | 10 | 10 | 10 |
| East Africa (P. p. affinis-uropygialis) | 10 | 10 | 10 | 10 | 10 |
| *Unassigned* | 1 | 1 | 1 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [bPogPus1_blood](https://www.ncbi.nlm.nih.gov/biosample/SAMN15098508/) (SAMN15098508) | — | **Reference animal** | genome individual (mapped assembly animal) | [DEC2](decisions.md#dec2), [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4) |

<details>
<summary>Samples in the default cohort (20)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [AS32044_affinis](https://www.ncbi.nlm.nih.gov/biosample/SAMN47555414/) (SAMN47555414) | East Africa (P. p. affinis-uropygialis) | pass |
| [AS32046_uropygialis](https://www.ncbi.nlm.nih.gov/biosample/SAMN47555415/) (SAMN47555415) | East Africa (P. p. affinis-uropygialis) | pass |
| [AS32086_uropygialis](https://www.ncbi.nlm.nih.gov/biosample/SAMN47555420/) (SAMN47555420) | East Africa (P. p. affinis-uropygialis) | pass |
| [AS32088_uropygialis](https://www.ncbi.nlm.nih.gov/biosample/SAMN47555421/) (SAMN47555421) | East Africa (P. p. affinis-uropygialis) | pass |
| [AS32089_uropygialis](https://www.ncbi.nlm.nih.gov/biosample/SAMN47555422/) (SAMN47555422) | East Africa (P. p. affinis-uropygialis) | pass |
| [AS63208_affinis_127](https://www.ncbi.nlm.nih.gov/biosample/SAMN47449872/) (SAMN47449872) | East Africa (P. p. affinis-uropygialis) | pass |
| [AS63245_affinis](https://www.ncbi.nlm.nih.gov/biosample/SAMN47555426/) (SAMN47555426) | East Africa (P. p. affinis-uropygialis) | pass |
| [AS63271_affinis](https://www.ncbi.nlm.nih.gov/biosample/SAMN47555428/) (SAMN47555428) | East Africa (P. p. affinis-uropygialis) | pass |
| [K38705_affinis](https://www.ncbi.nlm.nih.gov/biosample/SAMN47555433/) (SAMN47555433) | East Africa (P. p. affinis-uropygialis) | pass |
| [t132482_affinis](https://www.ncbi.nlm.nih.gov/biosample/SAMN47555438/) (SAMN47555438) | East Africa (P. p. affinis-uropygialis) | pass |
| [AR93139](https://www.ncbi.nlm.nih.gov/biosample/SAMN35984648/) (SAMN35984648) | Southern Africa (P. p. pusillus) | pass |
| [AS53181](https://www.ncbi.nlm.nih.gov/biosample/SAMN35984735/) (SAMN35984735) | Southern Africa (P. p. pusillus) | pass |
| [AS53184](https://www.ncbi.nlm.nih.gov/biosample/SAMN35984736/) (SAMN35984736) | Southern Africa (P. p. pusillus) | pass |
| [AS53282](https://www.ncbi.nlm.nih.gov/biosample/SAMN35984767/) (SAMN35984767) | Southern Africa (P. p. pusillus) | pass |
| [AS53286](https://www.ncbi.nlm.nih.gov/biosample/SAMN35984768/) (SAMN35984768) | Southern Africa (P. p. pusillus) | pass |
| [AS53287](https://www.ncbi.nlm.nih.gov/biosample/SAMN35984769/) (SAMN35984769) | Southern Africa (P. p. pusillus) | pass |
| [AS53288](https://www.ncbi.nlm.nih.gov/biosample/SAMN35984770/) (SAMN35984770) | Southern Africa (P. p. pusillus) | pass |
| [DCK1](https://www.ncbi.nlm.nih.gov/biosample/SAMN35984772/) (SAMN35984772) | Southern Africa (P. p. pusillus) | pass |
| [R14tink](https://www.ncbi.nlm.nih.gov/biosample/SAMN35984779/) (SAMN35984779) | Southern Africa (P. p. pusillus) | pass |
| [R19tink](https://www.ncbi.nlm.nih.gov/biosample/SAMN35984780/) (SAMN35984780) | Southern Africa (P. p. pusillus) | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC5](decisions.md#dec5) | Should the East African P. p. affinis and uropygialis birds share the default cohort with southern P. p. pusillus, given their deep genetic split and P2's remark that species limits may not follow the two-species taxonomy? | interim: yes. No other-species assignment (no independent identification: records, P2 and NCBI Taxonomy name them P. pusillus subspecies) and no divergent flag (the split matches documented subspecies, not genetics alone). Both lineages stay eligible and are separate populations. A human should confirm the taxonomic scope; flagging them would remove these ten from the default cohort. | 10 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 20 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **20 of 20** samples in the default cohort.

**bPogPus1_blood** (SAMN15098508) · pass with notes · outside the cohort  
10x; genome sample; flag: hybrid between Pogoniulus pusillus and Pogoniulus chrysoconus; DNA quality note: about a fifth of genotypes are uncalled although the reads show only the reference allele (GQ 0), so heterozygosity among called genotypes is inflated (0.185 against 0.147 with those sites as homozygous reference); flag: anomalous pattern in QC review (missingness high for depth)

## Sampling locations

![Sampling sites: southern P. p. pusillus in KwaZulu-Natal and Eswatini (genome sample at Mlawula, in the contact zone) and East African P. p. affinis-uropygialis from Ethiopia to Tanzania; t132482 (Marsabit) has no coordinates.](figures/map.png)

Sampling sites: southern P. p. pusillus in KwaZulu-Natal and Eswatini (genome sample at Mlawula, in the contact zone) and East African P. p. affinis-uropygialis from Ethiopia to Tanzania; t132482 (Marsabit) has no coordinates.

1 of 21 samples have no coordinates and are not shown (East Africa (P. p. affinis-uropygialis) 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 splits southern pusillus from East African affinis-uropygialis; PC2 separates the Ethiopian uropygialis. The hollow genome sample is projected as a flagged hybrid.](figures/pca.png)

PC1 splits southern pusillus from East African affinis-uropygialis; PC2 separates the Ethiopian uropygialis. The hollow genome sample is projected as a flagged hybrid.

20 fitted, 1 projected, 0 not in the PCA. 54,014 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Filtered F against depth: KwaZulu-Natal birds are the least heterozygous and Big Bend birds about twice as heterozygous; the genome sample is low because of hybrid ancestry and uncalled reference genotypes. F uses pooled-cohort frequencies, so the north-south split raises every value.](figures/heterozygosity.png)

Filtered F against depth: KwaZulu-Natal birds are the least heterozygous and Big Bend birds about twice as heterozygous; the genome sample is low because of hybrid ancestry and uncalled reference genotypes. F uses pooled-cohort frequencies, so the north-south split raises every value.

21 of 21 samples have filtered estimates. Pipeline F is available for 21 of them.

## Depth and missingness

![Depth against missingness: every sample passes the fixed criteria; the 10x genome sample has about 21% missing genotypes despite 56x depth (uncalled reference-only sites).](figures/qc.png)

Depth against missingness: every sample passes the fixed criteria; the 10x genome sample has about 21% missing genotypes despite 56x depth (uncalled reference-only sites).

21 of 21 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Southern Africa (P. p. pusillus)

10 samples. Allopatric red-fronted tinkerbirds of the nominate subspecies from KwaZulu-Natal and lowland Eswatini [P1:Table S16]; P2 recovers P. p. pusillus as one of four main lineages [P2:Results]. One cluster on PC1 of the report PCA, with IBS0 about 0.01-0.02 within and 0.18-0.25 to East African birds (kinship/pairs_stats.tsv). Residual structure: the four Big Bend birds (Eswatini, about 95-108 km from the extoni contact zone) are about twice as heterozygous as the six KwaZulu-Natal birds (filtered heterozygote rate 0.126-0.129 against 0.061-0.075) and P2 gives them pusillus ancestry Q 0.984-0.992 against 0.99999 for the KwaZulu-Natal birds [P2:Appendix 1, Samples_metadata_SA], so they may carry a little extoni ancestry; they are kept with KwaZulu-Natal because the two separate only on PC4 (3.9% of variance) with between-group filtered KING median -0.44 and IBS0 0.024, less than the affinis-uropygialis difference (-0.56, 0.055) and far below the north-south split (-3.5, 0.225), and P1 treats both as allopatric pusillus. The hybrid genome sample from the contact zone is left unassigned.

### East Africa (P. p. affinis-uropygialis)

10 samples. P2 finds "P. p. affinis (with P. p. uropygialis nested within)" as one of four main lineages, deeply separated from southern P. p. pusillus, and merges uropygialis with affinis for its analyses [P2:Results]. In our data these ten form the other PC1 cluster. Internal structure: the four Ethiopian uropygialis separate on PC2 (P2: monophyletic "and separated by relatively long branches" [P2:Results]); the Kenyan K38705 (Watamu) and t132482 (Marsabit) are the most differentiated pair (filtered KING -0.25); AS32044 (Dolo Mena, affinis) lies between affinis and uropygialis. These are not split further: affinis-uropygialis pairs have filtered KING median -0.56 and IBS0 0.055 against -3.5 and 0.225 across the north-south split, the subgroups hold one to four birds, AS32044 is intermediate on PC2, and P2 treats them as one lineage. P2 notes species limits may not match the two-species taxonomy (open decision [DEC5](decisions.md#dec5)).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
