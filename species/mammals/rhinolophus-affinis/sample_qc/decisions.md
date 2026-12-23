# *Rhinolophus affinis* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**14 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC13](#dec13) | Sample type | Which passing wild samples form the default cohort? | settled |
| [DEC5](#dec5) | QC or identity | Do the two genetically distinct groups need an other-species assignment, a divergent flag or a hybrid flag? | settled |
| [DEC11](#dec11) | QC or identity | Do any passing samples have a DNA quality concern or failure by judgement? | settled |
| [DEC1](#dec1) | Relatedness | How are kinship statistics calibrated in this cohort, and which relationships can be read? | settled |
| [DEC2](#dec2) | Relatedness | Are 190116 (PRJNA740148) and S4 (PRJNA993631) one genome, and which record is kept? | settled |
| [DEC3](#dec3) | Relatedness | Are 190117 (PRJNA740148) and S5 (PRJNA993631) one genome, and which record is kept? | settled |
| [DEC4](#dec4) | Other | Where were these bats born? | settled |
| [DEC6](#dec6) | Other | Which P1 Table S1 row is each resequenced BioSample? | settled |
| [DEC7](#dec7) | Other | Can S1-S3 (P1 original names 190103, 190108, 190112) be given P2's Anhui cave as origin? | settled |
| [DEC9](#dec9) | Other | Where was the genome bat caught, given that P1's map star disagrees with its text? | settled |
| [DEC12](#dec12) | Other | What follows from recorded BioSample sexes that conflict with X dosage? | settled |
| [DEC14](#dec14) | Other | Which populations should analysts use? | settled |
| [DEC8](#dec8) | Metadata | Can the hainanus bats S6-S10 be placed on Hainan? | settled |
| [DEC10](#dec10) | Metadata | Which paper generated the S4 and S5 runs of PRJNA993631? | settled |

## DEC13

**Which passing wild samples form the default cohort?**

Sample type · Settled by an agent · 2026-12-22 · Affects species

All 22 passing wild samples (every sheet sample except the duplicate copies SAMN41257755 and SAMN41257756): no close relatives, no DNA quality concerns, no genome sample or trio parent (the mapped assembly is from a different Guangxi bat), no divergent or hybrid flags. The set spans three subspecies and should be analysed by population.

**Rationale**  
No relatives; no exclusions beyond duplicates

**Evidence**  
unrelated.tsv; pairs.tsv; calls.md (Default cohort)  
Policy 14, 41

## DEC5

**Do the two genetically distinct groups need an other-species assignment, a divergent flag or a hybrid flag?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN41257757-SAMN41257763; SAMN41257766; SAMN41257767

No. Both match P1's documented subspecies of R. affinis (R. a. hainanus, an island endemic, and R. a. macrurus), which P1 dates to splits of 0.3-0.9 Ma; this is within-species population structure, recorded as populations, not a divergence set apart by genetics alone. No named other species and no intermediate (hybrid-like) bats.

**Rationale**  
Groups match P1 subspecies counts and Table S1 rows; between-group KING -0.66 to -1.64; no intermediates

**Evidence**  
P1:Table S1; P1:Population diversities; kinship/samples_stats.tsv; kinship/pairs_stats.tsv; calls.md (Species identity and structure); independent check by Fable reviewer (agrees, moderate confidence)  
Policy 27, 48

## DEC11

**Do any passing samples have a DNA quality concern or failure by judgement?**

QC or identity · Settled by an agent · 2026-12-22 · Affects species

No. All 24 pass the fixed criteria (F_MISS 0.021-0.035, mean depth 10.7-20.1x) and the genotype-level screen is ordinary within each subspecies group: ab_shift -0.007 to 0.012, het_ratio 0.98-1.04, allele-balance tails 1-2%, homozygote other-allele fraction under 0.06%, no excess C&gt;T among private or skewed heterozygotes, transversion-only changes negligible. High filtered F of the hainanus bats (0.50-0.52) is the group's low diversity measured against cohort allele frequencies.

**Rationale**  
Ordinary diagnostics within comparison groups

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/substitutions.tsv; calls.md (DNA quality)  
Policy 23

## DEC1

**How are kinship statistics calibrated in this cohort, and which relationships can be read?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

Calibrate within each subspecies group. The cohort is three strongly differentiated groups (himalayanus 15 samples, hainanus 5, macrurus 4), so between-group filtered KING is far below zero (himalayanus-hainanus median -1.64, himalayanus-macrurus -0.93, hainanus-macrurus -0.66) and every reading uses the within-group distribution. Unrelated pairs read: himalayanus -0.081 to 0.002 (with mild east-west structure: -0.06 between Anhui-area and Yunnan-area bats, -0.01 to -0.02 within), hainanus -0.024 to -0.003, macrurus -0.058 to -0.014; on group-only backgrounds the closest pairs have k0 0.98-1.08. The only pairs above this are two same-genome pairs at KING 0.5000 with 0 opposite homozygotes. No first- or second-degree pair is present; no whole-row shifts; every sample has 23 scorable partners; readings are stable at dp6, dp10, transversion-only and whole-panel settings.

**Rationale**  
Three-group cohort; within-group backgrounds; only duplicate pairs stand out

**Evidence**  
kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/comparison_groups.tsv; kinship/whole/pairs_stats.tsv; group background runs (calls.md, Kinship calibration)  
Policy 25, 34

## DEC2

**Are 190116 (PRJNA740148) and S4 (PRJNA993631) one genome, and which record is kept?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN19821493; SAMN41257755

Same genome, same read set: S4 is a re-deposit of P2's Him-16 reads. same_animal yes, records compatible (tissue label differs on the re-deposit); keep SAMN19821493 (higher mean depth 15.29 vs 15.25); SAMN41257755 fails as its duplicate.

**Rationale**  
Run spot counts within 0.013%; filtered KING 0.5000, 0 opposite of 88,053 sites; P1 Table S1 names 190116 as its sample 4

**Evidence**  
pairs.tsv; runs.tsv; P1:Table S1; P2:Table 1; calls.md (Duplicates); independent check by Fable reviewer (agrees)  
Policy 13, 22, 34, 51

## DEC3

**Are 190117 (PRJNA740148) and S5 (PRJNA993631) one genome, and which record is kept?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN19821494; SAMN41257756

Same genome, same read set: S5 is a re-deposit of P2's Him-17 reads. same_animal yes, records compatible; keep SAMN19821494 (higher mean depth 17.78 vs 17.73); SAMN41257756 fails as its duplicate.

**Rationale**  
Run spot counts within 0.057%; filtered KING 0.5000, 0 opposite of 89,405 sites; P1 Table S1 names 190117 as its sample 5

**Evidence**  
pairs.tsv; runs.tsv; P1:Table S1; P2:Table 1; calls.md (Duplicates); independent check by Fable reviewer (agrees)  
Policy 13, 22, 34, 51

## DEC4

**Where were these bats born?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN19821493; SAMN19821494; SAMN36405434; SAMN41257752-SAMN41257772

wild (type_basis paper) for all 24: the genome bat was mist-netted in a Yunnan cave (P1), the 21 resequenced bats are P1's field samples of three subspecies (wing biopsies), and 190116/190117 are two of ten bats P2 captured in an Anhui cave. No competing captive origin.

**Rationale**  
Both papers describe field capture or biopsy of natural populations

**Evidence**  
P1:Sample collection; P1:Table S1; P1:Figure 1A; P2:Methods; calls.md (Sample type); independent check by Fable reviewer (agrees)  
Policy 19, 6

## DEC6

**Which P1 Table S1 row is each resequenced BioSample?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN41257752-SAMN41257772

S&lt;n&gt; is Table S1 row n (ZJn). Supported by: the count (21 vs 21), RAF1-RAF21 in P1's GSA deposit, read identity of S4/S5 with 190116/190117 (rows 4 and 5), the hainanus rows 6-10 and macrurus rows 11, 12, 15, 16 coinciding exactly with the two genetic groups, and per-sample depth (r = 0.90; shifted mappings 0.02, 0.14). Within-block individual assignments rest on numbering and depth; only subspecies and the Anhui origin of rows 1-3 are used.

**Rationale**  
Inferred match, corroborated at block level and by depth

**Evidence**  
P1:Table S1; D4; runs.tsv; kinship/pairs_stats.tsv; papers_notes.md; investigations/table_s1_match.py; calls.md (Matching S1-S21)  
Policy 9, 10

## DEC7

**Can S1-S3 (P1 original names 190103, 190108, 190112) be given P2's Anhui cave as origin?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN41257752; SAMN41257753; SAMN41257754

Yes, China: Anhui by judgement. The 1901xx names are P2's Him-xx bats (rows 4-5 proven), Him-03, Him-08 and Him-12 are in P2's ten Anhui bats, P1 credits P2's author with its samples; predictions hold (all three are male by X dosage like P2's all-male sample, and each is closest to the Him-16/Him-17 genomes). No coordinates.

**Rationale**  
Name pattern plus two confirmed anchors, corroborated by sex and genetic proximity

**Evidence**  
P1:Table S1; P1:Authors' contributions; P2:Table 1; P2:Methods; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; calls.md (Provenance)  
Policy 9

## DEC9

**Where was the genome bat caught, given that P1's map star disagrees with its text?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN36405434

China: Yunnan at 25.0546, 103.3813 (paper): the text gives these coordinates for the capture cave and the BioSample says Yunnan; the map star in southern Guangxi is treated as a drawing error and noted in location_notes and attention.

**Rationale**  
Text coordinates and record agree; figure is schematic

**Evidence**  
P1:Sample collection; P1:Figure 1A; R:geo_loc_name; calls.md (Provenance)  
Policy 9

## DEC12

**What follows from recorded BioSample sexes that conflict with X dosage?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN41257752; SAMN41257753; SAMN41257754; SAMN41257757; SAMN41257758; SAMN41257765; SAMN41257768; SAMN41257769; SAMN41257770

Nothing changes: the sex labels of the PRJNA993631 resequencing BioSamples are unreliable (9 of 21 conflict with X depth and a Y-like scaffold), so they are reported in attention and not used. Sex labels are not changed and no sample is failed or swapped on this basis; the subspecies-block match ([DEC6](#dec6)) does not depend on sex.

**Rationale**  
Sex-chromosome dosage alone cannot change labels or QC

**Evidence**  
kinship/chromosome_stats.tsv; panel.json; calls.md (Sex chromosomes)  
Policy 44

## DEC14

**Which populations should analysts use?**

Other · Settled by an agent · 2026-12-22 · Affects species

Three, matching P1's subspecies: himalayanus (15 samples incl. 2 duplicate copies; residual east-west structure), hainanus (5) and macrurus (4). The genome bat SAMN36405434 is placed in himalayanus by genetics and its Yunnan origin inside P1's himalayanus range.

**Rationale**  
Documented subspecies with independent demographic histories; genetics agrees

**Evidence**  
populations.tsv; P1:Population diversities; P1:Figure 1A; kinship/pairs_stats.tsv; calls.md (Populations)  
Policy 42

## DEC8

**Can the hainanus bats S6-S10 be placed on Hainan?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN41257757-SAMN41257761

Yes, China: Hainan by judgement: P1 describes R. a. hainanus as an insular endemic subspecies and maps its hainanus sampling on Hainan Island; the bats are matched to P1's hainanus rows ([DEC6](#dec6)). No coordinates.

**Rationale**  
Island-endemic subspecies; P1 map

**Evidence**  
P1:Introduction; P1:Figure 1A; P1:Table S1; calls.md (Provenance)  
Policy 9

## DEC10

**Which paper generated the S4 and S5 runs of PRJNA993631?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN41257755; SAMN41257756

P2 (link sample_match): the runs are re-deposits of P2's HiSeq X Ten reads of Him-16 and Him-17 (PRJNA740148); P1, whose data statement covers PRJNA993631, reused them. The other 20 sheet samples of the project are P1's data (data_availability).

**Rationale**  
Read identity and P1 Table S1 original names

**Evidence**  
bioprojects.tsv; runs.tsv; P1:Table S1; P1:Data availability; P2:Availability of data and materials; calls.md (Sources)  
Policy 2
