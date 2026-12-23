# *Anguilla anguilla* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Reviewed by Tim on 2026-12-23** · [Summary](README.md)

**10 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Data type | What data type are the genome individual's two sheet runs? | settled |
| [DEC3](#dec3) | Data type | What data type is the Grand-Lieu lake eel's run? | settled |
| [DEC1](#dec1) | Sample type | What is the sample type of the 58 eels? | settled |
| [DEC11](#dec11) | QC or identity | Which individuals are the three hybrids and what does the source study report about their ancestry? | settled |
| [DEC12](#dec12) | QC or identity | Which Oved Sebou eels are the source study's four contaminated Moroccan fish, and are their genotypes usable? | settled |
| [DEC13](#dec13) | QC or identity | Is the genome individual's excess heterozygosity a DNA quality concern? | settled |
| [DEC8](#dec8) | Relatedness | What does kinship look like in this cohort and are there relatives? | settled |
| [DEC10](#dec10) | Other | Which biological populations should be proposed? | settled |
| [DEC14](#dec14) | Other | Where was EU_2 collected, given its record point 24.67 N 62.50 E? | settled |
| [DEC9](#dec9) | Metadata | Which paper generated each of the Lake Veere eel's three runs? | settled |

## DEC2

**What data type are the genome individual's two sheet runs?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN12623627

WGS: 10x (note 10x): both sheet runs are 10x Genomics linked-read whole-genome libraries. Reviewer 2's fail ("10x linked read data") names the data type only and is not counted. Independent reviewer concurred.

**Rationale**  
Experiment titles "whole genome sequencing with 10x linked reads" for both runs; library names fAngAng1_10x_1 and _2.

**Evidence**  
D2; runs.tsv; reviews.json  
Policy 11

## DEC3

**What data type is the Grand-Lieu lake eel's run?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN17394405

non-WGS: Hi-C/Chicago; the sample fails QC (it also fails the depth and missingness rules) and leaves the kinship cohort. SRA's WGS strategy is wrong for it. Independent reviewer concurred.

**Rationale**  
P8 Hi-C methods for A. anguilla; experiment design "In situ Hi-C was performed"; library hic_A_anguilla, Restriction Digest selection.

**Evidence**  
P8; D2; runs.tsv  
Policy 24, 26

## DEC1

**What is the sample type of the 58 eels?**

Sample type · Settled by an agent · 2026-12-21 · Affects species

wild for all 58: glass eels caught at the coast, silver eels on their spawning run, a Lake Veere juvenile, an Elbe River adult, a Grand-Lieu lake juvenile and the two PRJNA554219 eels. type_basis paper except the Elbe River genome individual (record). Independent reviewer concurred.

**Rationale**  
European eel cannot be bred in captivity (P5), so no captive-born alternative is credible for any sampled eel; the papers and records describe capture of natural recruits or adults.

**Evidence**  
P2; P3; P4; P5; P8; biosamples.tsv  
Policy 19, 6

## DEC11

**Which individuals are the three hybrids and what does the source study report about their ancestry?**

QC or identity · Settled by Tim (human) · 2026-12-23 · Affects SAMN26366573-SAMN26366589; SAMN26366607-SAMN26366612

Sto_03 is an F1 American × European eel hybrid. Sto_02 and Bur_05 are backcrosses towards European eel. All three pass QC, remain wild and are withheld from the default cohort.

**Rationale**  
The published sample table confirms all three inferred identities and identifies Bur_05 as a 2010 adult. Shared rare alleles and ordinary allele balance support the assignment.

**Evidence**  
P1 Table S1 and Methods; P2; investigations/group_only_alleles.py; calls.md  
Policy 10, 28, 48

<details>
<summary>Earlier decisions · DEC4</summary>

**DEC4** · 2026-12-21 · agent  
Sto_02 (SAMN26366608), Sto_03 (SAMN26366609) and Bur_05 (SAMN26366577), by inference: they alone among the 23 Icelandic and Irish eels show excess heterozygosity with ordinary allele balance, and they share a pool of alleles absent from all 54 other eels (272 trio-shared sites against 2-16 for random trios; pair-only 42-114 against 1-9). Note flag: hybrid between Anguilla anguilla and Anguilla rostrata (named: the source study identified both species with diagnostic SNPs); withheld from the default cohort; type stays wild. Individual roles are not assigned. Independent reviewer concurred.

</details>

## DEC12

**Which Oved Sebou eels are the source study's four contaminated Moroccan fish, and are their genotypes usable?**

QC or identity · Settled by Tim (human) · 2026-12-23 · Affects SAMN26366600; SAMN26366601; SAMN26366602; SAMN26366603; SAMN26366604; SAMN26366605; SAMN26366606

Seb_03, Seb_05, Seb_06 and Seb_07 fail by judgement. The other three Sebou fish pass. The study excluded these same four for suspected cross-sample contamination.

**Rationale**  
Note S1 names all four. Excess heterozygosity and allele imbalance span the genome. Minority reads support the proposed directions Seb_04 to Seb_03 and Seb_07 to Seb_05. Exact sources remain uncertain.

**Evidence**  
P1 Note S1 pp. 14–16; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; investigations/eel_diagnostics.py; publication/notes.md  
Policy 23, 10, 47

<details>
<summary>Earlier decisions · DEC5</summary>

**DEC5** · 2026-12-21 · agent  
Seb_03 (SAMN26366602), Seb_05 (SAMN26366604), Seb_06 (SAMN26366605) and Seb_07 (SAMN26366606), by inference; fail by judgement: excess heterozygosity with widespread allele-balance distortion (cross-sample contamination reported by the source study). Seb_01, Seb_02 and Seb_04 are ordinary and pass. Independent reviewer concurred (fail, not concern).

</details>

## DEC13

**Is the genome individual's excess heterozygosity a DNA quality concern?**

QC or identity · Settled by Tim (human) · 2026-12-23 · Affects SAMN12623627

Pass with a DNA quality note. The reference individual remains outside the default cohort. Rare reference alleles explain part of its excess heterozygosity. The residual is unresolved.

**Rationale**  
The ratio falls from 1.129 to 1.061 at a 1% minor allele frequency threshold and 1.035 at 20%. Private heterozygotes are balanced and c_hom is low.

**Evidence**  
kinship/samples_stats.tsv; investigations/sole_carriers.py; investigations/eel_diagnostics.py; publication/notes.md  
Policy 23, 47, 38

<details>
<summary>Earlier decisions · DEC6</summary>

**DEC6** · 2026-12-21 · agent  
Pass with a DNA quality note, not a concern: the extra heterozygous calls and private sites are mostly sites where it alone carries the reference allele (275 against a cohort median of 2), an expected effect of the reference being assembled from this animal; no sign of a second genome. It is never in the default cohort (genome sample). The lead's first reading was concern; the independent reviewer proposed the reference explanation, which the sole-carrier check confirmed.

</details>

## DEC8

**What does kinship look like in this cohort and are there relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

No relatives: the 57-eel cohort is one panmictic population; ordinary pairs range in filtered KING from -0.060 to 0.021 with IBS0 at least 0.0125 and k0 at least 0.82. Raised KING (0.035-0.066) occurs only among the contaminated Oved Sebou fish ([DEC5](#dec5)) and among the three hybrids ([DEC4](#dec4)), from shared artefactual or foreign-ancestry heterozygosity, not kinship. Whole-row shifts: the four contaminated fish (lowest-IBS0 partner for many eels), the three hybrids (most negative median KING) and the genome individual ([DEC6](#dec6)). Primary and whole panels agree. All 82 leads are unrelated or distant.

**Rationale**  
Calibration on kinship.html filtered KING against IBS0, pair tables in both panels, DP sensitivity and per-sample row shifts; papers report panmixia.

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; P2; P3  
Policy 25, 34, 41

## DEC10

**Which biological populations should be proposed?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN26366577; SAMN26366608; SAMN26366609

One population, European eel (panmictic), for the 55 non-hybrid eels; the three hybrids ([DEC4](#dec4)) are left unassigned.

**Rationale**  
P2 and P3 find no geographic genetic structure ("consistent with the assumption of panmixia"; "one panmictic population"); our PCA shows no geographic clusters apart from the hybrids.

**Evidence**  
P2; P3; pca/pca.tsv  
Policy 42

## DEC14

**Where was EU_2 collected, given its record point 24.67 N 62.50 E?**

Other · Settled by Tim (human) · 2026-12-23 · Affects SAMN12257744

Keep Sargasso Sea, 24.6700, -62.5000 by judgement. The record and Table S1 both give 62.50 E. The west longitude is an inferred correction.

**Rationale**  
Table S1 explicitly names EU_2 as a larva caught in the Sargasso Sea in 2014. Reversing the hemisphere places it in that sea near the companion AM_2 record.

**Evidence**  
P4 Table S1; biosamples.tsv; D4; calls.md  
Policy 9

<details>
<summary>Earlier decisions · DEC7</summary>

**DEC7** · 2026-12-21 · agent  
Correct the reversed hemisphere: Sargasso Sea, 24.6700, -62.5000 (location_basis judgement). The recorded point is in the Arabian Sea, far outside the species' range; the corrected point is in the Sargasso spawning area, next to the same submission's 2014 American eel AM_2 (26.99 N 68.48 W). Independent reviewer concurred.

</details>

## DEC9

**Which paper generated each of the Lake Veere eel's three runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN02777865

SRR5235522 (PE600) and SRR5235523 (PE200): P5 by sample match (library names, raw data 8.9 and 12.4 Gbp against 8.90 and 12.38 Gb, 2x76 nt, female Lake Veere eel caught December 2009). SRR5235521 (PE280, HiSeq 2000 2x151): none found; P6 uses it as data "previously generated" and P5 lists no such library.

**Rationale**  
P5 Table S1 library sizes match run bases; P6 describes reuse.

**Evidence**  
P5; P6; D1; runs.tsv  
Policy 2
