# *Tetrao urogallus* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**13 of 15** samples in the default cohort across 4 populations. **15 of 15** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **15** |  |
| Individual WGS of this species | **15** |  |
| Pass QC | **15** |  |
| Wild or possibly wild | **13** | −2 captive, bred line or unknown |
| Eligible for selection | **13** |  |
| Default cohort | **13** |  |
| Strict subset (also `dna_quality = pass`) | **12** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Balkans (Rhodope) | 5 | 5 | 5 | 5 | 5 |
| Alps | 5 | 5 | 5 | 5 | 4 |
| Western Carpathians | 2 | 2 | 2 | 2 | 2 |
| Western boreal (Sweden) | 1 | 1 | 1 | 1 | 1 |
| *Unassigned* | 2 | 2 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [26786](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437131/) (SAMEA111437131) | — | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC6](decisions.md#dec6), [DEC8](decisions.md#dec8) |
| [26796](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437141/) (SAMEA111437141) | — | **Sample type** | type captive | [DEC3](decisions.md#dec3), [DEC6](decisions.md#dec6), [DEC8](decisions.md#dec8) |

<details>
<summary>Samples in the default cohort (13)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [26785](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437130/) (SAMEA111437130) | Alps | pass |
| [26790](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437135/) (SAMEA111437135) | Alps | pass |
| [26791](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437136/) (SAMEA111437136) | Alps | pass |
| [26795](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437140/) (SAMEA111437140) | Alps | pass with notes |
| [26798](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437143/) (SAMEA111437143) | Alps | pass |
| [26783](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437128/) (SAMEA111437128) | Balkans (Rhodope) | pass |
| [26784](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437129/) (SAMEA111437129) | Balkans (Rhodope) | pass |
| [26787](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437132/) (SAMEA111437132) | Balkans (Rhodope) | pass |
| [26788](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437133/) (SAMEA111437133) | Balkans (Rhodope) | pass |
| [26794](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437139/) (SAMEA111437139) | Balkans (Rhodope) | pass |
| [26789](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437134/) (SAMEA111437134) | Western Carpathians | pass |
| [26797](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437142/) (SAMEA111437142) | Western Carpathians | pass |
| [26792](https://www.ncbi.nlm.nih.gov/biosample/SAMEA111437137/) (SAMEA111437137) | Western boreal (Sweden) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 14 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **12 of 13** samples in the default cohort.

**26795** (SAMEA111437140) · pass with notes · in the default cohort  
DNA quality note: about 1% of reads carry alleles that track the genotypes of SAMEA111437135 genome-wide (low-level carry-over of its DNA), and standard genotype filters remove the affected calls

## Sampling locations

![Where the 13 wild birds came from: Rhodope (Bulgaria), the Austrian Alps, the Slovak Western Carpathians and central Sweden. The two captive hatching-station juveniles have no wild origin and SAMEA111437135 has no point because its record coordinates conflict with its region.](figures/map.png)

Where the 13 wild birds came from: Rhodope (Bulgaria), the Austrian Alps, the Slovak Western Carpathians and central Sweden. The two captive hatching-station juveniles have no wild origin and SAMEA111437135 has no point because its record coordinates conflict with its region.

3 of 15 samples have no coordinates and are not shown (no location 2, Austria 1). Marker size shows the number of samples at a site.

## Population structure

![Genetic structure: Bulgaria separates on PC1; PC2 separates the Austrian from the Slovak birds, with hatching-station juvenile SAMEA111437141 between them; PC3 isolates the strongly inbred Austrian SAMEA111437135.](figures/pca.png)

Genetic structure: Bulgaria separates on PC1; PC2 separates the Austrian from the Slovak birds, with hatching-station juvenile SAMEA111437141 between them; PC3 isolates the strongly inbred Austrian SAMEA111437135.

15 fitted, 0 projected, 0 not in the PCA. 50,984 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![All birds are deeply covered (median genotype depth 32-41x), so the high F of SAMEA111437129 (Bulgaria) and SAMEA111437135 (Austria) is real homozygosity, not dropout; Bulgarian birds are generally less heterozygous than central European ones.](figures/heterozygosity.png)

All birds are deeply covered (median genotype depth 32-41x), so the high F of SAMEA111437129 (Bulgaria) and SAMEA111437135 (Austria) is real homozygosity, not dropout; Bulgarian birds are generally less heterozygous than central European ones.

15 of 15 samples have filtered estimates. Pipeline F is available for 15 of them.

## Kinship

![No pair approaches first- or second-degree values, so no bird is left out for kinship; the Bulgarian pairs sit slightly higher, reflecting the background kinship of that small population.](figures/relatedness.png)

No pair approaches first- or second-degree values, so no bird is left out for kinship; the Bulgarian pairs sit slightly higher, reflecting the background kinship of that small population.

105 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 2 measured samples are assigned to no population; their pairs are shown separately.

[105 of 105 possible pairs (TSV)](kinship.tsv) among 15 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Balkans (Rhodope)

5 samples. The Bulgarian birds form the strongest genetic group: alone at one end of PC1 in the pipeline and report PCA (17% of variance), positive kinship among themselves (filtered KING 0.045-0.055) against about -0.23 with every other bird, and lower heterozygosity. A genome-wide ddRAD study of European capercaillie recovers the Balkans as a separate group within the European unit [P3:Results, Genetic structure of capercaillie populations] and P2 shows the Bulgarian genomes as a distinct cluster [P2:Results, Population structure and kinship].

### Alps

5 samples. The five Austrian birds share the positive end of report PC2 (0.26 to 0.31) and have near-zero kinship among the four non-inbred birds (median -0.016). SAMEA111437135 is strongly inbred (filtered F 0.25), which gives it its own axis (report PC3) and negative KING with everyone, but it sits with the Austrian birds on PC2; its exact locality is uncertain (record region and coordinates disagree). P3 recovers the Alps as a group at K = 5 [P3:Results, Genetic structure of capercaillie populations]. Separation from the Western Carpathians is weaker than from the Balkans: P2 plotted Slovakia and Austria together [P2:Results, Population structure and kinship], so analysts may merge the two.

### Western Carpathians

2 samples. The two wild Slovak birds share the negative end of report PC2 (-0.41, -0.42) and have the closest kinship of any non-Bulgarian pair (filtered KING 0.018) against about -0.12 with the Austrian birds. P3 recovers the Carpathians as a group at K = 5 [P3:Results, Genetic structure of capercaillie populations]. Only two birds: the group rests on the published structure as much as on these data.

### Western boreal (Sweden)

1 samples. The single Swedish bird separates from the central European birds in the GenomeArk PCA (PC3) and shows similar differentiation from the Alpine and Carpathian birds (median KING -0.09 and -0.11). P3 identifies a western boreal group at K = 5 [P3:Results, Genetic structure of capercaillie populations] and P2 treats this Jämtland genome as a separate Swedish population [P2:Results, Population structure and kinship].

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
