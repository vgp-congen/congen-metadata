# *Phocoena sinus* · Review decisions

Prepared by AI review agents on 2026-12-22 · **Unreviewed** · [Summary](README.md)

**17 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | Which paper generated the reference animal's 10x run? | settled |
| [DEC4](#dec4) | Data type | What data type are the reference animal's sheet runs? | settled |
| [DEC16](#dec16) | Sample type | Which passing wild animals form the default cohort? | settled |
| [DEC5](#dec5) | QC or identity | Is the reference animal's DNA from a long-term cell line? | settled |
| [DEC13](#dec13) | QC or identity | How are these two pairs related, given that one member of each fails QC? | settled |
| [DEC3](#dec3) | Other | Where were the sequenced animals born? | settled |
| [DEC6](#dec6) | Relatedness | How are relationships read from the vaquita kinship statistics? | settled |
| [DEC7](#dec7) | Other | Are the current genotypes of these four samples usable for ordinary population genomics? | settled |
| [DEC8](#dec8) | Other | Are the current genotypes of SAMN20563468 usable for ordinary population genomics? | settled |
| [DEC9](#dec9) | Other | Are the current genotypes of SAMN20563462 usable for ordinary population genomics? | settled |
| [DEC10](#dec10) | Other | Are the current genotypes of SAMN20563477 usable for ordinary population genomics? | settled |
| [DEC11](#dec11) | Relatedness | How are SAMN20563466 and SAMN20563470 related, and what is the cohort effect? | settled |
| [DEC12](#dec12) | Relatedness | How are SAMN20563469 and SAMN20563471 related, and what is the cohort effect? | settled |
| [DEC14](#dec14) | Relatedness | Do the remaining kinship leads show relationships? | settled |
| [DEC17](#dec17) | Other | Which biological populations do the samples form? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the PRJNA751981 runs of the 19 resequenced animals? | settled |
| [DEC15](#dec15) | Metadata | Are the recorded coordinates of SAMN20563460 its origin? | settled |

## DEC2

**Which paper generated the reference animal's 10x run?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN12325353

Morin et al. 2021 (P2), by sample match: P1 Table S1 attributes the 10x library to reference 12 (P2); P2 describes generating it; SRR25743144 is the same run as SRR15435901

**Rationale**  
P1 says it incorporated previously generated data; identical spots and bases across the two accessions

**Evidence**  
P1:Table S1; P2:Methods; D1; D2; D3; calls.md "Source of the reference animal's 10x run"  
Policy 2

## DEC4

**What data type are the reference animal's sheet runs?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMN12325353

WGS: 10x (note 10x): both sheet runs are one 10x Chromium linked-read run entered under two accessions; the reviewers' accepted missingness and heterozygosity proposals are left out by the 10x exception

**Rationale**  
P1 Table S1 and P2 Methods name the 10X Genomics Chromium library; identical run counts

**Evidence**  
P1:Table S1; P2:Methods; D1; D2  
Policy 11, 54

## DEC16

**Which passing wild animals form the default cohort?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN20563466; SAMN20563470; SAMN20563469; SAMN20563471; SAMN20563462

The derived set without overrides: 12 of 14 candidates; SAMN20563470 kept over its mother SAMN20563466 and SAMN20563469 over SAMN20563471 by depth; SAMN20563462 withheld for its DNA quality concern; the genome sample SAMN12325353 and the five failures are not candidates

**Rationale**  
largest independent set of the separate graph; no extended family or haploid-like animal needs review

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC11](#dec11); [DEC12](#dec12); [DEC13](#dec13)  
Policy 41, 14

## DEC5

**Is the reference animal's DNA from a long-term cell line?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN12325353

No: DNA from cultured fibroblasts (flag: DNA from cultured cells); no source calls the culture immortalised or continuous, and the genotype distortion is not shown to be culture damage

**Rationale**  
record tissue field; P2 describes weeks of primary culture and normal heterozygosity in the same cells

**Evidence**  
P2:Introduction; P2:Results 3.2; biosamples.tsv; calls.md  
Policy 29

## DEC13

**How are these two pairs related, given that one member of each fails QC?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMN20563463; SAMN20563464; SAMN20563472; SAMN20563475

Close relatives (documented mother and fetus SAMN20563463/SAMN20563464; likely parent and offspring SAMN20563472/SAMN20563475); separate, outcome not needed; the passing members SAMN20563463 and SAMN20563472 remain eligible

**Rationale**  
opposite-homozygote counts 12 and 5; strict and drop-private KING 0.16-0.26; P1 records

**Evidence**  
P1:Table S1; P1:Materials and Methods, relatedness; kinship/pairs_stats.tsv; [DEC6](#dec6)  
Policy 41, 25

## DEC3

**Where were the sequenced animals born?**

Other · Settled by an agent · 2026-12-22 · Affects species

wild for all 20: 18 beach-cast or bycaught animals (two of them fetuses of wild mothers), one live-caught calf sampled by biopsy and released, and the reference female captured at sea in 2017

**Rationale**  
P1 sampling description and Table S1; reference BioSample description and P2

**Evidence**  
P1:Materials and Methods, Samples and sequencing; P1:Table S1; P2:Introduction; biosamples.tsv  
Policy 19, 30

## DEC6

**How are relationships read from the vaquita kinship statistics?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

Calibrate on the 13 samples without DNA-quality problems: their 76 unrelated pairs have 898-1136 opposite homozygotes and filtered KING -0.05 to 0.03; parent-offspring pairs have 0-12 opposites and KING 0.22-0.26 (0.157-0.176 at strict settings when one member has spurious heterozygotes). Five samples with spurious private heterozygotes (SAMN12325353, SAMN20563464, SAMN20563475, SAMN20563476, SAMN20563477) make about 70% of QC sites polymorphic and depress KING for their pairs; use opposite counts and the drop-private sensitivity run for them. SAMN20563468 and SAMN20563462 show whole-row upward KING shifts that are DNA-quality artefacts, not pedigree

**Rationale**  
kinship.html filtered KING vs IBS0, pairs_stats and samples_stats; drop-private sensitivity run; documented mother-fetus pairs

**Evidence**  
kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; P1:Table S1; calls.md "Kinship calibration"  
Policy 25, 34

## DEC7

**Are the current genotypes of these four samples usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN12325353; SAMN20563464; SAMN20563475; SAMN20563476

Fail by judgement: widespread spurious heterozygous calls (2.1-3.2x peer heterozygotes after standard filters, mostly private and allele-imbalanced, error-like Ti/Tv, on every autosome); the animals themselves have normal heterozygosity in P1 and P2, so the excess is in these calls; cause not established (three share flow cell HCTTWCCXY; the reference is one 10x run)

**Rationale**  
compelling genome-wide distortion surviving regional, biological and depth checks; independent review agreed (calls.md)

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; drop-private sensitivity run; P1:main text; P2:Results 3.2; calls.md "DNA quality"  
Policy 23, 47

## DEC8

**Are the current genotypes of SAMN20563468 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN20563468

Fail by judgement: widespread allele-balance distortion with loss of homozygous calls and inflated kinship to all partners (consistent with DNA from a second vaquita; mixture not directly demonstrated)

**Rationale**  
broad allele-balance shift, frequency-dependent other-allele reads at homozygotes, fewer homozygous-ALT calls including on the male X, row-wide KING and IBS0 shift; alternatives checked; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; P1:main text; calls.md "DNA quality"  
Policy 23

## DEC9

**Are the current genotypes of SAMN20563462 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN20563462

Pass with concern: the SAMN20563468 pattern at about half its size; check other-allele read fractions at cohort-common homozygous sites in the BAM against same-depth controls

**Rationale**  
credible, unexplained mixture-like signal with modest effect on heterozygosity and kinship; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; calls.md "DNA quality"  
Policy 23

## DEC10

**Are the current genotypes of SAMN20563477 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN20563477

Pass with notes (DNA quality note): raw calls carry excess allele-imbalanced private heterozygotes like its flow-cell mates, but standard filters remove most and its filtered heterozygosity and kinship are ordinary

**Rationale**  
filtered statistics in the clean ranges; independent reviewer leaned to pass with concern (recorded in calls.md)

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; calls.md "DNA quality"  
Policy 23, 39

## DEC11

**How are SAMN20563466 and SAMN20563470 related, and what is the cohort effect?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN20563466; SAMN20563470

Close relative (documented mother and fetus); keep both; separate in the default cohort

**Rationale**  
P1 Table S1 and KING 0.228 with 1 opposite homozygote

**Evidence**  
P1:Table S1; kinship/pairs_stats.tsv; [DEC6](#dec6)  
Policy 41, 25

## DEC12

**How are SAMN20563469 and SAMN20563471 related, and what is the cohort effect?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN20563469; SAMN20563471

Close relative (likely parent and offspring); keep both; separate in the default cohort

**Rationale**  
KING 0.227 with 3 opposite homozygotes, matching the documented mother-fetus pairs; P1 identified them as first-degree

**Evidence**  
P1:Materials and Methods, relatedness; kinship/pairs_stats.tsv; [DEC6](#dec6)  
Policy 41, 25

## DEC14

**Do the remaining kinship leads show relationships?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN20563462; SAMN20563465; SAMN20563466; SAMN20563468; SAMN20563477

No actionable relationship: leads from the row-wide shifts of SAMN20563468 and SAMN20563462 and from shared spurious heterozygotes are unrelated or distant; SAMN20563462/SAMN20563468 is uncertain leaning artefact (cohort effect none) and the authors' third-degree link SAMN20563466/SAMN20563468 is uncertain leaning weaker (recorded)

**Rationale**  
opposite counts within each sample's shifted row; the two artefacts predict the 462/468 value

**Evidence**  
kinship/pairs_stats.tsv; drop-private sensitivity run; P1:fig. S3; [DEC6](#dec6); calls.md "Kinship leads"  
Policy 41, 25

## DEC17

**Which biological populations do the samples form?**

Other · Settled by an agent · 2026-12-22 · Affects species

One population: all 20 vaquitas belong to the single isolated northern Gulf of California population

**Rationale**  
the species exists only as one small population; no genetic structure among clean samples in the report PCA

**Evidence**  
BP(PRJNA751981); P1:main text; pca/pca.tsv; populations.tsv  
Policy 42

## DEC1

**Which paper generated the PRJNA751981 runs of the 19 resequenced animals?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN20563460-SAMN20563478

Robinson et al. 2022 (P1), linked by its data availability statement

**Rationale**  
P1 states the reads are deposited under PRJNA751981 and Table S1 lists every sheet run against its animal

**Evidence**  
P1:Data and materials availability; P1:Table S1; D1; bioprojects.tsv  
Policy 2

## DEC15

**Are the recorded coordinates of SAMN20563460 its origin?**

Metadata · Settled by an agent · 2026-12-22 · Affects SAMN20563460

No: 34.4167 N 120.5 W lies in the Pacific near Point Conception, California, outside the species' range and the recorded Gulf of California; coordinates left blank, recorded place kept

**Rationale**  
species endemic to the far northern Gulf of California; no entry error explains the point

**Evidence**  
biosamples.tsv; BP(PRJNA751981); P1:main text  
Policy 9
