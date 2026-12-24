# *Astatotilapia calliptera* · Review decisions

Prepared by AI review agents on 2026-12-24 · **Reviewed by Tim on 2026-12-24** · [Summary](README.md)

**13 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC1](#dec1) | Sample type | How should kinship be read in this cohort, and does any pair of wild fish reach the first-degree or same-genome range? | settled |
| [DEC5](#dec5) | Sample type | Are the Upper and Lower Itupi fish wild-born? | settled |
| [DEC7](#dec7) | Sample type | What is the sample type of the 23 PRJEB48145 laboratory fish? | settled |
| [DEC8](#dec8) | Sample type | What is the sample type and provenance of the Salima "female offspring"? | settled |
| [DEC11](#dec11) | QC or identity | Do the accepted reviewer flags for negative pipeline F (qc:het_f&lt;-0.1) indicate a DNA quality problem? | settled |
| [DEC14](#dec14) | QC or identity | Do the allele-balance anomalies of SAMEA4828436 and SAMEA12814442 warrant a DNA quality concern? | settled |
| [DEC2](#dec2) | Other | Are the genotypes of SAMEA4828455 and SAMEA4828576 suitable for ordinary population-genomic use? | settled |
| [DEC4](#dec4) | Other | Is SAMEA12814437 Astatotilapia calliptera, given that P4 Table S1 lists its accession as Copadichromis mloto? | settled |
| [DEC10](#dec10) | Relatedness | Which chromosomes form the primary kinship panel? | settled |
| [DEC13](#dec13) | Other | Which biological populations can be assigned? | settled |
| [DEC15](#dec15) | Other | Does the default cohort need any reviewed inclusion or exclusion beyond the derived rules? | settled |
| [DEC6](#dec6) | Metadata | What provenance can be given for the three PRJEB48921 fish, which no paper describes? | settled |
| [DEC9](#dec9) | Metadata | Can the Lake Masoko and Lake Kingiri fish take coordinates? | settled |

## DEC1

**How should kinship be read in this cohort, and does any pair of wild fish reach the first-degree or same-genome range?**

Sample type · Settled by an agent · 2026-12-21 · Affects species

Filtered KING-robust is read within each population: Lake Masoko background median -0.020, 99th percentile 0.052, maximum 0.077 (IBS0 at least 0.0103); other wild groups 0.00-0.05; pairs between populations strongly negative. First-degree pairs in this cohort, all laboratory fish, have KING 0.18-0.41 with IBS0 0.0001-0.0116. No wild pair is a likely first-degree relative and no pair is the same genome. Laboratory pairs are classed close relative (KING at least 0.177 with IBS0 at most 0.012), uncertain (KING at least 0.177 with IBS0 above 0.012), more distant relative (0.09-0.177) or unrelated

**Rationale**  
Wild and laboratory pairs separate cleanly; population structure explains negative between-population KING

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/comparison_groups.tsv; calls.md (kinship calibration)  
Policy 25, 34, 41

## DEC5

**Are the Upper and Lower Itupi fish wild-born?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA3388877; SAMEA3388878

wild (possible): records name river sections, as for field samples, but no paper or collection record exists and the same group keeps a laboratory Itupi strain

**Rationale**  
Field-like locality labels favour wild; a documented laboratory Itupi strain is a credible alternative

**Evidence**  
R(SAMEA3388877); R(SAMEA3388878); P1:Table S5; P4:Supplementary Material; P5:Cross design; calls.md (sample type)  
Policy 6, 19

## DEC7

**What is the sample type of the 23 PRJEB48145 laboratory fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJEB48145

captive with the note lab stock: the records place them in Cambridge and Bangor university aquaria and the BioProject says they derive from laboratory stocks established in the UK before 2014. No individual cross is flagged because no record says which fish are cross progeny; provenance empty

**Rationale**  
Records and BioProject text; no wild capture recorded

**Evidence**  
BP(PRJEB48145); D1; D3; R(SAMEA11293697); R(SAMEA11293783); calls.md (sample type)  
Policy 19, 20, 9

## DEC8

**What is the sample type and provenance of the Salima "female offspring"?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMEA2661295

captive with the note lab stock; provenance empty, with the Salima stock name in location_notes

**Rationale**  
Record names a reared offspring; P2 lists Salima fish as lab stock; parents' origin unrecorded

**Evidence**  
R(SAMEA2661295); P2:Table S6; P3:Supplementary Table 4; calls.md (sample type)  
Policy 19, 9

## DEC11

**Do the accepted reviewer flags for negative pipeline F (qc:het_f&lt;-0.1) indicate a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMEA115844141; SAMEA115844152; SAMEA115844153; SAMEA117806043; SAMEA117806044; SAMEA117806046; SAMEA117806047; SAMEA2661295; SAMEA2661383; SAMEA2661389

No: each sample has two counted flags but no fail, so criterion 3 is not met, and the negative F reflects population structure (cohort allele frequencies dominated by Lake Masoko) or, for the three laboratory siblings, a cross between divergent stocks; allele-balance diagnostics are ordinary

**Rationale**  
Non-Masoko wild fish all show negative or near-zero F; allele balance ordinary

**Evidence**  
reviews.json; kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; calls.md (DNA quality)  
Policy 23, 32

## DEC14

**Do the allele-balance anomalies of SAMEA4828436 and SAMEA12814442 warrant a DNA quality concern?**

QC or identity · Settled by Tim (human) · 2026-12-24 · Affects SAMEA4828436; SAMEA12814442

SAMEA4828436 passes with concern and leaves the default cohort. Check for contamination in the BAM and test rare-allele sharing after filtering. SAMEA12814442 remains pass with notes and eligible.

**Rationale**  
SAMEA4828436 has an excess of reads matching SAMEA4828435 in two disjoint SNP sets and strongly imbalanced calls. The excess disappears among filtered rare heterozygotes. This warrants follow-up without failing QC. The separate findings for SAMEA12814442 are unchanged.

**Evidence**  
kinship/samples_stats.tsv, kinship/hom_bins.tsv, calls.md (DNA quality), investigations/masoko_matches.py, D1, ERR3584750 and ERR3584751  
Policy 23, 39, 47

<details>
<summary>Earlier decisions · DEC3</summary>

**DEC3** · 2026-12-21 · agent  
No: pass with a DNA quality note for each. SAMEA4828436 has the same kind of signal as DEC2 but smaller and continuous with other fish, with ordinary heterozygosity; SAMEA12814442 has excess ALT-skewed heterozygotes and homozygote other-allele reads but fewer filtered heterozygotes than its project-mates. Both stay eligible

</details>

## DEC2

**Are the genotypes of SAMEA4828455 and SAMEA4828576 suitable for ordinary population-genomic use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA4828455; SAMEA4828576

Pass with concern for both: genome-wide excess of other-allele reads at homozygotes that rises with cohort allele frequency, with allele-balance tails, consistent with low-level DNA from another Lake Masoko fish; filtered genotypes are not shown to be distorted enough to fail. Left out of the default cohort; next check a read-level contamination estimate against clean low-F controls

**Rationale**  
Largest departures of 106 Masoko fish on c_hom, ab_high_tail and shared_ab_out, smooth across frequency bins and not from chromosome 3; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; region check without OZ206494.1; calls.md (DNA quality)  
Policy 23, 37, 47

## DEC4

**Is SAMEA12814437 Astatotilapia calliptera, given that P4 Table S1 lists its accession as Copadichromis mloto?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA12814437

Yes: other_problem none. The P4 row (CICHM16429601, 34.09x, Makanjila) does not match this run (16.7 Gb, about 15.8x) and contradicts the BioSample, the ENA records and the project description; treated as an accession error in P4

**Rationale**  
Records and run size identify the sample; genetics place it within A. calliptera population structure with its project-mates; independent reviewer agreed

**Evidence**  
P4:Table S1; D1; D2; R(SAMEA12814437); kinship/pairs_stats.tsv; calls.md (species identity)  
Policy 27

## DEC10

**Which chromosomes form the primary kinship panel?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Nuclear panel of all 22 chromosomes of fAstCal68.1 (OZ206492.1-OZ206513.1); no chromosome sex-linked; mitochondrion organellar. Chromosome 3 (OZ206494.1) is kept despite many repeat-associated SNPs because site filters remove most and it did not drive the DNA quality signals

**Rationale**  
Sex is determined by small XY loci on recombining chromosomes 7 and 19 (P1); no sex difference in depth or heterozygosity on them in the cohort

**Evidence**  
D4; P1:Abstract; kinship/panel.json; kinship/chromosome_stats.tsv; kinship/filters.md; calls.md (panel)  
Policy 25, 44

## DEC13

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-21 · Affects PRJEB27804; PRJEB21343; PRJEB1254; PRJEB48921

Four: Lake Masoko (106), Lake Kingiri (5), PRJEB48921 Tanzanian group (3) and a broad Lake Malawi catchment group of river, dam and lake-shore fish (12, including the Salima laboratory offspring). The 23 PRJEB48145 laboratory fish are left unassigned

**Rationale**  
Distinct PCA clusters and within-group KING for the crater lakes; a continuous north-south gradient for the catchment fish (P3 groups them by geography); laboratory stocks have unrecorded and partly crossed ancestry

**Evidence**  
populations.tsv; pca/pca.tsv; P1:Results; P2:Table S2; P3:Results; BP(PRJEB48921)  
Policy 42

## DEC15

**Does the default cohort need any reviewed inclusion or exclusion beyond the derived rules?**

Other · Settled by Tim (human) · 2026-12-24 · Affects species

No manual cohort override. Select all 122 eligible fish, including 103 from Lake Masoko. Exclude the 24 captive fish and three DNA quality concerns.

**Rationale**  
The revised concern for SAMEA4828436 removes one Masoko fish. The original kinship conclusions stand.

**Evidence**  
unrelated.tsv, pairs.tsv, [DEC1](#dec1), [DEC2](#dec2), [DEC14](#dec14)  
Policy 14, 41, 43

<details>
<summary>Earlier decisions · DEC12</summary>

**DEC12** · 2026-12-21 · agent  
No: the 123 eligible wild or possibly wild fish are all selected. No wild pair is a likely first-degree relative, no fish has filtered F at or above 0.90 or insufficient kinship information, and no extended family is over-sampled (largest wild KING 0.077); the two DNA quality concerns and the 24 captive fish are left out by rule

</details>

## DEC6

**What provenance can be given for the three PRJEB48921 fish, which no paper describes?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB48921

Location Tanzania (judgement), no site or coordinates: the BioProject title names Tanzania and its two sampling frames (crater lakes, Lake Rukwa), and every record carries a TZ subject ID

**Rationale**  
Title plus record code agree; site unknown

**Evidence**  
BP(PRJEB48921); R(SAMEA12814437); R(SAMEA12814442); R(SAMEA12814443); calls.md (provenance)  
Policy 9

## DEC9

**Can the Lake Masoko and Lake Kingiri fish take coordinates?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB27804; SAMEA117806257; SAMEA117806258; SAMEA117806259; SAMEA117806271; SAMEA117806274

Yes, the lake coordinates given by P2 for its 2011 sampling of the same small crater lakes (Masoko 0.38 km2, Kingiri 0.27 km2), labelled as study-site coordinates in location_notes

**Rationale**  
Same named crater lakes, each well under 1 km across

**Evidence**  
P2:Table S2; P2:Table S4; P2:Table S6; P1:Table S1; P4:Table S1  
Policy 9
