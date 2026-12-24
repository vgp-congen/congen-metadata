# Sample provenance, coverage and sex chromosomes in the taiga bean goose

## Uneven sequencing coverage

> [!WARNING]
> Mean sequencing depth substantially overstates usable coverage for several birds. Check regional coverage and genotype quality before analyses sensitive to heterozygote dropout.

Several birds sequenced by [Ottenburghs et al. (2020)](https://doi.org/10.1038/s41437-020-0322-z) show a strong dependence of sequencing depth on chromosome GC content. The large, relatively GC-poor chromosomes receive substantially less coverage than the smaller, GC-rich chromosomes.

The effect is particularly pronounced in three individuals.

| Individual | Mean depth | Median genotype depth | Median depths on chromosomes 1–7 | QC genotypes retained |
|---|---:|---:|---:|---:|
| AnFa01U03 (SAMEA6505025) | 27.1× | 6× | 3–5× | 11% |
| AnFa01U09 (SAMEA6505031) | 25.6× | 9× | 6–8× | 31% |
| AnFa01U04 (SAMEA6505026) | 20.9× | 11× | 7–10× | 43% |

The last column gives the fraction of autosomal QC panel genotypes retained under standard kinship filtering.

![Coverage increases with chromosome GC content in several birds. U03 has the lowest genotype retention despite its high mean depth.](figures/depth.png)

In AnFa01U03, the apparent inbreeding coefficient falls from 0.258 to −0.047 after genotype filtering, consistent with substantial heterozygote dropout at low depth. Among 2,091 called heterozygotes with genotype quality ≥20 and 61–120 reads supporting either allele, 95.4% have alternate allele fractions between 30% and 70%. This suggests that well-covered regions can yield useful genotypes. It tells us little about missed heterozygotes elsewhere.

All three birds remain in the default cohort. We recommend checking regional callability, applying appropriate genotype filters and evaluating sensitivity to their exclusion, particularly for analyses of inbreeding, heterozygosity and demographic history.

## Sex chromosome interpretation

> [!IMPORTANT]
> The reference assembly is male (ZZ) and lacks an assembled W chromosome. A local excess of heterozygous calls on Z can obscure sex differences in chromosome-wide summaries.

Three individuals, **AnFa01U03, AnFa01U04 and AnFa01U06** (SAMEA6505025, SAMEA6505026 and SAMEA6505028), show a shared pattern consistent with female (ZW) genotypes.

![U03, U04 and U06 share a peak of heterozygous calls near the beginning of Z and have lower relative depth and heterozygosity beyond 15 Mb.](figures/z.png)

Beyond 15 Mb on Z (OZ252503.1), only 6–7% of called QC genotypes in these three birds are heterozygous. Depth is also reduced relative to chromosomes 1–7. Near the beginning of Z, the same three birds instead share an excess of heterozygous calls.

At 221 of 1,532 QC SNPs between 2.4 and 15 Mb, all three are heterozygous and all seven remaining birds are homozygous for the reference allele. At 113 of these sites, all ten birds have genotype quality ≥20. The same pattern occurs at just 17 of 3,238 sites beyond 15 Mb.

Reads from homologous W chromosome sequence could map to Z in females. The QC panel alone cannot establish the cause or locate a recombination boundary. These sex assignments are provisional. We recommend sex-aware processing before using Z chromosome genotypes.

## Sample identity and the captive taiga bean goose

[BioSample SAMEA104378308](https://www.ebi.ac.uk/ena/browser/view/SAMEA104378308), labelled AnFa01U01, appears to contain sequencing runs from two different individuals.

- The 2016 runs (ERR2193528–ERR2193530) correspond to a captive bird from Collection Müskens described by [Ottenburghs et al. (2016)](https://doi.org/10.1016/j.ympev.2016.05.021).
- A later run, [ERR3849979](https://www.ebi.ac.uk/ena/browser/view/ERR3849979), appears to correspond to Swedish museum specimen NRM 20006276, collected in 1986 and described in the 2020 study.

**This dataset contains only the 2016 runs for AnFa01U01.** The Swedish collection locality should therefore be left off this genotype sample.

![U01 has a long run of homozygosity on chromosome 1. Other regions retain heterozygotes but have very few homozygous alternate calls.](figures/u01.png)

The captive bird has a filtered inbreeding coefficient of 0.263 and long stretches of homozygosity, including approximately 40 Mb on chromosome 1. Elsewhere, extended regions retain ordinary heterozygosity but contain very few homozygous alternate genotypes.

The latter pattern suggests that this bird shares long haplotypes with the reference individual, sampled at the Wildfowl & Wetlands Trust in England. Recent shared ancestry within captive stock is a plausible explanation. The relationship has not been established.

## Population and sampling considerations

The default cohort contains eight taiga bean geese. Seven were sampled on migration in Finland. The eighth, AnFa01U02 (SAMEA6505024), is a [museum specimen](https://www.gbif.org/occurrence/4995753229) collected in December 1996 whose collection locality is unknown. The study describes sampling hunted migrants, but its reported tissue collection dates of 2010–2013 postdate this specimen. We classify it as possibly wild. Its genetic similarity to the Finnish migrants supports grouping it with them.

The eight birds show little evidence of genetic subdivision or close relatedness. We treat them as one population for exploratory population genetic analyses. Their breeding origins are unknown.

Two birds held in captivity are excluded from the default cohort, including one recorded as tundra bean goose (*Anser serrirostris*).
