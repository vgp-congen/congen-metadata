# *Aquila chrysaetos* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Provenance (JSON)](provenance.json)

**17 of 18** samples in the default cohort across 3 populations. **17 of 18** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **18** |  |
| Individual WGS of this species | **18** |  |
| Pass QC | **17** | −1 failed QC |
| Wild or possibly wild | **17** |  |
| Eligible for selection | **17** |  |
| Default cohort | **17** |  |
| Strict subset (also `dna_quality = pass`) | **16** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Scotland | 6 | 5 | 5 | 5 | 5 |
| Central/South Europe | 10 | 10 | 10 | 10 | 10 |
| Northern Europe | 2 | 2 | 2 | 2 | 1 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [bAquChr1](https://www.ncbi.nlm.nih.gov/biosample/SAMEA994725/) (SAMEA994725) | Scotland | **QC failure** | QC fail: excess allele-imbalanced heterozygous calls (transversion-rich, all autosomes) | [DEC2](decisions.md#dec2), [DEC3](decisions.md#dec3), [DEC5](decisions.md#dec5) |

<details>
<summary>Samples in the default cohort (17)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [BE10](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454448/) (SAMD00454448) | Central/South Europe | pass |
| [BE13](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454449/) (SAMD00454449) | Central/South Europe | pass |
| [BE9](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454447/) (SAMD00454447) | Central/South Europe | pass |
| [FR2](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454452/) (SAMD00454452) | Central/South Europe | pass |
| [GR43](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454454/) (SAMD00454454) | Central/South Europe | pass |
| [GR44](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454455/) (SAMD00454455) | Central/South Europe | pass |
| [I-130](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454456/) (SAMD00454456) | Central/South Europe | pass |
| [SG6](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454459/) (SAMD00454459) | Central/South Europe | pass |
| [SZ1](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454460/) (SAMD00454460) | Central/South Europe | pass |
| [TI4](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454461/) (SAMD00454461) | Central/South Europe | pass |
| [L11](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454457/) (SAMD00454457) | Northern Europe | pass with notes |
| [N-62](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454458/) (SAMD00454458) | Northern Europe | pass |
| [060516-01](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454443/) (SAMD00454443) | Scotland | pass |
| [B29](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454446/) (SAMD00454446) | Scotland | pass |
| [C17](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454450/) (SAMD00454450) | Scotland | pass |
| [C19](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454451/) (SAMD00454451) | Scotland | pass |
| [GE083-19](https://www.ncbi.nlm.nih.gov/biosample/SAMD00454453/) (SAMD00454453) | Scotland | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 16 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **16 of 17** samples in the default cohort.

**L11** (SAMD00454457) · pass with notes · in the default cohort  
recorded subspecies: chrysaetos; DNA quality note: excess imbalanced private heterozygotes, especially C&gt;A and G&gt;T. Some persist after filtering. Use caution for rare variants, mutation spectra and individual diversity.

## Population structure

![Scottish and continental birds separate on PC1; the Norwegian and Latvian birds (Northern Europe) pull out PC2 together and separate from each other on PC4 (not shown); PC3 reflects GR44's high homozygosity. The 17-bird default subset spans three populations.](figures/pca.png)

Scottish and continental birds separate on PC1; the Norwegian and Latvian birds (Northern Europe) pull out PC2 together and separate from each other on PC4 (not shown); PC3 reflects GR44's high homozygosity. The 17-bird default subset spans three populations.

17 fitted, 0 projected, 1 not in the PCA. 55,394 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![Scottish birds and GR44 carry markedly less heterozygosity than continental birds; the reference bird's low F reflects excess allele-imbalanced heterozygous calls, and it fails QC.](figures/heterozygosity.png)

Scottish birds and GR44 carry markedly less heterozygosity than continental birds; the reference bird's low F reflects excess allele-imbalanced heterozygous calls, and it fails QC.

18 of 18 samples have filtered estimates. Pipeline F is available for 18 of them.

## Depth and missingness

![Only the reference bird (10x linked reads) stands apart on missingness; all others are ordinary 11-20x resequencing.](figures/qc.png)

Only the reference bird (10x linked reads) stands apart on missingness; all others are ordinary 11-20x resequencing.

18 of 18 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![One close pair, C17 with the reference bird; every other pair is population background, so no passing bird is left out for relatedness.](figures/relatedness.png)

One close pair, C17 with the reference bird; every other pair is population background, so no passing bird is left out for relatedness.

153 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[153 of 153 possible pairs (TSV)](kinship.tsv) among 18 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Eagle bam

![Eagle bam](figures/eagle-bam.png)

## Gr44 windows

![Gr44 windows](figures/gr44-windows.png)

## L11 continental

![L11 continental](figures/l11-continental.png)

## Reference c17

![Reference c17](figures/reference-c17.png)

## Populations

### Scotland

6 samples. Direct: P1 assigns the five Scottish DDBJ birds to its Scotland cluster (PCA, NGSadmix K = 5 and trees) [P2:Results, lines 236-251]. Extrapolated: the reference bird (SAMEA994725), not analysed by P1, by its Scottish origin [P4:Methods], its first-degree-level relationship with SAMD00454450 (pairs.tsv) and its PC1 position with the five in the pipeline PCA (archive plink.eigenvec); the report PCA leaves it out as a QC failure. Small, inbred island population [P2:Discussion, lines 379-383]; the report PCA separates the five on PC1 (15.6%).

### Central/South Europe

10 samples. Direct: P1's cluster "Central/South Europe (n = 11, Italy, Spain, and Switzerland)" holds 9 of these 10 birds (8 Swiss and I-130; P1's two Spanish birds are not in this sheet), with Swiss birds of both mtDNA lineages together [P2:Results, lines 239-246]. Extrapolated: GR44 (SAMD00454455), not analysed by P1, a Swiss bird by record that sits with the Swiss birds on report PC1 and has its lowest IBS0 with Swiss birds; its high homozygosity gives it its own axis (report PC3). Filtered KING within the group: median -0.068.

### Northern Europe

2 samples. Direct: P1 assigns N-62 (SAMD00454458, Norway) alone to "Northern Europe (n = 1, Norway)" on PCA, NGSadmix K = 5 and trees, and states its distinctiveness [P2:Results, lines 239-251] [P2:Discussion, lines 295-297]. Extrapolated (POLICY 42, [DEC12](decisions.md#dec12)): L11 (SAMD00454457, Latvia), not analysed by P1. L11 and N-62 share the leading non-Scottish axis in the report PCA (PC2 -0.78 and -0.49; all 15 others 0.00 to +0.27) and in a continental-only sensitivity PCA (PC1 -0.72 and -0.53; ten Central/South birds +0.05 to +0.31); L11's nearest bird by filtered KING is N-62 (-0.113; transversions -0.110) against -0.154 to -0.192 with Central/South birds. Limits: two birds from distant localities that also separate from each other (report PC4); N-62 is about as close to Central/South birds (KING to BE9 -0.119) as to L11; P1 cites a Baltic gene-flow hub [P2:Introduction, lines 96-100], so L11 may be intermediate; the split from Central/South (median KING -0.135 for N-62) is mild next to Scotland (-0.322).

[Sample quality, inbreeding and relatedness in golden eagles](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
