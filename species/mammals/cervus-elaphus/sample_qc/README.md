# *Cervus elaphus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**82 of 94** samples in the default cohort across 12 populations. **90 of 94** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **94** |  |
| Individual WGS of this species | **92** | −2 pools, non-WGS or other species |
| Pass QC | **90** | −2 failed QC |
| Wild or possibly wild | **87** | −3 captive, bred line or unknown |
| Eligible for selection | **83** | −4 withheld (see below) |
| Default cohort | **82** | −1 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **82** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Iberia | 12 | 12 | 12 | 12 | 12 |
| Continental Europe | 46 | 46 | 45 | 44 | 44 |
| Greece (Parnitha) | 3 | 3 | 3 | 3 | 3 |
| Caspian (Iran) | 2 | 2 | 2 | 2 | 2 |
| Anatolia (Turkey) | 1 | 0 | 0 | 0 | 0 |
| Mainland Scotland | 7 | 7 | 7 | 6 | 6 |
| Isle of Rum | 3 | 3 | 3 | 2 | 2 |
| Killarney (Ireland) | 3 | 3 | 3 | 3 | 3 |
| Scandinavia | 4 | 4 | 4 | 4 | 4 |
| Mesola | 4 | 4 | 4 | 4 | 4 |
| Sardinia | 3 | 3 | 3 | 2 | 2 |
| Barbary deer (zoo) | 2 | 2 | 0 | 0 | 0 |
| *Unassigned* | 4 | 1 | 1 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [Turkey4](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812763/) (SAMN44812763) | Anatolia (Turkey) | **QC failure** | QC fail: widespread allele-balance distortion (excess skewed heterozygous calls) | [DEC9](decisions.md#dec9) |
| [NorthAfrica2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812688/) (SAMN44812688) | Barbary deer (zoo) | **Sample type** | type captive |  |
| [NorthAfrica3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812689/) (SAMN44812689) | Barbary deer (zoo) | **Sample type** | type captive |  |
| [CzechiaWest](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812641/) (SAMN44812641) | Continental Europe | **Ancestry** | flag: hybrid between Cervus elaphus and Cervus nippon |  |
| [Red deer from Hungary](https://www.ncbi.nlm.nih.gov/biosample/SAMN05196248/) (SAMN05196248) | Continental Europe | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [5fa2ad117b78180001145505](https://www.ncbi.nlm.nih.gov/biosample/SAMEA7523615/) (SAMEA7523615) | Isle of Rum | **Reference animal** | genome individual (mapped assembly animal) | [DEC7](decisions.md#dec7), [DEC24](decisions.md#dec24) |
| [Scotland3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812723/) (SAMN44812723) | Mainland Scotland | **Ancestry** | flag: hybrid between Cervus elaphus and Cervus nippon |  |
| [Sardinia1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812717/) (SAMN44812717) | Sardinia | **Relatedness** | Close relative of Sardinia2 (high confidence). Sardinia2 was kept | [DEC13](decisions.md#dec13) |
| [Serbia1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812728/) (SAMN44812728) | — | **QC failure** | QC fail: depth below 5× (4.6×) |  |
| [Serbia2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812729/) (SAMN44812729) | — | **Haploid-like** | haploid-like (filtered F 0.9768): withheld until reviewed | [DEC25](decisions.md#dec25) |
| [Sika1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812730/) (SAMN44812730) | — | **QC failure** | other species: Cervus nippon |  |
| [Sika2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812731/) (SAMN44812731) | — | **QC failure** | other species: Cervus nippon |  |

<details>
<summary>Samples in the default cohort (82)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [Iran1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812666/) (SAMN44812666) | Caspian (Iran) | pass |
| [Iran2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812667/) (SAMN44812667) | Caspian (Iran) | pass |
| [AustriaWest1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812624/) (SAMN44812624) | Continental Europe | pass |
| [AustriaWest2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812625/) (SAMN44812625) | Continental Europe | pass |
| [Belarus2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812628/) (SAMN44812628) | Continental Europe | pass |
| [Belarus4](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812629/) (SAMN44812629) | Continental Europe | pass |
| [Croatia1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812634/) (SAMN44812634) | Continental Europe | pass |
| [CzechiaCentral1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812635/) (SAMN44812635) | Continental Europe | pass |
| [CzechiaEast](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812636/) (SAMN44812636) | Continental Europe | pass |
| [CzechiaSouth](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812639/) (SAMN44812639) | Continental Europe | pass |
| [FranceNorth1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812645/) (SAMN44812645) | Continental Europe | pass |
| [FranceNorth2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812646/) (SAMN44812646) | Continental Europe | pass |
| [FranceNorth3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812647/) (SAMN44812647) | Continental Europe | pass |
| [GermanyCentral2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812650/) (SAMN44812650) | Continental Europe | pass |
| [GermanyNE1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812652/) (SAMN44812652) | Continental Europe | pass |
| [GermanyNE3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812654/) (SAMN44812654) | Continental Europe | pass |
| [GermanyNorth1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812655/) (SAMN44812655) | Continental Europe | pass |
| [GermanyNorth2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812656/) (SAMN44812656) | Continental Europe | pass |
| [GermanyW1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812657/) (SAMN44812657) | Continental Europe | pass |
| [Hungary2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812661/) (SAMN44812661) | Continental Europe | pass |
| [Hungary4](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812663/) (SAMN44812663) | Continental Europe | pass |
| [HungaryNorth](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812664/) (SAMN44812664) | Continental Europe | pass |
| [HungarySouth](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812665/) (SAMN44812665) | Continental Europe | pass |
| [Lithuania1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812679/) (SAMN44812679) | Continental Europe | pass |
| [Lithuania2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812680/) (SAMN44812680) | Continental Europe | pass |
| [Luxembourg1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812682/) (SAMN44812682) | Continental Europe | pass |
| [Luxembourg2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812683/) (SAMN44812683) | Continental Europe | pass |
| [Luxembourg3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812684/) (SAMN44812684) | Continental Europe | pass |
| [Netherlands1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812685/) (SAMN44812685) | Continental Europe | pass |
| [Netherlands2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812686/) (SAMN44812686) | Continental Europe | pass |
| [PolandEast1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812694/) (SAMN44812694) | Continental Europe | pass |
| [PolandEast2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812695/) (SAMN44812695) | Continental Europe | pass |
| [PolandNorth1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812696/) (SAMN44812696) | Continental Europe | pass |
| [PolandNorth2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812697/) (SAMN44812697) | Continental Europe | pass |
| [PolandSouth2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812699/) (SAMN44812699) | Continental Europe | pass |
| [PolandWest1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812700/) (SAMN44812700) | Continental Europe | pass |
| [PolandWest2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812701/) (SAMN44812701) | Continental Europe | pass |
| [PolandWest3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812702/) (SAMN44812702) | Continental Europe | pass |
| [RumaniaCE1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812713/) (SAMN44812713) | Continental Europe | pass |
| [Russia1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812714/) (SAMN44812714) | Continental Europe | pass |
| [Russia2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812715/) (SAMN44812715) | Continental Europe | pass |
| [Russia3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812716/) (SAMN44812716) | Continental Europe | pass |
| [Slovenia1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812733/) (SAMN44812733) | Continental Europe | pass |
| [Slovenia2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812734/) (SAMN44812734) | Continental Europe | pass |
| [Slovenia3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812735/) (SAMN44812735) | Continental Europe | pass |
| [Ukraine2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812765/) (SAMN44812765) | Continental Europe | pass |
| [Greece1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812658/) (SAMN44812658) | Greece (Parnitha) | pass |
| [Greece2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812659/) (SAMN44812659) | Greece (Parnitha) | pass |
| [Greece3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812660/) (SAMN44812660) | Greece (Parnitha) | pass |
| [SpainCenter1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812736/) (SAMN44812736) | Iberia | pass |
| [SpainCenter2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812742/) (SAMN44812742) | Iberia | pass |
| [SpainCenter3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812743/) (SAMN44812743) | Iberia | pass |
| [SpainCenter4](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812744/) (SAMN44812744) | Iberia | pass |
| [SpainCenter5](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812745/) (SAMN44812745) | Iberia | pass |
| [SpainCenter6](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812746/) (SAMN44812746) | Iberia | pass |
| [SpainWest1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812750/) (SAMN44812750) | Iberia | pass |
| [SpainWest2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812751/) (SAMN44812751) | Iberia | pass |
| [SpainWest3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812752/) (SAMN44812752) | Iberia | pass |
| [SpainWest4](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812753/) (SAMN44812753) | Iberia | pass |
| [SpainWest5](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812754/) (SAMN44812754) | Iberia | pass |
| [SpainWest6](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812755/) (SAMN44812755) | Iberia | pass |
| [Rum1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812711/) (SAMN44812711) | Isle of Rum | pass |
| [Rum2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812712/) (SAMN44812712) | Isle of Rum | pass |
| [Ireland1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812670/) (SAMN44812670) | Killarney (Ireland) | pass |
| [Ireland2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812671/) (SAMN44812671) | Killarney (Ireland) | pass |
| [Ireland3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812672/) (SAMN44812672) | Killarney (Ireland) | pass |
| [Scotland1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812721/) (SAMN44812721) | Mainland Scotland | pass |
| [Scotland2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812722/) (SAMN44812722) | Mainland Scotland | pass |
| [Scotland4](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812724/) (SAMN44812724) | Mainland Scotland | pass |
| [Scotland5](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812725/) (SAMN44812725) | Mainland Scotland | pass |
| [Scotland6](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812726/) (SAMN44812726) | Mainland Scotland | pass |
| [Scotland7](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812727/) (SAMN44812727) | Mainland Scotland | pass |
| [Italy1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812673/) (SAMN44812673) | Mesola | pass |
| [Italy2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812674/) (SAMN44812674) | Mesola | pass |
| [Italy3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812675/) (SAMN44812675) | Mesola | pass |
| [Italy4](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812676/) (SAMN44812676) | Mesola | pass |
| [Sardinia2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812718/) (SAMN44812718) | Sardinia | pass |
| [Sardinia3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812719/) (SAMN44812719) | Sardinia | pass |
| [NorwayCE1](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812691/) (SAMN44812691) | Scandinavia | pass |
| [NorwayCE2](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812692/) (SAMN44812692) | Scandinavia | pass |
| [NorwayCE3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812693/) (SAMN44812693) | Scandinavia | pass |
| [Sweden3](https://www.ncbi.nlm.nih.gov/biosample/SAMN44812761/) (SAMN44812761) | Scandinavia | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 89 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **82 of 82** samples in the default cohort.

**Serbia2** (SAMN44812729) · pass with notes · outside the cohort  
flag: PCA outlier; flag: genetically divergent (another species or a highly structured population); flag: insufficient kinship information; DNA quality note: missingness and poor pairing and coverage breadth reflect reference mismatch from its divergence rather than low depth, and its calls show no sign of a second genome

## Sampling locations

![Wild-born red deer from 25 countries across the range; the zoo deer and the farm-bred genome stag have no mapped origin, and HungarySouth is placed at Gemenc without a point because its source point lies about 100 km away.](figures/map.png)

Wild-born red deer from 25 countries across the range; the zoo deer and the farm-bred genome stag have no mapped origin, and HungarySouth is placed at Gemenc without a point because its source point lies about 100 km away.

4 of 94 samples have no coordinates and are not shown (Barbary deer (zoo) 2, Continental Europe 2). Marker size shows the number of samples at a site.

## Population structure

![PC1 runs from western Iberia to Mesola and Sardinia and PC2 sets Greek and south-eastern deer against Mesola; PC3 and PC4 isolate Norway and Killarney. Continental deer form one arc from France to Hungary and Romania, with the Parnitha deer of Greece at its south-eastern end. The sika hybrids CzechiaWest and Scotland3 and Sardinia1 are projected.](figures/pca.png)

PC1 runs from western Iberia to Mesola and Sardinia and PC2 sets Greek and south-eastern deer against Mesola; PC3 and PC4 isolate Norway and Killarney. Continental deer form one arc from France to Hungary and Romania, with the Parnitha deer of Greece at its south-eastern end. The sika hybrids CzechiaWest and Scotland3 and Sardinia1 are projected.

86 fitted, 4 projected, 4 not in the PCA. 12,233 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![One first-degree pair (Sardinia1-Sardinia2) is split in the default cohort; four weaker within-site ties are recorded at no cost; strong population structure makes most pairs strongly negative.](figures/relatedness.png)

One first-degree pair (Sardinia1-Sardinia2) is split in the default cohort; four weaker within-site ties are recorded at no cost; strong population structure makes most pairs strongly negative.

4186 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 2 measured samples are assigned to no population; their pairs are shown separately. 6 within-population pairs with KING below -0.5 are drawn at -0.5.

[4186 of 4186 possible pairs (TSV)](kinship.tsv) among 92 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth and missingness

![Only Serbia1 (depth below 5x) and Serbia2 (reviewer fail and flag) fail on these axes; Turkey4 (allele-balance distortion) and the two sika (other species) fail for reasons not shown here, and the 10x reference individual has high missingness but passes.](figures/qc.png)

Only Serbia1 (depth below 5x) and Serbia2 (reviewer fail and flag) fail on these axes; Turkey4 (allele-balance distortion) and the two sika (other species) fail for reasons not shown here, and the 10x reference individual has high missingness but passes.

94 of 94 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Isolated populations (Mesola, Barbary, Scandinavia, Killarney, Iran) have high F at ordinary depth; the reference individual's low F reflects reference bias, not quality. Sites variable only in Serbia2 raise every sample's absolute F by 0.08-0.24 without changing the ranks.](figures/heterozygosity.png)

Isolated populations (Mesola, Barbary, Scandinavia, Killarney, Iran) have high F at ordinary depth; the reference individual's low F reflects reference bias, not quality. Sites variable only in Serbia2 raise every sample's absolute F by 0.08-0.24 without changing the ranks.

92 of 94 samples have filtered estimates. Pipeline F is available for 92 of them.

## Populations

### Iberia

12 samples. Spanish red deer form a distinct peripheral lineage: "the largest genetic distances are observed between the peripheral populations of Spanish deer and Caspian deer" and X data show "Spanish deer are a distinct, monophyletic lineage" [P1:Results]; Iberian samples are at the edge of the PCoA [P4:Results]. Sub-structure (SM1, SM2, SP1) is not split here. Our data agree: Hudson F_ST 0.09-0.12 to continental groups with raised absolute divergence (investigations/group_fst.py).

### Continental Europe

46 samples. Mainland Europe from France and the Low Countries to western Russia and south to Slovenia, Croatia, Hungary and Romania. Between the peripheral Spanish and Caspian deer, P1 finds that "other populations cluster intermediate, suggesting a longitudinal isolation-by-distance trend without pronounced genetic discontinuities", with western and eastern lineages admixed at a central European contact zone [P1:Results; Discussion]. Our data agree: one continuous arc on the report PCA, and F_ST 0.026 between its western and north-eastern parts, 0.026 between north-eastern and south-eastern and 0.050 end to end (investigations/group_fst.py). Residual structure: isolation by distance along longitude and the X-chromosome and mtDNA contact zone. Includes the farm-bred CerEla1.0 stag, which P1 analysed as Hungary1 and our PCA places among Pannonian deer, and CzechiaWest (sika hybrid, [DEC18](decisions.md#dec18)). Serbia1 (too sparse to place) and Serbia2 (divergent) are left unassigned ([DEC23](decisions.md#dec23)).

### Greece (Parnitha)

3 samples. Parnitha Mountain deer [P1:Table S1], which P1 analyses as its own population ("Greece") [P1:Supplementary Table S3]. A small isolated population with a drift-dominated history: within-group diversity about half that of continental deer, filtered F 0.40-0.54, and F_ST 0.13-0.18 to continental groups against at most 0.050 within the continental gradient, although its absolute divergence from south-eastern European deer is low (investigations/group_fst.py). It sits at the south-eastern end of the continental PCA arc. Not family sampling: Greece1 is unrelated to Greece2 and Greece3 (pairs.tsv).

### Caspian (Iran)

2 samples. Two Hyrcanian-forest deer from Golestan [P1:Table S1], Caspian red deer (C. e. maral), which P1 names with Spanish deer as the peripheral lineages that "meet this condition" of long independent history and little admixture "for X-chromosomal and autosomal data alike" [P1:Discussion]. Our data: F_ST 0.27-0.30 to continental groups and absolute divergence from them as high as Iberia's (investigations/group_fst.py); both inbred (filtered F about 0.6). Two animals cannot define a PCA axis, so they sit inside the continental arc on PC1-PC2. P1 names no Iran population; that it pooled them with its "Caucasus" deer is inferred.

### Anatolia (Turkey)

1 samples. Turkey4, a member of P1's "Turkey" population, whose autosomal tree, P1 says, emphasizes the distinctness of Anatolian ("Turkey") deer from Caspian and Spanish deer [P1:Fig. 1]. P1's direct assignment; our genotypes for this animal are distorted ([DEC9](decisions.md#dec9)) and cannot test it. Fails QC.

### Mainland Scotland

7 samples. Scottish mainland deer (KY, SC1, SC2) group apart from Rum and from continental Europe [P4:Results]; British deer "were shielded" from eastern gene flow "by water barriers" [P1:Discussion]. F_ST to continental groups is modest (0.05-0.08, like the ends of the continental gradient), but the sea separates them and P1 and P4 place them apart. Scotland3 is a sika hybrid ([DEC18](decisions.md#dec18)).

### Isle of Rum

3 samples. "Scottish red deer from Rum (RU) appeared genetically different from the remaining Scottish red deer" [P4:Results]; the reference individual was born on Rum [P2:Background]. An island population with a restocking history [P4:Abstract]; F_ST is 0.045 to mainland Scotland and 0.04-0.05 to continental groups (investigations/group_fst.py), so it is not simply a branch of the mainland Scottish group; kept separate.

### Killarney (Ireland)

3 samples. Irish deer from Killarney National Park stand out as genetically distant with long runs of homozygosity [P1:Results]. F_ST 0.20-0.24 to continental and Scottish groups (investigations/group_fst.py).

### Scandinavia

4 samples. Scandinavian individuals ("Norway" and "Sweden") "cluster as a distinct unit" on autosomal data [P1:Results]; Norwegian deer also form their own cluster in [P4:Results]. Residual structure: Norway (Stjordal) and Sweden (Skane) are separately bottlenecked populations, F_ST 0.35 between them with one Skane animal, but they share more alleles with each other than with any other group (lowest absolute divergence; investigations/group_fst.py), as P1's grouping implies.

### Mesola

4 samples. Mesola Wood deer, "the only surviving native population of the Italian mainland", carry their own mtDNA haplogroup D and stand out as genetically distant [P1:Methods; Results]; all four share high filtered F (0.59-0.71).

### Sardinia

3 samples. Sardinian deer (C. e. corsicanus), an island population of mtDNA lineage B that P1 treats as a unit [P1:Methods; Results].

### Barbary deer (zoo)

2 samples. Barbary deer (C. e. barbarus) from one zoo herd [P1:Methods]; zoo stock, origin of founders unknown.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
