# *Anser anser* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Provenance (JSON)](provenance.json)

**13 of 40** samples in the default cohort across 6 populations. **40 of 40** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **40** |  |
| Individual WGS of this species | **40** |  |
| Pass QC | **40** |  |
| Wild or possibly wild | **13** | −27 captive, bred line or unknown |
| Eligible for selection | **13** |  |
| Default cohort | **13** |  |
| Strict subset (also `dna_quality = pass`) | **4** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Northern European greylag | 7 | 7 | 7 | 7 | 3 |
| Eastern greylag (rubrirostris) | 5 | 5 | 5 | 5 | 1 |
| Prespa Lakes greylag | 1 | 1 | 1 | 1 | 0 |
| Landes goose (breed) | 15 | 15 | 0 | 0 | 0 |
| Roman goose (breed) | 9 | 9 | 0 | 0 | 0 |
| Yili goose (breed) | 1 | 1 | 0 | 0 | 0 |
| *Unassigned* | 2 | 2 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

<details>
<summary>27 samples outside the default cohort</summary>

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [LD01](https://www.ncbi.nlm.nih.gov/biosample/SAMN26740353/) (SAMN26740353) | Landes goose (breed) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [LD02](https://www.ncbi.nlm.nih.gov/biosample/SAMN26740354/) (SAMN26740354) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD03](https://www.ncbi.nlm.nih.gov/biosample/SAMN26740355/) (SAMN26740355) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD04](https://www.ncbi.nlm.nih.gov/biosample/SAMN26740356/) (SAMN26740356) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD05](https://www.ncbi.nlm.nih.gov/biosample/SAMN26740357/) (SAMN26740357) | Landes goose (breed) | **Sample type** | type bred line | [DEC8](decisions.md#dec8) |
| [LD06](https://www.ncbi.nlm.nih.gov/biosample/SAMN26740358/) (SAMN26740358) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD1](https://www.ncbi.nlm.nih.gov/biosample/SAMN21928430/) (SAMN21928430) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD19](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814035/) (SAMN16814035) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD3](https://www.ncbi.nlm.nih.gov/biosample/SAMN21928432/) (SAMN21928432) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD30](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814046/) (SAMN16814046) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD31](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814047/) (SAMN16814047) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD32](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814048/) (SAMN16814048) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD33](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814049/) (SAMN16814049) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD38](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814054/) (SAMN16814054) | Landes goose (breed) | **Sample type** | type bred line |  |
| [LD46](https://www.ncbi.nlm.nih.gov/biosample/SAMN16814062/) (SAMN16814062) | Landes goose (breed) | **Sample type** | type bred line |  |
| [RM10](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744292/) (SAMN18744292) | Roman goose (breed) | **Sample type** | type bred line |  |
| [RM2](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744284/) (SAMN18744284) | Roman goose (breed) | **Sample type** | type bred line |  |
| [RM3](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744285/) (SAMN18744285) | Roman goose (breed) | **Sample type** | type bred line |  |
| [RM4](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744286/) (SAMN18744286) | Roman goose (breed) | **Sample type** | type bred line |  |
| [RM5](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744287/) (SAMN18744287) | Roman goose (breed) | **Sample type** | type bred line |  |
| [RM6](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744288/) (SAMN18744288) | Roman goose (breed) | **Sample type** | type bred line |  |
| [RM7](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744289/) (SAMN18744289) | Roman goose (breed) | **Sample type** | type bred line |  |
| [RM8](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744290/) (SAMN18744290) | Roman goose (breed) | **Sample type** | type bred line |  |
| [RM9](https://www.ncbi.nlm.nih.gov/biosample/SAMN18744291/) (SAMN18744291) | Roman goose (breed) | **Sample type** | type bred line |  |
| [YL2](https://www.ncbi.nlm.nih.gov/biosample/SAMN21928428/) (SAMN21928428) | Yili goose (breed) | **Sample type** | type bred line |  |
| [AnAn01U02](https://www.ncbi.nlm.nih.gov/biosample/SAMEA104378306/) (SAMEA104378306) | — | **Sample type** | type captive (possible) | [DEC3](decisions.md#dec3), [DEC10](decisions.md#dec10) |
| [YL3](https://www.ncbi.nlm.nih.gov/biosample/SAMN21928429/) (SAMN21928429) | — | **Sample type** | type bred line | [DEC6](decisions.md#dec6) |

</details>

<details>
<summary>Samples in the default cohort (13)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [AnAn01U04](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262521/) (SAMEA112262521) | Eastern greylag (rubrirostris) | pass with notes |
| [AnAn01U05](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262522/) (SAMEA112262522) | Eastern greylag (rubrirostris) | pass with notes |
| [AnAn01U06](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262523/) (SAMEA112262523) | Eastern greylag (rubrirostris) | pass with notes |
| [AnAn01U07](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262524/) (SAMEA112262524) | Eastern greylag (rubrirostris) | pass with notes |
| [AnAn01U08](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262525/) (SAMEA112262525) | Eastern greylag (rubrirostris) | pass |
| [AnAn01U01](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262519/) (SAMEA112262519) | Northern European greylag | pass |
| [AnAn01U02b](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262520/) (SAMEA112262520) | Northern European greylag | pass |
| [AnAn01U11](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262527/) (SAMEA112262527) | Northern European greylag | pass with notes |
| [AnAn01U12](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262528/) (SAMEA112262528) | Northern European greylag | pass with notes |
| [AnAn01U13](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262529/) (SAMEA112262529) | Northern European greylag | pass with notes |
| [AnAn01U14](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262530/) (SAMEA112262530) | Northern European greylag | pass with notes |
| [AnAn01U15](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262531/) (SAMEA112262531) | Northern European greylag | pass |
| [AnAn01U09](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112262526/) (SAMEA112262526) | Prespa Lakes greylag | pass with notes |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 31 pass · 9 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **4 of 13** samples in the default cohort.

**AnAn01U04** (SAMEA112262521) · pass with notes · in the default cohort  
subspecies rubrirostris by sampling locality; DNA quality note: Uneven GC-dependent coverage. Mean depth is 29.1× and median genotype depth is 8× (7× on chromosomes 1–9). The kinship filters retain genotypes at 26.4% of autosomal QC sites. Filtered heterozygosity is within the range of other wild greylags.

**AnAn01U05** (SAMEA112262522) · pass with notes · in the default cohort  
subspecies rubrirostris by sampling locality; DNA quality note: Extremely uneven GC-dependent coverage. Mean depth is 21.6× and median genotype depth is 5× (3× on chromosomes 1–9). The kinship filters retain genotypes at 8.0% of autosomal QC sites. Heterozygote dropout can inflate estimates of inbreeding. Many high-depth genotypes have strong read support in well-mapped regions. See species notes.

**AnAn01U06** (SAMEA112262523) · pass with notes · in the default cohort  
subspecies rubrirostris by sampling locality; DNA quality note: Extremely uneven GC-dependent coverage. Mean depth is 27.0× and median genotype depth is 6× (5× on chromosomes 1–9). The kinship filters retain genotypes at 16.0% of autosomal QC sites. Heterozygote dropout can inflate estimates of inbreeding. Filtered heterozygosity is within the range of other wild greylags.

**AnAn01U07** (SAMEA112262524) · pass with notes · in the default cohort  
subspecies rubrirostris by sampling locality; DNA quality note: Uneven GC-dependent coverage. Mean depth is 23.6× and median genotype depth is 9× (7× on chromosomes 1–9). The kinship filters retain genotypes at 33.2% of autosomal QC sites. Filtered heterozygosity is within the range of other wild greylags.

**AnAn01U09** (SAMEA112262526) · pass with notes · in the default cohort  
DNA quality note: Extremely uneven GC-dependent coverage. Mean depth is 26.4× and median genotype depth is 5× (4× on chromosomes 1–9). The kinship filters retain genotypes at 10.1% of autosomal QC sites. Heterozygote dropout can inflate estimates of inbreeding. Filtered heterozygosity is within the range of other wild greylags.

**AnAn01U11** (SAMEA112262527) · pass with notes · in the default cohort  
DNA quality note: Uneven GC-dependent coverage. Mean depth is 30.9× and median genotype depth is 13× (10× on chromosomes 1–9). The kinship filters retain genotypes at 40.3% of autosomal QC sites. Filtered heterozygosity is within the range of other wild greylags.

**AnAn01U12** (SAMEA112262528) · pass with notes · in the default cohort  
DNA quality note: Uneven GC-dependent coverage. Mean depth is 12.9× and median genotype depth is 11× (9× on chromosomes 1–9). The kinship filters retain genotypes at 58.6% of autosomal QC sites. Filtered heterozygosity is within the range of other wild greylags.

**AnAn01U13** (SAMEA112262529) · pass with notes · in the default cohort  
DNA quality note: Uneven GC-dependent coverage. Mean depth is 16.5× and median genotype depth is 13× (11× on chromosomes 1–9). The kinship filters retain genotypes at 63.9% of autosomal QC sites. Filtered heterozygosity is within the range of other wild greylags.

**AnAn01U14** (SAMEA112262530) · pass with notes · in the default cohort  
DNA quality note: Uneven GC-dependent coverage. Mean depth is 19.1× and median genotype depth is 8× (6× on chromosomes 1–9). The kinship filters retain genotypes at 24.8% of autosomal QC sites. Heterozygote dropout can inflate estimates of inbreeding. Filtered heterozygosity is within the range of other wild greylags.

## Population structure

![The first two principal components separate wild greylags from domestic breeds and distinguish the major domestic lineages. Among wild birds, PC3 separates Sweden and Finland from Iran and Kazakhstan. The single Greek bird falls near the eastern birds on PC3 but separates strongly on PC4, consistent with its inferred origin in the isolated Prespa Lakes population.](figures/pca.png)

The first two principal components separate wild greylags from domestic breeds and distinguish the major domestic lineages. Among wild birds, PC3 separates Sweden and Finland from Iran and Kazakhstan. The single Greek bird falls near the eastern birds on PC3 but separates strongly on PC4, consistent with its inferred origin in the isolated Prespa Lakes population.

38 fitted, 2 projected, 0 not in the PCA. 33,706 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![The wild greylags are far more heterozygous than the Landes and Yili domestic breeds; the GC-biased greylags have low median genotype depth but ordinary filtered F, and the hybrid Yili goose YL3 has extreme excess heterozygosity.](figures/heterozygosity.png)

The wild greylags are far more heterozygous than the Landes and Yili domestic breeds; the GC-biased greylags have low median genotype depth but ordinary filtered F, and the hybrid Yili goose YL3 has extreme excess heterozygosity.

40 of 40 samples have filtered estimates. Pipeline F is available for 40 of them.

## Depth and missingness

![All samples pass the depth and missingness criteria. Nine wild birds have uneven coverage that tracks GC content. U05 averages 21.6×, yet the kinship filters retain genotypes at only 8.0% of autosomal QC sites.](figures/qc.png)

All samples pass the depth and missingness criteria. Nine wild birds have uneven coverage that tracks GC content. U05 averages 21.6×, yet the kinship filters retain genotypes at only 8.0% of autosomal QC sites.

40 of 40 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![One first-degree pair (Landes LD01-LD05) and a few second-degree ties among the domestic breeds; among wild greylags only a weak Finnish pair (SAMEA112262530-SAMEA112262531), recorded but not pruned.](figures/relatedness.png)

One first-degree pair (Landes LD01-LD05) and a few second-degree ties among the domestic breeds; among wild greylags only a weak Finnish pair (SAMEA112262530-SAMEA112262531), recorded but not pruned.

780 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 2 measured samples are assigned to no population; their pairs are shown separately.

[780 of 780 possible pairs (TSV)](kinship.tsv) among 40 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Gc and depth

![Gc and depth](figures/gc-and-depth.png)

## Mapping comparison

![Mapping comparison](figures/mapping-comparison.png)

## Prespa

![Prespa](figures/prespa.png)

## Two greylags

![Two greylags](figures/two-greylags.png)

## Populations

### Northern European greylag

7 samples. Wild greylags from Sweden (Uppland, Öland) and Finland (five sites) [P3:Additional file 1 Table S1]. They form one end of report PCA PC3 (scores +0.08 to +0.46, a gradient from the Swedish to the Finnish birds) and of pipeline PC3, apart from the eastern birds; their pairwise kinship is ordinary ([DEC1](decisions.md#dec1)). P5 lists Northern and Southern Finland among its wild graylag populations [P5:Supplementary File 1 Table S1]; the Sweden-Finland gradient is left within the group

### Eastern greylag (rubrirostris)

5 samples. Wild greylags from Gilan and Fereydunkenar (Iran, wintering birds) and Kulykol (Kazakhstan) [P3:Additional file 1 Table S1]; P5 states "we can be confident that the Iranian and Kazakhstani samples belonged to the eastern subspecies rubrirostris" [P5:Materials and methods, Sampling]. They separate from the Northern European birds on report PCA PC3 (-0.35 to -0.19) and pipeline PC3, including the evenly covered Kazakh bird SAMEA112262525, so the split is not a coverage artifact. The Iranian birds were sampled in winter, so their breeding populations are unknown.

### Prespa Lakes greylag

1 samples. U09 (GR1) was collected at Miliónas near Little Prespa [P3:Additional file 1 Table S1] [D6]. The lakes support a small resident population with evidence of genetic isolation and a past bottleneck [P16:Results and Discussion]. U09 falls near the eastern birds on PC3 but separates on PC4. The separation persists at sites called in all 13 wild birds. We infer local membership from the collection site and genetic evidence ([DEC15](decisions.md#dec15)). Individual residency is unconfirmed.

### Landes goose (breed)

15 samples. Landes/Landaise domestic breed in three projects (P6 Jiangxi flock, P7 China Agricultural University birds); one tight cluster in report PCA (PC1 0.14-0.15, PC2 0.12-0.16) and pipeline PCA, high filtered F (0.33-0.45) as expected for a closed breed. Contains first- and second-degree families ([DEC8](decisions.md#dec8), [DEC9](decisions.md#dec9))

### Roman goose (breed)

9 samples. Roman domestic breed of PRJNA722049 [BP(PRJNA722049)]; a separate cluster on report PCA PC2 (-0.17 to -0.35) from the Landes geese and the wild greylags

### Yili goose (breed)

1 samples. Yili domestic breed of Xinjiang [P7:Methods, Sampling]; P7 finds structure within the breed from Chinese domestic goose introgression. The hybrid YL3 (SAMN21928429), which P7 places in its own group (YL pop1) and which carries recent Anser cygnoides ancestry ([DEC6](decisions.md#dec6)), is left unassigned

[Coverage, sex metadata and population structure in the greylag goose](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
