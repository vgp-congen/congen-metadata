# *Capra hircus* · Review decisions

Prepared by AI review agents on 2026-12-27 · **Reviewed by Tim on 2026-12-27** · [Summary](README.md)

**13 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC1](#dec1) | Sample type | What sample type do the sequenced goats have? | settled |
| [DEC2](#dec2) | Sample type | Is the F1 animal of PRJNA504493 a bred line, and does it need a cross flag? | settled |
| [DEC11](#dec11) | Sample type | Which samples form the default wild cohort? | settled |
| [DEC9](#dec9) | QC or identity | Does the high F (0.75) of the Icelandic goat indicate a DNA quality problem? | settled |
| [DEC4](#dec4) | Other | P14 Table S1 lists run SRR13627443 under HB57 (a Huai goat), not B34: which animal is this sample? | settled |
| [DEC5](#dec5) | Other | Which P15 row is Iraq-1-11, for recorded sex? | settled |
| [DEC6](#dec6) | Other | How should the conflicting sex of NZCH-BOE-0300 be recorded? | settled |
| [DEC7](#dec7) | Other | Are the genotypes of SUR-63 usable for ordinary population genomics? | settled |
| [DEC10](#dec10) | Relatedness | How do kinship statistics calibrate in this cohort, and are any pairs related? | settled |
| [DEC13](#dec13) | Other | Should populations be assigned? | settled |
| [DEC15](#dec15) | Other | Are the genotypes of ETCH-ABR-0034 usable for ordinary population genomics? | settled |
| [DEC3](#dec3) | Metadata | Do the records' countries, coordinates and breed tracts give biological provenance? | settled |
| [DEC14](#dec14) | Metadata | Which paper generated the Icelandic VarGoats genome in PRJEB50463? | settled |

## DEC1

**What sample type do the sequenced goats have?**

Sample type · Settled by an agent · 2026-12-22 · Affects species

bred line for all 17: each is a domestic goat of a named breed (Androy, Boer, Abergelle, Savoie, Icelandic, St. Gallen Booted, Surti, Yunshang black, BoHuai, Xinong Saanen, Shanbei cashmere), an indigenous village population (Fellata, Iraqi) or a farm dairy goat; one is an F1 of two breeds ([DEC2](#dec2))

**Rationale**  
Records and source papers describe domestic breed animals sampled on farms, breeding stations or farmers' flocks; no source suggests a wild, feral or captive non-domestic origin

**Evidence**  
P1, P2, P5, P9, P10, P12, P14, P15, P16, P17, P18, P19, P21; biosamples.tsv  
Policy 6, 19

## DEC2

**Is the F1 animal of PRJNA504493 a bred line, and does it need a cross flag?**

Sample type · Settled by an agent · 2026-12-22 · Affects SAMN10391534

bred line with flag: F1 cross between a Yunling black (Longlin) goat dam and a Nubian goat sire

**Rationale**  
A deliberate cross of two domestic breeds made at a research farm (SPEC 6.1.2 rule 1)

**Evidence**  
P9 Sample Collection and Ethics Statement; D5; BioSample breed  
Policy 19

## DEC11

**Which samples form the default wild cohort?**

Sample type · Settled by an agent · 2026-12-22 · Affects species

None: no sample is wild or possibly wild, so the default cohort is empty (selected 0)

**Rationale**  
All 17 are bred-line domestic goats ([DEC1](#dec1))

**Evidence**  
[DEC1](#dec1); unrelated.tsv  
Policy 14, 41

## DEC9

**Does the high F (0.75) of the Icelandic goat indicate a DNA quality problem?**

QC or identity · Settled by an agent · 2026-12-22 · Affects SAMEA12598460

Pass, no DNA quality note: low heterozygosity at adequate depth, stable across depth settings, consistent with the documented inbreeding of Icelandic goats; raised allele-balance ratios reflect the small number of true heterozygotes

**Rationale**  
Not dropout (median genotype depth 14); ordinary reads at homozygous calls; biology documented in P21

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; P21 Results; calls.md "Icelandic goat"  
Policy 23

## DEC4

**P14 Table S1 lists run SRR13627443 under HB57 (a Huai goat), not B34: which animal is this sample?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN17776788

B34, a BoHuai goat, as in the BioSample and ENA; P14's accession column is misaligned with its sample names

**Rationale**  
Over 35 runs, P14 per-sample read counts correlate with ENA run sizes by sample name (r 0.88) and not by the listed accession (r 0.01); both readings give a bred-line goat from the same farm

**Evidence**  
P14 Additional file 1 Table S1; D1 ENA run report of PRJNA699447; calls.md "B34 identity"  
Policy 9

## DEC5

**Which P15 row is Iraq-1-11, for recorded sex?**

Other · Settled by an agent · 2026-12-22 · Affects SAMN25290621

GIRQ11 (male): run library IRQ11, P15 coverage 10.53x against pipeline 10.55x; X-chromosome depth half the autosomal median agrees

**Rationale**  
Library-name and coverage match; used only for kinship/sex.tsv

**Evidence**  
P15 Supplementary Table S1; runs.tsv; kinship/chromosome_stats.tsv  
Policy 9, 44

## DEC6

**How should the conflicting sex of NZCH-BOE-0300 be recorded?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA5555809

Keep the declared sex (M) from P1 in kinship/sex.tsv and flag the conflict in attention: P1 assigns F from genotypes, and X depth and heterozygosity here are female-like; no QC effect

**Rationale**  
A sex-associated anomaly alone never changes a label or fails a sample

**Evidence**  
P1 Additional file 2 row NZCH-BOE-0300; kinship/chromosome_stats.tsv  
Policy 44

## DEC7

**Are the genotypes of SUR-63 usable for ordinary population genomics?**

Other · Settled by an agent · 2026-12-22 · Affects SAMEA117791219

Fail by judgement: widespread allele-balance distortion with excess heterozygosity (filtered F -0.48)

**Rationale**  
Excess heterozygotes on all 29 autosomes, skewed heterozygote balance, partner-dependent directed shifts and frequency-dependent other-allele reads at homozygous calls, all far outside depth-matched peers and robust to depth, damage and region checks; independent reviewer agreed

**Evidence**  
kinship/samples_stats.tsv; kinship/hom_bins.tsv; kinship/chromosome_stats.tsv; kinship/pairs_stats.tsv; reviews.json; P7 Table S2; P8 Table S1; calls.md "SUR-63"  
Policy 23, 47

## DEC10

**How do kinship statistics calibrate in this cohort, and are any pairs related?**

Relatedness · Settled by an agent · 2026-12-22 · Affects species

No pair is related: all 136 pairs have filtered KING at most 0.043; the only same-breed pair (STG012, STG082) is -0.069; all 21 reviewed leads are unrelated or distant. SAMEA117791219 shifts KING up with every partner and SAMEA12598460 shifts it strongly down

**Rationale**  
Breed-diverse cohort of one or two animals per breed; P2 excluded first-degree relatives among Swiss goats; whole-panel results agree

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; P2 Methods  
Policy 25, 34

## DEC13

**Should populations be assigned?**

Other · Settled by an agent · 2026-12-22 · Affects species

No populations.tsv: the samples are one or two animals of 15 breeds from four continents, all bred lines outside the default cohort; breeds are human-defined lines, and our data cannot support broader groups beyond what P1 describes

**Rationale**  
SPEC 11.2 asks for biologically defensible populations; no study assigns these animals to a shared population and one or two animals per breed give no basis

**Evidence**  
P1; [DEC1](#dec1)  
Policy 42

## DEC15

**Are the genotypes of ETCH-ABR-0034 usable for ordinary population genomics?**

Other · Settled by Tim (human) · 2026-12-27 · Affects SAMEA6619284

Fail by judgement for low effective depth and distorted allele balance in a set of calls dominated by repetitive sequence.

**Rationale**  
The repeat screen retained only 832 calls in low-repeat sequence. Soft-masked sites account for 89% of retained calls versus 53–56% in the other goats. Heterozygosity differs almost threefold between these classes. The surviving calls are unsuitable for ordinary genome-wide analysis.

**Evidence**  
kinship/samples_stats.tsv; qc_report.tsv; P1 Additional file 2; calls.md (ETCH-ABR-0034, repeat screen)  
Policy 23, 47

<details>
<summary>Earlier decisions · DEC8</summary>

**DEC8** · 2026-12-22 · agent  
Pass with concern: low effective depth (median genotype DP 4, 63% proper pairs, 8567 filtered genotypes) and allele-balance distortion at its higher-depth sites; check per-site depth, read pairing and mapping in the BAM, then allele balance near its median depth

</details>

## DEC3

**Do the records' countries, coordinates and breed tracts give biological provenance?**

Metadata · Settled by an agent · 2026-12-22 · Affects species

No: location, latitude and longitude stay empty and location_basis is none for every sample; sampling places, farms and record coordinates go in location_notes

**Rationale**  
Domestic breeds have no documented wild founding population; a breed tract, farm or provider gives no wild origin (SPEC 6.5)

**Evidence**  
biosamples.tsv; P1 Additional file 2; P2, P10, P12, P14, P17, P19  
Policy 9

## DEC14

**Which paper generated the Icelandic VarGoats genome in PRJEB50463?**

Metadata · Settled by an agent · 2026-12-23 · Affects SAMEA12598460

P20 by sample_match, moderate confidence (raised from low): P20 Table S4 names ISCH-ICE-8100 (SAMEA12598460) among the male domestic goats whose VarGoats WGS were analysed; link stays sample_match because no data statement names PRJEB50463 and P20 credits the sequencing to the VarGoats project

**Rationale**  
P26 Table S4 lists "ISCH-ICE-8100 Y1AB-21" among "Y-chromosomal haplotypes in domestic goats ... used for Figs. 1b and 2", built from "hemizygous male-specific SNPs extracted from the VarGoats WGSs" (P20 Figure 1 legend); exact label match to the sheet sample; P20 is the only publication found using this release

**Evidence**  
P26 Table S4; P20 Figure 1 legend, Data availability; D3; calls.md "PRJEB50463"  
Policy 2

<details>
<summary>Earlier decisions · DEC12</summary>

**DEC12** · 2026-12-22 · agent  
P20 by sample_match, low confidence: VarGoats umbrella PRJEB37507 verified as its parent; P20 analyses male VarGoats genomes including Icelandic ones and cites PRJEB37507 for the fastq files; its sample table (P26) was not obtained

</details>
