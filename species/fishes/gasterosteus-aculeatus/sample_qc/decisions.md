# *Gasterosteus aculeatus* · Review decisions

Prepared by AI review agents on 2026-12-21 · **Unreviewed** · [Summary](README.md)

**15 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC6](#dec6) | Data type | Which fish does run SRR9087176 (library A67643, registered to NID) come from, and what provenance should it carry? | open |
| [DEC3](#dec3) | Data type | Are these samples pools of several fish? | settled |
| [DEC4](#dec4) | Data type | What library type is the NID run SRR9087176? | settled |
| [DEC5](#dec5) | Data type | Are the current genotypes of the 10x sample SAMN11077409 suitable for ordinary use? | settled |
| [DEC8](#dec8) | Sample type | What sample type are the River Tyne lab-family fish? | settled |
| [DEC14](#dec14) | Sample type | Which passing wild samples form the default cohort, pruned for close relatives? | settled |
| [DEC1](#dec1) | QC or identity | Which sequences form the primary kinship and DNA-quality panel? | settled |
| [DEC2](#dec2) | Relatedness | How do relationship classes separate in this cohort? | settled |
| [DEC7](#dec7) | Other | Are the current genotypes of the River Tyne marine female parent (Tank532_25) suitable for ordinary use? | settled |
| [DEC11](#dec11) | Other | Where was Qar_L33 collected? | settled |
| [DEC12](#dec12) | Other | What origin and provenance can be given to the two Alaskan PRJEB49185 fish? | settled |
| [DEC13](#dec13) | Relatedness | How are the River Tyne lab-family fish related? | settled |
| [DEC9](#dec9) | Metadata | Which paper generated the St. Lawrence runs? | settled |
| [DEC10](#dec10) | Metadata | Which paper generated the Qar_L33 run? | settled |
| [DEC15](#dec15) | Metadata | What origin can be given to the Kelsey Creek fish without a source paper? | settled |

## DEC6

**Which fish does run SRR9087176 (library A67643, registered to NID) come from, and what provenance should it carry?**

Data type · Open by an agent · 2026-12-21 · Affects SAMN11077409

interim: identity unresolved; the run probably belongs to one of the study's Vancouver Island fish (BAM, Bamfield Inlet, or BOT, Boot Lake) rather than the Swiss NID fish. Keep the sample ID and label, keep sample type wild (every plausible source was trapped in the wild), leave location and coordinates empty with both accounts in location_notes, flag identity uncertain, and assign no population. A human could confirm with the authors or by genotyping the other PRJNA525775 libraries

**Rationale**  
two independent lines against the record: genotypes group with Pacific fish (IBS0 0.069-0.089 with Pacific fish against 0.10-0.11 with Atlantic; PCA PC1 0.32 in the Pacific range), and registered library volumes contradict the paper (NID should have a single library of 504-542 million reads; A67643 has about 259 million, while BAM and BOT each hold one library of that size); the record and paper both say Aach stream

**Evidence**  
P10:Methods, Table 1; D1:filereport_PRJNA525775; D4; kinship/pairs_stats.tsv; GenomeArk plink.eigenvec; calls.md "SAMN11077409 (NID)"  
Policy 9, 10

## DEC3

**Are these samples pools of several fish?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN02169068; SAMN16552250

Yes: SAMN02169068 is a pool of 20 Quarry Goluboy fish and SAMN16552250 a pool of 200 Rabbit Slough fish; both fail as pool-seq and leave the kinship cohort

**Rationale**  
direct statements in the source papers, ENA experiment and BioSample

**Evidence**  
P8:Methods, Table 1; D1:SRX286904; P11:Results; SAMN16552250 number_of_pooled_fish 200  
Policy 31

## DEC4

**What library type is the NID run SRR9087176?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN11077409

WGS: 10x. The source paper made a single 10x Chromium linked-read library for NID sequenced on three HiSeq X lanes, and SRR9087176 is one of the three runs of that experiment; reviewer missingness calls (REV1 fail, REV2 accepted f_miss proposal) are therefore not counted and the sample passes the rule criteria

**Rationale**  
paper methods specific to this individual; ENA groups the run with the library's two other lanes and gives no protocol

**Evidence**  
P10:Methods; D1:SRX5860058; reviews.json  
Policy 11, 54

## DEC5

**Are the current genotypes of the 10x sample SAMN11077409 suitable for ordinary use?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN11077409

Pass with concern: median called depth 6 against mean 12.9, a third of the usual filtered calls, a broad allele-balance shift (0.107 against all partners, species median 0.024) and excess other-allele reads at homozygotes (6x the median), uniform across autosomes; F moves from 0.20 to 0.47 with the depth threshold. Consistent with the linked-read library but untestable without a protocol-matched comparison, so a credible risk of genotype error remains. Check genotypes called from all three runs of the library with barcode-aware duplicate marking. Left out of the default cohort; independent reviewer agreed (pass with notes defensible)

**Rationale**  
several genotype-level departures from all comparison groups, broad across chromosomes, thin support at depth 15+ (126 heterozygotes)

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; calls.md "SAMN11077409 (NID)"  
Policy 23, 47, 11

## DEC8

**What sample type are the River Tyne lab-family fish?**

Sample type · Settled by an agent · 2026-12-21 · Affects PRJNA1062151

captive (lab stock): all 12 offspring were produced by in vitro fertilization in the lab and get a lab-cross flag; the female parent was raised in aquaria from River Tyne stock (only families X1, X4, X11 and X20 were field crosses). Provenance is the founders' River Tyne origin

**Rationale**  
paper methods and family table with the BioSample family fields

**Evidence**  
P1:Methods, Supplementary Table 1; BioSample familyID, family status and ecotype fields  
Policy 19, 20, 9

## DEC14

**Which passing wild samples form the default cohort, pruned for close relatives?**

Sample type · Settled by an agent · 2026-12-21 · Affects species

15 wild fish: Kelsey Creek, two Alaskan lake fish, Qarajat Lake, Puget Sound, Baie de l'Isle Verte 2018, Misty Lake stream S1, the seven St. Lawrence 2021 fish and North Lake. No close relatives among them (highest wild KING 0.005); SAMN11077409 left out for its DNA quality concern; pools fail; the River Tyne families are captive

**Rationale**  
derived unrelated.tsv reviewed; population coverage: eight St. Lawrence fish and seven single fish from distinct Pacific and Greenland populations

**Evidence**  
unrelated.tsv; pairs.tsv; [DEC2](#dec2); [DEC5](#dec5)  
Policy 14, 41

## DEC1

**Which sequences form the primary kinship and DNA-quality panel?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Autosomal panel of chromosomes 1-18, 20 and 21 (20 sequences); chrX OZ193841.1 and chrY OZ193844.1 analysed separately as sex-linked; MT OZ193855.1 organellar; unplaced scaffolds unassigned

**Rationale**  
assembly sequence report and genome note name 20 autosomes plus X and Y; stickleback XY system on linkage group XIX

**Evidence**  
D3; P17; kinship/panel.json; kinship/chromosome_stats.tsv (female X depth about 1x, male offspring X depth about 0.5x and low heterozygosity)  
Policy 25, 44

## DEC2

**How do relationship classes separate in this cohort?**

Relatedness · Settled by an agent · 2026-12-21 · Affects species

Documented full sibs: KING 0.22-0.24, IBS0 about 0.004, k0 about 0.2; parent-offspring IBS0 0.001-0.002; second-degree-range pairs among lab families KING 0.10-0.18 with IBS0 0.007-0.010; unrelated fish within a population KING about 0 with IBS0 0.013-0.024; between populations and ocean basins KING strongly negative. Classes separate clearly; no wild pair exceeds KING 0.006

**Rationale**  
known pairs and pair distributions; no whole-row shifts except SAMN39622932 (mixture-like) and SAMN11077409 (10x, low effective depth)

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/known_pairs.tsv; calls.md "Kinship calibration"  
Policy 25, 34, 41

## DEC7

**Are the current genotypes of the River Tyne marine female parent (Tank532_25) suitable for ordinary use?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN39622932

Fail by judgement: widespread allele-balance distortion with excess heterozygous calls (bimodal heterozygote balance with a mode at 10-15% ALT, shift against all 28 partners, other-allele reads at homozygotes rising with allele frequency, pipeline F 0.001 against 0.24-0.49 in her families), on every autosome and surviving standard filters. Cause unknown: the pattern resembles a second genome but none is documented, so mixed DNA is not named

**Rationale**  
several independent genotype-level indicators far outside all comparison groups, uniform across chromosomes, not explained by depth, protocol or population; independent reviewer concurred on the failure and on not naming a cause

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/chromosome_stats.tsv; kinship/het_hist.tsv; kinship/hom_bins.tsv; pairs_stats.tsv shift columns; calls.md "SAMN39622932 (Tank532 female)"  
Policy 23, 47

## DEC11

**Where was Qar_L33 collected?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA4385625

Qarajat Lake, Nuuk Fjord, Greenland (63.9910, -51.4460) by judgement from the population code: the same Aarhus group defines population Qar as Qarajat Lake in a later paper; the coordinates mark the lake

**Rationale**  
shared population code and submitting group; the record title names both Greenland and Denmark; source paper not obtained

**Evidence**  
P18:Supporting Table 1, Methods; SAMEA4385625 name and title  
Policy 9

## DEC12

**What origin and provenance can be given to the two Alaskan PRJEB49185 fish?**

Other · Settled by an agent · 2026-12-21 · Affects SAMEA110143466; SAMEA110143491

wild by paper, USA: Alaska; the source paper describes the whole BioProject as field-sampled population genetic data of 334 Alaskan lake fish but does not identify the lake of either specimen

**Rationale**  
paper description of the dataset; individual specimens not named

**Evidence**  
P4:Methods, Data availability, Author contributions; P5:Methods; P6:Methods  
Policy 19, 10

## DEC13

**How are the River Tyne lab-family fish related?**

Relatedness · Settled by an agent · 2026-12-21 · Affects PRJNA1062151

Full sibs within families X273, X389 and X295 (a and b sub-families) and the female parent with X295 offspring are close relatives; X296a_26 with the female is uncertain (leans parent-offspring, possibly through her mixed sample); second-degree-range ties link families X294, X295 and X296 and families X389 and X391. All are captive and none are default-cohort candidates

**Rationale**  
records, the paper family design and the species calibration

**Evidence**  
pairs.tsv; kinship/known_pairs.tsv; P1:Methods, Supplementary Table 1; [DEC2](#dec2)  
Policy 41, 34

## DEC9

**Which paper generated the St. Lawrence runs?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1327819

Delaive et al. 2025 (P2), by sample match: identical title, sites, year, libraries and submitter, and a later paper by the same group attributes PRJNA1327819 to it

**Rationale**  
several independent matching details; P2 itself names only Dryad

**Evidence**  
P2; P3:Data availability; BioProject title; BioSample sex_pop_id  
Policy 2

## DEC10

**Which paper generated the Qar_L33 run?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJEB15181

Liu et al. 2016 (P7, not obtained), by sample match: the BioProject title is the paper title and its description the abstract; submitter and release year match

**Rationale**  
title and abstract identity; paper unavailable, so the data statement is unchecked

**Evidence**  
BP(PRJEB15181); D1:filereport_PRJEB15181; OpenAlex record of 10.1111/mec.13827  
Policy 2, 12

## DEC15

**What origin can be given to the Kelsey Creek fish without a source paper?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMD00813974

wild, USA: Washington, Kelsey Creek, from the BioProject description of a 2007 field collection of the Kelsey Creek population; source paper none found

**Rationale**  
BioProject text gives a shared natural-population origin for all its fish

**Evidence**  
BP(PRJDB18694); SAMD00813974 record fields  
Policy 19, 9
