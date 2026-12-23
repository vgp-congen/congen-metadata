# *Neovison vison* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**6 of 19** samples in the default cohort across 2 populations. **15 of 19** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **19** |  |
| Individual WGS of this species | **16** | −3 pools, non-WGS or other species |
| Pass QC | **15** | −1 failed QC |
| Wild or possibly wild | **6** | −9 captive, bred line or unknown |
| Eligible for selection | **6** |  |
| Default cohort | **6** |  |
| Strict subset (also `dna_quality = pass`) | **6** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Maine | 7 | 6 | 6 | 6 | 6 |
| Farm mink | 9 | 9 | 0 | 0 | 0 |
| *Unassigned* | 3 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [PE_165](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4493343/) (SAMEA4493343) | Farm mink | **Sample type** | type bred line | [DEC9](decisions.md#dec9) |
| [liver](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4516831/) (SAMEA4516831) | Farm mink | **Sample type** | type bred line |  |
| [mink_4-523](https://www.ncbi.nlm.nih.gov/biosample/SAMN22819223/) (SAMN22819223) | Farm mink | **Sample type** | type bred line |  |
| [mink_5-534](https://www.ncbi.nlm.nih.gov/biosample/SAMN38466837/) (SAMN38466837) | Farm mink | **Sample type** | type bred line |  |
| [mink_6-318](https://www.ncbi.nlm.nih.gov/biosample/SAMN38466838/) (SAMN38466838) | Farm mink | **Sample type** | type bred line |  |
| [mink_6-319](https://www.ncbi.nlm.nih.gov/biosample/SAMN38466839/) (SAMN38466839) | Farm mink | **Sample type** | type bred line |  |
| [mink_6-355](https://www.ncbi.nlm.nih.gov/biosample/SAMN38466840/) (SAMN38466840) | Farm mink | **Sample type** | type bred line |  |
| [mink_7-317](https://www.ncbi.nlm.nih.gov/biosample/SAMN15959011/) (SAMN15959011) | Farm mink | **Sample type** | type bred line |  |
| [mink_rp3](https://www.ncbi.nlm.nih.gov/biosample/SAMN38466841/) (SAMN38466841) | Farm mink | **Sample type** | type bred line |  |
| [ME.NV.17T.19](https://www.ncbi.nlm.nih.gov/biosample/SAMN43901137/) (SAMN43901137) | Maine | **QC failure** | QC fail: widespread allele-balance distortion | [DEC2](decisions.md#dec2) |
| [GSM4983788](https://www.ncbi.nlm.nih.gov/biosample/SAMN17132131/) (SAMN17132131) | — | **QC failure** | pool-seq; non-WGS: other: multiplexed reduced representation; QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (0.5×) |  |
| [GSM4983789](https://www.ncbi.nlm.nih.gov/biosample/SAMN17132130/) (SAMN17132130) | — | **QC failure** | pool-seq; non-WGS: other: multiplexed reduced representation; QC fail: missingness above 0.50 (f_miss 0.94); depth below 5× (0.5×) |  |
| [M4711](https://www.ncbi.nlm.nih.gov/biosample/SAMN19764019/) (SAMN19764019) | — | **QC failure** | non-WGS: Hi-C/Chicago | [DEC5](decisions.md#dec5) |

<details>
<summary>Samples in the default cohort (6)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [17T20](https://www.ncbi.nlm.nih.gov/biosample/SAMN43901138/) (SAMN43901138) | Maine | pass |
| [17T21](https://www.ncbi.nlm.nih.gov/biosample/SAMN43901139/) (SAMN43901139) | Maine | pass |
| [9T32](https://www.ncbi.nlm.nih.gov/biosample/SAMN43901134/) (SAMN43901134) | Maine | pass |
| [9T40](https://www.ncbi.nlm.nih.gov/biosample/SAMN43901136/) (SAMN43901136) | Maine | pass |
| [BNI5](https://www.ncbi.nlm.nih.gov/biosample/SAMN43901130/) (SAMN43901130) | Maine | pass |
| [ML9](https://www.ncbi.nlm.nih.gov/biosample/SAMN43901140/) (SAMN43901140) | Maine | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 15 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **6 of 6** samples in the default cohort.

## Population structure

![PC1 separates the Maine field mink from all farm mink; PC2 is the related Novosibirsk Royal pastel family; Maine samples spread individually on PC3 (the hollow point is a Royal pastel relative projected under the separate rule)](figures/pca.png)

PC1 separates the Maine field mink from all farm mink; PC2 is the related Novosibirsk Royal pastel family; Maine samples spread individually on PC3 (the hollow point is a Royal pastel relative projected under the separate rule)

14 fitted, 1 projected, 4 not in the PCA. 55,182 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Depth and missingness

![Depth against missingness: the two pooled Aleutian-disease groups fail the fixed criteria; SAMN43901137 (lowest-depth Maine sample) passes them but fails DNA quality by judgement](figures/qc.png)

Depth against missingness: the two pooled Aleutian-disease groups fail the fixed criteria; SAMN43901137 (lowest-depth Maine sample) passes them but fails DNA quality by judgement

19 of 19 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F against median genotype depth: SAMN43901137 has the lowest F of the cohort despite the lowest depth, from excess allele-imbalanced heterozygotes; Maine SAMN43901136 has the highest F (much lower heterozygosity on several chromosomes), which is biology, not a quality problem](figures/heterozygosity.png)

Filtered F against median genotype depth: SAMN43901137 has the lowest F of the cohort despite the lowest depth, from excess allele-imbalanced heterozygotes; Maine SAMN43901136 has the highest F (much lower heterozygosity on several chromosomes), which is biology, not a quality problem

16 of 19 samples have filtered estimates. Pipeline F is available for 16 of them.

## Kinship

![Filtered KING against IBS0: the Novosibirsk Royal pastel farm family stands apart; no Maine pair is above the Maine background, so all six passing Maine mink are kept](figures/relatedness.png)

Filtered KING against IBS0: the Novosibirsk Royal pastel farm family stands apart; no Maine pair is above the Maine background, so all six passing Maine mink are kept

120 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[120 of 120 possible pairs (TSV)](kinship.tsv) among 16 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Maine

7 samples. Field-collected Maine mink of PRJNA1164432. In the report PCA, PC1 (17.7% of variance) puts all six fitted Maine samples (+0.26 to +0.32) apart from every farm mink (-0.12 to -0.38); SAMN43901137 (QC fail, so not in the report PCA) sits with them on PC1 of the pipeline PCA (archive plink.eigenvec). Within Maine, PC3 and PC4 each pick out single animals (SAMN43901136, SAMN43901130, SAMN43901138) that have markedly lower heterozygosity on a few whole chromosomes (kinship/chromosome_stats.tsv), a sign of individual inbreeding, not of subgroups. Coastal island and inland localities are combined; seven animals cannot test finer structure

### Farm mink

9 samples. Domestic fur-farm stock from Denmark (P1) and Russia (Novosibirsk and Tver, P2), together on PC1 of the report PCA and apart from Maine. PC2 (10.9%) separates the four Novosibirsk Royal pastel mink (SAMN38466837-SAMN38466840), which are related to each other (pairs.tsv), from the other farm mink: family sampling within farm stock, not a separate population. Farms and colour lines may differ in ways nine animals cannot show. Bred line: no default-cohort role

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
