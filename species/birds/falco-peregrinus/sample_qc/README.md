# *Falco peregrinus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**72 of 91** samples in the default cohort across 9 populations. **76 of 91** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **91** |  |
| Individual WGS of this species | **91** |  |
| Pass QC | **76** | −15 failed QC |
| Wild or possibly wild | **76** |  |
| Eligible for selection | **75** | −1 withheld (see below) |
| Default cohort | **72** | −3 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **69** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Northern Palearctic | 41 | 36 | 36 | 35 | 34 |
| North America | 13 | 13 | 13 | 13 | 12 |
| South America | 5 | 5 | 5 | 4 | 4 |
| Australia | 5 | 5 | 5 | 5 | 5 |
| Fiji | 2 | 2 | 2 | 2 | 2 |
| Vanuatu | 2 | 2 | 2 | 2 | 2 |
| South Asia (peregrinator) | 3 | 3 | 3 | 3 | 2 |
| Afrotropical | 6 | 6 | 6 | 5 | 5 |
| Mediterranean (brookei) | 3 | 3 | 3 | 3 | 3 |
| *Unassigned* | 11 | 1 | 1 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Fp_madens_CapeVerde_PEFACV3B](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674411/) (SAMN35674411) | Afrotropical | **Relatedness** | Possible relative of Fp_madens_CapeVerde_PEFACV4B (low confidence). Fp_madens_CapeVerde_PEFACV4B was kept | [DEC8](decisions.md#dec8) |
| [Kola1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17117209/) (SAMN17117209) | Northern Palearctic | **QC failure** | QC fail: reads from two animals combined (Kola1 and Yamal10) | [DEC2](decisions.md#dec2) |
| [Kolyma-2](https://www.ncbi.nlm.nih.gov/biosample/SAMN17141518/) (SAMN17141518) | Northern Palearctic | **QC failure** | QC fail: depth below 5× (3.7×) |  |
| [Kolyma-3](https://www.ncbi.nlm.nih.gov/biosample/SAMN17141580/) (SAMN17141580) | Northern Palearctic | **QC failure** | QC fail: depth below 5× (4.6×) |  |
| [Yamal11](https://www.ncbi.nlm.nih.gov/biosample/SAMN17125934/) (SAMN17125934) | Northern Palearctic | **Relatedness** | Close relative of Yamal7 (high confidence). Yamal7 was kept | [DEC6](decisions.md#dec6) |
| [Yamal3](https://www.ncbi.nlm.nih.gov/biosample/SAMN17120983/) (SAMN17120983) | Northern Palearctic | **QC failure** | QC fail: depth below 5× (4.5×) |  |
| [Yamal4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17125938/) (SAMN17125938) | Northern Palearctic | **QC failure** | QC fail: depth below 5× (4.5×) |  |
| [Fp_cassini_Chile_PEFABA82](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616030/) (SAMN35616030) | South America | **Relatedness** | Close relative of Fp_cassini_Chile_PEFABA131 (moderate confidence). Fp_cassini_Chile_PEFABA131 was kept | [DEC7](decisions.md#dec7) |
| [Fp_ernesti_BN1-137](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616033/) (SAMN35616033) | — | **QC failure** | QC fail: excess heterozygous calls in a toe-pad sample with documented DNA damage |  |
| [Fp_ernesti_BN140](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616034/) (SAMN35616034) | — | **QC failure** | QC fail: excess heterozygous calls in a toe-pad sample with documented DNA damage |  |
| [Fp_ernesti_BN142](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616035/) (SAMN35616035) | — | **DNA quality** | flag: DNA quality concern (allele-balance distortion and other-allele reads at homozygotes in a museum toe-pad with documented DNA damage). Check singleton heterozygote Ti/Tv or read-end C&gt;T against modern controls, or recall with damage-aware processing |  |
| [Fp_furuitii_BN135](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616036/) (SAMN35616036) | — | **QC failure** | QC fail: excess heterozygous calls in a toe-pad sample with documented DNA damage |  |
| [Fp_furuitii_BN136](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616037/) (SAMN35616037) | — | **QC failure** | QC fail: excess heterozygous calls in a toe-pad sample with documented DNA damage |  |
| [Fp_macropus_Australia_PEFAVIC206](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674410/) (SAMN35674410) | — | **QC failure** | QC fail: depth below 5× (2.4×) |  |
| [Fp_peregrinator_BN144](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674428/) (SAMN35674428) | — | **QC failure** | QC fail: excess heterozygous calls in a toe-pad sample with documented DNA damage |  |
| [Fp_peregrinator_BN145](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674429/) (SAMN35674429) | — | **QC failure** | QC fail: excess heterozygous calls in a toe-pad sample with documented DNA damage |  |
| [Fp_peregrinator_India_JJ-011](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674430/) (SAMN35674430) | — | **QC failure** | QC fail: depth below 5× (4.7×) |  |
| [Fpj-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN36403199/) (SAMN36403199) | — | **QC failure** | QC fail: depth below 5× (4.4×) |  |
| [Fpj-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN36403200/) (SAMN36403200) | — | **QC failure** | QC fail: depth below 5× (4.5×) |  |

<details>
<summary>Samples in the default cohort (72)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Fp_madens_CapeVerde_PEFACV4B](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674412/) (SAMN35674412) | Afrotropical | pass |
| [Fp_minor_SouthAfrica_JJ021](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674413/) (SAMN35674413) | Afrotropical | pass |
| [Fp_minor_Zimbabwe_JJ024](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674414/) (SAMN35674414) | Afrotropical | pass |
| [Fp_minor_Zimbabwe_JJ025](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674415/) (SAMN35674415) | Afrotropical | pass |
| [Fp_radama_Madagascar_JJ001](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674437/) (SAMN35674437) | Afrotropical | pass |
| [Fp_macropus_Australia_FALCO37](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674408/) (SAMN35674408) | Australia | pass |
| [Fp_macropus_Australia_PEFAVIC205](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674409/) (SAMN35674409) | Australia | pass |
| [Fp_submelanogenys_1.3_Aust](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674438/) (SAMN35674438) | Australia | pass |
| [Fp_submelanogenys_2.3_Aust](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674439/) (SAMN35674439) | Australia | pass |
| [Fp_submelanogenys_3.2_Aust](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674440/) (SAMN35674440) | Australia | pass |
| [Fp_nesiotes_Fiji_PEFA102](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674416/) (SAMN35674416) | Fiji | pass |
| [Fp_nesiotes_Fiji_PEFAFP16](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674417/) (SAMN35674417) | Fiji | pass |
| [Fp_brookei_Spain_JJ016](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616025/) (SAMN35616025) | Mediterranean (brookei) | pass |
| [Fp_brookei_Spain_JJ019](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616026/) (SAMN35616026) | Mediterranean (brookei) | pass |
| [Fp_brookei_unknown_Falco54](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616027/) (SAMN35616027) | Mediterranean (brookei) | pass |
| [Fp_anatum_AK_TananaR_A42](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616017/) (SAMN35616017) | North America | pass |
| [Fp_anatum_Alberta_JJ014](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616018/) (SAMN35616018) | North America | pass |
| [Fp_anatum_CA_SanFran_JJ033](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616019/) (SAMN35616019) | North America | pass |
| [Fp_anatum_Oregon_JJ012](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616020/) (SAMN35616020) | North America | pass |
| [Fp_pealei_Amchitka_PEFACMW21](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674420/) (SAMN35674420) | North America | pass |
| [Fp_pealei_Buldir_PEFABUL2B](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674421/) (SAMN35674421) | North America | pass |
| [Fp_pealei_SAK_JJ037](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674422/) (SAMN35674422) | North America | pass with notes |
| [Fp_tundrius_AK_ColvilleR_1613](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674441/) (SAMN35674441) | North America | pass |
| [Fp_tundrius_GR_Kanger_JJ043](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674442/) (SAMN35674442) | North America | pass |
| [Fp_tundrius_GR_Thule_TPF183](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674443/) (SAMN35674443) | North America | pass |
| [Fp_tundrius_NWT_RankinInlet_JJ029](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674445/) (SAMN35674445) | North America | pass |
| [Fp_tundrius_Quebec_UngavaBay_JJ031](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674446/) (SAMN35674446) | North America | pass |
| [Fp_tundrius_m_Padre_migrant_JJ002](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674444/) (SAMN35674444) | North America | pass |
| [Draft genome sequence of Peregrine Falcon](https://www.ncbi.nlm.nih.gov/biosample/SAMD00156794/) (SAMD00156794) | Northern Palearctic | pass |
| [Fp_peregrinus_NSweden_JJ003](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674433/) (SAMN35674433) | Northern Palearctic | pass |
| [Fp_peregrinus_NSweden_JJ007](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674434/) (SAMN35674434) | Northern Palearctic | pass |
| [Fp_peregrinus_SWSweden_JJ005](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674436/) (SAMN35674436) | Northern Palearctic | pass |
| [Fp_peregrinus_Scotland_Falco35](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674435/) (SAMN35674435) | Northern Palearctic | pass |
| [Kola-4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17189680/) (SAMN17189680) | Northern Palearctic | pass |
| [Kola10](https://www.ncbi.nlm.nih.gov/biosample/SAMN17120864/) (SAMN17120864) | Northern Palearctic | pass |
| [Kola2](https://www.ncbi.nlm.nih.gov/biosample/SAMN17118395/) (SAMN17118395) | Northern Palearctic | pass |
| [Kola3](https://www.ncbi.nlm.nih.gov/biosample/SAMN17118869/) (SAMN17118869) | Northern Palearctic | pass |
| [Kola5](https://www.ncbi.nlm.nih.gov/biosample/SAMN17120643/) (SAMN17120643) | Northern Palearctic | pass |
| [Kola6](https://www.ncbi.nlm.nih.gov/biosample/SAMN17126931/) (SAMN17126931) | Northern Palearctic | pass |
| [Kola7](https://www.ncbi.nlm.nih.gov/biosample/SAMN17125946/) (SAMN17125946) | Northern Palearctic | pass |
| [Kola8](https://www.ncbi.nlm.nih.gov/biosample/SAMN17125939/) (SAMN17125939) | Northern Palearctic | pass |
| [Kola9](https://www.ncbi.nlm.nih.gov/biosample/SAMN17188551/) (SAMN17188551) | Northern Palearctic | pass |
| [Kolguev1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17155198/) (SAMN17155198) | Northern Palearctic | pass |
| [Kolguev2](https://www.ncbi.nlm.nih.gov/biosample/SAMN17155199/) (SAMN17155199) | Northern Palearctic | pass |
| [Kolguev3](https://www.ncbi.nlm.nih.gov/biosample/SAMN17150848/) (SAMN17150848) | Northern Palearctic | pass |
| [Kolguev4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17150318/) (SAMN17150318) | Northern Palearctic | pass |
| [Kolguev5](https://www.ncbi.nlm.nih.gov/biosample/SAMN17154545/) (SAMN17154545) | Northern Palearctic | pass |
| [Kolyma1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17126933/) (SAMN17126933) | Northern Palearctic | pass |
| [Kolyma4](https://www.ncbi.nlm.nih.gov/biosample/SAMN17132232/) (SAMN17132232) | Northern Palearctic | pass |
| [Kolyma5](https://www.ncbi.nlm.nih.gov/biosample/SAMN17132248/) (SAMN17132248) | Northern Palearctic | pass |
| [Kolyma6](https://www.ncbi.nlm.nih.gov/biosample/SAMN17132259/) (SAMN17132259) | Northern Palearctic | pass |
| [Kolyma7](https://www.ncbi.nlm.nih.gov/biosample/SAMN17132314/) (SAMN17132314) | Northern Palearctic | pass |
| [Kolyma8](https://www.ncbi.nlm.nih.gov/biosample/SAMN17132315/) (SAMN17132315) | Northern Palearctic | pass |
| [Kolyma9](https://www.ncbi.nlm.nih.gov/biosample/SAMN17141464/) (SAMN17141464) | Northern Palearctic | pass |
| [Peregrine](https://www.ncbi.nlm.nih.gov/biosample/SAMN24625190/) (SAMN24625190) | Northern Palearctic | pass with notes |
| [Yamal1](https://www.ncbi.nlm.nih.gov/biosample/SAMN17120865/) (SAMN17120865) | Northern Palearctic | pass |
| [Yamal10](https://www.ncbi.nlm.nih.gov/biosample/SAMN17169283/) (SAMN17169283) | Northern Palearctic | pass |
| [Yamal2](https://www.ncbi.nlm.nih.gov/biosample/SAMN17134049/) (SAMN17134049) | Northern Palearctic | pass |
| [Yamal5](https://www.ncbi.nlm.nih.gov/biosample/SAMN17255110/) (SAMN17255110) | Northern Palearctic | pass |
| [Yamal6](https://www.ncbi.nlm.nih.gov/biosample/SAMN17125937/) (SAMN17125937) | Northern Palearctic | pass |
| [Yamal7](https://www.ncbi.nlm.nih.gov/biosample/SAMN17125936/) (SAMN17125936) | Northern Palearctic | pass |
| [Yamal8](https://www.ncbi.nlm.nih.gov/biosample/SAMN17125935/) (SAMN17125935) | Northern Palearctic | pass |
| [Yamal9](https://www.ncbi.nlm.nih.gov/biosample/SAMN17125933/) (SAMN17125933) | Northern Palearctic | pass |
| [Fp_cassini_Chile_PEFABA131](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616028/) (SAMN35616028) | South America | pass |
| [Fp_cassini_Chile_PEFABA72](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616029/) (SAMN35616029) | South America | pass |
| [Fp_cassini_Falkland_PEFA111](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616031/) (SAMN35616031) | South America | pass |
| [Fp_cassini_Falkland_PEFABA910](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616032/) (SAMN35616032) | South America | pass |
| [Black Shaheen](https://www.ncbi.nlm.nih.gov/biosample/SAMN24625194/) (SAMN24625194) | South Asia (peregrinator) | pass with notes |
| [Fp_peregrinator_SriLanka_3934](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674431/) (SAMN35674431) | South Asia (peregrinator) | pass |
| [Fp_peregrinator_unknown_FALCO8](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674432/) (SAMN35674432) | South Asia (peregrinator) | pass |
| [Fp_nesiotes_Vanuatu_PEFAFP14](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674418/) (SAMN35674418) | Vanuatu | pass |
| [Fp_nesiotes_Vanuatu_PEFAVAN117](https://www.ncbi.nlm.nih.gov/biosample/SAMN35674419/) (SAMN35674419) | Vanuatu | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 72 pass · 3 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **69 of 72** samples in the default cohort.

**Black Shaheen** (SAMN24625194) · pass with notes · in the default cohort  
10x; recorded subspecies: peregrinator; DNA quality note: about 22% of panel genotypes with only reference reads are left uncalled in these linked-read data, so heterozygosity and F from called genotypes are biased upward (filtered F negative), while called genotypes have ordinary allele balance

**Fp_ernesti_BN142** (SAMN35616035) · pass with concern · outside the cohort  
recorded subspecies: ernesti; flag: DNA quality concern (allele-balance distortion and other-allele reads at homozygotes in a museum toe-pad with documented DNA damage). Check singleton heterozygote Ti/Tv or read-end C&gt;T against modern controls, or recall with damage-aware processing

**Fp_pealei_SAK_JJ037** (SAMN35674422) · pass with notes · in the default cohort  
recorded subspecies: pealei; DNA quality note: coverage is uneven, median genotype depth 8x at mean depth 11.2x, so under half as many genotypes pass filters as in depth-matched peers, and the source also reports 16% missing calls for this bird

**Peregrine** (SAMN24625190) · pass with notes · in the default cohort  
10x; recorded subspecies: peregrinus; DNA quality note: about 22% of panel genotypes with only reference reads are left uncalled in these linked-read data, so heterozygosity and F from called genotypes are biased upward (filtered F negative), while called genotypes have ordinary allele balance

## Sampling locations

![Sampling origins: Eurasian Arctic study areas (centre points), subspecies-survey localities and museum collection sites; falconry birds and unknown-locality birds have no point.](figures/map.png)

Sampling origins: Eurasian Arctic study areas (centre points), subspecies-survey localities and museum collection sites; falconry birds and unknown-locality birds have no point.

49 of 91 samples have no coordinates and are not shown (Subspecies survey, wild-caught birds 42, AMNH museum toe-pads 4, Falconry birds (linked reads) 2, NIES cultured cells 1). Marker size shows the number of samples at a site.

## Population structure

![Genetic structure among passing birds; the Eurasian Arctic birds cluster tightly while island subspecies spread far apart, so read positions with the strong population structure in mind.](figures/pca.png)

Genetic structure among passing birds; the Eurasian Arctic birds cluster tightly while island subspecies spread far apart, so read positions with the strong population structure in mind.

72 fitted, 3 projected, 16 not in the PCA. 35,390 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: the Yamal, Chile and Cape Verde pairs are separated; the two second-degree Kola pairs are recorded but kept.](figures/relatedness.png)

Filtered KING against IBS0: the Yamal, Chile and Cape Verde pairs are separated; the two second-degree Kola pairs are recorded but kept.

4005 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 10 measured samples are assigned to no population; their pairs are shown separately. 14 within-population pairs with KING below -0.5 are drawn at -0.5.

[4005 of 4095 possible pairs (TSV)](kinship.tsv) among 91 samples were measured. 90 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Heterozygosity deficit against depth: island subspecies are strongly homozygous (Fiji near 0.95); Kola1 (two birds' reads) is far below all others; the pipeline-F panel shows the damaged museum toe-pads far below their panel values; the 10x birds look outbred only because reference-only genotypes are uncalled.](figures/heterozygosity.png)

Heterozygosity deficit against depth: island subspecies are strongly homozygous (Fiji near 0.95); Kola1 (two birds' reads) is far below all others; the pipeline-F panel shows the damaged museum toe-pads far below their panel values; the 10x birds look outbred only because reference-only genotypes are uncalled.

90 of 91 samples have filtered estimates. Pipeline F is available for 90 of them.

## Populations

### Northern Palearctic

41 samples. One tight cluster on PC1-PC3 of the report PCA holding the Eurasian Arctic birds (Kola, Kolguev, Yamal, Lower Kolyma), the Swedish and Scottish F. p. peregrinus, the Japanese NIES bird and the Mongolian-origin falconry bird; within-cluster KING is near 0 and gradients (Kolyma at one end, Scotland at the other) are internal structure. The source study of the Arctic birds reports Kolguev as distinct within this range [P3:Peer Review File], kept here as internal structure. Arctic birds that failed QC are assigned by their study area.

### North America

13 samples. anatum, tundrius and pealei birds form one cluster on PC1-PC3 (pealei slightly offset on PC3); the source notes "an apparent lack of differentiation between northern F. p. anatum and F. p. tundrius individuals" [P1:Discussion]. Nearctic clade in the source phylogeny [P1:Results].

### South America

5 samples. Chile (Straits of Magellan) and Falkland cassini form a separate cluster on PC3; Chile and Falkland birds overlap. Low diversity (filtered F 0.66-0.76).

### Australia

5 samples. macropus and submelanogenys birds overlap on PC1-PC4 (Australasian clade in the source phylogeny [P1:Results]); PEFAVIC206 is left out because it has no usable genotypes.

### Fiji

2 samples. Near-clonal island population (filtered F 0.945), separated from Vanuatu on PC4 and by extreme between-island KING; the source reports over 90% of ROH segments at least 100 kb for Fiji [P1:Discussion].

### Vanuatu

2 samples. Island population (filtered F 0.73-0.76) separated from Fiji on PC4 and by extreme between-island KING; same subspecies (nesiotes) as Fiji but a distinct drift history [P1:Discussion].

### South Asia (peregrinator)

3 samples. Sri Lanka, the unknown-locality peregrinator and the Pakistan-origin Black Shaheen form a loose cluster on PC1-PC2 between the northern Palearctic and Australasian birds; the museum, India and Fpj samples that failed QC are left unassigned.

### Afrotropical

6 samples. minor (South Africa, Zimbabwe), madens (Cape Verde) and radama (Madagascar) cluster on PC2-PC3 (Afrotropical clade in the source phylogeny [P1:Results]); the Cape Verde and Madagascar birds are island populations with high F and probably independent demographic histories, so treat them as internal structure needing care.

### Mediterranean (brookei)

3 samples. Spanish and unknown-locality brookei form a tight cluster on PC2 between the northern Palearctic and Afrotropical groups; the unknown-locality bird joins it genetically, not by place.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
