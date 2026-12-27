# *Catharus ustulatus* · Sample QC

Prepared by AI review agents on 2026-12-27 · **Reviewed by Tim on 2026-12-27** · [Provenance (JSON)](provenance.json)

**33 of 50** samples in the default cohort across 3 populations. **36 of 50** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **50** |  |
| Individual WGS of this species | **44** | −6 pools, non-WGS or other species |
| Pass QC | **36** | −8 failed QC |
| Wild or possibly wild | **36** |  |
| Eligible for selection | **33** | −3 withheld (see below) |
| Default cohort | **33** |  |
| Strict subset (also `dna_quality = pass`) | **31** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| coastal subspecies group | 9 | 5 | 5 | 5 | 4 |
| inland subspecies group | 9 | 7 | 7 | 4 | 4 |
| Coast Mountains hybrid zone (admixed) | 30 | 24 | 24 | 24 | 23 |
| *Unassigned* | 2 | 0 | 0 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [CH31H07_S81_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616303/) (SAMN35616303) | Coast Mountains hybrid zone (admixed) | **QC failure** | QC fail: depth below 5× (3.8×) |  |
| [CI04H03_S91_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616311/) (SAMN35616311) | Coast Mountains hybrid zone (admixed) | **QC failure** | QC fail: depth below 5× (4.7×) |  |
| [DH27H05](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694810/) (SAMN37694810) | Coast Mountains hybrid zone (admixed) | **QC failure** | QC fail: depth below 5× (4.7×) |  |
| [DH28H09](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694826/) (SAMN37694826) | Coast Mountains hybrid zone (admixed) | **QC failure** | QC fail: depth below 5× (4.0×) |  |
| [JF05K04](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694631/) (SAMN37694631) | Coast Mountains hybrid zone (admixed) | **QC failure** | QC fail: depth below 5× (4.2×) |  |
| [KF22K02](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694689/) (SAMN37694689) | Coast Mountains hybrid zone (admixed) | **QC failure** | QC fail: depth below 5× (2.7×) |  |
| [KF01K01](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616344/) (SAMN35616344) | coastal subspecies group | **QC failure** | duplicate of SAMN03353681 | [DEC19](decisions.md#dec19) |
| [KF08K03](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616346/) (SAMN35616346) | coastal subspecies group | **QC failure** | QC fail: widespread allele-balance distortion with excess heterozygotes | [DEC7](decisions.md#dec7) |
| [coastal_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN03353677/) (SAMN03353677) | coastal subspecies group | **QC failure** | pool-seq | [DEC1](decisions.md#dec1) |
| [coastal_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN03353678/) (SAMN03353678) | coastal subspecies group | **QC failure** | pool-seq | [DEC1](decisions.md#dec1) |
| [KF14K01](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616348/) (SAMN35616348) | inland subspecies group | **DNA quality** | flag: DNA quality concern (allele-balance distortion and other-allele reads at homozygotes rising with population frequency, with a raised kinship row). Check a read-based contamination estimate on the BAM | [DEC8](decisions.md#dec8) |
| [KF16K01](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616351/) (SAMN35616351) | inland subspecies group | **DNA quality** | flag: DNA quality concern (allele-balance distortion and other-allele reads at homozygotes rising with population frequency, with excess heterozygotes). Check a read-based contamination estimate on the BAM | [DEC8](decisions.md#dec8) |
| [Swainson's thrush sample for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12618602/) (SAMN12618602) | inland subspecies group | **Reference animal** | genome individual (mapped assembly animal) | [DEC4](decisions.md#dec4) |
| [inland_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN03353679/) (SAMN03353679) | inland subspecies group | **QC failure** | pool-seq | [DEC1](decisions.md#dec1) |
| [inland_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN03353680/) (SAMN03353680) | inland subspecies group | **QC failure** | pool-seq | [DEC1](decisions.md#dec1) |
| [GBS Lane 1](https://www.ncbi.nlm.nih.gov/biosample/SAMN04998769/) (SAMN04998769) | — | **QC failure** | pool-seq; non-WGS: RAD/GBS; QC fail: missingness above 0.50 (f_miss 0.96); depth below 5× (1.2×) | [DEC2](decisions.md#dec2) |
| [GBS Lane 2](https://www.ncbi.nlm.nih.gov/biosample/SAMN04998770/) (SAMN04998770) | — | **QC failure** | pool-seq; non-WGS: RAD/GBS; QC fail: missingness above 0.50 (f_miss 0.97); depth below 5× (1.1×) | [DEC2](decisions.md#dec2) |

<details>
<summary>Samples in the default cohort (33)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [AG01H04](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694626/) (SAMN37694626) | Coast Mountains hybrid zone (admixed) | pass |
| [AH25H01](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616070/) (SAMN35616070) | Coast Mountains hybrid zone (admixed) | pass |
| [BF24H01](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694578/) (SAMN37694578) | Coast Mountains hybrid zone (admixed) | pass |
| [BF24H02](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616143/) (SAMN35616143) | Coast Mountains hybrid zone (admixed) | pass |
| [BF24H03](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694577/) (SAMN37694577) | Coast Mountains hybrid zone (admixed) | pass |
| [BI05H03_S185_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616229/) (SAMN35616229) | Coast Mountains hybrid zone (admixed) | pass |
| [CF27H01_S27_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694567/) (SAMN37694567) | Coast Mountains hybrid zone (admixed) | pass |
| [CG02H03_S33_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694572/) (SAMN37694572) | Coast Mountains hybrid zone (admixed) | pass |
| [CH28H02_S41_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694793/) (SAMN37694793) | Coast Mountains hybrid zone (admixed) | pass |
| [CH28H03_S42_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616267/) (SAMN35616267) | Coast Mountains hybrid zone (admixed) | pass |
| [CH28H04_S43_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616268/) (SAMN35616268) | Coast Mountains hybrid zone (admixed) | pass |
| [CH28H06_S44_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616269/) (SAMN35616269) | Coast Mountains hybrid zone (admixed) | pass |
| [CI03H02_S84_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616306/) (SAMN35616306) | Coast Mountains hybrid zone (admixed) | pass |
| [CI04H05_S93_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616313/) (SAMN35616313) | Coast Mountains hybrid zone (admixed) | pass |
| [CI04H08_S96_L001](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616316/) (SAMN35616316) | Coast Mountains hybrid zone (admixed) | pass |
| [DF27H01](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694729/) (SAMN37694729) | Coast Mountains hybrid zone (admixed) | pass |
| [DF27H02](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694730/) (SAMN37694730) | Coast Mountains hybrid zone (admixed) | pass |
| [DG03H05](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694766/) (SAMN37694766) | Coast Mountains hybrid zone (admixed) | pass |
| [DH28H05](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694822/) (SAMN37694822) | Coast Mountains hybrid zone (admixed) | pass |
| [KF22K07](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694684/) (SAMN37694684) | Coast Mountains hybrid zone (admixed) | pass |
| [LF09K01](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616355/) (SAMN35616355) | Coast Mountains hybrid zone (admixed) | pass with notes |
| [LF11K02](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616357/) (SAMN35616357) | Coast Mountains hybrid zone (admixed) | pass |
| [bird_Y](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694642/) (SAMN37694642) | Coast Mountains hybrid zone (admixed) | pass |
| [bird_Z_plus](https://www.ncbi.nlm.nih.gov/biosample/SAMN37694654/) (SAMN37694654) | Coast Mountains hybrid zone (admixed) | pass |
| [Catharus32](https://www.ncbi.nlm.nih.gov/biosample/SAMN21302709/) (SAMN21302709) | coastal subspecies group | pass |
| [KE29K01](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616343/) (SAMN35616343) | coastal subspecies group | pass |
| [KF04K01](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616345/) (SAMN35616345) | coastal subspecies group | pass |
| [KF09K01](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616347/) (SAMN35616347) | coastal subspecies group | pass with notes |
| [genome_reads](https://www.ncbi.nlm.nih.gov/biosample/SAMN03353681/) (SAMN03353681) | coastal subspecies group | pass |
| [C72718](https://www.ncbi.nlm.nih.gov/biosample/SAMN42203754/) (SAMN42203754) | inland subspecies group | pass |
| [Catharus33](https://www.ncbi.nlm.nih.gov/biosample/SAMN21302710/) (SAMN21302710) | inland subspecies group | pass |
| [KF14K02](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616349/) (SAMN35616349) | inland subspecies group | pass |
| [KF15K02](https://www.ncbi.nlm.nih.gov/biosample/SAMN35616350/) (SAMN35616350) | inland subspecies group | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 32 pass · 2 pass with notes · 2 pass with concern.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **31 of 33** samples in the default cohort.

**KF09K01** (SAMN35616347) · pass with notes · in the default cohort  
coastal subspecies group (allopatric parental sample); DNA quality note: other-allele reads at homozygotes rise with population allele frequency and a small excess of low allele-balance heterozygotes, while filtered heterozygosity matches coastal peers

**KF14K01** (SAMN35616348) · pass with concern · outside the cohort  
inland subspecies group (allopatric parental sample); flag: DNA quality concern (allele-balance distortion and other-allele reads at homozygotes rising with population frequency, with a raised kinship row). Check a read-based contamination estimate on the BAM

**KF16K01** (SAMN35616351) · pass with concern · outside the cohort  
inland subspecies group (allopatric parental sample); flag: DNA quality concern (allele-balance distortion and other-allele reads at homozygotes rising with population frequency, with excess heterozygotes). Check a read-based contamination estimate on the BAM

**LF09K01** (SAMN35616355) · pass with notes · in the default cohort  
hybrid zone (coastal x inland subspecies groups); DNA quality note: other-allele reads at homozygotes rise with population allele frequency, while heterozygote allele balance is ordinary

## Sampling locations

![Breeding-season sites in British Columbia, Alaska, Washington, Minnesota and Maine, plus one wintering bird from Costa Rica; parental coastal and inland birds lie either side of the Coast Mountains hybrid zone.](figures/map.png)

Breeding-season sites in British Columbia, Alaska, Washington, Minnesota and Maine, plus one wintering bird from Costa Rica; parental coastal and inland birds lie either side of the Coast Mountains hybrid zone.

6 of 50 samples have no coordinates and are not shown (Coastal and inland pools (migratory divide study) 4, Hybrid-zone GBS lanes 2). Marker size shows the number of samples at a site.

## Population structure

![PC1 separates coastal from inland ancestry, with hybrid-zone birds spread between the parental samples.](figures/pca.png)

PC1 separates coastal from inland ancestry, with hybrid-zone birds spread between the parental samples.

34 fitted, 0 projected, 16 not in the PCA. 15,201 SNPs on the autosomal panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Depth and missingness

![Missingness varies widely among the 11 high-depth PRJNA979932 libraries. Six individual birds fall below 5×.](figures/qc.png)

Missingness varies widely among the 11 high-depth PRJNA979932 libraries. Six individual birds fall below 5×.

50 of 50 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Heterozygosity

![Coastal parental birds are more homozygous than inland ones; KF08K03 and KF16K01 have lower F (more heterozygotes) than their groups, from the allele-balance artefact.](figures/heterozygosity.png)

Coastal parental birds are more homozygous than inland ones; KF08K03 and KF16K01 have lower F (more heterozygotes) than their groups, from the allele-balance artefact.

44 of 50 samples have filtered estimates. Pipeline F is available for 44 of them.

## Coverage

![Coverage](figures/coverage.png)

## Populations

![Populations](figures/populations.png)

## Populations

### coastal subspecies group

9 samples. Allopatric coastal parental birds named by P1 (Vancouver and Sunshine Coast pools, the Vancouver genome bird) and P3 (Porpoise Bay and Pacific Spirit Park parental adults); the fitted coastal birds form the positive end of PC1 in the report PCA (PC1 9% of variance), where the Costa Rica wintering bird SAMN21302709 falls with them (its breeding population is not recorded, so its membership rests on genetics alone). SAMN03353681 and SAMN35616344 are the same bird. P1 found the coastal and inland groups differentiated, with the hybrid zone between them.

### inland subspecies group

9 samples. Allopatric inland birds named by P1 (Kelowna and Kamloops pools) and P3 (Kamloops parental adults), the Kamloops VGP reference bird, and the boreal museum birds from Minnesota and Maine; the fitted inland birds lie at the negative end of PC1. Membership of the Minnesota and Maine birds rests on their PCA position and breeding-season boreal origin; the group spans a wide area from British Columbia to Maine, and finer structure is not resolved here.

### Coast Mountains hybrid zone (admixed)

30 samples. Birds sampled in the coastal x inland hybrid zone at Pemberton, Hope, Tatlayoko or Bella Coola (British Columbia), Hyder (Alaska) and Cle Elum (Washington), which P3, P4 and P6 treat as hybrid populations. They spread along PC1 between the parental groups, and P7 and P6 give per-bird ancestry from nearly inland to nearly coastal; this is a sampling-defined admixed population, not a genetic cluster, so analyses should use per-bird ancestry.

[Sample notes for *Catharus ustulatus*](notes.md)

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded.
