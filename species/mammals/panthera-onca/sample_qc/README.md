# *Panthera onca* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**18 of 35** samples in the default cohort across 2 populations. **32 of 35** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **35** |  |
| Individual WGS of this species | **35** |  |
| Pass QC | **32** | −3 failed QC |
| Wild or possibly wild | **22** | −10 captive, bred line or unknown |
| Eligible for selection | **21** | −1 withheld (see below) |
| Default cohort | **18** | −3 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **17** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| South America | 25 | 24 | 22 | 18 | 17 |
| Central America | 2 | 0 | 0 | 0 | 0 |
| *Unassigned* | 8 | 8 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [PO05](https://www.ncbi.nlm.nih.gov/biosample/SAMN41100036/) (SAMN41100036) | Central America | **QC failure** | QC fail: widespread excess of sample-private heterozygous calls (mostly C&gt;T/G&gt;A and C&gt;A/G&gt;T changes, all autosomes) |  |
| [PO15](https://www.ncbi.nlm.nih.gov/biosample/SAMN41100041/) (SAMN41100041) | Central America | **QC failure** | QC fail: widespread excess of sample-private heterozygous calls (mostly C&gt;T/G&gt;A and C&gt;A/G&gt;T changes, all autosomes) |  |
| [PO09](https://www.ncbi.nlm.nih.gov/biosample/SAMN41100040/) (SAMN41100040) | South America | **QC failure** | QC fail: widespread excess of sample-private heterozygous calls (mostly C&gt;T/G&gt;A changes, all autosomes) |  |
| [bPon048](https://www.ncbi.nlm.nih.gov/biosample/SAMN29795430/) (SAMN29795430) | South America | **Relatedness** | Close relative of bPon052 (high confidence). bPon052 was kept | [DEC8](decisions.md#dec8) |
| [bPon249](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989857/) (SAMN45989857) | South America | **Relatedness** | Close relative of bPon264 (high confidence). bPon264 was kept | [DEC7](decisions.md#dec7), [DEC11](decisions.md#dec11) |
| [bPon252](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989860/) (SAMN45989860) | South America | **Relatedness** | Close relative of bPon250 (high confidence). bPon250 was kept |  |
| [bPon255](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989862/) (SAMN45989862) | South America | **Sample type** | type captive |  |
| [bPon257](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989864/) (SAMN45989864) | South America | **Sample type** | type captive |  |
| [bPon309](https://www.ncbi.nlm.nih.gov/biosample/SAMN05907657/) (SAMN05907657) | South America | **DNA quality** | flag: DNA quality concern (excess heterozygotes with allele-imbalanced, transversion-rich private calls in a lone mate-pair library). Check genotypes called from the animal's 180-bp paired-end library SRR4444360 against these calls | [DEC5](decisions.md#dec5), [DEC15](decisions.md#dec15) |
| [PanOnc_1_DISCOVAR](https://www.ncbi.nlm.nih.gov/biosample/SAMN07678103/) (SAMN07678103) | — | **Sample type** | type captive (possible) | [DEC4](decisions.md#dec4) |
| [Sample0147](https://www.ncbi.nlm.nih.gov/biosample/SAMN14122073/) (SAMN14122073) | — | **Sample type** | type captive (possible) | [DEC14](decisions.md#dec14) |
| [Tango_2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA117749119/) (SAMEA117749119) | — | **Sample type** | type captive (possible) | [DEC10](decisions.md#dec10), [DEC14](decisions.md#dec14), [DEC16](decisions.md#dec16) |
| [bPon259](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989866/) (SAMN45989866) | — | **Sample type** | type captive |  |
| [bPon260](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989867/) (SAMN45989867) | — | **Sample type** | type captive |  |
| [bPon261](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989868/) (SAMN45989868) | — | **Sample type** | type captive | [DEC10](decisions.md#dec10) |
| [bPon262](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989869/) (SAMN45989869) | — | **Sample type** | type captive |  |
| [bPon263](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989870/) (SAMN45989870) | — | **Sample type** | type captive |  |

<details>
<summary>Samples in the default cohort (18)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [bPon017](https://www.ncbi.nlm.nih.gov/biosample/SAMN29795429/) (SAMN29795429) | South America | pass |
| [bPon052](https://www.ncbi.nlm.nih.gov/biosample/SAMN29795431/) (SAMN29795431) | South America | pass |
| [bPon175](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989854/) (SAMN45989854) | South America | pass |
| [bPon225](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989855/) (SAMN45989855) | South America | pass |
| [bPon237](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989856/) (SAMN45989856) | South America | pass with notes |
| [bPon250](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989858/) (SAMN45989858) | South America | pass |
| [bPon251](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989859/) (SAMN45989859) | South America | pass |
| [bPon254](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989861/) (SAMN45989861) | South America | pass |
| [bPon256](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989863/) (SAMN45989863) | South America | pass |
| [bPon258](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989865/) (SAMN45989865) | South America | pass |
| [bPon264](https://www.ncbi.nlm.nih.gov/biosample/SAMN45989871/) (SAMN45989871) | South America | pass |
| [bPon342](https://www.ncbi.nlm.nih.gov/biosample/SAMN29795432/) (SAMN29795432) | South America | pass |
| [bPon378](https://www.ncbi.nlm.nih.gov/biosample/SAMN29795433/) (SAMN29795433) | South America | pass |
| [bPon395](https://www.ncbi.nlm.nih.gov/biosample/SAMN29795434/) (SAMN29795434) | South America | pass |
| [bPon404](https://www.ncbi.nlm.nih.gov/biosample/SAMN29795435/) (SAMN29795435) | South America | pass |
| [bPon411](https://www.ncbi.nlm.nih.gov/biosample/SAMN29795436/) (SAMN29795436) | South America | pass |
| [bPon460](https://www.ncbi.nlm.nih.gov/biosample/SAMN29795437/) (SAMN29795437) | South America | pass |
| [bPon462](https://www.ncbi.nlm.nih.gov/biosample/SAMN29795438/) (SAMN29795438) | South America | pass |

</details>

## Open questions

2 questions are still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC4](decisions.md#dec4) | Where was BS21 (San Diego Zoo Frozen Zoo KB17055, "MDAZ" in P4) born? | interim: captive (possible), origin unknown note; no location. Revisit with P2, which may document MDAZ as a wild jaguar from the Mexico-Arizona borderlands | 1 |
| [DEC11](decisions.md#dec11) | Which of father bPon249 (wild-born, Corumba Pantanal) and son bPon264 (born in the reintroduced Ibera population) should represent this parent-offspring pair in the default cohort? | interim: keep bPon264 by the deterministic tie-break (higher depth); a reviewer may prefer bPon249 as the natural-population animal (selection.tsv include with a settled POLICY 41 decision) | 2 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 30 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **17 of 18** samples in the default cohort.

**bPon237** (SAMN45989856) · pass with notes · in the default cohort  
DNA quality note: other-allele reads at homozygous sites rise with cohort allele frequency (possible trace mixture, about 1% of reads or less), with no excess of heterozygote calls

**bPon309** (SAMN05907657) · pass with concern · outside the cohort  
mate pair; flag: DNA quality concern (excess heterozygotes with allele-imbalanced, transversion-rich private calls in a lone mate-pair library). Check genotypes called from the animal's 180-bp paired-end library SRR4444360 against these calls

## Sampling locations

![Biological origins: wild Brazilian, Paraguayan and Argentine animals with field coordinates; zoo and breeding-centre animals have no mapped origin.](figures/map.png)

Biological origins: wild Brazilian, Paraguayan and Argentine animals with field coordinates; zoo and breeding-centre animals have no mapped origin.

18 of 35 samples have no coordinates and are not shown (no location 10, Brazil 4, Argentina 1, Costa Rica 1, Honduras 1, Suriname 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 separates the two US zoo animals (BS21, Cocoy) from every South American animal; PC2 runs from Paraguayan, Argentine and Argentine-zoo animals to Atlantic Forest, Cerrado and Caatinga animals, and PC3 sets the Amazon animals apart: one South American gradient.](figures/pca.png)

PC1 separates the two US zoo animals (BS21, Cocoy) from every South American animal; PC2 runs from Paraguayan, Argentine and Argentine-zoo animals to Atlantic Forest, Cerrado and Caatinga animals, and PC3 sets the Amazon animals apart: one South American gradient.

23 fitted, 8 projected, 4 not in the PCA. 37,364 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: documented parent-offspring pairs sit at IBS0 near zero, which also places the undocumented Morro do Diabo pair bPon048-bPon052 and the zoo pair Tango-bPon261 as first-degree.](figures/relatedness.png)

Filtered KING against IBS0: documented parent-offspring pairs sit at IBS0 near zero, which also places the undocumented Morro do Diabo pair bPon048-bPon052 and the zoo pair Tango-bPon261 as first-degree.

595 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 8 measured samples are assigned to no population; their pairs are shown separately. 29 within-population pairs with KING below -0.5 are drawn at -0.5.

[595 of 595 possible pairs (TSV)](kinship.tsv) among 35 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Heterozygosity deficit against depth: bPon309 (mate-pair, 10x) stands below the cohort, the museum skins far below, and low-diversity zoo and Atlantic Forest animals above.](figures/heterozygosity.png)

Heterozygosity deficit against depth: bPon309 (mate-pair, 10x) stands below the cohort, the museum skins far below, and low-diversity zoo and Atlantic Forest animals above.

35 of 35 samples have filtered estimates. Pipeline F is available for 35 of them.

## Populations

### South America

25 samples. All wild South American animals (Brazil, Paraguay, Argentina, and the Suriname museum skin), plus captive-born bPon255 (both parents wild-born South American animals, P3 Figure S2) and bPon257 ("Amazonian grandparents", P3 Table S2). P4 separates South American from Central American jaguars (Fst 0.065-0.18) and divides South America into lowland and highland groups [P4:Results]; P3 finds low structure with isolation by distance across Brazilian biomes [P3:Results]. In our PCA the South American animals form one continuous gradient (Paraguayan and Argentine Chaco animals at one end of PC2, Atlantic Forest, Cerrado and Caatinga at the other; Amazon animals apart on PC3), so they are kept as one population with internal structure; the low-diversity Atlantic Forest animals (bPon048, bPon052, bPon395, bPon237) sit at the PC2 end. Finer splits follow the published lowland/highland division if needed.

### Central America

2 samples. Historical museum skins from Honduras and Costa Rica, which P4 assigns to its Central American population, genetically separated from South American jaguars at K = 2 and in PCA [P4:Results] [P4:Table S2]. Both fail QC here; membership rests on P4's assignment, not on our genotypes.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
