# *Neovison vison* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**9 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC4](#dec4) | Data type | Are the GEO Group A and Group B samples pooled, and are they whole-genome sequencing? | settled |
| [DEC3](#dec3) | Sample type | Are the seven Maine mink of the Fur Trade Project wild, possibly wild or of unknown origin? | settled |
| [DEC8](#dec8) | Sample type | Which wild samples form the default cohort? | settled |
| [DEC1](#dec1) | Relatedness | How should kinship estimates be read in this cohort, and which pairs are related? | settled |
| [DEC2](#dec2) | Other | Can the current genotypes of SAMN43901137 (Maine, 6.8x) be used for ordinary population genomics? | settled |
| [DEC5](#dec5) | Other | Is the sheet run of M4711 whole-genome sequencing? | settled |
| [DEC6](#dec6) | Other | What is the origin of the ADV-infected mink in GEO Groups A and B? | settled |
| [DEC7](#dec7) | Other | Which populations can be proposed? | settled |
| [DEC9](#dec9) | Other | Does the X-chromosome dosage of SAMEA4493343, recorded male, require a change? | settled |

## DEC4

**Are the GEO Group A and Group B samples pooled, and are they whole-genome sequencing?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN17132130; SAMN17132131

pool_seq yes (each sample combines about 100 animals in one run); data_type non-WGS: other: multiplexed reduced representation (judgement; method not stated)

**Rationale**  
GEO: one run per phenotype group of 97 animals, genotype counts for 102 and 107 animals per site; 0.45-0.53x from about 33 Gb with 94-95% duplicates and 12-14% of the genome covered; 43,609 typed sites; independent reviewer concurred

**Evidence**  
D2; D1; qc_report.tsv; calls.md  
Policy 11, 24, 31

## DEC3

**Are the seven Maine mink of the Fur Trade Project wild, possibly wild or of unknown origin?**

Sample type · Settled by an agent · 2026-12-22 · Affects PRJNA1164432

wild (type_basis record)

**Rationale**  
Project and grant describe a field study of Maine furbearer populations; each animal has its own Maine locality and date (seven places, 2006-2022); nothing indicates a farm, escape or release; independent reviewer concurred

**Evidence**  
[BP(PRJNA1164432)]; D6; biosamples.tsv; calls.md  
Policy 6, 19

## DEC8

**Which wild samples form the default cohort?**

Sample type · Settled by an agent · 2026-12-22 · Affects PRJNA1164432

The six passing Maine mink, all selected; no close relatives or duplicates among them, no filtered F &gt;= 0.90, no reviewed changes

**Rationale**  
Only PRJNA1164432 holds wild samples; SAMN43901137 fails ([DEC2](#dec2)); all other sheet samples are farm or non-WGS

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC1](#dec1); [DEC2](#dec2)  
Policy 14, 41

## DEC1

**How should kinship estimates be read in this cohort, and which pairs are related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN38466837-SAMN38466840; PRJNA1164432

Calibrate within collections, not with fixed KING cutoffs: filtered KING-robust is pulled down by structure (Maine vs farm) and inbreeding, so unrelated-looking farm pairs sit at KING -0.180 to -0.094 (k0n 0.70-0.86) and passing Maine pairs at -0.495 to -0.048 (k0n 0.61-0.95). SAMN38466837 is related to each of the three other Novosibirsk Royal pastel mink at about full-sibling level (k0n 0.20-0.21; uncertain, leans first-degree, separate); those three are second-degree-like to each other (more distant relative, record). No Maine pair rises above the Maine background; no same-genome pairs

**Rationale**  
Filtered KING, IBS0 and k0n compared within farm and Maine groups, stable at dp6/dp10 and Tv settings; whole panel agrees

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; kinship/samples_stats.tsv; pairs.tsv  
Policy 25, 34, 41

## DEC2

**Can the current genotypes of SAMN43901137 (Maine, 6.8x) be used for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN43901137

No: fail by judgement for widespread allele-balance distortion. Cause not established; mixed DNA not claimed

**Rationale**  
Allele-imbalanced heterozygotes about 2-3x the Maine peers on every autosome, surviving depth matching, with excess private sites, negative filtered F and the cohort's only low mapping and proper-pair rates; independent reviewer concurred

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; investigations/allele_balance_depth_matched.py; qc_report.tsv; reviews.json; calls.md  
Policy 23, 47, 50

## DEC5

**Is the sheet run of M4711 whole-genome sequencing?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN19764019

No: non-WGS: Hi-C/Chicago (paper)

**Rationale**  
Library mink-Hi-C, ENA design Proximo Hi-C kit, P7 Hi-C read count equals the pipeline read count; proper pairs 39.7%

**Evidence**  
P7; D1; qc_report.tsv  
Policy 11, 24

## DEC6

**What is the origin of the ADV-infected mink in GEO Groups A and B?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN17132130; SAMN17132131

bred line (possible)

**Rationale**  
Breeding-oriented disease-resistance study of about 200 tested infected mink; no record states a farm or place

**Evidence**  
[BP(PRJNA687044)]; D2  
Policy 6, 19

## DEC7

**Which populations can be proposed?**

Other · Settled by an agent · 2026-12-22 · Affects PRJNA1164432

Two: Maine (seven field mink) and Farm mink (nine Danish and Russian farm WGS samples); the pooled groups and M4711 are unassigned

**Rationale**  
PC1 of the report PCA separates Maine from farm mink; farm PC2 is the related Royal pastel family, not a population

**Evidence**  
pca/pca.tsv; pca/pca_axes.tsv; archive plink.eigenvec; pairs.tsv  
Policy 42

## DEC9

**Does the X-chromosome dosage of SAMEA4493343, recorded male, require a change?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA4493343

No change: keep the recorded sex and type; note the discrepancy in attention

**Rationale**  
X depth ratio 1.00 and X heterozygosity 0.172 resemble the female samples; a sex-associated pattern alone cannot change a sex label or declare a swap; the animal is a farm genome sample with no cohort role either way

**Evidence**  
kinship/chromosome_stats.tsv; biosamples.tsv; P1  
Policy 44
