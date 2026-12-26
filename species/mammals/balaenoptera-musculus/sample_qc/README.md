# *Balaenoptera musculus* · Sample QC

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Provenance (JSON)](provenance.json)

**20 of 22** samples in the default cohort across 3 populations. **22 of 22** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **22** |  |
| Individual WGS of this species | **22** |  |
| Pass QC | **22** |  |
| Wild or possibly wild | **22** |  |
| Eligible for selection | **20** | −2 withheld (see below) |
| Default cohort | **20** |  |
| Strict subset (also `dna_quality = pass`) | **17** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Eastern Pacific | 15 | 15 | 15 | 14 | 13 |
| Western Australia | 6 | 6 | 6 | 5 | 3 |
| North Atlantic | 1 | 1 | 1 | 1 | 1 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [mBalMus1 Blue whale tissue for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12287136/) (SAMN12287136) | Eastern Pacific | **Reference animal** | genome individual (mapped assembly animal) | [DEC2](decisions.md#dec2), [DEC4](decisions.md#dec4), [DEC9](decisions.md#dec9) |
| [23982](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171317/) (SAMN34171317) | Western Australia | **DNA quality** | flag: DNA quality concern (excess private C&gt;A/G&gt;T heterozygotes with skewed allele balance, raising filtered heterozygosity). Check read-orientation bias of these calls in the BAM, or remove private C&gt;A/G&gt;T calls, before heterozygosity, ROH or rare-variant analyses | [DEC5](decisions.md#dec5) |

<details>
<summary>Samples in the default cohort (20)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [11896](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171310/) (SAMN34171310) | Eastern Pacific | pass |
| [12001](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171311/) (SAMN34171311) | Eastern Pacific | pass |
| [12026](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171312/) (SAMN34171312) | Eastern Pacific | pass |
| [16166](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171313/) (SAMN34171313) | Eastern Pacific | pass |
| [16227](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171314/) (SAMN34171314) | Eastern Pacific | pass |
| [17958](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171315/) (SAMN34171315) | Eastern Pacific | pass |
| [17960](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171316/) (SAMN34171316) | Eastern Pacific | pass |
| [25437](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171319/) (SAMN34171319) | Eastern Pacific | pass |
| [25465](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171320/) (SAMN34171320) | Eastern Pacific | pass |
| [38139](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171323/) (SAMN34171323) | Eastern Pacific | pass |
| [49099](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171327/) (SAMN34171327) | Eastern Pacific | pass |
| [5810](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171308/) (SAMN34171308) | Eastern Pacific | pass with notes |
| [6165](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171309/) (SAMN34171309) | Eastern Pacific | pass |
| [66681](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171326/) (SAMN34171326) | Eastern Pacific | pass |
| [Bmu_8065](https://www.ncbi.nlm.nih.gov/biosample/SAMN07201754/) (SAMN07201754) | North Atlantic | pass |
| [23984](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171318/) (SAMN34171318) | Western Australia | pass with notes |
| [30013](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171321/) (SAMN34171321) | Western Australia | pass |
| [30014](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171322/) (SAMN34171322) | Western Australia | pass |
| [42274](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171324/) (SAMN34171324) | Western Australia | pass |
| [42284](https://www.ncbi.nlm.nih.gov/biosample/SAMN34171325/) (SAMN34171325) | Western Australia | pass with notes |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 17 pass · 4 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **17 of 20** samples in the default cohort.

**23982** (SAMN34171317) · pass with concern · outside the cohort  
flag: DNA quality concern (excess private C&gt;A/G&gt;T heterozygotes with skewed allele balance, raising filtered heterozygosity). Check read-orientation bias of these calls in the BAM, or remove private C&gt;A/G&gt;T calls, before heterozygosity, ROH or rare-variant analyses

**23984** (SAMN34171318) · pass with notes · in the default cohort  
DNA quality note: excess private C&gt;A/G&gt;T heterozygotes, mostly allele-imbalanced, of which standard filters remove about half, leaving filtered heterozygosity within the range of its population peers

**42284** (SAMN34171325) · pass with notes · in the default cohort  
DNA quality note: excess private C&gt;A/G&gt;T heterozygotes, mostly allele-imbalanced, of which standard filters remove about half, leaving filtered heterozygosity within the range of its population peers

**5810** (SAMN34171308) · pass with notes · in the default cohort  
DNA quality note: excess private C&gt;A/G&gt;T heterozygotes, mostly allele-imbalanced, of which standard filters remove about half, leaving filtered heterozygosity within the range of its population peers

**mBalMus1 Blue whale tissue for G10K-VGP reference genome** (SAMN12287136) · pass with notes · outside the cohort  
10x; genome sample; flag: DNA from cultured cells; flag: anomalous pattern in QC review (missingness high for depth); DNA quality note: apparent excess heterozygosity (filtered F -0.23) comes mainly from sites where the assembly carries the rarer allele, as expected for the reference individual, and raw calls show excess allele-imbalanced private heterozygotes of every substitution class with broader allele balance than short-insert peers, mostly removed by standard filters

## Sampling locations

![Biopsy positions of 18 whales from California to Peru and off Western Australia; the North Atlantic animal and the reference individual have no usable coordinates and one Western Australian animal has none published.](figures/map.png)

Biopsy positions of 18 whales from California to Peru and off Western Australia; the North Atlantic animal and the reference individual have no usable coordinates and one Western Australian animal has none published.

3 of 22 samples have no coordinates and are not shown (Eastern Pacific 1, North Atlantic 1, Western Australia 1). Marker size shows the number of samples at a site.

## Population structure

![Three populations: Western Australian pygmy blue whales split on PC1, the single North Atlantic whale on PC2/PC3; the Pacific animals form one cloud, with the three Peru/Ecuador biopsies at one edge.](figures/pca.png)

Three populations: Western Australian pygmy blue whales split on PC1, the single North Atlantic whale on PC2/PC3; the Pacific animals form one cloud, with the three Peru/Ecuador biopsies at one edge.

21 fitted, 0 projected, 1 not in the PCA. 61,094 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Filtered F is high for Western Australian whales because cohort allele frequencies are mostly Pacific; the reference individual is strongly negative by construction; SAMN34171317 sits below its Western Australian peers because of spurious private C&gt;A heterozygotes.](figures/heterozygosity.png)

Filtered F is high for Western Australian whales because cohort allele frequencies are mostly Pacific; the reference individual is strongly negative by construction; SAMN34171317 sits below its Western Australian peers because of spurious private C&gt;A heterozygotes.

22 of 22 samples have filtered estimates. Pipeline F is available for 22 of them.

## Depth and missingness

![Depth against missingness: all samples pass the fixed criteria; the reference individual (10x) has high missingness for its depth, which both reviewers flagged.](figures/qc.png)

Depth against missingness: all samples pass the fixed criteria; the reference individual (10x) has high missingness for its depth, which both reviewers flagged.

22 of 22 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![Filtered KING against IBS0: no close relatives; two Pacific pairs above background are recorded as distant relatives and cost no samples.](figures/relatedness.png)

Filtered KING against IBS0: no close relatives; two Pacific pairs above background are recorded as distant relatives and cost no samples.

231 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[231 of 231 possible pairs (TSV)](kinship.tsv) among 22 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Damage

![Damage](figures/damage.png)

## Pacific

![Pacific](figures/pacific.png)

## Populations

### Eastern Pacific

15 samples. P1 found the 14 North and equatorial Pacific biopsies and the reference individual ("another North Pacific individual") form one cluster (LEA K = 3, PCoA PC2) distinct from North Atlantic and Western Australian whales, with "no meaningful clusters" at higher K [P1:Results]. Our PCA agrees (all 15 at PC1 -0.10 to -0.15). Residual structure: the three southern-hemisphere biopsies off Peru and Ecuador (SAMN34171310-SAMN34171312) sit at one end of PC2/PC3 (each axis about 5% of variance, no larger than PC4, which follows two distant-relative pairs), so they may carry eastern South Pacific ancestry; P1 does not separate them and three animals cannot define a group, so they stay in this population.

### Western Australia

6 samples. Pygmy blue whales off Western Australia: P1 separates them from all northern whales at K = 2 and on PCoA PC1 (29.8%) and calls them "an already recognised subspecies" [P1:Results]. Our PCA PC1 (14%) separates exactly these six (0.38-0.39) from all others.

### North Atlantic

1 samples. The P2 cell-culture whale is treated as North Atlantic by two reanalyses: P3 "Atlantic blue whale reads" [P3:Results] and P4, whose phylogeny places it with North Atlantic blue whales, "all the NA blue whales were allied" [P4:Results]. P1 shows North Atlantic whales form a population distinct from the Pacific [P1:Results]. In our PCA it alone defines PC2 (0.77). Only one animal of this population is in the sheet.

[Sample notes for *Balaenoptera musculus*](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
