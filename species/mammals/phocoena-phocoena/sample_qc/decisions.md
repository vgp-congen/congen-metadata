# *Phocoena phocoena* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**20 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC11](#dec11) | QC or identity | Should the Black Sea (P. p. relicta) samples, the two Pacific-like samples and the divergent Iberian animal carry flag: genetically divergent, which withholds them from the default cohort? | open |
| [DEC6](#dec6) | Duplicates | Are the five PRJEB32375 BioSamples one animal, and which copy is kept? | settled |
| [DEC13](#dec13) | Data type | Is run SRR11097144 shotgun WGS or Hi-C? | settled |
| [DEC5](#dec5) | Relatedness | How do relationship classes separate in this cohort (kinship calibration)? | settled |
| [DEC7](#dec7) | Relatedness | How are A2020-05733 and B41-14 related? | settled |
| [DEC8](#dec8) | Relatedness | Are these elevated-kinship pairs close relatives? | settled |
| [DEC9](#dec9) | Other | Are the genotypes of A2016-05647, B22-15 and B58-15 suitable for ordinary use? | settled |
| [DEC10](#dec10) | Other | Do the milder diagnostic departures of 4996, 02001, Pol-58 and Pol-72 need a concern? | settled |
| [DEC12](#dec12) | Other | What is the origin of Sample2486 (NIST tissue bank kidney)? | settled |
| [DEC15](#dec15) | Other | Where was C1990-03105 bycaught? | settled |
| [DEC16](#dec16) | Other | Which Iberian BioSample holds the genetically distinct genome that P1 describes? | settled |
| [DEC17](#dec17) | Other | Recorded male NHV1-2019-29-11 has female-like X-chromosome depth and heterozygosity: change anything? | settled |
| [DEC18](#dec18) | Relatedness | Can A2016-05698 (2.95x) be assessed for kinship? | settled |
| [DEC19](#dec19) | Other | Which biological populations can be assigned? | settled |
| [DEC20](#dec20) | Other | Does the default cohort need reviewed changes? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the PRJNA997110 runs on the sheet? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the PRJEB32375 runs on the sheet? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the PRJNA399454 run on the sheet? | settled |
| [DEC4](#dec4) | Metadata | Which paper generated run SRR11097144 (DNA Zoo, Sample2486)? | settled |
| [DEC14](#dec14) | Metadata | Which coordinates to use where P1 and P5 differ by more than 1 km? | settled |

## DEC11

**Should the Black Sea (P. p. relicta) samples, the two Pacific-like samples and the divergent Iberian animal carry flag: genetically divergent, which withholds them from the default cohort?**

QC or identity · Open by an agent · 2026-12-21 · Affects SAMN36664737; SAMN36664738; SAMN36664739; SAMN36664740; SAMN36664741; SAMN07678060; SAMN14122076; SAMN36664785

interim: no flag. Their divergence matches documented subspecies or population structure (records and P1 name relicta; P1 names the DNA Zoo animal a Pacific vomerina and reports one distinct Iberian individual); they are assigned their own populations and stay in the default cohort. The independent reviewer read the flag as required for all eight (genetics sets them apart at the same magnitude), noting the rule question

**Rationale**  
Rule question: does a documented subspecies or ocean-basin population count as ordinary structure (populations) or as divergence beyond it (flag)? Only a human can settle the reading

**Evidence**  
P1 Abstract, Methods 2.2, Results 3.1; records organism and ecotype; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md Divergence  
Policy 27, 28, 42, 48

## DEC6

**Are the five PRJEB32375 BioSamples one animal, and which copy is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMEA5533081; SAMEA5533082; SAMEA5533084; SAMEA5533085; SAMEA5533087

Same genome, high confidence, records match (individual PORPD0001); keep SAMEA5533082 (highest mean depth); the other four fail as duplicates

**Rationale**  
Titles name one individual and P2 lists lo0004/lo0005/lo0007 as its samples; all ten pairs KING 0.4988-0.4993 with 0-2 opposite homozygotes; SPEC 7.4 order by depth

**Evidence**  
P2 Supplementary Table 2; BioSample titles; kinship/pairs_stats.tsv; qc_report.tsv; independent reviewer agreed  
Policy 13, 22, 34

## DEC13

**Is run SRR11097144 shotgun WGS or Hi-C?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN14122076

WGS: the shotgun PCR-free library DNA610

**Rationale**  
DNA Zoo lists DNA610 as the DNA-Seq library and HIC11582 as Hi-C; proper-pair rate 97.97%; only the ENA design text cites the Hi-C method

**Evidence**  
D6; D5 SRX7735922; qc_report.tsv  
Policy 11

## DEC5

**How do relationship classes separate in this cohort (kinship calibration)?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Unrelated Atlantic-Baltic pairs: filtered KING -0.05 to +0.01, IBS0 0.020-0.025. Same genome: KING 0.499, IBS0 0 (the five PORPD0001 libraries only). One first-degree pair: KING 0.23, IBS0 0.0008. Second- or third-degree ties: KING 0.05-0.11, IBS0 0.012-0.016. Pairs across the Black Sea, Pacific-like and divergent Iberian samples are strongly negative; inbred Pol-58 and Pol-72 have depressed rows. No other whole-row shifts.

**Rationale**  
Filtered KING with IBS0, k0, depth-sensitivity (DP6, DP10) and transversion settings; P1 reports one first-degree pair

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/whole/; P1 Results 3  
Policy 25, 34

## DEC7

**How are A2020-05733 and B41-14 related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN36664766; SAMN36664770

close relative (likely parent-offspring), high confidence; cohort_effect separate

**Rationale**  
KING 0.23 stable across settings, IBS0 0.0008 (background about 0.023), k0 0.04; P1 independently reports B41-14 as one of its only first-degree pair

**Evidence**  
kinship/pairs_stats.tsv; P1 Results 3; independent reviewer agreed  
Policy 25, 41

## DEC8

**Are these elevated-kinship pairs close relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN36664733; SAMN36664754; SAMN36664759; SAMN36664769; SAMN36664789

No: more distant relatives (cohort_effect record), 754/759 moderate, 759/789 and 733/769 low confidence

**Rationale**  
KING 0.05-0.11 with IBS0 0.012-0.016, far from the first-degree pattern; Proper Baltic background and Pol-72 inbreeding considered

**Evidence**  
kinship/pairs_stats.tsv; independent reviewer agreed on 754/759 and 759/789  
Policy 25, 41

## DEC9

**Are the genotypes of A2016-05647, B22-15 and B58-15 suitable for ordinary use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN36664762; SAMN36664767; SAMN36664773

Pass with concern: flag: DNA quality concern (possible DNA from a second individual); left out of the default cohort; check read-level mixture

**Rationale**  
Allele-balance shift, low-ALT heterozygote tail and other-allele reads at homozygous calls far above depth-matched peers on most chromosomes; for the male B22-15 excess low-fraction X heterozygotes; filtered heterozygosity near ordinary, so failure is not established

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/qc_comparisons.tsv; investigations/ab_skew_by_chromosome.py; P1 Table S1; reviews.json; calls.md DNA quality; independent reviewer agreed (762 borderline fail)  
Policy 23, 47

## DEC10

**Do the milder diagnostic departures of 4996, 02001, Pol-58 and Pol-72 need a concern?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN36664725; SAMN36664737; SAMN36664787; SAMN36664789

No: DNA quality notes for SAMN36664725 and SAMN36664737; Pol-58 and Pol-72 pass (patchy heterozygosity fits inbreeding)

**Rationale**  
Single-metric or small-group departures with ordinary heterozygosity and X chromosome; high F uneven across chromosomes

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; independent reviewer agreed  
Policy 23, 39

## DEC12

**What is the origin of Sample2486 (NIST tissue bank kidney)?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN14122076

wild (possible)

**Rationale**  
Stranding-response permit and P1's subspecies naming favour a wild stranded or bycaught animal; a biobank provider and no account of how the animal was obtained leave an alternative open

**Evidence**  
D6; D8; P1 Methods 2.2  
Policy 19, 54

## DEC15

**Where was C1990-03105 bycaught?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN36664777

Use P5 coordinates 55.9, 14.4 (Hanö Bay), by judgement

**Rationale**  
The P1 point 56.5, 14.0 lies inland in southern Sweden; the P5 point fits bycatch and both papers' regions

**Evidence**  
P1 Table S1; P5 Table S1; calls.md Provenance  
Policy 9

## DEC16

**Which Iberian BioSample holds the genetically distinct genome that P1 describes?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN36664785; SAMN36664786

SAMN36664785 (No-2); labels and sample IDs unchanged, conflict with the record ecotype noted; populations follow the genotypes

**Rationale**  
Run volumes match P1 Table S1 for both, so files are not swapped; No-2 is distinct from all samples while No-5 groups with Atlantic animals; the record ecotype says the opposite

**Evidence**  
P1 Table S1 and Results 3.1; records ecotype; kinship/pairs_stats.tsv; calls.md Iberian samples  
Policy 9, 10

## DEC17

**Recorded male NHV1-2019-29-11 has female-like X-chromosome depth and heterozygosity: change anything?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN36664783

No change; conflict recorded in attention

**Rationale**  
A sex-associated anomaly alone cannot change a label (POLICY 44); P1 marks this sex as inferred (M*)

**Evidence**  
kinship/chromosome_stats.tsv; P1 Table S1  
Policy 44

## DEC18

**Can A2016-05698 (2.95x) be assessed for kinship?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN36664763

No: flag: insufficient kinship information; it fails QC on depth and missingness regardless

**Rationale**  
No filtered genotype calls, so no partner has a finite filtered KING; P1 also discarded it for low coverage

**Evidence**  
kinship/samples_stats.tsv; P1 Results 3  
Policy 14

## DEC19

**Which biological populations can be assigned?**

Other · Settled by an agent · 2026-12-21 · Affects species

Black Sea (relicta), North Pacific, Iberia (No-2), North Atlantic, Belt Sea and Proper Baltic Sea; six Atlantic-Belt Sea admixed animals, the PORPD0001 genome and no-ecotype samples left unassigned where evidence is lacking

**Rationale**  
P1 and P5 genetic clusters as recorded in the BioSample ecotype field, checked against kinship; Pacific and Iberian groups from P1 plus genotypes

**Evidence**  
P1 Results 3.1; P5 Results; records ecotype; kinship/pairs_stats.tsv; pca/; calls.md Populations  
Policy 42

## DEC20

**Does the default cohort need reviewed changes?**

Other · Settled by an agent · 2026-12-21 · Affects species

No selection changes: cohort pruned for the one close-relative pair; distant ties recorded; three DNA-quality concerns and the duplicate copies left out by rule

**Rationale**  
Derived set reviewed for families and coverage; no over-sampled family

**Evidence**  
unrelated.tsv; pairs.tsv; calls.md Default cohort  
Policy 14, 41

## DEC1

**Which paper generated the PRJNA997110 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA997110

P1 (Celemín et al. 2023), link data_availability; all 63 sheet samples are P1 Table S1 rows, matched by name and raw-read count

**Rationale**  
Data statement names the BioProject; per-sample read counts equal 2 x spots for every sample

**Evidence**  
P1 Data Availability Statement and Table S1; D1; D7; D9  
Policy 2, 9

## DEC2

**Which paper generated the PRJEB32375 runs on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB32375

P2 (Cagan et al. 2022), link sample_match

**Rationale**  
P2 deposited in EGA, not ENA; sample names PORPD0001d_lo0004/5/7 and individual PORPD0001 match P2 Supplementary Table 2; same institute, project aim and timing

**Evidence**  
P2 Supplementary Tables 1-2 and Methods; D2; D5; D7; D9; calls.md PRJEB32375  
Policy 2

## DEC3

**Which paper generated the PRJNA399454 run on the sheet?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA399454

P3 (Zoonomia Consortium 2020), link sample_match

**Rationale**  
P3 Supplementary Table 1 lists BioSample SAMN07678060 with the Broad and MVZ; the run is the 2 x 250 bp PCR-free DISCOVAR library P3 describes

**Evidence**  
P3 Data availability, Supplementary Table 1, main text; D3; D5; D7; D8; D9; calls.md PRJNA399454  
Policy 2

## DEC4

**Which paper generated run SRR11097144 (DNA Zoo, Sample2486)?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA512907

none found (link none); DNA Zoo dataset description D6 documents the library

**Rationale**  
No paper reports these data; the BioProject's publications concern other species; it does not say unpublished

**Evidence**  
D4; D5; D6; D7; D8; D9  
Policy 2

## DEC14

**Which coordinates to use where P1 and P5 differ by more than 1 km?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN36664722; SAMN36664723; SAMN36664727; SAMN36664728; SAMN36664729; SAMN36664732; SAMN36664736; SAMN36664759; SAMN36664764; SAMN36664766; SAMN36664781; SAMN36664787

Keep P1 (the source paper) and give the P5 point in location_notes, except SAMN36664777 ([DEC15](#dec15))

**Rationale**  
Both accounts are by the same authors; P1 generated the data and gives finer values in several cases (P5 puts four Kiel Bight animals at 10.2 E)

**Evidence**  
P1 Table S1; P5 Table S1; calls.md Provenance  
Policy 9
