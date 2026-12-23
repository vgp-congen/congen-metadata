# *Podarcis raffonei* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**18 of 21** samples in the default cohort across 2 populations. **21 of 21** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **21** |  |
| Individual WGS of this species | **21** |  |
| Pass QC | **21** |  |
| Wild or possibly wild | **21** |  |
| Eligible for selection | **18** | −3 withheld (see below) |
| Default cohort | **18** |  |
| Strict subset (also `dna_quality = pass`) | **17** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| La Canna | 10 | 10 | 10 | 8 | 8 |
| Strombolicchio | 11 | 11 | 11 | 10 | 9 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [LC11](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540463/) (SAMN40540463) | La Canna | **Relatedness** | Possible relative of LC08 (low confidence). LC08 was kept. Excluded by review | [DEC12](decisions.md#dec12) |
| [LC13](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540465/) (SAMN40540465) | La Canna | **Relatedness** | Close relative of LC03 (moderate confidence). LC03 was kept. Excluded by review | [DEC12](decisions.md#dec12) |
| [ST03](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540468/) (SAMN40540468) | Strombolicchio | **DNA quality** | flag: DNA quality concern (excess private low-allele-fraction heterozygotes). Check base and mapping quality of the ALT reads at its private sites against ST01 and ST05 | [DEC7](decisions.md#dec7), [DEC13](decisions.md#dec13) |

<details>
<summary>Samples in the default cohort (18)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [LC01](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540456/) (SAMN40540456) | La Canna | pass |
| [LC02](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540457/) (SAMN40540457) | La Canna | pass |
| [LC03](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540458/) (SAMN40540458) | La Canna | pass |
| [LC04](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540459/) (SAMN40540459) | La Canna | pass |
| [LC07](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540460/) (SAMN40540460) | La Canna | pass |
| [LC08](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540461/) (SAMN40540461) | La Canna | pass |
| [LC10](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540462/) (SAMN40540462) | La Canna | pass |
| [LC12](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540464/) (SAMN40540464) | La Canna | pass |
| [DB25900](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540471/) (SAMN40540471) | Strombolicchio | pass |
| [DB26046](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540472/) (SAMN40540472) | Strombolicchio | pass |
| [DB26056](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540473/) (SAMN40540473) | Strombolicchio | pass |
| [DB26087](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540474/) (SAMN40540474) | Strombolicchio | pass |
| [DB26109](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540475/) (SAMN40540475) | Strombolicchio | pass |
| [DB26218](https://www.ncbi.nlm.nih.gov/biosample/SAMN18355762/) (SAMN18355762) | Strombolicchio | pass |
| [ST01](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540466/) (SAMN40540466) | Strombolicchio | pass |
| [ST02](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540467/) (SAMN40540467) | Strombolicchio | pass |
| [ST04](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540469/) (SAMN40540469) | Strombolicchio | pass with notes |
| [ST05](https://www.ncbi.nlm.nih.gov/biosample/SAMN40540470/) (SAMN40540470) | Strombolicchio | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 19 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **17 of 18** samples in the default cohort.

**ST03** (SAMN40540468) · pass with concern · outside the cohort  
flag: DNA quality concern (excess private low-allele-fraction heterozygotes). Check base and mapping quality of the ALT reads at its private sites against ST01 and ST05

**ST04** (SAMN40540469) · pass with notes · in the default cohort  
DNA quality note: raw calls show about twice the private, allele-imbalanced heterozygotes of depth peers ST01 and ST05 (434 against 187 and 269), with an error-like spectrum, while heterozygote rate and mixture checks are ordinary

## Sampling locations

![Two islets: La Canna off Filicudi (10 animals, at the published site) and Strombolicchio off Stromboli (11 animals).](figures/map.png)

Two islets: La Canna off Filicudi (10 animals, at the published site) and Strombolicchio off Stromboli (11 animals).

Marker size shows the number of samples at a site.

## Heterozygosity

![La Canna animals are almost fully homozygous (F about 0.99), the natural near-clonality of the islet, reviewed and admitted under POLICY 43; among Strombolicchio animals ST03 stands out with excess heterozygosity at low depth, the basis of its DNA quality concern.](figures/heterozygosity.png)

La Canna animals are almost fully homozygous (F about 0.99), the natural near-clonality of the islet, reviewed and admitted under POLICY 43; among Strombolicchio animals ST03 stands out with excess heterozygosity at low depth, the basis of its DNA quality concern.

21 of 21 samples have filtered estimates. Pipeline F is available for 21 of them.

## Kinship

![Within Strombolicchio KING forms a continuum around 0.10 with no first-degree class; the three top pairs are recorded at no cost. La Canna and cross-islet pairs are off this scale: La Canna relationships come from the sites that segregate within the islet (calls.md), which give one likely and one possible first-degree pair, each kept apart.](figures/relatedness.png)

Within Strombolicchio KING forms a continuum around 0.10 with no first-degree class; the three top pairs are recorded at no cost. La Canna and cross-islet pairs are off this scale: La Canna relationships come from the sites that segregate within the islet (calls.md), which give one likely and one possible first-degree pair, each kept apart.

210 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[210 of 210 possible pairs (TSV)](kinship.tsv) among 21 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Population structure

![Ten Strombolicchio and eight La Canna animals fit the axes; LC11 and LC13, the separate partners of LC08 and LC03, are projected and sit on the La Canna cluster, and ST03 is left out (DNA quality concern). PC1 (92%) is the islet split. The small remaining axes lie within Strombolicchio: PC2 sets the chromosome-10 carriers (DB26218, ST02, DB26087, DB26056) against the two &#126;10x animals ST04 and ST05.](figures/pca.png)

Ten Strombolicchio and eight La Canna animals fit the axes; LC11 and LC13, the separate partners of LC08 and LC03, are projected and sit on the La Canna cluster, and ST03 is left out (DNA quality concern). PC1 (92%) is the islet split. The small remaining axes lie within Strombolicchio: PC2 sets the chromosome-10 carriers (DB26218, ST02, DB26087, DB26056) against the two &#126;10x animals ST04 and ST05.

18 fitted, 2 projected, 1 not in the PCA. 58,537 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Populations

### La Canna

10 samples. The source study separates La Canna from Strombolicchio as distinct clades with no mixed ancestry [P1:Results]; in these data all ten share near-identical, almost fully homozygous genomes (filtered F about 0.99) and every pair with a Strombolicchio animal has KING far below zero (kinship/pairs_stats.tsv). The islets are about 70 km apart and have independent demographic histories (FROH about 0.98 here against 0.48 on Strombolicchio [P1:Results]), so they are not merged; PC1 of the report PCA (92% of variance) is this split. Residual structure: one likely first-degree pair and one possible pair among the ten (calls.md, [DEC11](decisions.md#dec11)).

### Strombolicchio

11 samples. Ten animals from the source study [P1:Table S1] plus DB26218, which the reusing study places in the Strombolicchio population [P1:Table S5]; all eleven share positive filtered KING (about 0.0-0.23) with one another and strongly negative values with La Canna (kinship/pairs_stats.tsv). Residual structure, not separate populations: a core of seven animals with mutual KING about 0.15 to 0.22 against about 0.05 to 0.10 for the other four, spanning the 2015 and 2020 collections, and a heterozygous chromosome 10 haplotype in five animals that also carries PC2 of the report PCA (calls.md).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
