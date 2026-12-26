# *Astyanax mexicanus* · Review decisions

Prepared by AI review agents on 2026-12-26 · **Reviewed by Tim on 2026-12-26** · [Summary](README.md)

**26 current decisions** · 0 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC9](#dec9) | Duplicates | Are Chica1_5 and Chica 1 the same fish? | settled |
| [DEC10](#dec10) | Duplicates | Are Chica1_9 and Chica 4 the same fish? | settled |
| [DEC11](#dec11) | Duplicates | Are the two Pachón genome-project BioSamples one fish? | settled |
| [DEC12](#dec12) | Duplicates | Are Escondido2 (10x) and Escon_3 the same fish? | settled |
| [DEC13](#dec13) | Duplicates | Is the Tinaja_E library the same fish as Tinaja_1Boro? | settled |
| [DEC14](#dec14) | Duplicates | Are the low-depth T5890 library and the T5891 library the same fish? | settled |
| [DEC2](#dec2) | Data type | Are the genotypes of the 10x Chromium libraries usable for ordinary population genomics? | settled |
| [DEC4](#dec4) | Data type | Is Tinaja_E a recent hybrid or a mixed library, and are its genotypes usable? | settled |
| [DEC19](#dec19) | Data type | Are the two Pachón samples pools? | settled |
| [DEC15](#dec15) | Sample type | Are the Gross- and Boro-suffixed population samples wild-born? | settled |
| [DEC16](#dec16) | Sample type | Was the Texas surface fish wild-born? | settled |
| [DEC18](#dec18) | Sample type | What sample type have the documented laboratory fish? | settled |
| [DEC24](#dec24) | Sample type | Should the haploid-like wild fish of the Guatemala-region caves enter the default cohort? | settled |
| [DEC6](#dec6) | QC or identity | Does Rascon_15 carry a credible DNA quality risk? | settled |
| [DEC22](#dec22) | QC or identity | Which paper generated the WGS of the laboratory F0 parents and F1 hybrids? | settled |
| [DEC1](#dec1) | Other | How should filtered KING and IBS0 be read for relationships in this cohort? | settled |
| [DEC3](#dec3) | Other | Are these genotypes usable although mean depth passes the fixed criterion? | settled |
| [DEC5](#dec5) | Other | Are the Texas_Surface genotypes usable? | settled |
| [DEC7](#dec7) | Other | Do raw allele-balance excesses with normal filtered heterozygosity warrant a note? | settled |
| [DEC8](#dec8) | Other | Which fish do the runs of the Tigre/Yerbaniz block hold, and whose provenance applies? | settled |
| [DEC17](#dec17) | Other | What origin have the aquarium-shop fish? | settled |
| [DEC20](#dec20) | Relatedness | Which pairs are likely first-degree relatives? | settled |
| [DEC21](#dec21) | Other | Which weaker ties are recorded without cost? | settled |
| [DEC31](#dec31) | Other | Which broad populations are supported? | settled |
| [DEC25](#dec25) | Metadata | Does any family or source dominate the default cohort so that it needs thinning? | settled |
| [DEC27](#dec27) | Metadata | Which paper generated the Chica WGS runs of PRJNA899818? | settled |

## DEC9

**Are Chica1_5 and Chica 1 the same fish?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN05589762; SAMN32912814

Same genome, records compatible; keep SAMN05589762

**Rationale**  
KING 0.4934, 1 opposite homozygote in 47,743 sites; no conflicting record field; higher depth

**Evidence**  
kinship/pairs_stats.tsv; P2; P5  
Policy 13, 22, 51, 34

## DEC10

**Are Chica1_9 and Chica 4 the same fish?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN05589766; SAMN32912817

Same genome, records compatible; keep SAMN05589766

**Rationale**  
KING 0.4931, 1 opposite homozygote in 48,707 sites; no conflicting record field; higher depth

**Evidence**  
kinship/pairs_stats.tsv; P2; P5  
Policy 13, 22, 51, 34

## DEC11

**Are the two Pachón genome-project BioSamples one fish?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN01780245; SAMN01780250

Same genome, records match; keep SAMN01780245

**Rationale**  
KING 0.4741, 4 opposite homozygotes in 46,419 sites; P6 used DNA of a single female; higher depth

**Evidence**  
kinship/pairs_stats.tsv; P6  
Policy 13, 22, 34

## DEC12

**Are Escondido2 (10x) and Escon_3 the same fish?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN13911671; SAMN30594036

Same genome, records compatible; Escondido2 fails independently, Escon_3 is kept

**Rationale**  
3 opposite homozygotes in 43,854 sites against about 48 expected; discordant heterozygotes explained by the 10x excess

**Evidence**  
kinship/pairs_stats.tsv; [DEC2](#dec2)  
Policy 13, 22, 51

## DEC13

**Is the Tinaja_E library the same fish as Tinaja_1Boro?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN03421323; SAMN30594069

Uncertain, possible duplicate: the major genome of the mixed Tinaja_E library is Tinaja_1Boro's; Tinaja_E fails independently and Tinaja_1Boro is unaffected

**Rationale**  
near-complete heterozygote sharing and 2 opposite homozygotes, but a mixed library cannot meet the same-genome standard

**Evidence**  
kinship/pairs_stats.tsv; [DEC4](#dec4)  
Policy 13, 23

## DEC14

**Are the low-depth T5890 library and the T5891 library the same fish?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN13339121; SAMN13339122

Uncertain on 1,804 sites; SAMN13339121 fails independently, no effect on SAMN13339122

**Rationale**  
KING 0.41 with no opposite homozygote but very sparse joint calls

**Evidence**  
kinship/pairs_stats.tsv; [DEC3](#dec3)  
Policy 13, 34

## DEC2

**Are the genotypes of the 10x Chromium libraries usable for ordinary population genomics?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN13911671; SAMN13911672; SAMN13911673; SAMN13911674; SAMN13911675; SAMN13911677; SAMN13911679; SAMN13911681; SAMN13911682; SAMN13911687; SAMN13911689; SAMN13911691; SAMN13911694

Fail by judgement: excess heterozygous calls with widespread allele-balance distortion

**Rationale**  
genome-wide excess of filtered heterozygotes against same-population standard libraries (1.2-2x, up to 1.9x in Molino), raw allele-balance tails 2-4x peers, doubled missingness and median genotype depth half the mean depth in all 13; the same fish sequenced both ways (Escondido2 and Escon_3) differs only by library; independent reviewer agreed (calls.md)

**Evidence**  
kinship/samples_stats.tsv; kinship/pairs_stats.tsv; kinship/chromosome_stats.tsv; investigations/het_ratio_by_population.py; investigations/ab_tails_vs_peers.py; P3 Supplementary Data 1; D1  
Policy 23, 47, 11

## DEC4

**Is Tinaja_E a recent hybrid or a mixed library, and are its genotypes usable?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN03421323

Fail by judgement: mixed DNA

**Rationale**  
carries 97% of Tinaja_1Boro's heterozygotes with almost no opposite homozygotes plus 1,500 extra heterozygotes whose reads lean to the homozygous alleles of El Abra cave fish; flat allele-balance histogram unlike true lab F1 hybrids

**Evidence**  
kinship/pairs_stats.tsv; kinship/het_hist.tsv; kinship/samples_stats.tsv; P1  
Policy 23, 28

## DEC19

**Are the two Pachón samples pools?**

Data type · Settled by an agent · 2026-12-21 · Affects PRJNA734455

Yes: pool-seq of 91 males and 81 females (fail); captive lab stock

**Rationale**  
record titles and P8 methods

**Evidence**  
P8  
Policy 31

## DEC15

**Are the Gross- and Boro-suffixed population samples wild-born?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN30594053; SAMN30594054; SAMN30594055; SAMN30594071; SAMN30594026; SAMN30594051; SAMN30594056; SAMN30594069

wild (possible) for SAMN30594053, SAMN30594054, SAMN30594055, SAMN30594071, SAMN30594026, SAMN30594051, SAMN30594056 and SAMN30594069

**Rationale**  
P3 presents them as population samples, but the suffixes name researchers who keep laboratory stocks and no source states wild capture; independent reviewer agreed

**Evidence**  
P3; P1; P11  
Policy 19, 49

## DEC16

**Was the Texas surface fish wild-born?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN03734634

captive (possible): presented as the QTL-study Texas population; a stored 1994 field sample remains possible

**Rationale**  
P1 describes the Texas population used in QTL studies and a 1994 Pecos drainage collection; sequenced about 20 years later

**Evidence**  
P1  
Policy 19, 49

## DEC18

**What sample type have the documented laboratory fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN13339077; SAMN13339078; SAMN13339079; SAMN13339080; SAMN13339081; SAMN13339083; SAMN13339084; SAMN13339085; SAMN08200084; SAMN01780245; SAMN01780250

captive: F0 parents (lab stock), F1 crosses and the Río Sabinas x Río Valles cross with a lab-cross flag, the Pachón genome fish (research colony, parents wild-caught)

**Rationale**  
records name F0, F1 and cross; P4, P6 and P7 describe them

**Evidence**  
P4; P6; P7; BP(PRJNA89115)  
Policy 19, 20

## DEC24

**Should the haploid-like wild fish of the Guatemala-region caves enter the default cohort?**

Sample type · Settled by an agent · 2026-12-21 · Affects SAMN30594034; SAMN30594035; SAMN30594036; SAMN30594037; SAMN30594038; SAMN30594039; SAMN30594041; SAMN30594045; SAMN30594046; SAMN30594047; SAMN30594048; SAMN30594049; SAMN03024494; SAMN03024496; SAMN03024499; SAMN30594051; SAMN30594052; SAMN12478796; SAMN12478798

Include by review: their homozygosity reflects naturally low diversity shared by every member of Escondido, Jineo, Molino and Vasquez (filtered F 0.91-0.94), with adequate depth, ordinary PCA positions and duplicates checked separately; kinship inference in these caves is limited by few informative heterozygotes

**Rationale**  
population-wide low diversity, not a sample artefact

**Evidence**  
kinship/samples_stats.tsv; [DEC1](#dec1); D6  
Policy 41, 43

## DEC6

**Does Rascon_15 carry a credible DNA quality risk?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN03421325

Pass with concern: excess heterozygous calls with skewed allele balance; check read-level allele balance and a contamination estimate

**Rationale**  
allele-balance tails 2.7x and 5x, shift 2x and paired heterozygote ratio 1.32 against both Rascón fish of the same batch and depth; PCA ordinary; independent reviewer leaned concern

**Evidence**  
investigations/ab_tails_vs_peers.py; kinship/samples_stats.tsv; kinship/het_hist.tsv  
Policy 23

## DEC22

**Which paper generated the WGS of the laboratory F0 parents and F1 hybrids?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN13339077; SAMN13339078; SAMN13339079; SAMN13339080; SAMN13339081; SAMN13339083; SAMN13339084; SAMN13339085

none found: P4 describes the F0 fish and lists their WGS accessions but attributes the data to Moran et al. 2023 (P3), which does not list them; no paper lists the F1 WGS

**Rationale**  
P3 Supplementary Data 1 and P4 File S4 read; Europe PMC searches for run, BioSample and SRA sample accessions returned nothing

**Evidence**  
P3; P4; archive/api/europepmc/  
Policy 2

## DEC1

**How should filtered KING and IBS0 be read for relationships in this cohort?**

Other · Settled by an agent · 2026-12-21 · Affects species

Calibrate within each population: medians of clean within-population pairs range from KING -0.10 (Pachón, mixed sources) to 0.14 (Jineo, F about 0.92), so no universal cutoff applies. Same genome needs IBS0 near zero with near-complete heterozygote sharing; likely first degree needs IBS0 below about 0.15 of the population median with a KING excess of at least 0.15; IBS0 0.3-0.6 of the median with a KING excess about 0.1 is read as second degree or uncertain. Very low-diversity caves (Molino, Escondido, Jineo, Vasquez) and 9x Herman libraries give few informative heterozygotes; the 10x and low-genotype-depth libraries distort pair statistics. Whole-row shifts: 10x libraries, the six low-depth Tigre libraries, Tinaja_E, Texas_Surface. Documented lab parent-offspring and full-sibling pairs show 22-121 opposite homozygotes in 58,000-67,000 sites; KING-robust fails for an inbred parent with its F1.

**Rationale**  
species calibration from all diagnostic pairs and documented lab pedigree

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; investigations/within_population_ibs0.py; kinship/known_pairs.tsv; P4  
Policy 25, 34, 41

## DEC3

**Are these genotypes usable although mean depth passes the fixed criterion?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12478792; SAMN12478793; SAMN13339118; SAMN13339119; SAMN13339120; SAMN13339121

Fail by judgement: genotype depth too low for reliable calls (median 2-4x at QC SNPs)

**Rationale**  
median genotype depth 2-4x on every chromosome, 0-5,742 of 95,591 sites pass genotype filters, lower proper pairs and covered bases; SAMN12478792 has no scorable partner

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; qc_report.tsv  
Policy 23

## DEC5

**Are the Texas_Surface genotypes usable?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN03734634

Fail by judgement: widespread allele-balance distortion

**Rationale**  
at 37x median genotype depth heterozygote allele fractions are spread evenly from 10% to 90% on all chromosomes; deep surface peers peak at 50%

**Evidence**  
kinship/het_hist.tsv; kinship/samples_stats.tsv; kinship/chromosome_stats.tsv  
Policy 23

## DEC7

**Do raw allele-balance excesses with normal filtered heterozygosity warrant a note?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN03421314; SAMN30594026

Pass with a DNA quality note for SAMN03421314 and SAMN30594026; no individual note for raised high tails in the very low-diversity BGI Escondido, Jineo and Molino fish

**Rationale**  
raw tails and shift 2-3x population peers, filtered heterozygosity in line; in populations with about 1% heterozygosity artefact heterozygotes dominate the raw tails

**Evidence**  
investigations/ab_tails_vs_peers.py; kinship/samples_stats.tsv  
Policy 23, 39

## DEC8

**Which fish do the runs of the Tigre/Yerbaniz block hold, and whose provenance applies?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN13339115; SAMN13339116; SAMN13339122; SAMN13339123

The runs hold the fish named by their original FASTQ files; SAMN13339122 and SAMN13339123 are Tigre cave fish and SAMN13339115 and SAMN13339116 are Yerbaniz cave fish; the other block samples stay in their recorded cave; sample IDs and labels are kept

**Rationale**  
submitted file names in the SRA records and P3 per-sample read counts agree on a shifted assignment; the predicted placement of the four cross-cave samples was confirmed in the pipeline PCA

**Evidence**  
D1; P3 Supplementary Data 1; D6  
Policy 9

## DEC17

**What origin have the aquarium-shop fish?**

Other · Settled by an agent · 2026-12-21 · Affects PRJNA606808

bred line (possible); no provenance

**Rationale**  
bought from an aquarium shop in Brazil, where the species is not native; pet-trade line favoured over other captive stock

**Evidence**  
P9  
Policy 19, 49, 54

## DEC20

**Which pairs are likely first-degree relatives?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN30594046; SAMN30594049; SAMN30594053; SAMN30594054; SAMN30594055; SAMN14118360; SAMN14118361; SAMN13339077; SAMN13339078; SAMN13339079; SAMN13339080; SAMN13339081; SAMN13339083; SAMN13339084; SAMN13339085

close relative (separate): Jineo_2-Jineo_5; Pachon_1Gross with Pachon_2Gross and with Pachon_3Gross; aquarium 1B-2B; documented lab parent-offspring and full-sibling pairs. Lab maternal half siblings are more distant relatives

**Rationale**  
IBS0 at most 0.11 of the population median with KING excess of 0.19 or more, or documented pedigree

**Evidence**  
pairs.tsv; [DEC1](#dec1); kinship/known_pairs.tsv; P4  
Policy 41

## DEC21

**Which weaker ties are recorded without cost?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN03421314; SAMN03421319; SAMN03421322; SAMN03024494; SAMN03024496; SAMN30594052; SAMN12478783; SAMN12478787; SAMN30594061; SAMN30594067; SAMN30594055; SAMN30594058; SAMN30594054

record: Tinaja_11, Tinaja_C and Tinaja_5 (uncertain, one group); Molino_7a with Molino_10b and Molinos_D3POG (uncertain); Peroles_2-Peroles_7 (second degree); Subter_1POG-Subter_7POG, Pachon_3Gross-Pachon_F2POG (uncertain); Pachon_2Gross-Pachon_3Gross (second degree)

**Rationale**  
IBS0 0.34-0.66 of the population median with KING excess about 0.1; thin or distorted data for the Herman 9x fish

**Evidence**  
pairs.tsv; [DEC1](#dec1); investigations/within_population_ibs0.py  
Policy 41

## DEC31

**Which broad populations are supported?**

Other · Settled by Tim (human) · 2026-12-26 · Affects species

Twelve groups. Separate Chica cave and Toro cave. Retain all other [DEC30](#dec30) assignments, including the four cave-like Arroyo fish in Central El Abra caves. No cohort change.

**Rationale**  
Each Toro fish has both other Toro fish as its nearest neighbours by standardized genotype distance. A local PCA and chromosome comparisons support the split despite shared regional ancestry. The three Toro fish come from a single project.

**Evidence**  
P3 Supplementary Note 1 and Data 9, P5 clade 2D, D6, investigations/population_splits.py, populations.tsv  
Policy 42

<details>
<summary>Earlier decisions · DEC30, DEC29, DEC28, DEC26</summary>

**DEC30** · 2026-12-26 · Tim  
Eleven groups. Include four cave-like Arroyo fish in Central El Abra caves and reunite Chica and Toro. Retain the three surface-like Arroyo fish in Lineage 1 surface. Keep Escondido separate from Molino-Jineo and all other DEC29 assignments unchanged.

**DEC29** · 2026-12-26 · Tim  
Thirteen groups. Separate the four cave-like Arroyo fish from Central El Abra caves. Keep Tigre with the other central caves and retain the three surface-like Arroyo fish in Lineage 1 surface. Other DEC28 assignments and unassigned samples remain unchanged.

**DEC28** · 2026-12-26 · Tim  
Twelve groups. Separate Escondido from Molino-Jineo and Chica from Toro. Keep other DEC26 assignments and unassigned samples unchanged.

**DEC26** · 2026-12-21 · agent  
Ten groups from P3 genetic structure and the pipeline PCA (populations.tsv); lab F1 hybrids, the Texas fish, Japlin1 and the aquarium fish unassigned

</details>

## DEC25

**Does any family or source dominate the default cohort so that it needs thinning?**

Metadata · Settled by an agent · 2026-12-21 · Affects species

No reviewed exclusions: the only first-degree ties are pruned by derive.py; elevated background KING in the inbred Guatemala-region caves is population-wide, not one family

**Rationale**  
pairs.tsv; within-population calibration

**Evidence**  
unrelated.tsv; [DEC1](#dec1); [DEC20](#dec20); [DEC21](#dec21)  
Policy 41

## DEC27

**Which paper generated the Chica WGS runs of PRJNA899818?**

Metadata · Settled by an agent · 2026-12-23 · Affects PRJNA899818

P5 (Garduño-Sánchez et al. 2023), now by its data statement and per-sample table

**Rationale**  
P5 data statement: "for the WGS the corresponding NCBI BioProjects numbers are in Data Table S1"; the supplement table that answers it (Table S2) lists "Chica1 Chica-1-POG_L1_1.bcf cave WGS This study ... PRJNA899818" and Chica2-Chica5 alike, the library names of the five sheet runs; its sequencing-service entry (UMGC) conflicts with the run design and P5 methods (BGI) and is taken as a slip

**Evidence**  
P5 Table S2 (supp/mec17128-sup-0002-TableS1-S8.xlsx); P5; D3; D4  
Policy 2

<details>
<summary>Earlier decisions · DEC23</summary>

**DEC23** · 2026-12-21 · agent  
P5 (Garduño-Sánchez et al. 2023) by sample match

</details>
