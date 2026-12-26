# Sample notes for *Balaenoptera physalus*

## Excess heterozygosity in Icelandic samples

Nine high-volume sequencing runs from the 1989 Icelandic collection show substantial excess heterozygosity and allele-balance distortion across all 21 autosomes.

Follow-up analysis of the sequencing reads suggests that these libraries disproportionately represent repetitive sequences, with reads mapping to incorrect copies of those sequences. Heterozygosity is 1.81–2.23 times the comparison group median at soft-masked sites, but only 0.99–1.08 times the median elsewhere.

![Heterozygosity relative to Icelandic controls at soft-masked and unmasked sites in 38 Icelandic libraries.](figures/repeats.png)

An estimated 22–41% of filtered heterozygous calls in these nine samples are excess calls. All nine fail QC. Alternative mapping or site-filtering approaches might recover useful genotypes from these libraries.

F8908 (`SAMN20858611`) shows a different pattern, with elevated heterozygosity in both repetitive and non-repetitive sequence. Read-level evidence supports a substantial contribution of DNA from another fin whale. This sample also fails QC.

## Sex chromosome anomalies

Three individuals retained in the default cohort warrant attention in analyses involving sex chromosomes.

| Individual | Recorded sex | Genomic observation |
|---|---|---|
| F8903 (`SAMN20516737`) | Male | Female-like X depth and heterozygosity, negligible Y coverage |
| ENPAK27 (`SAMN33439346`) | Female | Male-like X depth and Y coverage |
| F09027 (`SAMN19931247`) | Male | Female-like X depth and heterozygosity alongside male-like Y coverage |

![X depth, X heterozygosity and Y coverage for the three focal whales and 62 comparison whales.](figures/sex.png)

F09027 is particularly unusual. Its X chromosome depth equals its autosomal depth, and it carries heterozygous genotypes at 153 of 2,817 callable X markers selected for an absence of heterozygosity in comparison males. It also has genotype calls at 183 of 203 Y markers selected for high call rates in males and low call rates in females.

This combination is consistent with an XXY chromosome complement, although confirmation would require further investigation. Its autosomal genotypes appear ordinary.

Recorded sex is preserved for all three individuals. Analyses requiring reliable sex assignments or conventional XX/XY chromosome complements should consider excluding them.

## Population structure and admixture in the North Pacific

The Gulf of California population is strongly differentiated from other North Pacific fin whales. Three individuals show intermediate ancestry, consistent with the findings of [Nigenda-Morales et al. (2023)](https://doi.org/10.1038/s41467-023-40052-z).

![Principal components of the default cohort, with the three Pacific whales of intermediate ancestry labelled by their published identifiers.](figures/pacific.png)

ENPCA09 (`SAMN33439361`) and GOC010 (`SAMN33439370`) have approximately equal ancestry from the two populations and are left unassigned. ENPCA01 (`SAMN33439353`) has a smaller contribution of Gulf of California ancestry and retains its North Pacific assignment.

All three individuals are retained in the default cohort. Analyses assuming discrete populations without recent admixture should consider excluding them.
