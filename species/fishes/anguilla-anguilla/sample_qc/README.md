# *Anguilla anguilla* · Sample QC

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Provenance (JSON)](provenance.json)

**49 of 58** samples in the default cohort across 1 population. **53 of 58** pass QC.

The **default cohort** is a suggested starting set for population genetic analyses, drawn from wild or possibly wild samples that pass QC without a DNA quality concern and pruned for close relatives. Some relatives may remain.

[Sample metadata (TSV)](../sample_metadata.tsv) · [Decisions](decisions.md) · [Sources](papers.md)

## Choosing samples

| Stage | Samples | Change |
| --- | --- | --- |
| Sequenced | **58** |  |
| Individual WGS of this species | **57** | −1 pools, non-WGS or other species |
| Pass QC | **53** | −4 failed QC |
| Wild or possibly wild | **53** |  |
| Eligible for selection | **49** | −4 withheld (see below) |
| Default cohort | **49** |  |
| Strict subset (also `dna_quality = pass`) | **47** |  |

| Population | Assigned | Pass QC | Wild passing | Default cohort | Strict |
| --- | --- | --- | --- | --- | --- |
| European eel (panmictic) | 55 | 50 | 50 | 49 | 47 |
| *Unassigned* | 3 | 3 | 3 | 0 | 0 |

Select `default_cohort = yes` in the [sample metadata (TSV)](../sample_metadata.tsv). The `sample_id` column matches the VCF. A blank `population` means unassigned.

| Outside the cohort | Population | Category | Reason | Decisions |
| --- | --- | --- | --- | --- |
| [European eel sample for G10K-VGP reference genome](https://www.ncbi.nlm.nih.gov/biosample/SAMN12623627/) (SAMN12623627) | European eel (panmictic) | **Reference animal** | genome individual (mapped assembly animal) | [DEC2](decisions.md#dec2), [DEC6](decisions.md#dec6) |
| [Seb_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366602/) (SAMN26366602) | European eel (panmictic) | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion (cross-sample contamination reported by the source study) |  |
| [Seb_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366604/) (SAMN26366604) | European eel (panmictic) | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion (cross-sample contamination reported by the source study) |  |
| [Seb_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366605/) (SAMN26366605) | European eel (panmictic) | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion (cross-sample contamination reported by the source study) |  |
| [Seb_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366606/) (SAMN26366606) | European eel (panmictic) | **QC failure** | QC fail: excess heterozygosity with widespread allele-balance distortion (cross-sample contamination reported by the source study) |  |
| [YG-23Dec2018](https://www.ncbi.nlm.nih.gov/biosample/SAMN17394405/) (SAMN17394405) | European eel (panmictic) | **QC failure** | non-WGS: Hi-C/Chicago; QC fail: missingness above 0.50 (f_miss 0.99); depth below 5× (0.4×) | [DEC3](decisions.md#dec3) |
| [Bur_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366577/) (SAMN26366577) | — | **Ancestry** | flag: hybrid between Anguilla anguilla and Anguilla rostrata |  |
| [Sto_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366608/) (SAMN26366608) | — | **Ancestry** | flag: hybrid between Anguilla anguilla and Anguilla rostrata |  |
| [Sto_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366609/) (SAMN26366609) | — | **Ancestry** | flag: hybrid between Anguilla anguilla and Anguilla rostrata |  |

<details>
<summary>Samples in the default cohort (49)</summary>

| Sample | Population | DNA quality |
| --- | --- | --- |
| [AES13](https://www.ncbi.nlm.nih.gov/biosample/SAMN16492506/) (SAMN16492506) | European eel (panmictic) | pass |
| [AES26](https://www.ncbi.nlm.nih.gov/biosample/SAMN16492519/) (SAMN16492519) | European eel (panmictic) | pass |
| [ASRI26](https://www.ncbi.nlm.nih.gov/biosample/SAMN16492742/) (SAMN16492742) | European eel (panmictic) | pass |
| [AZBK](https://www.ncbi.nlm.nih.gov/biosample/SAMN02777865/) (SAMN02777865) | European eel (panmictic) | pass |
| [Bur_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366573/) (SAMN26366573) | European eel (panmictic) | pass |
| [Bur_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366574/) (SAMN26366574) | European eel (panmictic) | pass |
| [Bur_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366575/) (SAMN26366575) | European eel (panmictic) | pass with notes |
| [Bur_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366576/) (SAMN26366576) | European eel (panmictic) | pass |
| [Bur_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366578/) (SAMN26366578) | European eel (panmictic) | pass |
| [Bur_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366579/) (SAMN26366579) | European eel (panmictic) | pass |
| [Bur_08](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366580/) (SAMN26366580) | European eel (panmictic) | pass |
| [Bur_09](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366581/) (SAMN26366581) | European eel (panmictic) | pass |
| [Bur_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366582/) (SAMN26366582) | European eel (panmictic) | pass |
| [Bur_11](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366583/) (SAMN26366583) | European eel (panmictic) | pass |
| [Bur_12](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366584/) (SAMN26366584) | European eel (panmictic) | pass |
| [EU_1](https://www.ncbi.nlm.nih.gov/biosample/SAMN12257743/) (SAMN12257743) | European eel (panmictic) | pass |
| [EU_2](https://www.ncbi.nlm.nih.gov/biosample/SAMN12257744/) (SAMN12257744) | European eel (panmictic) | pass |
| [Ell_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366585/) (SAMN26366585) | European eel (panmictic) | pass |
| [Ell_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366586/) (SAMN26366586) | European eel (panmictic) | pass |
| [Ell_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366587/) (SAMN26366587) | European eel (panmictic) | pass |
| [Ell_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366588/) (SAMN26366588) | European eel (panmictic) | pass |
| [Ell_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366589/) (SAMN26366589) | European eel (panmictic) | pass |
| [Gir_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366590/) (SAMN26366590) | European eel (panmictic) | pass |
| [Gir_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366591/) (SAMN26366591) | European eel (panmictic) | pass |
| [Gir_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366592/) (SAMN26366592) | European eel (panmictic) | pass |
| [Gir_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366593/) (SAMN26366593) | European eel (panmictic) | pass |
| [Gir_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366594/) (SAMN26366594) | European eel (panmictic) | pass |
| [Rin_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366595/) (SAMN26366595) | European eel (panmictic) | pass |
| [Rin_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366596/) (SAMN26366596) | European eel (panmictic) | pass |
| [Rin_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366597/) (SAMN26366597) | European eel (panmictic) | pass |
| [Rin_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366598/) (SAMN26366598) | European eel (panmictic) | pass |
| [Rin_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366599/) (SAMN26366599) | European eel (panmictic) | pass |
| [Seb_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366600/) (SAMN26366600) | European eel (panmictic) | pass |
| [Seb_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366601/) (SAMN26366601) | European eel (panmictic) | pass |
| [Seb_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366603/) (SAMN26366603) | European eel (panmictic) | pass |
| [Sto_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366607/) (SAMN26366607) | European eel (panmictic) | pass |
| [Sto_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366610/) (SAMN26366610) | European eel (panmictic) | pass |
| [Sto_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366611/) (SAMN26366611) | European eel (panmictic) | pass |
| [Sto_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366612/) (SAMN26366612) | European eel (panmictic) | pass |
| [Val_01](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366613/) (SAMN26366613) | European eel (panmictic) | pass with notes |
| [Val_02](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366614/) (SAMN26366614) | European eel (panmictic) | pass |
| [Val_03](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366615/) (SAMN26366615) | European eel (panmictic) | pass |
| [Val_04](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366616/) (SAMN26366616) | European eel (panmictic) | pass |
| [Val_05](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366617/) (SAMN26366617) | European eel (panmictic) | pass |
| [Val_06](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366618/) (SAMN26366618) | European eel (panmictic) | pass |
| [Val_07](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366619/) (SAMN26366619) | European eel (panmictic) | pass |
| [Val_08](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366620/) (SAMN26366620) | European eel (panmictic) | pass |
| [Val_09](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366621/) (SAMN26366621) | European eel (panmictic) | pass |
| [Val_10](https://www.ncbi.nlm.nih.gov/biosample/SAMN26366622/) (SAMN26366622) | European eel (panmictic) | pass |

</details>

## DNA quality

> [!CAUTION]
> **DNA quality filtering is experimental.** The contamination screen draws on theory and simulated mixtures of sequencing reads. It has yet to be validated against known DNA mixtures prepared in the lab. A flag alone cannot establish contamination: low coverage and mapping errors can produce similar signals.

Among samples that pass QC: 50 pass · 3 pass with notes.

For a stricter subset, also require `dna_quality = pass` in [sample metadata (TSV)](../sample_metadata.tsv). That keeps **47 of 49** samples in the default cohort.

**Bur_03** (SAMN26366575) · pass with notes · in the default cohort  
DNA quality note: more reads of the other allele at homozygous calls than its peers and slightly more heterozygotes, far milder than the four contaminated Oved Sebou fish and not reported by the source study

**European eel sample for G10K-VGP reference genome** (SAMN12623627) · pass with notes · outside the cohort  
10x; genome sample; DNA quality note: about 13% more heterozygous calls than its peers and three to five times their private sites, largely sites where it alone carries the reference allele because the reference was assembled from this animal, with no sign of a second genome

**Val_01** (SAMN26366613) · pass with notes · in the default cohort  
DNA quality note: more reads of the other allele at homozygous calls than the other 15-25x samples, with ordinary heterozygosity, not reported by the source study

## Sampling locations

![Glass eels and silver eels from Iceland to Morocco, plus single eels from the Netherlands, the Czech Elbe, France, Sweden and (corrected point) the Sargasso spawning area; all wild-born, since the species cannot be bred in captivity.](figures/map.png)

Glass eels and silver eels from Iceland to Morocco, plus single eels from the Netherlands, the Czech Elbe, France, Sweden and (corrected point) the Sargasso spawning area; all wild-born, since the species cannot be bred in captivity.

2 of 58 samples have no coordinates and are not shown (Grand-Lieu lake Hi-C eel 1, Lake Veere eel (AZBK draft genome) 1). Marker size shows the number of samples at a site.

## Population structure

![No geographic structure in this panmictic species: each axis explains about 2% of variance and is driven by single low-depth fish, not by site. The three projected American-eel hybrids sit at the centre of these axes; in the pipeline PCA, which includes them, they alone separate on PC1.](figures/pca.png)

No geographic structure in this panmictic species: each axis explains about 2% of variance and is driven by single low-depth fish, not by site. The three projected American-eel hybrids sit at the centre of these axes; in the pipeline PCA, which includes them, they alone separate on PC1.

50 fitted, 3 projected, 5 not in the PCA. 29,939 SNPs on the nuclear panel. Percentages show variance in the fit.

[Sample roles (TSV)](pca/pca_cohort.tsv) · [Scores (TSV)](pca/pca.tsv) · [Axes (TSV)](pca/pca_axes.tsv)

## Heterozygosity

![The three hybrids (Sto_02, Sto_03, Bur_05) and the four contaminated Oved Sebou fish fall below their depth peers in filtered F (excess heterozygous calls); the genome individual does too, from sites where it alone carries the reference allele.](figures/heterozygosity.png)

The three hybrids (Sto_02, Sto_03, Bur_05) and the four contaminated Oved Sebou fish fall below their depth peers in filtered F (excess heterozygous calls); the genome individual does too, from sites where it alone carries the reference allele.

57 of 58 samples have filtered estimates. Pipeline F is available for 57 of them.

## Depth and missingness

![All WGS samples sit at 8-54x and under 20% missing; the Hi-C library fails the fixed criteria and the four Oved Sebou fish fail by judgement for contamination.](figures/qc.png)

All WGS samples sit at 8-54x and under 20% missing; the Hi-C library fails the fixed criteria and the four Oved Sebou fish fail by judgement for contamination.

58 of 58 samples have pipeline values. Dashed lines mark the depth (5×) and missingness (0.50) criteria.

## Kinship

![No relatives: the highest KING values (0.04-0.07) are among the contaminated Oved Sebou fish and among the three hybrids, from shared artefactual or foreign-ancestry heterozygosity; ordinary pairs stay between -0.06 and 0.02.](figures/relatedness.png)

No relatives: the highest KING values (0.04-0.07) are among the contaminated Oved Sebou fish and among the three hybrids, from shared artefactual or foreign-ancestry heterozygosity; ordinary pairs stay between -0.06 and 0.02.

1596 pairs plotted. Each panel has its own scales. Dotted lines in the within-population panel mark first- to fourth-degree KING values calibrated in humans; interpret them within each species. 3 measured samples are assigned to no population; their pairs are shown separately.

[1596 of 1596 possible pairs (TSV)](kinship.tsv) among 57 samples were measured. [Reviewed pairs (TSV)](pairs.tsv) records the decisions.

## Populations

### European eel (panmictic)

55 samples. One panmictic species: P2 finds "virtually no divergence between the majority of individuals, consistent with the assumption of panmixia" across seven sites from Iceland to Morocco [P2:Results, Genetic variation], and P3 shows "that European eels belong to one panmictic population" across ten sites [P3:Abstract]. The report PCA agrees: no axis explains more than 2.3% of variance and each is driven by single low-depth fish, not by site. Direct study assignment covers the PRJNA812038 and PRJNA668259 fish; the Lake Veere, Elbe, Grand-Lieu, Ringhals (EU_1) and Sargasso (EU_2) eels are included by extrapolation from these species-wide findings. The three American-eel hybrids ([DEC4](decisions.md#dec4)) are left unassigned. Includes failing samples (membership is independent of QC).

## Evidence and history

[Current decisions](decisions.md) · [Decision log (TSV)](decisions.tsv) · [Source papers](papers.md) · [Working record](calls.md)

The working record preserves earlier assessments, disagreements and superseded decisions. Use the current tables and decisions. Some file references in it point to the evidence repository.

The review agents are listed by ID in [provenance (JSON)](provenance.json); which AI models they ran was not recorded. “Unreviewed” means that no person has yet signed off on the species as a whole.
