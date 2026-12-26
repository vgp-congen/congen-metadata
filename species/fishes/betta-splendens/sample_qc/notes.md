# Sample notes for *Betta splendens*

## Wild sampling and the Bang Phlat reference family

Sixteen of the 18 fish in the default cohort come from Kanchanaburi. Chiang Mai and Phetchaburi contribute one fish each. The cohort therefore represents Kanchanaburi much more strongly than other wild populations sampled by [Kwon et al. (2022)](https://doi.org/10.1126/sciadv.abm4950).

Both Bang Phlat fish pass QC. One is the male used for the reference assembly (`SAMEA4843593`). The other is a juvenile (`SAMEA5858261`) that differs from him by only five opposite homozygotes across 72,999 jointly called sites, consistent with a parent–offspring relationship. Only 0.93% of the juvenile's filtered genotypes are homozygous alternate, compared with 2.37–3.24% in Kanchanaburi. We exclude both fish from the default cohort because of their unusually close relationship to the reference.

![Population PCA showing wild-caught fish, the Bang Phlat reference family, farm stock and ornamentals. Rings mark the 18 fish selected for the default cohort.](figures/populations.png)

The ten Bangkok farm fish labelled wild by [Zhang et al. (2022)](https://doi.org/10.1126/sciadv.abm4955) are classified as bred lines. The authors describe many generations of farm breeding and crosses with domesticated fish in Supplementary Text S2.

## Divergent lineages and a possible first-generation hybrid

Five samples labelled “Wild betta” in PRJDB7253 form three divergent lineages. The sample records do not reliably identify their species or link individual accessions to the wild fish listed by [Wang et al. (2021)](https://doi.org/10.1093/molbev/msab110).

| Lineage | BioSamples |
|---|---|
| A | `SAMD00177038`, `SAMD00177070` |
| B | `SAMD00177039`, `SAMD00177042` |
| C | `SAMD00177062` |

A sixth fish, Wild betta 1 (`SAMD00177066`), is heterozygous at 7,453 of 7,609 callable markers that distinguish the two lineage B fish from the Kanchanaburi panel. The alternate allele accounts for 49.6% of reads on average at these heterozygous sites. Heterozygotes predominate on all 20 autosomes examined. The pattern is consistent with a first-generation cross between *B. splendens* and lineage B.

![Projected positions of the six fish on the report PCA and genotypes at markers selected independently of the possible hybrid.](figures/lineages.png)

All six fish remain outside the default cohort. Interpret the projected position of lineage C cautiously because about 40% of its QC panel genotypes are missing.

## Excess imbalanced A/T calls in ornamental fish

Twelve ornamental fish from two sequencing submissions (DRA011821 and DRA012790) show excess A/T heterozygous calls with unequal read support across all 20 autosomes examined. These calls still account for 11.8–39.2% of all heterozygotes after standard filtering. The highest corresponding value outside PRJDB7253 is 5.3%.

![A/T heterozygotes and the imbalanced subset as percentages of all filtered heterozygotes in each fish.](figures/at-balance.png)

The concentration in one substitution class and sequencing project suggests a technical artefact. The percentage of imbalanced calls alone cannot establish how many are errors. All twelve fish fail QC. Analyses using the ornamental samples should check whether results are sensitive to filtering imbalanced A/T genotypes.
