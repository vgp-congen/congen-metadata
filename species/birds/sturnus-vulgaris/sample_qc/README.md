# *Sturnus vulgaris* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**56 of 78** samples in the default cohort across 5 populations. **57 of 78** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **78** |  |
| Individual WGS of this species | **78** |  |
| Pass QC | **57** | −21 failed QC |
| Wild or possibly wild | **57** |  |
| Eligible for selection | **56** | −1 withheld (see below) |
| Default cohort | **56** |  |
| Strict subset (also `dna_quality = pass`) | **55** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| UK native range | 8 | 8 | 8 | 7 | 7 |
| North America (New York) | 8 | 8 | 8 | 8 | 8 |
| Australia, eastern and southern range | 25 | 25 | 25 | 25 | 24 |
| Western Australia range edge (Munglinup) | 9 | 9 | 9 | 9 | 9 |
| New Zealand | 6 | 6 | 6 | 6 | 6 |
| *Unassigned* | 22 | 1 | 1 | 1 | 1 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [uk02_nwc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443923/) (SAMN33443923) | UK native range | **DNA quality** | flag: DNA quality concern (allele-balance distortion, minor-allele reads at homozygous sites and excess heterozygosity on all chromosomes, with kinship raised against every partner, cause not established). Check a read-level contamination estimate from the BAM against UK peers | [DEC5](decisions.md#dec5) |
| [sv009](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197005/) (SAMN04197005) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.95); depth below 5× (0.1×) |  |
| [sv035](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197009/) (SAMN04197009) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.88); depth below 5× (0.2×) |  |
| [sv039](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197010/) (SAMN04197010) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.91); depth below 5× (0.2×) |  |
| [sv047](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197028/) (SAMN04197028) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.93); depth below 5× (0.1×) |  |
| [sv050](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197027/) (SAMN04197027) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.90); depth below 5× (0.2×) |  |
| [sv264](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197011/) (SAMN04197011) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (0.1×) |  |
| [sv272](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197025/) (SAMN04197025) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.87); depth below 5× (0.2×) |  |
| [sv274](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197012/) (SAMN04197012) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.87); depth below 5× (0.2×) |  |
| [sv295](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197026/) (SAMN04197026) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.88); depth below 5× (0.2×) |  |
| [sv571](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197024/) (SAMN04197024) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.96); depth below 5× (0.1×) |  |
| [sv573](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197013/) (SAMN04197013) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.98); depth below 5× (0.1×) |  |
| [sv578](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197023/) (SAMN04197023) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.98); depth below 5× (0.0×) |  |
| [sv584](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197014/) (SAMN04197014) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.96); depth below 5× (0.1×) |  |
| [sv600](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197022/) (SAMN04197022) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.92); depth below 5× (0.2×) |  |
| [sv601](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197015/) (SAMN04197015) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.96); depth below 5× (0.1×) |  |
| [sv606](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197021/) (SAMN04197021) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.99); depth below 5× (0.0×) |  |
| [sv630](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197016/) (SAMN04197016) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.88); depth below 5× (0.2×) |  |
| [sv635](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197017/) (SAMN04197017) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.95); depth below 5× (0.1×) |  |
| [sv655](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197020/) (SAMN04197020) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.95); depth below 5× (0.1×) |  |
| [sv666](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197018/) (SAMN04197018) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.97); depth below 5× (0.1×) |  |
| [sv671](https://www.ncbi.nlm.nih.gov/biosample/SAMN04197019/) (SAMN04197019) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.95); depth below 5× (0.1×) |  |

<details>
<summary>Samples in the default cohort (56)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [au01_lem](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443906/) (SAMN33443906) | Australia, eastern and southern range | pass |
| [au02_lem](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443907/) (SAMN33443907) | Australia, eastern and southern range | pass |
| [au03_mai](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443908/) (SAMN33443908) | Australia, eastern and southern range | pass |
| [au04_mai](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443909/) (SAMN33443909) | Australia, eastern and southern range | pass |
| [au05_men](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443910/) (SAMN33443910) | Australia, eastern and southern range | pass |
| [au06_men](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443911/) (SAMN33443911) | Australia, eastern and southern range | pass |
| [au07_won](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443912/) (SAMN33443912) | Australia, eastern and southern range | pass |
| [au08_won](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443913/) (SAMN33443913) | Australia, eastern and southern range | pass |
| [au10_hay](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331018/) (SAMN33331018) | Australia, eastern and southern range | pass |
| [au12_con](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331020/) (SAMN33331020) | Australia, eastern and southern range | pass |
| [au13_hay](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331021/) (SAMN33331021) | Australia, eastern and southern range | pass |
| [au14_dub](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331022/) (SAMN33331022) | Australia, eastern and southern range | pass |
| [au15_men](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331023/) (SAMN33331023) | Australia, eastern and southern range | pass |
| [au18_con](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331026/) (SAMN33331026) | Australia, eastern and southern range | pass |
| [au19_con](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331027/) (SAMN33331027) | Australia, eastern and southern range | pass |
| [au20_hob](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331028/) (SAMN33331028) | Australia, eastern and southern range | pass |
| [au21_hob](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331029/) (SAMN33331029) | Australia, eastern and southern range | pass |
| [au22_hob](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331030/) (SAMN33331030) | Australia, eastern and southern range | pass |
| [au23_dub](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331031/) (SAMN33331031) | Australia, eastern and southern range | pass |
| [au24_dub](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331032/) (SAMN33331032) | Australia, eastern and southern range | pass |
| [au25_hay](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331033/) (SAMN33331033) | Australia, eastern and southern range | pass |
| [au26_lem](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331034/) (SAMN33331034) | Australia, eastern and southern range | pass |
| [au27_mai](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331035/) (SAMN33331035) | Australia, eastern and southern range | pass |
| [au30_won](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331038/) (SAMN33331038) | Australia, eastern and southern range | pass |
| [sv1000_unsw](https://www.ncbi.nlm.nih.gov/biosample/SAMN18145494/) (SAMN18145494) | Australia, eastern and southern range | pass with notes |
| [S_BAD_001](https://www.ncbi.nlm.nih.gov/biosample/SAMN43910173/) (SAMN43910173) | New Zealand | pass |
| [S_BAD_002](https://www.ncbi.nlm.nih.gov/biosample/SAMN43910174/) (SAMN43910174) | New Zealand | pass |
| [S_BAD_005](https://www.ncbi.nlm.nih.gov/biosample/SAMN43910177/) (SAMN43910177) | New Zealand | pass |
| [S_BAD_006](https://www.ncbi.nlm.nih.gov/biosample/SAMN43910178/) (SAMN43910178) | New Zealand | pass |
| [S_BAD_007](https://www.ncbi.nlm.nih.gov/biosample/SAMN43910179/) (SAMN43910179) | New Zealand | pass |
| [S_BAD_008](https://www.ncbi.nlm.nih.gov/biosample/SAMN43910180/) (SAMN43910180) | New Zealand | pass |
| [us01_nyc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443914/) (SAMN33443914) | North America (New York) | pass |
| [us02_nyc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443915/) (SAMN33443915) | North America (New York) | pass |
| [us03_nyc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443916/) (SAMN33443916) | North America (New York) | pass |
| [us04_nyc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443917/) (SAMN33443917) | North America (New York) | pass |
| [us05_nyc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443918/) (SAMN33443918) | North America (New York) | pass |
| [us06_nyc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443919/) (SAMN33443919) | North America (New York) | pass |
| [us07_nyc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443920/) (SAMN33443920) | North America (New York) | pass |
| [us08_nyc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443921/) (SAMN33443921) | North America (New York) | pass |
| [uk01_nwc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443922/) (SAMN33443922) | UK native range | pass |
| [uk03_nwc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443924/) (SAMN33443924) | UK native range | pass |
| [uk04_nwc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443925/) (SAMN33443925) | UK native range | pass |
| [uk05_nwc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443926/) (SAMN33443926) | UK native range | pass |
| [uk06_nwc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443927/) (SAMN33443927) | UK native range | pass |
| [uk07_nwc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443928/) (SAMN33443928) | UK native range | pass |
| [uk08_nwc](https://www.ncbi.nlm.nih.gov/biosample/SAMN33443929/) (SAMN33443929) | UK native range | pass |
| [au09_mun](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331017/) (SAMN33331017) | Western Australia range edge (Munglinup) | pass |
| [au11_mun](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331019/) (SAMN33331019) | Western Australia range edge (Munglinup) | pass |
| [au16_mun](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331024/) (SAMN33331024) | Western Australia range edge (Munglinup) | pass |
| [au17_mun](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331025/) (SAMN33331025) | Western Australia range edge (Munglinup) | pass |
| [au28_mun](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331036/) (SAMN33331036) | Western Australia range edge (Munglinup) | pass |
| [au29_mun](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331037/) (SAMN33331037) | Western Australia range edge (Munglinup) | pass |
| [au31_mun](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331039/) (SAMN33331039) | Western Australia range edge (Munglinup) | pass |
| [au32_mun](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331040/) (SAMN33331040) | Western Australia range edge (Munglinup) | pass |
| [au33_mun](https://www.ncbi.nlm.nih.gov/biosample/SAMN33331041/) (SAMN33331041) | Western Australia range edge (Munglinup) | pass |
| [530690](https://www.ncbi.nlm.nih.gov/biosample/SAMN04029017/) (SAMN04029017) | — | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 55 pass · 1 pass with notes · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **55 of 56** samples in the default cohort.

**sv1000_unsw** (SAMN18145494) · pass with notes · in the default cohort  
10x; introduced population (Australia); reference individual of the S. vulgaris vAU assembly (PRJNA706841), not of the mapped assembly; DNA quality note: missing genotypes (F_MISS 0.21) fall where the bird has only REF reads, so heterozygosity and F over called sites are inflated (filtered F -0.12), while called genotypes and allele balance are ordinary

**uk02_nwc** (SAMN33443923) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion, minor-allele reads at homozygous sites and excess heterozygosity on all chromosomes, with kinship raised against every partner, cause not established). Check a read-level contamination estimate from the BAM against UK peers

## Sampling locations

![Sampling origins by population: Australian sites (Munglinup range edge in the far west), New Zealand, New York and Northumberland; the record points for New York, Northumberland and New Zealand mark the place, not capture sites, and bird 715 and au31 have no point.](figures/map.png)

Sampling origins by population: Australian sites (Munglinup range edge in the far west), New Zealand, New York and Northumberland; the record points for New York, Northumberland and New Zealand mark the place, not capture sites, and bird 715 and au31 have no point.

23 of 78 samples have no coordinates and are not shown (unassigned 22, Western Australia range edge (Munglinup) 1). Marker size shows the number of samples at a site.

## Population structure

![PC1 separates the Munglinup range-edge birds from all others; PC2 separates Australia from New York and the UK, with New Zealand between; PC3 spreads the eastern to southern Australian sites with Hobart furthest. Bird 715 (unassigned, grey) sits with the UK birds.](figures/pca.png)

PC1 separates the Munglinup range-edge birds from all others; PC2 separates Australia from New York and the UK, with New Zealand between; PC3 spreads the eastern to southern Australian sites with Hobart furthest. Bird 715 (unassigned, grey) sits with the UK birds.

56 fitted, 0 projected, 22 not in the PCA. 53,484 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: the two Munglinup pairs above the background (au09-au16 uncertain, leaning second degree; au17-au28 second degree) are recorded and both members kept; uk02's whole-row shift lifts all its pairs slightly.](figures/relatedness.png)

Filtered KING against IBS0: the two Munglinup pairs above the background (au09-au16 uncertain, leaning second degree; au17-au28 second degree) are recorded and both members kept; uk02's whole-row shift lifts all its pairs slightly.

1596 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately.

[1596 of 3003 possible pairs (TSV)](kinship.tsv) among 78 samples were measured. 1407 pairs have no usable measurement; a missing pair is not evidence that two samples are unrelated. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Depth and missingness

![Depth against missingness: the 21 MiSeq birds fail at about 0.1x; the 10x bird has high missingness at 56x because its REF calls are uncalled, not because of poor DNA.](figures/qc.png)

Depth against missingness: the 21 MiSeq birds fail at about 0.1x; the 10x bird has high missingness at 56x because its REF calls are uncalled, not because of poor DNA.

78 of 78 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Heterozygosity deficit against depth: Munglinup birds are the most homozygous (bottlenecked range edge); the 10x bird looks outbred only because its REF genotypes are uncalled; uk02 has excess heterozygosity (DNA quality concern).](figures/heterozygosity.png)

Heterozygosity deficit against depth: Munglinup birds are the most homozygous (bottlenecked range edge); the 10x bird looks outbred only because its REF genotypes are uncalled; uk02 has excess heterozygosity (DNA quality concern).

57 of 78 samples have filtered estimates. Pipeline F is available for 57 of them.

## Populations

### UK native range

8 samples. Native-range birds from north-east England [P1:Table S1] [P3:Results]; a tight cluster on PC2 (0.19-0.21) separate from the New York birds (report PCA). uk02_nwc is a member by sampling although it is outside the default cohort (DNA quality concern).

### North America (New York)

8 samples. Invasive North American birds, all from New York City [P3:Results], the 1890 introduction [P1:Introduction]; a tight cluster next to but distinct from the UK birds on PC2 (0.15-0.16). Bird 715 (SAMN04029017, "collected from North America" [P4:Appendix S4]) is left unassigned because the genetics place it with the UK birds rather than New York (calls.md, Populations).

### Australia, eastern and southern range

25 samples. P1 describes a "fairly continuous range that has strong substructure differentiating the eastern and southern halves" [P1:Introduction], with subclusters AU-EAST (Lemon Tree, Dubbo, Maitland) and AU-SOUTH (Wonthaggi, Hobart, Meningie, Condingup), Hay shared [P1:Fig. 1a]. In the report PCA these birds share PC1-PC2 and spread along PC3/PC4 from Maitland and Dubbo to Meningie, Condingup and Hobart; Tasmania (Hobart) is the most distinct part. Kept as one population with internal east-south structure from separate introductions; sv1000_unsw (Orange, NSW) falls among the eastern birds. Condingup (WA) groups with the southern birds as in P1.

### Western Australia range edge (Munglinup)

9 samples. P1 reports "extreme levels of genetic divergence at the western-most AU range-edge (Munglinup)", possibly from an undetected introduction [P1:Discussion]; all nine birds separate on PC1 (0.25-0.33) from every other bird, and they carry elevated background kinship ([DEC1](decisions.md#dec1), [DEC8](decisions.md#dec8)). Not merged with the rest of Australia.

### New Zealand

6 samples. Six birds caught in Marlborough, from the separately introduced New Zealand population [BP(PRJNA1165315)]; one cluster between the Australian and UK birds on PC2 (-0.01 to -0.05). The study paper (P5, not obtained) reports internal structure (restricted gene flow to Auckland), which a single site cannot show.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
