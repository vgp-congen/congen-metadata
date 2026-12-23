# *Serinus canaria* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**11 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC10](#dec10) | Duplicates | Is the reviewer duplicate call (PLINK KING 0.361) between the red lipochrome pool and the urucum pool the same genome? | settled |
| [DEC1](#dec1) | Data type | Which paper generated the two mosaic canary WGS pools? | settled |
| [DEC3](#dec3) | Data type | Are the nine samples of PRJNA300534, PRJNA559291, PRJNA591356 and PRJNA1089087 pooled DNA of several birds? | settled |
| [DEC5](#dec5) | Data type | What is the origin of the WILD pool? | settled |
| [DEC4](#dec4) | Sample type | Where did the non-wild samples come from (sample type)? | settled |
| [DEC6](#dec6) | Relatedness | How do kinship statistics calibrate in this cohort? | settled |
| [DEC7](#dec7) | Relatedness | How are W85-4 and W41-10 related? | settled |
| [DEC8](#dec8) | Other | Are these the father and mother of the reference individual bSerCaa1, and is SAMN55378694 (isolate bSerCaa1) the reference itself? | settled |
| [DEC9](#dec9) | Other | Are the genotypes of the six individually sequenced birds usable for ordinary population genomics? | settled |
| [DEC11](#dec11) | Other | Which samples form the default cohort? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the Belgian Waterslager WGS runs? | settled |

## DEC10

**Is the reviewer duplicate call (PLINK KING 0.361) between the red lipochrome pool and the urucum pool the same genome?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMN04225732; SAMN12532845

No: different pools of different birds and breeds; the high KING is a pooled-genotype artifact; outcome not needed (both fail as pools)

**Rationale**  
P4 Table S4: separate pools of 16 red lipochrome and 20 urucum birds; all pool pairs show KING 0.10-0.36 in plink.king

**Evidence**  
pairs.tsv; P4:Table S4; plink.king; reviews.json REV2  
Policy 13, 22

## DEC1

**Which paper generated the two mosaic canary WGS pools?**

Data type · Settled by an agent · 2026-12-22 · Affects PRJNA591356

P5 (Gazda et al. 2020 Science), link sample_match; P5 not obtained

**Rationale**  
BioProject title identical to P5 title; same institution; BioProject design (mosaic pools, BCO2 allelic imbalance, RNA-seq of canary, serin and house finch) matches P5 abstract and the project contents; release after P5

**Evidence**  
bioprojects.tsv; sources.tsv P5; D1; congen bioprojects.tsv; calls.md "Source of PRJNA591356"  
Policy 2

## DEC3

**Are the nine samples of PRJNA300534, PRJNA559291, PRJNA591356 and PRJNA1089087 pooled DNA of several birds?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN04225732; SAMN04225733; SAMN04225734; SAMN04225736; SAMN04225737; SAMN12532845; SAMN13380175; SAMN13380176; SAMN40544623

pool_seq = yes for all nine; they fail QC and are excluded from kinship

**Rationale**  
P1 pooled every resequenced group; P4 pool of 20 urucum and pool of 16 red lipochrome birds; Pearl record "Pooled data of 10"; mosaic BioProject "two pools of mosaic canary" maps one-to-one to the only two WGS runs; independent reviewer agreed

**Evidence**  
P1:Results; P4:Methods, Table S4; R(SAMN40544623):description; BP(PRJNA591356); D1; calls.md "Pooled samples"  
Policy 31

## DEC5

**What is the origin of the WILD pool?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN04225733

wild (paper); location Spain: Canary Islands, La Palma by judgement from the collecting licence; no coordinates. Still fails as a pool

**Rationale**  
P1 pooled wild common canaries and names a La Palma collecting licence; Table S1 not obtained; independent reviewer agreed

**Evidence**  
P1:Results; P1:Acknowledgments; R:breed; calls.md "Wild pool origin"  
Policy 9, 19

## DEC4

**Where did the non-wild samples come from (sample type)?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN04225732; SAMN04225734; SAMN04225736; SAMN04225737; SAMN12532845; SAMN13380175; SAMN13380176; SAMN40544623; SAMN13911125; SAMN13911126; SAMN13911127; SAMN13911128; SAMN55378694; SAMN55378695

bred line for the eight domestic-breed pools, the four Belgian Waterslager birds and the two VGP trio parents

**Rationale**  
Named domestic breeds in records and papers (red factor, Black Red Intense, Gibber, White Recessive, urucum, mosaic, Pearl, Belgian Waterslager); trio parents from Stewarts Bird Farms; no credible wild alternative; independent reviewer agreed

**Evidence**  
samples.tsv type_evidence; P1; P4; BP(PRJNA602931); BP(PRJNA1435549); BP(PRJNA1435550); calls.md "Sample types"  
Policy 19, 54

## DEC6

**How do kinship statistics calibrate in this cohort?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN13911125; SAMN13911126; SAMN13911127; SAMN13911128; SAMN55378694; SAMN55378695

Six individuals in two groups (four Belgian Waterslager birds at about 10x, two VGP trio parents at 47-63x). Within BW, KING 0.048-0.206 on an elevated closed-breed background; between groups and between the two parents KING is negative (-0.165 to -0.362). No whole-row shifts beyond group structure; no same-genome pair; relationships among BW birds read only coarsely

**Rationale**  
Filtered KING, IBS0, k0 and heterozygote concordance with dp6/dp10/transversion sensitivity and a chromosome-1 omission check; two-group cohort limits allele-frequency based measures

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; calls.md "Kinship calibration"  
Policy 25, 34

## DEC7

**How are W85-4 and W41-10 related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN13911126; SAMN13911128

uncertain, leaning second-degree on the breed background; cohort_effect record

**Rationale**  
KING 0.206 (strict 0.158) is the BW maximum but only 0.08 above pairs at 0.11-0.125; IBS0 barely lower than those pairs; full siblings on this background would be expected above 0.25; independent reviewer leaned second-degree, lead reviewer first leaned first-degree (calls.md)

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv; kinship.py --check-region CM147221.1; calls.md "SAMN13911126 and SAMN13911128"  
Policy 25, 41

## DEC8

**Are these the father and mother of the reference individual bSerCaa1, and is SAMN55378694 (isolate bSerCaa1) the reference itself?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN55378694; SAMN55378695

Both are trio parents (note genome sample (trio parent)); SAMN55378694 is the father bSerCaa3, not the reference; its isolate value is a record error

**Rationale**  
Titles, descriptions and libraries name mother and father; mother has 11 autosomal homozygous-ALT calls of 77,125 (carries the assembled maternal haplotype); father has 0 of 3,970 on Z (passed the assembled Z) and an ordinary autosomal rate; independent reviewer agreed

**Evidence**  
R(SAMN55378694):title; R(SAMN55378695):title; REF:description; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; calls.md "Trio parents"  
Policy 38, 46

## DEC9

**Are the genotypes of the six individually sequenced birds usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN13911125; SAMN13911126; SAMN13911127; SAMN13911128; SAMN55378694; SAMN55378695

pass for all six, no DNA quality notes

**Rationale**  
No damage signal (skew fractions flat across substitution classes, skewed Ti fraction equal to overall), allele-balance tails and homozygote other-allele reads within their depth groups, filtered F -0.16 to 0.08; the mother's higher heterozygosity has clean allele balance

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/qc_comparisons.tsv; calls.md "DNA quality"  
Policy 23, 47

## DEC11

**Which samples form the default cohort?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN04225733

None: the only wild sample (SAMN04225733) is a pool that fails QC, and all six individually sequenced birds are bred line (two of them trio parents). The completed default cohort is empty

**Rationale**  
Follows from [DEC3](#dec3), [DEC4](#dec4) and [DEC8](#dec8); independent reviewer reached the same count

**Evidence**  
unrelated.tsv; sample_qc.tsv; calls.md "Default cohort"  
Policy 14, 38, 41

## DEC2

**Which paper generated the Belgian Waterslager WGS runs?**

Metadata · Settled by an agent · 2026-12-22 · Affects PRJNA602931

P7 (Madison et al. 2025 JASA), link sample_match; P7 not obtained

**Rationale**  
Same institution (University of Maryland College Park); the BioProject and P7 abstract both describe whole-genome Illumina sequencing of three canary strains including Belgian Waterslager and American Singer, with sex-linked (male-specific / Z) findings; no other candidate found

**Evidence**  
bioprojects.tsv; sources.tsv P7; D1; Europe PMC searches; calls.md "Source of PRJNA602931"  
Policy 2
