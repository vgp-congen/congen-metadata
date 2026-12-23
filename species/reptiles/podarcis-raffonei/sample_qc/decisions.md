# *Podarcis raffonei* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**10 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC11](#dec11) | Duplicates | Can relationships among the La Canna animals be assessed, is any pair one animal, and is any pair likely first-degree? | settled |
| [DEC14](#dec14) | QC or identity | How should relatedness be read in this species? | settled |
| [DEC15](#dec15) | QC or identity | Under POLICY 39, is the DNA quality finding on ST04 a DNA quality note? | settled |
| [DEC1](#dec1) | Other | Where were these lizards born? | settled |
| [DEC3](#dec3) | Other | Where does DB26218 come from? | settled |
| [DEC7](#dec7) | Other | Are the current genotypes of ST03 suitable for ordinary population genomics? | settled |
| [DEC10](#dec10) | Other | Should the recorded sex of LC02 be questioned? | settled |
| [DEC12](#dec12) | Other | Under POLICY 43, should the La Canna animals (filtered F 0.992-0.995) enter the default cohort, and which of them? | settled |
| [DEC13](#dec13) | Relatedness | Under POLICY 41, how do the three highest Strombolicchio pairs affect the default cohort? | settled |
| [DEC2](#dec2) | Metadata | Which coordinates mark the La Canna sampling site? | settled |

## DEC11

**Can relationships among the La Canna animals be assessed, is any pair one animal, and is any pair likely first-degree?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN40540456; SAMN40540457; SAMN40540458; SAMN40540459; SAMN40540460; SAMN40540461; SAMN40540462; SAMN40540463; SAMN40540464; SAMN40540465

Keep flag: insufficient kinship information on all ten: the standard panel cannot assess them. No pair is the same animal (same_animal no, keep both). At the 66 sites where some La Canna animals are homozygous for each allele, two pairs stand out from the islet background: LC03-LC13 (SAMN40540458, SAMN40540465) is a close relative, likely first-degree with parent-offspring favoured, separate; LC08-LC11 (SAMN40540461, SAMN40540463) is uncertain between first and second degree, leaning first-degree, separate. LC03-LC10 is uncertain with no restriction; the other pairs cannot be resolved. No extended family to thin.

**Rationale**  
LC03-LC13 has 0 opposite homozygotes in 21 comparisons where every other pair has 2-16 (frequency expectation 9.9) and KING 0.23 at these sites against a median of -0.24; LC08-LC11 has 2 clean opposite homozygotes in 25 (expectation 11.5), about a fifth of the islet background, which excludes parent-offspring and sits nearer the full-sibling than the second-degree expectation; both stable under strict, DP&gt;=6 and thinned (one site per 2 Mb) settings; every same-sex pair has at least 2 opposite homozygotes and LC03-LC13 differ in genetic sex, so no duplicate; independent review agreed on identity and LC03-LC13 and leaned the same way on LC08-LC11

**Evidence**  
investigations/lacanna_kinship.py; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv; P3:Methods; P1:Results; calls.md Reassessment  
Policy 13, 25, 34, 41, 43

<details>
<summary>Earlier decisions · DEC5</summary>

**DEC5** · 2026-12-20 · agent  
no: flag all ten insufficient kinship information; no pair is the same animal (same_animal no, keep both)

</details>

## DEC14

**How should relatedness be read in this species?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Calibrate within each islet. Strombolicchio (11): filtered KING is a continuum (median 0.10, IQR 0.07-0.16, max 0.22) on a high islet background; no first-degree class or duplicate is resolvable; ST03-ST04, DB25900-DB26046 and ST01-DB25900 are uncertain and recorded ([DEC13](#dec13)); leads among the five chromosome-10 carriers fall to background without CM049759.1. La Canna (10): the standard panel cannot resolve relationships; at the 66 sites segregating as alternative homozygotes within La Canna one likely first-degree pair and one uncertain pair leaning first-degree stand out, and weaker relationships remain unresolvable ([DEC11](#dec11)). Cross-islet pairs are unrelated populations (KING far below zero).

**Rationale**  
kinship.html KING-IBS0 figure, Strombolicchio-only background, DP sensitivity and chromosome-10 check; La Canna comparison at segregating sites calibrated on its 45 pairs; independent reviews agreed

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; investigations/lacanna_kinship.py; calls.md Kinship calibration; calls.md Reassessment  
Policy 25, 34, 41

<details>
<summary>Earlier decisions · DEC4</summary>

**DEC4** · 2026-12-20 · agent  
calibrate within each islet. Strombolicchio (11): filtered KING is a continuum (median 0.10, IQR 0.07-0.16, max 0.22) on a high islet background; no first-degree class or duplicate is resolvable; ST03-ST04, DB25900-DB26046 and ST01-DB25900 are uncertain and kept apart where possible; other leads are background, and leads among the five chromosome-10 carriers fall to background without CM049759.1. La Canna (10): near-identical genomes, relationships cannot be resolved. Cross-islet pairs are unrelated populations (KING far below zero).

</details>

## DEC15

**Under POLICY 39, is the DNA quality finding on ST04 a DNA quality note?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN40540469

Yes: pass with notes. ST04 has about twice the private, allele-imbalanced heterozygotes of its depth peers ST01 and ST05 (434 raw against 187 and 269) with an error-like spectrum, while its heterozygote rate, other-islet allele fraction and hom_mixed are ordinary, so the finding is worth a user's attention but falls short of a concern.

**Rationale**  
a finding of the DNA quality review itself ([DEC8](#dec8)), which the first review recorded in attention and the first independent reviewer had already wanted as an informational note; filtered heterozygote rate 0.076 sits at the top of the Strombolicchio range (0.059-0.075 for the other nine), next to DB26056 at 17x (0.075), unlike ST03 (0.101); independent review agreed (moderate)

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; P1:Table S5; calls.md ST04; calls.md Reassessment  
Policy 23, 39

<details>
<summary>Earlier decisions · DEC8</summary>

**DEC8** · 2026-12-20 · agent  
pass: about twice the private low-fraction heterozygotes of its depth peers with an error-like spectrum, otherwise ordinary

</details>

## DEC1

**Where were these lizards born?**

Other · Settled by an agent · 2026-12-20 · Affects species

wild for all 21: tail tips taken from lizards caught on La Canna (2020) and Strombolicchio (2015, 2020) and released; DB26218 a field specimen from Strombolicchio

**Rationale**  
sampling of natural islet populations described by the source papers; no captive population described

**Evidence**  
P1:Methods; P1:Table S1; P3:Methods; P2:Supplementary Table 1; P1:Table S5; biosamples.tsv  
Policy 19

## DEC3

**Where does DB26218 come from?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN18355762

Italy: Stromboli, Strombolicchio islet, 38.8200, 15.2500 as published to two decimals

**Rationale**  
its own row in the source paper sample table, confirmed by the reusing study

**Evidence**  
P2:Supplementary Table 1; P1:Methods; P1:Table S5  
Policy 9, 12

## DEC7

**Are the current genotypes of ST03 suitable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN40540468

pass with concern: keep the rule pass; flag excess private low-allele-fraction heterozygotes and leave out of the default subset until a read-level check of its private sites against ST01 and ST05

**Rationale**  
genome-wide excess of private low-fraction heterozygotes (653 vs 122-215 in peers) and of heterozygosity (0.101 vs 0.069), not explained by chromosome 10, the callable mask or within-cohort mixture; the source paper's own coding-site calls look ordinary, so failure is not established; independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/substitutions.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; D5; P1:Table S5; P1:Methods; calls.md ST03  
Policy 23, 37

## DEC10

**Should the recorded sex of LC02 be questioned?**

Other · Settled by an agent · 2026-12-20 · Affects SAMN40540457

keep the record (female) and note the male-like Z/W depth pattern in attention; no QC or identity effect

**Rationale**  
a sex-associated anomaly alone never changes a label or declares a swap; within La Canna no other animal matches it as a copy

**Evidence**  
kinship/chromosome_stats.tsv; biosamples.tsv sex; P1:Table S1; calls.md La Canna  
Policy 25

## DEC12

**Under POLICY 43, should the La Canna animals (filtered F 0.992-0.995) enter the default cohort, and which of them?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN40540456; SAMN40540457; SAMN40540458; SAMN40540459; SAMN40540460; SAMN40540461; SAMN40540462; SAMN40540463; SAMN40540464; SAMN40540465

La Canna animals are eligible as reviewed wild diploids whose homozygosity reflects the near-clonal islet population, not haploidy, dropout or a sample defect (POLICY 43). Included despite haploid-like F and the insufficient-kinship flag: LC01, LC02, LC03, LC04, LC07, LC08, LC10, LC12 (SAMN40540456, SAMN40540457, SAMN40540458, SAMN40540459, SAMN40540460, SAMN40540461, SAMN40540462, SAMN40540464). Left out: LC13 (SAMN40540465) and LC11 (SAMN40540463), the separate partners of LC03 and LC08 ([DEC11](#dec11)), which are kept on depth (22.09x against 21.56x; 27.85x against 22.41x). The default cohort holds both islets: 10 Strombolicchio and 8 La Canna animals.

**Rationale**  
coverage 12.7-27.9x with filtered call rates 0.83-0.96; balanced heterozygotes at segregating sites and Z relative depth of 0.5 or 1.0 show ordinary diploid genomes; wild adults noosed, sampled and released; the source study reports FROH about 0.98 for this population; duplicates and close relatives checked separately at segregating sites ([DEC11](#dec11)); independent review agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; investigations/lacanna_kinship.py; P1:Results; P3:Methods; calls.md Reassessment  
Policy 14, 41, 43

<details>
<summary>Earlier decisions · DEC6</summary>

**DEC6** · 2026-12-20 · agent  
interim: no. All ten are excluded as SPEC 7.5 is written (haploid-like, filtered F 0.992-0.995) and withheld for insufficient kinship information (DEC5), so the default subset represents Strombolicchio only. The F reflects a wild, almost clonal diploid population (FROH about 0.98), not haploidy or a sample defect; a human may prefer one representative (e.g. LC08, deepest at 27.85x).

</details>

## DEC13

**Under POLICY 41, how do the three highest Strombolicchio pairs affect the default cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN40540466; SAMN40540468; SAMN40540469; SAMN40540471; SAMN40540472

record: uncertain relationships leaning weaker than first degree, low confidence, recorded for analysts who prune more strictly at no cost to the default cohort; not the same animal; both kept. Strombolicchio has no first-degree pair and no over-sampled extended family: the core group of seven at KING 0.15-0.22 spans the 2015 and 2020 collections and is read as islet background.

**Rationale**  
none reaches first-degree expectations against a core background of about 0.16 (a first-degree pair should exceed about 0.30), k0 0.24-0.49 is not near zero, and the values are stable across DP settings and without chromosome 10; elevated background kinship in a small inbred population alone is not enough

**Evidence**  
kinship/pairs_stats.tsv; kinship/kinship.html; calls.md Kinship calibration; calls.md Reassessment  
Policy 25, 34, 41

<details>
<summary>Earlier decisions · DEC9</summary>

**DEC9** · 2026-12-20 · agent  
uncertain relationships, low confidence, prefer separate; not same animal; both kept

</details>

## DEC2

**Which coordinates mark the La Canna sampling site?**

Metadata · Settled by an agent · 2026-12-20 · Affects SAMN40540456-SAMN40540465

the published site 38.5823, 14.5213 (38°34'56.13"N 14°31'16.61"E); the BioSample decimals 38.345613, 14.311661 are not used

**Rationale**  
the record decimals are the published degrees-minutes-seconds with separators dropped and as decimals fall about 32 km from the stack

**Evidence**  
P1:Methods; P1:Table S1; P1:Fig. 1; biosamples.tsv Latitude/Longitude  
Policy 9
