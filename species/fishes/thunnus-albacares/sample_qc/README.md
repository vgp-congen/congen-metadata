# *Thunnus albacares* · Sample QC

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**7 of 11** samples in the default cohort across 3 populations. **8 of 11** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **11** |  |
| Individual WGS of this species | **11** |  |
| Pass QC | **8** | −3 failed QC |
| Wild or possibly wild | **8** |  |
| Eligible for selection | **7** | −1 withheld (see below) |
| Default cohort | **7** |  |
| Strict subset (also `dna_quality = pass`) | **7** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| Atlantic | 8 | 5 | 5 | 5 | 5 |
| Indo-Pacific | 2 | 2 | 2 | 1 | 1 |
| Arabian Sea | 1 | 1 | 1 | 1 | 1 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [CAP247](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4032484/) (SAMEA4032484) | Atlantic | **QC failure** | QC fail: frequency-dependent other-allele reads at homozygotes and allele-balance distortion genome-wide | [DEC5](decisions.md#dec5), [DEC12](decisions.md#dec12) |
| [IVO014](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4032497/) (SAMEA4032497) | Atlantic | **QC failure** | QC fail: frequency-dependent other-allele reads at homozygotes and allele-balance distortion genome-wide | [DEC5](decisions.md#dec5), [DEC12](decisions.md#dec12) |
| [YFTg_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN36466074/) (SAMN36466074) | Atlantic | **QC failure** | duplicate of SAMN36466073 | [DEC7](decisions.md#dec7), [DEC8](decisions.md#dec8), [DEC14](decisions.md#dec14) |
| [154](https://www.ncbi.nlm.nih.gov/biosample/SAMEA8654761/) (SAMEA8654761) | Indo-Pacific | **DNA quality** | flag: DNA quality concern (excess heterozygous calls with reduced allele balance, cause unresolved). Check heterozygosity against the specimen's PacBio HiFi reads or a k-mer estimate | [DEC6](decisions.md#dec6), [DEC13](decisions.md#dec13) |

<details>
<summary>Samples in the default cohort (7)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [OMA004](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4032512/) (SAMEA4032512) | Arabian Sea | pass |
| [CAP248](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4032485/) (SAMEA4032485) | Atlantic | pass |
| [IVO016](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4032499/) (SAMEA4032499) | Atlantic | pass |
| [USA002](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4032524/) (SAMEA4032524) | Atlantic | pass |
| [USA004](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4032525/) (SAMEA4032525) | Atlantic | pass |
| [YFTg_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN36466073/) (SAMN36466073) | Atlantic | pass |
| [JAP004](https://www.ncbi.nlm.nih.gov/biosample/SAMEA4032503/) (SAMEA4032503) | Indo-Pacific | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 7 pass · 1 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **7 of 7** samples in the default cohort.

**154** (SAMEA8654761) · pass with concern · outside the cohort  
10x; genome sample; flag: PCA outlier; flag: DNA quality concern (excess heterozygous calls with reduced allele balance, cause unresolved). Check heterozygosity against the specimen's PacBio HiFi reads or a k-mer estimate

## Depth and missingness

![Depth against missingness: all samples pass the numerical criteria; the two crosses (CAP247, IVO014) fail on genotype-level DNA quality, not on depth or missingness.](figures/qc.png)

Depth against missingness: all samples pass the numerical criteria; the two crosses (CAP247, IVO014) fail on genotype-level DNA quality, not on depth or missingness.

11 of 11 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Heterozygosity deficit against depth: CAP247, IVO014 and the Coral Sea reference specimen show excess heterozygous calls that depth alone does not explain, which is why they are out of the default cohort.](figures/heterozygosity.png)

Heterozygosity deficit against depth: CAP247, IVO014 and the Coral Sea reference specimen show excess heterozygous calls that depth alone does not explain, which is why they are out of the default cohort.

11 of 11 samples have filtered estimates.

## Kinship

![Filtered KING against IBS0: one same-genome pair (the two USM genome records, one fish) and no relatives among the other samples; the raised points involve the two samples with foreign-allele distortion.](figures/relatedness.png)

Filtered KING against IBS0: one same-genome pair (the two USM genome records, one fish) and no relatives among the other samples; the raised points involve the two samples with foreign-allele distortion.

55 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species.

[55 of 55 possible pairs (TSV)](kinship.tsv) among 11 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Population structure

![PCA of the seven passing fish without concerns: with one or two fish per site the axes mostly separate individuals, so read structure from the paper rather than these positions.](figures/pca.png)

PCA of the seven passing fish without concerns: with one or two fish per site the axes mostly separate individuals, so read structure from the paper rather than these positions.

7 fitted, 0 projected, 4 not in the PCA. 53,080 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Populations

### Atlantic

8 samples. Barth et al. separate "the combined Atlantic sampling sites (USA, CAP, IVO)" from the Pacific sites on PC1 and by FST (Eastern Atlantic vs western Indo-Pacific FST above 0.01, within-ocean CAP vs IVO 0.0034) [P1:Genetic Differentiation]: a direct assignment for the six USA, CAP and IVO fish. The two Gulf of Mexico records (one fish) are added by extrapolation: Gulf of Mexico is Atlantic and the project targets "Atlantic yellowfin tuna" (D4), but Barth et al. did not sample it. Limitations: the paper notes mixed ancestry in USA fish under STRUCTURE and asymmetric gene flow from the Indo-Pacific; our 11 samples are too few to recover the structure.

### Indo-Pacific

2 samples. Barth et al. group the Pacific sites (JAP, IND, ELS), with no differentiation between the Indonesian and Pacific samples, against the Atlantic [P1:Genetic Differentiation]: direct for JAP004. The Coral Sea reference specimen is assigned by extrapolation, as a western Pacific fish within the span of that undifferentiated group; it was not part of the study.

### Arabian Sea

1 samples. Barth et al. find the Oman (Arabian Sea) fish "differentiated from all other sampling sites (FST between 0.0084 and 0.0128)" and separated on PC2, and describe "the possibility of a third diverged yellowfin tuna group in the Arabian Sea" [P1:Genetic Differentiation]: a direct but tentative assignment (STRUCTURE at K=2 groups OMA with the eastern Atlantic; one OMA fish clusters apart). Merging it into either ocean group would contradict the paper.

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
