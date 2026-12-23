# *Coregonus lavaretus* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**29 of 61** samples in the default cohort across 6 populations. **31 of 61** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **61** |  |
| Individual WGS of this species | **32** | −29 pools, non-WGS or other species |
| Pass QC | **31** | −1 failed QC |
| Wild or possibly wild | **31** |  |
| Eligible for selection | **29** | −2 withheld (see below) |
| Default cohort | **29** |  |
| Strict subset (also `dna_quality = pass`) | **28** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Lake Muddus | 2 | 2 | 2 | 2 | 2 |
| Lake Glenstrup | 5 | 5 | 5 | 5 | 5 |
| Lake Flynder | 5 | 5 | 5 | 5 | 5 |
| Lake Nors | 5 | 5 | 5 | 5 | 5 |
| Nissum and Ringkoebing fjords | 10 | 10 | 10 | 10 | 10 |
| Achterwasser | 5 | 4 | 4 | 2 | 1 |
| *Unassigned* | 29 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>32 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [R33WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331678/) (SAMN38331678) | Achterwasser | **DNA quality** | flag: DNA quality concern (allele-balance distortion and other-allele reads at homozygous calls). Check read-level minor-allele fractions at sites homozygous in Achterwasser peers R50 and R5 | [DEC8](decisions.md#dec8), [DEC10](decisions.md#dec10) |
| [R3WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331681/) (SAMN38331681) | Achterwasser | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygous calls | [DEC7](decisions.md#dec7), [DEC10](decisions.md#dec10) |
| [R45WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331679/) (SAMN38331679) | Achterwasser | **DNA quality** | flag: DNA quality concern (allele-balance distortion and other-allele reads at homozygous calls). Check read-level minor-allele fractions at sites homozygous in Achterwasser peers R50 and R5 | [DEC8](decisions.md#dec8), [DEC10](decisions.md#dec10) |
| [wgbs_LF107](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560632/) (SAMN12560632) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.67); depth below 5× (2.9×) |  |
| [wgbs_LF108p](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560631/) (SAMN12560631) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.64); depth below 5× (3.6×) |  |
| [wgbs_LF109](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560630/) (SAMN12560630) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.64); depth below 5× (4.4×) |  |
| [wgbs_LF111](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560629/) (SAMN12560629) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.62); depth below 5× (4.3×) |  |
| [wgbs_LF112](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560628/) (SAMN12560628) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.63); depth below 5× (4.7×) |  |
| [wgbs_LF113](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560627/) (SAMN12560627) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.62) |  |
| [wgbs_LF115](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560626/) (SAMN12560626) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.62); depth below 5× (5.0×) |  |
| [wgbs_LF116](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560625/) (SAMN12560625) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.64); depth below 5× (4.2×) |  |
| [wgbs_LF33](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560616/) (SAMN12560616) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.65); depth below 5× (3.5×) |  |
| [wgbs_LF34](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560615/) (SAMN12560615) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.64); depth below 5× (3.9×) |  |
| [wgbs_LF35](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560614/) (SAMN12560614) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.66); depth below 5× (3.4×) |  |
| [wgbs_LF37](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560612/) (SAMN12560612) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.63); depth below 5× (3.8×) |  |
| [wgbs_LF38](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560611/) (SAMN12560611) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.64); depth below 5× (3.9×) |  |
| [wgbs_LF41](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560609/) (SAMN12560609) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.65); depth below 5× (4.0×) |  |
| [wgbs_Z1](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560608/) (SAMN12560608) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.63); depth below 5× (4.5×) |  |
| [wgbs_Z11](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560607/) (SAMN12560607) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.62); depth below 5× (4.4×) |  |
| [wgbs_Z12](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560606/) (SAMN12560606) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.63); depth below 5× (4.2×) |  |
| [wgbs_Z13](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560605/) (SAMN12560605) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.63); depth below 5× (4.7×) |  |
| [wgbs_Z15](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560604/) (SAMN12560604) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.63); depth below 5× (4.5×) |  |
| [wgbs_Z19](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560603/) (SAMN12560603) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.62) |  |
| [wgbs_Z23](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560624/) (SAMN12560624) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.63); depth below 5× (4.5×) |  |
| [wgbs_Z27](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560623/) (SAMN12560623) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.64); depth below 5× (4.5×) |  |
| [wgbs_Z29](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560622/) (SAMN12560622) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.62); depth below 5× (4.3×) |  |
| [wgbs_Z3](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560601/) (SAMN12560601) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.64); depth below 5× (4.4×) |  |
| [wgbs_Z30](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560621/) (SAMN12560621) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.61) |  |
| [wgbs_Z31](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560620/) (SAMN12560620) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.63); depth below 5× (4.4×) |  |
| [wgbs_Z34](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560619/) (SAMN12560619) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.63); depth below 5× (4.3×) |  |
| [wgbs_Z35](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560618/) (SAMN12560618) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.62) |  |
| [wgbs_Z37](https://www.ncbi.nlm.nih.gov/biosample/SAMN12560617/) (SAMN12560617) | — | **QC failure** | non-WGS: methylation; QC fail: missingness above 0.50 (f_miss 0.64); depth below 5× (4.1×) |  |

</details>

<details>
<summary>Samples in the default cohort (29)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [R50WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331680/) (SAMN38331680) | Achterwasser | pass |
| [R5WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331682/) (SAMN38331682) | Achterwasser | pass with notes |
| [ST23WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331725/) (SAMN38331725) | Lake Flynder | pass |
| [ST25WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331721/) (SAMN38331721) | Lake Flynder | pass |
| [ST29WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331722/) (SAMN38331722) | Lake Flynder | pass |
| [ST36WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331723/) (SAMN38331723) | Lake Flynder | pass |
| [ST37WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331724/) (SAMN38331724) | Lake Flynder | pass |
| [P192133WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331633/) (SAMN38331633) | Lake Glenstrup | pass |
| [P192135WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331634/) (SAMN38331634) | Lake Glenstrup | pass |
| [P192136WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331635/) (SAMN38331635) | Lake Glenstrup | pass |
| [P192139WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331636/) (SAMN38331636) | Lake Glenstrup | pass |
| [P192140WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331637/) (SAMN38331637) | Lake Glenstrup | pass |
| [909](https://www.ncbi.nlm.nih.gov/biosample/SAMEA13927290/) (SAMEA13927290) | Lake Muddus | pass |
| [910](https://www.ncbi.nlm.nih.gov/biosample/SAMEA13927291/) (SAMEA13927291) | Lake Muddus | pass |
| [P192216WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331758/) (SAMN38331758) | Lake Nors | pass |
| [P192217WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331759/) (SAMN38331759) | Lake Nors | pass |
| [P192218WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331760/) (SAMN38331760) | Lake Nors | pass |
| [P192219WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331761/) (SAMN38331761) | Lake Nors | pass |
| [P192221WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331762/) (SAMN38331762) | Lake Nors | pass |
| [NIS10WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331700/) (SAMN38331700) | Nissum and Ringkoebing fjords | pass |
| [NIS12WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331701/) (SAMN38331701) | Nissum and Ringkoebing fjords | pass |
| [NIS15WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331702/) (SAMN38331702) | Nissum and Ringkoebing fjords | pass |
| [NIS2WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331704/) (SAMN38331704) | Nissum and Ringkoebing fjords | pass |
| [NIS9WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331703/) (SAMN38331703) | Nissum and Ringkoebing fjords | pass |
| [RIN21WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331744/) (SAMN38331744) | Nissum and Ringkoebing fjords | pass |
| [RIN25WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331745/) (SAMN38331745) | Nissum and Ringkoebing fjords | pass |
| [RIN27WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331746/) (SAMN38331746) | Nissum and Ringkoebing fjords | pass |
| [RIN2WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331748/) (SAMN38331748) | Nissum and Ringkoebing fjords | pass |
| [RIN31WGS](https://www.ncbi.nlm.nih.gov/biosample/SAMN38331747/) (SAMN38331747) | Nissum and Ringkoebing fjords | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 28 pass · 1 pass with notes · 2 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **28 of 29** samples in the default cohort.

**R33WGS** (SAMN38331678) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion and other-allele reads at homozygous calls). Check read-level minor-allele fractions at sites homozygous in Achterwasser peers R50 and R5

**R45WGS** (SAMN38331679) · pass with concern · outside the cohort  
flag: DNA quality concern (allele-balance distortion and other-allele reads at homozygous calls). Check read-level minor-allele fractions at sites homozygous in Achterwasser peers R50 and R5

**R5WGS** (SAMN38331682) · pass with notes · in the default cohort  
DNA quality note: more other-allele reads at homozygous calls than most peers, with ordinary heterozygote allele balance

## Population structure

![Each lake or lagoon is its own cluster: Lake Muddus on PC1, Lake Glenstrup on PC2, Lake Flynder on PC3 and Achterwasser on PC4, while Nissum and Ringkoebing fjord fish overlap as one population.](figures/pca.png)

Each lake or lagoon is its own cluster: Lake Muddus on PC1, Lake Glenstrup on PC2, Lake Flynder on PC3 and Achterwasser on PC4, while Nissum and Ringkoebing fjord fish overlap as one population.

29 fitted, 0 projected, 32 not in the PCA. 6,024 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Depth and missingness

![Depth against missingness: the 29 bisulfite (WGBS) samples sit at 3-6x and 61-67% missing and fail; all 32 WGS samples pass the fixed criteria, one Achterwasser fish (R3) fails by judgement and two carry DNA quality concerns.](figures/qc.png)

Depth against missingness: the 29 bisulfite (WGBS) samples sit at 3-6x and 61-67% missing and fail; all 32 WGS samples pass the fixed criteria, one Achterwasser fish (R3) fails by judgement and two carry DNA quality concerns.

61 of 61 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Filtered F follows population history (Lake Glenstrup most homozygous, Achterwasser least); Achterwasser R3 stands below its peers from excess heterozygous calls. Pipeline F is about 0.85 for every sample because most QC sites vary only in the bisulfite samples.](figures/heterozygosity.png)

Filtered F follows population history (Lake Glenstrup most homozygous, Achterwasser least); Achterwasser R3 stands below its peers from excess heterozygous calls. Pipeline F is about 0.85 for every sample because most QC sites vary only in the bisulfite samples.

32 of 61 samples have filtered estimates. Pipeline F is available for 32 of them.

## Kinship

![No first-degree relatives: all within-population pairs sit near zero except Achterwasser pairs involving the three fish with allele-balance anomalies, which are inflated by those anomalies rather than shown to be kin.](figures/relatedness.png)

No first-degree relatives: all within-population pairs sit near zero except Achterwasser pairs involving the three fish with allele-balance anomalies, which are inflated by those anomalies rather than shown to be kin.

496 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[496 of 496 possible pairs (TSV)](kinship.tsv) among 32 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### Lake Muddus

2 samples. The two outgroup fish P3 took from one lake, "Muddus" [P3:Supplementary Data 1]; in the report PCA they form their own cluster far from all Danish and German fish (PC1 0.62 against -0.06 to 0.21 for the rest; pca/pca.tsv) and their filtered KING with them is -0.20 to -0.87 (kinship/pairs_stats.tsv), while their mutual KING is near zero (-0.0137). A northern Fennoscandian lake population (country uncertain, samples.tsv). Only two fish.

### Lake Glenstrup

5 samples. P1 population GLEN, an isolated freshwater lake: "The freshwater lake population GLEN separated from the other populations at K=3" and "GLEN showed the strongest signals of genetic drift among all populations" [P1:Results]; WGS FST 0.11-0.14 to every other population [P1:Table 2]; highest inbreeding (FROH 0.35-0.37) [P1:Table S5]. Its own cluster on report PC2.

### Lake Flynder

5 samples. P1 population FLYN, an isolated freshwater lake that "separated into their own groups at K=6 and K=7" with NORS [P1:Results]; WGS FST 0.057-0.128 to the others [P1:Table 2]; FROH 0.18-0.19 [P1:Table S5]. Its own cluster on report PC3. Kept apart from Lake Nors: the two lakes are not connected and differ as much as lakes and fjords do (FST 0.057).

### Lake Nors

5 samples. P1 population NORS, an isolated freshwater lake that separates at K=6 [P1:Results]; WGS FST 0.04-0.11 to the others [P1:Table 2]. A distinct, though less separated, cluster in the report PCA (PC3 0.07-0.10, PC4 0.09-0.12).

### Nissum and Ringkoebing fjords

10 samples. P1 populations NIS and RIN, neighbouring brackish lagoons of the Danish North Sea coast: "PCA ... could separate all populations except the neighbouring brackish fjord populations, RIN and NIS", WGS FST 0.00000 and "RIN and NIS that did not separate even at K=10" [P1:Results] [P1:Table 2]. The ten fish overlap in the report PCA, so they are one population.

### Achterwasser

5 samples. P1 population ACHT, the Baltic anadromous population of the Peene lagoon, the most diverse population and differentiated from all Danish ones (WGS FST 0.06-0.14) [P1:Table 2] [P1:Results]; P5 places it in the only surviving anadromous population of the Peene/Odra drainage [P5:Discussion]. Its own cluster on report PC4 (two fitted fish; R33 and R45 are left out of the fit for DNA quality concerns and R3 fails QC, but all five are listed here because membership is independent of QC).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
