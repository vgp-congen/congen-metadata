# *Balaenoptera physalus* · Sample QC

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Provenance (JSON)](provenance.json)

**84 of 99** samples in the default cohort across 4 populations. **86 of 99** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **99** |  |
| Individual WGS of this species | **99** |  |
| Pass QC | **86** | −13 failed QC |
| Wild or possibly wild | **86** |  |
| Eligible for selection | **85** | −1 withheld (see below) |
| Default cohort | **84** | −1 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **82** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| North Pacific (outside the Gulf of California) | 32 | 32 | 32 | 32 | 31 |
| Gulf of California | 20 | 20 | 20 | 19 | 19 |
| Iceland (North Atlantic) | 38 | 26 | 26 | 25 | 24 |
| Mediterranean | 6 | 6 | 6 | 6 | 6 |
| *Unassigned* | 3 | 2 | 2 | 2 | 2 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [SC950095 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439379/) (SAMN33439379) | Gulf of California | **Relatedness** | Close relative of BGC070605-08 Bp (high confidence). BGC070605-08 Bp was kept | [DEC19](decisions.md#dec19) |
| [F8901](https://www.ncbi.nlm.nih.gov/biosample/SAMN20133646/) (SAMN20133646) | Iceland (North Atlantic) | **QC failure** | duplicate with conflicting metadata: SAMN20193013 | [DEC16](decisions.md#dec16), [DEC27](decisions.md#dec27) |
| [F89018](https://www.ncbi.nlm.nih.gov/biosample/SAMN20133633/) (SAMN20133633) | Iceland (North Atlantic) | **QC failure** | QC fail: widespread allele-balance distortion and excess heterozygous calls concentrated in repetitive sequence (likely mapping artefacts) | [DEC29](decisions.md#dec29) |
| [F89019](https://www.ncbi.nlm.nih.gov/biosample/SAMN20133632/) (SAMN20133632) | Iceland (North Atlantic) | **QC failure** | QC fail: widespread allele-balance distortion and excess heterozygous calls concentrated in repetitive sequence (likely mapping artefacts) |  |
| [F8902](https://www.ncbi.nlm.nih.gov/biosample/SAMN20193013/) (SAMN20193013) | Iceland (North Atlantic) | **QC failure** | duplicate with conflicting metadata: SAMN20133646 | [DEC16](decisions.md#dec16), [DEC27](decisions.md#dec27) |
| [F89020](https://www.ncbi.nlm.nih.gov/biosample/SAMN20192972/) (SAMN20192972) | Iceland (North Atlantic) | **QC failure** | QC fail: widespread allele-balance distortion and excess heterozygous calls concentrated in repetitive sequence (likely mapping artefacts) |  |
| [F89030](https://www.ncbi.nlm.nih.gov/biosample/SAMN20193070/) (SAMN20193070) | Iceland (North Atlantic) | **QC failure** | QC fail: widespread allele-balance distortion and excess heterozygous calls concentrated in repetitive sequence (likely mapping artefacts) |  |
| [F89031](https://www.ncbi.nlm.nih.gov/biosample/SAMN20193124/) (SAMN20193124) | Iceland (North Atlantic) | **QC failure** | QC fail: widespread allele-balance distortion and excess heterozygous calls concentrated in repetitive sequence (likely mapping artefacts) |  |
| [F89032](https://www.ncbi.nlm.nih.gov/biosample/SAMN20322173/) (SAMN20322173) | Iceland (North Atlantic) | **QC failure** | QC fail: widespread allele-balance distortion and excess heterozygous calls concentrated in repetitive sequence (likely mapping artefacts) |  |
| [F89033](https://www.ncbi.nlm.nih.gov/biosample/SAMN20322261/) (SAMN20322261) | Iceland (North Atlantic) | **QC failure** | QC fail: widespread allele-balance distortion and excess heterozygous calls concentrated in repetitive sequence (likely mapping artefacts) |  |
| [F89035](https://www.ncbi.nlm.nih.gov/biosample/SAMN20322297/) (SAMN20322297) | Iceland (North Atlantic) | **DNA quality** | flag: DNA quality concern (excess low-fraction heterozygotes and minority-allele reads at homozygous sites, as in its failed high-volume batch). Check a read-level contamination estimate before use | [DEC14](decisions.md#dec14) |
| [F89036](https://www.ncbi.nlm.nih.gov/biosample/SAMN20325795/) (SAMN20325795) | Iceland (North Atlantic) | **QC failure** | QC fail: widespread allele-balance distortion and excess heterozygous calls concentrated in repetitive sequence (likely mapping artefacts) |  |
| [F89038](https://www.ncbi.nlm.nih.gov/biosample/SAMN20516725/) (SAMN20516725) | Iceland (North Atlantic) | **QC failure** | QC fail: widespread allele-balance distortion and excess heterozygous calls concentrated in repetitive sequence (likely mapping artefacts) |  |
| [F8908](https://www.ncbi.nlm.nih.gov/biosample/SAMN20858611/) (SAMN20858611) | Iceland (North Atlantic) | **QC failure** | QC fail: widespread allele-balance distortion and excess heterozygosity (likely mixed DNA) | [DEC13](decisions.md#dec13) |
| [Bph_4966_PE300_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN07201755/) (SAMN07201755) | — | **QC failure** | long-term cell line | [DEC10](decisions.md#dec10), [DEC11](decisions.md#dec11) |

<details>
<summary>Samples in the default cohort (84)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [01 08 99 PC#18 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439383/) (SAMN33439383) | Gulf of California | pass |
| [110403-85 Bp BLF](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439386/) (SAMN33439386) | Gulf of California | pass |
| [120300-02 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439377/) (SAMN33439377) | Gulf of California | pass |
| [200200-03 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439375/) (SAMN33439375) | Gulf of California | pass |
| [290200-01 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439376/) (SAMN33439376) | Gulf of California | pass |
| [310301-01 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439378/) (SAMN33439378) | Gulf of California | pass |
| [BGC070605-08 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439369/) (SAMN33439369) | Gulf of California | pass |
| [BGC120804-59 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439382/) (SAMN33439382) | Gulf of California | pass |
| [BGC150705-45 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439371/) (SAMN33439371) | Gulf of California | pass |
| [BGC160705-61 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439372/) (SAMN33439372) | Gulf of California | pass |
| [BGC230106-04 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439373/) (SAMN33439373) | Gulf of California | pass |
| [BGC250106-10 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439374/) (SAMN33439374) | Gulf of California | pass |
| [BGC300505-01 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439368/) (SAMN33439368) | Gulf of California | pass |
| [BGCBK05-13 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439384/) (SAMN33439384) | Gulf of California | pass |
| [BGCBK05-34 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439385/) (SAMN33439385) | Gulf of California | pass |
| [BGCI03-21 Bp 10110](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439387/) (SAMN33439387) | Gulf of California | pass |
| [BLA050704-65 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439381/) (SAMN33439381) | Gulf of California | pass |
| [BLA190604-21 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439380/) (SAMN33439380) | Gulf of California | pass |
| [SOC01](https://www.ncbi.nlm.nih.gov/biosample/SAMN48763568/) (SAMN48763568) | Gulf of California | pass |
| [F09025](https://www.ncbi.nlm.nih.gov/biosample/SAMN19876165/) (SAMN19876165) | Iceland (North Atlantic) | pass |
| [F09026](https://www.ncbi.nlm.nih.gov/biosample/SAMN19931250/) (SAMN19931250) | Iceland (North Atlantic) | pass with notes |
| [F09027](https://www.ncbi.nlm.nih.gov/biosample/SAMN19931247/) (SAMN19931247) | Iceland (North Atlantic) | pass |
| [F09028](https://www.ncbi.nlm.nih.gov/biosample/SAMN19945453/) (SAMN19945453) | Iceland (North Atlantic) | pass |
| [F09029](https://www.ncbi.nlm.nih.gov/biosample/SAMN19945452/) (SAMN19945452) | Iceland (North Atlantic) | pass |
| [F18003](https://www.ncbi.nlm.nih.gov/biosample/SAMN19945405/) (SAMN19945405) | Iceland (North Atlantic) | pass |
| [F18004](https://www.ncbi.nlm.nih.gov/biosample/SAMN19945396/) (SAMN19945396) | Iceland (North Atlantic) | pass |
| [F18006](https://www.ncbi.nlm.nih.gov/biosample/SAMN19986731/) (SAMN19986731) | Iceland (North Atlantic) | pass |
| [F18007](https://www.ncbi.nlm.nih.gov/biosample/SAMN19986730/) (SAMN19986730) | Iceland (North Atlantic) | pass |
| [F18008](https://www.ncbi.nlm.nih.gov/biosample/SAMN19986687/) (SAMN19986687) | Iceland (North Atlantic) | pass |
| [F18009](https://www.ncbi.nlm.nih.gov/biosample/SAMN20060781/) (SAMN20060781) | Iceland (North Atlantic) | pass |
| [F18011](https://www.ncbi.nlm.nih.gov/biosample/SAMN20061546/) (SAMN20061546) | Iceland (North Atlantic) | pass |
| [F18013](https://www.ncbi.nlm.nih.gov/biosample/SAMN20061548/) (SAMN20061548) | Iceland (North Atlantic) | pass |
| [F18014](https://www.ncbi.nlm.nih.gov/biosample/SAMN20078045/) (SAMN20078045) | Iceland (North Atlantic) | pass |
| [F18015](https://www.ncbi.nlm.nih.gov/biosample/SAMN20133549/) (SAMN20133549) | Iceland (North Atlantic) | pass |
| [F8903](https://www.ncbi.nlm.nih.gov/biosample/SAMN20516737/) (SAMN20516737) | Iceland (North Atlantic) | pass |
| [F8905](https://www.ncbi.nlm.nih.gov/biosample/SAMN20516739/) (SAMN20516739) | Iceland (North Atlantic) | pass |
| [F8907](https://www.ncbi.nlm.nih.gov/biosample/SAMN20858610/) (SAMN20858610) | Iceland (North Atlantic) | pass |
| [F8910](https://www.ncbi.nlm.nih.gov/biosample/SAMN26364551/) (SAMN26364551) | Iceland (North Atlantic) | pass |
| [F8911](https://www.ncbi.nlm.nih.gov/biosample/SAMN27397966/) (SAMN27397966) | Iceland (North Atlantic) | pass |
| [F8912](https://www.ncbi.nlm.nih.gov/biosample/SAMN27397976/) (SAMN27397976) | Iceland (North Atlantic) | pass |
| [F8913](https://www.ncbi.nlm.nih.gov/biosample/SAMN27397977/) (SAMN27397977) | Iceland (North Atlantic) | pass |
| [F8914](https://www.ncbi.nlm.nih.gov/biosample/SAMN27397978/) (SAMN27397978) | Iceland (North Atlantic) | pass |
| [F8916](https://www.ncbi.nlm.nih.gov/biosample/SAMN27398037/) (SAMN27398037) | Iceland (North Atlantic) | pass |
| [F8918](https://www.ncbi.nlm.nih.gov/biosample/SAMN27398039/) (SAMN27398039) | Iceland (North Atlantic) | pass |
| [MED02](https://www.ncbi.nlm.nih.gov/biosample/SAMN48763556/) (SAMN48763556) | Mediterranean | pass |
| [MED03](https://www.ncbi.nlm.nih.gov/biosample/SAMN48763557/) (SAMN48763557) | Mediterranean | pass |
| [MED05](https://www.ncbi.nlm.nih.gov/biosample/SAMN48763559/) (SAMN48763559) | Mediterranean | pass |
| [MED08](https://www.ncbi.nlm.nih.gov/biosample/SAMN48763562/) (SAMN48763562) | Mediterranean | pass |
| [MED10](https://www.ncbi.nlm.nih.gov/biosample/SAMN48763564/) (SAMN48763564) | Mediterranean | pass |
| [MED11](https://www.ncbi.nlm.nih.gov/biosample/SAMN48763565/) (SAMN48763565) | Mediterranean | pass |
| [BCFW06-05](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439350/) (SAMN33439350) | North Pacific (outside the Gulf of California) | pass |
| [BCFW07-09](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439351/) (SAMN33439351) | North Pacific (outside the Gulf of California) | pass |
| [BCFW98-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439352/) (SAMN33439352) | North Pacific (outside the Gulf of California) | pass |
| [CP030801.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439339/) (SAMN33439339) | North Pacific (outside the Gulf of California) | pass |
| [CP030808.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439340/) (SAMN33439340) | North Pacific (outside the Gulf of California) | pass |
| [CP030811.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439341/) (SAMN33439341) | North Pacific (outside the Gulf of California) | pass |
| [DSJ010804.03](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439354/) (SAMN33439354) | North Pacific (outside the Gulf of California) | pass |
| [DSJ010903.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439366/) (SAMN33439366) | North Pacific (outside the Gulf of California) | pass |
| [DSJ010904.07](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439367/) (SAMN33439367) | North Pacific (outside the Gulf of California) | pass |
| [DSJ011108.02](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439355/) (SAMN33439355) | North Pacific (outside the Gulf of California) | pass |
| [DSJ051110.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439356/) (SAMN33439356) | North Pacific (outside the Gulf of California) | pass |
| [DSJ140820.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439362/) (SAMN33439362) | North Pacific (outside the Gulf of California) | pass |
| [DSJ140822.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439365/) (SAMN33439365) | North Pacific (outside the Gulf of California) | pass |
| [DSJ140901.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439363/) (SAMN33439363) | North Pacific (outside the Gulf of California) | pass |
| [DSJ140919.03](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439358/) (SAMN33439358) | North Pacific (outside the Gulf of California) | pass |
| [DSJ140921.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439359/) (SAMN33439359) | North Pacific (outside the Gulf of California) | pass |
| [DSJ141012.08](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439360/) (SAMN33439360) | North Pacific (outside the Gulf of California) | pass |
| [DSJ960803.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439353/) (SAMN33439353) | North Pacific (outside the Gulf of California) | pass |
| [FinWhale-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN02192672/) (SAMN02192672) | North Pacific (outside the Gulf of California) | pass |
| [FinWhale-02](https://www.ncbi.nlm.nih.gov/biosample/SAMN04486080/) (SAMN04486080) | North Pacific (outside the Gulf of California) | pass |
| [MAC020710.06](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439338/) (SAMN33439338) | North Pacific (outside the Gulf of California) | pass |
| [MAC040711.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439342/) (SAMN33439342) | North Pacific (outside the Gulf of California) | pass |
| [MAC040713.06](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439343/) (SAMN33439343) | North Pacific (outside the Gulf of California) | pass |
| [MAC040713.07](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439344/) (SAMN33439344) | North Pacific (outside the Gulf of California) | pass |
| [MAC040714.11](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439345/) (SAMN33439345) | North Pacific (outside the Gulf of California) | pass |
| [MAC040715.02](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439346/) (SAMN33439346) | North Pacific (outside the Gulf of California) | pass |
| [MAC040724.18](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439347/) (SAMN33439347) | North Pacific (outside the Gulf of California) | pass |
| [MAC041006.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439348/) (SAMN33439348) | North Pacific (outside the Gulf of California) | pass |
| [MAC041006.05](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439349/) (SAMN33439349) | North Pacific (outside the Gulf of California) | pass |
| [MAC050707.01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439364/) (SAMN33439364) | North Pacific (outside the Gulf of California) | pass with notes |
| [MAC090930.59](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439357/) (SAMN33439357) | North Pacific (outside the Gulf of California) | pass |
| [Sample2549](https://www.ncbi.nlm.nih.gov/biosample/SAMN23245407/) (SAMN23245407) | North Pacific (outside the Gulf of California) | pass |
| [BGC070705-04 Bp](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439370/) (SAMN33439370) | — | pass |
| [METR-20170522-PHY-01](https://www.ncbi.nlm.nih.gov/biosample/SAMN33439361/) (SAMN33439361) | — | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 83 pass · 2 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **82 of 84** samples in the default cohort.

**F09026** (SAMN19931250) · pass with notes · in the default cohort  
DNA quality note: raw calls show more minority-allele reads at homozygous sites and slightly more low-fraction heterozygotes than its SciLifeLab batch, while filtered heterozygosity is ordinary

**F89035** (SAMN20322297) · pass with concern · outside the cohort  
flag: DNA quality concern (excess low-fraction heterozygotes and minority-allele reads at homozygous sites, as in its failed high-volume batch). Check a read-level contamination estimate before use

**MAC050707.01** (SAMN33439364) · pass with notes · in the default cohort  
DNA quality note: uneven coverage leaves fewer genotypes passing depth filters than its peers, while allele-balance diagnostics are ordinary

## Sampling locations

![Sampling positions of the biopsied and caught whales: Iceland, the Eastern North Pacific coast and the Gulf of California have coordinates; Mediterranean, stranded and cultured samples have none.](figures/map.png)

Sampling positions of the biopsied and caught whales: Iceland, the Eastern North Pacific coast and the Gulf of California have coordinates; Mediterranean, stranded and cultured samples have none.

14 of 99 samples have no coordinates and are not shown (Mediterranean 6, Gulf of California 4, North Pacific (outside the Gulf of California) 3, unassigned 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 (21% of variance) separates the North Atlantic (Iceland, Mediterranean) from the North Pacific; PC2 (9%) separates the Gulf of California from the Eastern North Pacific, with the two about 50% admixed whales between. PC3 and PC4 (about 1% each) each pick out one recorded third-degree ENP pair. Hollow markers are projected.](figures/pca.png)

PC1 (21% of variance) separates the North Atlantic (Iceland, Mediterranean) from the North Pacific; PC2 (9%) separates the Gulf of California from the Eastern North Pacific, with the two about 50% admixed whales between. PC3 and PC4 (about 1% each) each pick out one recorded third-degree ENP pair. Hollow markers are projected.

84 fitted, 1 projected, 14 not in the PCA. 39,507 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![One same-genome pair (F8901/F8902, both dropped) and one Gulf of California parent-offspring pair; a few weaker GOC links are recorded only. High-KING leads with F8908 and the failed 1989 runs come from their distorted genotypes.](figures/relatedness.png)

One same-genome pair (F8901/F8902, both dropped) and one Gulf of California parent-offspring pair; a few weaker GOC links are recorded only. High-KING leads with F8908 and the failed 1989 runs come from their distorted genotypes.

4851 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 3 measured samples are assigned to no population; their pairs are shown separately.

[4851 of 4851 possible pairs (TSV)](kinship.tsv) among 99 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Filtered F against genotype depth: the Gulf of California whales are far more homozygous than the rest (a small isolated population); the failed 1989 high-volume runs and F8908 sit below the Icelandic cluster because of excess, distorted heterozygosity.](figures/heterozygosity.png)

Filtered F against genotype depth: the Gulf of California whales are far more homozygous than the rest (a small isolated population); the failed 1989 high-volume runs and F8908 sit below the Icelandic cluster because of excess, distorted heterozygosity.

99 of 99 samples have filtered estimates. Pipeline F is available for 99 of them.

## Pacific

![Pacific](figures/pacific.png)

## Repeats

![Repeats](figures/repeats.png)

## Sex

![Sex](figures/sex.png)

## Populations

### North Pacific (outside the Gulf of California)

32 samples. P2 "Eastern North Pacific" (ENP) population: all 30 ENP biopsies form one cluster at ADMIXTURE K = 2 [P2:Sampling, population structure, and differentiation], with some Alaska differentiation within it; filtered KING here near 0 within the group (median -0.010) against about -0.46 with the Gulf of California. The stranded US west coast whale (P4), the Korean accidentally killed whale (P5) and the DNA Zoo stranding sample join it by genetics alone (KING near 0 with ENP whales, kinship/pairs_stats.tsv); their own localities are unknown or unstated, and the Korean whale may come from the western North Pacific. ENPCA01 carries over 25% Gulf of California ancestry (P2) and is kept here as P2 does. ENPCA09 (about 50% admixed) is left unassigned.

### Gulf of California

20 samples. P2 "Gulf of California, Mexico (GOC)" population, "a naturally small population" separated from ENP at K = 2 [P2:Sampling, population structure, and differentiation]; here within-GOC KING median -0.009 against about -0.46 with ENP, and much lower heterozygosity (filtered F about 0.42 against 0.09 for ENP). SOC01, sampled in Bahía de La Paz in 2018 [P3:Table S2], has the same genetic profile (KING near 0 with GOC whales). P3 found one of its Sea of Cortez animals clustering with the North Pacific; SOC01 is not that animal. Several GOC whales are related ([DEC19](decisions.md#dec19), [DEC20](decisions.md#dec20)). GOC010 (about 50% admixed) is left unassigned.

### Iceland (North Atlantic)

38 samples. P1 whaling catches from Icelandic waters, analysed by P1 as one North Atlantic population sampled in 1989, 2009 and 2018 [P1:Sampling, DNA Isolation, and Sequencing]; within-Iceland KING median 0.000 among samples with ordinary DNA. Membership is independent of QC: the failing 1989 samples are listed because their records place them here. P3 separates Iceland from Svalbard and the Mediterranean in its North Atlantic PCA [P3:Population Structure].

### Mediterranean

6 samples. P3: "Mediterranean fin whales form a distinct genetic cluster, they are not completely isolated from North Atlantic populations" [BP(PRJNA1268741)], with a resident subpopulation and a separate demographic history [P3:Population Structure]. Here the Mediterranean and Icelandic whales are close (between-group KING median -0.013 against 0.000 within Iceland), so the split rests on P3's larger sample. MED11 is one of P3's three admixed MED animals.

[Sample notes for *Balaenoptera physalus*](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
