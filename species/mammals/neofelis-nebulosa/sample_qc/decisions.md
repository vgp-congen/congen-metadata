# *Neofelis nebulosa* · Review decisions

Prepared by AI review agents on 2026-12-23 · **Unreviewed** · [Summary](README.md)

**25 current decisions** · 1 open · [Full history (TSV)](decisions.tsv) · [Working record](calls.md)

| Decision | Topic | Question | Status |
| --- | --- | --- | --- |
| [DEC19](#dec19) | Sample type | Are the P1 animals sampled at Hekou (S3, with its copy S2) and Ruili (S5) wild-born? | open |
| [DEC5](#dec5) | Duplicates | Which paper generated the three PRJNA1031634 runs that duplicate the trio runs? | settled |
| [DEC10](#dec10) | Duplicates | Are P1 S2 and S3 the same animal, and which record is kept? | settled |
| [DEC11](#dec11) | Duplicates | Are P1 S11 (NMS.Z.2000.143) and S15 (NMS.Z.2015.75) the same animal? | settled |
| [DEC13](#dec13) | Duplicates | Is CL1 (SAMN14352199) the same animal as Sa Ming (SAMN12307471)? | settled |
| [DEC14](#dec14) | Duplicates | Are S20_2 and S20_HIC the same animal? | settled |
| [DEC8](#dec8) | Data type | What data type is SAMN32324429 (S20_HIC)? | settled |
| [DEC25](#dec25) | Data type | What data type is the sheet run of Sa Ming, now that reviewer calls no longer set QC? | settled |
| [DEC9](#dec9) | QC or identity | How do kinship statistics calibrate in this cohort? | settled |
| [DEC23](#dec23) | QC or identity | Does any passing sample have a DNA quality concern? | settled |
| [DEC24](#dec24) | QC or identity | What default cohort does the evidence support? | settled |
| [DEC12](#dec12) | Relatedness | Which records represent the three trio genomes that the 2023 course re-deposited? | settled |
| [DEC15](#dec15) | Other | Is any sheet sample the animal of the mapped assembly mNeoNeb1? | settled |
| [DEC16](#dec16) | Other | What is the origin of the Smithsonian (NZCBI) clouded leopards? | settled |
| [DEC17](#dec17) | Other | What is the origin of the 14 National Museums Scotland animals of P1? | settled |
| [DEC18](#dec18) | Other | What is the origin of the P1 zoo animals (Kunming Zoo S1, Guangzhou Zoo S20)? | settled |
| [DEC20](#dec20) | Other | What is the origin of P1 S4? | settled |
| [DEC22](#dec22) | Relatedness | Which NMS pairs are first-degree? | settled |
| [DEC26](#dec26) | Other | Do Sa Ming's current mate-pair genotypes support ordinary population genomics? | settled |
| [DEC1](#dec1) | Metadata | Which paper generated the sheet run of PRJNA555324? | settled |
| [DEC2](#dec2) | Metadata | Which paper generated the sheet run of PRJNA611920? | settled |
| [DEC3](#dec3) | Metadata | Which paper generated the 21 sheet runs of PRJNA914225? | settled |
| [DEC4](#dec4) | Metadata | Which paper generated the three clouded leopard runs of PRJNA1092733? | settled |
| [DEC6](#dec6) | Metadata | Which paper generated the SB1887 and SB1181 runs of PRJNA1031634? | settled |
| [DEC21](#dec21) | Metadata | Do the BioSample birth_location points of P1 S1, S2, S3 and S5 give provenance? | settled |

## DEC19

**Are the P1 animals sampled at Hekou (S3, with its copy S2) and Ruili (S5) wild-born?**

Sample type · Open by an agent · 2026-12-21 · Affects SAMN32324408; SAMN32324409; SAMN32324411

interim: wild (possible) for all three, so SAMN32324409 and SAMN32324411 form the default cohort; the alternative reading, unknown, would leave the cohort empty

**Rationale**  
P1 names towns rather than zoos or museums for these rows and says some animals were wild; competing: traded or locally held animals; P1 Methods mention only zoos and museums. Low confidence; the independent reviewer agreed with wild (possible) at low confidence and called unknown defensible. A human should decide how much a non-facility sample origin place can carry, or ask the authors

**Evidence**  
P1:Table S1; P1:Results; P1:Methods; calls.md "Sample types"  
Policy 19, 6

## DEC5

**Which paper generated the three PRJNA1031634 runs that duplicate the trio runs?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN38116528; SAMN38116529; SAMN46900642

P3, link sample_match: the course runs are re-deposits of the P3/P4 trio reads

**Rationale**  
identical spot and base counts, identical genotypes, matching studbook and NZP IDs

**Evidence**  
runs.tsv; pairs.tsv; P4:Methods; P4:Table S2; BP(PRJNA1031634)  
Policy 2

## DEC10

**Are P1 S2 and S3 the same animal, and which record is kept?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN32324408; SAMN32324409

Same genome (high confidence); records compatible with provenance left empty for both; keep SAMN32324409, SAMN32324408 fails as duplicate

**Rationale**  
1 opposite homozygote in 81,166 sites, discordance 0.007; record points disagree but the field records sample origin, not birth; sex and other fields agree (POLICY 51); independent reviewer agreed

**Evidence**  
pairs.tsv; P1:Table S1; R(SAMN32324408):birth_location; R(SAMN32324409):birth_location; calls.md "Same genomes"  
Policy 13, 22, 51

## DEC11

**Are P1 S11 (NMS.Z.2000.143) and S15 (NMS.Z.2015.75) the same animal?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN32324417; SAMN32324421

Same genome (high confidence); records compatible, label difference unresolved; keep SAMN32324417, SAMN32324421 fails as duplicate

**Rationale**  
0 opposite homozygotes in 77,222 sites, discordance 0.0185 (strict 0.0016); both female, no conflicting field; independent reviewer agreed

**Evidence**  
pairs.tsv; P1:Table S1; calls.md "Same genomes"  
Policy 13, 51

## DEC13

**Is CL1 (SAMN14352199) the same animal as Sa Ming (SAMN12307471)?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN12307471; SAMN14352199

Same genome (high confidence, limited sites); CL1 typed captive from Sa Ming's records; outcome not needed (both fail QC)

**Rationale**  
478 of 482 CL1 heterozygotes shared, 0 opposite in 1,527 sites; CL1 repeats Sa Ming's row against his parents and sibling; P5 provider Koepfli and Warren (P2 authors); independent reviewer agreed and noted the small site count

**Evidence**  
pairs.tsv; pairs_stats.tsv; P5:SI Appendix, Table S1; P2:Methods; calls.md "Same genomes"  
Policy 10, 13, 19

## DEC14

**Are S20_2 and S20_HIC the same animal?**

Duplicates · Settled by an agent · 2026-12-21 · Affects SAMN32324426; SAMN32324429

Yes by records (both S20, P1 assembly animal); outcome not needed (Hi-C sample fails as non-WGS)

**Rationale**  
shared S20 label in descriptions; P1 Hi-C of the Guangzhou Zoo assembly female

**Evidence**  
R(SAMN32324426):description; R(SAMN32324429):description; P1:Results; P1:Acknowledgments  
Policy 13

## DEC8

**What data type is SAMN32324429 (S20_HIC)?**

Data type · Settled by an agent · 2026-12-21 · Affects SAMN32324429

non-WGS: Hi-C/Chicago; fails QC and leaves the kinship cohort

**Rationale**  
library and sample names say HIC; P1 sequenced Hi-C reads for its assembly animal; 51% proper pairs

**Evidence**  
R:name; RUN:LibraryName; P1:Results; Q:percent_properly_paired; D4:SRX18786644  
Policy 11, 24

## DEC25

**What data type is the sheet run of Sa Ming, now that reviewer calls no longer set QC?**

Data type · Settled by an agent · 2026-12-23 · Affects SAMN12307471

WGS: mate pair (the sheet holds only the 3-kb library SRR13774416), as in [DEC7](#dec7); the former criterion-3 failure counting REV1's PCA call and REV2's heterozygosity flag no longer applies under POLICY 56, and QC is decided by judgement in [DEC26](#dec26)

**Rationale**  
ENA design "TruSeq DNA library (3Kb insert size)"; P2 made one 3-kb mate-pair library per animal; the 350-bp run is SRR13774417, not on the sheet; POLICY 56 removes the reviewer-dependent rule

**Evidence**  
D4:SRX10160071; D4:SRX10160070; P2:Methods; reviews.json  
Policy 11, 56

<details>
<summary>Earlier decisions · DEC7</summary>

**DEC7** · 2026-12-21 · agent  
WGS: mate pair (the sheet holds only the 3-kb library SRR13774416); reviewer missingness reasons not counted; still fails by criterion 3 (REV1 PCA, REV2 het)

</details>

## DEC9

**How do kinship statistics calibrate in this cohort?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

Three genetically distinct collections (P1 China, P1 NMS UK museum, NZCBI Thai-derived colony) give strongly negative between-group KING; within groups, documented parent-offspring pairs give filtered KING 0.236-0.244 with IBS0 at most 0.0002 (k0 0.003-0.006), documented full sibs k0 about 0.3 with opposite homozygotes, unrelated mates KING -0.011 and IBS0 0.036; same-genome copies give KING 0.49-0.50 and discordance under 0.02. First degree is called on KING near 0.24 plus k0 at or below about 0.3; no whole-row shifts except the failing mate-pair sample SAMN12307471 (excess heterozygotes) and the 4x sample SAMN14352199 (few sites)

**Rationale**  
pedigree-documented trio and full sibs, identical-data copies, primary and whole panels agree

**Evidence**  
kinship/kinship.html; kinship/pairs_stats.tsv; kinship/whole/pairs_stats.tsv; P4:Table S2; D3  
Policy 25, 34, 41

## DEC23

**Does any passing sample have a DNA quality concern?**

QC or identity · Settled by an agent · 2026-12-21 · Affects species

No: all passing samples pass without notes; the only distorted genotypes belong to the failing mate-pair sample SAMN12307471

**Rationale**  
allele balance, tails, het ratios, hom-mixed reads and C&gt;T among private and skewed hets are ordinary for every passing sample within its group; higher private-het skew in SAMN32324408/409/417/421 and NMS animals follows from same-genome copies and relatives in the cohort; S2/S3 ab_mid deficit follows their higher depth

**Evidence**  
kinship/samples_stats.tsv; kinship/qc_comparisons.tsv; kinship/het_hist.tsv; kinship/substitutions.tsv; calls.md "DNA quality"  
Policy 23, 47

## DEC24

**What default cohort does the evidence support?**

QC or identity · Settled by an agent · 2026-12-21 · Affects SAMN32324409; SAMN32324411

SAMN32324409 and SAMN32324411 (the only passing wild (possible) animals, unrelated to each other); provisional on open [DEC19](#dec19)

**Rationale**  
derive.py selection; no relatives between them (KING -0.044)

**Evidence**  
unrelated.tsv; pairs_stats.tsv; [DEC19](#dec19)  
Policy 14, 41

## DEC12

**Which records represent the three trio genomes that the 2023 course re-deposited?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN38116528; SAMN38116529; SAMN40727539; SAMN40727540; SAMN40727541; SAMN46900642

Keep SAMN40727539 (Hannibal; records compatible, course sex entry wrong), SAMN40727540 (Jao Chu; match) and SAMN40727541 (Ta Moon; compatible, kept over SAMN46900642 by stated exception because the course name SB1434 is Sa Ming's studbook); SAMN38116529, SAMN38116528 and SAMN46900642 fail as duplicates

**Rationale**  
identical runs and genotypes; studbook and NZP IDs; X depth of SAMN38116529 is male

**Evidence**  
runs.tsv; pairs.tsv; P4:Table S2; P2:Methods; chromosome_stats.tsv  
Policy 13, 22, 34, 51

## DEC15

**Is any sheet sample the animal of the mapped assembly mNeoNeb1?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN38116531

Yes: SAMN38116531 (SB1181) gets the note genome sample; it is captive and never a default-cohort candidate

**Rationale**  
6 homozygous ALT calls in 81,386 filtered autosomal calls and 0 of 1,799 on X, against 7-14% in every other sample (POLICY 38 signature); reference is a male at the Smithsonian National Zoo, SB1181 is a male of the same colony

**Evidence**  
kinship/samples_stats.tsv; kinship/chromosome_stats.tsv; REF:description; BP(PRJNA1031634)  
Policy 38

## DEC16

**What is the origin of the Smithsonian (NZCBI) clouded leopards?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN12307471; SAMN14352199; SAMN38116526; SAMN38116528; SAMN38116529; SAMN38116531; SAMN40727539; SAMN40727540; SAMN40727541; SAMN46900642

captive: Hannibal and Jao Chu were born in the Thailand consortium breeding programme; Ta Moon and Sa Ming were born at SCBI; SB1887 and SB1181 belong to the established breeding colony; no provenance (founder origin undocumented)

**Rationale**  
Smithsonian releases and P2/P4; POLICY 49 for the colony animals

**Evidence**  
D1; D2; D3; P2:Methods; P4:Methods; BP(PRJNA1031634)  
Policy 19, 49

## DEC17

**What is the origin of the 14 National Museums Scotland animals of P1?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN32324412-SAMN32324425

captive (possible), with origin unknown note; no provenance

**Rationale**  
museum specimens held in the UK, where there are no wild clouded leopards (POLICY 54); birthplace not recorded; independent reviewer agreed

**Evidence**  
P1:Table S1; P1:Acknowledgments  
Policy 19, 54

## DEC18

**What is the origin of the P1 zoo animals (Kunming Zoo S1, Guangzhou Zoo S20)?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN32324407; SAMN32324426; SAMN32324429

captive (possible), zoo animal with origin unknown; no provenance

**Rationale**  
zoo animals with unrecorded birthplace (SPEC 6.1.1); independent reviewer agreed

**Evidence**  
P1:Table S1; P1:Acknowledgments  
Policy 19

## DEC20

**What is the origin of P1 S4?**

Other · Settled by an agent · 2026-12-21 · Affects SAMN32324410

unknown

**Rationale**  
P1 gives only "China"; no zoo, museum or place; no basis to prefer an origin

**Evidence**  
P1:Table S1; R:birth_location  
Policy 19, 6

## DEC22

**Which NMS pairs are first-degree?**

Relatedness · Settled by an agent · 2026-12-21 · Affects SAMN32324415; SAMN32324422; SAMN32324423; SAMN32324424

SAMN32324423-SAMN32324424 close relative (likely full siblings); SAMN32324415-SAMN32324422 uncertain leaning first-degree (separate); other NMS ties recorded as more distant; none are candidates (captive possible)

**Rationale**  
KING and k0 against the documented pedigree pairs ([DEC9](#dec9))

**Evidence**  
pairs.tsv; kinship/pairs_stats.tsv  
Policy 41

## DEC26

**Do Sa Ming's current mate-pair genotypes support ordinary population genomics?**

Other · Settled by an agent · 2026-12-23 · Affects SAMN12307471

No: fail by judgement (widespread false heterozygous calls absent from both parents). SAMN12307471 stays low quality with qc_basis judgement; default cohort and CL1 duplicate outcome ([DEC13](#dec13), not needed) unchanged

**Rationale**  
Against documented parents SAMN40727539 and SAMN40727540, 11.3% of his filtered heterozygotes (6.0% of parents-homozygous sites) are Mendelian-impossible against 0.27% for full sibling SAMN40727541, on all 18 autosomes; they are allele-imbalanced (median 0.22) and transversion-rich (Ti/Tv 0.39) and absent from the same animal's independent library SAMN14352199 (2 of 4,508 reads); 3,818 panel sites polymorphic only because of him; strict filters leave 15 times the control rate; removing his private sites needs sample-specific processing. Independent reviewer (Fable) reached the same outcome; nearest alternative pass with notes

**Evidence**  
investigations/trio_mendel.py; kinship/samples_stats.tsv; kinship/pairs_stats.tsv; pairs.tsv; P4:Table S2; reviews.json; calls.md "DNA quality of Sa Ming under POLICY 56"; [DEC13](#dec13)  
Policy 23, 56

## DEC1

**Which paper generated the sheet run of PRJNA555324?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA555324

P2 (Bursell et al. 2022), link data_availability

**Rationale**  
P2 key resources table lists SRR13774416 as N. nebulosa reads of this study

**Evidence**  
P2:Data and code availability; P2:Key resources table; D4  
Policy 2

## DEC2

**Which paper generated the sheet run of PRJNA611920?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA611920

P5 (de Manuel et al. 2020), link data_availability; P5 obtained the genome from Koepfli and Johnson (P2 authors), so P2 is its probable origin but names no link to this deposit

**Rationale**  
P5 data statement covers PRJNA611920 and Table S1 lists SAMN14352199 as "This study, provided by Koepfli and Warren"

**Evidence**  
P5:Data Availability; P5:SI Appendix, Table S1 and section 3  
Policy 2

## DEC3

**Which paper generated the 21 sheet runs of PRJNA914225?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA914225

P1 (Yuan et al. 2023), link data_availability

**Rationale**  
P1 data statement names PRJNA914225; Table S1 lists the BioSamples with matching depths

**Evidence**  
P1:Data and materials availability; P1:Table S1  
Policy 2, 9

## DEC4

**Which paper generated the three clouded leopard runs of PRJNA1092733?**

Metadata · Settled by an agent · 2026-12-21 · Affects PRJNA1092733

P3 (Armstrong et al. 2025), link data_availability, read through its bioRxiv version P4

**Rationale**  
P4 data statement names PRJNA1092733; methods and Table S2 describe the trio with matching IDs; P3 full text not obtained

**Evidence**  
P4:Data availability; P4:Methods; P4:Table S2; D6  
Policy 2, 12

## DEC6

**Which paper generated the SB1887 and SB1181 runs of PRJNA1031634?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN38116526; SAMN38116531

none found

**Rationale**  
BioProject describes course analysis only; no paper names these runs; not stated unpublished

**Evidence**  
BP(PRJNA1031634); D6; Europe PMC searches in bioprojects.tsv  
Policy 2

## DEC21

**Do the BioSample birth_location points of P1 S1, S2, S3 and S5 give provenance?**

Metadata · Settled by an agent · 2026-12-21 · Affects SAMN32324407; SAMN32324408; SAMN32324409; SAMN32324411

No: the field holds the sample origin place (S1 is Kunming Zoo itself; S3 and S5 are town points matching P1's sample origin place; S2 is unexplained and conflicts with its copy S3); no coordinates or places are used as provenance, the recorded places are kept in location_notes

**Rationale**  
facility point for S1; same-animal points 280 km apart; P1 sample origin place column holds facilities elsewhere

**Evidence**  
R:birth_location; P1:Table S1; calls.md "Provenance"  
Policy 9, 52
