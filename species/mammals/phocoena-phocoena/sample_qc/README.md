# *Phocoena phocoena* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**61 of 70** samples in the default cohort across 6 populations. **65 of 70** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **70** |  |
| Individual WGS of this species | **70** |  |
| Pass QC | **65** | −5 failed QC |
| Wild or possibly wild | **65** |  |
| Eligible for selection | **62** | −3 withheld (see below) |
| Default cohort | **61** | −1 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **59** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| North Atlantic | 26 | 22 | 22 | 22 | 21 |
| Belt Sea | 26 | 26 | 26 | 23 | 23 |
| Proper Baltic Sea | 3 | 3 | 3 | 3 | 3 |
| Black Sea (P. p. relicta) | 5 | 5 | 5 | 5 | 4 |
| North Pacific | 2 | 2 | 2 | 2 | 2 |
| Iberia | 1 | 1 | 1 | 1 | 1 |
| *Unassigned* | 7 | 6 | 6 | 5 | 5 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [B22-15](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664767/) (SAMN36664767) | Belt Sea | **DNA quality** | flag: DNA quality concern (excess low-fraction X heterozygotes in a male and a genome-wide allele-balance shift, consistent with DNA from a second individual). Check read-level mixture, e.g. a minor mitochondrial haplotype or a contamination estimate from the BAM |  |
| [B41-14](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664770/) (SAMN36664770) | Belt Sea | **Relatedness** | Close relative of A2020-05733 (high confidence). A2020-05733 was kept | [DEC7](decisions.md#dec7) |
| [B58-15](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664773/) (SAMN36664773) | Belt Sea | **DNA quality** | flag: DNA quality concern (genome-wide allele-balance distortion and other-allele reads at homozygous calls, consistent with DNA from a second individual). Check read-level mixture, e.g. a minor mitochondrial haplotype or a contamination estimate from the BAM |  |
| [0cbb8218-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533081/) (SAMEA5533081) | North Atlantic | **QC failure** | duplicate of SAMEA5533082 |  |
| [0d16388e-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533084/) (SAMEA5533084) | North Atlantic | **QC failure** | duplicate of SAMEA5533082 |  |
| [0d33c55c-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533085/) (SAMEA5533085) | North Atlantic | **QC failure** | duplicate of SAMEA5533082 |  |
| [0d7330b6-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533087/) (SAMEA5533087) | North Atlantic | **QC failure** | duplicate of SAMEA5533082 |  |
| [A2016-05647](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664762/) (SAMN36664762) | — | **DNA quality** | flag: DNA quality concern (genome-wide allele-balance distortion and other-allele reads at homozygous calls, consistent with DNA from a second individual). Check read-level mixture, e.g. a minor mitochondrial haplotype or a contamination estimate from the BAM |  |
| [A2016-05698](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664763/) (SAMN36664763) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.58); depth below 5× (3.0×) | [DEC18](decisions.md#dec18) |

<details>
<summary>Samples in the default cohort (61)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [1752](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664722/) (SAMN36664722) | Belt Sea | pass |
| [1927](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664723/) (SAMN36664723) | Belt Sea | pass |
| [20565](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664733/) (SAMN36664733) | Belt Sea | pass |
| [21206](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664736/) (SAMN36664736) | Belt Sea | pass |
| [5023](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664727/) (SAMN36664727) | Belt Sea | pass |
| [5058](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664728/) (SAMN36664728) | Belt Sea | pass |
| [5067](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664729/) (SAMN36664729) | Belt Sea | pass |
| [5077](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664731/) (SAMN36664731) | Belt Sea | pass |
| [5092](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664732/) (SAMN36664732) | Belt Sea | pass |
| [A1986-05229](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664756/) (SAMN36664756) | Belt Sea | pass |
| [A1993-05153](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664758/) (SAMN36664758) | Belt Sea | pass |
| [A1997-05187](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664760/) (SAMN36664760) | Belt Sea | pass |
| [A2020-05733](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664766/) (SAMN36664766) | Belt Sea | pass |
| [B23-15](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664768/) (SAMN36664768) | Belt Sea | pass |
| [B34-13](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664769/) (SAMN36664769) | Belt Sea | pass |
| [B43-15](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664771/) (SAMN36664771) | Belt Sea | pass |
| [B50-14](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664772/) (SAMN36664772) | Belt Sea | pass |
| [B75-14](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664774/) (SAMN36664774) | Belt Sea | pass |
| [C1990-03105](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664777/) (SAMN36664777) | Belt Sea | pass |
| [C2004-5009](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664779/) (SAMN36664779) | Belt Sea | pass |
| [C2009-04450](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664781/) (SAMN36664781) | Belt Sea | pass |
| [Pol-58](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664787/) (SAMN36664787) | Belt Sea | pass |
| [Pol-68](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664788/) (SAMN36664788) | Belt Sea | pass |
| [02001](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664737/) (SAMN36664737) | Black Sea (P. p. relicta) | pass with notes |
| [03005](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664738/) (SAMN36664738) | Black Sea (P. p. relicta) | pass |
| [03014](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664739/) (SAMN36664739) | Black Sea (P. p. relicta) | pass |
| [03017](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664740/) (SAMN36664740) | Black Sea (P. p. relicta) | pass |
| [03032](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664741/) (SAMN36664741) | Black Sea (P. p. relicta) | pass |
| [No-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664785/) (SAMN36664785) | Iberia | pass |
| [0cd7326a-4eeb-11e9-9de7-68b59976a384](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5533082/) (SAMEA5533082) | North Atlantic | pass |
| [19LN834](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664743/) (SAMN36664743) | North Atlantic | pass |
| [2016N054](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664744/) (SAMN36664744) | North Atlantic | pass |
| [2017N009](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664745/) (SAMN36664745) | North Atlantic | pass |
| [2017N013](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664747/) (SAMN36664747) | North Atlantic | pass |
| [2017N036](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664748/) (SAMN36664748) | North Atlantic | pass |
| [20773](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664734/) (SAMN36664734) | North Atlantic | pass |
| [21069](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664735/) (SAMN36664735) | North Atlantic | pass |
| [4993](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664724/) (SAMN36664724) | North Atlantic | pass |
| [4996](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664725/) (SAMN36664725) | North Atlantic | pass with notes |
| [96-012](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664750/) (SAMN36664750) | North Atlantic | pass |
| [C2004-5008](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664778/) (SAMN36664778) | North Atlantic | pass |
| [C2007-08047](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664780/) (SAMN36664780) | North Atlantic | pass |
| [C2012-00016](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664782/) (SAMN36664782) | North Atlantic | pass |
| [NHV1-2019-29-11](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664783/) (SAMN36664783) | North Atlantic | pass |
| [NMA13-33-4F](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664784/) (SAMN36664784) | North Atlantic | pass |
| [No-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664786/) (SAMN36664786) | North Atlantic | pass |
| [Pp040801](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664791/) (SAMN36664791) | North Atlantic | pass |
| [Pp130701s](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664792/) (SAMN36664792) | North Atlantic | pass |
| [Pp160702](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664793/) (SAMN36664793) | North Atlantic | pass |
| [Pp180701](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664794/) (SAMN36664794) | North Atlantic | pass |
| [Pp2002-02s](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664795/) (SAMN36664795) | North Atlantic | pass |
| [PhoPho_1_DISCOVAR](https://www.ncbi.nlm.nih.gov/biosample/SAMN07678060/) (SAMN07678060) | North Pacific | pass |
| [Sample2486](https://www.ncbi.nlm.nih.gov/biosample/SAMN14122076/) (SAMN14122076) | North Pacific | pass |
| [A1984-05087](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664754/) (SAMN36664754) | Proper Baltic Sea | pass |
| [A1993-05175](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664759/) (SAMN36664759) | Proper Baltic Sea | pass |
| [Pol-72](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664789/) (SAMN36664789) | Proper Baltic Sea | pass |
| [98-028](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664752/) (SAMN36664752) | — | pass |
| [A1984-05062](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664753/) (SAMN36664753) | — | pass |
| [A1986-05214](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664755/) (SAMN36664755) | — | pass |
| [A2019-05574](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664764/) (SAMN36664764) | — | pass |
| [C1989-05720](https://www.ncbi.nlm.nih.gov/biosample/SAMN36664776/) (SAMN36664776) | — | pass |

</details>

## Open questions

1 question is still open. The interim answers below are applied in these tables until a decision is made.

| Decision | Question | Interim answer | Samples |
| --- | --- | --- | --- |
| [DEC11](decisions.md#dec11) | Should the Black Sea (P. p. relicta) samples, the two Pacific-like samples and the divergent Iberian animal carry flag: genetically divergent, which withholds them from the default cohort? | interim: no flag. Their divergence matches documented subspecies or population structure (records and P1 name relicta; P1 names the DNA Zoo animal a Pacific vomerina and reports one distinct Iberian individual); they are assigned their own populations and stay in the default cohort. The independent reviewer read the flag as required for all eight (genetics sets them apart at the same magnitude), noting the rule question | 8 |

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 60 pass · 2 pass with notes · 3 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **59 of 61** samples in the default cohort.

**02001** (SAMN36664737) · pass with notes · in the default cohort  
recorded subspecies: relicta; DNA quality note: allele-balance shift about twice that of the other Black Sea samples, from few heterozygotes, heterozygosity and X chromosome match them

**4996** (SAMN36664725) · pass with notes · in the default cohort  
recorded subspecies: phocoena; DNA quality note: allele-balance shift and mixed reads at homozygous calls modestly above depth-matched peers, heterozygosity, X chromosome and other diagnostics ordinary

**A2016-05647** (SAMN36664762) · pass with concern · outside the cohort  
recorded subspecies: phocoena; flag: DNA quality concern (genome-wide allele-balance distortion and other-allele reads at homozygous calls, consistent with DNA from a second individual). Check read-level mixture, e.g. a minor mitochondrial haplotype or a contamination estimate from the BAM

**B22-15** (SAMN36664767) · pass with concern · outside the cohort  
recorded subspecies: phocoena; flag: DNA quality concern (excess low-fraction X heterozygotes in a male and a genome-wide allele-balance shift, consistent with DNA from a second individual). Check read-level mixture, e.g. a minor mitochondrial haplotype or a contamination estimate from the BAM

**B58-15** (SAMN36664773) · pass with concern · outside the cohort  
recorded subspecies: phocoena; flag: DNA quality concern (genome-wide allele-balance distortion and other-allele reads at homozygous calls, consistent with DNA from a second individual). Check read-level mixture, e.g. a minor mitochondrial haplotype or a contamination estimate from the BAM

## Sampling locations

![Bycatch and stranding positions from Celemín et al. 2023; the two Pacific-like samples and the UK-stranded PORPD0001 libraries have no coordinates and are listed beside the map. Colour shows the proposed populations.](figures/map.png)

Bycatch and stranding positions from Celemín et al. 2023; the two Pacific-like samples and the UK-stranded PORPD0001 libraries have no coordinates and are listed beside the map. Colour shows the proposed populations.

7 of 70 samples have no coordinates and are not shown (North Atlantic 5, North Pacific 2). Marker size shows the number of samples at a site.

## Population structure

![Axis 1 separates the Black Sea subspecies, axis 2 the two Pacific samples, axis 3 the Baltic from the Atlantic (the Iberian No-2 beyond the Atlantic end), axis 4 the three Proper Baltic animals, which are also linked by distant kinship.](figures/pca.png)

Axis 1 separates the Black Sea subspecies, axis 2 the two Pacific samples, axis 3 the Baltic from the Atlantic (the Iberian No-2 beyond the Atlantic end), axis 4 the three Proper Baltic animals, which are also linked by distant kinship.

61 fitted, 1 projected, 8 not in the PCA. 39,034 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Five libraries of one stranded porpoise form the same-genome cluster; one parent-offspring pair (A2020-05733 and B41-14) costs B41-14; three distant ties are recorded but cost nothing.](figures/relatedness.png)

Five libraries of one stranded porpoise form the same-genome cluster; one parent-offspring pair (A2020-05733 and B41-14) costs B41-14; three distant ties are recorded but cost nothing.

2346 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 6 measured samples are assigned to no population; their pairs are shown separately.

[2346 of 2415 possible pairs (TSV)](kinship.tsv) among 70 samples were measured. 69 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth and missingness

![All samples but A2016-05698 (2.95x, f_miss 0.58) pass the depth and missingness criteria; rings mark the three DNA quality concerns and reviewer flags.](figures/qc.png)

All samples but A2016-05698 (2.95x, f_miss 0.58) pass the depth and missingness criteria; rings mark the three DNA quality concerns and reviewer flags.

70 of 70 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F is high for the Black Sea, Pacific and Iberian samples because allele frequencies come from an Atlantic-dominated cohort, and for inbred Pol-58 and Pol-72; it is not a quality signal. Pipeline F (right) is strongly negative for A2016-05647, one of the DNA quality concerns.](figures/heterozygosity.png)

Filtered F is high for the Black Sea, Pacific and Iberian samples because allele frequencies come from an Atlantic-dominated cohort, and for inbred Pol-58 and Pol-72; it is not a quality signal. Pipeline F (right) is strongly negative for A2016-05647, one of the DNA quality concerns.

69 of 70 samples have filtered estimates. Pipeline F is available for 69 of them.

## Populations

### North Atlantic

26 samples. P1 finds one Atlantic cluster spanning eastern Canada, Iceland, the Barents Sea and the North Sea ("three distinct populations within P.p. phocoena: Atlantic, Belt Sea and Proper Baltic Sea") [P1:Abstract], and P5 notes genomic data suggest both sides of the Atlantic form "a single panmictic unit" [P5:Introduction]. Members are the PRJNA997110 animals whose record ecotype gives the authors' assignment "Atlantic" (including C2004-5008, the Latvian bycatch P1 reports as clustering with the Atlantic ones), plus two placed here by genotype: No-5 (record ecotype "Iberia", but it sits with the Atlantic animals on report PCA axis 3 and has KING near zero with North Sea animals, [DEC16](decisions.md#dec16)) and the UK-stranded PORPD0001 genome (five copies; Atlantic end of axis 3). Internal structure across the ocean is weak; Treemix could not resolve Canada, Iceland and Barents Sea [P1:Results 3.2].

### Belt Sea

26 samples. P1 and P5 identify a Belt Sea population distinct from the North Sea/Atlantic (separate demographic history: it diverged first from an ancestral North Sea population, Fst about 0.015 to the North Sea) [P1:Results 3.1] [P5:Results]. Members carry the authors' assignment "Belt Sea" in the record ecotype, which includes Pol-58, Pol-68 and C2004-5009 sampled in Proper Baltic waters; all fitted members lie at the Baltic end of report PCA axis 3. A2016-05698 is left out: the authors discarded it before clustering and it has no usable genotypes. Pol-58 is inbred (filtered F 0.28) but clusters here.

### Proper Baltic Sea

3 samples. The three animals the authors place in the separate Proper Baltic cluster (record ecotype "Proper Baltic Sea"; P1: K4 "isolated the same three PBS samples from the remainder of the Baltic" [P1:Results 3.1]); P5 confirms a distinct Proper Baltic population with an independent SNP panel and demographic modelling, Fst about 0.035-0.04 to the others [P5:Results]. Limitation: in these data the three share elevated kinship (A1984-05087/A1993-05175 second degree, [DEC8](decisions.md#dec8)), and report PCA axis 4 separating them may partly reflect that tie; the population itself rests on P1 and P5.

### Black Sea (P. p. relicta)

5 samples. Recorded subspecies relicta and P1 subspecies split [P1:Abstract]; report PCA axis 1 (9% of variance) separates all five from every other sample; low heterozygosity and inbreeding as P1 reports. A strongly differentiated, isolated population.

### North Pacific

2 samples. P1 describes the DNA Zoo animal (SAMN14122076) as "a Pacific Harbour porpoise (P.p. vomeria)" [P1:Methods 2.2]. BS71 (SAMN07678060) is placed with it by genotype: the two are unrelated members of one population (filtered KING -0.031, IBS0 0.023) and together form report PCA axis 2, far from all Atlantic, Baltic and Black Sea samples (KING about -0.55 and -1.25). The membership of BS71 is a genetic inference; its locality is unknown.

### Iberia

1 samples. P1: "The first principal axis ... separates the BLS and one IBE individual from the rest of the samples, suggesting that this IBE individual could belong to the proposed Iberian subspecies" [P1:Results 3.1]. No-2 is that individual in these data (distinct from every sample including the other Galician animal No-5, KING -0.45; slightly toward the Black Sea on axis 1 and beyond the Atlantic end of axis 3); see [DEC16](decisions.md#dec16) for the conflicting record ecotype. One animal.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
