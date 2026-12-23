# *Erithacus rubecula* · Sample QC

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**61 of 65** samples in the default cohort across 2 populations. **64 of 65** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **65** |  |
| Individual WGS of this species | **65** |  |
| Pass QC | **64** | −1 failed QC |
| Wild or possibly wild | **64** |  |
| Eligible for selection | **64** |  |
| Default cohort | **61** | −3 relatives or reviewed exclusions |
| Strict subset (also `dna_quality = pass`) | **61** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Continental migrants | 39 | 39 | 39 | 37 | 37 |
| Continental residents (southern Spain and Ceuta) | 25 | 25 | 25 | 24 | 24 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [N790315](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094618/) (SAMEA115094618) | Continental migrants | **Relatedness** | Close relative of N790318 (high confidence). N790318 was kept | [DEC11](decisions.md#dec11) |
| [PN1886](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094667/) (SAMEA115094667) | Continental migrants | **Relatedness** | Close relative of PN1890 (high confidence). PN1890 was kept | [DEC8](decisions.md#dec8), [DEC9](decisions.md#dec9) |
| [N328798](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094646/) (SAMEA115094646) | Continental residents (southern Spain and Ceuta) | **Relatedness** | Close relative of N328777 (high confidence). N328777 was kept | [DEC10](decisions.md#dec10) |
| [bEriRub2](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4760689/) (SAMEA4760689) | — | **QC failure** | QC fail: genotype-dependent missingness (high-depth homozygous-reference genotypes missing) | [DEC6](decisions.md#dec6), [DEC7](decisions.md#dec7), [DEC15](decisions.md#dec15) |

<details>
<summary>Samples in the default cohort (61)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [L316731](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094640/) (SAMEA115094640) | Continental migrants | pass |
| [L316741](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094641/) (SAMEA115094641) | Continental migrants | pass |
| [L316757](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094642/) (SAMEA115094642) | Continental migrants | pass |
| [L517419](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094610/) (SAMEA115094610) | Continental migrants | pass |
| [L517445](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094612/) (SAMEA115094612) | Continental migrants | pass |
| [L517449](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094613/) (SAMEA115094613) | Continental migrants | pass |
| [L517450](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094614/) (SAMEA115094614) | Continental migrants | pass |
| [L517451](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094615/) (SAMEA115094615) | Continental migrants | pass |
| [L517455](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094616/) (SAMEA115094616) | Continental migrants | pass |
| [N238924](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094656/) (SAMEA115094656) | Continental migrants | pass |
| [N238927](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094657/) (SAMEA115094657) | Continental migrants | pass |
| [N238958](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094658/) (SAMEA115094658) | Continental migrants | pass |
| [N238963](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094659/) (SAMEA115094659) | Continental migrants | pass |
| [N238976](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094660/) (SAMEA115094660) | Continental migrants | pass |
| [N238982](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094661/) (SAMEA115094661) | Continental migrants | pass |
| [N238989](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094662/) (SAMEA115094662) | Continental migrants | pass |
| [N328758](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094643/) (SAMEA115094643) | Continental migrants | pass |
| [N790314](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094617/) (SAMEA115094617) | Continental migrants | pass |
| [N790317](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094619/) (SAMEA115094619) | Continental migrants | pass |
| [N790318](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094620/) (SAMEA115094620) | Continental migrants | pass |
| [N790323](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094621/) (SAMEA115094621) | Continental migrants | pass |
| [N790324](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094622/) (SAMEA115094622) | Continental migrants | pass |
| [N790350](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094623/) (SAMEA115094623) | Continental migrants | pass |
| [N790366](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094624/) (SAMEA115094624) | Continental migrants | pass |
| [N790374](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094625/) (SAMEA115094625) | Continental migrants | pass |
| [N790379](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094626/) (SAMEA115094626) | Continental migrants | pass |
| [N790410](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094627/) (SAMEA115094627) | Continental migrants | pass |
| [N790415](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094628/) (SAMEA115094628) | Continental migrants | pass |
| [N790416](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094629/) (SAMEA115094629) | Continental migrants | pass |
| [N859812](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094611/) (SAMEA115094611) | Continental migrants | pass |
| [OUT-0015](https://www.ncbi.nlm.nih.gov/biosample/SAMN12253986/) (SAMN12253986) | Continental migrants | pass |
| [PN16](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094663/) (SAMEA115094663) | Continental migrants | pass |
| [PN17](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094664/) (SAMEA115094664) | Continental migrants | pass |
| [PN1887](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094668/) (SAMEA115094668) | Continental migrants | pass |
| [PN1890](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094669/) (SAMEA115094669) | Continental migrants | pass |
| [PN58](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094665/) (SAMEA115094665) | Continental migrants | pass |
| [PN60](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094666/) (SAMEA115094666) | Continental migrants | pass |
| [L265441](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094633/) (SAMEA115094633) | Continental residents (southern Spain and Ceuta) | pass |
| [L316719](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094636/) (SAMEA115094636) | Continental residents (southern Spain and Ceuta) | pass |
| [L316720](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094637/) (SAMEA115094637) | Continental residents (southern Spain and Ceuta) | pass |
| [L316723](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094638/) (SAMEA115094638) | Continental residents (southern Spain and Ceuta) | pass |
| [L316724](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094639/) (SAMEA115094639) | Continental residents (southern Spain and Ceuta) | pass |
| [L381151](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094631/) (SAMEA115094631) | Continental residents (southern Spain and Ceuta) | pass |
| [L381194](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094652/) (SAMEA115094652) | Continental residents (southern Spain and Ceuta) | pass |
| [L679715](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094630/) (SAMEA115094630) | Continental residents (southern Spain and Ceuta) | pass |
| [L679724](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094632/) (SAMEA115094632) | Continental residents (southern Spain and Ceuta) | pass |
| [L679727](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094634/) (SAMEA115094634) | Continental residents (southern Spain and Ceuta) | pass |
| [L679733](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094635/) (SAMEA115094635) | Continental residents (southern Spain and Ceuta) | pass |
| [N185607](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094645/) (SAMEA115094645) | Continental residents (southern Spain and Ceuta) | pass |
| [N238816](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094650/) (SAMEA115094650) | Continental residents (southern Spain and Ceuta) | pass |
| [N238818](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094651/) (SAMEA115094651) | Continental residents (southern Spain and Ceuta) | pass |
| [N238820](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094653/) (SAMEA115094653) | Continental residents (southern Spain and Ceuta) | pass |
| [N238821](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094654/) (SAMEA115094654) | Continental residents (southern Spain and Ceuta) | pass |
| [N238823](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094655/) (SAMEA115094655) | Continental residents (southern Spain and Ceuta) | pass |
| [N328777](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094644/) (SAMEA115094644) | Continental residents (southern Spain and Ceuta) | pass |
| [N328806](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094647/) (SAMEA115094647) | Continental residents (southern Spain and Ceuta) | pass |
| [N328821](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094648/) (SAMEA115094648) | Continental residents (southern Spain and Ceuta) | pass |
| [N328832](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094649/) (SAMEA115094649) | Continental residents (southern Spain and Ceuta) | pass |
| [P2001](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094670/) (SAMEA115094670) | Continental residents (southern Spain and Ceuta) | pass |
| [P2004](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094671/) (SAMEA115094671) | Continental residents (southern Spain and Ceuta) | pass |
| [P2611](https://www.ncbi.nlm.nih.gov/biosample/SAMEA115094672/) (SAMEA115094672) | Continental residents (southern Spain and Ceuta) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 63 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **61 of 61** samples in the default cohort.

**PN1886** (SAMEA115094667) · pass with notes · outside the cohort  
DNA quality note: low depth (7.3x): raw genotypes show heterozygote dropout and only 14,132 of 85,038 primary-panel sites pass standard genotype filters; excluded from P1 analyses for a high proportion of missing genotypes

## Population structure

![Genetic structure of the passing birds: migrant and resident populations separate on the first axis; relatives left out of the default cohort are projected (hollow).](figures/pca.png)

Genetic structure of the passing birds: migrant and resident populations separate on the first axis; relatives left out of the default cohort are projected (hollow).

61 fitted, 3 projected, 1 not in the PCA. 46,204 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Kinship

![Filtered KING against IBS0: three first-degree pairs stand clear of the background, so one bird of each pair is left out of the default cohort.](figures/relatedness.png)

Filtered KING against IBS0: three first-degree pairs stand clear of the background, so one bird of each pair is left out of the default cohort.

2080 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 1 measured samples are assigned to no population; their pairs are shown separately.

[2080 of 2080 possible pairs (TSV)](kinship.tsv) among 65 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Heterozygosity

![Resident birds (Sierra Ojén, Ceuta) are more homozygous than migrants at similar depth, a population difference P1 also reports; the genome individual's negative F reflects missing homozygous-reference calls.](figures/heterozygosity.png)

Resident birds (Sierra Ojén, Ceuta) are more homozygous than migrants at similar depth, a population difference P1 also reports; the genome individual's negative F reflects missing homozygous-reference calls.

65 of 65 samples have filtered estimates. Pipeline F is available for 65 of them.

## Depth and missingness

![Depth against missingness: only the 10x genome individual has high missingness at high depth; the shallow PN1886 passes the rule thresholds.](figures/qc.png)

Depth against missingness: only the 10x genome individual has high missingness at high depth; the shallow PN1886 passes the rule thresholds.

65 of 65 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Populations

### Continental migrants

39 samples. P1 finds "clear population separation between all continental migrants, continental residents" and the Macaronesian islands in PCA, ADMIXTURE and phylogeny [P1:Results]; its continental migrants include German (MG), northern Spain (MI) and central Spain (GU) birds, and north-coast birds phenotyped as resident or uncertain "cluster by geography and not migratory behavior" with northern migrants [P1:Results]. In our primary panel these birds form one background: median filtered KING -0.005 to -0.017 within and between their sites, against about -0.06 with the residents (calls.md, Populations). Includes the German B10K bird SAMN12253986 (extrapolated from P1's German migrants and its own kinship pattern) and SAMEA115094643, sampled at the Sierra Ojén resident site but genetically a migrant, as P1 also reports for one southern-site bird. Residual structure: P1 reports that Guadarrama birds are differentiated from the other migrants and form a sister group to the southern residents; our within-Guadarrama median KING (-0.005) is higher than Guadarrama with northern sites (-0.015).

### Continental residents (southern Spain and Ceuta)

25 samples. P1 combines its continental resident sites (southern Spain RI, Ceuta RC, Morocco RM) as one group that split from the migrants around the start of the last glacial period and shows higher homozygosity [P1:Results]. In our primary panel the Sierra Ojén and Ceuta birds share elevated filtered F (0.03-0.10) and KING with each other well above their KING with migrants (Ojén-Ceuta median -0.041 vs migrant-resident about -0.06; calls.md, Populations). Residual structure: P1 sees Africa and Europe separate in its phylogeny but not in PCA or ADMIXTURE; our Ceuta sample is three birds. SAMEA115094643 from Sierra Ojén is excluded (genetically a migrant).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
