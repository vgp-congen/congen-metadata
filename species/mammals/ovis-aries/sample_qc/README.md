# *Ovis aries* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**3 of 26** samples in the default cohort across 2 populations. **23 of 26** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **26** |  |
| Individual WGS of this species | **25** | −1 pools, non-WGS or other species |
| Pass QC | **23** | −2 failed QC |
| Wild or possibly wild | **3** | −20 captive, bred line or unknown |
| Eligible for selection | **3** |  |
| Default cohort | **3** |  |
| Strict subset (also `dna_quality = pass`) | **3** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| European mouflon (Säppi) | 3 | 3 | 3 | 3 | 3 |
| Domestic sheep | 22 | 20 | 0 | 0 | 0 |
| *Unassigned* | 1 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [96_clean](https://www.ncbi.nlm.nih.gov/biosample/SAMN47932393/) (SAMN47932393) | Domestic sheep | **Sample type** | type bred line |  |
| [AUBORM000000000020](https://www.ncbi.nlm.nih.gov/biosample/SAMN07344165/) (SAMN07344165) | Domestic sheep | **Sample type** | type bred line |  |
| [CMCAMU000000000016](https://www.ncbi.nlm.nih.gov/biosample/SAMN11022558/) (SAMN11022558) | Domestic sheep | **Sample type** | type bred line |  |
| [D](https://www.ncbi.nlm.nih.gov/biosample/SAMN44414226/) (SAMN44414226) | Domestic sheep | **Sample type** | type bred line |  |
| [D](https://www.ncbi.nlm.nih.gov/biosample/SAMN44414283/) (SAMN44414283) | Domestic sheep | **Sample type** | type bred line |  |
| [Dmilk11C](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112160742/) (SAMEA112160742) | Domestic sheep | **QC failure** | non-WGS: methylation | [DEC5](decisions.md#dec5) |
| [ETARBU000000000100](https://www.ncbi.nlm.nih.gov/biosample/SAMN11022721/) (SAMN11022721) | Domestic sheep | **Sample type** | type bred line |  |
| [EXS001](https://www.ncbi.nlm.nih.gov/biosample/SAMEA5239890/) (SAMEA5239890) | Domestic sheep | **Sample type** | type bred line | [DEC11](decisions.md#dec11) |
| [H36](https://www.ncbi.nlm.nih.gov/biosample/SAMN15575712/) (SAMN15575712) | Domestic sheep | **Sample type** | type bred line |  |
| [H54](https://www.ncbi.nlm.nih.gov/biosample/SAMN15575730/) (SAMN15575730) | Domestic sheep | **Sample type** | type bred line |  |
| [KH35A](https://www.ncbi.nlm.nih.gov/biosample/SAMN43821053/) (SAMN43821053) | Domestic sheep | **Sample type** | type bred line |  |
| [NZCMPM100016647605](https://www.ncbi.nlm.nih.gov/biosample/SAMN05285224/) (SAMN05285224) | Domestic sheep | **Sample type** | type bred line |  |
| [NZCPWM100017160543](https://www.ncbi.nlm.nih.gov/biosample/SAMN05285148/) (SAMN05285148) | Domestic sheep | **QC failure** | QC fail: depth below 5× (4.0×) |  |
| [OAR0496](https://www.ncbi.nlm.nih.gov/biosample/SAMEA112775188/) (SAMEA112775188) | Domestic sheep | **Sample type** | type bred line | [DEC17](decisions.md#dec17) |
| [OAR342](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8492257/) (SAMEA8492257) | Domestic sheep | **Sample type** | type bred line |  |
| [SFK1](https://www.ncbi.nlm.nih.gov/biosample/SAMN23487767/) (SAMN23487767) | Domestic sheep | **Sample type** | type bred line |  |
| [TH-5](https://www.ncbi.nlm.nih.gov/biosample/SAMN44773879/) (SAMN44773879) | Domestic sheep | **Sample type** | type bred line | [DEC6](decisions.md#dec6) |
| [WZMQ_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN27647613/) (SAMN27647613) | Domestic sheep | **Sample type** | type bred line |  |
| [X-471](https://www.ncbi.nlm.nih.gov/biosample/SAMN28099837/) (SAMN28099837) | Domestic sheep | **Sample type** | type bred line | [DEC7](decisions.md#dec7) |
| [YNS_54](https://www.ncbi.nlm.nih.gov/biosample/SAMN25524948/) (SAMN25524948) | Domestic sheep | **Sample type** | type bred line |  |
| [YNS_88](https://www.ncbi.nlm.nih.gov/biosample/SAMN25524982/) (SAMN25524982) | Domestic sheep | **Sample type** | type bred line |  |
| [s63](https://www.ncbi.nlm.nih.gov/biosample/SAMN43821096/) (SAMN43821096) | Domestic sheep | **Sample type** | type bred line |  |
| [Ovis musimon](https://www.ncbi.nlm.nih.gov/biosample/SAMN06909321/) (SAMN06909321) | — | **QC failure** | QC fail: missingness above 0.50 (f_miss 0.60) | [DEC3](decisions.md#dec3), [DEC4](decisions.md#dec4) |

<details>
<summary>Samples in the default cohort (3)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [MUF1](https://www.ncbi.nlm.nih.gov/biosample/SAMN21500175/) (SAMN21500175) | European mouflon (Säppi) | pass |
| [MUF2-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN21500176/) (SAMN21500176) | European mouflon (Säppi) | pass |
| [MUF3-1](https://www.ncbi.nlm.nih.gov/biosample/SAMN21500177/) (SAMN21500177) | European mouflon (Säppi) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 22 pass · 1 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **3 of 3** samples in the default cohort.

**YNS_88** (SAMN25524982) · pass with notes · outside the cohort  
DNA quality note: heterozygote allele balance more dispersed than in depth-matched peers; no excess other-allele reads at homozygotes

## Population structure

![The three Säppi mouflon form their own cluster apart from the domestic breeds; X-471 (Tibetan sheep from an argali hybrid programme) sits with the domestic sheep.](figures/pca.png)

The three Säppi mouflon form their own cluster apart from the domestic breeds; X-471 (Tibetan sheep from an argali hybrid programme) sits with the domestic sheep.

23 fitted, 0 projected, 3 not in the PCA. 28,368 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![The wild mouflon have far higher F than the domestic breeds at similar depth, as expected for a small island population scored against mostly domestic allele frequencies.](figures/heterozygosity.png)

The wild mouflon have far higher F than the domestic breeds at similar depth, as expected for a small island population scored against mostly domestic allele frequencies.

25 of 26 samples have filtered estimates.

## Depth and missingness

![Three samples fail: one shallow (4x), one zoo mouflon with high missingness, one bisulfite (non-WGS) sample.](figures/qc.png)

Three samples fail: one shallow (4x), one zoo mouflon with high missingness, one bisulfite (non-WGS) sample.

26 of 26 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Sampling locations

![Only the three wild mouflon have a biological origin: one shared point on Säppi island, Finland.](figures/map.png)

Only the three wild mouflon have a biological origin: one shared point on Säppi island, Finland.

23 of 26 samples have no coordinates and are not shown. Marker size shows the number of samples at a site.

## Populations

### European mouflon (Säppi)

3 samples. An introduced island population of European mouflon descended from Sardinian stock [P18] [P2]; the three form a tight cluster on PC1 apart from every domestic animal and share elevated within-group kinship. Only three animals, all female, from one point

### Domestic sheep

22 samples. All domestic animals of the sheet (named breeds, crosses and village or farm sheep). One population only in the sense of the domestic gene pool: PC2 separates European and Australasian breeds from Asian breeds and PC3-PC4 separate the African and Yunnan animals, so breed or regional groups need their own treatment. Includes failing samples (membership is independent of QC)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
