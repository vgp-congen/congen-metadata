# *Apteryx mantelli* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**11 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC2](#dec2) | Duplicates | Are SAMEA2554516 and SAMEA2554517 the same animal, and which is kept? | settled |
| [DEC7](#dec7) | Data type | Is the DNA of SAMEA2554516 (older Genome Analyzer II library) suitable for ordinary use? | settled |
| [DEC3](#dec3) | Sample type | What is the sample type of the 16 PRJNA745563 birds sampled alive, given that P1 sampled both radio-tagged wild and live captive kiwi without saying which? | settled |
| [DEC4](#dec4) | Sample type | What is the sample type of KW18, recorded as "kiwi carcass 1"? | settled |
| [DEC5](#dec5) | Sample type | What is the sample type of the Le Duc et al. animal (kiwi code 73), an embryo said to be sampled in 1986 in Operation Nest Egg? | settled |
| [DEC11](#dec11) | QC or identity | Are the current genotypes of KW04 (SAMN20169429) and KW05 (SAMN20169430), which pass both numerical QC rules and previously failed only on counted pipeline reviewer calls, usable for ordinary population genomics? | settled |
| [DEC1](#dec1) | Relatedness | How should kinship be read in this cohort, and which relationships can be resolved? | settled |
| [DEC6](#dec6) | Other | Is the DNA of KW16 suitable for ordinary use? | settled |
| [DEC8](#dec8) | Relatedness | Are any of the three Coromandel birds likely first-degree relatives? | settled |
| [DEC9](#dec9) | Other | Which populations should the samples be assigned to? | settled |
| [DEC10](#dec10) | Relatedness | Which sequences form the primary kinship panel? | settled |

## DEC2

**Are SAMEA2554516 and SAMEA2554517 the same animal, and which is kept?**

Duplicates · Settled by an agent · 2026-12-22 · Affects SAMEA2554516; SAMEA2554517

Same genome, same animal (kiwi code 73), records match: keep SAMEA2554516; SAMEA2554517 fails as its duplicate.

**Rationale**  
Two libraries of one bird by records and paper; KING 0.479 with 1 opposite homozygote; higher depth kept

**Evidence**  
biosamples.tsv titles "Kiwi individual 73"; P2 Additional file 1 Table S1; runs.tsv bases; kinship/pairs_stats.tsv; Fable review in calls.md  
Policy 13, 22, 34

## DEC7

**Is the DNA of SAMEA2554516 (older Genome Analyzer II library) suitable for ordinary use?**

Data type · Settled by an agent · 2026-12-22 · Affects SAMEA2554516

Pass with a DNA quality note: a library-specific excess of allele-imbalanced private C&gt;A heterozygotes (about 100 raw calls), with filtered and transversion heterozygosity matching peers.

**Rationale**  
Small, library-specific artefact that standard measures do not carry

**Evidence**  
kinship/substitutions.tsv; kinship/samples_stats.tsv; Fable review in calls.md  
Policy 23

## DEC3

**What is the sample type of the 16 PRJNA745563 birds sampled alive, given that P1 sampled both radio-tagged wild and live captive kiwi without saying which?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN20169426; SAMN20169428-SAMN20169440; SAMN20169442; SAMN20169443

wild (possible), judgement, for all 16: each is listed at a field site and P1 presents them as samples of natural lineages, but P1 states that some of its birds were live captive kiwi.

**Rationale**  
Field localities favour wild; the paper itself supplies a captive alternative for unidentified birds

**Evidence**  
P1 ESM Supplementary Methods and Table S1; biosamples.tsv; P3 Dataset S1; Fable review in calls.md  
Policy 19, 6

## DEC4

**What is the sample type of KW18, recorded as "kiwi carcass 1"?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN20169441

wild, paper: a carcass sampled at a forest site, in P1's deceased-bird category rather than its live captive birds.

**Rationale**  
Field carcass with no sign of release or captivity (SPEC 6.1.1 field samples)

**Evidence**  
P1 ESM Supplementary Methods and Table S1 row KW18; biosamples.tsv title and geo loc name; calls.md "Sample type"  
Policy 19

## DEC5

**What is the sample type of the Le Duc et al. animal (kiwi code 73), an embryo said to be sampled in 1986 in Operation Nest Egg?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMEA2554516; SAMEA2554517

wild (possible), judgement: P2 says the bird originates from the far North and was an Operation Nest Egg sample (a wild-laid egg), but that programme began in 1994 and Rainbow Springs incubated only eggs of its captive breeding birds before 1995, so a captive-laid egg remains plausible.

**Rationale**  
Bird-specific account favours a wild egg; its date conflicts with the programme history

**Evidence**  
P2 Methods and Additional file 1 Supplementary Note; D6; D7; D8; Fable review in calls.md  
Policy 19, 6

## DEC11

**Are the current genotypes of KW04 (SAMN20169429) and KW05 (SAMN20169430), which pass both numerical QC rules and previously failed only on counted pipeline reviewer calls, usable for ordinary population genomics?**

QC or identity · Settled by an agent · 2026-12-23 · Affects SAMN20169429; SAMN20169430

Fail by judgement for each, cause unknown: SAMN20169429 (KW04) and SAMN20169430 (KW05) each carry a widespread excess of allele-imbalanced heterozygous calls (het_ratio 1.83 and 3.28 against Northland peers 0.84-0.97; filtered F -0.335 and -1.445; ab_mid 0.40 and 0.18; private sites 4,345 and 10,573 with private_ab_out 0.30), across most autosomes, not explained by lineage, sex, depth, region or reference. Mixed DNA is not diagnosed. Both stay outside the default cohort as before.

**Rationale**  
Compelling genome-wide genotype distortion surviving checks for biological, regional and technical alternatives (SPEC 6.4 third ground); independent Fable review agrees

**Evidence**  
kinship/samples_stats.tsv; kinship/het_hist.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; kinship/substitutions.tsv; qc_report.tsv; reviews.json REV1 and REV2; P1 ESM Table S1; calls.md "KW04 and KW05" and Fable review  
Policy 23, 56

## DEC1

**How should kinship be read in this cohort, and which relationships can be resolved?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

Read kinship within P1 lineages. Between-lineage pairs have filtered KING -0.374 to -0.096; within-lineage pairs outside Coromandel -0.182 to 0.019 (IBS0 0.017-0.030) with hundreds of opposite homozygotes, read as unrelated or distant. One same-genome pair (SAMEA2554516-SAMEA2554517, 0.479, 1 opposite in 21,975). No likely first-degree pair. Coromandel trio 0.026-0.052 elevated but not first-degree (uncertain, recorded). Whole-row lows: SAMN20169429 and SAMN20169430 from distorted genotypes (fail QC), SAMN20169426 and SAMN20169434 from population structure. Dropping the &#126;19.8k sites private to the two failed birds leaves every other pair KING unchanged.

**Rationale**  
Calibration on the primary autosomal panel with lineage groups; sensitivity runs agree

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/samples_stats.tsv; kinship/comparison_groups.tsv; P1 ESM Table S1; calls.md "Kinship calibration"  
Policy 25, 34, 41, 45

## DEC6

**Is the DNA of KW16 suitable for ordinary use?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN20169439

Pass with a DNA quality note: allele-balance shift, low-fraction heterozygotes and heterozygosity modestly above Taranaki peers, but kinship rows, homozygote ALT-read measures and private-allele measures are ordinary and the signal is not regional.

**Rationale**  
Modest, broad departure without corroborating mixture evidence; admixture explains part

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/het_hist.tsv; kinship/substitutions.tsv; qc_report.tsv; region check without CM071209.1 in calls.md; Fable review in calls.md  
Policy 23, 47

## DEC8

**Are any of the three Coromandel birds likely first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-22 · Affects SAMN20169431; SAMN20169432; SAMN20169433

No. SAMN20169431 with SAMN20169432 and with SAMN20169433: uncertain, leaning weaker than first degree, recorded (cohort_effect record). SAMN20169432 with SAMN20169433: unrelated or distant. No samples lost.

**Rationale**  
Hundreds of opposite homozygotes, k0 0.70-0.85; KING 0.026-0.052 above other lineages but far below first-degree patterns

**Evidence**  
kinship/pairs_stats.tsv; pairs.tsv; P1 ESM Sequencing details; Fable review in calls.md  
Policy 41, 25

## DEC9

**Which populations should the samples be assigned to?**

Other · Settled by an agent · 2026-12-22 · Affects species

Four populations, P1's A. mantelli lineages: Northland (with the Le Duc animal by origin and genotype), Coromandel, Eastern, Taranaki.

**Rationale**  
Published lineages with FST 0.11-0.16 and separate demographic histories; our kinship separates them

**Evidence**  
P1 Results and ESM Table S1; P2 Supplementary Note; kinship/pairs_stats.tsv; populations.tsv  
Policy 42

## DEC10

**Which sequences form the primary kinship panel?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

Autosomal panel: chromosomes 1-42 (CM071209.1-CM071250.1) and the chromosome 38 unlocalized scaffold; Z (CM071251.1 and three unlocalized scaffolds) sex-linked; MT organellar; unplaced scaffolds unassigned. The Z label is confirmed by a clean female-male split in Z heterozygosity (recorded females high), giving provisional sexes for the unrecorded birds.

**Rationale**  
Assembly chromosome map and cohort check of the Z label

**Evidence**  
D5; reference_biosample.tsv; kinship/panel.json; kinship/chromosome_stats.tsv  
Policy 25, 44
