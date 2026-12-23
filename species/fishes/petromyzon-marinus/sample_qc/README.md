# *Petromyzon marinus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**9 of 14** samples in the default cohort across 3 populations. **9 of 14** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **14** |  |
| Individual WGS of this species | **14** |  |
| Pass QC | **9** | −5 failed QC |
| Wild or possibly wild | **9** |  |
| Eligible for selection | **9** |  |
| Default cohort | **9** |  |
| Strict subset (also `dna_quality = pass`) | **9** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Great Lakes (landlocked, introduced) | 4 | 3 | 3 | 3 | 3 |
| Europe | 5 | 5 | 5 | 5 | 5 |
| Native North American Atlantic | 4 | 1 | 1 | 1 | 1 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Blood DNA Male7219](https://www.ncbi.nlm.nih.gov/biosample/SAMN23067069/) (SAMN23067069) | Great Lakes (landlocked, introduced) | **QC failure** | duplicate of SAMN44282437 | [DEC3](decisions.md#dec3) |
| [Genome skim of Petromyzon marinus USNM:FISH:423829](https://www.ncbi.nlm.nih.gov/biosample/SAMN55037060/) (SAMN55037060) | Native North American Atlantic | **QC failure** | QC fail: depth below 5× (2.5×) |  |
| [Genome skim of Petromyzon marinus USNM:FISH:483638](https://www.ncbi.nlm.nih.gov/biosample/SAMN57239938/) (SAMN57239938) | Native North American Atlantic | **QC failure** | QC fail: depth below 5× (2.5×) |  |
| [Petromyzon_marinus_USNM:FISH:477833](https://www.ncbi.nlm.nih.gov/biosample/SAMN52826238/) (SAMN52826238) | Native North American Atlantic | **QC failure** | QC fail: depth below 5× (2.9×) |  |
| [Genome skim of Petromyzon marinus USNM:FISH:423959](https://www.ncbi.nlm.nih.gov/biosample/SAMN55037059/) (SAMN55037059) | — | **QC failure** | QC fail: depth below 5× (2.4×) |  |

<details>
<summary>Samples in the default cohort (9)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Pm144](https://www.ncbi.nlm.nih.gov/biosample/SAMN08109816/) (SAMN08109816) | Europe | pass |
| [Pm_female_A](https://www.ncbi.nlm.nih.gov/biosample/SAMN37687925/) (SAMN37687925) | Europe | pass |
| [Pm_female_C](https://www.ncbi.nlm.nih.gov/biosample/SAMN37687927/) (SAMN37687927) | Europe | pass |
| [Pm_male_3](https://www.ncbi.nlm.nih.gov/biosample/SAMN37687929/) (SAMN37687929) | Europe | pass |
| [Pm_male_5](https://www.ncbi.nlm.nih.gov/biosample/SAMN37687931/) (SAMN37687931) | Europe | pass |
| [Petromyzon marinus Blood DNA Male1.2015](https://www.ncbi.nlm.nih.gov/biosample/SAMN06921184/) (SAMN06921184) | Great Lakes (landlocked, introduced) | pass |
| [Petromyzon marinus liver DNA](https://www.ncbi.nlm.nih.gov/biosample/SAMN44282437/) (SAMN44282437) | Great Lakes (landlocked, introduced) | pass |
| [Sea_Lamprey](https://www.ncbi.nlm.nih.gov/biosample/SAMN08109817/) (SAMN08109817) | Great Lakes (landlocked, introduced) | pass |
| [Pm_Maryland](https://www.ncbi.nlm.nih.gov/biosample/SAMN37687933/) (SAMN37687933) | Native North American Atlantic | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC4](decisions.md#dec4) | Where did larva Pm#1 come from, given that P2 lists it from the River Rhine but its genotypes group with the Great Lakes samples? | interim: wild (possible); location left empty with both accounts in location_notes; stays a default-cohort candidate. Only the authors (or a human with access to their sample records) can settle the source. | 1 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 9 pass.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **9 of 9** samples in the default cohort.

## Population structure

![The nine passing samples split into three groups: PC1 (35%) separates European from North American samples and PC2 (21%) the native Atlantic larva from the Great Lakes samples; larva Pm#1, listed from the Rhine, sits with the Great Lakes samples.](figures/pca.png)

The nine passing samples split into three groups: PC1 (35%) separates European from North American samples and PC2 (21%) the native Atlantic larva from the Great Lakes samples; larva Pm#1, listed from the Rhine, sits with the Great Lakes samples.

9 fitted, 0 projected, 5 not in the PCA. 61,938 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Within each genetic group distinct animals sit near KING 0 and between groups far below it; the only high pair is blood and liver of one male (Male7219), whose blood copy fails as a duplicate.](figures/relatedness.png)

Within each genetic group distinct animals sit near KING 0 and between groups far below it; the only high pair is blood and liver of one male (Male7219), whose blood copy fails as a duplicate.

78 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[78 of 91 possible pairs (TSV)](kinship.tsv) among 14 samples were measured. 13 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth and missingness

![The four NOAA/USNM genome skims (2.4-2.9x) fail on depth; every other sample has 12-119x and missingness near 0.1.](figures/qc.png)

The four NOAA/USNM genome skims (2.4-2.9x) fail on depth; every other sample has 12-119x and missingness near 0.1.

14 of 14 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![F differs by group, not by sample quality: the European samples and the 13x Rhine larva show about 0.4, the Great Lakes samples about 0.13 and the native Atlantic larva below 0, because allele frequencies come from a cohort of three differentiated groups.](figures/heterozygosity.png)

F differs by group, not by sample quality: the European samples and the 13x Rhine larva show about 0.4, the Great Lakes samples about 0.13 and the native Atlantic larva below 0, because allele frequencies come from a cohort of three differentiated groups.

13 of 14 samples have filtered estimates. Pipeline F is available for 13 of them.

## Populations

### Great Lakes (landlocked, introduced)

4 samples. Genetic cluster: distinct animals score filtered KING -0.016 to 0.003 with each other and -0.84 to -0.92 with the European samples, -0.24 to -0.30 with the native Atlantic larva (kinship/pairs_stats.tsv). Three members are recorded from the Great Lakes, a population founded by invasion in the 1930s [P3:Introduction], with an independent recent history. SAMN08109817 is placed here by genotype only: its paper lists it from the Rhine (open decision [DEC4](decisions.md#dec4)); its provenance is left empty.

### Europe

5 samples. Genetic cluster of the four Oir river adults (France) and larva #144 listed from the Rhine [P2:SI Table S1]: filtered KING -0.028 to -0.001 within the group and -0.75 to -0.92 with all North American samples (kinship/pairs_stats.tsv). Only two European river systems are represented.

### Native North American Atlantic

4 samples. The Maryland larva is distinct from both other clusters (filtered KING -0.24 to -0.30 with Great Lakes samples, -0.75 to -0.83 with European samples). The three USNM genome skims with scorable partners, recorded from Maryland and the northeastern US shelf, score highest with it (-0.042 to -0.079) and far lower with the other clusters, on only 1,669-2,792 joint sites each (kinship/pairs_stats.tsv). SAMN55037059 (Choptank River) has no scorable partner and is left unassigned.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
