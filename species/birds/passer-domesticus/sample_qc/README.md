# *Passer domesticus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**25 of 27** samples in the default cohort across 2 populations. **27 of 27** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **27** |  |
| Individual WGS of this species | **27** |  |
| Pass QC | **27** |  |
| Wild or possibly wild | **27** |  |
| Eligible for selection | **26** | −1 withheld (see below) |
| Default cohort | **25** | −1 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **23** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| European house sparrow | 17 | 17 | 17 | 16 | 14 |
| Bactrianus sparrow | 10 | 10 | 10 | 9 | 9 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [KAZ14014](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785095/) (SAMEA4785095) | Bactrianus sparrow | **DNA quality** | flag: DNA quality concern (allele-balance shift and excess other-allele reads at homozygous calls). Check read-level allele counts in the BAM against the other Chokpak birds | [DEC11](decisions.md#dec11) |
| [8N73248](https://www.ncbi.nlm.nih.gov/biosample/SAMN06619700/) (SAMN06619700) | European house sparrow | **Relatedness** | Close relative of 8M31651 (high confidence). 8M31651 was kept | [DEC8](decisions.md#dec8), [DEC9](decisions.md#dec9) |

<details>
<summary>Samples in the default cohort (25)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [KAZ14005](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785093/) (SAMEA4785093) | Bactrianus sparrow | pass |
| [KAZ14019](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785098/) (SAMEA4785098) | Bactrianus sparrow | pass |
| [KAZ14022](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785101/) (SAMEA4785101) | Bactrianus sparrow | pass |
| [Pdomesticus_10_Golestan_109](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785112/) (SAMEA4785112) | Bactrianus sparrow | pass |
| [Pdomesticus_2_Kardeh_1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785113/) (SAMEA4785113) | Bactrianus sparrow | pass |
| [Pdomesticus_3_Kardeh_2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785114/) (SAMEA4785114) | Bactrianus sparrow | pass |
| [Pdomesticus_4_Kardeh_4](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785115/) (SAMEA4785115) | Bactrianus sparrow | pass |
| [Pdomesticus_8_Golestan_104](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785119/) (SAMEA4785119) | Bactrianus sparrow | pass |
| [Pdomesticus_9_Golestan_105](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785120/) (SAMEA4785120) | Bactrianus sparrow | pass |
| [8887266](https://www.ncbi.nlm.nih.gov/biosample/SAMN02929199/) (SAMN02929199) | European house sparrow | pass with notes |
| [8L19786](https://www.ncbi.nlm.nih.gov/biosample/SAMN06619692/) (SAMN06619692) | European house sparrow | pass |
| [8L64869](https://www.ncbi.nlm.nih.gov/biosample/SAMN06619693/) (SAMN06619693) | European house sparrow | pass |
| [8M31651](https://www.ncbi.nlm.nih.gov/biosample/SAMN06619695/) (SAMN06619695) | European house sparrow | pass |
| [8M71932](https://www.ncbi.nlm.nih.gov/biosample/SAMN06619696/) (SAMN06619696) | European house sparrow | pass |
| [8N73604](https://www.ncbi.nlm.nih.gov/biosample/SAMN06619701/) (SAMN06619701) | European house sparrow | pass |
| [FR041](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785080/) (SAMEA4785080) | European house sparrow | pass |
| [FR044](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785081/) (SAMEA4785081) | European house sparrow | pass |
| [FR046](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785082/) (SAMEA4785082) | European house sparrow | pass |
| [FR048](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785083/) (SAMEA4785083) | European house sparrow | pass |
| [FR049](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785084/) (SAMEA4785084) | European house sparrow | pass |
| [FR050](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785085/) (SAMEA4785085) | European house sparrow | pass |
| [FR061](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785087/) (SAMEA4785087) | European house sparrow | pass |
| [FR063](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785088/) (SAMEA4785088) | European house sparrow | pass |
| [FR064](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785089/) (SAMEA4785089) | European house sparrow | pass with notes |
| [PO250](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4785111/) (SAMEA4785111) | European house sparrow | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 24 pass · 2 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **23 of 25** samples in the default cohort.

**8887266** (SAMN02929199) · pass with notes · in the default cohort  
mate pair; inbred individual (pedigree F = 0.3125); reference individual of the earlier house sparrow assembly of Elgvin et al. 2017, not of the mapped assembly; DNA quality note: mate-pair-only data with 49% duplicates and median genotype depth 7. Allele balance at the few deeper heterozygotes is skewed, but other-allele reads at homozygous calls are ordinary and the heterozygosity deficit matches the pedigree inbreeding

**FR064** (SAMEA4785089) · pass with notes · in the default cohort  
DNA quality note: more other-allele reads at homozygous reference calls than other Sales birds. Heterozygosity, allele balance and relatedness ordinary

**KAZ14014** (SAMEA4785095) · pass with concern · outside the cohort  
recorded subspecies: bactrianus; flag: DNA quality concern (allele-balance shift and excess other-allele reads at homozygous calls). Check read-level allele counts in the BAM against the other Chokpak birds

## Sampling locations

![Sampling sites from the papers: European house sparrows in France and Norway, Bactrianus sparrows in Kazakhstan and Iran (site points, not capture points).](figures/map.png)

Sampling sites from the papers: European house sparrows in France and Norway, Bactrianus sparrows in Kazakhstan and Iran (site points, not capture points).

Marker size shows the number of samples at a site.

## Population structure

![PC1 separates Bactrianus from European house sparrows; PC2 spreads the Norwegian island birds from the French birds with the Oslo bird between; PC3 is driven by the inbred 8887266. 8M31651 is projected (parent–offspring pair with 8N73248) and KAZ14014 is left out (DNA quality concern).](figures/pca.png)

PC1 separates Bactrianus from European house sparrows; PC2 spreads the Norwegian island birds from the French birds with the Oslo bird between; PC3 is driven by the inbred 8887266. 8M31651 is projected (parent–offspring pair with 8N73248) and KAZ14014 is left out (DNA quality concern).

25 fitted, 1 projected, 1 not in the PCA. 41,496 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![One parent–offspring-like pair (8M31651–8N73248, KING 0.23, almost no opposite homozygotes) stands far above background, so 8N73248 leaves the default set; the inbred, shallow 8887266 sits far left because KING-robust penalises low heterozygosity.](figures/relatedness.png)

One parent–offspring-like pair (8M31651–8N73248, KING 0.23, almost no opposite homozygotes) stands far above background, so 8N73248 leaves the default set; the inbred, shallow 8887266 sits far left because KING-robust penalises low heterozygosity.

351 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[351 of 351 possible pairs (TSV)](kinship.tsv) among 27 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F against depth: Norwegian island birds, and most of all the pedigree-inbred 8887266, are less heterozygous; Bactrianus birds sit below zero against a house-dominated allele-frequency background, KAZ14014 lowest. Pipeline F shown for comparison.](figures/heterozygosity.png)

Filtered F against depth: Norwegian island birds, and most of all the pedigree-inbred 8887266, are less heterozygous; Bactrianus birds sit below zero against a house-dominated allele-frequency background, KAZ14014 lowest. Pipeline F shown for comparison.

27 of 27 samples have filtered estimates. Pipeline F is available for 27 of them.

## Populations

### European house sparrow

17 samples. Commensal P. domesticus from France (Sales) and Norway (Oslo and northern island populations). The source treats them as European house populations differing only slightly, with less Spanish sparrow ancestry in Norway than France [P2:Discussion]. In the report PCA, PC1 (11.6%) separates them from Bactrianus; PC2 (5.3%) spreads the Norwegian island birds away from the French birds with the Oslo bird between, a gradient with island drift (higher filtered F in the island birds) rather than evidence of a separate demographic history, and the inbred 8887266 alone drives PC3. Residual structure between France and the Norwegian islands, and among islands, matters for analyses; [DEC14](decisions.md#dec14).

### Bactrianus sparrow

10 samples. P. d. bactrianus, a migratory, non-commensal house sparrow subspecies [P2:Introduction] that forms a cluster separate from European house sparrows in the source PCA and ADMIXTURE [P2:Results], with limited interbreeding where it meets house sparrows in Kazakhstan and divergence dated to about 11 kya [P2:Discussion] [BP(PRJEB27649)]. PC1 of the report PCA separates all fitted Bactrianus birds from house sparrows; the Chokpak (Kazakhstan) and Iranian birds form one cluster (between-site filtered KING similar to within-site), so they are kept together; [DEC14](decisions.md#dec14).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
