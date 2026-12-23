# *Hyperoodon ampullatus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**28 of 35** samples in the default cohort across 3 populations. **30 of 35** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **35** |  |
| Individual WGS of this species | **35** |  |
| Pass QC | **30** | −5 failed QC |
| Wild or possibly wild | **30** |  |
| Eligible for selection | **28** | −2 withheld (see below) |
| Default cohort | **28** |  |
| Strict subset (also `dna_quality = pass`) | **28** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Scotian Shelf | 9 | 9 | 9 | 7 | 7 |
| western North Atlantic | 19 | 15 | 15 | 15 | 15 |
| Jan Mayen | 7 | 6 | 6 | 6 | 6 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Ha14-01-711-503](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138188/) (SAMN26138188) | Jan Mayen | **QC failure** | duplicate of SAMN26138192 | [DEC8](decisions.md#dec8) |
| [BKW0485](https://www.ncbi.nlm.nih.gov/biosample/SAMN26263697/) (SAMN26263697) | Scotian Shelf | **DNA quality** | flag: DNA quality concern (excess heterozygous calls, many private, allele-imbalanced and transversion-rich, in the only linked-read library). Check heterozygosity and PCA position after re-calling with linked-read barcodes trimmed, against the NovaSeq samples | [DEC3](decisions.md#dec3), [DEC12](decisions.md#dec12) |
| [NBW1908-711-504](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138209/) (SAMN26138209) | Scotian Shelf | **Reference animal** | genome individual (mapped assembly animal) | [DEC13](decisions.md#dec13) |
| [Hyam-2016-06-pooled](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138166/) (SAMN26138166) | western North Atlantic | **QC failure** | duplicate of SAMN26138173 | [DEC4](decisions.md#dec4), [DEC7](decisions.md#dec7) |
| [NBW-2016-05-715-506](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138172/) (SAMN26138172) | western North Atlantic | **QC failure** | QC fail: depth below 5× (2.4×) |  |
| [NBW-2017-2-705-505](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138184/) (SAMN26138184) | western North Atlantic | **QC failure** | QC fail: widespread excess heterozygosity with allele-balance distortion | [DEC11](decisions.md#dec11) |
| [NBW-2019-B3-716-504](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138207/) (SAMN26138207) | western North Atlantic | **QC failure** | duplicate of SAMN26138195 | [DEC9](decisions.md#dec9) |

<details>
<summary>Samples in the default cohort (28)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Ha14-03-717-504](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138189/) (SAMN26138189) | Jan Mayen | pass |
| [Ha14-06-716-502-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138210/) (SAMN26138210) | Jan Mayen | pass |
| [Ha14-07-718-502](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138192/) (SAMN26138192) | Jan Mayen | pass |
| [Ha14-08-710-503](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138193/) (SAMN26138193) | Jan Mayen | pass |
| [Ha14-13-716-505](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138199/) (SAMN26138199) | Jan Mayen | pass |
| [Ha14-18-717-505](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138201/) (SAMN26138201) | Jan Mayen | pass |
| [NBW-2016-09](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138174/) (SAMN26138174) | Scotian Shelf | pass |
| [NBW-2016-10-706-505](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138175/) (SAMN26138175) | Scotian Shelf | pass |
| [NBW-2016-11](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138176/) (SAMN26138176) | Scotian Shelf | pass |
| [NBW-2016-13-707-505](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138178/) (SAMN26138178) | Scotian Shelf | pass |
| [NBW19-03-712-504](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138208/) (SAMN26138208) | Scotian Shelf | pass |
| [NBW1904-718-503](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138197/) (SAMN26138197) | Scotian Shelf | pass |
| [NBW1906-710-504](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138198/) (SAMN26138198) | Scotian Shelf | pass |
| [HamLB03-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138163/) (SAMN26138163) | western North Atlantic | pass |
| [HamLB03-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138164/) (SAMN26138164) | western North Atlantic | pass |
| [HamLB03-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138165/) (SAMN26138165) | western North Atlantic | pass |
| [NBW-13-702-507](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138168/) (SAMN26138168) | western North Atlantic | pass |
| [NBW-15-708-507](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138169/) (SAMN26138169) | western North Atlantic | pass |
| [NBW-16-705-509](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138170/) (SAMN26138170) | western North Atlantic | pass |
| [NBW-2016-02-706-509](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138171/) (SAMN26138171) | western North Atlantic | pass |
| [NBW-2016-06](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138173/) (SAMN26138173) | western North Atlantic | pass |
| [NBW-2017-03](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138182/) (SAMN26138182) | western North Atlantic | pass |
| [NBW-2019-B10-718-504](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138194/) (SAMN26138194) | western North Atlantic | pass |
| [NBW-2019-B11-718-505](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138195/) (SAMN26138195) | western North Atlantic | pass |
| [NBW-2019-B13-711-505](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138202/) (SAMN26138202) | western North Atlantic | pass |
| [NBW-2019-B14-712-505](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138203/) (SAMN26138203) | western North Atlantic | pass |
| [NBW-2019-B16-717-503](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138205/) (SAMN26138205) | western North Atlantic | pass |
| [NBW-2019-B17-716-503](https://www.ncbi.nlm.nih.gov/biosample/SAMN26138206/) (SAMN26138206) | western North Atlantic | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 29 pass · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **28 of 28** samples in the default cohort.

**BKW0485** (SAMN26263697) · pass with concern · outside the cohort  
10x; flag: PCA outlier; flag: DNA quality concern (excess heterozygous calls, many private, allele-imbalanced and transversion-rich, in the only linked-read library). Check heterozygosity and PCA position after re-calling with linked-read barcodes trimmed, against the NovaSeq samples

## Sampling locations

![Biopsy positions of the free-ranging whales in the five sampling regions; the three populations follow de Greef et al. 2022.](figures/map.png)

Biopsy positions of the free-ranging whales in the five sampling regions; the three populations follow de Greef et al. 2022.

Marker size shows the number of samples at a site.

## Population structure

![PC1 (4.8% of variance) sets the Scotian Shelf apart and PC2 (4.3%) separates Jan Mayen from the western North Atlantic, the three subgroups de Greef et al. found; structure is weak. The 10x sample and failures are not fitted.](figures/pca.png)

PC1 (4.8% of variance) sets the Scotian Shelf apart and PC2 (4.3%) separates Jan Mayen from the western North Atlantic, the three subgroups de Greef et al. found; structure is weak. The 10x sample and failures are not fitted.

29 fitted, 0 projected, 6 not in the PCA. 19,561 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Two samples stand apart in filtered F: the failed NBW-2017-2 (F −0.61, distorted genotypes) and the 10x linked-read whale BKW0485 (F −0.15, pass with concern); the rest sit between −0.08 and 0.15 whatever their depth.](figures/heterozygosity.png)

Two samples stand apart in filtered F: the failed NBW-2017-2 (F −0.61, distorted genotypes) and the 10x linked-read whale BKW0485 (F −0.15, pass with concern); the rest sit between −0.08 and 0.15 whatever their depth.

34 of 35 samples have filtered estimates. Pipeline F is available for 34 of them.

## Kinship

![The three documented replicate pairs read KING 0.46-0.48 with no opposite homozygotes (one copy of each is dropped); the only other elevated pair is a second-degree Scotian Shelf tie (KING 0.13), kept in the default cohort.](figures/relatedness.png)

The three documented replicate pairs read KING 0.46-0.48 with no opposite homozygotes (one copy of each is dropped); the only other elevated pair is a second-degree Scotian Shelf tie (KING 0.13), kept in the default cohort.

561 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[561 of 595 possible pairs (TSV)](kinship.tsv) among 35 samples were measured. 34 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Scotian Shelf

9 samples. P1 identifies the Scotian Shelf as the most distinct of three genetic subgroups: "The first two principal axes ... distinguished individuals in the Scotian Shelf region as a separate group" and sNMF K = 2 "supported the Scotian Shelf as a separate ancestral genetic source" [P1:3.3 Population structure], with its own steeper recent decline and more inbreeding [P1:3.4 Demographic history] [P1:3.5 Inbreeding]. Membership by sampling region [P1:Table S2]; BKW0485 [P1:2.1 Reference genome] and the duplicate and removed animals are extrapolated by region. The report PCA agrees: PC1 (4.8%) separates five Scotian Shelf whales, with the three 2019 whales nearer the centre. Differentiation is weak (FST 0.002-0.020 overall).

### western North Atlantic

19 samples. P1 groups the Canadian Arctic, Labrador and Newfoundland as the western North Atlantic subgroup: "the identification of at least three northern bottlenose whale genetic subpopulations: the Scotian Shelf, western North Atlantic, and Jan Mayen" [P1:4 Discussion]; individuals from these areas "show some overlap in the top three PCs" with possible subtle structure between the Canadian Arctic and Newfoundland [P1:3.3 Population structure]. Membership by sampling region [P1:Table S2]. The report PCA places them together on the positive side of PC2. Isolation by distance runs through the range; residual latitudinal structure inside this group may matter for fine-scale work.

### Jan Mayen

7 samples. P1: "The third principal axis ... differentiated individuals in Jan Mayen from those in the Canadian Arctic, Labrador, and Newfoundland" and sNMF K = 3 "additionally supported Jan Mayen as a genetic source" [P1:3.3 Population structure]. Membership by sampling region [P1:Table S2]. The report PCA separates the Jan Mayen whales on the negative side of PC2 (4.3%).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
